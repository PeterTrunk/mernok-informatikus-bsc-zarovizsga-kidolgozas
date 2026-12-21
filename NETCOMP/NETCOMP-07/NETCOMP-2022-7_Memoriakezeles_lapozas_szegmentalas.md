# NETCOMP-2022-7 – Memóriakezelés: foglalási stratégiák, lapozás és szegmentálás

> Ismertesse a statikus és dinamikus memóriafoglalási stratégiákat röviden. Ismertesse a lapozásos virtuális memóriakezelési stratégiákat, eljárásokat, problémákat és megoldásokat. Ismertesse a szegmentálásos virtuális memóriakezelést. Hasonlítsa őket össze.

**A felelet váza:**

1. a memóriakezelő feladatai, relokáció és védelem;
2. **statikus foglalás:** rögzített partíciók, belső töredezettség;
3. **dinamikus foglalás:** változó partíciók, külső töredezettség, nyilvántartás, first/next/best/worst/quick fit, buddy, slab;
4. **virtuális memória lapozással:** lap, lapkeret, MMU, laptábla;
5. a lapozás **problémái és megoldásai:**
   - lassú leképezés → TLB,
   - nagy laptábla → többszintű és invertált tábla,
   - laphiba → igény szerinti lapozás,
   - melyik lapot dobjuk ki → lapcserélő algoritmusok,
   - vergődés → munkahalmaz, PFF;
6. **szegmentálás:** szegmenstábla, védelem, megosztás, külső töredezettség, szegmentálás lapozással;
7. **összehasonlítás.**

## 1. A memóriakezelés feladatai

A memória hierarchikus. Kicsi, gyors és drága a regiszter és a gyorsítótár; közepes a RAM; nagy, lassú és olcsó a lemez. Az operációs rendszer **memóriakezelője** négy dolgot végez:

- nyilvántartja, mely memóriarészek szabadok és melyek foglaltak,
- memóriát **foglal** a folyamatoknak, és **felszabadítja**, ha már nem kell,
- **címleképezést** végez a logikai és a fizikai címek között,
- vezérli az adatmozgatást a memória és a lemez között (csere, lapozás).

**Követelmények:**

- **Relokáció:** a program nem tudja előre, hol lesz a memóriában, és futás közben át is kerülhet máshova (csere, tömörítés).
- **Védelem:** egy folyamat ne érje el a másik (és az OS) memóriáját. Ezt **futás közben, hardverrel** kell ellenőrizni.
- **Megosztás:** több folyamat elérhesse ugyanazt a kódot vagy adatot, ha szabad.
- **Logikai szervezés:** modulok, eltérő jogosultságú részek (kód csak futtatható, adat írható).
- **Fizikai szervezés:** a programnak több memória kellhet, mint amennyi van.

**Címkötés.** Mikor lesz a program címeiből (logikai cím) fizikai cím?

- **Fordításkor:** abszolút kód, a helyét előre ismerni kell.
- **Betöltéskor:** áthelyezhető kód, a betöltő (*loader*) írja át a címeket.
- **Futás közben:** a hardver fordít minden hivatkozást. Csak ez teszi lehetővé, hogy a folyamat futás közben áthelyezhető legyen, és ez kell a cseréhez és a virtuális memóriához.

A legegyszerűbb futásidejű megoldás a **bázis- és határregiszter** (*base, limit*):

```mermaid
flowchart LR
    L["Logikai cím<br/>(a programban)"] --> C{"cím < határregiszter?"}
    C -- igen --> P["+ bázisregiszter"]
    P --> F["Fizikai cím<br/>a memóriasínre"]
    C -- nem --> T["Megszakítás:<br/>címzési hiba → OS"]
```

Például a bázis 100 K: a `CALL 100` valójában a 100 K + 100 fizikai címre ugrik. Ennek a módszernek két korlátja van: a folyamatnak **folytonos** helyen és **egészében** a memóriában kell lennie. Ezeket oldja fel a lapozás és a szegmentálás.

```mermaid
flowchart TB
    MM["Memóriakezelés"] --> FOLY["Folytonos foglalás<br/>(egy folyamat = egy darab)"]
    MM --> NF["Nem folytonos foglalás"]
    FOLY --> MONO["Monoprogramozás"]
    FOLY --> STAT["Statikus: rögzített partíciók<br/>belső töredezettség"]
    FOLY --> DIN["Dinamikus: változó partíciók<br/>külső töredezettség<br/>first / next / best / worst / quick fit"]
    DIN --> KERNEL["Ma a kernelben:<br/>buddy rendszer, slab"]
    NF --> LAP["Lapozás<br/>azonos méretű lapok"]
    NF --> SZEG["Szegmentálás<br/>változó méretű logikai egységek"]
    LAP --> VM["Virtuális memória: nem kell minden a RAM-ban<br/>kombinálva: szegmentálás lapozással (MULTICS, x86)"]
    SZEG --> VM
```

## 2. Statikus és dinamikus memóriafoglalás

A tétel **„statikus”** kifejezése azt jelenti, hogy a felosztás **előre, rögzítetten** történik: a partíciók száma és mérete nem változik. A **„dinamikus”** felosztást futás közben, az igényekhez igazítják. A foglaló algoritmusok (first fit stb.) a **dinamikus** esethez tartoznak. Lásd a „Gyakori tévedések” részt.

Ugyanez a szópár a programozásban mást jelent. Ott **statikus** a fordításkor lefoglalt globális változó, **automatikus** a verem, **dinamikus** a futás közben kért `malloc`/`new` (kupac). A kupacot a futtatókönyvtár ugyanazokkal az elhelyezési algoritmusokkal kezeli, mint az OS a változó partíciókat.

### 2.1 Monoprogramozás

Egyszerre csak egy felhasználói program van a memóriában az OS mellett. Ilyen volt az MS-DOS, és ilyenek az egyszerű beágyazott rendszerek. Egyszerű, de rossz a CPU kihasználtsága (I/O alatt áll), és rossz a memória kihasználtsága is.

### 2.2 Statikus foglalás: rögzített partíciók

A memóriát **előre** (például az operátor induláskor) *n* darab, egyenlő vagy különböző méretű **partícióra** osztják. Ilyen volt az IBM OS/360 **MFT** rendszere.

- Egy folyamat a **legkisebb olyan partícióba** kerül, amelybe belefér.
- **Partíciónként külön sor:** előfordulhat, hogy a nagy partíció üres, a kicsik előtt pedig hosszú sor áll.
- **Egyetlen közös sor:** amikor egy partíció kiürül, két stratégia lehetséges:
  - az első olyan munka jön, amely belefér,
  - vagy a legnagyobb, amely belefér. Ez hátrányos a kis, többnyire interaktív munkáknak. Ellenszer: legyen egy kicsi partíció is, és egy munkát legfeljebb *k*-szor lehessen átugrani.
