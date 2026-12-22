# NETCOMP-2022-9 – A holtpont: feltételei, következményei és kezelése

> Ismertesse mi az a holtpont, milyen feltételei vannak a kialakulásának, milyen problémákat eredményez. Ismertesse a probléma megoldásának különböző megoldásait!

**A felelet váza:**

1. erőforrások és használatuk (kérés, használat, elengedés);
2. a holtpont definíciója, egy kétfolyamatos példa;
3. a **négy Coffman-feltétel**;
4. az erőforrás-foglalási gráf;
5. a holtpont okozta problémák, a rokon jelenségek (éheztetés, livelock);
6. a négy stratégia:
   - strucc,
   - **észlelés és helyreállítás**: Coffman-féle detektáló algoritmus, feloldás,
   - **megelőzés**: egy-egy feltétel kiiktatása,
   - **elkerülés**: biztonságos állapot, **bankár algoritmus**;
7. összehasonlítás, klasszikus példák.

## 1. Erőforrások

**Erőforrás** minden, amit egy időben csak korlátozott számú (gyakran egyetlen) folyamat használhat. Ilyen egy hardvereszköz (nyomtató, szalagos egység), egy adatbázisrekord, egy rendszertábla bejegyzése vagy egy zár (mutex).

| Szempont | Fajták | Példa |
|---|---|---|
| Példányszám | **Egypéldányos:** a típusnak egyetlen példánya van. | egy rajzgép, egy rendszertábla, egy adott mutex |
| | **Többpéldányos:** több, egyenértékű példány van, a folyamatnak mindegy, melyiket kapja. | memórialapok, egyforma nyomtatók, lemezterület |
| Elvehetőség | **Elvehető** (*preemptable*): kár nélkül elvehető a birtokosától, majd később visszaadható. | CPU, memória (kicserélhető a lemezre) |
| | **Nem elvehető** (*non-preemptable*): az elvétel a munka elrontásával jár. | CD-író írás közben, nyomtató nyomtatás közben, egy zár a kritikus szakasz közepén |

Az erőforrás-holtpont szempontjából az számít, hogy a rendszer a várakozás közben **biztonságosan vissza tudja-e venni** valamelyik szükséges erőforrást. Az időszelet lejárta a CPU-t felszabadítja, a folyamat által birtokolt zárakat viszont a folyamat továbbra is megtartja.

A folyamat egy erőforrást **három lépésben** használ:

1. **kérés** (igénylés): ha az erőforrás foglalt, a kérő **blokkolódik**, vagy hibakódot kap és később újrapróbálja;
2. **használat**;
3. **elengedés** (felszabadítás).

## 2. Mi a holtpont?

**Definíció (Tanenbaum):** a folyamatok egy *H* halmaza **holtpontban van**, ha *H* minden folyamata olyan **eseményre vár**, amelyet **csak egy másik *H*-beli folyamat** tudna előidézni. Az esemény többnyire egy erőforrás elengedése.

A résztvevők közül egyik sem tudja előidézni a továbbhaladáshoz szükséges eseményt. **Külső beavatkozás nélkül** az érintett műveletek elakadnak.

- A holtpont kialakulása **függhet az ütemezéstől**. Ugyanaz a program sokszor hibátlanul lefut, és csak bizonyos **ütemezési sorrendnél** akad el. Ezért nehéz tesztelni és reprodukálni.
- A holtpontban lévő folyamatok mellett a **többi folyamat futhat tovább**. A rendszer csak akkor fagy le teljesen, ha egy fontos erőforrás vagy az összes folyamat érintett.

**Kétfolyamatos példa.** P1 és P2 is két zárat használ, de **fordított sorrendben** foglalja le őket:

| P1 | P2 |
|---|---|
| lefoglal(A) | lefoglal(B) |
| lefoglal(B) | lefoglal(A) |
| … használja A-t és B-t … | … használja A-t és B-t … |
| elenged(B), elenged(A) | elenged(A), elenged(B) |

Ha P1 egyedül végigfut, majd P2 jön, nincs gond. Ha viszont a két első lépés **átlapolódik**, holtpont alakul ki:

```mermaid
sequenceDiagram
    participant P1
    participant A as A zár
    participant B as B zár
    participant P2
    P1->>A: lefoglal(A)
    A-->>P1: megkapta
    P2->>B: lefoglal(B)
    B-->>P2: megkapta
    P1->>B: lefoglal(B)
    Note over P1,B: P1 blokkolódik:<br/>B-t P2 tartja
    P2->>A: lefoglal(A)
    Note over A,P2: P2 blokkolódik:<br/>A-t P1 tartja
    Note over P1,P2: HOLTPONT: mindkettő a másikra vár, örökké
```

**Az előadás példája:** 64 MB memória, két 64 MB-os folyamat (A és B) és egy nyomtató.

1. A megkapja a nyomtatót, és elkezdi kimásolni a nyomtatandó adatot.
2. Lejár az időszelete, és **kicserélik** a lemezre.
3. B betöltődik, és a nyomtatót kéri.

