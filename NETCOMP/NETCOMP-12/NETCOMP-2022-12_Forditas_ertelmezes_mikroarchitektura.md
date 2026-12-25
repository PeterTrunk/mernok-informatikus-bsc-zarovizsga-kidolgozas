# NETCOMP-2022-12 – Fordítás és értelmezés, a gép szintjei és a mikroarchitektúra

> Ismertesse a fordítás és értelmezés menetét, különbségeit, a nyelvi szintek jelentőségét. Hogy jelenik meg az értelmezés a CPU-ban? Ismertesse a számítógép architektúra absztrakt szintjeit, a szintek feladatát. Ismertesse a mikroarchitektúra szint feladatait. Mi az adatút, mi irányítja a működését? Mik a mikroutasítások? Mely regisztereken keresztül kommunikál a memóriával az adatút?

**A felelet váza:**

1. nyelvek és virtuális gépek;
2. **fordítás** és **értelmezés**, összevetésük, vegyes megoldások;
3. a **többszintű gép** 0–5. (és −1.) szintje, a szintek feladata;
4. az értelmezés a CPU-ban: a mikroprogram mint az ISA értelmezője, a betöltés–dekódolás–végrehajtás ciklus;
5. a **mikroarchitektúra** feladata Tanenbaum Mic-1 példáján:
   - **adatút** (regiszterek, ALU, léptető, B- és C-sín),
   - **időzítés**, **memóriakapcsolat** (MAR/MDR, PC/MBR),
   - **mikroutasítás** és **vezérlőegység** (vezérlőtár, MPC, MIR),
   - egy utasítás mikroprogramja (IADD).

## 1. Nyelvek, virtuális gépek

- A hardver csak a saját, nagyon egyszerű **gépi nyelvét** (L0) érti: kis számú, primitív utasítás, például „add össze”, „ugorj, ha nulla”. Embernek ezen programozni nehéz és lassú.
- Ezért egy **kényelmesebb nyelvet** (L1) tervezünk, és ezen írjuk a programot.
- Két kérdés marad: hogyan futtatja a gép az L1 programot, ha csak L0-t ért? Erre két válasz van, a **fordítás** és az **értelmezés**.
- Másképp nézve: képzeljünk el egy **virtuális gépet** (M1), amelynek a gépi nyelve L1. Ha ez a gép olcsón megépíthető lenne, nem kellene L0. A gyakorlatban fordítóval vagy értelmezővel **megvalósítjuk** M1-et az M0 valódi gépen.
- A gondolatot ismételve **nyelvek és virtuális gépek hierarchiája** jön létre, ahol minden szint az alatta lévőre épül. Ez a **többszintű gép** (lásd 3. fejezet).

## 2. Fordítás és értelmezés

### 2.1 A két módszer menete

**Fordítás** (*translation, compilation*):

1. Az L1 nyelvű program **minden utasítását** helyettesítjük az L0 nyelv utasításainak egy **vele egyenértékű sorozatával**.
2. Így egy **új, teljes egészében L0 nyelvű** program jön létre (például tárgykód, amelyből a szerkesztő további modulokkal együtt készíthet végrehajtható fájlt).
3. Az L1 programtól „megszabadulunk”: a számítógép memóriájába az **L0 programot töltjük**, és az fut, **az vezérli** a gépet.

Részletesebben, például C-ben:

```text
forrásprogram (C) → előfeldolgozó → fordító (elemzés, optimalizálás) → assembly
                  → assembler → tárgykód (.o) → szerkesztő (+ könyvtárak) → futtatható program
                  → betöltő → memóriában fut
```

**Értelmezés** (*interpretation*):

1. Írunk egy L0 nyelvű programot, az **értelmezőt** (*interpreter*), amely az L1 programot **bemenő adatként** kezeli.
2. Az értelmező az L1 program **következő utasítását beolvassa és elemzi**, majd a vele egyenértékű L0 utasítássorozatot **azonnal végrehajtja**.
3. Utána jön a következő L1 utasítás. **Nem keletkezik lefordított program**: a gépet végig az **értelmező** vezérli, számára az L1 program csak adat.

```mermaid
flowchart TB
    subgraph E["Értelmezés"]
        direction TB
        E1["L1 program<br/>(bemenő adat)"] --> E2["Értelmező (L0 program):<br/>következő L1 utasítás beolvasása"]
        E2 --> E3["elemzés, dekódolás"]
        E3 --> E4["az egyenértékű L0 sorozat<br/>AZONNALI végrehajtása"]
        E4 --> E2
    end
    subgraph F["Fordítás"]
        direction TB
        F1["L1 program<br/>(forráskód)"] --> F2["Fordítóprogram:<br/>a TELJES program átírása"]
        F2 --> F3["L0 program<br/>(tárgykód, végrehajtható)"]
        F3 --> F4["betöltés a memóriába,<br/>a gép az L0 programot futtatja"]
    end
```

Mindkét módszer végül **L0 utasítássorozatok végrehajtásával** teljesíti az L1 utasításait. A különbség az, **mikor** és **hányszor** történik az átírás, és **ki vezérli** a gépet futás közben.

### 2.2 Összehasonlítás