- **Belső töredezettség** (*internal fragmentation*): a partíció ki nem használt része **elvész**.
- A folyamat mérete korlátozott, a párhuzamosság foka rögzített.

### 2.3 Dinamikus foglalás: változó partíciók

A folyamat **pontosan annyi** memóriát kap, amennyit kér. A partíciók száma, helye és mérete **futás közben változik**. Ilyen volt az OS/360 **MVT** rendszere.

- Nincs belső töredezettség. Viszont a folyamatok érkezése és távozása után a memóriában sok kis **lyuk** marad. Ez a **külső töredezettség** (*external fragmentation*): összesen volna elég szabad hely, de **szétszórva**.
  - Például 56 MB szabad helyre sorban 20, 14 és 18 MB-os folyamat érkezik, 4 MB marad.
  - A 14 MB-os távozik, a helyére egy 8 MB-os jön. Most a szabad hely 4 + 6 MB.
  - Egy 10 MB-os folyamat már nem fér be, pedig összesen 10 MB szabad.
- **Tömörítés** (*compaction*): a folyamatok összetolásával a lyukak egy nagy lyukká olvaszthatók. Drága (sok másolás), és csak futásidejű relokációval megy.
- **Növekvő folyamatok:** ha a folyamat adatterülete (kupac) vagy verme nő, és mellette nincs lyuk, át kell helyezni. Ezért érdemes **tartalékot** hagyni a növekedéshez. A kupac lentről felfelé, a verem fentről lefelé nő a közös tartalékba.
- **Csere** (*swapping*): ha nem fér be minden folyamat, egyesek **teljes egészükben** a lemezre kerülnek, és később visszajönnek, akár máshova.

### 2.4 A szabad memória nyilvántartása

| | **Bittérkép** | **Láncolt lista** |
|---|---|---|
| Elv | A memória **foglalási egységekre** van osztva, egységenként 1 bit: 0 = szabad, 1 = foglalt. | A foglalt szegmensek és a lyukak listája (kezdőcím, hossz, mutató), cím szerint rendezve. |
| Méret | Rögzített: csak a memória és az egység méretétől függ. Kis egységnél nagy a térkép, nagynál nagy a belső töredezettség. | A szegmensek számától függ. |
| Foglalás | Lassú: *k* darab **egymást követő 0 bitet** kell keresni, ami átnyúlhat a szóhatáron. | Lyukat kell keresni (lásd 2.5). |
| Felszabadítás | Bitek nullázása. | A szomszédos lyukakkal **össze kell vonni**. Cím szerinti rendezésnél ez könnyű. |

### 2.5 Elhelyezési algoritmusok

Ha több lyuk is megfelel, melyikbe tegyük a folyamatot?

| Algoritmus | Melyik lyukat választja? | Jellemző |
|---|---|---|
| **First fit** | az **első** elég nagyot a lista elejéről | Gyors, keveset keres. A lista elején apró lyukak gyűlnek, a végén nagyok maradnak. |
| **Next fit** | az első elég nagyot az **előző foglalás helyétől** | Egyenletesebben szór, de a szimulációk szerint kicsit rosszabb a first fitnél (Bays). |
| **Best fit** | a **legkisebb** elég nagyot | Lassú, mert az egész listát végig kell nézni. Apró, használhatatlan maradéklyukakat hagy, így meglepő módon **több** memóriát veszteget. |
| **Worst fit** | a **legnagyobbat** | A maradék nagy és jól használható, de a szimulációk szerint ez a legrosszabb: hamar elfogynak a nagy lyukak. |
| **Quick fit** | a **gyakori méretekhez külön lyuklisták** | Nagyon gyors keresés, de drága ellenőrizni, hogy a felszabadult darab összevonható-e a szomszédaival. |

- Mind gyorsítható, ha a **lyukaknak külön listájuk** van. Ennek ára, hogy foglaláskor és felszabadításkor két listát kell karbantartani.
- Ha a lyuklista **méret szerint rendezett**, a best fit is gyors. Ilyenkor a first fit és a best fit egybeesik, a next fit pedig értelmét veszti.
- A lyukak maguk is tárolhatják a listát: a lyuk első szava a méret, a második a következő lyukra mutat.

**Számpélda (Tanenbaum).** A lyukak címsorrendben: **10, 4, 20, 18, 7, 9, 12, 15 KB**. Sorban **12, 10 és 9 KB** érkezik.

| Algoritmus | 12 KB | 10 KB | 9 KB |
|---|---|---|---|
| First fit | 20 KB-os lyuk | 10 | 18 |
| Next fit | 20 | 18 | 9 |
| Best fit | 12 | 10 | 9 |
| Worst fit | 20 | 18 | 15 |

Itt a best fit pontosan illeszt. Más sorrendnél viszont éppen ő hagyja a legtöbb apró maradékot.

### 2.6 Buddy (társ) rendszer

- A blokkok mérete mindig **2 hatványa** 2^xmin és 2^xmax között.
- Egy kérést **felfelé kerekítünk** a következő 2-hatványra.
- Ha nincs ekkora szabad blokk, egy nagyobbat **megfelezünk**, és így tovább. A két fél egymás **társa** (*buddy*). A társ címe a blokk címéből egy bit átfordításával számolható: `cím XOR méret`.
- Felszabadításkor a blokk **összeolvad a társával**, ha az is szabad, és ez felfelé folytatódik.

Példa: 1 MB memória, a legkisebb blokk 64 KB.

| Esemény | A memória állapota (K-ban, címsorrendben, · = szabad) |
|---|---|
| kezdet | ·1024 |
| A kér 70 K → 128 K | A128 · ·128 · ·256 · ·512 |
| B kér 35 K → 64 K | A128 · B64 · ·64 · ·256 · ·512 |
| C kér 80 K → 128 K | A128 · B64 · ·64 · C128 · ·128 · ·512 |
| A felszabadul | ·128 · B64 · ·64 · C128 · ·128 · ·512 |
| D kér 60 K → 64 K | ·128 · B64 · D64 · C128 · ·128 · ·512 |
| B felszabadul | ·128 · ·64 · D64 · C128 · ·128 · ·512 |
| D felszabadul | ·256 · C128 · ·128 · ·512 *(D, B, majd A helye összeolvad)* |
| C felszabadul | ·1024 |

```mermaid
flowchart TB
    R["1024 K"] --> L512["512 K"]
    R --> F512["512 K szabad"]
    L512 --> L256["256 K"]
    L512 --> R256["256 K"]
    L256 --> A["128 K: A (70 K)"]
    L256 --> X128["128 K"]
    X128 --> B["64 K: B (35 K)"]
    X128 --> F64["64 K szabad"]
    R256 --> C["128 K: C (80 K)"]
    R256 --> F128["128 K szabad"]
    classDef used fill:#fde2c8,stroke:#c0392b,color:#000
    classDef free fill:#d4edda,stroke:#1e8449,color:#000
    class A,B,C used
    class F512,F64,F128 free
```