Az A folyamat a nyomtatót tartja, és a memóriára vár. B a memóriát tartja, és a nyomtatóra vár. **Mi dönti el, hogy ez holtpont-e?** A 33. dia példája akkor ad tartós holtpontot, ha B memóriája a várakozás alatt foglalt marad, és A csak ennek felszabadulásával folytathatja a nyomtatást. Ha a rendszer B-t is ki tudja cserélni lemezre, visszatöltheti A-t. Így A befejezheti a nyomtatást, majd B is sorra kerülhet. Ez a 32. dián szereplő elvehetőség jelentősége.

## 3. A kialakulás feltételei (Coffman és társai, 1971)

Erőforrás-holtpont csak akkor alakulhat ki, ha **mind a négy feltétel egyszerre** teljesül:

| # | Feltétel | Jelentése |
|---|---|---|
| 1 | **Kölcsönös kizárás** (*mutual exclusion*) | Van olyan erőforrás, amelyet egyszerre csak egy folyamat használhat. A többinek várnia kell. |
| 2 | **Foglalva várakozás** (*hold and wait*) | Van olyan folyamat, amely erőforrást tart lefoglalva, **miközben** egy másikra vár. |
| 3 | **Megszakíthatatlanság** (*no preemption*) | Az erőforrást nem lehet elvenni a birtokosától. Csak ő maga engedheti el. |
| 4 | **Körkörös várakozás** (*circular wait*) | Két vagy több folyamat **zárt láncot** alkot, amelyben mindegyik a láncban következő által tartott erőforrásra vár. |

- A kétzáras példában mindkét zár kizárólagos, mindkét folyamat egy zárat tart a másikra várva, a rendszer egyiket sem veheti el biztonságosan, és P1 → P2 → P1 várakozási kör jön létre.
- A négy feltétel **szükséges** (a 36. dia címe is így nevezi őket). Ha bármelyik feltételt kizárjuk, megelőzzük az erőforrás-holtpontot. **A gráfbeli körből** akkor következik biztosan holtpont a szokásos blokkoló modellben, ha a körben szereplő minden erőforrástípus egypéldányos. Több példánynál egy körön kívüli folyamat is felszabadíthat megfelelő példányt.
- Coffman a holtpontot erőforrásokra fogalmazta meg. Ugyanez a minta jelenik meg **kommunikációs holtpontnál** (két folyamat egymás üzenetére vár), és a hétköznapokban is: négy autó egy jobbkézszabályos kereszteződésben.

## 4. Az erőforrás-foglalási gráf (Holt, 1972)

Irányított gráf, kétféle csúccsal:

- **kör** = folyamat, **négyzet** = erőforrás (a négyzetben pöttyök a példányok),
- **erőforrás → folyamat** él: a folyamat **birtokolja** az erőforrást (egy példányát),
- **folyamat → erőforrás** él: a folyamat **kéri** és **várja** az erőforrást.

```mermaid
flowchart LR
    P1((P1)) -. "kéri" .-> R2["R2"]
    R2 -- "birtokolja" --> P2((P2))
    P2 -. "kéri" .-> R1["R1"]
    R1 -- "birtokolja" --> P1
    P3((P3)) -. "kéri" .-> R1
    classDef res fill:#e8eaf6,stroke:#3949ab,color:#000
    classDef dead fill:#f8d7da,stroke:#c0392b,color:#000
    class R1,R2 res
    class P1,P2 dead
```

*Kör: P1 → R2 → P2 → R1 → P1. Mindkét erőforrás egypéldányos, ezért P1 és P2 holtpontban van. P3 nincs a körben, de mivel R1-re vár, ő is örökre elakad.*

**Kör ⇔ holtpont?**

- **Egypéldányos** erőforrásoknál a kör **szükséges és elégséges**: ha van kör, van holtpont. Ilyenkor elég a **várakozási gráf** (*wait-for graph*): az erőforrás-csúcsokat kihagyjuk, Pi → Pj azt jelenti, hogy Pi Pj-re vár. Ebben egy mélységi kereséssel kört keresünk.
- **Többpéldányos** erőforrásoknál a kör **csak szükséges**:

```mermaid
flowchart LR
    P1((P1)) -. kéri .-> R1["R1 (2 példány)"]
    R1 -- birtokolja --> P2((P2))
    R1 -- birtokolja --> P3((P3))
    P3 -. kéri .-> R2["R2 (2 példány)"]
    R2 -- birtokolja --> P1
    R2 -- birtokolja --> P4((P4))
    classDef res fill:#e8eaf6,stroke:#3949ab,color:#000
    class R1,R2 res
```

*Van kör: P1 → R1 → P3 → R2 → P1. Holtpont mégsincs. P2 és P4 nem vár semmire. Ha P4 végez, elengedi R2 egyik példányát, azt P3 megkapja, végez, és felszabadítja R1-et P1 számára (Silberschatz példája). Többpéldányos esetben ezért a **detektáló algoritmus** kell (6. fejezet).*

