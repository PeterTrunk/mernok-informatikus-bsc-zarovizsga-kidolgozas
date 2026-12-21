# NETCOMP-2022-13 – Memóriatípusok, SRAM, DRAM és a gyorsítótár

> Ismertesse a különböző memóriatípusok jellemzőit, az SRAM-ok és DRAM-ok működési elvét, tipikus felhasználásukat. Milyen elven működnek a gyorsítótárak?

**A felelet váza:**

1. a memóriahierarchia: miért kell több fajta tár;
2. a memóriák osztályozása és jellemzői, a rekesz, a szó és a bájtsorrend;
3. a **ROM-család** (ROM, PROM, EPROM, EEPROM, flash);
4. **SRAM:** flip-flop cella, gyors, nincs frissítés, gyorsítótár;
5. **DRAM:** kondenzátoros cella, frissítés, sor- és oszlopcímzés, SDRAM és DDR, főmemória;
6. **gyorsítótár:**
   - lokalitás, találati arány, átlagos elérési idő,
   - blokk, leképezés (direkt, teljesen és halmazasszociatív),
   - csere, írási stratégia, szintek, egyesített és osztott cache;
7. hibajelzés és -javítás (paritás, Hamming, ECC) röviden.

## 1. Miért kell több fajta memória? A memóriahierarchia

A tökéletes memória **nagy, gyors, olcsó és nem felejtő** lenne. Ilyen nincs: minél gyorsabb egy tár, annál **drágább** bitenként, és annál **kisebb**. Ezért a gépek **hierarchiát** építenek. Fent kicsi és gyors tárak vannak a CPU közelében, lent nagy és lassú, de olcsó tárak.

```mermaid
flowchart TB
    R["Regiszterek<br/>~1 KB · < 1 ns · a CPU-ban"] --> L1["L1 gyorsítótár (SRAM)<br/>32–64 KB magonként · ~1 ns"]
    L1 --> L2["L2 gyorsítótár (SRAM)<br/>256 KB – 2 MB · ~3–5 ns"]
    L2 --> L3["L3 gyorsítótár (SRAM)<br/>néhány – több tíz MB · ~10–20 ns, közös"]
    L3 --> M["Főmemória (DRAM)<br/>GB-ok · ~50–100 ns"]
    M --> S["Háttértár: SSD (flash) / merevlemez<br/>TB-ok · ~0,1 ms / ~10 ms · nem felejtő"]
    S --> A["Archív tár: szalag, optikai lemez<br/>PB-ok · másodpercek-percek"]
    classDef fast fill:#fde2c8,stroke:#c0392b,color:#000
    classDef mid fill:#fff3cd,stroke:#b7950b,color:#000
    classDef slow fill:#d4edda,stroke:#1e8449,color:#000
    class R,L1,L2,L3 fast
    class M mid
    class S,A slow
```

*Felülről lefelé nő a kapacitás és az elérési idő, és csökken a bitenkénti ár. A felső szintek felejtők, az alsók nem.*

A hierarchia azért működik, mert a programok **lokálisan** használják a memóriát (lásd 6. fejezet). A gyakran használt adatok így a gyors szinteken lesznek.

## 2. A memóriák osztályozása és jellemzői

| Szempont | Fajták | Példa |
|---|---|---|
| **Hely a hierarchiában** | **elsődleges** (a CPU közvetlenül, I/O nélkül éri el): regiszter, gyorsítótár, főmemória · **másodlagos** (háttértár): lemez, SSD · **harmadlagos** (archív): szalag, optikai könyvtár | |
| **Adatmegőrzés** | **felejtő** (*volatile*): a tápfeszültséggel elveszik · **nem felejtő** (maradandó) | RAM ↔ ROM, flash, lemez |
| **Írhatóság** | **csak olvasható** · egyszer írható · **többször írható és olvasható** | ROM · PROM · RAM, flash |
| **Hozzáférés módja** | **tetszőleges** (*random access*): bármely rekesz ugyanannyi idő alatt · **közvetlen** (*direct*): a lemezen bármely blokk, de a pozíciótól függő idővel · **soros** (*sequential*): az elejétől kell végigmenni | RAM · lemez · szalag |
| **Címzés egysége** | bájt- vagy szócímzés (főmemória) · blokk (lemez, SSD) · fájl (fájlrendszer) | |
| **Fizikai elv** | **félvezető**: flip-flop, kondenzátor, lebegő kapu · **mágneses**: lemez, szalag · **optikai**: CD, DVD, Blu-ray | |

