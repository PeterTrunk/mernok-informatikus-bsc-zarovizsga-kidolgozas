# SPECALK-2022-8 – Szoftverfejlesztési modellek, agilis módszertanok és a Scrum

> Ismertesse a nagy szoftverrendszerek fejlesztési modelljeit! (Vízesés, evolúciós, iteratív, spirál modell, RUP)
> - Mi jellemzi az agilis módszertanokat? Milyen alapelveket vallanak az agilis módszerek? Mi a Scrum lényege?

**Első olvasáskor** egy könyvtári rendszer példáját kövesd. Az egyes modelleknél mondd meg, mit készítünk el először, kitől kapunk visszajelzést és mikor kezeljük a kockázatot. Az összehasonlításhoz használd a 2.7. táblázatot. Ezután külön tanuld meg a négy agilis értéket és a tizenkét alapelvet, végül a 4. fejezet alapján mondj el egy sprintet a tervezéstől a visszatekintésig.

**A felelet váza**

1. miért kell folyamatmodell: a szoftverkrízis, a szoftvertechnológia, a fejlesztés alaptevékenységei;
2. a fejlesztési modellek és összevetésük – vízesés, V-modell, evolúciós, inkrementális, iteratív, spirál és RUP;
3. az agilis szemlélet: az Agilis kiáltvány 4 értéke és 12 alapelve, a módszerek családja (Scrum, XP, Kanban);
4. a Scrum pillérei, értékei, felelősségi körei, eseményei és a három munkaanyaghoz tartozó vállalások, egy sprint lefolyása, burndown és velocity;
5. hagyományos és agilis összevetése, mikor melyiket.

## 1. Miért kell fejlesztési modell?

**Szoftverkrízis.** Az 1960-as évekre a szoftverek mérete és bonyolultsága gyorsabban nőtt, mint a fejlesztés módszertana. A projektek tipikusan:

- **késtek** és **túllépték a költségkeretet**,
- **megbízhatatlan, nehezen karbantartható** programot adtak,
- és gyakran nem azt szállították, amire a megrendelőnek szüksége volt.

A **szoftvertechnológia** (*software engineering*) kifejezés az 1968-as NATO-konferencián (Garmisch) vált ismertté, éppen erre adott válaszként.

- **Boehm (1976) definíciója:** a tudományos ismeretek gyakorlati alkalmazása a programok és a hozzájuk tartozó dokumentáció tervezésében és előállításában.
- **A kapott jegyzet megfogalmazása:** azok a technológiai és vezetési alapelvek, amelyek lehetővé teszik a programok **termékszerű** gyártását és karbantartását a költség- és határidőkorlátok betartásával.

**A fejlesztés alaptevékenységei.** Sommerville szerint négy alaptevékenység van, a kapott jegyzet öt lépésre bontja, mert a tervezést és a megvalósítást külön veszi:

1. **specifikáció:** követelmények feltárása és rögzítése (funkcionális és nem funkcionális, MoSCoW-priorizálás, lásd Szoftvertechnológia 3. előadás),
2. **tervezés:** architektúra, adatmodell, felület,
3. **implementáció:** kódolás, verziókezelés,
4. **validáció:** ellenőrzés és tesztelés (verifikáció: „jól építjük-e?”, validáció: „a jó rendszert építjük-e?”),
5. **evolúció:** karbantartás és továbbfejlesztés.

A **fejlesztési (folyamat)modell** azt mondja meg, **milyen sorrendben, hányszor és mekkora darabokban** végezzük ezeket.

## 2. Fejlesztési modellek

### 2.1. Vízesésmodell

```mermaid
flowchart LR
    K["Követelmény-<br/>elemzés"] --> T["Tervezés"] --> I["Implementáció"] --> V["Tesztelés,<br/>integráció"] --> U["Üzembe helyezés,<br/>karbantartás"]
    V -. "hiba a specifikációban:<br/>drága visszalépés" .-> K
```

- **A fázisok szigorúan egymás után** következnek, mint a víz egy lépcsőn. A következőbe csak akkor lépünk, ha az előző lezárult és **dokumentálva** van.
- **Előnyei:**
  - világos szerkezet, jól tervezhető ütemezés és költség,
  - minden fázisnak van kézzelfogható terméke (dokumentum),
  - jól auditálható (szerződéses, szabályozott környezet).
- **Hátrányai:**
  - **feltételezi, hogy a követelmények előre pontosan ismertek** és nem változnak,
  - az ügyfél által kipróbálható, integrált rendszer jellemzően későn készül el, így egy félreértés javítása sokba kerülhet,
  - a megrendelő a fejlesztés közben alig látja az eredményt.
- **Mikor jó?** Stabil, jól ismert követelményeknél, például szabályozott, biztonságkritikus rendszereknél, fix árú szerződésnél, vagy egy meglévő rendszer ismert átírásánál.

**A V-modell** a vízesés változata, amely minden fejlesztési fázishoz tesztszintet rendel:

| Fejlesztési szint | Tesztszint |
|---|---|
| követelmények | átvételi teszt |
| rendszerterv | rendszerteszt |
| architektúra | integrációs teszt |
| modulterv | egységteszt |

