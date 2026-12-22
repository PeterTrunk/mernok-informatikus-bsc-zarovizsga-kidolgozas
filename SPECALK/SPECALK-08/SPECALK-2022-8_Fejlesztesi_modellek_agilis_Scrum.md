# SPECALK-2022-8 – Szoftverfejlesztési modellek, agilis módszertanok és a Scrum

> Ismertesse a nagy szoftverrendszerek fejlesztési modelljeit! (Vízesés, evolúciós, iteratív, spirál modell, RUP)
> - Mi jellemzi az agilis módszertanokat? Milyen alapelveket vallanak az agilis módszerek? Mi a Scrum lényege?

**A felelet váza:**

1. miért kell folyamatmodell: a szoftverkrízis, a szoftvertechnológia, a fejlesztés alaptevékenységei;
2. a hagyományos modellek: vízesés (és V-modell), evolúciós (prototípus), inkrementális, iteratív, spirál, RUP; összevetésük;
3. az agilis szemlélet: az Agilis kiáltvány 4 értéke és 12 alapelve, a módszerek családja (Scrum, XP, Kanban);
4. a Scrum: pillérek és értékek, szerepek, események, termékek és vállalások, egy sprint lefolyása, burndown és velocity;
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

## 2. A hagyományos modellek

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
  - működő program csak a végén van, ezért a félreértés későn derül ki, amikor a javítás már a legdrágább,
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

### 2.2. Evolúciós fejlesztés (prototípus)

- **Lényege:** egy **kezdeti, durva specifikációból** gyorsan működő változat (prototípus) készül, amelyet a megrendelővel közösen értékelnek és **fokozatosan** finomítanak a végleges rendszerig.
- A specifikáció, a fejlesztés és a validáció **átlapolódik**.
- **Két változata** (Sommerville):
  - **feltáró** (*exploratory*) fejlesztés: a jól megértett követelményekből indul, és a prototípus **maga fejlődik** végleges rendszerré,
  - **eldobható prototípus** (*throwaway*): a **legkevésbé értett** követelmények tisztázására készül. Miután tisztázta őket, **eldobják**, és a valódi rendszer más módszerrel készül.
- **Gondjai:**
  - a folyamat nehezen látható át (mit és mikor szállítunk),
  - a sok gyors módosítástól a szerkezet romlik,
  - speciális (gyors prototípus-készítő) eszközök kellhetnek.
- **Mikor jó?** Kis és közepes interaktív rendszereknél, nagy rendszerek részeinél (például a felhasználói felület), rövid élettartamú rendszereknél.

### 2.3. Inkrementális fejlesztés

- **A rendszer részekben (inkrementumokban) készül és kerül átadásra.** Minden inkrementum **új, működő funkcionalitást** ad a korábbiakhoz.
- A legfontosabb funkciókkal kezdünk, **prioritási sorrendben**.
- A kapott jegyzet szerint egy inkrementum követelményeit a fejlesztésének kezdetén **befagyasztják**, a későbbieké még változhat.
- **Előnyei:**
  - a megrendelő **korán** kap használható részt,
  - a korai részek prototípusként segítik a későbbiek követelményeit,
  - kisebb a teljes kudarc kockázata,
  - a legfontosabb funkciókat tesztelik a legtovább.
- **Hátránya:** nehéz előre jó részekre bontani, és a közös alapszolgáltatások (például a jogosultságkezelés) már az elején kellenek.

### 2.4. Iteratív fejlesztés

- **A munkafázisok ciklusokban (iterációkban) ismétlődnek.** Minden iteráció végén egy **javított, bővített, működő változat** áll elő, amelyet a visszajelzések alapján tovább dolgozunk.
- Mivel a követelmények **minden** nagyobb projektben változnak, az iteráció valójában minden nagy fejlesztés része, és bármelyik alapmodellel kombinálható.

**Iteratív és inkrementális – mi a különbség?**

- **Inkrementális:** **újabb darabokat** adunk hozzá, minden darab „kész”.
- **Iteratív:** **ugyanazt** fejlesztjük újra és jobbra, a vázlatos változattól a kidolgozottig.
- Az agilis módszerek (és a RUP) **mindkettőt** alkalmazzák.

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