**Jellemző paraméterek:** kapacitás, **elérési idő** (a kéréstől az adatig), **ciklusidő** (két egymást követő elérés között), sávszélesség, bitenkénti ár, fogyasztás, adatmegőrzés, élettartam (írási ciklusok száma).

**Rekesz, szó, bájtsorrend:**

- A memória **rekeszekből** áll, és mindegyiknek **címe** van. A rekesz a **legkisebb címezhető egység**. Ma szinte mindenütt **8 bit** (bájt), régen 1–60 bit is előfordult.
- *n* bites címmel 2ⁿ rekesz címezhető, függetlenül a rekesz méretétől.
- A **szó** több bájtból áll (32 bites gépen 4, 64 bitesen 8 bájt). Az utasítások többsége szavakkal dolgozik.
- **Bájtsorrend** (*endianness*): **big endian** (a legnagyobb helyiértékű bájt van az alacsonyabb címen; SPARC, IBM nagygépek, hálózati bájtsorrend) és **little endian** (a legkisebb helyiértékű van elöl; Intel x86).

## 3. Csak olvasható és nem felejtő félvezető memóriák

| Típus | Írás | Törlés | Jellemző, felhasználás |
|---|---|---|---|
| **ROM** (maszk-ROM) | **gyártáskor** kerül bele a bitminta | nem lehet | Nagy darabszámban olcsó, de a megrendelés és a gyártás között sok idő telik el. Régen BIOS, firmware, játékkazetták. |
| **PROM** | a felhasználó **egyszer** programozza („beégeti”: biztosítékokat éget ki egy mátrixban) | nem lehet | egyedi kis szériák |
| **EPROM** | programozóval | **UV-fénnyel**, a tokon lévő kvarcablakon át, egészében, percek alatt | fejlesztés, régi BIOS |
| **EEPROM** | **elektromosan**, helyben, akár bájtonként | elektromosan, bájtonként | lassú írás, kis kapacitás: beállítások tárolása (például mikrovezérlők, kártyák) |
| **Flash** | elektromosan, **lapokban** | elektromosan, **blokkokban** | Az EEPROM utódja: sokkal olcsóbb és sűrűbb, olvasása gyors (~50 ns NOR esetén). Korlátozott a törlési ciklusok száma (~10³–10⁵). **SSD, pendrive, memóriakártya, firmware (BIOS/UEFI).** |

A flash a **lebegő kapus** tranzisztor elvén működik: a szigetelt kapura juttatott töltés évekig megmarad. Ezért nem felejtő. Az írást és a törlést kopáskiegyenlítés teszi tartóssá.

## 4. SRAM – statikus RAM

### 4.1 Működési elv

- **Egy bitet egy bistabil billenőkör (flip-flop) tárol.** Ez két, egymás kimenetére kötött **inverter**: az egyik kimenete a másik bemenete. Így két stabil állapotuk van (0 vagy 1), és amíg van tápfeszültség, **magától megtartja** az állapotát.
- A szokásos **6 tranzisztoros** (6T) cella: két inverter (4 tranzisztor) és **2 hozzáférési tranzisztor**, amelyeket a **szóvonal** (*word line*) nyit. Ezek kötik a cellát a **bitvonalpárhoz** (BL és BL̄).
- **Olvasás:** a szóvonal kinyit, és a cella a két bitvonal közé kis feszültségkülönbséget tesz. Ezt egy **érzékelő erősítő** felerősíti. **Az olvasás nem rombolja** a tartalmat.
- **Írás:** a bitvonalakra kényszerített erős jel átbillenti a flip-flopot.
- Az előadás példája: **RS-tároló két NOR-kapuból** (a kapukat lásd NETCOMP-15).

