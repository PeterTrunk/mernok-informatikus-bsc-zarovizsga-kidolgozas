# NETCOMP-2022-8 – Multiprogramozás, processzusok, szálak és ütemezés

## 1. Multiprogramozás

A multiprogramozás során több program végrehajtása haladhat ugyanabban az időszakban. Ha az egyik háttértárra vár, a processzor másik futásra kész feladatot kap. Így a CPU és az I/O-eszközök kihasználtsága javulhat. **Konkurens** végrehajtáskor a feladatok előrehaladása átfedésben van. Egy mag egyetlen hardveres szálán a végrehajtás váltakozik, több magon valódi **párhuzamosság** is lehet. Az **időosztás** a CPU-időt úgy osztja meg, hogy az interaktív feladatok hamar reagálhassanak, például időzítővel megszakítható időszeletekben.

## 2. Processzusok és állapotok

A **program** az utasítások és adatok leírása. A **processzus** ennek futó példánya, saját virtuális címtérrel és erőforrásokkal. Ugyanaz a program többször is elindítható. Az operációs rendszer a processzusleíróban (**PCB**, Process Control Block) tart nyilván például azonosítót, állapotot, erőforrásokat és ütemezési adatokat. Többszálú folyamatnál az egyes szálak mentett regiszterei és utasításszámlálói szálanként külön nyilvántartásba kerülnek. **Kontextusváltásnál** az operációs rendszer elmenti az egyik végrehajtási egység állapotát és visszatölti a másikét. Az ütemező kiválasztja a következőt, a diszpécser átadja neki a CPU-t.

| Modell | Állapotok és szerepük |
|---|---|
| Kétállapotú | Futó és nem futó. Az utóbbi egy csoportba teszi a futásra kész és az eseményre váró feladatokat. |
| Háromállapotú | Futó, futásra kész (ready), blokkolt (blocked). A CPU ütemezője a futásra készek közül választ. |
| Ötállapotú | Az előző három mellé új (new) és befejezett (terminated) kerül. Külön látszik a futásra bocsátás és a kilépés. |
| Felfüggesztéssel bővített | A futásra kész és a blokkolt állapotnak lehet felfüggesztett párja. Például memórianyomás miatt a rendszer a feladatot ideiglenesen kivonhatja a közvetlenül ütemezhető folyamatok közül. |

| Átmenet | Kiváltó ok |
|---|---|
| Új → kész | A rendszer befogadja a feladatot. |
| Kész → futó | A kiválasztott feladat megkapja a CPU-t. |
| Futó → kész | Lejár az időszelet, magasabb prioritású feladat veszi át a CPU-t, vagy a szál átadja a vezérlést. |
| Futó → blokkolt | A folytatáshoz például I/O-befejezésre vár. |
| Blokkolt → kész | Megérkezik a várt esemény. Az ütemező dönti el, mikor futhat. |
| Futó → befejezett | A feladat kilép. |

**Példa.** A szerkesztő mentést kér és vár a háttértárra. Eközben a CPU a böngésző egyik szálát futtatja. A mentés befejezésekor a szerkesztő szála futásra kész lesz. Ha az ütemező őt választja, folytatódik a futása.

## 3. Processzus és szál

| Tulajdonság | Processzus | Szál |
|---|---|---|
| Szerep | Erőforrások és végrehajtási környezet csoportosítása | Önálló végrehajtási útvonal egy processzuson belül |
| Memória | Általában saját virtuális címtér | Az ugyanabba a processzusba tartozó szálakkal közös kód, globális adat és heap |
| Saját állapot | Például azonosító, címtér és nyitott fájlok nyilvántartása | Saját utasításszámláló, regiszterek, verem és szálállapot |
| Adatcsere | Például csővezetéken, üzenettel vagy megosztott memóriával | Közös változókon is, megfelelő szinkronizációval |
| Váltás | Címtérváltással is járhat | Azonos processzuson belül a címtér közös, ezért a váltás gyakran olcsóbb |

Több szál javíthatja a válaszkészséget. Az egyik kezelheti a felületet, miközben a másik adatot tölt be. A közös memória miatt ugyanazt az adatot két szál egyszerre módosíthatja, ami versenyhelyzethez vezethet. Külön processzusok között erősebb az izoláció. Kernelszálaknál a kernel külön végrehajtási egységeket ütemez. Tisztán felhasználói szintű szálaknál a futtatókörnyezet saját szálakat oszt be az alatta rendelkezésre álló kernel-végrehajtási egységekre.

## 4. Ütemezés

A **hosszú távú** ütemezés feladatokat bocsáthat be a rendszerbe. A **középtávú** ütemezés felfüggeszthet vagy visszaengedhet feladatokat. A **rövid távú CPU-ütemező** a futásra kész egységek közül választ. **Preemptív** ütemezéskor az operációs rendszer a futó feladattól visszaveheti a CPU-t, például időzítő vagy sürgősebb feladat miatt. **Nem preemptív** ütemezéskor a futó feladat fut, amíg befejeződik, blokkolódik vagy önként átadja a CPU-t.

