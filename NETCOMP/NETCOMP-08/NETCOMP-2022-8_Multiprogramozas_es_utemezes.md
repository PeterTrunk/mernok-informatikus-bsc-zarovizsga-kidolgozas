# NETCOMP-2022-8 – Multiprogramozás, processzusok, szálak és ütemezés

> Ismertesse a multi-programozás lényegét, processzusok állapotait és modelljeit, illetve hasonlítsa össze a processzusokat és szálakat. Ismertesse az operációs rendszer által használható ütemezési módszereket. Tekintse át és hasonlítsa össze őket.

**A felelet váza:**

1. a multiprogramozás és az időosztás lényege, miért nő tőle a kihasználtság;
2. a processzus és a PCB;
3. az állapotmodellek: 2, 3, 5 és 7 állapot, az átmenetek okai;
4. a processzus létrehozása és a kontextusváltás;
5. processzus és szál összevetése, a szálmodellek (felhasználói és kernelszintű);
6. az ütemezés szintjei, preempció, mérőszámok és célok rendszertípus szerint;
7. az algoritmusok:
   - kötegelt: FCFS, SJF, SRTF,
   - interaktív: RR, prioritásos, többszintű sorok, arányos,
   - valós idejű: RM, EDF, LLF;
8. egy közös számpélda Gantt-diagramokkal, és az algoritmusok összehasonlítása.

## 1. Multiprogramozás

A multiprogramozás során több program végrehajtása haladhat ugyanabban az időszakban. Ha az egyik háttértárra vár, a processzor másik futásra kész feladatot kap. Így a CPU és az I/O-eszközök kihasználtsága javulhat.

**Konkurens** végrehajtáskor a feladatok előrehaladása átfedésben van. Egy mag egyetlen hardveres szálán a végrehajtás váltakozik (**látszatpárhuzamosság**), több magon valódi **párhuzamosság** is lehet. Elvben minden processzusnak saját „virtuális CPU-ja” van, a valóságban a CPU kapcsolgat közöttük.

Az **időosztás** (*time-sharing*) a CPU-időt úgy osztja meg, hogy az interaktív feladatok hamar reagálhassanak, például időzítővel megszakítható időszeletekben.

**Miért nő a kihasználtság?** A programok futása **CPU-löketek** és **I/O-várakozások** váltakozása.

- A **CPU-igényes** (*CPU-bound*) program hosszú löketekben számol.
- Az **I/O-igényes** (*I/O-bound*) program rövid löketek után sokat vár.

**Miért szerepel hatvány a képletben?** Egy CPU-t és elhanyagolható váltási időt feltételezünk. Legyen *p* annak valószínűsége, hogy egy adott feladat éppen I/O-ra vár. Ha a várakozások függetlenek, mind az *n* feladat egyszerre $p^n$ valószínűséggel vár. A fennmaradó időben legalább egy végrehajtható feladat van, így a kihasználtság

$$U = 1 - p^n.$$

80%-os I/O-várakozásnál (*p* = 0,8):

| Processzusok száma (*n*) | 1 | 2 | 4 | 6 | 10 |
|---|---|---|---|---|---|
| CPU-kihasználtság | 20% | 36% | 59% | 74% | 89% |

A modell durva, mert a processzusok nem függetlenek. A tendencia viszont jól látszik: **több processzus a memóriában, kevesebb tétlen CPU**. A memória azonban véges, és ha túl sok processzus fut, a lapozás miatt **vergődés** lép fel (lásd [NETCOMP-7](../NETCOMP-07/NETCOMP-2022-7_Memoriakezeles_lapozas_szegmentalas.md)).

**Példa időzítő által kiváltott váltásra.** Egy megszakítás után az eredeti szál is folytathatja a futást. Kontextusváltás akkor történik, ha másik végrehajtási egység kapja a CPU-t.

1. egy processzus fut,
2. egy hardvereszköz vagy az időzítő **megszakítást** kér,
3. a hardver és a kernel **elmenti** a futó processzus állapotát,
4. az **ütemező** eldönti, ki fusson,
5. a **diszpécser** betölti a kiválasztott processzus állapotát, és átadja neki a CPU-t.

## 2. Processzusok és állapotok

A **program** az utasítások és adatok leírása. A **processzus** ennek futó példánya, saját virtuális címtérrel és erőforrásokkal. Ugyanaz a program többször is elindítható. A processzus memóriaképe:

- **kódszegmens** (a végrehajtható utasítások),
- **adatszegmens** (globális változók, kupac),
- **verem** (lokális változók, visszatérési címek),
- és ehhez tartozik egy **regiszterkészlet**: utasításszámláló, veremmutató, állapotregiszter, általános regiszterek.

Az operációs rendszer a processzusleíróban (**PCB**, Process Control Block) tart nyilván például azonosítót, állapotot, erőforrásokat és ütemezési adatokat. A PCB-k együtt alkotják a **processzustáblát**.

| A PCB tartalma | Példák |
|---|---|
| Azonosítás | processzusazonosító (PID), szülő azonosítója, felhasználó és csoport |
| Processzorállapot | utasításszámláló, veremmutató, állapotregiszter, általános regiszterek (ezt menti el és tölti vissza a kontextusváltás) |
| Ütemezési adatok | állapot, prioritás, felhasznált CPU-idő, várt esemény, sormutatók |
| Memória | a laptábla vagy szegmenstábla helye, a címtér határai |
| Erőforrások | megnyitott fájlok, aktuális könyvtár, szignálkezelők, elszámolási adatok |

Többszálú folyamatnál az egyes szálak mentett regiszterei és utasításszámlálói szálanként külön nyilvántartásba kerülnek (TCB, *Thread Control Block*).

**Kontextusváltáskor** a rendszer elmenti az egyik végrehajtási egység állapotát és visszatölti a másikét. Az ütemező kiválasztja a következőt, a diszpécser átadja neki a CPU-t. Ez időbe kerül. Az új feladat adatai hiányozhatnak a gyorsítótárból, és címtérváltáskor a címfordítási gyorsítótár (TLB) egyes bejegyzéseit érvényteleníteni kellhet. A váltás önmagában nem üríti ki szükségszerűen az összes gyorsítótárat.