```mermaid
flowchart LR
    BL["Bitvonal BL"] --- T1["hozzáférési<br/>tranzisztor"]
    T1 --- Q["Inverter 1<br/>kimenet: Q"]
    Q -- "Q → Inverter 2 bemenete" --> NQ["Inverter 2<br/>kimenet: Q̄"]
    NQ -- "Q̄ → Inverter 1 bemenete" --> Q
    NQ --- T2["hozzáférési<br/>tranzisztor"]
    T2 --- BLN["Bitvonal BL̄"]
    WL["Szóvonal (WL):<br/>kiválasztja a sort"] -. "kinyitja" .-> T1
    WL -. "kinyitja" .-> T2
```

*A 6T SRAM-cella elve: két visszacsatolt inverter tartja a bitet, a szóvonal által nyitott két tranzisztor köti a bitvonalakhoz.*

### 4.2 Jellemzői és felhasználása

| Előny | Hátrány |
|---|---|
| **gyors:** elérési idő ~1 ns-tól néhány ns-ig | **6 tranzisztor bitenként:** nagy terület, **kis sűrűség** |
| **nem kell frissíteni** (statikus), egyszerű vezérlés | **drága** bitenként |
| a **ciklusidő ≈ elérési idő** (nincs visszaírás, nincs előtöltés) | gyors működésnél **nagy fogyasztás**, mai csíkszélességnél jelentős szivárgás |
| a CPU-val azonos gyártástechnológiával a lapkára integrálható | nagy kapacitásra nem gazdaságos |

**Tipikus felhasználás:**

- **gyorsítótárak** (L1, L2, L3) a CPU-ban,
- regisztertárak, TLB, elágazási táblák,
- **mikrovezérlők** belső RAM-ja,
- hálózati eszközök gyors táblái.

## 5. DRAM – dinamikus RAM

### 5.1 Működési elv

- **Egy bit = egy tranzisztor + egy kondenzátor** (1T1C cella). A **feltöltött** kondenzátor az 1, a **kisütött** a 0. A tranzisztor kapcsolóként köti a kondenzátort a bitvonalhoz, amikor a szóvonal kiválasztja.
- A kondenzátor **töltése szivárog**: néhány tíz milliszekundum alatt annyira lecsökken, hogy a bit elveszne. Ezért a tartalmat **rendszeresen frissíteni** kell, innen a **„dinamikus”** név.
  - Szabvány szerint minden sort **64 ms-onként** (forró állapotban 32 ms-onként).
  - A memóriavezérlő ezt automatikusan végzi, a felhasználó nem látja.
- A kondenzátor kapacitása **nagyon kicsi**, ma kb. 10–30 **femtofarad**. Az olvasáskor a bitvonalra jutó feszültségváltozás parányi, ezt érzékelő erősítők erősítik fel.
- **Az olvasás romboló:** a kiolvasáskor a kondenzátor kisül, ezért a sor tartalmát **vissza kell írni**. Ezt az érzékelő erősítők végzik a sor aktiválásakor, egyben ez maga a frissítés is.

### 5.2 Szervezés: sor- és oszlopcímzés

A DRAM-lapka cellái **mátrixba** (sorok × oszlopok) szerveződnek. A cím **két részletben**, ugyanazokon a lábakon érkezik (**multiplexelt cím**), így a lábak száma a felére csökken.

Példa: egy 4 M × 1 bites lapkán 22 címbit van, ez 11 sor- és 11 oszlopcímbit, és csak 11 címláb kell.

```mermaid
flowchart LR
    A["Cím a<br/>memóriavezérlőtől"] --> RAS["1. sorcím + RAS<br/>(Row Address Strobe):<br/>a teljes sor aktiválása"]
    RAS --> SA["2. érzékelő erősítők:<br/>a sor összes bitje<br/>a sorpufferbe kerül"]
    SA --> CAS["3. oszlopcím + CAS<br/>(Column Address Strobe):<br/>a kért bit(ek) kiválasztása"]
    CAS --> D["4. adat a kimeneten"]
    SA --> W["visszaírás a sorba<br/>(az olvasás romboló volt)"]
    D --> P["5. előtöltés (precharge):<br/>a bitvonalak alaphelyzetbe,<br/>jöhet a következő sor"]
```