A teszteket a megfelelő fejlesztési szinten **már előre megtervezik** (Szoftvertechnológia 8. előadás, SPECALK-03).

### 2.2. Evolúciós fejlesztés és prototípusok

- **Lényege.** Kezdeti, vázlatos specifikációból indulunk. Korán létrehozunk egy kipróbálható változatot. A megrendelő visszajelzése a követelményeket és a következő változatot is alakítja.
- A specifikáció, a fejlesztés és a validáció **átlapolódik**.
- **Mi lesz a korai változat sorsa?**
  - **feltáró** (*exploratory*) fejlesztés: a jól megértett követelményekből indul, és a prototípus **maga fejlődik** végleges rendszerré,
  - **eldobható prototípus** (*throwaway*) készülhet a bizonytalan igények tisztázásához. Az így szerzett tudást felhasználjuk, a kísérleti kódot félretesszük. Például kipróbáltatunk két kölcsönzési képernyőt az olvasókkal, majd a választott megoldást újra megvalósítjuk. Ez a technika más fejlesztési modellekhez is kapcsolható.
- **Gondjai:**
  - a folyamat nehezen látható át (mit és mikor szállítunk),
  - a sok gyors módosítástól a szerkezet romlik,
  - speciális (gyors prototípus-készítő) eszközök kellhetnek.
- **Mikor jó?** Kis és közepes interaktív rendszereknél, nagy rendszerek részeinél (például a felhasználói felület), rövid élettartamú rendszereknél.

### 2.3. Inkrementális fejlesztés

- **Inkrementális fejlesztéskor** a rendszert működő, egymásra épülő részekkel bővítjük. **Inkrementális szállításkor** a megrendelő egyes ilyen változatokat ténylegesen használatba is vesz. Például elkészülhet külön a kölcsönzés, majd az előjegyzés, miközben az első éles kiadás mindkettőt tartalmazza.
- A legfontosabb funkciókkal kezdünk, **prioritási sorrendben**.
- Az előre tervezett, részletekben történő szállítás egyik változatában az éppen készülő rész követelményeit rögzítik, a későbbiekét még módosíthatják.
- **Előnyei:**
  - részenkénti szállítással a megrendelő **korán** kap használható funkciót,
  - a korai részek prototípusként segítik a későbbiek követelményeit,
  - kisebb a teljes kudarc kockázata,
  - a legfontosabb funkciókat tesztelik a legtovább.
- **Hátránya:** nehéz előre jó részekre bontani, és a közös alapszolgáltatások (például a jogosultságkezelés) már az elején kellenek.

### 2.4. Iteratív fejlesztés

- **A munkafázisok ciklusokban (iterációkban) ismétlődnek.** Az eredményt minden körben értékeljük, és ennek alapján javítjuk vagy bővítjük. A tárgyi példa minden kör végén működő változatot feltételez. Egy ilyen változat lehet még belső kipróbálásra szánt megoldás.
- Egy könyvtári keresőt például először cím szerinti kereséssel próbálunk ki, majd az olvasók visszajelzései alapján javítjuk a találati sorrendet. Mindkét változat ugyanannak a könyvnek a megtalálását segíti.

**Iteratív és inkrementális – mi a különbség?**

- **Inkrementális:** mivel bővült a rendszer? A kölcsönzés mellé előjegyzés kerül.
- **Iteratív:** mit finomítottunk a korábbi eredményen? A kereső pontosabb találatokat ad.
- A kettő egyszerre is megvalósulhat, például a Scrumban és a RUP-ban.

```mermaid
flowchart TB
    subgraph IN["Inkrementális: darabonként kész"]
        direction LR
        N1["1. inkrementum<br/>kölcsönzés"] --> N2["+ 2. inkrementum<br/>előjegyzés"] --> N3["+ 3. inkrementum<br/>értesítések"]
    end
    subgraph IT["Iteratív: ugyanaz egyre jobban"]
        direction LR
        I1["1. iteráció<br/>teljes, de durva<br/>váz"] --> I2["2. iteráció<br/>finomított"] --> I3["3. iteráció<br/>kidolgozott"]
    end
```

### 2.5. Spirálmodell (Boehm, 1988)

- A spirál egy menete egy **kockázatvezérelt ciklus**. A következő lépést az határozza meg, mely kockázatok maradtak a legfontosabbak. A menetek tartalma eltérhet.
- A középpontja a **kockázatkezelés**: minden menetben kifejezetten felmérik és csökkentik a legnagyobb kockázatokat, például prototípussal, szimulációval vagy méréssel.
- Egy menet négy negyede:
  1. **célok meghatározása:** a menet céljai, alternatívák, korlátok,
  2. **kockázatelemzés és -csökkentés,**
  3. **fejlesztés és validáció:** az adott menet terméke, amely lehet követelménydokumentum, prototípus vagy kód,
  4. **a következő menet tervezése:** értékelés a megrendelővel, döntés a folytatásról.