*Az állapot a C foglalása után.*

- Gyors foglalás és összevonás, **kicsi a külső töredezettség**.
- A kerekítés miatt viszont **nagy lehet a belső töredezettség**. A fenti pillanatban a 185 K kéréshez 320 K-t foglaltunk, 135 K (42%) kárba megy.
- A Linux kernel a fizikai lapkereteket buddy rendszerrel kezeli.

### 2.7 Slab foglalás

Jeff Bonwick, SunOS/Solaris; ma Linuxban is (SLAB/SLUB).

- A kernel **sok azonos méretű objektumot** foglal és szabadít fel újra és újra: folyamatleíró, fájlleíró, mutex, szemafor. Ezek **inicializálása** gyakran drágább, mint maga a foglalás.
- **Objektumtípusonként egy cache.** Egy cache több **slabből** áll. A slab egy folytonos memóriadarab (egy vagy több lap), amely azonos méretű objektumokra van felosztva.
- A cache-nek **három listája** van: teljesen foglalt, részben foglalt és üres slabek.
- A felszabadított objektum **inicializált állapotban** visszakerül a cache-be, és a következő kérés azonnal megkapja. A foglalás és a felszabadítás egy-egy mutatóművelet.
- Pontosan illeszkedik, így minimális a belső és kicsi a külső töredezettség. A quick fithez hasonlít: azonos méretek külön listán.
- Az üres slabek lapjait a buddy rendszer kapja vissza.

### 2.8 Töredezettség – összefoglalás

| | **Belső töredezettség** | **Külső töredezettség** |
|---|---|---|
| Mi vész el? | A **lefoglalt** területen belüli fel nem használt rész | A foglalt területek **közötti**, túl kicsi lyukak |
| Hol jellemző? | rögzített partíció, buddy, lapozás (az utolsó lap fele átlagosan) | változó partíció, szegmentálás, best fit |
| Ellenszer | kisebb egység (például kisebb lap) | tömörítés, lapozás |

## 3. Virtuális memória és lapozás

### 3.1 Az alapötlet

Régen a programozó maga darabolta **átfedő rétegekre** (*overlay*) a túl nagy programot. A rétegeket az OS cserélgette. A virtuális memória ezt a munkát teljesen az OS-re és a hardverre bízza.

A **virtuális memória** lényege:

- a folyamat egy saját, összefüggő **virtuális címteret** lát,
- ennek mérete **meghaladhatja** a fizikai memóriát,
- egyszerre csak az **éppen használt részek** vannak a RAM-ban, a többi a lemezen.

Ez a **lokalitás elve** miatt működik. A program rövid idő alatt a címterének csak egy kis részét használja. Ez **időbeli lokalitás** (amit most használt, hamarosan újra használja) és **térbeli lokalitás** (a közeli címeket is).

### 3.2 Lapok, lapkeretek és az MMU

- A virtuális címteret azonos méretű **lapokra** (*page*), a fizikai memóriát ugyanekkora **lapkeretekre** (*page frame*) osztjuk. A méret mindig **2 hatványa**, tipikusan 4 KiB.
- A **memóriakezelő egység** (MMU) a CPU és a memóriasín között minden címet lefordít.
- A virtuális cím két részből áll: a felső bitek a **lapszám** (*p*), az alsók a **lapon belüli eltolás** (*d*, offset). A lapszám a **laptábla indexe**. A laptábla bejegyzése megadja a **lapkeret számát**, amely mögé változatlanul odakerül az eltolás.
- A lapméret azért 2 hatványa, mert így a felbontás csak **bitek szétválasztása**, nem kell osztani.

**Számpélda (Tanenbaum).**

- 16 bites virtuális cím (64 KB címtér), 32 KB fizikai memória, 4 KB-os lapok. Ez 16 lap és 8 lapkeret.
- A 4 bites lapszám és a 12 bites eltolás együtt adja ki a 16 bitet.
- A laptábla: 0→2, 1→1, 2→6, 3→0, 4→4, 5→3, 9→5, 11→7. A többi lap nincs a memóriában.