- A **ciklusidő hosszabb az elérési időnél**, mert a visszaírás és az előtöltés is idő. Ugyanabból a **már megnyitott sorból** viszont a további oszlopok gyorsan olvashatók. Ezt használja ki az FPM, az EDO, és a mai DRAM sorozatos (*burst*) átvitele.
- **Frissítési költség (számpélda):**
  - 8192 sor 64 ms alatt: ~7,8 µs-onként egy frissítési parancs,
  - egy parancs ~350 ns-ig foglalja a lapkát,
  - így az idő ~4,5%-a megy frissítésre.
  - A DRAM lassúságának **nem a frissítés a fő oka**, hanem a sor aktiválása, a parányi töltés érzékelése és az előtöltés.

### 5.3 A DRAM fejlődése

| Típus | Lényege |
|---|---|
| **FPM** (*Fast Page Mode*) DRAM | Mátrix, a megnyitott sorból több oszlop olvasható egyetlen sorcímmel. **Aszinkron** (nincs közös órajel). ~176 MB/s. |
| **EDO** (*Extended Data Output*) DRAM | A következő elérés már akkor indulhat, amikor az előző adata még a kimeneten van (egyszerű csővezeték), így nagyobb a sávszélesség. |
| **SDRAM** (*Synchronous DRAM*) | **Szinkron:** a műveletek a **rendszer órajeléhez** igazodnak, a válasz fix számú órajel után jön (CAS-késleltetés). Sorozatos átvitel, több bank. 2000-re minden PC-ben ez volt. |
| **RDRAM** (Rambus) | Nagy órajelű, keskeny sín. Drága, melegebb, nagyobb késleltetésű. A kétcsatornás DDR kiszorította. |
| **DDR SDRAM** | *Double Data Rate:* az órajel **felfutó és lefutó élén** is visz adatot, így órajelenként kétszeres adatátvitel. 2,5 V. |
| **DDR2 / DDR3 / DDR4 / DDR5** | Egyre nagyobb átviteli sebesség és egyre kisebb feszültség (1,8 → 1,5/1,35 → 1,2 → 1,1 V). Nagyobb előolvasás (*prefetch*), több bankcsoport. A DDR5 egy modulon két független 32 bites alcsatornát használ. |

**Sávszélesség:** átviteli ráta × buszszélesség.

- DDR4-3200: 3200 millió átvitel/s × 8 bájt (64 bit) = **25,6 GB/s** csatornánként.
- DDR5-5200: **41,6 GB/s**.
- Kétcsatornás PC-ben ennek kétszerese.

**Modulok:**

- **SIMM** (*Single Inline*): 30 és 72 érintkezős, 8, illetve 32 bites adatút. A két oldal érintkezői ugyanazt a jelet viszik.
- **DIMM** (*Dual Inline*): 64 bites, a két oldal érintkezői különbözők. 168 érintkezős (SDRAM), 184 (DDR), 240 (DDR2, DDR3), 288 (DDR4, DDR5).
- **SO-DIMM:** kisebb, noteszgépekbe, routerekbe, nyomtatókba.
- **Szerverekben ECC-modul:** 72 bit, 64 adatbit és 8 ellenőrző bit (lásd 7. fejezet).

### 5.4 Jellemzői és felhasználása

| Előny | Hátrány |
|---|---|
| **1 tranzisztor + 1 kondenzátor bitenként:** **nagy sűrűség**, GB-ok egy modulon | **lassabb:** a sor aktiválása, érzékelés, előtöltés; elérési idő néhány tíz ns |
| **olcsó** bitenként | **frissítés kell:** bonyolultabb vezérlő, kis időveszteség |
| alacsony fogyasztás bitenként (készenlétben is) | romboló olvasás, a ciklusidő > elérési idő |

**Tipikus felhasználás:**

- **főmemória** (operatív tár) a számítógépekben és telefonokban (LPDDR),
- **videomemória** (GDDR, HBM),
- gyorsítótár a háttértárakban (SSD- és lemezvezérlők).

### 5.5 SRAM és DRAM összevetése

| | **SRAM** | **DRAM** |
|---|---|---|
| Tárolóelem | flip-flop (két visszacsatolt inverter) | kondenzátor töltése |
| Tranzisztor bitenként | **6** (régen 4 + 2 ellenállás) | **1** (+ 1 kondenzátor) |
| Frissítés | **nem kell** | **kell** (64 ms-onként) |
| Olvasás | nem romboló | **romboló**, visszaírás kell |
| Elérési idő | ~1–10 ns | ~50–100 ns (a CPU-tól nézve) |
| Sűrűség, ár | kicsi sűrűség, **drága** | nagy sűrűség, **olcsó** |
| Felhasználás | **gyorsítótár**, regiszterek, mikrovezérlők | **főmemória**, videomemória |