- A spirál sugara az eddigi **költséget**, a szöge az **előrehaladást** jelképezi. Például ha a régi könyvtári adatbázis átvétele bizonytalan, először mintarekordokat importálunk, megmérjük a hibaarányt, és ez alapján döntünk a teljes átállásról.

```mermaid
flowchart LR
    C["1. Célok, alternatívák,<br/>korlátok meghatározása"] --> R["2. Kockázatelemzés,<br/>kockázatcsökkentés<br/>(prototípus, szimuláció)"]
    R --> D["3. Fejlesztés és<br/>validáció<br/>(a menet terméke)"]
    D --> P["4. Értékelés és<br/>a következő menet<br/>tervezése"]
    P -- "következő menet<br/>(nagyobb sugár = több ráfordítás)" --> C
```

- **Előnye:** a kockázatot korán kezeli, rugalmas, a többi modellt keretbe foglalja. Egy menet lehet vízesésszerű vagy prototípus is.
- **Hátránya:** költséges, kockázatelemzési szakértelmet igényel, kis projektnél túl nehézkes.

### 2.6. RUP – Rational Unified Process

A RUP a Rational (ma IBM) **egységesített folyamata**, az UML alkotóinak (Jacobson, Booch, Rumbaugh) munkájára épül.

- **Iteratív és inkrementális,**
- **használatieset-vezérelt** (*use case driven*): a követelmények használati esetekben fogalmazódnak meg, és ezek vezérlik a tervezést és a tesztelést,
- **architektúra-központú**: korán egy stabil, futtatható architektúrát kell kialakítani.

A RUP nem merev előírás, hanem **testre szabható folyamat-keretrendszer**: a csapat választja ki a projekthez szükséges elemeket.

**Két dimenzió:**

- **időben** négy **fázis**, mindegyik iterációkra bontva és mérföldkővel zárva,
- **tartalomban** **diszciplínák** (munkafolyamatok): üzleti modellezés, követelmények, elemzés és tervezés, implementáció, teszt, telepítés, valamint a konfiguráció- és változáskezelés, a projektmenedzsment és a környezet.

| Fázis | Fő kérdés | Mérföldkő |
|---|---|---|
| **Előkészítés** (*Inception*) | Mit valósít meg a rendszer, kik a felhasználók (aktorok), megéri-e? Üzleti eset, fő használati esetek, költség- és kockázatbecslés. | életciklus-célok (LCO) |
| **Kidolgozás** (*Elaboration*) | A használati esetek részletezése, **a futtatható architektúra** kialakítása, a fő kockázatok kezelése | életciklus-architektúra (LCA) |
| **Megvalósítás** (*Construction*) | a funkciók iteratív kifejlesztése és tesztelése, béta-változat | kezdeti működőképesség (IOC) |
| **Átadás** (*Transition*) | üzembe helyezés, felhasználói képzés, béta-visszajelzések, javítás | termékkiadás (PR) |

```mermaid
flowchart LR
    IN["Előkészítés"] -- "LCO" --> EL["Kidolgozás"]
    EL -- "LCA" --> CO["Megvalósítás"]
    CO -- "IOC" --> TR["Átadás"]
    TR -- "PR" --> END(["kiadás"])
```

*A fázis az időbeli célt, a diszciplína a munka fajtáját jelöli. Az iterációk száma és a tevékenységek súlya a projekttől függ. A kidolgozás alatt már tesztelhetjük a könyvtári rendszer architektúráját, a megvalósítás alatt pedig pontosíthatunk egy használati esetet. A tesztelés így több fázisban is jelen van.*

**A RUP hat bevált gyakorlata:**

- iteratív fejlesztés,
- követelménykezelés,
- komponensalapú architektúra,
- vizuális modellezés (UML),
- folyamatos minőség-ellenőrzés,
- változáskezelés.

### 2.7. A modellek összevetése

| Modell | Követelmények | Első kipróbálható eredmény | Kockázatkezelés | Erőssége | Gyengesége | Tipikus alkalmazás |
|---|---|---|---|---|---|---|
| **Vízesés** | előre rögzítettek | a végén | gyenge (későn derül ki) | átlátható, jól dokumentált | merev, drága változás | stabil, szabályozott projektek |
| **V-modell** | előre rögzítettek | a végén | tesztek előre tervezve | minden fázishoz teszt | merev | biztonságkritikus rendszerek |
| **Evolúciós / prototípus** | homályosak, tisztázandók | nagyon korán | a félreértést csökkenti | gyors visszajelzés | romló szerkezet, nehéz tervezni | felhasználói felületek, kisebb rendszerek |
| **Inkrementális** | részenként pontosíthatók | az első működő rész | részenként | korai érték | jó felbontás kell | részenként használható rendszerek |
| **Iteratív** | változhatnak | az első iteráció után | iterációnként | folyamatos javulás | nehezebb a költség előrejelzése | a legtöbb nagy projekt része |
| **Spirál** | menetenként | prototípusokkal korán | **kifejezett** | kockázatvezérelt | költséges, szakértelmet igényel | nagy, kockázatos projektek |
| **RUP** | használati esetekkel, iteratívan | a kidolgozás végén (architektúra) | fázisokba építve | keretrendszer, mérföldkövek | nehézsúlyú, sok termék | nagy vállalati projektek |
| **Agilis (Scrum)** | változhatnak, a backlogban | már az első sprint során | rövid ciklusokkal | gyors alkalmazkodás, ügyfélbevonás | rendszeres egyeztetést igényel | változó igényű termékfejlesztés |