**Az előadás példája az ütemezés szerepére** (Tanenbaum). Három folyamat és három erőforrás:

- A az R-t és az S-t,
- B az S-t és a T-t,
- C a T-t és az R-t kéri.

Egy szerencsétlen sorrend holtponthoz vezet: A kéri R-t, B kéri S-t, C kéri T-t, A kéri S-t, B kéri T-t, C kéri R-t. Ekkor kör alakul ki: A → S → B → T → C → R → A.

Ha az OS tudja, mi fog következni, **B-t későbbre ütemezi**:

1. A kéri R-t, C kéri T-t, A kéri S-t, C kéri R-t (C blokkolódik),
2. A elengedi R-t és S-t,
3. C megkapja R-t, és végez,
4. B ezután akadálytalanul fut.

Nincs holtpont. Ez az elkerülés alapötlete.

## 5. Milyen problémákat okoz?

- **A folyamatok megmerevednek:** a holtpontban lévők soha nem fejeződnek be. Az általuk nyújtott **szolgáltatás kiesik**, például egy szerver nem válaszol.
- **Erőforrás-pazarlás:** a lefoglalt erőforrások (memória, eszközök, zárak) **használatlanul** állnak, és mások elől is el vannak zárva.
- **Továbbterjedés:** aki egy holtpontos folyamat erőforrására vár, szintén elakad. A „fagyás” lassan szétterjedhet, és a teljesítmény romlik.
- **Teljes leállás** is előfordulhat, ha például a rendszer működéséhez szükséges központi zár marad foglalt.
- **Külső beavatkozás kell:**
  - folyamatok leállítása vagy erőforrások elvétele, ami **munka- és adatvesztéssel** járhat,
  - vagy újraindítás.
- **Nehéz reprodukálni**, ha a hibát csak bizonyos végrehajtási sorrendek váltják ki.

**Rokon jelenségek** (nem holtpontok, de gyakran összekeverik őket):

| Jelenség | Mi történik? | Fut a folyamat? | Példa |
|---|---|---|---|
| **Holtpont** (*deadlock*) | A résztvevők egymásra várnak, a várt események elmaradnak. | Blokkoló zárnál alszik, aktív várakozásnál CPU-időt is fogyaszthat. | Két zár fordított sorrendben. |
| **Livelock** | **Folyamatosan aktívak**, de csak egymásra reagálnak, **nincs előrehaladás**. | igen, de hiába | két ember a folyosón egyszerre lép félre ugyanarra; „elengedem és újrapróbálom” ciklusok azonos ütemben |
| **Éheztetés** (*starvation*) | Mások haladnak, egy résztvevő tartósan elesik a szükséges erőforrástól. | Futhat is, például ismételten lemarad egy zár megszerzéséről. | Alacsony prioritás vagy igazságtalan zár. Segíthet az öregítés vagy a FIFO-sorrend. |

## 6. A kezelés stratégiái

```mermaid
flowchart TB
    H["Holtpontkezelés"] --> S1["1. Strucc algoritmus<br/>figyelmen kívül hagyjuk"]
    H --> S2["2. Észlelés és helyreállítás<br/>hagyjuk kialakulni, felismerjük, feloldjuk"]
    H --> S3["3. Védekezés a kialakulás ellen"]
    S3 --> M["3a. Megelőzés<br/>strukturálisan lehetetlenné tesszük:<br/>egy Coffman-feltételt kiiktatunk"]
    S3 --> E["3b. Elkerülés<br/>minden kérésnél mérlegelünk:<br/>csak biztonságos állapotba lépünk (bankár)"]
```

### 6.1 Strucc algoritmus

„Dugjuk homokba a fejünket”: úgy teszünk, mintha nem lenne probléma.

- **Mérlegelés:** ha a holtpont ritka, és a kezelése drága vagy korlátozó, egyszerűbb nem foglalkozni vele. Ha mégis bekövetkezik, a felhasználó vagy az operátor leállítja a folyamatot, vagy újraindít.
- A 43. dia szerint ez az **általános célú operációs rendszerek** (UNIX, Windows) álláspontja. A lényeg a **kezelés hatóköre**. Egy alkalmazás saját záraihoz a programozó alakíthat ki foglalási sorrendet, miközben az operációs rendszer az alkalmazás összes lehetséges függőségét nem vizsgálja.
- Ugyanazon rendszeren belül más stratégia is működhet. A Linux **lockdep** például a kernelben megfigyelt zárfüggőségekből képes potenciális holtpontot jelezni.
- Külön észlelési költség nincs. Az elakadás, a kézi beavatkozás és az elvesző munka viszont költséges lehet. Ha a szolgáltatás kiesése elfogadhatatlan, önmagában ez a stratégia kevés.

### 6.2 Észlelés és helyreállítás

A rendszer **hagyja**, hogy holtpont alakuljon ki. Figyeli a kéréseket és az elengedéseket, időnként **felismeri** a holtpontot, majd **feloldja**.

**Mikor futtassuk az észlelést?**