## 6. A gyorsítótár (cache) működési elve

### 6.1 Miért kell, és miért működik?

- A **CPU sokkal gyorsabb** a főmemóriánál, és a különbség évtizedek óta nő (**memóriafal**): egy DRAM-elérés több száz CPU-ciklus.
- Lehetőségek:
  - a CPU **várakozik**, ami pazarlás,
  - **csupa gyors memóriát** építünk, ami megfizethetetlen, és nem is fér a CPU mellé,
  - kompromisszum: egy **kicsi, gyors** (SRAM) tár a CPU és a főmemória közé, amely a főmemória **éppen használt részeinek másolatát** tartja. Ez a **gyorsítótár**.
- **A lokalitás elve** miatt működik:
  - **időbeli lokalitás:** amit a program most használt, azt hamarosan **újra** használja (ciklusváltozó, ciklusmag utasításai),
  - **térbeli lokalitás:** ha egy címet használt, hamarosan a **szomszédos** címeket is (tömbök bejárása, egymás utáni utasítások).
  - Ezért a gyorsítótár **egész blokkokat** (*cache line*, tipikusan **64 bájt**) tölt be, nem egyes szavakat.
- Ugyanez az elv sok más helyen is megjelenik: lemezgyorsítótár, TLB, böngésző- és DNS-gyorsítótár.

### 6.2 Találati arány és átlagos elérési idő

- **Találat** (*hit*): a kért adat a gyorsítótárban van.
- **Hiány** (*miss*): nincs ott. Ilyenkor a főmemóriából a teljes blokk betöltődik, és utána onnan szolgálja ki.
- *h* a **találati arány**, 1 − *h* a hibaarány, *c* a gyorsítótár, *m* a főmemória elérési ideje. Az átlagos elérési idő (Tanenbaum):

$$t_{\text{átl}} = c + (1-h)\cdot m$$

- **Példa:** c = 1 ns, m = 60 ns.

| Találati arány | Átlagos elérési idő |
|---|---|
| 50% | 31 ns |
| 95% | 4 ns |
| 99% | 1,6 ns |

- Ha egy szót *k*-szor olvasunk, az első a memóriából jön, a többi *k* − 1 a gyorsítótárból, így h = (k − 1)/k.
- **Kétszintű példa:** L1 1 ns, 95%-os találat; L2 4 ns, a hozzá érkezőknél 80%-os találat; DRAM 80 ns. Az átlag 1 + 0,05 · (4 + 0,2 · 80) = **2 ns**.

```mermaid
flowchart TB
    A["CPU: olvasás az A címről"] --> L["A cím felbontása:<br/>TAG | INDEX | OFFSET"]
    L --> S["az INDEX kiválaszt egy halmazt (sort)"]
    S --> C{"van érvényes sor,<br/>amelynek a TAG-je egyezik?"}
    C -- "igen: TALÁLAT" --> H["az OFFSET szerinti bájtok<br/>a sorból → CPU (~1 ns)"]
    C -- "nem: HIÁNY" --> V["áldozat kiválasztása a halmazban<br/>(LRU, FIFO, véletlen)"]
    V --> D{"az áldozat módosított<br/>(dirty, visszaíró cache)?"}
    D -- igen --> WB["visszaírás a memóriába"]
    D -- nem --> F
    WB --> F["a teljes blokk (például 64 B)<br/>betöltése a memóriából"]
    F --> H
```

### 6.3 Leképezés: hova kerülhet egy blokk?

A memóriacímet a gyorsítótár három részre bontja:

- **offset:** a bájt helye a blokkon belül,
- **index:** melyik sor vagy halmaz,
- **tag (címke):** a cím maradéka, ezt tárolja a sor, hogy tudjuk, **melyik** memóriablokk van benne.

Minden sornak van egy **érvényes bitje**, visszaíró cache-nél egy **módosított** (*dirty*) bitje is.