- A folyamat **spirál**, nem visszalépésekkel tarkított lineáris sorozat. **A spirál minden menete egy fázis**, a menetek tartalma nem rögzített, az igényeknek megfelelően alakítjuk ki.
- A középpontja a **kockázatkezelés**: minden menetben kifejezetten felmérik és csökkentik a legnagyobb kockázatokat, például prototípussal, szimulációval vagy méréssel.
- Egy menet négy negyede:
  1. **célok meghatározása:** a menet céljai, alternatívák, korlátok,
  2. **kockázatelemzés és -csökkentés,**
  3. **fejlesztés és validáció:** az adott menet terméke, amely lehet követelménydokumentum, prototípus vagy kód,
  4. **a következő menet tervezése:** értékelés a megrendelővel, döntés a folytatásról.
- A spirál sugara az eddigi **költséget**, a szöge az **előrehaladást** jelképezi.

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
    IN["Előkészítés<br/>1 iteráció"] -- "LCO" --> EL["Kidolgozás<br/>1–2 iteráció"]
    EL -- "LCA" --> CO["Megvalósítás<br/>több iteráció"]
    CO -- "IOC" --> TR["Átadás<br/>1–2 iteráció"]
    TR -- "PR" --> END(["kiadás"])
```

*A RUP híres „púpos” ábráján a diszciplínák terhelése fázisonként változik. A követelmények az előkészítésben és a kidolgozásban, az implementáció a megvalósításban, a telepítés az átadásban csúcsosodik. Minden iterációban azonban minden diszciplína jelen van egy kicsit.*

**A RUP hat bevált gyakorlata:**

- iteratív fejlesztés,
- követelménykezelés,
- komponensalapú architektúra,
- vizuális modellezés (UML),
- folyamatos minőség-ellenőrzés,
- változáskezelés.

### 2.7. A modellek összevetése

| Modell | Követelmények | Működő szoftver először | Kockázatkezelés | Erőssége | Gyengesége | Tipikus alkalmazás |
|---|---|---|---|---|---|---|
| **Vízesés** | előre rögzítettek | a végén | gyenge (későn derül ki) | átlátható, jól dokumentált | merev, drága változás | stabil, szabályozott projektek |
| **V-modell** | előre rögzítettek | a végén | tesztek előre tervezve | minden fázishoz teszt | merev | biztonságkritikus rendszerek |
| **Evolúciós / prototípus** | homályosak, tisztázandók | nagyon korán | a félreértést csökkenti | gyors visszajelzés | romló szerkezet, nehéz tervezni | felhasználói felületek, kisebb rendszerek |
| **Inkrementális** | inkrementumonként befagyasztva | az első inkrementum után | részenként | korai érték | jó felbontás kell | részenként használható rendszerek |
| **Iteratív** | változhatnak | az első iteráció után | iterációnként | folyamatos javulás | nehezebb a költség előrejelzése | a legtöbb nagy projekt része |
| **Spirál** | menetenként | prototípusokkal korán | **kifejezett** | kockázatvezérelt | költséges, szakértelmet igényel | nagy, kockázatos projektek |
| **RUP** | használati esetekkel, iteratívan | a kidolgozás végén (architektúra) | fázisokba építve | keretrendszer, mérföldkövek | nehézsúlyú, sok termék | nagy vállalati projektek |
| **Agilis (Scrum)** | változhatnak, a backlogban | minden sprint végén | rövid ciklusokkal | gyors alkalmazkodás, ügyfélbevonás | kevés előre rögzített terv, fegyelmet igényel | változó igényű termékfejlesztés |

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
| **Scrum** | keretrendszer komplex termékek fejlesztésére, időkeretes sprintekkel | szerepek, események, termékek (4. fejezet) |
| **Extreme Programming (XP)** (Kent Beck) | mérnöki gyakorlatok „szélsőséges” alkalmazása | **páros programozás**, **TDD**, folyamatos integráció, refaktorálás, kis kiadások, közös kódtulajdon, egyszerű terv, helyszíni ügyfél, fenntartható ütem (40 órás hét), felhasználói történetek („planning game”) |
| **Kanban** | Folyamatos áramlás, iterációk nélkül. Táblán vizualizált munka, **WIP-korlátok** (egyszerre folyamatban lévő munka), „pull” rendszer. | átfutási idő és áteresztőképesség mérése, a szűk keresztmetszetek láthatóvá tétele |
| **Lean** szoftverfejlesztés | a Toyota termelési rendszeréből: a pazarlás kiküszöbölése, gyors szállítás, a döntés a lehető legkésőbbre halasztása | értékáram-elemzés |
| **Skálázott agilis** (SAFe, LeSS, Nexus) | több csapat összehangolása | közös tervezés, közös inkrementum |

**Közös jellemzőik:**

- rövid iterációk,
- működő szoftver minden ciklus végén,
- az ügyfél (vagy képviselője) bevonása,
- önszerveződő, keresztfunkcionális csapat,
- kevesebb, de hasznos dokumentáció,
- automatizált tesztek és CI (SPECALK-03),
- rendszeres önvizsgálat.

## 4. A Scrum

A Scrum **könnyűsúlyú keretrendszer**. Ken Schwaber és Jeff Sutherland 1995-ben, az OOPSLA-konferencián mutatta be. A hivatalos leírás a **Scrum Guide**, legutóbbi változata **2020**-as.

- A Scrum Guide szerint a Scrum **könnyű megérteni, de nehéz mesteri szinten művelni**.
- Szándékosan **hiányos**: nem ír elő mérnöki gyakorlatot vagy becslési technikát, ezeket a csapat választja meg.

### 4.1. Elméleti alapok

**Empirizmus és lean gondolkodás:**

- a tudás a **tapasztalatból** jön,
- a döntéseket a **megfigyelt** tényekre alapozzuk,
- a pazarlást csökkentjük és a lényegre fókuszálunk.

A Scrum **iteratív, inkrementális** megközelítéssel kezeli a kiszámíthatóságot és a kockázatot.

**Három pillér:**

- **Átláthatóság** (*transparency*): a folyamat és a munka látható annak, aki végzi és aki kapja. Például mindenki ugyanazt érti a „kész” szón.
- **Vizsgálat** (*inspection*): a termékeket és a cél felé haladást gyakran ellenőrizzük.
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
| **Termékgazda** (*Product Owner*) | A termék **értékének maximalizálása**. Ő kezeli a **Product Backlogot**: kialakítja és kommunikálja a **termékcélt**, megfogalmazza és **sorba rendezi** a tételeket, gondoskodik róla, hogy a backlog átlátható legyen. | **Egy személy**, nem bizottság. Egyedül ő **szakíthatja meg** a sprintet. |
| **Fejlesztők** (*Developers*) | minden sprintben egy **használható inkrementum** elkészítése: a sprint-backlog megtervezése, a „kész” definíciójának betartása, napi alkalmazkodás a sprintcélhoz | A Scrum nem ad más titulust („tesztelő”, „elemző”). A felelősség a fejlesztőké **közösen**. |
| **Scrum Master** | A Scrum bevezetéséért és hatékonyságáért felel: tanítja és coacholja a csapatot és a szervezetet, **elhárítja az akadályokat**, gondoskodik róla, hogy az események megtörténjenek és hasznosak legyenek, segíti a termékgazdát a backlogkezelésben. | „Szolgálva vezető”: nem főnök, nem projektmenedzser, nem osztja ki a feladatokat. |

A **külső érintettek** (*stakeholders*: megrendelő, felhasználók, menedzsment) a sprint-áttekintőn vesznek részt, és a termékgazdán keresztül hatnak a backlogra.

### 4.3. Események

Minden esemény **időkeretes** (*time-boxed*), vagyis van maximális hossza. A sprint az összes többi eseményt magában foglalja. Minden esemény formális alkalom a **vizsgálatra és az alkalmazkodásra**.

```mermaid
flowchart LR
    PB[("Product<br/>Backlog")] --> SP["Sprint<br/>Planning"]
    SP --> SB[("Sprint<br/>Backlog")]
    SB --> SPR["SPRINT<br/>≤ 1 hónap<br/>+ napi Daily Scrum"]
    SPR --> INC[("Inkrementum<br/>(»Kész«)")]
    INC --> REV["Sprint<br/>Review"]
    REV --> RET["Sprint<br/>Retrospective"]
    RET -- "következő sprint" --> SP
    REV -. "a backlog módosul" .-> PB
    classDef art fill:#fff3cd,stroke:#b7950b,color:#000
    class PB,SB,INC art