## 3. Agilis szoftverfejlesztés

Az **agilitás** gondolkodásmód: a változó környezethez **gyors alkalmazkodás**, **rövid ciklusokban** szállított működő szoftverrel és a megrendelővel való **folyamatos együttműködéssel**.

- Gyökerei az 1990-es évek „könnyűsúlyú” módszereiben vannak: Scrum (1995), XP (1996), DSDM, FDD, Crystal.
- **2001-ben** tizenhét szakember a Utah állambeli Snowbirdben megfogalmazta az **Agilis kiáltványt** (*Manifesto for Agile Software Development*).

### 3.1. Az Agilis kiáltvány négy értéke

> Többre értékeljük…

| … ezt (bal oldal) | … mint ezt (jobb oldal) |
|---|---|
| az **egyéneket és a köztük lévő interakciót** | a folyamatokat és az eszközöket |
| a **működő szoftvert** | az átfogó dokumentációt |
| a **megrendelővel való együttműködést** | a szerződéses tárgyalásokat |
| a **változásra való reagálást** | a terv követését |

A kiáltvány záró mondata a lényeg: **a jobb oldali elemeknek is van értéke**, de a bal oldaliakat többre tartjuk. Az agilis tehát nem „dokumentáció és terv nélküli” fejlesztés.

### 3.2. A tizenkét alapelv

1. A legfontosabb az ügyfél elégedettsége, amelyet az értékes szoftver **korai és folyamatos** szállításával érünk el.
2. **Üdvözöljük a változó követelményeket**, még a fejlesztés késői szakaszában is. A változás az ügyfél versenyelőnyét szolgálja.
3. Működő szoftvert **gyakran** szállítunk, néhány hetente vagy havonta, a rövidebb időtávot előnyben részesítve.
4. Az üzleti szakértők és a fejlesztők **naponta együtt dolgoznak** a projekt során.
5. A projekteket **motivált egyének** köré építjük. Megadjuk nekik a szükséges környezetet és támogatást, és megbízunk bennük.
6. A leghatékonyabb kommunikáció a **szemtől szembeni beszélgetés**.
7. Az előrehaladás elsődleges mércéje a **működő szoftver**.
8. Az agilis folyamatok **fenntartható** fejlesztést támogatnak: a szponzorok, a fejlesztők és a felhasználók **állandó ütemet** tarthatnak a végtelenségig.
9. A **technikai kiválóság** és a jó tervezés folyamatos figyelemmel kísérése növeli az agilitást.
10. Az **egyszerűség**, vagyis az el nem végzendő munka maximalizálása, alapvető.
11. A legjobb architektúrák, követelmények és tervek **önszerveződő csapatoktól** származnak.
12. A csapat **rendszeresen** reflektál arra, hogyan lehetne hatékonyabb, és ehhez igazítja a viselkedését.

### 3.3. Agilis módszerek

| Módszer | Lényege | Jellemző gyakorlatok |
|---|---|---|
| **Scrum** | keretrendszer komplex termékek fejlesztésére, időkeretes sprintekkel | felelősségi körök, események, munkaanyagok (4. fejezet) |
| **Extreme Programming (XP)** (Kent Beck) | mérnöki gyakorlatok „szélsőséges” alkalmazása | **páros programozás**, **TDD**, folyamatos integráció, refaktorálás, kis kiadások, közös kódtulajdon, egyszerű terv, helyszíni ügyfél, fenntartható ütem (40 órás hét), felhasználói történetek („planning game”) |
| **Kanban** | A munka áramlását javítja. A csapat láthatóvá teszi a munkát és szabályozza a párhuzamosan folyamatban lévő tételek számát (WIP). | Szabad kapacitásnál húz be új feladatot, méri az átfutási időt és az áteresztőképességet. Sprintekkel együtt is használható. |
| **Lean** szoftverfejlesztés | a Toyota termelési rendszeréből: a pazarlás kiküszöbölése, gyors szállítás, a döntés a lehető legkésőbbre halasztása | értékáram-elemzés |
| **Skálázott agilis** (SAFe, LeSS, Nexus) | több csapat összehangolása | közös tervezés, közös inkrementum |

**Gyakori megoldások.** A csapat a módszer és a termék alapján választ közülük.

- rövid iterációk vagy folyamatos munkaáramlás,
- rendszeresen kipróbálható működő szoftver,
- az ügyfél (vagy képviselője) bevonása,
- önszerveződő, keresztfunkcionális csapat,
- kevesebb, de hasznos dokumentáció,
- automatizált tesztek és CI (SPECALK-03),
- rendszeres önvizsgálat.

## 4. A Scrum