A táblázat az előre natív kódra fordítás és a tiszta értelmezés tipikus esetét hasonlítja össze. A megvalósítás módja egy adott nyelvhez is többféle lehet.

| Szempont | **Fordítás** | **Értelmezés** |
|---|---|---|
| Mikor alakul át a program? | **egyszer, előre**, futás előtt | **futás közben**, minden végrehajtáskor újra |
| Mi fut? | a lefordított **L0 program** | az **értelmező**, az L1 program csak adat |
| Futási sebesség | a fordító előre optimalizálhat | a műveletek kiválasztása és végrehajtása többletmunkát okozhat, de a forrást nem kell minden ciklusban újra feldolgozni |
| Indulás | a fordítás korábban megtörténik, betöltés még szükséges | a futtató betölti és előkészítheti a programot |
| Hibák felismerése | számos szintaktikai és típushiba előre kiderül, futási hiba így is lehet | szintaktikai hibát az értelmező is észlelhet induláskor, egy végrehajtott művelet hibája később derülhet ki |
| Hordozhatóság | a natív kód célplatformhoz kötött, a köztes kód hordozható lehet | kompatibilis értelmező és könyvtárak kellenek |
| Fejlesztés | módosítás, újrafordítás, futtatás | gyakran interaktív kipróbálás is lehetséges |
| Memória | a programkód, az adatok és szükség szerint a futtatókönyvtárak | az értelmező és az értelmezett program reprezentációja is helyet foglal |
| Forráskód | nem kell kiadni | a forrás (vagy a köztes kód) kell a futtatáshoz |
| Példa | C, C++, Rust, Fortran, assembly (assemblerrel) | régi BASIC, shell-szkript, Python (bájtkód-értelmezővel), JavaScript (eredetileg) |

**Vegyes megoldások:** mindkét módszert és egyre gyakrabban a kettő kombinációját használják.

- **Fordítás köztes kódra, majd értelmezés:**
  - a Java forráskódból **bájtkód** lesz (egy ISA-szerű nyelv),
  - a JVM ezt értelmezheti, illetve gépi kódra is fordíthatja,
  - ugyanaz a bájtkód több platformon is futhat, ha rendelkezésre áll a megfelelő JVM és minden szükséges függőség.
  - A CPython is dolgozik bájtkóddal. A .NET köztes nyelve a CIL, amelyből például JIT-fordító készíthet natív kódot.
- **Futás közbeni fordítás** (JIT, *just-in-time*):
  - a virtuális gép a **gyakran futó** részeket futás közben gépi kódra fordítja,
  - utána azokat már natívan futtatja (Java HotSpot, JavaScript V8, .NET).
  - Így közel a fordított kód sebességét adja, és megtartja a hordozhatóságot.
- **A hardver is értelmez:** az utasításkészlet (ISA) gépi utasításait sok processzorban egy **mikroprogram értelmezi** (4. fejezet).

### 2.3 Miért jók a nyelvi szintek?

- **Absztrakció:** minden szinten csak az alatta lévő szint **virtuális gépét** kell ismerni, a valódi hardvert nem. A Java-programozónak nem kell tudnia, hány regiszter van.
- **Munkamegosztás:** az alsó szinteket hardver- és **rendszerprogramozók** készítik (fordítók, értelmezők, OS). A felső szinteket az **alkalmazásfejlesztők** használják.
- **Hordozhatóság és kompatibilitás:**
  - ugyanaz a program más hardveren is fut, ha az alsóbb szintet ott is megvalósították,
  - ugyanaz az ISA különböző mikroarchitektúrákon is megvalósítható. Egy x86-program így fut egy 20 évvel újabb processzoron is.
- **Hardver és szoftver határa elmosódik:** amit egy gép hardverrel végez, azt egy másik szoftverrel (mikroprogrammal, értelmezővel) is megoldhatja, és fordítva. Ez a **hardver–szoftver ekvivalencia**.

## 3. A számítógép absztrakt szintjei (a többszintű gép)

Tanenbaum hatszintű modellje (+ az eszközszint). Egy szint **architektúrája** az a halmaz, amit az adott szint programozója lát: **adattípusok, műveletek, szolgáltatások**.

```mermaid
flowchart TB
    L5["5. Problémaorientált nyelvi szint<br/>(C, Java, Python, SQL)"] -- "fordítás (fordítóprogram)" --> L4
    L4["4. Assembly nyelvi szint<br/>(az alsóbb szintek szimbolikus nyelve)"] -- "fordítás (assembler)" --> L3
    L3["3. Operációs rendszer gépi szintje<br/>(ISA + rendszerhívások: fájlok, processzusok, virtuális memória)"] -- "részben értelmezés<br/>(operációs rendszer)" --> L2
    L2["2. Utasításrendszer-architektúra szintje (ISA)<br/>(gépi utasítások, regiszterek, memóriamodell)"] -- "értelmezés (mikroprogram)<br/>vagy közvetlen hardveres végrehajtás" --> L1
    L1["1. Mikroarchitektúra szintje<br/>(regiszterek, ALU, adatút, vezérlés)"] -- "hardver" --> L0
    L0["0. Digitális logikai szint<br/>(kapuk, flip-flopok, regiszterek)"] --> LM1
    LM1["−1. Eszközszint<br/>(tranzisztorok, fizika)"]
    classDef app fill:#e3f2fd,stroke:#1565c0,color:#000
    classDef sys fill:#fff3e0,stroke:#e65100,color:#000
    classDef hw fill:#e8f5e9,stroke:#2e7d32,color:#000
    class L5,L4 app
    class L3,L2 sys
    class L1,L0,LM1 hw
```