| Leképezés | Hova kerülhet egy blokk? | Keresés | Előny | Hátrány |
|---|---|---|---|---|
| **Direkt** (*direct-mapped*) | **pontosan egy** sorba: index = blokkszám mod sorok száma | egyetlen tag-összevetés | egyszerű, gyors, olcsó | **ütközési hiány:** két, ugyanarra a sorra képződő blokk folyton kiszorítja egymást |
| **Teljesen asszociatív** | **bármelyik** sorba | **minden** sor tagjét egyszerre össze kell vetni (asszociatív memória) | a legjobb kihasználás, nincs ütközés | drága, lassú, csak kis méretben (például a TLB) |
| **Halmazasszociatív**, *n*-utas | egy **halmazon** belül bármelyik *n* sorba | *n* összevetés párhuzamosan | jó kompromisszum | *n*-nel nő a bonyolultság |

A mai CPU-kban az L1 jellemzően 8–12-utas, az L3 12–16-utas.

**Számpélda (32 bites cím, 32 KiB gyorsítótár, 64 B-os blokk = 512 sor):**

| Szervezés | Offset | Index | Tag | A 0x12345678 cím |
|---|---|---|---|---|
| direkt leképezésű (512 halmaz) | 6 bit | 9 bit | 17 bit | tag 0x2468, index 345, offset 56 |
| 8-utas halmazasszociatív (64 halmaz) | 6 bit | 6 bit | 20 bit | tag 0x12345, index 25, offset 56 |

**Ütközés szimulációval:** 4 soros gyorsítótár, a blokksorozat 0, 4, 0, 4, 0, 4, 1, 5, 1.

| Szervezés | Eredmény (H = hiány, T = találat) | Találat |
|---|---|---|
| direkt (a 0 és a 4 ugyanarra a sorra képződik) | H H H H H H H H H | **0/9** |
| 2-utas halmazasszociatív, LRU | H H T T T T H H T | **5/9** |
| teljesen asszociatív, LRU | H H T T T T H H T | **5/9** |

### 6.4 Csere és írás

**Csere** (ha a halmaz tele van):

- **LRU** (a legrégebben használt): jó, de sok utasnál drága, ezért közelítéseket (pszeudo-LRU) használnak,
- **FIFO**,
- **véletlen:** meglepően jó és olcsó.

**Írási stratégiák:**

| Stratégia | Működés | Előny | Hátrány |
|---|---|---|---|
| **Átíró** (*write-through*) | Minden írás **azonnal** a memóriába is megy. | A memória mindig naprakész, egyszerű. | Sok memóriaforgalom. Írási puffer kell, hogy a CPU ne várjon. |
| **Visszaíró** (*write-back*, *copy-back*) | Az írás csak a gyorsítótárba megy, a sor **módosítottnak** jelölődik. A memóriába csak **kiszoruláskor** íródik vissza. | Sokkal kevesebb memóriaforgalom, ha egy sort többször írunk. | Bonyolultabb. A memória átmenetileg elavult, ami DMA-nál és több magnál koherenciakérdés. |

**Írási hiánynál:**

- **írásra foglalás** (*write-allocate*): betölti a blokkot, és ott írja (jellemzően visszaíró cache-sel),
- **írás foglalás nélkül** (*no-write-allocate*): csak a memóriába ír (jellemzően átíró cache-sel).

**A hiányok fajtái (a „3C”):**

- **kötelező** (*compulsory*): az első hivatkozás egy blokkra,
- **kapacitási** (*capacity*): a munkahalmaz nem fér el,
- **ütközési** (*conflict*): a leképezés miatt szorul ki egy blokk, pedig lenne hely.

### 6.5 Egyesített és osztott gyorsítótár, szintek, koherencia

- **Egyesített** (*unified*): utasítások és adatok egy gyorsítótárban.
  - Egyszerűbb, és a terhelés magától kiegyenlítődik.
- **Osztott** (*split*, Harvard-architektúra): külön **utasítás-** (L1I) és **adat**gyorsítótár (L1D).
  - A **csővezeték** miatt az utasításbeolvasó és az operandusbeolvasó fázis **egyszerre** olvas, és ez csak két külön gyorsítótárral lehetséges.
  - Ma az **L1 osztott**, az **L2 és L3 egyesített**.