```mermaid
sequenceDiagram
    participant A as Processzus A
    participant K as Kernel
    participant B as Processzus B
    Note over A: fut (felhasználói mód)
    A->>K: időzítő-megszakítás vagy rendszerhívás
    Note over K: A regisztereinek mentése<br/>A PCB-jébe, A → kész / blokkolt
    Note over K: ütemező: B következik
    Note over K: B regisztereinek visszatöltése,<br/>címtérváltás (laptábla)
    K->>B: visszatérés felhasználói módba
    Note over B: fut
```

### 2.1 Állapotmodellek

| Modell | Állapotok és szerepük |
|---|---|
| Kétállapotú | Futó és nem futó. Az utóbbi egy csoportba teszi a futásra kész és az eseményre váró feladatokat. |
| Háromállapotú | Futó, futásra kész (ready), blokkolt (blocked). A CPU ütemezője a futásra készek közül választ. |
| Ötállapotú | Az előző három mellé új (new) és befejezett (terminated) kerül. Külön látszik a futásra bocsátás és a kilépés. |
| Felfüggesztéssel bővített | A futásra kész és a blokkolt állapotnak lehet felfüggesztett párja. Például memórianyomás miatt a rendszer a feladatot ideiglenesen kivonhatja a közvetlenül ütemezhető folyamatok közül. |

**Miért kevés a kétállapotú modell?** A „nem futó” processzusok egy része futhatna, más része I/O-ra vár. Egyetlen sorban az ütemezőnek végig kellene keresnie a listát egy nem blokkolt processzusért. Ezért kell külön a **kész** és a **blokkolt** állapot, és ezekhez külön sorok.

```mermaid
flowchart LR
    S(( )) --> Uj(["Új"])
    Uj -- befogadás --> Kesz(["Futásra kész"])
    Kesz -- "ütemező<br/>kiválasztja" --> Futo(["Futó"])
    Futo -- "időszelet lejárt,<br/>preempció, yield" --> Kesz
    Futo -- "I/O-ra vagy<br/>eseményre vár" --> Blokk(["Blokkolt"])
    Blokk -- "az esemény<br/>bekövetkezett" --> Kesz
    Futo -- kilépés --> Bef(["Befejezett"])
    Kesz -- kicserélés --> KF(["Kész,<br/>felfüggesztett"])
    KF -- visszatöltés --> Kesz
    Blokk -- kicserélés --> BF(["Blokkolt,<br/>felfüggesztett"])
    BF -- "az esemény<br/>bekövetkezett" --> KF
    BF -- "visszatöltés az esemény előtt" --> Blokk
    classDef susp fill:#eeeeee,stroke:#888,color:#000,stroke-dasharray: 4 3
    class KF,BF susp
```

*Az ábrán a hétállapotú modell látható. A két szürke, szaggatott keretes (felfüggesztett) állapot nélkül ez az ötállapotú, az Új és a Befejezett nélkül pedig a háromállapotú modell.*

| Átmenet | Kiváltó ok |
|---|---|
| Új → kész | A rendszer befogadja a feladatot. |
| Kész → futó | A kiválasztott feladat megkapja a CPU-t. |
| Futó → kész | Lejár az időszelet, magasabb prioritású feladat veszi át a CPU-t, vagy a szál átadja a vezérlést. |
| Futó → blokkolt | A folytatáshoz például I/O-befejezésre vár. |
| Blokkolt → kész | Megérkezik a várt esemény. Az ütemező dönti el, mikor futhat. |
| Futó → befejezett | A feladat kilép. |
| Kész/blokkolt → felfüggesztett | A középtávú ütemező memóriahiány miatt kicseréli a lemezre. |
| Blokkolt, felfüggesztett → kész, felfüggesztett | Az esemény a háttértáron lévő processzusnak is bekövetkezhet. Futni csak visszatöltés után tud. |

**Blokkolt → futó átmenet nincs.** Az esemény bekövetkezése után a processzus csak futásra kész lesz, a CPU-t az ütemezőtől kapja. **Kész → blokkolt átmenet sincs**, mert várni csak futás közben lehet „elkezdeni”.

**Példa.** A szerkesztő mentést kér és vár a háttértárra. Eközben a CPU a böngésző egyik szálát futtatja. A mentés befejezésekor a szerkesztő szála futásra kész lesz. Ha az ütemező őt választja, folytatódik a futása.

### 2.2 Processzus létrehozása és befejezése

**Létrehozás okai:**

- a rendszer indulása: előtér-processzusok és háttérben futó **démonok**,
- egy futó processzus rendszerhívása,
- a felhasználó kérése (parancs, ikon),
- egy kötegelt feladat indítása.

**UNIX-példa másik program indítására.** A létrehozás és a program betöltése külön művelet.

- A `fork()` új gyerekprocesszust hoz létre. Linuxon a memórialapok kezdetben megoszthatók, íráskor készülhet külön másolat. Többszálú hívó esetén csak a hívó szál kerül át a gyerekbe.
- A gyerek folytathatja az eredeti kódot, vagy `execve()`-vel új programot tölthet be a saját memóriaképének helyére. Sikeres `execve()` után a PID ugyanaz marad.
- a szülő `waitpid()`-del megvárhatja a gyerek végét.

Így **szülő–gyerek hierarchia** (processzusfa) alakul ki. Windowsban egyetlen `CreateProcess` hívás hozza létre és tölti be az új programot.

**Befejezés:**

- önkéntes: normál kilépés vagy hibás kilépés (`exit`),
- kényszerű befejezés lehet például egy kezeletlen `SIGSEGV`. A `kill()` jelzést küld, a következmény a jelzéstől és annak kezelésétől függ.

## 3. Processzus és szál