| Szint | Neve | Feladata, elemei | Hogyan valósul meg? |
|---|---|---|---|
| **5** | **Problémaorientált nyelv** | Alkalmazásfejlesztőknek szánt **magas szintű nyelvek** (C, C++, Java, Pascal), akár egy szakterülethez igazítva (SQL, MATLAB). Szavakból és jelentéssel bíró rövidítésekből állnak. | általában **fordítás** a 3. vagy 4. szintre, ritkábban értelmezés |
| **4** | **Assembly nyelv** | Az alsóbb (1–3.) szintek nyelveinek **szimbolikus** formája: mnemonikok (`ADD`, `MOV`) számok helyett, címkék, szimbolikus nevek. Közvetlenül megadható a kívánt gépi utasítás, de ettől még nem lesz automatikusan gyorsabb a program. | **fordítás** az **assemblerrel** |
| **3** | **Operációs rendszer gépi szintje** | „Kevert” szint: az ISA utasításai mellé **új szolgáltatásokat** ad, például virtuális memóriát, fájlkezelést, processzusokat és párhuzamos futtatást. Az új utasításokat (rendszerhívásokat) az **OS értelmezi**. Az ISA-ból örökölt utasításokat közvetlenül a mikroprogram vagy a hardver hajtja végre. | **részben értelmezés** (az OS értelmez) |
| **2** | **Utasításrendszer-architektúra (ISA)** | Amit a gépi kódú programozó és a **fordítóprogram** lát a gépből: **utasításkészlet**, **regiszterek**, **memóriamodell**, adattípusok, címzési módok, **kernel és felhasználói mód**. A hardver és a szoftver **határa**: itt dől el a **kompatibilitás**. Gyakran formális dokumentum rögzíti (például az ARM vagy a RISC-V specifikációja). | **értelmezés** a mikroprogrammal, vagy közvetlen hardveres végrehajtás |
| **1** | **Mikroarchitektúra** | A **CPU belső felépítése**: 8–32 (ma több) regiszter, **ALU**, **adatút**. **Az ISA szint megvalósítása.** A programozó nem látja: hogy mikroprogramozott, csővezetékes vagy szuperskaláris-e, az nem része az ISA-nak. | hardver; a vezérlés **mikroprogrammal** vagy **huzalozottan** |
| **0** | **Digitális logikai szint** | A gép valódi hardvere: **kapuk** (AND, OR, NOT…), belőlük 1 bites tárolók (flip-flopok), regiszterek, összeadók. Csak két logikai érték van (0 és 1, például 0–1 V és 2–5 V). | áramkörök |
| **−1** | **Eszközszint** | A kapukat alkotó **tranzisztorok**, az elektronikai tervezés világa. Nem része a számítógép-architektúra tárgyának. | fizika |

- **Az 1., 2. és 3. szint** nyelvei **numerikusak** (hosszú számsorozatok), ami a gépnek kedvező, az embernek nem. **A 4. szinttől** a nyelvek szavakból és rövidítésekből állnak.
- A **2. szintet** megvalósíthatja közvetlen hardver vagy mikroprogram. A **3. szint** OS-szolgáltatásait rendszerhívásokon át érjük el. Egy közönséges összeadás végrehajtásához például nem hívunk operációs rendszert.
- **Az alsó három szint** elsősorban a **magasabb szintek fordítóinak és értelmezőinek** futtatására szolgál. Ezeket **rendszerprogramozók** írják. **A 4. szinttől** felfelé az **alkalmazásfejlesztők** dolgoznak.

## 4. Hogyan jelenik meg az értelmezés a CPU-ban?

A CPU a gépi (ISA-szintű) utasításokat maga is **értelmezi**. Ez a **betöltés–dekódolás–végrehajtás** (*fetch–decode–execute*) ciklus:

1. a következő utasítás **beolvasása** a memóriából az utasításregiszterbe, a **PC** által mutatott címről;
2. a **PC** növelése, hogy a következő utasításra mutasson;
3. az utasítás **típusának meghatározása** (dekódolás);
4. ha az utasítás memóriabeli **adatot** használ, annak a helyének meghatározása;
5. az adat **beolvasása** egy belső regiszterbe;
6. az utasítás **végrehajtása**;
7. vissza az 1. lépéshez.

Ez egy **értelmező program** váza. Tanenbaum hangsúlyozza, hogy a gépi utasításokat végrehajtó egység **lehet program is**, nem kell feltétlenül hardvernek lennie. Ez a **mikroprogramozás** (Wilkes, 1951):