- **Minden kérésnél**, amelyet nem lehet azonnal kielégíteni: azonnal észlel, de drága.
- **Rendszeres időközönként:** gyakran futtatva hamar észlel, de költséges, ritkán futtatva olcsó, de későn észlel.
- **Eseményhez kötve:** például ha a CPU-kihasználtság gyanúsan leesik, vagy egy kérés túl régóta vár.

**Egypéldányos erőforrásoknál** a várakozási gráfban kört keresünk.

**Többpéldányos erőforrásoknál** a Coffman-féle detektáló algoritmust használjuk. Mátrixokkal dolgozik, *n* folyamat és *m* erőforrástípus esetén:

- `Szabad[m]`: a szabad példányok száma típusonként,
- `Foglal[n][m]`: ki mennyit tart,
- `Kér[n][m]`: ki mennyit kér **most**.

```text
1. Gyűjtő := Szabad;  Tovább[i] := hamis minden i-re
   Ha Foglal[i] minden eleme nulla, állítsd Tovább[i]-t igazra.
2. Keress i-t, amelyre Tovább[i] = hamis ÉS Kér[i] <= Gyűjtő
     ha van:  Gyűjtő := Gyűjtő + Foglal[i]   // lefuthat, és mindent visszaad
              Tovább[i] := igaz; ismételd a 2. lépést
     ha nincs: ugorj a 3. lépésre
3. Ha Tovább[i] = igaz minden i-re → NINCS HOLTPONT,
   különben a Tovább[i] = hamis folyamatok HOLTPONTBAN vannak.
```

A 49. dia változatát használjuk. Aki semmit sem foglal, felszabadítani sem tud semmit. Az ilyen folyamat a körön kívül is elakadhat, mint P3 az első gráfon. A **Tovább** itt a vizsgálat jelzője, ezért az igaz érték önmagában nem jelent tényleges befejezést.

**Miért csak a foglalást adjuk hozzá?** A vektorokat erőforrástípusonként hasonlítjuk össze. Ha a pillanatnyi kérés teljesíthető, feltételezzük, hogy a folyamat utána befejeződhet. A próba során megkapja a kért mennyiséget, majd azt a korábbi foglalásával együtt visszaadja. A nettó növekmény így pontosan a korábbi foglalás. A vizsgálat legrosszabb futási ideje O(m · n²).

**Számpélda (Silberschatz).** Három erőforrástípus: A (7 példány), B (2), C (6). Öt folyamat, a szabad példányok: (0, 0, 0).

| Folyamat | Foglal (A B C) | Kér (A B C) |
|---|---|---|
| P0 | 0 1 0 | 0 0 0 |
| P1 | 2 0 0 | 2 0 2 |
| P2 | 3 0 3 | 0 0 0 |
| P3 | 2 1 1 | 1 0 0 |
| P4 | 0 0 2 | 0 0 2 |

A Gyűjtő alakulása: (0,0,0) → P0 lefut: (0,1,0) → P2: (3,1,3) → P3: (5,2,4) → P4: (5,2,6) → P1: (7,2,6). **Mindenki sorra került, nincs holtpont.**

Ha viszont **P2 még egy C-t kér** (Kér[P2] = 0 0 1), csak P0 tud lefutni (Gyűjtő = 0,1,0). Utána senki kérése nem teljesíthető: **P1, P2, P3 és P4 holtpontban van.**

**Helyreállítás**

Általában **nem megy veszteség nélkül.**

- **Erőforrás elvétele** (*preemption*): egy erőforrást ideiglenesen elveszünk és másnak adunk. Csak akkor működik, ha az erőforrás állapota menthető. Különben a folyamat munkája elromlik.
- **Visszagörgetés** (*rollback*). A rendszer egy korábbi mentési pontra állítja vissza az áldozatot, ahonnan a szükséges erőforrás felszabadítható. A mentés óta végzett munkát meg kell ismételni. A PostgreSQL holtpont esetén az egyik érintett tranzakciót megszakítja, így a többi továbbhaladhat.
- **Folyamatok leállítása:**
  - **radikálisan** mindet, ami a holtpontban van: egyszerű, de nagy a veszteség,
  - vagy **egyenként**, minden leállítás után újra futtatva az észlelést: kíméletesebb, de lassabb.
  - **Áldozatválasztási szempontok:** prioritás, eddigi és hátralévő futásidő, foglalt erőforrások, újraindíthatóság. Hogy ne mindig ugyanaz legyen az áldozat (éheztetés), a visszagörgetések száma is számít.
- Ott használják, ahol a holtpont **elfogadható ritkaságú, és a visszaállítás megoldott**: **adatbázis-kezelők** (várakozási gráf, áldozattranzakció), nagygépes és kötegelt rendszerek.

### 6.3 Megelőzés: egy feltétel kiiktatása

A rendszert úgy tervezzük, hogy a négy Coffman-feltétel közül **legalább egy soha ne teljesüljön**. Ekkor a holtpont **strukturálisan lehetetlen**.