- **Többszintű gyorsítótár:**
  - **L1:** kicsi, nagyon gyors, magonként,
  - **L2:** nagyobb, magonként,
  - **L3:** nagy, a magok **közös** gyorsítótára.
  - Ha L1-ben nincs meg az adat, L2-ben keresi, ha ott sincs, L3-ban, végül a DRAM-ban.
- **Koherencia több magnál:**
  - ha két mag gyorsítótárában is ott van ugyanaz a blokk, és az egyik írja, a másiknak érvényteleníteni kell a saját példányát,
  - ezt protokoll végzi, például **MESI** (Modified, Exclusive, Shared, Invalid), a sín figyelésével vagy könyvtárral.
- **A programozó is sokat tehet:** a tömböt a tárolás sorrendjében (C-ben soronként) bejárni sokkal gyorsabb, mert minden betöltött 64 bájtos blokkot végig kihasznál.

## 7. Hibajelzés és hibajavítás a memóriában

A memória bitjei átbillenhetnek, például elektromos zavar vagy kozmikus sugárzás miatt. Ellenszerek:

- **Paritásbit:** egy extra bit, amely az 1-esek számát párosra (vagy páratlanra) egészíti ki.
  - Példa páros paritással: 0101100 → 01011001.
  - **Egy** bithibát **jelez**, javítani nem tud.
- **Hamming-távolság:** ennyi bitben tér el két kódszó.
  - *d* bithiba **jelzéséhez** d + 1 távolságú kód kell,
  - *d* bithiba **javításához** 2d + 1 távolságú.
- **Hamming-kód:**
  - *m* adatbithez *r* ellenőrző bit kell, ahol m + r + 1 ≤ 2ʳ. Például 64 adatbithez 7, a kettős hiba jelzéséhez még egy, összesen 8;
  - a paritásbitek a **2 hatványainak** megfelelő pozíciókon vannak (1, 2, 4, 8…), és egymást átfedő bitcsoportokat ellenőriznek;
  - az eltérő paritásbitek **sorszámainak összege** megadja a hibás bit helyét.
- **ECC memória** (szerverekben):
  - 64 adatbithez 8 ellenőrző bit (SECDED: egy hibát javít, kettőt jelez),
  - a DDR5 a lapkán belül is használ hibajavítást.

## 8. Gyakori tévedések

Ezek az örökölt jegyzetekben is előfordulnak.

- **„Az SDRAM az SRAM és a DRAM hibridje.”** (előadás, kapott PDF) Az **S** a **szinkron** szóra utal: az SDRAM **tisztán DRAM**, kondenzátoros cellákkal és frissítéssel. Csak az interfésze szinkron (a rendszer órajeléhez igazodik).
- **„A DRAM kondenzátorai néhány pikofaradosak.”** A mai DRAM-cella kapacitása **néhány tíz femtofarad** (10⁻¹⁵ F), ezerszer kisebb. Éppen ezért kell érzékeny erősítő és frissítés.
- **„A DRAM a frissítés miatt lassabb.”** A frissítés csak az idő néhány százalékát viszi el (a fenti példában ~4,5%-ot). A fő ok a **sor aktiválása**, a parányi töltés **érzékelése**, a **romboló olvasás** utáni visszaírás és az **előtöltés**.
- **„Frissítés másodpercenként 200–500-szor.”** A szabvány szerint minden sort **64 ms-onként** (forrón 32 ms-onként) kell frissíteni, ez sorónként **~16 (31)** frissítés másodpercenként. Az egyes frissítési parancsok persze sokkal sűrűbben követik egymást (~7,8 µs-onként), mert egy parancs csak néhány sort frissít.
- **„Az SRAM energiatakarékos, nem fogyaszt sokat.”** Részben igaz: nem kell frissíteni, és nyugalmi állapotban (CMOS) kicsi a fogyasztása. A **gyors, nagy órajelű SRAM** (CPU-gyorsítótár) viszont **sokat fogyaszt**, és a mai csíkszélességnél jelentős a szivárgási áram is. Bitenként a DRAM a kedvezőbb.
- **„Az SRAM-ot kis memóriaigényű feladatokra használják, mert nem érné meg DRAM-vezérlőt építeni.”** Ez egyes mikrovezérlőknél igaz. Az SRAM fő felhasználási területe azonban a **sebesség** miatt a **gyorsítótár**.
- **„Helyi adatelérés (temporal) és helyi elhelyezkedés (spatial).”** Magyarul **időbeli** és **térbeli lokalitás**: ugyanazt a címet hamarosan újra, illetve a szomszédos címeket hamarosan.
- **„A mágneses lemez tetszőleges hozzáférésű, mint a RAM.”** A lemez **közvetlen hozzáférésű**: bármely blokk elérhető, de az elérési idő a fej helyzetétől függ. A RAM-ban minden rekesz **ugyanannyi idő** alatt érhető el.
- **„A DDR4 órajele 1066–2133 MHz.”** Ez az I/O-órajel. Az átviteli ráta ennek **kétszerese** (2133–4266 millió átvitel/s), mert a DDR mindkét órajelélen visz adatot. A modulok neve (DDR4-3200) az átviteli rátát jelöli.
- **„SIMM- és DIMM-modulokon ritka a hiba, ezért a hibajavítást elhagyják.”** Asztali gépeken gyakran igen, de **szervereken** az ECC alapkövetelmény. Nagy memóriánál a kozmikus sugárzás okozta bitátfordulás nem ritka.