- A **mikroarchitektúra szintjén** egy **mikroprogram** fut egy egyszerű hardveren, és az **ISA-szint utasításait értelmezi**: beolvassa, dekódolja, és mikroutasítások sorozatával végrehajtja őket.
- Előnye, hogy egyszerű hardverrel **bonyolult, gazdag** utasításkészlet valósítható meg (CISC). Az utasításkészlet bővítése vagy javítása a mikroprogram cseréjével lehetséges.
- A **RISC** irány ezzel szemben a gyakori, egyszerű utasításokat **közvetlenül, huzalozott hardverrel** hajtja végre (nincs értelmezési többlet).
- A **mai x86** vegyes megoldás: a dekódoló a gépi utasításokat **mikroműveletekre** (µop) „fordítja”, a ritka, bonyolult utasításokat mikrokód **értelmezi**. A mikrokód frissíthető, így hibajavítást és biztonsági javítást is kaphat.

A Mic-1 **főciklusa** (Main1) pontosan ez az értelmező ciklus:

```mermaid
flowchart LR
    M1["Main1:<br/>PC = PC + 1; fetch<br/>(a következő bájt olvasása MBR-be)"] --> D["goto (MBR):<br/>az MBR-ben lévő műveleti kód<br/>adja az utasítás mikroprogramjának címét<br/>(= dekódolás)"]
    D --> X["az utasítás mikroutasításai<br/>(például IADD: 3 mikroutasítás)"]
    X -- "goto Main1" --> M1
```

## 5. A mikroarchitektúra szintje

### 5.1 Feladata

- **Az ISA-szint megvalósítása:** a gépi utasítások beolvasása, értelmezése és végrehajtása.
- A tervezése az ISA-tól és az **ár- és teljesítménycéloktól** függ. Ugyanaz az ISA olcsón (mikroprogramozott, soros) vagy gyorsan (csővezetékes, szuperskaláris) is megvalósítható. **Nincs általános tervezési elv**, minden eset egyedi.
- **Részei:**
  - **regiszterek**,
  - **adatút** (sínek és kapcsolópontok),
  - **ALU** (aritmetikai-logikai egység) és **léptető**,
  - **vezérlőegység**: mikroprogram vagy huzalozott logika.
- **Feladatai:** a memória vezérlése, az utasítások betöltése, értelmezése és végrehajtása, az aritmetikai és logikai műveletek.
- A CPU így két részre bontható:
  - **adatfeldolgozó rész** (adatút: itt áramlanak az adatok),
  - **vezérlő rész** (megmondja, hogy az adatút az adott ciklusban mit csináljon).

A következő részek **Tanenbaum Mic-1** példagépét követik, amely az **IJVM** (*Integer Java Virtual Machine*: a JVM egész számos részhalmaza) utasításkészletét valósítja meg mikroprogrammal. Az előadás is ezt mutatja be.

### 5.2 Az adatút

**Az adatút** (*data path*) a CPU-nak az a része, amely az **ALU-t a bemeneteivel és kimeneteivel együtt** tartalmazza. **Alapfeladata:**

1. kiválaszt egy vagy két regisztert,
2. az ALU-val műveletet végeztet rajtuk (például összeadást),
3. az eredményt egy regiszterbe írja.

```mermaid
flowchart LR
    MEM[("Memória")]
    MR["Memóriaregiszterek<br/>MAR (szócím) · MDR (szó)<br/>PC (bájtcím) · MBR (bájt)"]
    OR["További regiszterek<br/>SP · LV · CPP · TOS · OPC"]
    H["H (tartó)"]
    ALU["ALU<br/>6 vezérlőjel<br/>kimenet: N, Z"]
    SH["Léptető<br/>SLL8, SRA1"]
    MEM <-. "rd / wr: 32 bites szó<br/>fetch: 8 bites bájt" .-> MR
    MR -- "B-sín" --> ALU
    OR -- "B-sín" --> ALU
    H -- "A bemenet" --> ALU
    ALU --> SH
    SH -- "C-sín" --> MR
    SH -- "C-sín" --> OR
    SH -- "C-sín" --> H
```

- **Regiszterek** (32 bitesek):
  - **MAR** (*Memory Address Register*): memória-címregiszter,
  - **MDR** (*Memory Data Register*): memória-adatregiszter,
  - **PC** (*Program Counter*): utasításszámláló,
  - **MBR** (*Memory Buffer Register*): a beolvasott utasításbájt,
  - **SP**: veremmutató, **LV**: a lokális változók kezdete, **CPP**: a konstanstár mutatója, **TOS**: a verem tetején lévő érték másolata, **OPC**: segédregiszter,
  - **H** (*Holding*, tartó): az ALU bal (A) bemenete.
- **B-sín:** egy ciklusban **egy** regiszter (a 9 közül) tehető rá. Ez az ALU **jobb (B) bemenete**.
- **ALU:**
  - **6 vezérlőjel**: F0 és F1 választja a műveletet (ÉS, VAGY, NEM B, összeadás), ENA és ENB engedélyezi a bemeneteket, INVA invertálja A-t, INC hozzáad 1-et;
  - két **állapotbitet** ad: **N** (az eredmény negatív) és **Z** (az eredmény nulla). Ezek a feltételes ugráshoz kellenek.