| Kiiktatott feltétel | Módszer | Ára és korlátja |
|---|---|---|
| **Kölcsönös kizárás** | Az erőforrást **megoszthatóvá** tesszük, vagy egyetlen **démon** kezeli. Például **háttértárolás** (*spooling*): a nyomtatandó anyag a lemezre kerül, a nyomtatót csak a nyomtatódémon használja. | Nem minden erőforrásnál lehetséges, egy zár lényege éppen a kizárás. A spool-terület maga is betelhet, ami szintén holtponthoz vezethet. |
| **Foglalva várakozás** | (a) A folyamat **induláskor egyszerre kéri az összes** erőforrását: mindet megkapja, vagy semmit. (b) Új kérés előtt **mindent elenged**, és újrakéri. | A folyamat gyakran nem tudja előre, mi kell neki. Az erőforrások feleslegesen hosszan állnak lefoglalva, rossz a kihasználtság, és éheztetés is lehet. |
| **Megszakíthatatlanság** | Ha a folyamat nem kapja meg, amit kér, **elveszik tőle**, amit tart, és később újrakérheti. | Csak **menthető állapotú** erőforrásnál (CPU, memória) működik. Egy félig megírt CD-nél vagy egy félig nyomtatott oldalnál nem: ott „káosz” lenne. |
| **Körkörös várakozás** | (a) Egyszerre **csak egy** erőforrás lehet a folyamatnál. (b) **Globális sorszámozás:** minden erőforrás kap egy számot, és a folyamat **csak növekvő sorrendben** kérhet. | Az (a) túl korlátozó. A (b) gyakorlati példája az adatbázisrekordok zárolása azonosító szerint növekvő sorrendben. Viszont nehéz olyan sorrendet találni, amely minden programnak kényelmes. |

**Miért működik a sorszámozás?** Tegyük fel, hogy mégis van kör: P1 tartja Ri-t és kéri Rj-t, P2 tartja Rj-t és kéri Ri-t.

- P1 csak növekvő sorrendben kérhet, tehát i < j.
- P2-re ugyanez a szabály: j < i.

A kettő egyszerre lehetetlen. Hosszabb körnél ugyanígy egy sorozat, amelynek „körbe kellene érnie”, nem lehet szigorúan növekvő.

Az előadás sorszámozása például: 1. fotókidolgozó, 2. szkenner, 3. rajzgép, 4. szalagmeghajtó, 5. CD-ROM. Ha egy folyamatnál már a rajzgép (3) van, szkennert (2) már nem kérhet.

A 2. fejezet példájában a megoldás: **mindkét folyamat előbb A-t, aztán B-t** foglalja.

### 6.4 Elkerülés: biztonságos állapot és bankár algoritmus

A rendszer **minden kérésnél mérlegel**: csak akkor teljesíti, ha utána is garantáltan van kiút. Ehhez **előre tudni kell** minden folyamat **maximális igényét**.

- Egy állapot **biztonságos**, ha létezik a folyamatoknak egy olyan **sorrendje**, amelyben mindegyik megkaphatja a **maximális igényéig** hiányzó erőforrásokat, lefuthat és mindent visszaadhat. Ez a **biztonságos sorozat**.
- **Nem biztonságos állapot ≠ holtpont!** Csak azt jelenti, hogy a rendszer nem tudja **garantálni** az elkerülést. Ha a folyamatok nem kérik a maximumukat, akár meg is úszhatják. Az elkerülés óvatos: **soha nem lép nem biztonságos állapotba**.

**A bankár algoritmus** (Dijkstra, 1965):

- egy kisvárosi bankár hitelkeretet ígér ügyfeleinek,
- de nem tart annyi pénzt, amennyi az összes keret,
- csak akkor ad kölcsönt, ha utána is ki tudja szolgálni valamilyen sorrendben mindenkit.

Az ügyfél a folyamat, a pénz az erőforrás, a bankár az OS.

```mermaid
flowchart TB
    K["Pi kérése: Kér"] --> C1{"Kér <= Hiány[i]?<br/>(Hiány = Max − Foglal)"}
    C1 -- nem --> ERR["HIBA: többet kér,<br/>mint amit bejelentett"]
    C1 -- igen --> C2{"Kér <= Szabad?"}
    C2 -- nem --> WAIT["Pi vár: nincs elég szabad"]
    C2 -- igen --> T["Próbaképp kiosztjuk:<br/>Szabad −= Kér; Foglal[i] += Kér; Hiány[i] −= Kér"]
    T --> SAFE{"Minden folyamat befejezhető<br/>a maradék maximális igényekkel?"}
    SAFE -- igen --> OK["A kérés teljesül"]
    SAFE -- nem --> RB["Visszavonjuk a próbát,<br/>Pi vár"]
```

**A biztonsági vizsgálat menete**