A Scrum **könnyűsúlyú keretrendszer** komplex problémák megoldására. Ken Schwaber és Jeff Sutherland 1995-ben, az OOPSLA-konferencián mutatta be. Az alábbi fogalmak a **2020-as Scrum Guide** változatát követik.

- A termékgazda gondoskodik az elvégzendő munka sorrendjéről. A Scrum csapat egy sprintben használható eredményt hoz létre, azt az érintettekkel megvizsgálja, majd a tanulságok alapján alkalmazkodik.
- Szándékosan **hiányos**: nem ír elő mérnöki gyakorlatot vagy becslési technikát, ezeket a csapat választja meg.

### 4.1. Elméleti alapok

**Empirizmus és lean gondolkodás:**

- a tudás a **tapasztalatból** jön,
- a döntéseket a **megfigyelt** tényekre alapozzuk,
- a pazarlást csökkentjük és a lényegre fókuszálunk.

A Scrum **iteratív, inkrementális** megközelítéssel kezeli a kiszámíthatóságot és a kockázatot.

**Három pillér:**

- **Átláthatóság** (*transparency*): a folyamat és a munka látható annak, aki végzi és aki kapja. Például mindenki ugyanazt érti a „kész” szón.
- **Vizsgálat** (*inspection*) során a csapat a munkaanyagokat és a cél felé haladást ellenőrzi.
- **Alkalmazkodás** (*adaptation*): ha eltérés van, a folyamatot vagy a terméket minél hamarabb korrigáljuk.

**Öt érték:**

- **elkötelezettség** (*commitment*),
- **fókusz** (*focus*),
- **nyitottság** (*openness*),
- **tisztelet** (*respect*),
- **bátorság** (*courage*).

### 4.2. A Scrum csapat és a három felelősségi kör

A **Scrum csapat** kicsi, **jellemzően legfeljebb 10 fő**. **Keresztfunkcionális** (minden szükséges készség megvan benne) és **önmenedzselő** (maga dönti el, ki mit, mikor és hogyan csinál). Nincsenek alcsoportok és hierarchia.

| Felelősségi kör | Feladata | Mire figyelj a vizsgán? |
|---|---|---|
| **Termékgazda** (*Product Owner*) | A termék értékének maximalizálásáért és a Product Backlog eredményes kezeléséért felel. Kialakítja és kommunikálja a termékcélt, gondoskodik a tételek érthetőségéről, sorrendjéről és átláthatóságáról. | Egy személy. A munkát delegálhatja, a felelősség nála marad. Egyedül ő szakíthatja meg a sprintet. |
| **Fejlesztők** (*Developers*) | Elkészítik a Sprint Backlogot, a „kész” definíciója szerint dolgoznak, és naponta a sprintcélhoz igazítják a tervet. | A szakértelmük eltérhet. A használható, értékes inkrementum létrehozásáért a teljes Scrum csapat felel. |
| **Scrum Master** | A Scrum alkalmazásáért és a Scrum csapat eredményességéért felel. Segíti az önmenedzselést, előmozdítja az akadályok elhárítását, gondoskodik az események megtartásáról és segíti a termékgazdát. | Az akadály megoldásába másokat is bevonhat. A munkát a fejlesztők szervezik meg. |

A **külső érintettek** (*stakeholders*: megrendelő, felhasználók, menedzsment) a sprint-áttekintőn vesznek részt, és a termékgazdán keresztül hatnak a backlogra.

### 4.3. Események

Minden esemény **időkeretes** (*time-boxed*), vagyis van maximális hossza. A sprint az összes többi eseményt magában foglalja. Minden esemény formális alkalom a **vizsgálatra és az alkalmazkodásra**.

```mermaid
flowchart LR
    PB["Product Backlog"] --> SP
    subgraph S["Sprint · legfeljebb egy hónap"]
        direction TB
        SP["Sprint Planning"] --> SB["Sprint Backlog"]
        SB --> W["Fejlesztés és ellenőrzés"]
        W --> DS["Daily Scrum minden munkanapon"]
        DS --> SB
        W --> INC["Egy vagy több kész inkrementum"]
        INC --> REV["Sprint Review"]
        REV --> RET["Sprint Retrospective"]
    end
    RET --> NEXT["Következő sprint"]
    REV -. "szükség esetén módosul" .-> PB
    classDef art fill:#fff3cd,stroke:#b7950b,color:#000
    class PB,SB,INC art
```

*A keret egy teljes sprintet fog össze. A három kiemelt elem a három munkaanyag. A napi egyeztetés és a fejlesztés ismétlődik. A Sprint Planning, a Review és a Retrospective alábbi felső időhatárai egyhónapos sprintre vonatkoznak. Rövidebb sprintben általában rövidebbek. A Daily Scrum minden esetben 15 perces.*