Az **átfutási idő** a beérkezéstől a befejezésig tart. A CPU-ütemezés **válaszideje** itt a beérkezéstől az első CPU-ra kerülésig eltelt idő. A **várakozási idő** a kész sorban töltött összes idő. Az **áteresztőképesség** az egységnyi idő alatt befejezett feladatok száma. A célok terhelésfüggők. Kötegelt munkánál az átfutás és az áteresztés, interaktív munkánál a gyors első reakció és a méltányos CPU-megosztás, valós idejű rendszernél pedig a határidő számít.

| Algoritmus | Választás | Előny és korlát |
|---|---|---|
| FCFS / FIFO | A kész sor eleje, nem preemptív. | Egyszerű, de egy hosszú feladat feltarthat sok rövidet (konvojhatás). |
| SJF | A legrövidebb ismert vagy becsült CPU-szakasz, nem preemptív. | Egyidejű érkezés és ismert futásidők mellett minimalizálja az átlagos várakozást az egyszerű egymagos modellben. A hosszú munkák tartósan várhatnak. |
| SRTF | A legkisebb hátralévő CPU-idő, preemptív. | Az új rövid feladat átveheti a CPU-t. Becslésre szorul és éheztetés is előfordulhat. |
| Round Robin | A sor elején lévő feladat egy időkvantumot kap. | Jó válaszkészség. Kis kvantumnál sok váltás, nagynál FCFS-szerű viselkedés. |
| Prioritásos | A legmagasabb prioritású kész feladat fut. Mindkét megszakítási változata létezik. | A fontos feladat előre kerül. Az éheztetést csökkentheti az öregítés, vagyis a várakozók prioritásának emelése. |
| Többszintű sorok / MLFQ | Több sor külön szabályokkal. Visszacsatolás esetén a feladat viselkedése alapján sort válthat. | Az interaktív feladatok gyorsan reagálhatnak. Az alacsonyabb sorok éheztetését például időszakos prioritásemelés mérsékelheti. |
| Arányos / sorsjáték | Súly szerint oszt erőforrást. Sorsjátéknál a jegyek arányában nő a kiválasztás esélye. | A kívánt részesedés hosszabb távon közelíthető, az egyes időpontokban eltérhet. |
| RM / EDF / LLF | RM: rövidebb periódushoz magasabb rögzített prioritás. EDF: legközelebbi abszolút határidő. LLF: legkisebb lazaság (határidő − most − hátralévő futás). | A határidők teljesíthetőségét a feladatok futási ideje, periódusa és a rendszer feltételei alapján kell vizsgálni. |

**Round Robin szabály.** Ha lejár a kvantum és a feladat még futásra kész, visszakerül a kész sor végére. Ha hamarabb befejeződik vagy blokkolódik, a következő kész feladat megkaphatja a CPU-t. A **szigorú valós idejű** feladatnál a határidő elmulasztása rendszerhibának minősülhet. **Lágy valós idejű** esetben romlik a szolgáltatás minősége, például egy képkocka kimarad.

### Ugyanaz a terhelés FCFS, SJF és RR mellett

Egymagos gép, nincs I/O és a kontextusváltás idejét elhanyagoljuk. A, B és C a 0. időpontban érkezik ebben a sorrendben, CPU-igényük 6, 2 és 2 időegység.

| Eljárás | Futási sorrend időpontokkal | Átlagos átfutás | Átlagos válaszidő |
|---|---|---:|---:|
| FCFS | A 0–6, B 6–8, C 8–10 | 8 | 14/3 |
| SJF | B 0–2, C 2–4, A 4–10 | 16/3 | 2 |
| RR, kvantum = 2 | A 0–2, B 2–4, C 4–6, A 6–10 | 20/3 | 2 |

RR-ben A a 6. időponttól egyedül marad, így egymás után két szeletet kaphat. Átlagosan az SJF adja itt a legrövidebb átfutást, de A első futása RR-nél már a 0. pillanatban megkezdődik. Ha B csak az 1. időpontban érkezne és C nem lenne, az **SRTF** ott megszakítaná A-t, mert B-nek 2, A-nak 5 egység van hátra.

**Szóbeli sorrend.** Multiprogramozás és időosztás → állapotábra az I/O-példával → processzus és szál közös és saját adatai → preempció és mérőszámok → három algoritmus összehasonlítása a példa alapján → prioritásos és valós idejű módszerek.

## Források

- [Hivatalos NETCOMP-tételsor](../../README.md#netcomp)
- Arpaci-Dusseau és Arpaci-Dusseau, Operating Systems: Three Easy Pieces – [CPU-ütemezés](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf), [MLFQ](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched-mlfq.pdf)