| Tulajdonság | Processzus | Szál |
|---|---|---|
| Szerep | Erőforrások és végrehajtási környezet csoportosítása | Önálló végrehajtási útvonal egy processzuson belül |
| Memória | Általában saját virtuális címtér | Az ugyanabba a processzusba tartozó szálakkal közös kód, globális adat és heap |
| Saját állapot | Például azonosító, címtér és nyitott fájlok nyilvántartása | Saját utasításszámláló, regiszterek, verem és szálállapot |
| Adatcsere | Például csővezetéken, üzenettel vagy megosztott memóriával | Közös változókon is, megfelelő szinkronizációval |
| Váltás | Címtérváltással is járhat | Azonos processzuson belül a címtér közös, ezért a váltás gyakran olcsóbb |
| Létrehozás | Általában költségesebb, például külön címtér és erőforrás-nyilvántartás kell | Általában olcsóbb, de saját verem és szálankénti állapot így is kell |
| Hiba hatása | A külön címtér védelmet ad. Kieső szolgáltatás vagy közös erőforrás másokat is érinthet. | Egy szál hibája megállíthatja csak az adott szálat, de a közös állapot sérülése vagy egy végzetes jelzés az egész folyamatot érintheti. |

Röviden: **a processzus az erőforrás-foglalás egysége, a szál az ütemezés (CPU-n végrehajtás) egysége.**

Több szál javíthatja a válaszkészséget. Az egyik kezelheti a felületet, miközben a másik adatot tölt be. Egy webszerver például szálanként szolgálhat ki egy-egy kérést. A közös memória miatt ugyanazt az adatot két szál egyszerre módosíthatja, ami versenyhelyzethez vezethet (lásd [NETCOMP-10](../NETCOMP-10/NETCOMP-2022-10_Processzusok_kommunikacioja_kolcsonos_kizaras.md)). Külön processzusok között erősebb az izoláció.

### 3.1 Szálmodellek

Kernelszálaknál a kernel külön végrehajtási egységeket ütemez. Tisztán felhasználói szintű szálaknál a futtatókörnyezet saját szálakat oszt be az alatta rendelkezésre álló kernel-végrehajtási egységekre.

| | **Felhasználói szintű szálak** (N : 1) | **Kernelszintű szálak** (1 : 1) | **Hibrid** (M : N) |
|---|---|---|---|
| Ki ütemezi a szálakat? | a processzuson belüli szálkönyvtár. A kernel csak a processzust látja. | a kernel | a könyvtár osztja a felhasználói szálakat kevesebb kernelszálra |
| Szálváltás | nagyon gyors, nincs rendszerhívás | lassabb, kernelbe kell lépni | vegyes |
| Blokkoló rendszerhívás | **az egész processzust** blokkolja | csak az adott szálat | csak az adott kernelszálat |
| Több mag kihasználása | nem, egyszerre csak egy szál fut | igen | igen |
| Saját ütemezési algoritmus | igen, alkalmazásonként testre szabható | nem, a kernelé | részben |
| Példa | régi „green thread”-ek | Linux NPTL, Windows-szálak | Go gorutinok, Erlang-processzusok |

Felhasználói szintű szálaknál a processzuson belül nincs időzítő-megszakítás. Ha egy szál nem adja át önként a vezérlést (`yield`), a többi szál nem jut szóhoz.

## 4. Ütemezés

Ha több processzus vagy szál futásra kész, de kevesebb a CPU, az operációs rendszernek **dönteni kell**, ki fusson. Ezt az **ütemező** (*scheduler*) végzi valamilyen **ütemezési algoritmus** szerint. Az ütemező gyakran fut, ezért **gyorsnak** kell lennie: a kernel része, és állandóan a memóriában van.

**Az ütemezés szintjei:**

- A **hosszú távú** ütemezés feladatokat bocsáthat be a rendszerbe (bebocsátó ütemező). Kötegelt rendszerben például jó keveréket állít össze CPU- és I/O-igényes munkákból.
- A **középtávú** ütemezés felfüggeszthet vagy visszaengedhet feladatokat (memóriaütemező, csere).
- A **rövid távú CPU-ütemező** a futásra kész egységek közül választ.

**Mikor kell ütemezni?**

- **Feltétlenül:** ha a futó processzus befejeződik vagy blokkolódik (I/O, szemafor).
- **Lehetőség szerint:**
  - új processzus jön létre,
  - I/O-megszakítás érkezik (egy blokkolt processzus futásra kész lesz),
  - **időzítő-megszakítás** érkezik.

**Preemptív** ütemezéskor az operációs rendszer elveheti a CPU-t a még futásra kész feladattól. Az időszelet végét időzítő jelezheti. Egy eszközmegszakítás is kiválthat váltást, ha felébred egy fontosabb feladat. **Nem preemptív** esetben a futó feladat kilépésig, blokkolódásig vagy önkéntes átadásig megtarthatja a CPU-t.

### 4.1 Mérőszámok és célok

- **Átfutási idő:** a beérkezéstől a befejezésig tart (körülfordulási idő, *turnaround*).
- **Válaszidő:** a CPU-ütemezés válaszideje itt a beérkezéstől az első CPU-ra kerülésig eltelt idő. Az előadás általánosabban fogalmaz: a kezelői parancs kiadásától a rendszer első látható reakciójáig tart.
- **Várakozási idő:** a kész sorban töltött összes idő. Egyetlen CPU-löketnél és I/O nélkül: várakozás = átfutás − CPU-igény.
- **Áteresztőképesség:** az egységnyi idő alatt befejezett feladatok száma.
- **CPU-kihasználtság:** az idő mekkora részében végez a CPU hasznos munkát.

Az átfutási idő a várakozásból és a végrehajtásból áll. A végrehajtási idő nem függ az ütemezőtől, ezért az algoritmusok összevetésére a várakozási idő alkalmasabb.

A célok terhelésfüggők. Kötegelt munkánál az átfutás és az áteresztés, interaktív munkánál a gyors első reakció és a méltányos CPU-megosztás, valós idejű rendszernél pedig a határidő számít.

| Rendszer | Elsődleges célok |
|---|---|
| **Minden rendszer** | **Pártatlanság** (minden processzus kapjon CPU-t), az elvek betartása (a prioritás érvényesüljön), **egyensúly** (a rendszer minden része dolgozzon) |
| **Kötegelt** | nagy áteresztőképesség, kis átfutási idő, nagy CPU-kihasználtság |
| **Interaktív** | kis válaszidő, **arányosság** (a felhasználó elvárásaihoz illő reakció) |
| **Valós idejű** | a **határidők** betartása, **kiszámíthatóság** (például egyenletes hangvisszaadás) |