| Esemény | Ki van jelen? | Cél és tartalom |
|---|---|---|
| **Sprint** (≤ 1 hónap, állandó hossz) | a teljes csapat | Egy vagy több használható inkrementum készül. Közben **nem változik a sprintcél**, a minőség nem csökken, a hatókört (*scope*) a termékgazdával lehet pontosítani. Az előző sprint után azonnal jön a következő. **Csak a termékgazda szakíthatja meg**, ha a sprintcél elavul. |
| **Sprinttervezés** (*Sprint Planning*, ≤ 8 óra) | a Scrum csapat (szükség esetén meghívottak) | **Három témája:** (1) **Miért** értékes ez a sprint, ebből lesz a **sprintcél**; (2) **mit** lehet elkészíteni, vagyis a kiválasztott backlogtételek a kapacitás és a korábbi teljesítmény alapján; (3) **hogyan** készül el, vagyis a tételek kisebb, jellemzően legfeljebb egynapos feladatokra bontása. Az eredmény a **sprint-backlog**. |
| **Napi Scrum** (*Daily Scrum*, 15 perc) | A fejlesztők. Ha a termékgazda vagy a Scrum Master aktívan dolgozik a Sprint Backlog tételein, fejlesztőként vesz részt. | A sprint minden **munkanapján**, azonos időben és helyen ellenőrzik a haladást a sprintcél felé, és szükség szerint módosítják a napi tervet. A formátumot a fejlesztők választják. |
| **Sprint-áttekintés** (*Sprint Review*, ≤ 4 óra) | A Scrum csapat és a fő érintettek | Közösen értékelik az eredményt és a környezet változásait, majd megbeszélik a következő lépéseket. A Product Backlog ennek nyomán módosulhat. |
| **Sprint-visszatekintés** (*Sprint Retrospective*, ≤ 3 óra) | A Scrum csapat | A csapat a saját működését vizsgálja, beleértve az együttműködést, a folyamatokat, az eszközöket és a „kész” definícióját. A legfontosabb javításokat mielőbb megkezdi. Ez zárja a sprintet. |

A **Product Backlog finomítása** (*refinement*) folyamatos tevékenység. A tételeket pontosítják és kisebbekre bontják. A méret becsléséért az adott munkát végző fejlesztők felelnek. A régebbi, 2017-es útmutatóban szereplő 10% tájékoztató érték volt. **A 2020-as útmutató nem ír elő százalékos keretet.**

### 4.4. Munkaanyagok (*artifacts*) és vállalásaik

| Munkaanyag | Mi ez? | Vállalás (*commitment*), 2020 |
|---|---|---|
| **Product Backlog** | a termék fejlesztéséhez szükséges összes munka **sorba rendezett**, változó listája. Az egyetlen munkaforrás. | **Termékcél** (*Product Goal*): a termék jövőbeli állapota, a hosszú távú cél |
| **Sprint Backlog** | a sprintre kiválasztott tételek, a megvalósítás terve és a sprintcél. A fejlesztők napra kész terve. | **Sprintcél** (*Sprint Goal*): a sprint egyetlen célja, rugalmasságot ad a tételek között |
| **Inkrementum** | Az eddigi eredménnyel együtt működő, ellenőrzött, használható lépés a termékcél felé. Egy sprintben több is készülhet. | **„Kész” definíciója** (*Definition of Done*, DoD). A termékre vonatkozó közös minőségi feltételek, például az előírt tesztek sikeres lefutása. |

**Mikor adható ki?** A kész inkrementum már a sprint közben kiadható. A Sprint Review célja a visszajelzés és az alkalmazkodás. Ha egy tétel nem teljesíti a DoD-t, nem része az inkrementumnak, nem adható ki és a Sprint Review-n sem mutatható be. Visszakerül a Product Backlogba.

**Példa egy sprintre.** A könyvtár termékcélja, hogy az olvasók önállóan intézhessék ügyeiket. A sprintcél az online hosszabbítás. A fejlesztők kiválasztják a szükséges feladatokat és megtervezik a munkát. A Daily Scrumon kiderül, hogy az értesítés késik, ezért a termékgazdával egyeztetve későbbre hagyják az opcionális e-mailt. Az előjegyzett könyv hosszabbítását elutasító tesztnek viszont sikerülnie kell. A Review-n az olvasók kipróbálják a kész funkciót. A visszatekintésen a csapat úgy dönt, hogy legközelebb korábban készíti elő a tesztadatokat.

**Gyakori kiegészítő gyakorlatok** (a Scrum nem írja elő őket):