- **Léptető:** SLL8 8 bittel balra léptet (1 bájt), SRA1 1 bittel jobbra (aritmetikailag).
- **C-sín:** a léptető kimenete **egyszerre több** regiszterbe is beíródhat.
- **Ugyanaz a regiszter egy ciklusban olvasható és írható is.** Például SP = SP + 1: SP a B-sínre kerül, az ALU vezérlése `1 1 0 1 0 1` (összeadás, A letiltva, B engedélyezve, növelés 1-gyel), és az eredmény a ciklus végén visszaíródik SP-be. Ez az időzítés miatt működik.

**Néhány ALU-művelet** (a 16 hasznos kombinációból, F0 F1 ENA ENB INVA INC):

| Vezérlőjelek | Eredmény | | Vezérlőjelek | Eredmény |
|---|---|---|---|---|
| 0 1 1 0 0 0 | A | | 1 1 1 1 0 0 | A + B |
| 0 1 0 1 0 0 | B | | 1 1 1 1 0 1 | A + B + 1 |
| 0 1 1 0 1 0 | NEM A | | 1 1 0 1 0 1 | B + 1 |
| 1 0 1 1 0 0 | NEM B | | 1 1 1 1 1 1 | B − A |
| 0 0 1 1 0 0 | A ÉS B | | 1 1 0 1 1 0 | B − 1 |
| 0 1 1 1 0 0 | A VAGY B | | 1 1 0 0 1 0 | −1 |

*Ellenőrzés B − A esetén.* Az ALU az A bemenet bitjeit negálja, majd hozzáadja B-t és az INC miatt még egyet. Kettes komplemensben így pontosan B − A adódik.

### 5.3 Az adatút időzítése

Egy adatútciklus a főóra egy impulzusa alatt zajlik:

```mermaid
flowchart LR
    T0["órajel<br/>lefutó éle"] --> W["Δw<br/>a vezérlőjelek beállnak<br/>(MIR feltöltődik)"]
    W --> X["Δx<br/>a kiválasztott regiszter<br/>a B-sínen stabil"]
    X --> Y["Δy<br/>az ALU és a léptető<br/>kimenete stabil"]
    Y --> Z["Δz<br/>az eredmény a C-sínen<br/>eljut a regiszterekhez"]
    Z --> T1["következő<br/>felfutó él:<br/>regiszterek betöltése"]
```

- Az órajel hosszának elegendőnek kell lennie a **Δw + Δx + Δy + Δz** késleltetésre és a regiszterek betöltésére. Ez a **kritikus út**, ez határozza meg a maximális órajelet.
- A regiszterek az él pillanatában írnak, ezért olvashatók és írhatók ugyanabban a ciklusban.

### 5.4 Kommunikáció a memóriával: MAR, MDR, PC, MBR

**A tétel kérdése: melyik regisztereken át éri el az adatút a memóriát?** A Mic-1-nek **két memóriaportja** van:

| Port | Regiszterek | Egység | Mire? | Művelet |
|---|---|---|---|---|
| **32 bites, szócímzésű adatport** | **MAR** (cím) és **MDR** (adat) | szó (4 bájt) | **adatok** olvasása és írása (például a verem) | `rd`: MDR := memória[MAR]; `wr`: memória[MAR] := MDR |
| **8 bites, bájtcímzésű utasításport** | **PC** (cím) és **MBR** (adat) | bájt | **utasítások** (a program bájtjai) olvasása | `fetch`: MBR := memória[PC]; csak olvasni lehet |

- A **MAR szóban**, a **PC bájtban** számol. A MAR értékét a hardver **2 bittel balra tolva** teszi a címsínre (×4). Például MAR = 2 a memória **8–11. bájtját** (a 2. szót) olvassa. PC = 2 a **2. bájtot**.
- **A MAR nem kapcsolódik a B-sínre**: csak írható, olvasni nem lehet a sínre.
- **Az MBR** 8 bites értéke kétféleképpen kerülhet a B-sínre:
  - **MBR:** előjelesen kiterjesztve 32 bitre,
  - **MBRU:** előjel nélkül, a felső 24 bit nulla.
- **A memóriaművelet késleltetése:** az `rd` vagy `fetch` eredménye csak **a következő ciklus végére** jelenik meg az MDR-ben vagy az MBR-ben. Az azt követő mikroutasítás használhatja.
- Általánosabb, Mic-1-en kívüli CPU-kban is a **memóriacím-regiszter** (MAR) és a **memória-adatregiszter** (MDR, más néven MBR, *Memory Buffer Register*) a memóriakapcsolat két regisztere. Az utasítás onnan az **utasításregiszterbe** (IR) kerül.

### 5.5 Mikroutasítások

A **mikroutasítás** egy **adatútciklus összes vezérlőjelét** tartalmazó bitminta. Megmondja:

- melyik regiszter menjen a B-sínre,
- mit csináljon az ALU és a léptető,
- mely regiszterekbe írjuk a C-sín értékét,
- milyen memóriaművelet induljon,
- **melyik legyen a következő mikroutasítás**.

**Hány bit kell?** 29 vezérlőjel:

- 9 jel a C-sínről való íráshoz (melyik regiszterbe),
- 9 jel a B-sínre íráshoz (melyik regiszterből),
- 8 jel az ALU-nak és a léptetőnek,
- 3 jel a memóriának.

A B-sínre egyszerre **csak egy** regiszter kerülhet. Ezért a 9 jel **4 bitre kódolható** (2⁴ = 16 ≥ 9, egy dekódoló bontja ki), így **24 bit** marad az adatút vezérlésére. Ehhez jön a **következő cím** (9 bit) és az **ugrásvezérlés** (3 bit). Összesen **36 bit**.

| Mező | Bit | Jelentése |
|---|---|---|
| **Addr** | 9 | a következő mikroutasítás címe (a vezérlőtárban) |
| **JAM** | 3 | hogyan választódik a következő mikroutasítás: JMPC, JAMN, JAMZ |
| **ALU** | 8 | SLL8, SRA1, F0, F1, ENA, ENB, INVA, INC |
| **C** | 9 | mely regiszterekbe írjuk a C-sínt (H, OPC, TOS, CPP, LV, SP, PC, MDR, MAR) |
| **Mem** | 3 | WRITE, READ, FETCH |
| **B** | 4 | melyik regiszter kerüljön a B-sínre (kódolva) |

**A mikroutasítások jelölése (MAL, *Micro Assembly Language*):** egy sor = egy ciklus. Néhány példa:

| MAL-sor | Jelentése |
|---|---|
| `SP = SP + 1; rd` | SP növelése, és olvasás indítása (a cím a MAR-ból) |
| `MAR = SP = SP − 1; rd` | SP csökkentése, az eredmény a MAR-ba is, olvasás indítása |
| `H = TOS` | TOS átmásolása H-ba (az ALU bal bemenetére) |
| `MDR = TOS = MDR + H; wr; goto Main1` | összeadás, az eredmény két regiszterbe, írás a memóriába, vissza a főciklusba |
| `PC = PC + 1; fetch; goto (MBR)` | a főciklus: következő bájt beolvasása, ugrás a műveleti kód szerint |

Nem minden „értelmesnek látszó” sor szabályos.

- **`MDR = SP + MDR` hibás:** a B-sínre egyszerre csak egy regiszter mehet, a másik összeadandónak H-ban kell lennie.
- **`H = H − MDR` hibás:** a kivonandó csak H lehet (B − A forma).

### 5.6 Mi irányítja az adatutat? A vezérlőegység

**Mikroprogramozott vezérlés** (Mic-1):

- **Vezérlőtár** (*control store*): **512 × 36 bites**, **csak olvasható** memória, benne a **mikroprogram**. Ez nem a főmemória.
- **MPC** (*MicroProgram Counter*): a vezérlőtár címregisztere, a soron következő mikroutasítás címe.
- **MIR** (*MicroInstruction Register*): a vezérlőtár adatregisztere. Az **érvényes mikroutasítást** tartalmazza, és a **bitjei közvetlenül meghajtják az adatút vezérlőjeleit**.
- A Mic-1-ben, a hagyományos mikroprogramozott gépektől eltérően, a mikroutasítások **nem sorrendben** követik egymást. Minden mikroutasítás **maga mondja meg**, melyik jön utána (Addr mező).

```mermaid
flowchart TB
    CS["Vezérlőtár<br/>512 × 36 bit<br/>(mikroprogram)"] --> MIR["MIR<br/>Addr | JAM | ALU | C | Mem | B"]
    MPC["MPC"] --> CS
    MIR -- "ALU, C, B, Mem bitek:<br/>vezérlőjelek" --> DP["ADATÚT<br/>(regiszterek, ALU, léptető)"]
    DP -- "N, Z jelzőbit<br/>(flip-flopokban tárolva)" --> NEXT
    MIR -- "Addr, JAM" --> NEXT["Következőcím-logika<br/>(magas bit: JAMN/JAMZ)<br/>(JMPC: MBR OR Addr)"]
    MBR["MBR<br/>(műveleti kód)"] --> NEXT
    NEXT --> MPC
```

**Egy ciklus menete:**

1. A ciklus elején a **MIR feltöltődik** az MPC által mutatott vezérlőtárbeli szóval (Δw).
2. A MIR bitjei vezérlik az adatutat: a regiszter a B-sínre megy, az ALU és a léptető számol, az eredmény a C-sínre és a regiszterekbe kerül (Δx, Δy, Δz). Az **N és Z** értéke flip-flopokba kerül.
3. **Ezzel párhuzamosan** a következőcím-logika kiszámítja az új MPC-t:
   - alapesetben **MPC := Addr**,
   - **JAMN** vagy **JAMZ** esetén az MPC **legfelső bitje** N-nel, illetve Z-vel VAGY-olódik. Így **feltételes elágazás** lesz: ha az Addr felső bitje 0 és JMPC inaktív, az Addr vagy az Addr + 256 a következő cím. Például 0x034 és 0x134 a két lehetséges ág. Ha a felső bit már 1, a VAGY nem tudja törölni;
   - **JMPC** esetén az MPC alsó 8 bitje az **MBR-rel** (a beolvasott műveleti kóddal) VAGY-olódik. Ez a **többirányú elágazás** (`goto (MBR)`): a `Main1` sorban Addr = 0, így az utasítás mikroprogramja a vezérlőtárban **a műveleti kódjával egyező címen** kezdődik. Ez a **dekódolás**.