A célok **ütköznek**. Ami az átlagos átfutást csökkenti (SJF), az éheztethet. Ami a válaszidőt javítja (kis időszeletű RR), az több kontextusváltással jár.

### 4.2 Algoritmusok áttekintése

| Algoritmus | Választás | Előny és korlát |
|---|---|---|
| FCFS / FIFO | A kész sor eleje, nem preemptív. | Egyszerű, de egy hosszú feladat feltarthat sok rövidet (konvojhatás). |
| SJF | A legrövidebb ismert vagy becsült CPU-szakasz, nem preemptív. | Egyidejű érkezés és ismert futásidők mellett minimalizálja az átlagos várakozást az egyszerű egymagos modellben. A hosszú munkák tartósan várhatnak. |
| SRTF | A legkisebb hátralévő CPU-idő, preemptív. | Az új rövid feladat átveheti a CPU-t. Becslésre szorul és éheztetés is előfordulhat. |
| Round Robin | A sor elején lévő feladat egy időkvantumot kap. | Jó válaszkészség. Kis kvantumnál sok váltás, nagynál FCFS-szerű viselkedés. |
| Prioritásos | A legmagasabb prioritású kész feladat fut. Mindkét megszakítási változata létezik. | A fontos feladat előre kerül. Az éheztetést csökkentheti az öregítés, vagyis a várakozók prioritásának emelése. |
| Többszintű sorok / MLFQ | Több sor külön szabályokkal. Visszacsatolás esetén a feladat viselkedése alapján sort válthat. | Az interaktív feladatok gyorsan reagálhatnak. Az alacsonyabb sorok éheztetését például időszakos prioritásemelés mérsékelheti. |
| Garantált | A legkisebb „kapott / járó CPU-idő” arányú processzus fut. | *n* felhasználónál mindenki a CPU kb. 1/*n*-ed részét kapja. Nyilván kell tartani a felhasznált időt. |
| Arányos / sorsjáték | Súly szerint oszt erőforrást. Sorsjátéknál a jegyek arányában nő a kiválasztás esélye. | A kívánt részesedés hosszabb távon közelíthető, az egyes időpontokban eltérhet. |
| Fair-share (arányos felhasználónként) | A CPU-t először a **felhasználók** között osztja el, csak utána a processzusaik között. | Aki sok processzust indít, nem kap ettől több CPU-t. |
| RM / EDF / LLF | RM: rövidebb periódushoz magasabb rögzített prioritás. EDF: legközelebbi abszolút határidő. LLF: legkisebb lazaság (határidő − most − hátralévő futás). | A határidők teljesíthetőségét a feladatok futási ideje, periódusa és a rendszer feltételei alapján kell vizsgálni. |

**Round Robin szabály.** Ha lejár a kvantum és a feladat még futásra kész, visszakerül a kész sor végére. Ha hamarabb befejeződik vagy blokkolódik, a következő kész feladat megkaphatja a CPU-t, **teljes, új kvantummal**. A **szigorú valós idejű** feladatnál a határidő elmulasztása rendszerhibának minősülhet. **Lágy valós idejű** esetben romlik a szolgáltatás minősége, például egy képkocka kimarad.

### 4.3 Kötegelt algoritmusok részletei

- **Miért optimális az SJF?** Négy egyszerre érkező munka *w ≤ x ≤ y ≤ z* futásidővel. Ebben a sorrendben az átlagos átfutás (4w + 3x + 2y + z) / 4. Az első munka ideje mindenki átfutásába beleszámít, ezért kell a legrövidebbnek elöl lennie.
  - **Csak egyidejű érkezésnél** optimális. Ha később rövid munka érkezik, a nem preemptív SJF már nem tud reagálni. Ezt oldja meg az SRTF.
- **A következő CPU-löket becslése** (interaktív SJF-hez, „legrövidebb processzus következzen”): exponenciális átlagolás, amelyet Tanenbaum **öregedésnek** (*aging*) is nevez:

$$\tau_{n+1} = \alpha \, t_n + (1-\alpha)\,\tau_n,$$

  ahol *t_n* a legutóbb mért löket, *τ_n* az előző becslés. Kis *α* esetén a becslés lassan reagál, nagynál a legutóbbi mérés dominál.

  Példa *α* = 0,5 és *τ₀* = 10 mellett:

| Mért löket *t_n* | 6 | 4 | 6 | 4 | 13 | 13 | 13 |
|---|---|---|---|---|---|---|---|
| Új becslés *τ_{n+1}* | 8 | 6 | 6 | 5 | 9 | 11 | 12 |

  A régi mérések súlya felezésenként csökken: ½, ¼, ⅛…

### 4.4 Az időszelet megválasztása (RR)

Tegyük fel, hogy mindenki kihasználja a teljes időszeletet, és minden szelet után 1 ms a váltás. A többletidő aránya a váltás ideje osztva a szelet és a váltás együttes idejével.

| Időszelet | 4 ms | 20 ms | 100 ms |
|---|---|---|---|
| Váltásra elvesztegetett idő | 1/5 = 20% | 1/21 ≈ 4,8% | 1/101 ≈ 1% |

- **Túl kicsi kvantum:** sok váltás, rossz hatékonyság.
- **Túl nagy kvantum.** Tíz egyszerre érkező, egyenként legalább 100 ms-ot igénylő feladatnál a tizedik előtt kilenc teljes 100 ms-os szelet telik el. Váltási költség nélkül 900 ms, kilenc 1 ms-os váltással 909 ms az első indulásig. Ha minden löket belefér a kvantumba, a sorrend FCFS lesz.
- Szokásos választás: a kvantum legyen nagyobb a tipikus interaktív CPU-löketnél (néhányszor 10 ms). Így a legtöbb interaktív kérés egy szeleten belül elkészül, és önként blokkolódik.

### 4.5 Prioritásos és többszintű sorok

- A prioritás lehet **statikus** (indításkor rögzített, például a felhasználó fontossága) vagy **dinamikus** (futás közben változik).
- Egy szokásos dinamikus szabály: az I/O-igényes processzus prioritása 1/f legyen, ahol *f* az utolsó időszeletből ténylegesen felhasznált hányad. Aki hamar blokkolódik, előre kerül.
- **Éheztetés** (*starvation*): az alacsony prioritású processzus a végtelenségig várhat. Ellenszerek:
  - **öregítés:** a várakozás arányában nő a prioritás,
  - a futó processzus prioritása óraütésenként csökken.
- **Prioritási osztályok:** az osztályok között prioritásos, az osztályon belül RR ütemezés. Ha egy osztály kiürül, a következő szint jön.
- **Statikus többszintű sorok** (SMQ): a processzus indításkor kap sort, és élete végéig ott marad. Ez éheztethet.
- **Visszacsatolt többszintű sorok** (MLFQ):
  - Az ábra az MLFQ egyik egyszerű változata. Más megvalósítások szintenként összesítik az elhasznált CPU-időt, így egy korai blokkolódás sem nullázza a keretet.
  - Aki **kihasználja** a teljes szeletét (CPU-igényes), **lejjebb** kerül, ahol **ritkábban fut, de nagyobb szeletet** kap. A CPU-igényes processzusnak kevesebb váltással jár, ha ritkán kap nagy szeletet, mint ha gyakran kapna kicsit. Ha viszont mindenki nagy szeletet kapna, romlana a válaszidő. Tanenbaum CTSS-példájában a szelet szintenként duplázódik (1, 2, 4, 8 egység).
  - Aki hamar **blokkolódik** (interaktív), fent marad.
  - Az éheztetést időszakos **prioritásemelés** (*boost*, mindenki vissza a legfelső sorba) akadályozza meg.

```mermaid
flowchart TB
    NEW["Új processzus"] --> Q0
    Q0["0. sor: legmagasabb prioritás<br/>időszelet = 1 egység, RR"] -- "kihasználta a szeletet" --> Q1
    Q1["1. sor: időszelet = 2 egység, RR"] -- "kihasználta a szeletet" --> Q2
    Q2["2. sor: időszelet = 4 egység<br/>(alul akár FCFS)"] -- "kihasználta: marad" --> Q2
    Q0 -- "előbb blokkolódott:<br/>marad a sorában" --> Q0
    BOOST["Időszakos prioritásemelés:<br/>mindenki vissza a 0. sorba"] -.-> Q0
```

*Mindig a legmagasabb nem üres sor processzusai futnak.*

### 4.6 Arányos ütemezés és mai általános célú ütemezők

- **Sorsjáték** (*lottery*): minden processzus **sorsjegyeket** kap, az ütemező véletlenszerűen húz.
  - Akinek a jegyek 20%-a az övé, hosszú távon a CPU-idő kb. 20%-át kapja.
  - Az együttműködő processzusok átadhatják egymásnak a jegyeiket. Például a kliens a szervernek, amíg az neki dolgozik.
- **Determinisztikus változat** (*stride scheduling*): mindenki a súlyával fordítottan arányos „lépésközzel” halad, és mindig a leghátsó fut.
- **Linux CFS** (2007-től, *Completely Fair Scheduler*):
  - minden feladatnak **virtuális futásideje** (*vruntime*) van, amely a nice-érték szerinti súllyal osztva nő,
  - a klasszikus CFS az ütemezhető feladatok közül a legkisebb virtuális futásidejűt részesíti előnyben,
  - Linux 6.6-ban kezdődött az átállás az **EEVDF** eljárásra. A részesedésük alapján jogosult feladatok közül a legkorábbi virtuális határidejűt választja. Ez méltányossági mérőszám, nem valós idejű határidő-garancia.
- **Windows:**
  - 32 prioritási szint, ebből 16–31 a valós idejű tartomány,
  - minden szinten RR,
  - bizonyos szálak például I/O befejezésekor ideiglenes prioritásemelést kaphatnak.

### 4.7 Valós idejű ütemezés

A valós idejű rendszer **helyessége az időzítéstől is függ**. Nem elég a jó eredmény, időben kell megadni.

- **Szigorú** (*hard*) valós idejű rendszer: a határidő elmulasztása hiba. Ilyen például a fékrendszer vagy a repülésirányítás.
- **Lágy** (*soft*) valós idejű rendszer: a határidő elmulasztása tűrhető, csak a minőség romlik.
- Az **események** periodikusak vagy aperiodikusak.
- Az **ütemező** lehet:
  - **statikus:** a döntések a futás előtt születnek, ehhez teljes előzetes ismeret kell,
  - **dinamikus:** a döntések futás közben születnek.
- A valósidejűséghez a programot rövid, előre ismert és megjósolható futásidejű processzusokra bontjuk.
- A valós idejű OS tipikusan kicsi, gyors kontextusváltású, rövid megszakítási idejű, és pontos időzítőket kezel.

Egy CPU-n *m* független, periodikus, megszakítható feladattal számolunk. A határidő a periódus vége, nincs blokkolás, a váltási költséget elhanyagoljuk. A $C_i$ legrosszabb futásidőt elosztjuk a $P_i$ periódussal, így megkapjuk az adott feladat processzorigényének arányát. Összegük legfeljebb 1 lehet.

$$U = \sum_{i=1}^{m} \frac{C_i}{P_i} \le 1.$$

| Algoritmus | Elv | Ütemezhetőségi feltétel (egy CPU, független, periodikus feladatok, határidő = periódus) |
|---|---|---|
| **RM** (*Rate Monotonic*, az előadásban **állandó arány algoritmus**) | **statikus** prioritás: minél rövidebb a periódus (nagyobb a gyakoriság), annál magasabb a prioritás, preemptív | **elégséges:** U ≤ $m(2^{1/m}-1)$. m = 3 esetén 0,780, m → ∞ esetén ln 2 ≈ 0,693. Ha U ennél nagyobb, válaszidő-elemzés dönt. |
| **EDF** (*Earliest Deadline First*, **legkorábbi határidő először**) | **dinamikus:** a legközelebbi abszolút határidejű fut | **szükséges és elégséges:** U ≤ 1 |
| **LLF** (*Least Laxity First*, **lazaságon alapuló algoritmus**) | a legkisebb **lazaságú** fut: lazaság = határidő − most − hátralévő futásidő | szintén optimális egy CPU-n, de sok váltást okoz, ha a lazaságok közel vannak egymáshoz |

**Számpélda (előadás).** P = 100, 200, 500 ms; C = 50, 30, 100 ms.

- U = 0,5 + 0,15 + 0,2 = **0,85 ≤ 1**, tehát **EDF-fel ütemezhető**.
- **RM-mel** a Liu–Layland-korlát (0,780) **nem dönti el**, mert 0,85 > 0,780. A válaszidő-elemzés szerint (az *i*. feladat válaszideje a saját futása és a nála gyakoribbak közbeékelődése) azonban ütemezhető:
  - R₁ = 50 ≤ 100,
  - R₂ = 30 + 50 = 80 ≤ 200,
  - R₃ = 100 + 4 · 50 + 2 · 30 = 360 ≤ 500.

**Honnan jön a 4 és a 2?** A harmadik feladat saját 100 ms-ából indulunk ki. Minden lépésben az eddigi időablakot elosztjuk a két gyakoribb feladat periódusával, és mindkét hányadost felfelé kerekítjük. Ennyi futásuk eshet az ablakba. Az új becslés $100+50\lceil R/100\rceil+30\lceil R/200\rceil$. Az eredmények 100 → 180 → 230 → 310 → 360 → 360 ms. Amikor már nem nő az érték, megvan a legrosszabb válaszidő. Ez itt a befejezésig tart, az 5. rész interaktív válaszideje viszont az első indulásig.

**Lazaság példa:** egy feladatnak 200 ms futás kell, és 250 ms-on belül el kell készülnie. A lazasága 50 ms: ennyit „késhet” az indulással.

### 4.8 Többprocesszoros és szálütemezés

- **Közös kész sor:** egyszerű és automatikusan kiegyensúlyozott, de a sor zárolása szűk keresztmetszet, és a szál magról magra vándorol. Az előadás két megközelítést különböztet meg. **Szimmetrikus** multiprocesszálásnál minden CPU saját ütemezővel választ a közös sorból, ehhez kölcsönös kizárás kell. **Aszimmetrikusnál** egyetlen kijelölt processzor ütemez és osztja szét a feladatokat, ami egyszerűbb adathozzáférést ad.
- **CPU-nkénti sorok:**
  - gyakori megoldás többmagos gépeken,
  - **affinitás:** a szál ott fusson, ahol a cache-ben az adatai vannak,
  - kell hozzá **terheléskiegyenlítés** (*push*/*pull migration*).