- **Felhasználói történet** (*user story*): „Mint **olvasó** szeretném **meghosszabbítani a kölcsönzést**, hogy **ne kelljen bemennem a könyvtárba**.” Jó minőségének kritériuma az **INVEST**: független, megtárgyalható, értékes, becsülhető, kicsi, tesztelhető. **Elfogadási feltételek** tartoznak hozzá.
- **Becslés:** relatív méret **sztoripontokban** (gyakran Fibonacci-szerű skálán: 1, 2, 3, 5, 8, 13), például **tervezési pókerrel**.
- **Velocity:** a csapat által sprintenként elkészített pontok száma. Ez a tervezés segédeszköze, nem teljesítménymutató, és **csapatok között nem összevethető**.
- **Burndown-diagram:** a hátralévő munka a sprint napjaiban.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#9e9e9e, #2b6cb0"
---
xychart-beta
    title "Sprint burndown: 40 sztoripont, 10 munkanap (szürke: ideális, kék: tényleges)"
    x-axis "nap" [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    y-axis "hátralévő sztoripont" 0 --> 40
    line [40, 36, 32, 28, 24, 20, 16, 12, 8, 4, 0]
    line [40, 38, 35, 35, 30, 26, 24, 18, 12, 6, 0]
```

*A 2. és 3. nap végén egyaránt 35 pont van hátra. A görbéből az ok nem derül ki. A 6. napon még 24 pont maradt az ideális 16 helyett. Innen négy napon át napi 6 ponttal csökken a hátralék, így a 10. napra elfogy.*

**Becslés.** Ha az utolsó három sprintben 35, 40 és 36 pont készült el, az átlag (35 + 40 + 36) / 3 = 37 pont. Változatlan csapat, munkamennyiség és hasonló ütem mellett 120 / 37 ≈ 3,24. Egész sprintekkel tervezve a negyedikben fogyhat el a hátralék. Ez előrejelzés.

## 5. Hagyományos és agilis összevetése

| Szempont | Klasszikus, előre tervezett vízesés | Agilis példa – Scrum |
|---|---|---|
| Tervezés | részletes terv előre, rögzített kiinduló hatókör | a sprint hossza rögzített, a sprintcélhoz vezető terv folyamatosan pontosítható. A projekt költségét a Scrum nem rögzíti. |
| Követelmények | a specifikációban rögzítve, változáskezelési eljárással | a Product Backlog sorrendje változhat. A folyamatban lévő sprint célját védeni kell. |
| Szállítás | jellemzően a végén | minden sprintben használható inkrementum, kiadás akár a sprint közben |
| Ügyfél | elején és végén (specifikáció, átvétel) | folyamatosan (termékgazda, sprint-áttekintés) |
| Dokumentáció | átfogó, a fázisok terméke | „éppen elég”, a működő szoftver a fő mérce |
| Csapat | gyakori a szakterületenkénti felosztás | keresztfunkcionális, önmenedzselő |
| Kockázat | az integrációs és használhatósági problémák későn derülhetnek ki | gyakori kipróbálással korábban észlelhetők |
| Mikor jó? | stabil követelmények, szabályozott vagy szerződéses környezet, biztonságkritikus rendszer | bizonytalan vagy változó igények, gyors piaci visszajelzés, termékfejlesztés |

**Hová tartozik a RUP?** Az iterációk miatt több alkalommal lehet működő eredményt vizsgálni. Ugyanakkor a fázishatároknál előre meghatározott mérföldkövek alapján döntenek a folytatásról. A gyakorlatban egy csapat előre tervezett architektúra és szerződéses keret mellett is dolgozhat sprintekben.

## 6. Gyakori tévedések

A kapott jegyzet olvasásakor figyelj a korábbi és a 2020-as Scrum Guide közötti eltérésekre.

- **Mit jelent a kiáltványban a „szemben” szó?** A hivatalos magyar fordítás is ezt használja. A zárómondat szerint mindkét oldal értékes, a bal oldalt részesítjük előnyben.
- **„2. alapelv: a követelmények késői változtatása nem okoz problémát.”** Az eredeti: **üdvözöljük** a változó követelményeket, mert az ügyfél versenyelőnyét szolgálják. A változásnak ára van, de az agilis folyamat úgy van kialakítva, hogy kezelni tudja.
- **„Az agilis fő célja a fejlesztési idő radikális csökkentése.”** A cél az **érték korai és folyamatos szállítása** és a **változáshoz való alkalmazkodás**. A rövid ciklus ennek eszköze, nem célja.
- **„A Scrum csapat létszáma 3–9 fő.”** A 2017-es útmutatóban a 3–9 a külön fejlesztőcsapatra vonatkozott. A 2020-as változatban a teljes Scrum csapat jellemzően legfeljebb 10 fő a termékgazdával és a Scrum Masterrel együtt.
- **„A sprinttervezés két részből áll: mit és hogyan.”** 2020 óta **három** témája van: **miért** (sprintcél), **mit** és **hogyan**.
- **„A Scrum Master vezeti a napi Scrumot, mindenki három kérdésre válaszol.”** Az eseményért a fejlesztők felelnek. Ők választják a formátumot. A tegnapi munka, a mai terv és az akadályok átbeszélése csak egy lehetséges megoldás.
- **„A finomítás külön kötelező Scrum-esemény.”** A Product Backlog a sprint során is finomítható. Erre nincs külön előírt esemény.
- **„1 hónapos sprintnél a review 4 órás, a retro 3 órás.”** Ezek **maximumok** (időkeretek), nem előírt hosszak.
- **„A Scrum Master vezeti a fejlesztőcsapatot.”** Nem irányít és nem oszt ki feladatot. **Szolgálva vezet**: tanít, coachol, akadályt hárít. A csapat önmenedzselő.
- **„Vízesés: Royce (1970) ezt javasolta.”** Royce cikke éppen a tisztán lineáris modell **kockázatairól** szólt, és iterációt, visszacsatolást, prototípust javasolt. A „vízesés” elnevezés és a merev értelmezés később ragadt rá.
- **„A szoftverkrízis egyetlen évhez köthető.”** A problémák az 1960-as években bontakoztak ki. Az első előadás 1967-et említ, a garmischi NATO-konferenciát 1968 októberében tartották.
- **„Az iteratív és az inkrementális ugyanaz.”** Az inkrementális **új darabokat ad hozzá**, az iteratív **ugyanazt dolgozza át**. A modern módszerek a kettőt kombinálják.

## Szóbeli próba

1. Mi volt a szoftverkrízis, és mi a szoftvertechnológia célja? Mik a fejlesztés alaptevékenységei?
2. Írd le a vízesésmodellt! Mikor jó, és mik a hátrányai? Mit tesz hozzá a V-modell?
3. Mi az evolúciós fejlesztés? Mi a különbség a feltáró és az eldobható prototípus között?
4. Mi a különbség az inkrementális és az iteratív fejlesztés között? Mondj példát!
5. Rajzold fel a spirálmodell egy menetét! Mi a kockázatelemzés szerepe?
6. Mi a RUP három jellemzője? Mi a négy fázis, és mi a céljuk és mérföldkövük?
7. Mondd el az Agilis kiáltvány négy értékét pontosan! Mit jelent a „többre értékeljük”?
8. Foglald össze a tizenkét alapelvet! Melyik szól az ügyfélről, a szállításról, a csapatról és a műszaki minőségről?
9. Miben különbözik a Scrum, az XP és a Kanban?
10. Mik a Scrum pillérei és értékei? Miért empirikus?
11. Mi a termékgazda, a Scrum Master és a fejlesztők felelőssége? Ki szakíthat meg egy sprintet?
12. Mondd végig egy sprint eseményeit időkeretekkel! Mi a sprinttervezés három témája?
13. Mi a Scrum három munkaanyaga és a hozzájuk tartozó három vállalás? Mikor adható ki egy inkrementum?
14. Mit mutat a burndown-diagram, és mire jó a velocity? Mire nem szabad használni?
15. Hasonlítsd össze a hagyományos és az agilis megközelítést! Mikor melyiket választanád?

## Források

- [Hivatalos tételsor, SPECALK-2022-8](../../README.md#specalk), `spec-alk-2022-hu-221024020330.pdf`, 1. oldal. A kapott `SPECALK_8.pdf` 1–2. oldala a modelleket, a 3. oldal az agilis szemléletet, a 4–7. oldal a Scrum korábbi fogalmait tárgyalja.
- Varga Bálint, `Szoftvertechnológiák 1.óra.pdf`, 10–15. és 24. oldal, `Szoftvertechnológiák 2.óra.pdf`, 4–23. oldal, különösen a 19–23. oldal modelljei. A MoSCoW-hoz `Szoftvertechnológiák 3.óra.pdf`, 17–18. oldal, a verifikációhoz, validációhoz és V-modellhez `Szoftvertechnológiák 8.óra.pptx`, 7–10. és 14. dia.
- Ian Sommerville, `Software Engineering - Ian Sommerville.pdf`, 10. kiadás, 45–52. PDF-oldal a folyamatmodellekhez, 63–66. a prototípushoz és az inkrementális szállításhoz, 78–79. az XP-hez.
- [NATO-konferencia, Garmisch](https://www.cs.uni.edu/~wallingf/teaching/172/resources/nato1968.pdf), címlap. W. W. Royce, [Managing the Development of Large Software Systems](https://www.praxisframework.org/files/royce1970.pdf), „Step 3 – Do It Twice”. B. W. Boehm, [A Spiral Model of Software Development and Enhancement](https://www.cs.hmc.edu/~markk/SWE_copies/boehmspiral.pdf), 2. ábra és a PDF 5. oldala.
- IBM Rational, [RUP Best Practices](https://public.dhe.ibm.com/software/rational/web/whitepapers/2003/rup_bestpractices.pdf), „Phases and Iterations” és [Using a Single Business Pattern with RUP](https://www.redbooks.ibm.com/redpapers/pdfs/redp3877.pdf), 4. ábra a mérföldkövekről.
- [Agilis kiáltvány](https://agilemanifesto.org/iso/hu/manifesto.html) és [a 12 alapelv](https://agilemanifesto.org/iso/hu/principles.html), magyar fordítás.
- K. Schwaber és J. Sutherland, [Scrum Guide 2020](https://scrumguides.org/scrum-guide.html), „Scrum Team”, „Scrum Events”, „Scrum Artifacts”. A magyar elnevezésekhez a [magyar Scrum útmutató](https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-Hungarian.pdf) „Scrum munkaanyagok” része. A változásokhoz [Revisions](https://scrumguides.org/revisions.html) és a [2017-es útmutató](https://scrumguides.org/docs/scrumguide/v2017/2017-Scrum-Guide-US.pdf), „Development Team” és „Product Backlog”, a finomításról a 15. PDF-oldalon.
- Scrum.org, [Kanban Guide for Scrum Teams](https://www.scrum.org/resources/kanban-guide-scrum-teams), a Kanban és a Scrum együttes használatáról.