**Huzalozott vezérlés** (a mikroprogram alternatívája):

- a vezérlőjeleket közvetlenül **kombinációs logika** állítja elő a műveleti kódból és az állapotból,
- **gyorsabb**, mert nincs vezérlőtár-olvasás, de **merev**: a módosítás új áramkört jelent,
- RISC processzorokban és a modern CPU-k gyakori utasításainál használják.

### 5.7 Egy utasítás teljes végrehajtása: IADD

Az IJVM **veremgép**. Az IADD a verem két felső szavát kiveszi, és az összegüket teszi a verembe. A verem tetején lévő értéket a TOS regiszter is tárolja.

| Címke | Mikroutasítás | Mit csinál? |
|---|---|---|
| `Main1` | `PC = PC + 1; fetch; goto (MBR)` | Az előző fetch már betöltötte az IADD kódját (0x60) az MBR-be. A goto (MBR) a 0x60-as vezérlőtárcímre ugrik. Közben a következő bájt beolvasása elindul. |
| `iadd1` | `MAR = SP = SP − 1; rd` | A veremmutató csökken (a második elem címe), olvasás indul. |
| `iadd2` | `H = TOS` | A verem teteje (TOS) H-ba kerül, az ALU bal bemenetére. Ezalatt megjön az olvasás eredménye az MDR-be. |
| `iadd3` | `MDR = TOS = MDR + H; wr; goto Main1` | Összeadás. Az eredmény a TOS-ba és az MDR-be kerül, majd az új verem tetejére íródik. Vissza a főciklusba. |

Egy IADD tehát **4 mikroutasítás** (a főciklussal együtt), azaz **4 adatútciklus**.

Például ha a veremben a 7 és az 5 volt (TOS = 5), utána a veremben egyetlen 12 marad, SP eggyel kisebb, és TOS = 12.

**Más utasítások mikroprogramja** (az előadás jegyzetéből):

| Utasítás | Mikroprogram (Main1 után) |
|---|---|
| **DUP** (a verem tetejének megkettőzése) | `MAR = SP = SP + 1` · `MDR = TOS; wr; goto Main1` |
| **POP** (a verem tetejének eldobása) | `MAR = SP = SP − 1; rd` · (várakozás az olvasásra) · `TOS = MDR; goto Main1` |
| **BIPUSH b** (bájt a verembe) | `SP = MAR = SP + 1` · `PC = PC + 1; fetch` · `MDR = TOS = MBR; wr; goto Main1` |

### 5.8 Az IJVM és egy Java-programrészlet fordítása

Az IJVM memóriája négy területre oszlik:

- **konstanstár** (a CPP mutat rá),
- **lokális változók kerete** (LV),
- **operandusverem** (SP),
- **metódusterület**, vagyis a programkód (PC, bájtcímzés).

Néhány utasítás (hexa kód, mnemonik):

- `0x10 BIPUSH b`: bájt a verembe,
- `0x15 ILOAD v`: lokális változó a verembe,
- `0x36 ISTORE v`: a veremből lokális változóba,
- `0x60 IADD`, `0x64 ISUB`: összeadás, kivonás a verem két felső elemén,
- `0x9F IF_ICMPEQ off`: ugrás, ha a két felső elem egyenlő,
- `0xA7 GOTO off`: feltétel nélküli ugrás.

**A Java-forrás** (Tanenbaum példája):

```java
i = j + k;
if (i == 3) k = 0;
else j = j - 1;
```

**IJVM-re fordítva** (ez már a fordítás eredménye, amelyet aztán a Mic-1 mikroprogramja értelmez):

```text
      ILOAD j          // verem: j
      ILOAD k          // verem: j, k
      IADD             // verem: j+k
      ISTORE i         // i = j+k, verem üres
      ILOAD i          // verem: i
      BIPUSH 3         // verem: i, 3
      IF_ICMPEQ L1     // ha i == 3, ugrás L1-re (a verem kiürül)
      ILOAD j          // verem: j
      BIPUSH 1         // verem: j, 1
      ISUB             // verem: j-1
      ISTORE j         // j = j-1
      GOTO L2
L1:   BIPUSH 0
      ISTORE k         // k = 0
L2:
```

Egy kis IJVM-értelmezővel lefuttatva:

- **j = 1, k = 2** esetén **i = 3, k = 0**: az L1 ág fut;
- **j = 5, k = 2** esetén **i = 7, j = 4**: az else ág fut.

Ez a példa egyben mutatja a teljes láncot. A Java-forrást a **fordító** IJVM-re **fordítja**. Az IJVM-utasításokat a **mikroprogram értelmezi**. A mikroutasításokat a **hardver** (adatút) hajtja végre.

## 6. Gyakori tévedések

Ezek az örökölt jegyzetekben is előfordulnak.