- **Csoportos ütemezés** (*gang scheduling*): az egymással sokat kommunikáló szálak egyszerre, különböző magokon fussanak.
- **Szálak ütemezése:**
  - **kernelszálaknál** a kernel közvetlenül a szálakat ütemezi,
  - **felhasználói szálaknál** a futtatókörnyezet a rendelkezésére álló kernelszálakra osztja ki a munkát. Sok az egyhez leképezésnél egyetlen kernelszálon váltogatja a felhasználói szálakat.
- **Heterogén rendszerekben** a processzorok különböznek. Az előadás példájában eltér az utasításkészlet, így egy program csak bizonyos CPU-n futhat. Mai gépeken gyakoribb az azonos utasításkészletű nagy és kis teljesítményű magok keverése. Itt a feladatot a megfelelő magtípusra kell elhelyezni.

## 5. Számpéldák

### 5.1 Ugyanaz a terhelés FCFS, SJF és RR mellett

Egymagos gép, nincs I/O és a kontextusváltás idejét elhanyagoljuk. A, B és C a 0. időpontban érkezik ebben a sorrendben, CPU-igényük 6, 2 és 2 időegység.

| Eljárás | Futási sorrend időpontokkal | Átlagos átfutás | Átlagos várakozás | Átlagos válaszidő |
|---|---|---:|---:|---:|
| FCFS | A 0–6, B 6–8, C 8–10 | 8 | 14/3 | 14/3 |
| SJF | B 0–2, C 2–4, A 4–10 | 16/3 | 2 | 2 |
| RR, kvantum = 2 | A 0–2, B 2–4, C 4–6, A 6–10 | 20/3 | 10/3 | 2 |