```

*A sárga hengerek a termékek, a téglalapok az események. Az időkeretek az alábbi táblázatban vannak: ezek egyhónapos sprintre vonatkozó **maximumok**, rövidebb sprintnél jellemzően rövidebbek.*

| Esemény | Ki van jelen? | Cél és tartalom |
|---|---|---|
| **Sprint** (≤ 1 hónap, állandó hossz) | a teljes csapat | Egy vagy több használható inkrementum készül. Közben **nem változik a sprintcél**, a minőség nem csökken, a hatókört (*scope*) a termékgazdával lehet pontosítani. Az előző sprint után azonnal jön a következő. **Csak a termékgazda szakíthatja meg**, ha a sprintcél elavul. |
| **Sprinttervezés** (*Sprint Planning*, ≤ 8 óra) | a Scrum csapat (szükség esetén meghívottak) | **Három témája:** (1) **Miért** értékes ez a sprint, ebből lesz a **sprintcél**; (2) **mit** lehet elkészíteni, vagyis a kiválasztott backlogtételek a kapacitás és a korábbi teljesítmény alapján; (3) **hogyan** készül el, vagyis a tételek kisebb, jellemzően legfeljebb egynapos feladatokra bontása. Az eredmény a **sprint-backlog**. |
| **Napi Scrum** (*Daily Scrum*, 15 perc) | **a fejlesztők** (a termékgazda és a Scrum Master csak akkor, ha a backlogon dolgozik) | Minden nap ugyanakkor, ugyanott. Vizsgálja a sprintcél felé haladást, és megtervezi a következő 24 órát. A klasszikus három kérdés (mit csináltam, mit fogok, mi akadályoz) **lehetséges formátum**, a 2020-as útmutató már nem írja elő. |
| **Sprint-áttekintés** (*Sprint Review*, ≤ 4 óra) | a Scrum csapat és a **meghívott érintettek** | Az inkrementum bemutatása és vizsgálata, munkamegbeszélés, nem csak prezentáció. A környezet változásai alapján **a Product Backlog módosul**, és ez a következő tervezés bemenete. |
| **Sprint-visszatekintés** (*Sprint Retrospective*, ≤ 3 óra) | a Scrum csapat | Az **emberek, a kapcsolatok, a folyamatok, az eszközök és a „kész” definíciója** szempontjából mi ment jól és mi nem. A leghasznosabb javításokat a következő sprintben bevezetik. |

A **backlogfinomítás** (*refinement*, régebben *grooming*) **nem esemény**, hanem folyamatos tevékenység: a tételek pontosítása, felbontása és becslése, jellemzően a fejlesztők kapacitásának legfeljebb ~10%-a.

### 4.4. Termékek (*artifacts*) és vállalásaik

| Termék | Mi ez? | Vállalás (*commitment*), 2020 |
|---|---|---|
| **Product Backlog** | a termék fejlesztéséhez szükséges összes munka **sorba rendezett**, változó listája. Az egyetlen munkaforrás. | **Termékcél** (*Product Goal*): a termék jövőbeli állapota, a hosszú távú cél |
| **Sprint Backlog** | a sprintre kiválasztott tételek, a megvalósítás terve és a sprintcél. A fejlesztők napra kész terve. | **Sprintcél** (*Sprint Goal*): a sprint egyetlen célja, rugalmasságot ad a tételek között |
| **Inkrementum** | Az eddigi összes inkrementummal együtt **működő**, ellenőrzött, **használható** lépés a termékcél felé. Egy sprintben több is készülhet. | **„Kész” definíciója** (*Definition of Done*): a minőségi kritériumok, amelyeknek egy tételnek meg kell felelnie (például kódellenőrzés, tesztek, dokumentáció, telepíthetőség). Ami nem felel meg, az nem kerül bemutatásra. |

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

*A kék vonal az ideális fölött halad. A 3. napon egy akadály miatt nem fogy a munka, ami a napi scrumon kiderül. A sprint második felében a csapat napi 6 ponttal behozza a lemaradást. Ha az utolsó sprintek velocityje 35, 40 és 36 pont (átlag 37), akkor egy 120 pontos hátralék nagyjából 120 / 37 ≈ 3,2, vagyis négy sprint.*

## 5. Hagyományos és agilis összevetése

| Szempont | Hagyományos (vízesés, RUP-szerű) | Agilis (Scrum, XP) |
|---|---|---|
| Tervezés | **előre**, részletes terv, a hatókör rögzített | Folyamatos. Az **idő és a költség rögzített** (sprintek, csapat), a **hatókör változik**. |
| Követelmények | a specifikációban lezárva, változáskezelési eljárással | a backlogban, sorrend szerint, bármikor módosíthatók |
| Szállítás | egyszer, a végén (vagy kevés nagy kiadás) | minden sprint végén használható inkrementum |
| Ügyfél | elején és végén (specifikáció, átvétel) | folyamatosan (termékgazda, sprint-áttekintés) |
| Dokumentáció | átfogó, a fázisok terméke | „éppen elég”, a működő szoftver a fő mérce |
| Csapat | szerepek szerinti, hierarchikus, projektmenedzser irányít | keresztfunkcionális, önmenedzselő |
| Kockázat | későn derül ki | rövid visszacsatolási hurkok |
| Mikor jó? | stabil követelmények, szabályozott vagy szerződéses környezet, biztonságkritikus rendszer | bizonytalan vagy változó igények, gyors piaci visszajelzés, termékfejlesztés |

A gyakorlatban gyakori a **hibrid**: például előre tervezett architektúra és szerződéses keret mellett agilis sprintek, vagy egy szabályozott iparágban dokumentált V-modell-szerű tesztelés agilis fejlesztéssel.

## 6. Gyakori tévedések

Ezek a kapott jegyzetben és az előadásanyagban is előfordulnak.

- **Az agilis értékek „szemben” megfogalmazása.** (kapott PDF: „az egyének és interaktivitás, szemben a folyamatokkal”) A kiáltvány szerint a bal oldalt **többre értékeljük**, de a jobb oldal is értékes. Az agilis nem tagadja a dokumentációt, a tervet vagy a szerződést.
- **„2. alapelv: a követelmények késői változtatása nem okoz problémát.”** Az eredeti: **üdvözöljük** a változó követelményeket, mert az ügyfél versenyelőnyét szolgálják. A változásnak ára van, de az agilis folyamat úgy van kialakítva, hogy kezelni tudja.
- **„Az agilis fő célja a fejlesztési idő radikális csökkentése.”** A cél az **érték korai és folyamatos szállítása** és a **változáshoz való alkalmazkodás**. A rövid ciklus ennek eszköze, nem célja.
- **„A fejlesztőcsapat optimális mérete 6–8 fő, 3 alatt és 9 fölött hátrányos.”** Ez a régebbi (2017-es) Scrum Guide szerinti „Development Team” 3–9 fős ajánlása. A **2020-as** útmutatóban nincs külön fejlesztőcsapat: a teljes **Scrum csapat jellemzően legfeljebb 10 fő** (termékgazdával és Scrum Masterrel együtt).
- **„A sprinttervezés két részből áll: mit és hogyan.”** 2020 óta **három** témája van: **miért** (sprintcél), **mit** és **hogyan**.
- **„A napi Scrumon mindenki elmondja a három kérdést, a Scrum Master vezeti.”** A napi Scrum a **fejlesztőké**. A Scrum Master gondoskodik róla, hogy megtörténjen, de nem ő vezeti. A három kérdés csak egy lehetséges formátum.
- **„A sprint része a backlog grooming.”** A finomítás **folyamatos tevékenység**, nem Scrum-esemény.
- **„1 hónapos sprintnél a review 4 órás, a retro 3 órás.”** Ezek **maximumok** (időkeretek), nem előírt hosszak.
- **„A Scrum Master vezeti a fejlesztőcsapatot.”** Nem irányít és nem oszt ki feladatot. **Szolgálva vezet**: tanít, coachol, akadályt hárít. A csapat önmenedzselő.
- **„Vízesés: Royce (1970) ezt javasolta.”** Royce cikke éppen a tisztán lineáris modell **kockázatairól** szólt, és iterációt, visszacsatolást, prototípust javasolt. A „vízesés” elnevezés és a merev értelmezés később ragadt rá.
- **„A szoftverkrízis 1967.”** (Szoftvertechnológia 1. előadás) A fogalom és a „software engineering” kifejezés az **1968-as** NATO-konferenciához (Garmisch) köthető.
- **„Az iteratív és az inkrementális ugyanaz.”** Az inkrementális **új darabokat ad hozzá**, az iteratív **ugyanazt dolgozza át**. A modern módszerek a kettőt kombinálják.

## Szóbeli próba

1. Mi volt a szoftverkrízis, és mi a szoftvertechnológia célja? Mik a fejlesztés alaptevékenységei?
2. Írd le a vízesésmodellt! Mikor jó, és mik a hátrányai? Mit tesz hozzá a V-modell?
3. Mi az evolúciós fejlesztés? Mi a különbség a feltáró és az eldobható prototípus között?
4. Mi a különbség az inkrementális és az iteratív fejlesztés között? Mondj példát!
5. Rajzold fel a spirálmodell egy menetét! Mi a kockázatelemzés szerepe?
6. Mi a RUP három jellemzője? Mi a négy fázis, és mi a céljuk és mérföldkövük?
7. Mondd el az Agilis kiáltvány négy értékét pontosan! Mit jelent a „többre értékeljük”?
8. Sorolj fel legalább hat agilis alapelvet!
9. Miben különbözik a Scrum, az XP és a Kanban?
10. Mik a Scrum pillérei és értékei? Miért empirikus?
11. Mi a termékgazda, a Scrum Master és a fejlesztők felelőssége? Ki szakíthat meg egy sprintet?
12. Mondd végig egy sprint eseményeit időkeretekkel! Mi a sprinttervezés három témája?
13. Mik a Scrum termékei, és milyen vállalás tartozik mindegyikhez?
14. Mit mutat a burndown-diagram, és mire jó a velocity? Mire nem szabad használni?
15. Hasonlítsd össze a hagyományos és az agilis megközelítést! Mikor melyiket választanád?

## Források

- [Hivatalos tételsor, SPECALK-2022-8](../../README.md#specalk) · Kapott SPECALK 8 kidolgozás, 1–7. oldal (helyi forrás)
- Szoftvertechnológia (Varga Bálint) előadások: 1. óra (szoftverkrízis, Boehm-definíció, modellek), 2. óra (SDLC, telepítési stratégiák, vízesés, iteratív, inkrementális, spirál, agilis), 3. óra (követelmények, MoSCoW), 8. óra (tesztelés, V-modell, verifikáció és validáció) (helyi forrás)
- I. Sommerville: *Software Engineering*, 10. kiadás (2015): folyamatmodellek, prototípus, inkrementális szállítás, RUP
- B. W. Boehm: *A Spiral Model of Software Development and Enhancement*, IEEE Computer, 1988; W. W. Royce: *Managing the Development of Large Software Systems*, 1970
- P. Kruchten: *The Rational Unified Process: An Introduction*
- [Agilis kiáltvány és a 12 alapelv](https://agilemanifesto.org/iso/hu/manifesto.html) (2001, magyar fordítás)
- K. Schwaber, J. Sutherland: [The Scrum Guide](https://scrumguides.org/scrum-guide.html) (2020)
- K. Beck: *Extreme Programming Explained*; D. J. Anderson: *Kanban*