- **„A −1. és a 0. szint adja a választ arra, hogyan jelenik meg az értelmezés a CPU-ban.”** Az értelmezés a **mikroarchitektúra (1.) szintjén** jelenik meg. A **mikroprogram** az ISA (2.) szint utasításait **értelmezi** a betöltés–dekódolás–végrehajtás ciklusban (Mic-1: `Main1`, `goto (MBR)`). A 0. és −1. szint csak a hardveralapot adja.
- **„A mikroarchitektúrának tartalmaznia kell egy mikroprogramot a ROM-ban.”** Nem kell: a vezérlés lehet **huzalozott** is (RISC, a modern CPU-k gyakori utasításai). A Mic-1 történetesen mikroprogramozott.
- **A szintek számozása és neve** (az egyik örökölt rész szerint 1–7. szint, köztük egy „utánértelmezési” és egy „alkalmazási szint”). Tanenbaum modelljében **0–5. szint** van (és a −1. eszközszint):
  - 0 digitális logika,
  - 1 mikroarchitektúra,
  - 2 **utasításrendszer-architektúra (ISA)**,
  - 3 operációs rendszer gépi szintje,
  - 4 assembly,
  - 5 problémaorientált nyelv.
- **„MBR = Memory Byte Register.”** Tanenbaumnál **Memory Buffer Register** (memóriapuffer-regiszter). Igaz, hogy a Mic-1-ben bájtot tartalmaz, és a 8 bites porthoz tartozik.
- **„Az utasítás a PC → MAR → MDR → IR úton jön be.”** Ez egy általános CPU-modellre igaz. A **Mic-1** viszont az utasításbájtokat a **külön 8 bites porton** olvassa: **PC → MBR**, a `fetch` művelettel. Az adatokat olvassa a **MAR/MDR** porton.
- **„Az adatút működését a vezérlőtár irányítja.”** Pontosabban a **vezérlőegység**: a vezérlőtárból (mikroprogram) az **MPC** által kiválasztott mikroutasítás a **MIR**-be kerül, és **annak bitjei** hajtják meg a vezérlőjeleket. A következő címet a következőcím-logika számolja (Addr, JAM, N, Z, MBR).
- **„Értelmezésnél nem fordítja le az egész kódot” = „az értelmezés gyorsabb”.** Fordítva: az értelmezés **elindulni** gyorsabb, de **futni lassabb**, mert minden utasítást minden végrehajtáskor újra elemez. Ezért kombinálják a kettőt (bájtkód + JIT).
- **„A fordítás után az L1 program eldobásra kerül.”** A **futáshoz** valóban nem kell. A forráskódot persze megtartjuk a fejlesztéshez és az újrafordításhoz.

## Szóbeli próba

1. Mi a különbség a fordítás és az értelmezés menete között? Ki vezérli a gépet futás közben az egyik és a másik esetben?
2. Hasonlítsd össze a kettőt sebesség, hordozhatóság, hibafelismerés és fejlesztés szempontjából! Mi a JIT?
3. Mi a virtuális gép és a többszintű gép? Miért jók a nyelvi szintek?
4. Sorold fel a 0–5. szintet a feladatukkal együtt! Melyiket fordítják és melyiket értelmezik?
5. Mi tartozik az ISA szinthez, és mi nem? Miért itt dől el a kompatibilitás?
6. Hogyan jelenik meg az értelmezés a CPU-ban? Írd le a betöltés–dekódolás–végrehajtás ciklust!
7. Mi a mikroarchitektúra szint feladata, és mik a részei?
8. Mi az adatút? Rajzold fel a Mic-1 adatútját (regiszterek, B- és C-sín, H, ALU, léptető)!
9. Mi a négy késleltetés egy adatútciklusban, és mi határozza meg az órajelet?
10. Mely regisztereken keresztül kommunikál az adatút a memóriával? Miben különbözik a MAR/MDR és a PC/MBR port?
11. Mi a mikroutasítás? Milyen mezői vannak, és miért 36 bites?
12. Hogyan működik a vezérlőegység (vezérlőtár, MPC, MIR)? Hogyan valósul meg a feltételes elágazás és a dekódolás (`goto (MBR)`)?
13. Mondd végig az IADD mikroprogramját!
14. Mi a különbség a mikroprogramozott és a huzalozott vezérlés között?

## Források

- [Hivatalos tételsor](../../README.md#netcomp), `netcomp-2022-hu-221024020330.pdf`, NETCOMP-2022-12. Összevetéshez `12_2022.docx` és `12_NETCOMP-2022-12.pdf`, 1–7. o.
- `varadygeza-szamitogeparchitechturak1.pdf`, 28. és 34–36. o. (szintek, értelmezés). `05_Szam_Arch_Mikroarchitektúra1.pdf`, 12–32. o. (adatút, időzítés, vezérlés).
- `06_Szam_Arch_Mikroarchitektúra2.pdf`, 16–23. o. (IADD, BIPUSH), `szarch.pdf`, 5–7. o. [Aarhus University – Mic-1 és MAL](https://cs.au.dk/~clemens/au15572/dComArk/2015/noter/Note_3/index.html), [JVM-specifikáció – a virtuális gép megvalósítása](https://docs.oracle.com/javase/specs/jvms/se6/html/Introduction.doc.html).