1. Indulj a próbakiosztás utáni szabad mennyiségből. Kezdetben **minden folyamatot** vizsgálni kell, a nulla foglalásúakat is.
2. Válassz olyan még nem vizsgált folyamatot, amelynek a `Hiány = Max − Foglal` vektora minden komponensben legfeljebb a rendelkezésre álló mennyiség. Az egyenlőség is megfelelő.
3. Írd fel a folyamatot a sorozatba, add vissza a foglalását, és ismételd a keresést. Ha mindenkit felírtál, a kérés jóváhagyható. Ha elakadsz, vond vissza a próbakiosztást.

**A különbség az észleléshez képest** a vizsgált igény és a kezdőállapot. Az észlelés a mostani kérésekkel számol. A bankár minden résztvevő számára biztosítani akarja a bejelentett maximumig hátralévő igényt. Ezért a 63. dia „holtpontra jutott feladatok listája” megfogalmazása itt félrevezető. A sikertelen biztonsági próba a garancia hiányát mutatja.

**Egyerőforrású példa (az előadás 61. diája).** Összesen 10 egység.

| Ügyfél | Birtokol | Max | Még kérhet |
|---|---|---|---|
| A | 1 | 6 | 5 |
| B | 1 | 5 | 4 |
| C | 2 | 4 | 2 |
| D | 4 | 7 | 3 |
| **Szabad** | **2** | | |

- **Ez biztonságos.** A 2 szabadból C megkapja a hiányzó 2-t, végez, és visszaad 4-et. Utána D (+3) végez, és lesz 8 szabad. Végül A és B is végezhet. A biztonságos sorozat C, D, A, B.
- Most **B kér még 1-et**. Ha megkapná, B 2-t birtokolna, és 1 maradna szabadon. Ekkor a maradék igények A, B, C, D sorrendben **(5, 3, 2, 3)**. A továbbra is 6 − 1 = 5 egységet kérhet, csak B igénye csökkent. Még a legkisebb igény (2) is nagyobb az 1 szabad egységnél: **nem biztonságos**. A bankár ezért **nem adja oda**, B-nek várnia kell.

**Többerőforrású példa (Silberschatz).** A, B, C erőforrástípus, összesen (10, 5, 7) példány.

| Folyamat | Foglal | Max | Hiány = Max − Foglal |
|---|---|---|---|
| P0 | 0 1 0 | 7 5 3 | 7 4 3 |
| P1 | 2 0 0 | 3 2 2 | 1 2 2 |
| P2 | 3 0 2 | 9 0 2 | 6 0 0 |
| P3 | 2 1 1 | 2 2 2 | 0 1 1 |
| P4 | 0 0 2 | 4 3 3 | 4 3 1 |

**Szabad = (3, 3, 2).**

- **Biztonságos?** Igen. P1 (Hiány 1 2 2 ≤ 3 3 2) után a szabad (5,3,2), P3 után (7,4,3), P4 után (7,4,5), P0 után (7,5,5), P2 után (10,5,7). A sorozat **P1, P3, P4, P0, P2**. Más sorrend is lehet.
- **P1 kéri (1, 0, 2):** ez belefér a Hiány[P1]-be és a Szabadba. Próbaképp kiosztva a Szabad (2, 3, 0), és a P1, P3, P4, P0, P2 sorozat továbbra is működik, ezért **teljesül**.
- Utána **P4 kéri (3, 3, 0):** nincs ennyi szabad (2, 3, 0), ezért **vár**.
- Utána **P0 kéri (0, 2, 0):** van ennyi szabad, de próbaképp kiosztva a Szabad (2, 1, 0) lenne. Ebből senki hiánya nem elégíthető ki, az állapot **nem biztonságos**, ezért P0 **vár**. Ez még nem holtpont, csak a garancia veszne el.

**A bankár algoritmus korlátai:**

- a folyamatok **ritkán tudják előre** a maximális igényüket,
- a folyamatok száma és az erőforrások száma **nem állandó** (új folyamatok jönnek, eszközök romlanak el),
- minden szabályos, azonnal kiosztható kérésnél biztonsági vizsgálat kell, amelynek legrosszabb futási ideje O(m · n²),
- **óvatos:** néha akkor is várakoztat, amikor valójában nem lenne baj.

Az algoritmus ott alkalmazható jól, ahol a maximális igények előre megadhatók és a folyamatok a szükséges erőforrások birtokában véges időn belül befejeződnek. A biztonságos sorozat létezése önmagában még nem garantálja a valós idejű határidők betartását.

**Erőforrás-pályagörbék.** Két folyamat és két erőforrás esetén az állapot egy síkbeli pont. A vízszintes tengely P1 előrehaladása, a függőleges P2-é. Ahol mindkettő ugyanazt az erőforrást használná, az **tiltott terület**. A közös ütemezés egy lépcsős útvonal. Ha az út egy olyan **„zsákba”** fut be, ahonnan csak tiltott területen át lehetne továbbmenni, holtpont lesz. Az elkerülés ezt a zsákot kerüli el: időben a másik folyamatot futtatja.

## 7. Összehasonlítás