RR-ben A a 6. időponttól egyedül marad, így egymás után két szeletet kaphat. Átlagosan az SJF adja itt a legrövidebb átfutást, de A első futása RR-nél már a 0. pillanatban megkezdődik. Ha B csak az 1. időpontban érkezne és C nem lenne, az **SRTF** ott megszakítaná A-t, mert B-nek 2, A-nak 5 egység van hátra.

### 5.2 Eltérő érkezési idők – mind a hat algoritmus

| Processzus | Érkezés | CPU-igény | Prioritás (1 = legmagasabb) |
|---|---|---|---|
| P1 | 0 | 8 | 2 |
| P2 | 1 | 4 | 3 |
| P3 | 2 | 9 | 1 |
| P4 | 3 | 5 | 4 |

```mermaid
---
config:
  gantt:
    displayMode: compact
---
gantt
    title Ütemezések (vízszintesen az idő, 0–26)
    dateFormat ss
    axisFormat %S
    section FCFS
    P1 :t0, 00, 08
    P2 :t1, 08, 12
    P3 :t2, 12, 21
    P4 :t3, 21, 26
    section SJF
    P1 :t4, 00, 08
    P2 :t5, 08, 12
    P4 :t6, 12, 17
    P3 :t7, 17, 26
    section SRTF
    P1 :t8, 00, 01
    P2 :t9, 01, 05
    P4 :t10, 05, 10
    P1 :t11, 10, 17
    P3 :t12, 17, 26
    section Prioritás (preemptív)
    P1 :t13, 00, 02
    P3 :t14, 02, 11
    P1 :t15, 11, 17
    P2 :t16, 17, 21
    P4 :t17, 21, 26
    section Prioritás (nem preemptív)
    P1 :t26, 00, 08
    P3 :t27, 08, 17
    P2 :t28, 17, 21
    P4 :t29, 21, 26
    section RR q=4
    P1 :t18, 00, 04
    P2 :t19, 04, 08
    P3 :t20, 08, 12
    P4 :t21, 12, 16
    P1 :t22, 16, 20
    P3 :t23, 20, 24
    P4 :t24, 24, 25
    P3 :t25, 25, 26
```