## Szóbeli próba

1. Miért kell memóriahierarchia? Sorold fel a szinteket méret és sebesség szerint!
2. Milyen szempontok szerint osztályozhatók a memóriák? Mi a különbség a tetszőleges, a közvetlen és a soros hozzáférés között?
3. Mi a különbség a ROM, a PROM, az EPROM, az EEPROM és a flash között?
4. Hogyan tárol egy bitet az SRAM? Rajzold fel a 6T cella elvét! Miért nem kell frissíteni?
5. Hogyan tárol egy bitet a DRAM? Miért kell frissíteni, és milyen gyakran?
6. Miért multiplexelt a DRAM címe? Mi a RAS, a CAS és az előtöltés? Miért hosszabb a DRAM ciklusideje az elérési idejénél?
7. Mi az SDRAM, és mit jelent a DDR? Számold ki egy DDR4-3200 csatorna sávszélességét!
8. Hasonlítsd össze az SRAM-ot és a DRAM-ot! Melyiket mire használják, és miért?
9. Mi a lokalitás elve? Miért tölt be a gyorsítótár egész blokkokat?
10. Írd fel az átlagos elérési idő képletét! Számold ki c = 1 ns, m = 60 ns és h = 95% esetén!
11. Mi a direkt leképezésű, a teljesen asszociatív és a halmazasszociatív gyorsítótár? Bontsd fel a címet tag, index és offset részre!
12. Mi a különbség az átíró és a visszaíró stratégia között? Mire jó a módosított bit?
13. Mi az egyesített és az osztott (Harvard) gyorsítótár? Miért osztott az L1?
14. Hogyan jelzi és javítja a hibát a paritásbit, illetve a Hamming-kód?

## Források

- [Hivatalos NETCOMP-tételsor](../../README.md#netcomp) · Kapott Word – 2022-es kidolgozás (helyi forrás) · Kapott PDF – 1–4. oldal (helyi forrás)
- Várady Géza: Számítógép-architektúrák – Memóriák (előadásdiák: címzés, bájtsorrend, hibajavító kódok, gyorsítótár, SRAM, DRAM, SDRAM–DDR5, ROM-család, flash) (helyi forrás)
- Várady Géza: Számítógép-architektúrák 1. (PTE, TÁMOP jegyzet), a memóriák fejezet (helyi forrás)
- A. S. Tanenbaum, T. Austin: *Számítógép-architektúrák*, 2.2 (Központi memória: bitek, címek, bájtsorrend, hibajavító kódok, gyorsítótár), 3.3.5–3.3.6 (Memórialapkák, RAM és ROM)
- J. L. Hennessy, D. A. Patterson: *Computer Architecture: A Quantitative Approach*, a memóriahierarchia fejezete (gyorsítótár-szervezés, írási stratégiák, a hiányok fajtái)
- JEDEC JESD79 sorozat (DDR–DDR5 szabványok: frissítési időköz, átviteli ráták)