| Stratégia | Mikor dolgozik? | Kell előzetes információ? | Erőforrás-kihasználtság | Költség | Hátrány | Hol használják? |
|---|---|---|---|---|---|---|
| **Strucc** | nincs külön ellenőrzés | nem | nincs korlátozás, holtpontkor a lekötött erőforrások kiesnek | futás közben nincs, holtpontkor kézi beavatkozás | az elakadás elhúzódhat | általános célú OS-ek (43. dia), ritka, kis következményű hibáknál |
| **Észlelés és helyreállítás** | időnként vagy elakadáskor | nem | azonnal kioszthatja a szabad példányokat | az észlelés futtatása, a helyreállítás vesztesége | munka- és adatvesztés, áldozatválasztás | adatbázisok, kötegelt és nagygépes rendszerek |
| **Megelőzés** | tervezéskor | a sorszámozáshoz igen | gyakran rossz (előre foglalás) | kicsi futásidőben | korlátozza a programozót | kernelzárak (zárolási sorrend), beágyazott rendszerek |
| **Elkerülés (bankár)** | minden kérésnél | **igen, a maximális igény** | közepes (óvatos) | minden kérésnél O(m · n²) | ritkán ismert a maximum, nem biztonságos ≠ holtpont | speciális, előre ismert igényű rendszerek |

## 8. Klasszikus példák a felelethez (kiegészítés)

- **Étkező filozófusok** (Dijkstra):
  - öt filozófus ül egy kerek asztalnál, közöttük öt villa, és enni két villával lehet;
  - ha mindegyik egyszerre felveszi a **bal** villáját, majd a jobbra vár, akkor **körkörös várakozás**, azaz holtpont alakul ki;
  - megoldások:
    - **sorszámozás:** mindenki előbb a kisebb sorszámú villát veszi fel, így az egyik filozófus „fordítva nyúl”,
    - **legfeljebb négyen** ülhetnek egyszerre az asztalhoz (egy 4-es szemafor),
    - **együtt foglalja le a két villát**, ha mindkettő szabad. Ellenkező esetben a közös mutexet elengedve vár, így más is visszateheti a villáit;
  - a naiv „ha nem kapom meg a jobbat, leteszem a balt, és újrapróbálom” változat **livelockba** fordulhat, ha mind azonos ütemben próbálkoznak.
- **Termelő–fogyasztó:**
  - alapvetően szinkronizációs feladat,
  - teli puffer esetén holtpont alakul ki, ha a termelő **előbb a kölcsönös kizárást** (mutex) foglalja, **aztán** vár egy üres helyre: a fogyasztó nem fér hozzá, hogy helyet csináljon.
  - A helyes sorrend: `down(üres)`, majd `down(mutex)`.
  - Részletesen a NETCOMP-10-ben.
- **Alvó borbély:** szintén szinkronizációs feladat, versenyhelyzetekkel. A holtpont itt is a rossz szemaforsorrendből adódhat.

## 9. Gyakori tévedések

Ezek az örökölt jegyzetekben is előfordulnak.

- **„Ha az erőforrásgráfban kör van, a körben lévő folyamatok egyikét meg kell szüntetni.”** Csak **egypéldányos** erőforrásoknál biztos, hogy a kör holtpont. Többpéldányosnál a kör csak **szükséges** feltétel (lásd a 4. fejezet második ábráját), ott a detektáló algoritmus dönt.
- **„A bankár algoritmus kiértékelése: a holtpontra jutott feladatok listája.”** A bankár **nem holtpontot** keres, hanem azt nézi, hogy az állapot **biztonságos-e**. A nem biztonságos állapot **még nem holtpont**, csak a garancia hiánya. A holtpontot a **detektáló** algoritmus keresi, a **pillanatnyi kérésekkel** (Kér), nem a maximális igényekkel (Hiány).
- **„A holtpont akkor alakul ki, ha a négy feltétel teljesül.”** A négy feltétel **szükséges**: ha bármelyik hiányzik, nincs holtpont. Általános esetben nem elégséges, mert többpéldányos erőforrásnál kör mellett is lehet kiút.
- **„Ha megszakad a folyamat futása, felszabadulnak a zárai.”** Az ütemező elveheti a CPU-t, miközben a foglalások megmaradnak. A megszakíthatatlanság feltétele magára a kérdéses erőforrásra vonatkozik.
- **„Elég, ha minden folyamatnak van saját foglalási sorrendje.”** A kör kizárásához az összes résztvevőnek ugyanazt a szigorú sorrendet kell követnie ennél a módszernél.
- **„Egy rendszer minden erőforrást ugyanúgy kezel.”** Az alkalmazás saját zárai, a kernelzárak és az adatbázis-tranzakciók eltérő stratégiákat követhetnek.
- **„A termelő–fogyasztó és az alvó borbély holtpontprobléma.”** Ezek **szinkronizációs** feladatok. Holtpont csak a rossz megoldásukban lép fel (rossz szemaforsorrend).
- **„A holtpont az egész rendszert megállítja.”** Csak az érintett folyamatokat (és a rájuk várókat). A gép többi része működhet tovább.
- **„Holtpont = éheztetés.”** Éheztetésnél **mások haladnak**, csak az áldozat nem jut sorra. Holtpontnál a körben **senki** nem halad. A livelockban a résztvevők **dolgoznak**, de eredménytelenül.