| Algoritmus | Futási sorrend | Átl. várakozás | Átl. átfutás | Átl. válaszidő |
|---|---|---:|---:|---:|
| FCFS | P1 0–8, P2 8–12, P3 12–21, P4 21–26 | 8,75 | 15,25 | 8,75 |
| SJF (nem preemptív) | P1 0–8, P2 8–12, P4 12–17, P3 17–26 | 7,75 | 14,25 | 7,75 |
| **SRTF** | P1 0–1, P2 1–5, P4 5–10, P1 10–17, P3 17–26 | **6,5** | **13** | **4,25** |
| Prioritásos, nem preemptív | P1 0–8, P3 8–17, P2 17–21, P4 21–26 | 10 | 16,5 | 10 |
| Prioritásos, preemptív | P1 0–2, P3 2–11, P1 11–17, P2 17–21, P4 21–26 | 10,75 | 17,25 | 8,5 |
| RR, q = 4 | P1 0–4, P2 4–8, P3 8–12, P4 12–16, P1 16–20, P3 20–24, P4 24–25, P3 25–26 | 11,75 | 18,25 | 4,5 |

**Tanulság:**

- Az **SRTF** adja a legkisebb átlagos várakozást. Ez ebben a modellben bizonyíthatóan a minimum, de csak a futásidők ismeretében érhető el.
- A **prioritásos** változatokban P4 csak a 21. időpontban indul. A 3. időpontban érkezett, így 18 egységet várt. A preemptív változatban a kiemelt P3 az érkezésekor azonnal futhat.
- A táblázatban **SRTF** mellett legkisebb az átlagos első válaszidő is. Az első indulások P1–P4 sorrendben 0, 1, 17 és 5. Az érkezéseket levonva az átlag (0 + 0 + 15 + 2) / 4 = **4,25**. Az **RR** 4-es kvantummal 4,5-es átlagot ad, viszont legfeljebb 9-et várnak az első indulásig. Ha a kvantum 2, az első indulások 0, 2, 4 és 8, az átlagos válaszidő 2. A váltások idejét itt elhanyagoltuk.
- RR-ben az az egyezmény, hogy az újonnan érkezők a kvantumát lejárató processzus **elé** kerülnek a sorban.

### 5.3 Az előadás példája

Az `OS_2016_17_tavasz_EA04_utemezes.pdf` 52–61. diáján a feladatok érkezése és CPU-igénye P1 0/14, P2 7/8, P3 11/36, P4 20/10. Az RR-kvantum 10. A diák befejezési időpontként az utolsó foglalt időegységet írják (P1: 0–13). Az alábbi táblázat a jegyzet többi részéhez igazodva félig nyitott intervallumokat használ (P1: 0–14).

| Algoritmus | Futási sorrend | Várakozás P1–P4 | Átl. várakozás |
|---|---|---|---:|
| FCFS | P1 0–14, P2 14–22, P3 22–58, P4 58–68 | 0, 7, 11, 38 | 56/4 = **14** |
| SJF | P1 0–14, P2 14–22, P4 22–32, P3 32–68 | 0, 7, 21, 2 | 30/4 = **7,5** |
| RR, q = 10 | P1 0–10, P2 10–18, P1 18–22, P3 22–32, P4 32–42, P3 42–68 | 8, 3, 21, 12 | 44/4 = **11** |

Az SJF a 14. időpontban a várakozó P2 és P3 közül a rövidebb P2-t, a 22.-ben P3 és P4 közül P4-et választja. RR-ben P4 a 20. időpontban érkezik, így a 32. időpontban, P3 első szelete után következik. A 42. időponttól már csak P3 fut, három további szeletben. Az SRTF itt ugyanazt adja, mint az SJF: amikor P2 megérkezik, P1-nek 7 egység van hátra, P2-nek 8.

## 6. Összehasonlítás

| Algoritmus | Preemptív? | Futásidő ismerete kell? | Éheztetés? | Erőssége | Gyengesége | Jellemző terület |
|---|---|---|---|---|---|---|
| FCFS | nem | nem | nem | egyszerű, kiszámítható | konvojhatás, rossz válaszidő | kötegelt, sorok alja |
| SJF | nem | **igen** (vagy becslés) | **igen** | minimális átlagos várakozás egyidejű érkezésnél | hosszú munkák várnak, előrejelzés kell | kötegelt |
| SRTF | igen | **igen** | **igen** | minimális átlagos várakozás | becslés, sok váltás, éheztetés | kötegelt |
| RR | igen | nem | nem | jó válaszidő, pártatlan | a kvantum hangolása, nagy átlagos átfutás | interaktív, időosztás |
| Prioritásos | mindkettő | nem | **igen** (öregítés kell) | a fontos feladat előre kerül | éheztetés, prioritásinverzió | általános, valós idejű |
| MLFQ | igen | nem (viselkedésből tanul) | tartós háttérbe szorulás ellen időszakos prioritásemelés | interaktív gyors, CPU-igényes is halad | sok paraméter, kijátszható | általános célú OS |
| Garantált / sorsjáték / klasszikus CFS | jellemzően igen | nem | sorsjátékban nincs véges várakozási garancia | arányos részesedés | rövid távon ingadozhat | általános célú |
| RM | igen | prioritáshoz periódus, vizsgálathoz futásidő is | — | rögzített prioritás | az egyszerű korlát csak elégséges feltétel | periodikus feladatok |
| EDF / LLF | igen | EDF-hez határidő, LLF-hez hátralévő idő is | — | a 4.7. rész feltételeivel akár 100% kihasználtság | túlterheléskor lehet határidő-túllépés | valós idejű rendszerek |

## 7. Gyakori tévedések

Ezek az örökölt jegyzetekben is előfordulnak.