| Virtuális cím | Binárisan (lapszám &#124; eltolás) | Lap | Eltolás | Lapkeret | Fizikai cím |
|---|---|---|---|---|---|
| 0 | `0000` &#124; `000000000000` | 0 | 0 | 2 | 8192 |
| 8196 | `0010` &#124; `000000000100` | 2 | 4 | 6 | 6 · 4096 + 4 = **24 580** |
| 20 500 | `0101` &#124; `000000010100` | 5 | 20 | 3 | 12 308 |
| 32 780 | `1000` &#124; `000000001100` | 8 | 12 | — | **laphiba** |

**A lapozás tulajdonságai:**

- **nincs külső töredezettség**, mert bármelyik szabad keret jó,
- kicsi a **belső töredezettség**: átlagosan fél lap folyamatonként. Például egy 72 766 bájtos program 2 KB-os lapokkal 36 keretet foglal, és 962 bájt kárba megy,
- a programozó **nem látja** a lapozást.

### 3.3 A laptábla bejegyzése

| Mező | Jelentés |
|---|---|
| **Lapkeretszám** | Hol van a lap a fizikai memóriában. Ez a leképezés eredménye. |
| **Jelenlét/hiány bit** (*valid/present*) | 1: a lap a memóriában van. 0: nincs bent, a hivatkozás **laphibát** okoz. |
| **Védelmi bitek** | Olvasás, írás, végrehajtás engedélyezése. Megsértésük védelmi hibát okoz. |
| **Módosított bit** (M, *dirty*) | A hardver 1-re állítja, ha a lapra **írtak**. Kidobáskor csak a módosított lapot kell visszaírni a lemezre. |
| **Hivatkozott bit** (R, *referenced*) | A hardver 1-re állítja **minden hivatkozáskor**. A lapcserélő algoritmusok használják. |
| **Gyorsítótár tiltása** | Eszközregisztereket tartalmazó (memórialeképezett I/O) lapokhoz. |

A lap **lemezcíme nincs a laptáblában**. Azt a hardver nem használja, az OS saját táblában tartja.

### 3.4 Problémák és megoldások

A lapozás négy fő problémája:

1. a leképezésnek **gyorsnak** kell lennie, mert minden memóriahivatkozásnál kell,
2. a laptábla **nagyon nagy** lehet,
3. mi történik, ha a lap **nincs bent**,
4. **melyik lapot** dobjuk ki, ha nincs szabad keret.

#### a) A leképezés legyen gyors → TLB

- Ha a laptábla **regiszterekben** van, a leképezés gyors. A tábla viszont drága, és folyamatváltáskor újra kell tölteni.
- Ha a laptábla a **memóriában** van, folyamatváltáskor csak egy regisztert kell átírni. Viszont minden hivatkozás **legalább kétszeres** memóriaelérés lesz.

A megoldás a **TLB** (*Translation Lookaside Buffer*, címfordítási gyorsítótár):

- Az MMU-ban lévő kis **asszociatív memória**, amely a legutóbb használt lapok bejegyzéseit tárolja: lapszám, keretszám, védelmi bitek, módosított bit, érvényesség.
- Az MMU **minden bejegyzéssel párhuzamosan** összeveti a lapszámot.
  - **Találatkor** azonnal megvan a keret. A védelmi szabály itt is érvényes.
  - **TLB-hiba** esetén a laptáblából tölti be a bejegyzést, és kidob egy régit. A kidobott bejegyzés módosított bitjét visszaírja.
- A lokalitás miatt a találati arány tipikusan 99% fölötti.
- A TLB-t **hardver** tölti a legtöbb mai CPU-n (x86, ARM: hardveres laptábla-bejárás). **Szoftveresen**, az OS egy kivételkezelőben tölti például MIPS-en és régebbi SPARC-on. Ott a kezelőnek nagyon rövidnek kell lennie, mert TLB-hiba sokkal gyakrabban van, mint laphiba.
- Folyamatváltáskor a TLB-t ki kell üríteni, vagy a bejegyzéseket címtér-azonosítóval (ASID/PCID) kell jelölni.

**Effektív elérési idő.** Legyen a memóriaelérés 100 ns, a TLB-keresés elhanyagolható, a találati arány *h*:

$$T_{\text{eff}} = h \cdot 100 + (1-h) \cdot (k+1) \cdot 100 \text{ ns},$$

ahol *k* a laptábla szintjeinek száma.

| Találati arány | Egyszintű tábla | Négyszintű tábla |
|---|---|---|
| 80% | 120 ns | 180 ns |
| 98% | 102 ns | 108 ns |
| 99% | 101 ns | 104 ns |

```mermaid
flowchart TB
    VA["Virtuális cím = lapszám p + eltolás d"] --> TLB{"p a TLB-ben?"}
    TLB -- "igen (TLB-találat)" --> PROT{"Az elérés megengedett?"}
    TLB -- "nem (TLB-hiba)" --> PT["Laptábla-bejegyzés kiolvasása<br/>a memóriából"]
    PT --> V{"Jelenlét bit = 1?"}
    V -- igen --> UPD["Bejegyzés betöltése a TLB-be"]
    UPD --> PROT
    V -- nem --> PF["LAPHIBA → OS"]
    PROT -- igen --> PA["Fizikai cím = keretszám + d<br/>R bit = 1, íráskor M bit = 1"]
    PROT -- nem --> PV["Védelmi hiba → OS"]
```

#### b) A laptábla nagy → többszintű és invertált laptábla

- **A probléma mérete:** 32 bites címtér és 4 KiB-os lap esetén 2^20 (> 1 millió) lap van, 4 bájtos bejegyzésekkel **4 MiB laptábla folyamatonként**. Egy teljes 64 bites címtérhez 2^52 bejegyzés kellene. 8 bájtonként ez kb. 36 millió GB.
- **Többszintű laptábla.** A lapszámot több részre bontjuk. A felső szintű tábla a második szintű táblákra mutat, és **csak a ténylegesen használt részekhez** kell alsóbb szintű tábla. A nem használt bejegyzések jelenlét bitje 0, oda hivatkozva laphiba (vagy szegmentálási hiba) jön.
  - Példa: 32 bites cím = 10 bit PT1 + 10 bit PT2 + 12 bit eltolás.
  - A **0x00403004** cím felbontása: PT1 = 1, PT2 = 3, eltolás = 4. Ez a 4–8 MB-os szelet 3. lapja, a 4 206 592–4 210 687 címtartomány.
  - Egy kód + adat + verem felépítésű programhoz 1 felső és 3 második szintű tábla elég, 1 millió bejegyzés helyett 4 × 1024.
  - Az x86-64 **négyszintű** táblát használ: 9 + 9 + 9 + 9 bit index és 12 bit eltolás, összesen 48 bites virtuális cím. Az újabbak ötszintűt.

```mermaid
flowchart LR
    VA["Virtuális cím<br/>PT1 = 1 | PT2 = 3 | d = 4"] --> T1["Felső szintű tábla<br/>1024 bejegyzés<br/>(egy bejegyzés = 4 MB)"]
    T1 -- "PT1. bejegyzés" --> T2["Második szintű tábla<br/>1024 bejegyzés<br/>(egy bejegyzés = 4 KB)"]
    T2 -- "PT2. bejegyzés" --> FR["Lapkeret"]
    FR -- "+ d" --> PA["Fizikai cím"]
    CR["Regiszter: a felső tábla címe<br/>(x86: CR3)"] --> T1
```

- **Invertált laptábla.** Nem laponként, hanem **fizikai keretenként** van egy bejegyzés: melyik folyamat (*pid*) melyik lapja (*p*) van benne.
  - A mérete a RAM-mal arányos. 256 MB RAM és 4 KiB-os lap esetén csak 65 536 bejegyzés.
  - Hátránya: a (pid, p) párost **keresni** kell, nem indexelni. Ezért **hasítótáblát** (*hash*) és TLB-t használnak mellé.
  - Az IBM PowerPC és a régi HP és Sun munkaállomások használták.

#### c) A lap nincs bent → laphiba és igény szerinti lapozás

**Igény szerinti lapozás** (*demand paging*): egy lap csak akkor töltődik be, amikor először hivatkoznak rá.

- Induláskor a folyamatnak egyetlen lapja sincs bent.
- Az első utasítás rögtön laphibát okoz, majd gyors egymásutánban jön néhány további (verem, globális változók).
- Utána a folyamat már jórészt laphiba nélkül fut.

A **laphiba kezelése**:

```mermaid
sequenceDiagram
    participant P as Folyamat (CPU)
    participant MMU
    participant OS
    participant D as Lemez
    P->>MMU: hivatkozás a p lapra
    MMU->>OS: laphiba (jelenlét bit = 0)
    Note over OS: érvényes a cím?<br/>ha nem: a folyamat leáll
    Note over OS: szabad keret, vagy<br/>áldozat a lapcserélővel
    opt az áldozat módosított (M = 1)
        OS->>D: áldozat visszaírása
    end
    OS->>D: a p lap beolvasása
    Note over P: közben más folyamat fut
    D-->>OS: kész (megszakítás)
    Note over OS: laptábla: keret, jelenlét = 1
    OS->>P: a hibát okozó utasítás<br/>ÚJRAINDÍTÁSA
```

- A hibát okozó utasítást **elölről kell újrakezdeni**. Ehhez a CPU-nak pontosan tudnia kell, hol tartott (pontos megszakítás).
- **Számpélda.** A laphiba költsége óriási: memóriaelérés 100 ns, laphiba kiszolgálása 8 ms.
  - Ha minden ezredik hivatkozás laphiba, az effektív elérési idő (1 − p) · 100 + p · 8 000 000 ≈ **8,1 µs**. Ez **80-szoros lassulás**.
  - Ha legfeljebb 10% lassulás engedhető meg, p < 1,25 · 10⁻⁶ kell, vagyis legfeljebb kb. **minden 800 000. hivatkozás** lehet laphiba.
  - Ezért a lapcserélő algoritmus és a munkahalmaz kezelése kritikus.

#### d) Melyik lapot dobjuk ki? → lapcserélő algoritmusok (4. fejezet)

#### e) További megoldások és technikák

- **Copy-on-write** (COW):
  - `fork()` után a szülő és a gyerek **ugyanazokat a kereteket** használja, írásvédetten.
  - Csak az első írási kísérlet (védelmi hiba) **másolja le** az érintett lapot.
  - Mivel a `fork` után gyakran rögtön `exec` jön, a legtöbb lapot sosem kell másolni.
- **Megosztott lapok:** a közös kód, például egy osztott könyvtár, egyszer van a memóriában, és több folyamat laptáblája ugyanarra a keretre mutat.
- **Lapok rögzítése** (*pinning, locking*): az I/O-puffer lapját (DMA) az átvitel idejére nem szabad kidobni.
- **Előtöltés** (*prepaging*): a valószínűleg szükséges lapokat (például a munkahalmazt) előre, egy nagyobb I/O-val töltjük be.
- **Tisztító démon** (*paging daemon*): a háttérben időben visszaírja a módosított lapokat, hogy laphibakor legyen tiszta, azonnal használható keret.

## 4. Lapcserélő algoritmusok

Laphibakor, ha nincs szabad keret, egy bent lévő lapot (**áldozat**) ki kell dobni. Cél: **a lehető legkevesebb laphiba**. A tiszta (M = 0) lapot olcsóbb kidobni, mert nem kell visszaírni.

| Algoritmus | Melyik lapot dobja ki? | Megvalósítás és megjegyzés |
|---|---|---|
| **Optimális** (OPT, Bélády) | amelyikre a **legkésőbb** lesz újra szükség | **Nem valósítható meg**, mert a jövőt kellene ismerni. Csak **mércének** jó: szimulációban, a hivatkozási sorozat ismeretében. |
| **NRU** (*Not Recently Used*) | a legkisebb sorszámú nem üres osztályból véletlenszerűen | Az R bitet időzítő rendszeresen nullázza. Osztályok: 0: R=0, M=0 · 1: R=0, M=1 · 2: R=1, M=0 · 3: R=1, M=1. Egyszerű, elfogadható. |
| **FIFO** | a **legrégebben betöltött** lapot | Egyszerű sor. Kidobhat gyakran használt lapot, és mutatja a **Bélády-anomáliát**. |
| **Második esély** (*second chance*) | FIFO, de ha a sor elején lévő lap R bitje 1, nullázza, és a lapot a sor végére teszi | Ha minden lapra hivatkoztak, tiszta FIFO-vá válik. A lapok mozgatása a listában drága. |
| **Óra** (*clock*) | mint a második esély, de **körkörös listán, mozgó mutatóval** | Laphibakor: R = 0 → kidobja. R = 1 → nullázza, és a mutató továbblép. Hatékony, a gyakorlatban elterjedt. |
| **LRU** (*Least Recently Used*) | a **legrégebben használt** lapot | Jó közelítése az OPT-nak (a múlt jósolja a jövőt). Pontos megvalósítása drága: minden hivatkozásnál frissíteni kell egy listát, egy számlálót vagy egy *n × n* bitmátrixot. |
| **NFU, öregítés** (*aging*) | a legkisebb számlálójú lapot | Szoftveres LRU-közelítés. Óraütésenként minden számláló jobbra lép, és a legfelső bitbe beíródik az R bit. |
| **Munkahalmaz, WSClock** | ami **nem tartozik a munkahalmazhoz** (a legutóbbi τ időben nem használták) | A munkahalmaz-modellre épül (5. fejezet). A WSClock az óra-algoritmussal kombinálja. Hatékony, elterjedt. |

**LRU bitmátrixszal:** *n* keret, *n × n*-es mátrix, kezdetben csupa 0. A *k*. lapra hivatkozáskor a *k*. sor csupa 1, a *k*. oszlop csupa 0 lesz. Az **LRU lap az, amelynek a sora binárisan a legkisebb**.

Példa: 4 keret, a hivatkozások sorrendje 0, 1, 2, 3, 2, 1, 0, 3, 2, 3. A végén a sorok: 0 → `0100`, 1 → `0000`, 2 → `1100`, 3 → `1110`. Az LRU lap az **1-es**, utoljára a 6. lépésben használták.

### 4.1 Számpélda

A hivatkozási sorozat **7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2, 0, 1, 7, 0, 1**, 3 lapkeret (Silberschatz). A ✱ jelöli a laphibát.

- A FIFO oszlopa a **betöltés** sorrendjében mutatja a lapokat: bal oldalt a legrégebbi.
- Az LRU oszlopa a **használat** sorrendjében: bal oldalt a legrégebben használt.
- Az OPT és az óra oszlopa a kereteket mutatja, rögzített sorrendben.

| # | Lap | FIFO | OPT | LRU | Óra |
|---|---|---|---|---|---|
| 1 | 7 | **7** ✱ | **7** ✱ | **7** ✱ | **7 – –** ✱ |
| 2 | 0 | **7 0** ✱ | **7 0** ✱ | **7 0** ✱ | **7 0 –** ✱ |
| 3 | 1 | **7 0 1** ✱ | **7 0 1** ✱ | **7 0 1** ✱ | **7 0 1** ✱ |
| 4 | 2 | **0 1 2** ✱ | **2 0 1** ✱ | **0 1 2** ✱ | **2 0 1** ✱ |
| 5 | 0 | 0 1 2 | 2 0 1 | 1 2 0 | 2 0 1 |
| 6 | 3 | **1 2 3** ✱ | **2 0 3** ✱ | **2 0 3** ✱ | **2 0 3** ✱ |
| 7 | 0 | **2 3 0** ✱ | 2 0 3 | 2 3 0 | 2 0 3 |
| 8 | 4 | **3 0 4** ✱ | **2 4 3** ✱ | **3 0 4** ✱ | **4 0 3** ✱ |
| 9 | 2 | **0 4 2** ✱ | 2 4 3 | **0 4 2** ✱ | **4 2 3** ✱ |
| 10 | 3 | **4 2 3** ✱ | 2 4 3 | **4 2 3** ✱ | 4 2 3 |
| 11 | 0 | **2 3 0** ✱ | **2 0 3** ✱ | **2 3 0** ✱ | **4 2 0** ✱ |
| 12 | 3 | 2 3 0 | 2 0 3 | 2 0 3 | **3 2 0** ✱ |
| 13 | 2 | 2 3 0 | 2 0 3 | 0 3 2 | 3 2 0 |
| 14 | 1 | **3 0 1** ✱ | **2 0 1** ✱ | **3 2 1** ✱ | **3 1 0** ✱ |
| 15 | 2 | **0 1 2** ✱ | 2 0 1 | 3 1 2 | **3 1 2** ✱ |
| 16 | 0 | 0 1 2 | 2 0 1 | **1 2 0** ✱ | **0 1 2** ✱ |
| 17 | 1 | 0 1 2 | 2 0 1 | 2 0 1 | 0 1 2 |
| 18 | 7 | **1 2 7** ✱ | **7 0 1** ✱ | **0 1 7** ✱ | **0 7 2** ✱ |
| 19 | 0 | **2 7 0** ✱ | 7 0 1 | 1 7 0 | 0 7 2 |
| 20 | 1 | **7 0 1** ✱ | 7 0 1 | 7 0 1 | **0 7 1** ✱ |
| | **Laphibák** | **15** | **9** | **12** | **14** |

Az OPT alsó korlát, a FIFO a legrosszabb. Az LRU a kettő között van, közelebb az optimumhoz.

### 4.2 Az óra algoritmus

```mermaid
flowchart TB
    PF["Laphiba, nincs szabad keret"] --> LOOK["Vizsgáld a mutató alatti lapot"]
    LOOK --> R{"R bit?"}
    R -- "1: nemrég használták" --> CLR["R = 0 (második esély),<br/>mutató a következő lapra"]
    CLR --> LOOK
    R -- "0: nem használták" --> EV["Ezt dobjuk ki<br/>(ha M = 1: előbb visszaírás)"]
    EV --> LOAD["Az új lap ebbe a keretbe,<br/>R = 1, mutató továbblép"]
```

### 4.3 A Bélády-anomália

A józan ész szerint **több lapkeret** mellett nem lehet több laphiba. **A FIFO-nál ez nem igaz** (Bélády László, 1969).

A **1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5** sorozaton:

| Keretek | FIFO | OPT | LRU |
|---|---|---|---|
| 3 | **9** | 7 | 10 |
| 4 | **10** ↑ | 6 | 8 |

Az LRU és az OPT úgynevezett **veremalgoritmus**: *n* keret tartalma mindig részhalmaza *n + 1* keret tartalmának. Ezért náluk az anomália nem léphet fel.

## 5. A lapozás tervezési kérdései

### 5.1 Munkahalmaz és vergődés

- **Munkahalmaz** (*working set*, Denning, 1968–70): a folyamat által **az utóbbi τ időben** (vagy *k* hivatkozásban) használt lapok halmaza.
  - Ha a munkahalmaz bent van, a folyamat **alig okoz laphibát**.
  - Ha nem fér be, folyamatosan laphibázik.
- **Vergődés** (*thrashing*) akkor lép fel, ha túl sok folyamat osztozik túl kevés memórián. Az ördögi kör:
  1. a munkahalmazok nem férnek be,
  2. megugrik a laphibák száma, a folyamatok a lemezre várnak,
  3. a CPU kihasználtsága **leesik**,
  4. egy naiv ütemező erre **még több folyamatot** indít, ami tovább rontja a helyzetet.

  A rendszer ilyenkor hasznos munka helyett lapcserével van elfoglalva.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#c0392b"
---
xychart-beta
    title "Vergődés (szemléltető görbe)"
    x-axis "multiprogramozás foka (futó folyamatok száma)" [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    y-axis "CPU-kihasználtság (%)" 0 --> 100
    line [20, 40, 58, 72, 82, 86, 80, 55, 30, 15]
```

**Megoldások:**

- **Munkahalmaz-modell:** csak annyi folyamat fusson, amennyinek a munkahalmaza együtt befér. A folyamat indításakor a munkahalmazát **előtöltjük**.
- **Laphiba-gyakoriság** (PFF, *Page Fault Frequency*) szabályozás:
  - ha a folyamat laphiba-aránya **egy felső határ fölött** van, több keretet kap,
  - ha **egy alsó határ alatt**, elveszünk tőle.
  
  A PFF tehát nem azt mondja meg, melyik lapot dobjuk ki, hanem azt, **hány keretet** kapjon a folyamat.
- **Terheléscsökkentés:** ha egyetlen folyamat sem tud lemondani keretről, néhány folyamatot **teljesen kicserélünk** a lemezre, ezzel csökken a multiprogramozás foka.

### 5.2 Lokális és globális lapcsere, keretkiosztás

- **Lokális lapcsere:** a folyamat **csak a saját keretei** közül dobhat ki lapot.
  - Ha a munkahalmaza nő, vergődik. Ha csökken, pazarol.
- **Globális lapcsere:** a folyamat **bármelyik** keretből választhat, így elvehet keretet egy másik folyamattól.
  - A folyamatok változó munkahalmazához igazodik, ezért **általában jobban működik**.
- **Kiosztás:**
  - minden folyamatnak kell egy **minimális** keretszám (amennyit egy utasítás egyszerre érinthet),
  - a kiosztás lehet **egyenlő** (100 keret, 5 folyamat → 20–20),
  - **arányos** a folyamat méretével,
  - vagy **prioritásos**.

### 5.3 Lapméret

- **Kis lap:** kisebb belső töredezettség, kevesebb felesleges adat a memóriában. Viszont **nagyobb a laptábla**, és kisebb a TLB lefedettsége.
- **Nagy lap:** kisebb tábla, hatékonyabb lemez-I/O. Viszont több a belső töredezettség.
- Ha egy folyamat átlagos mérete *s*, egy bejegyzés *e* bájt, a lapméret *p*, akkor a többletköltség s·e/p + p/2. Ez **p = √(2se)**-nél minimális.
  - Például s = 1 MB, e = 8 B esetén p = **4 KB**.
- A mai CPU-k többféle lapméretet támogatnak: 4 KiB, és **nagy lapok** (*huge pages*) 2 MiB és 1 GiB méretben az adatbázisokhoz és a virtualizációhoz.

### 5.4 A program szerkezete is számít

```c
int data[128][128];   /* soronként tárolva, egy sor = egy lap */

for (j = 0; j < 128; j++)        /* 1. változat: oszloponként */
    for (i = 0; i < 128; i++)
        data[i][j] = 0;          /* minden lépés másik lap → 128 × 128 = 16 384 laphiba */

for (i = 0; i < 128; i++)        /* 2. változat: soronként */
    for (j = 0; j < 128; j++)
        data[i][j] = 0;          /* egy sor = egy lap → 128 laphiba */
```

A számok akkor igazak, ha a folyamat egyetlen keretet kap az adathoz.

## 6. Szegmentálás

### 6.1 Az alapötlet

- A lapozás **egyetlen lineáris** címteret ad. Egy programnak viszont természetes **logikai részei** vannak: kód, globális adat, kupac, verem, szimbólumtábla, könyvtárak.
- Ezek **külön-külön nőnek és csökkennek**. Egy közös címtérben egymásba ütköznének. Tanenbaum példájában egy fordító szimbólumtáblája betelik, miközben más tábláknak még bőven van helyük.
- A **szegmentálás** a programnak **több, egymástól független címteret** ad. Minden **szegmens** 0-tól egy maximális címig tart, és **változó méretű**: futás közben nőhet vagy csökkenhet.
- A memória ezzel **kétdimenzióssá** válik. A logikai cím egy **(s, d)** pár: **szegmensszám** és a szegmensen belüli **eltolás**.
- A szegmentálás **a programozó (és a fordító) nézőpontját** követi, ezért a programozó **tud róla**.

### 6.2 Címfordítás

A **szegmenstábla** minden bejegyzése tartalmazza:

- a szegmens **bázisát** (kezdőcímét a fizikai memóriában),
- a **határát** (hosszát),
- a **védelmi bitjeit** (olvasható, írható, futtatható),
- és egy jelenlét bitet.

Egy regiszter (STBR) mutat a táblára.

```mermaid
flowchart LR
    LA["Logikai cím (s, d)"] --> ST["Szegmenstábla s. bejegyzése:<br/>bázis, határ, jogok"]
    ST --> C{"d < határ, és<br/>megengedett az elérés?"}
    C -- igen --> PA["Fizikai cím = bázis + d"]
    C -- nem --> TR["Csapda: szegmentálási vagy<br/>védelmi hiba → OS"]
```

**Számpélda (Silberschatz).** A szegmenstábla (bázis, határ):

| Szegmens | Bázis | Határ |
|---|---|---|
| 0 | 1400 | 1000 |
| 1 | 6300 | 400 |
| 2 | 4300 | 400 |
| 3 | 3200 | 1100 |
| 4 | 4700 | 1000 |

- (2, 53) → 4300 + 53 = **4353**
- (3, 852) → 3200 + 852 = **4052**
- (0, 1222) → 1222 ≥ 1000, ez **csapda**.

Figyelem: itt **összeadás** van, nem bitek egymás mögé írása, mert a bázis tetszőleges szám lehet.

### 6.3 Előnyök és problémák

**Előnyök**

- **Változó méretű, növekvő adatszerkezetek** egyszerűen kezelhetők, mert minden saját címteret kap.
- **Védelem logikai egységenként:** a kódszegmens csak futtatható (nem írhatja felül magát a program), az adatszegmens nem futtatható. Mivel egy szegmensben egyféle dolog van, a jogosultság értelmesen megadható.
- **Megosztás:** egy osztott könyvtár vagy közös kód egy szegmens, amely több folyamat szegmenstáblájában szerepel.
- **Egyszerűbb szerkesztés:** ha minden eljárás külön szegmens 0. címén kezdődik, az *n*. eljárás hívása mindig (n, 0). Ha egy eljárást újrafordítunk és megnő, **a többit nem kell újraszerkeszteni**.

**Problémák**

- **Külső töredezettség:** a szegmensek változó méretűek, így ugyanaz a helyzet, mint a változó partícióknál. Megoldás: tömörítés vagy a szegmensek lapozása.
- **Tiszta szegmentálásnál** egy szegmensnek egészében és folytonosan a memóriában kell lennie. Egy nagy szegmens nem fér be, és cserélni is csak egészben lehet.

### 6.4 Szegmentálás lapozással

A két módszer előnyeit kombinálják: **a szegmenseket lapokra osztják**.

- **MULTICS:** minden szegmensnek saját laptáblája van. A cím: szegmensszám + lapszám + lapon belüli eltolás.
- **Intel x86 (védett mód):**
  - a **szegmensválasztó** egy leíró táblába (GDT/LDT) mutat,
  - a **szegmensleíró** megadja a bázist, a határt, a típust és a jogosultsági szintet,
  - bázis + eltolás = **lineáris cím**,
  - ezt a **lapozó egység** fordítja fizikai címmé.

```mermaid
flowchart LR
    LOG["Logikai cím<br/>szegmensválasztó : eltolás"] --> SEG["Szegmentáló egység<br/>leíró a GDT/LDT-ből:<br/>bázis, határ, jogok"]
    SEG -- "bázis + eltolás" --> LIN["Lineáris cím"]
    LIN --> PG["Lapozó egység<br/>többszintű laptábla + TLB"]
    PG --> PHY["Fizikai cím"]
```

A mai 64 bites rendszerek (x86-64, ARM64) **gyakorlatilag csak lapozást** használnak. Az x86-64-en a szegmensek bázisa 0, a határ nincs ellenőrizve, kivéve az FS/GS-t, amely a szálankénti adatokra mutat. A szegmentálás előnyeit (védelem és megosztás logikai egységenként) a lapozásra épülő **memóriaterületekkel** (VMA: kód, kupac, verem, leképezett fájl, mindegyiknek saját jogosultságaival) érik el.

## 7. Összehasonlítás

| Szempont | **Lapozás** | **Szegmentálás** |
|---|---|---|
| Egység | rögzített méretű **lap** (fizikai egység) | változó méretű **szegmens** (logikai egység) |
| Ki határozza meg a felosztást? | a hardver és az OS, a programozó számára **láthatatlan** | a programozó vagy a fordító, **látható** |
| Hány lineáris címtér van? | **egy** | **sok** (kétdimenziós cím) |
| Címfordítás | lapszám → keretszám, az eltolás **mögé írva** | bázis **+** eltolás, **határellenőrzéssel** |
| Leképező tábla | laptábla (nagy, ezért többszintű vagy invertált) + TLB | szegmenstábla (kicsi: annyi bejegyzés, ahány szegmens) |
| Töredezettség | csak **belső** (átlagosan fél lap) | csak **külső** (tömörítés kell) |
| Meghaladhatja a címtér a fizikai memóriát? | igen | igen |
| Változó méretű, növekvő adatok kezelése | nehezebb | **könnyű** |
| Védelem | laponként, de egy lapon vegyes tartalom lehet | **logikai egységenként**, természetes |
| Megosztás | lehetséges (megosztott keretek), de a laphatárokhoz kötött | **könnyű**: egy teljes szegmens megosztható |
| Lemez-I/O és kidobás | egyszerű: minden lap egyforma | nehezebb: eltérő méretek, egészben kell mozgatni |
| Miért találták ki? | nagy lineáris címtér a fizikai memória bővítése nélkül | a program logikai részeinek elkülönítése, védelem és megosztás |
| Ma | **ez az általános** (minden modern OS) | önállóan alig. x86-on kötelező (FS/GS), de lapozással kombinálva. |

## 8. Gyakori tévedések

Ezek az örökölt jegyzetekben és az előadásanyagban is előfordulnak.

- **„Statikus foglalás: first fit, next fit, best fit, worst fit, quick fit; dinamikus: buddy, slab.”** Ez a felosztás hibás. A **statikus** foglalás a **rögzített partíciók**. A first/next/best/worst/quick fit a **dinamikus**, változó partíciós foglalás elhelyezési algoritmusai. A buddy és a slab szintén dinamikus, csak modernebb kernelbeli megoldás.
- **„A memóriatömörítést nagy processzorigénye miatt NEM használják.”** Túlzás. Drága, ezért nem a fő módszer, de használják: a Java és a .NET szemétgyűjtői tömörítenek, a Linux pedig a nagy lapokhoz tömöríti a fizikai memóriát.
- **„A nem mozgató memóriakezelést a PC nem használja, de telefonokon igen.”** Elavult. A mai telefonok is MMU-val, lapozással és virtuális memóriával működnek. Csak a lemezre cserélés hiányzik vagy korlátozott (például tömörített RAM-swap).
- **„A next fit rosszabb a first fitnél”, majd ugyanott: „a first fit és a next fit a legjobb”.** Mindkettő egyszerű és gyors. A szimulációk szerint a first fit általában jobb vagy azonos, a next fit kicsit rosszabb. A best fit nem jobb, a worst fit a legrosszabb.
- **„Modern rendszereknél a TLB feltöltése szoftveres.”** Fordítva: a legelterjedtebb architektúrákon (x86, ARM) **hardver** járja be a laptáblát. Szoftveres TLB-kezelés a MIPS-en, régebbi SPARC-on és Alphán volt.
- **„A TLB 8–64 bejegyzést tárol.”** Régi adat. Ma az L1 TLB kb. 64 bejegyzéses, a második szintű TLB 1–2 ezer vagy több bejegyzéses.
- **„64 bites címnél 10⁵² bejegyzés.”** Helyesen **2^52** ≈ 4,5 · 10^15 bejegyzés. Ez 8 bájtonként kb. 36 millió GB (33,5 millió GiB). A „10^52” a PDF-ből kinyert „2⁵²” felső indexének elvesztéséből ered.
- **„128 × 128 = 16 385 laphiba.”** Helyesen **16 384**.
- **„A lapozás nem támogatja a függvények megosztását.”** Az előadás táblázata azt kérdezi, *megkönnyíti-e*. Lapozással is lehet lapokat megosztani (osztott könyvtár, COW), csak a megosztás egysége a lap, nem egy logikai egység.
- **„A szegmentálásnál a belső fragmentáció ritkább.”** Tiszta szegmentálásnál **nincs** belső töredezettség, mert a szegmens pontosan akkora, amekkora kell. Külső viszont van.
- **„A lapozás bonyolultabb hardvert igényel, a szegmentálás egyszerűbb táblát.”** Mindkettőhöz MMU kell. A szegmenstábla kisebb, de a szegmentálásnál összeadás, határellenőrzés és a külső töredezettség kezelése a teher.
- **„Laphibánál az OS mindig kiír egy lapkeretet a lemezre.”** Csak ha nincs szabad keret, és az áldozat **módosított** (M = 1). Tiszta lapot egyszerűen felülír.
- **„A FIFO-nál több keret mindig kevesebb laphibát ad.”** Éppen ez a **Bélády-anomália** cáfolata: 3 kerettel 9, 4 kerettel 10 laphiba.
- **„Az LRU egyszerűen megvalósítható.”** A pontos LRU minden memóriahivatkozásnál frissítést kíván, ezért a gyakorlatban **közelítéseket** használnak: óra, öregítés, WSClock.

## Szóbeli próba

1. Mi a különbség a statikus (rögzített) és a dinamikus (változó) partíciók között? Melyiknél milyen töredezettség lép fel?
2. Hasonlítsd össze a first, next, best és worst fit algoritmust. Lyukak: 10, 4, 20, 18, 7, 9, 12, 15 KB; kérések: 12, 10, 9 KB. Melyik melyik lyukat választja?
3. Hogyan működik a buddy rendszer? Hány K-t foglal egy 70 K-s kérés, és mennyi a belső töredezettség?
4. Mire jó a slab foglaló, és miért gyorsabb a buddynál a kernelobjektumokra?
5. Hogyan fordít az MMU? Fordítsd le a 8196-os virtuális címet a Tanenbaum-féle laptáblával.
6. Milyen mezők vannak egy laptábla-bejegyzésben, és mire valók az R és az M bitek?
7. Mi a TLB, és miért működik? Számold ki az effektív elérési időt 98%-os találati arány mellett.
8. Miért kell többszintű laptábla? Bontsd fel a 0x00403004 címet PT1, PT2 és eltolás részre. Mi az invertált laptábla?
9. Mi történik laphibánál lépésről lépésre? Miért kell újraindítani az utasítást?
10. Mondd végig az OPT, FIFO, LRU és óra algoritmust! Melyik valósítható meg, és melyik a mérce?
11. Mi a Bélády-anomália? Mutasd meg a 1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5 sorozaton.
12. Mi a munkahalmaz, mi a vergődés, és hogyan védekezünk ellene (PFF, terheléscsökkentés)?
13. Hogyan fordít a szegmentálás? Mi lesz a (2, 53) és a (0, 1222) címből a példatáblával?
14. Milyen előnyei vannak a szegmentálásnak a lapozással szemben, és milyen problémái? Hogyan kombinálja a kettőt az x86?
15. Hasonlítsd össze a lapozást és a szegmentálást legalább öt szempont szerint.

## Források

- [Hivatalos NETCOMP-tételsor](../../README.md#netcomp) · Kapott Word – 2022-es kidolgozás (helyi forrás) · Kapott PDF – 1–4. oldal (helyi forrás)
- Operációs rendszerek előadás, 6. Memóriakezelés és 7. Virtuális memóriakezelés (PTE MIK, 2016/17 tavasz): partíciók, foglalási stratégiák, buddy, slab, relokáció, lapozás, TLB, invertált tábla, COW, lapcsere, munkahalmaz, szegmentálás (helyi forrás)
- Hálózati és számítógépes ismeretek – régebbi (2018-as tételsorhoz készült) kidolgozás, memóriagazdálkodás fejezet (helyi forrás)
- A. S. Tanenbaum, H. Bos: *Modern operációs rendszerek*, 3. fejezet (Memóriakezelés: csere, virtuális memória, laptáblák, TLB, lapcserélési algoritmusok, szegmentálás, Intel Pentium)
- A. Silberschatz, P. B. Galvin, G. Gagne: *Operating System Concepts*, Main Memory és Virtual Memory fejezet (szegmentálási és lapcsere-példák, effektív elérési idő)
- W. Stallings: *Operating Systems: Internals and Design Principles*, Memory Management és Virtual Memory fejezet (buddy rendszer, PFF)
- L. A. Belady, R. A. Nelson, G. S. Shedler: *An anomaly in space-time characteristics of certain programs running in a paging machine*, Communications of the ACM, 1969
- P. J. Denning: *The working set model for program behavior*, Communications of the ACM, 1968