## Szóbeli próba

**Egy példa mind a négy stratégiára.** P1 és P2 is az A és B zárat szeretné használni. Hogyan kezelhetjük a helyzetet?

- **Megelőzéskor** mindkettőnek A-val kell kezdenie, ezért egyik sem tarthatja B-t A-ra várva.
- **Elkerüléskor** mindkettő előre jelzi, hogy mindkét zár kellhet. Ha P1 már fogja A-t, P2 kérésére a bankár a még szabad B-t is visszatartja. Kiosztása után egyik folyamat maximális igényét sem lehetne elsőként teljesíteni.
- **Észlelés és helyreállítás esetén** megengedjük a két foglalást. Amikor P1 B-re, P2 pedig A-ra vár, felismerjük a kört, majd például az egyik tranzakciót visszagörgetjük, ha a rendszer támogatja ezt.
- **Struccpolitikánál** nincs külön vizsgálat. Ha létrejön a holtpont, az érintett műveletek külső beavatkozásig állnak.

### Ellenőrző kérdések

1. Mi a holtpont definíciója? Mutass egy kétfolyamatos példát két zárral.
2. Mi a különbség az elvehető és a nem elvehető, valamint az egy- és többpéldányos erőforrás között? Melyiknél gond a holtpont?
3. Sorold fel a négy Coffman-feltételt, és magyarázd meg mindegyiket. Szükségesek vagy elégségesek?
4. Rajzolj erőforrás-foglalási gráfot holtponttal. Mikor jelent a kör biztosan holtpontot?
5. Milyen problémákat okoz a holtpont? Miben különbözik az éheztetéstől és a livelocktól?
6. Mi a strucc algoritmus, és milyen költségeket mérlegelünk a választásakor?
7. Hogyan működik a Coffman-féle detektáló algoritmus? Futtasd le a 6.2 példáján.
8. Milyen módszerekkel lehet holtpontból helyreállni, és mi alapján választunk áldozatot?
9. Hogyan lehet az egyes feltételeket kiiktatni? Miért működik az erőforrások sorszámozása?
10. Mi a biztonságos állapot? Holtpont-e a nem biztonságos állapot?
11. Hogyan működik a bankár algoritmus? Döntsd el a 6.4 példáján, teljesíthető-e P1 (1, 0, 2) és P0 (0, 2, 0) kérése.
12. Mik a bankár algoritmus korlátai?
13. Hasonlítsd össze a négy stratégiát. Melyiket hol használják?
14. Hogyan kerülhető el a holtpont az étkező filozófusok problémájában?

## Források

- [Hivatalos NETCOMP-tételsor](../../README.md#netcomp) — `netcomp-2022-hu-221024020330.pdf`, 1. oldal, NETCOMP-2022-9.
- Nagyváradi Anett és Iványi Péter, PTE MIK, Operációs rendszerek, 2016/17 tavasz. `OS_2016_17_tavasz_EA05_holtpont.pdf`, 29–37. dia (példák, erőforrások, definíció és feltételek), 38–44. dia (gráfok, stratégiák), 45–50. dia (észlelés, helyreállítás), 51–58. dia (megelőzés), 59–68. dia (bankár, pályagörbék). A 32–33. dia memóriafeltételét a 2. fejezet, a 63. dia biztonsági próbáját a 6.4. fejezet pontosítja.
- Ugyanezen tárgy `OS_2016_17_tavasz_EA03_szalak_IPC.pdf` anyaga, 100–106. és 112–114. **PDF-oldal** (filozófusok, borbély).
- Örökölt jegyzetek a NETCOMP 9-hez – `9_2022.docx`, „Problémák” és „Megelőzés, megoldás” részek, valamint `9_NETCOMP-2022-9.pdf`, 1–5. oldal.
- John Bell, University of Illinois Chicago, [Deadlocks](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/7_Deadlocks.html), Silberschatz, Galvin és Gagne alapján. A 7.2.2. rész a gráfokat, a 7.4–7.5. rész a megelőzést és biztonsági próbát, a 7.6–7.7. rész az észlelést és helyreállítást tárgyalja. A több erőforrástípusos számpéldák a 7.5.3.3. és 7.6.2. részhez tartoznak.
- E. W. Dijkstra, [Cooperating Sequential Processes](https://www.cs.utexas.edu/~EWD/transcriptions/EWD01xx/EWD123.html), 6.1–6.2. rész (bankár). Arpaci-Dusseau és Arpaci-Dusseau, [Semaphores](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-sema.pdf), 31.4. rész (termelő–fogyasztó).
- Gyakorlati példák – [Linux lockdep](https://docs.kernel.org/locking/lockdep-design.html), [PostgreSQL, 13.3.4. Deadlocks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-DEADLOCKS), [Oracle, Starvation and Livelock](https://docs.oracle.com/javase/tutorial/essential/concurrency/starvelive.html).