- **„Minden megszakítás preempció.”** Az időzítő vagy az eszköz megszakítása után az eredeti feladat is folytatódhat. Preempciókor a még futásra kész feladat helyett másik kapja a CPU-t.
- **„Az SJF bizonyíthatóan optimális.”** Csak akkor, ha **minden munka egyszerre áll rendelkezésre**, és a futásidők ismertek. Később érkező rövid munkáknál az SRTF jobb (lásd 5.2: 7,75 és 6,5).
- **„SRTF: megvizsgálja, hogy a hátralévő idő kisebb-e, mint az új folyamat CPU-igénye.”** A helyes összevetés: az **új** processzus teljes igénye kisebb-e, mint a **futó** processzus **hátralévő** ideje. Ha igen, átveszi a CPU-t.
- **„RR: ha a CPU-löket kisebb az időszeletnél, akkor a futó folyamat időszelete újraindul.”** Ha a processzus a szelet vége előtt blokkolódik vagy kilép, **lemond a CPU-ról**, és a **következő** processzus kap egy teljes, új szeletet.
- **„MLFQ – öregítéses technika: ha elhasználja a szeletét, lejjebb kerül.”** A lejjebb sorolás a **büntetés** (a CPU-igényes processzusoké). Az **öregítés** ennek ellentéte: a sokat várakozó processzus prioritásának **emelése** az éheztetés ellen. (Tanenbaum az exponenciális átlagolásos becslést is „öregedésnek” hívja, ez egy harmadik jelentés.)
- **„A WFQ előnyös valós idejű rendszerekben.”** A súlyozott méltányos sorbaállítás **arányos** részesedést ad, **határidőt nem garantál**. Valós idejű feladatokhoz RM vagy EDF kell. A WFQ eredetileg hálózati csomagütemező.
- **„Valós idejű rendszer: a parancsokat a kiadás idejében hajtja végre.”** A valós idejűség nem „azonnalit” jelent, hanem **kiszámíthatót és határidőre készet**. Egy 100 ms-os határidő is valós idejű, ha garantáltan teljesül.
- **„Multiprogramozásnál a gép valójában szigorúan egymás utáni sorrendben dolgozik.”** Egy magon igen, de a CPU közben párhuzamosan dolgozik az I/O-eszközökkel és a DMA-val, és ebből jön a nyereség. Több magon a processzusok valóban egyszerre futnak.
- **„A szál nyilvántartásához elég a PC és a regiszterek.”** A **saját verem** (és a szálállapot) is kell, enélkül a függvényhívások összekeverednének.
- **„A Blokkolt → Futó átmenet közvetlen.”** Nincs ilyen: az esemény után a processzus **futásra kész** lesz, és csak az ütemező döntése után fut.

## Szóbeli próba

1. Mi a multiprogramozás lényege, és miért nő tőle a CPU kihasználtsága? Számold ki *p* = 0,8 és *n* = 4 mellett.
2. Mi van a PCB-ben? Mi történik egy kontextusváltás során, és miért költséges?
3. Rajzold fel az ötállapotú modellt az átmenetekkel. Miért nincs Blokkolt → Futó átmenet? Mire jó a felfüggesztett állapot?
4. Hogyan jön létre egy processzus UNIX-ban (`fork`, `exec`, `wait`)?
5. Hasonlítsd össze a processzust és a szálat. Mi közös és mi saját egy szálnak?
6. Mi a különbség a felhasználói és a kernelszintű szálak között? Mi történik blokkoló rendszerhíváskor?
7. Mi a preemptív és a nem preemptív ütemezés? Mikor kell feltétlenül ütemezni?
8. Milyen mérőszámokkal hasonlítjuk az algoritmusokat, és milyen célok fontosak kötegelt, interaktív és valós idejű rendszerben?
9. Mondd végig az FCFS, SJF, SRTF és RR algoritmust az 5.2 példáján. Melyik adja a legkisebb átlagos várakozást, és melyik a legjobb válaszidőt?
10. Miért optimális az SJF egyidejű érkezésnél? Hogyan becsüljük a következő CPU-löketet?
11. Hogyan válasszuk meg az RR időszeletét? Mi történik túl kicsi és túl nagy szeletnél?
12. Hogyan működik a visszacsatolt többszintű sor? Mi az éheztetés, és mi az öregítés?
13. Mi a sorsjáték-ütemezés, és hogyan kapcsolódik a Linux CFS-hez?
14. Mi az RM, az EDF és az LLF? Ütemezhető-e a P = 100, 200, 500 és C = 50, 30, 100 feladathalmaz?

**Szóbeli sorrend.** Multiprogramozás és időosztás → állapotábra az I/O-példával → processzus és szál közös és saját adatai → preempció és mérőszámok → három algoritmus összehasonlítása a példa alapján → prioritásos és valós idejű módszerek.

## Források

- [Hivatalos tételsor](../../README.md#netcomp) – `netcomp-2022-hu-221024020330.pdf`, NETCOMP-2022-8. Összevetéshez `8_NETCOMP-2022-8.pdf`, 1–6. o., valamint `8_2022.docx`.
- `OS_2016_17_tavasz_EA02_proc.pdf` – 75–79., 96–107. o. (multiprogramozás, állapotok, PCB).
- `OS_2016_17_tavasz_EA03_szalak_IPC.pdf` – 16–19., 26–31. o. (szálak, megosztás és blokkolás).
- `OS_2016_17_tavasz_EA04_utemezes.pdf` – 6–17., 22–35., 39–47., 49–63. o. A periódusok és futásidők a 43. oldali példából, az 5.3 példája az 52–61. oldalról származik.
- [Linux EEVDF](https://docs.kernel.org/scheduler/sched-eevdf.html), [OSTEP – ütemezés](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf), [OSTEP – MLFQ](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched-mlfq.pdf), [Linux fork](https://man7.org/linux/man-pages/man2/fork.2.html), [Windows-prioritások](https://learn.microsoft.com/en-us/windows/win32/procthread/scheduling-priorities).
- [Buttazzo – RM és EDF összehasonlítása, a legrosszabb válaszidő iterációja](https://www.iris.santannapisa.it/retrieve/dd9e0b31-be44-709e-e053-3705fe0a83fd/rtsj05-rmedf.pdf#page=9).
