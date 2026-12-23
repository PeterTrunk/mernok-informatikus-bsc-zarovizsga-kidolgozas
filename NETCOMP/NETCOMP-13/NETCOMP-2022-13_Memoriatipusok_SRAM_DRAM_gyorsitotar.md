# NETCOMP-2022-13 – Memóriatípusok, SRAM, DRAM és a gyorsítótár

> Ismertesse a különböző memóriatípusok jellemzőit, az SRAM-ok és DRAM-ok működési elvét, tipikus felhasználásukat. Milyen elven működnek a gyorsítótárak?

**Első olvasásra** a 2–3. részben az osztályozást nézd meg, majd a 4.1., 5.1., 5.5. és 6.1–6.2. részt olvasd el. A felelethez tudd elmagyarázni, mi tartja meg a bitet, miért kerül az egyik cellatípus a gyorsítótárba, a másik a főmemóriába, és mi történik két szomszédos cím olvasásakor. A modulok története és a hibajavító kódok kiegészítő anyagok.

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

A gyors, nagy kapacitású, olcsó és tartós tárolást különböző technológiákkal oldjuk meg. A CPU közelében kis kapacitású, gyors, bitenként drágább tárakat használunk. Lejjebb nagyobb, lassabb és bitenként olcsóbb tárak következnek. Az ábra egy lehetséges gép nagyságrendjeit szemlélteti, a tényleges méretek és késleltetések gépenként eltérnek.

```mermaid
flowchart TB
    R["Regiszterek a CPU-ban"] --> L1["L1 gyorsítótár (SRAM)<br/>néhány tíz KiB · ~1 ns"]
    L1 --> L2["L2 gyorsítótár (SRAM)<br/>256 KiB – 2 MiB · ~3–5 ns"]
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
| **Adatmegőrzés** | **felejtő** (*volatile*) vagy **nem felejtő** | Az SRAM és a DRAM táp nélkül elveszíti az adatot. A ROM és a flash megőrzi. |
| **Írhatóság** | **csak olvasható** · egyszer írható · **többször írható és olvasható** | ROM · PROM · RAM, flash |
| **Hozzáférés módja** | **Tetszőleges** (*random access*) esetén egy rekesz közvetlenül címezhető, a hozzáférési idő közel azonos nagyságrendű. **Közvetlen** (*direct*) elérésnél a blokk kiválasztható, az idő a pozíciótól is függ. **Soros** eléréskor a köztes részen végig kell haladni. | RAM, merevlemez, mágnesszalag |
| **Címzés egysége** | bájt- vagy szócímzés (főmemória) · blokk (lemez, SSD) · fájl (fájlrendszer) | |
| **Fizikai elv** | **félvezető**: flip-flop, kondenzátor, lebegő kapu · **mágneses**: lemez, szalag · **optikai**: CD, DVD, Blu-ray | |

A **RAM** (*Random Access Memory*) elnevezés a hozzáférés módjára utal. A szokásos írható és olvasható munkamemóriák két típusa az SRAM és a DRAM. Mindkettő felejtő. A „statikus” szó azt jelenti, hogy tápellátás mellett a tárolt bitet nem kell időnként újratölteni.

**Jellemző paraméterek:** kapacitás, **elérési idő** (a kéréstől az adatig), **ciklusidő** (két egymást követő elérés között), sávszélesség, bitenkénti ár, fogyasztás, adatmegőrzés, élettartam (írási ciklusok száma).

**Rekesz, szó, bájtsorrend:**

- A memória **rekeszekből** áll, és mindegyiknek **címe** van. A rekesz a **legkisebb címezhető egység**. Ma szinte mindenütt **8 bit** (bájt), régen 1–60 bit is előfordult.
- *n* bites címmel 2ⁿ rekesz címezhető, függetlenül a rekesz méretétől.
- A **szó** a processzor által egységként kezelt bitcsoport. Mérete architektúrafüggő. Egy 32 bites szó 4, egy 64 bites 8 darab 8 bites bájtot foglal.
- **Bájtsorrend** (*endianness*): **big endian** (a legnagyobb helyiértékű bájt van az alacsonyabb címen; SPARC, IBM nagygépek, hálózati bájtsorrend) és **little endian** (a legkisebb helyiértékű van elöl; Intel x86).

## 3. Csak olvasható és nem felejtő félvezető memóriák

| Típus | Írás | Törlés | Jellemző, felhasználás |
|---|---|---|---|
| **ROM** (maszk-ROM) | **gyártáskor** kerül bele a bitminta | nem lehet | Nagy darabszámban olcsó, de a megrendelés és a gyártás között sok idő telik el. Régen BIOS, firmware, játékkazetták. |
| **PROM** | a felhasználó **egyszer** programozza („beégeti”: biztosítékokat éget ki egy mátrixban) | nem lehet | egyedi kis szériák |
| **EPROM** | programozóval | **UV-fénnyel**, a tokon lévő kvarcablakon át, egészében, percek alatt | fejlesztés, régi BIOS |
| **EEPROM** | **elektromosan**, helyben, akár bájtonként | elektromosan, bájtonként | lassú írás, kis kapacitás: beállítások tárolása (például mikrovezérlők, kártyák) |
| **Flash** | elektromosan, NAND esetén jellemzően lapokban | elektromosan, blokkokban | NAND például SSD-ben, pendrive-ban, memóriakártyán. NOR például firmware tárolására. |

A flash a tárolt töltés hatására megváltozó kapcsolási küszöbfeszültség alapján különbözteti meg az állapotokat. A lebegő kapus megoldásban szigetelt kapu őrzi a töltést táp nélkül is. A programozási és törlési ciklusok száma korlátozott. Az SSD vezérlője kopáskiegyenlítéssel osztja el a terhelést a blokkok között.

## 4. SRAM – statikus RAM

### 4.1 Működési elv

- **Egy bitet egy bistabil billenőkör (flip-flop) tárol.** Ez két, egymás kimenetére kötött **inverter**: az egyik kimenete a másik bemenete. Így két stabil állapotuk van (0 vagy 1), és amíg van tápfeszültség, **magától megtartja** az állapotát.
- A szokásos **6 tranzisztoros** (6T) cella: két inverter (4 tranzisztor) és **2 hozzáférési tranzisztor**, amelyeket a **szóvonal** (*word line*) nyit. Ezek kötik a cellát a **bitvonalpárhoz** (BL és BL̄).
- **Olvasáskor** a tipikus 6T cella két bitvonalát először azonos magas feszültségre töltik. A szóvonal kiválasztja a sort. A nullát tároló oldal kissé lehúzza az egyik bitvonal feszültségét. Az érzékelő erősítő a két vonal közötti különbségből állapítja meg a bitet. **A tárolt állapot megmarad.**
- **Íráskor** az íróáramkör a kívánt bitet és annak ellentettjét hajtja a bitvonalpárra. A kiválasztott cellában beáll az új állapot, amelyet a szóvonal kikapcsolása után a visszacsatolás tart fenn.
- Az előadás két NOR-kapuból felépített RS-tárolón szemlélteti a bistabil működést. Az alábbi 6T megvalósításban két inverter adja a visszacsatolást.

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
| Az olvasás után a cella tartalmát nem kell helyreállítani. A bitvonalak előtöltése külön művelet. | A fogyasztás a kialakítástól és az aktivitástól is függ. |
| a CPU-val azonos gyártástechnológiával a lapkára integrálható | nagy kapacitásra nem gazdaságos |

**Tipikus felhasználás:**

- **gyorsítótárak** (L1, L2, L3) a CPU-ban,
- egyes regisztertárak, címfordítási gyorsítótárak (TLB) és elágazási táblák,
- **mikrovezérlők** belső RAM-ja,
- hálózati eszközök gyors táblái.

## 5. DRAM – dinamikus RAM

### 5.1 Működési elv

- **Egy bitet tipikusan egy tranzisztor és egy kondenzátor tárol** (1T1C). A két töltésszint felel meg a 0 és 1 értéknek. A szóvonal vezérli a tranzisztort, amely a kiválasztott cellát a bitvonalhoz kapcsolja.
- **Íráskor** az íróáramkör a bitvonalon keresztül feltölti vagy kisüti a kiválasztott kondenzátort. A tranzisztor lezárásával a cella leválik a bitvonalról.
- **Olvasáskor** a sor aktiválásával a kondenzátor töltése megoszlik a jellemzően fél tápfeszültségre előtöltött bitvonallal. Az eredeti töltéstől függően a bitvonal feszültsége kicsit nő vagy csökken. A művelet megváltoztatja a cella töltését, ezért nevezzük **romboló olvasásnak**.
- **Helyreállításkor** az érzékelő erősítő a kis eltérést felerősíti, és amíg a cella csatlakozik, a megfelelő töltésszintet is visszaállítja. A megnyitott sor adatai az érzékelő erősítőkben, a **sorpufferben** elérhetők.
- **Időszakos frissítésre** azért van szükség, mert a kondenzátor töltése lezárt tranzisztor mellett is szivárog. A ritkán olvasott sorokban is rendszeresen helyre kell állítani az adatot. A frissítéshez nem kell a tartalmat a CPU-hoz továbbítani.

> **Két külön okot jegyezz meg.** Olvasáskor a töltésmegosztás miatt kell helyreállítani a cellát. Ha egyetlen olvasás sincs, a szivárgás miatt akkor is kell frissítés.

### 5.2 Szervezés: sor- és oszlopcímzés

A cellák sorokból és oszlopokból álló mátrixot alkotnak. A hagyományos DRAM **multiplexelt címzésénél** a sor- és oszlopcím egymás után ugyanazokon a címlábakon érkezik. A RAS a sorcím, a CAS az oszlopcím érvényességét jelzi. A szinkron memóriánál a sor megnyitása és az oszlop olvasása külön parancs.

Például egy 4 M × 1 bites, 2048 × 2048 cellás lapkán 2²² bit van. A 11 sorcímbitet és a 11 oszlopcímbitet egymás után átadva 11 címláb elég. Az alábbi ábra a hagyományos címzést szemlélteti.

```mermaid
flowchart LR
    A["Cím a<br/>memóriavezérlőtől"] --> RAS["1. sorcím + RAS<br/>(Row Address Strobe):<br/>a teljes sor aktiválása"]
    RAS --> SA["2. érzékelő erősítők:<br/>a sor összes bitje<br/>a sorpufferbe kerül"]
    SA --> CAS["3. oszlopcím + CAS<br/>(Column Address Strobe):<br/>a kért bit(ek) kiválasztása"]
    CAS --> D["4. adat a kimeneten"]
    SA --> W["visszaírás a sorba<br/>(az olvasás romboló volt)"]
    D --> Q{"Kell még adat<br/>ebből a nyitott sorból?"}
    Q -- igen --> CAS
    Q -- nem --> P["Sor lezárása és előtöltés<br/>másik sor megnyitása előtt"]
```

- **Sortalálatkor** ugyanabban a bankban a már nyitott sorból újabb oszlop választható. **Sorütközéskor** először le kell zárni az előző sort, elő kell tölteni a bitvonalakat, majd meg kell nyitni az új sort. Ezért a DRAM címezhető tetszőleges sorrendben, miközben az elérési idő változhat.
- **Frissítési költség egy példában.** Az időzítés a lapka és az üzemmód függvénye.
  - Ha 64 ms alatt 8192 frissítési parancs szükséges, két parancs átlagos időköze 64 ms / 8192 ≈ **7,81 µs**. A 8192 a parancsokat számolja. Egy parancs több sort is érinthet.
  - Tegyük fel, hogy minden ilyen parancs 350 ns-ig lefoglalja az érintett memóriát.
  - Ekkor a foglaltság 350 ns / 7812,5 ns ≈ **4,48%**. Ez az arány önmagában nem adja meg a program lassulását.
  - A DRAM lassúságának **nem a frissítés a fő oka**, hanem a sor aktiválása, a parányi töltés érzékelése és az előtöltés.

### 5.3 SDRAM és DDR – a régebbi típusok és a moduladatok kiegészítésként

| Típus | Lényege |
|---|---|
| **FPM** (*Fast Page Mode*) DRAM | Mátrix, a megnyitott sorból több oszlop olvasható egyetlen sorcímmel. **Aszinkron** (nincs közös órajel). |
| **EDO** (*Extended Data Output*) DRAM | A következő elérés már akkor indulhat, amikor az előző adata még a kimeneten van (egyszerű csővezeték), így nagyobb a sávszélesség. |
| **SDRAM** (*Synchronous DRAM*) | A parancsokat a memória interfészének órajeléhez igazítja. A CAS-késleltetés az olvasási parancstól az első adatig eltelt órajelciklusok száma. A sor megnyitása további idő lehet. |
| **RDRAM** (Rambus) | Nagy órajelű, keskeny sín. Drága, melegebb, nagyobb késleltetésű. A kétcsatornás DDR kiszorította. |
| **DDR SDRAM** | *Double Data Rate:* az órajel **felfutó és lefutó élén** is visz adatot, így órajelenként kétszeres adatátvitel. 2,5 V. |
| **DDR2 / DDR3 / DDR4 / DDR5** | Egyre nagyobb átviteli sebesség és egyre kisebb feszültség (1,8 → 1,5/1,35 → 1,2 → 1,1 V). Nagyobb előolvasás (*prefetch*), több bankcsoport. A DDR5 egy modulon két független 32 bites alcsatornát használ. |

**Elméleti csúcssávszélesség** = másodpercenkénti adatátvitelek száma × egy átvitel hasznos adatmérete bájtban.

- DDR4-3200: 3200 millió átvitel/s × 8 bájt (64 bit) = **25,6 GB/s** csatornánként.
- DDR5-5200 esetén egy 32 bites alcsatorna 5200 millió × 4 bájt/s = 20,8 GB/s. A két alcsatorna együtt **41,6 GB/s**.
- Két független, egyenként 64 adatbites csatorna együttes csúcsértéke ennek kétszerese. A tényleges sebesség a terheléstől is függ.

**Modulok:**

- **SIMM** (*Single Inline*): 30 és 72 érintkezős, 8, illetve 32 bites adatút. A két oldal érintkezői ugyanazt a jelet viszik.
- **DIMM** (*Dual Inline*): 64 bites, a két oldal érintkezői különbözők. 168 érintkezős (SDRAM), 184 (DDR), 240 (DDR2, DDR3), 288 (DDR4, DDR5).
- **SO-DIMM:** kisebb, noteszgépekbe, routerekbe, nyomtatókba.
- **ECC-modul.** Gyakori DDR4-es példa a 64 adatbit és 8 ellenőrző bit. Egy DDR5 ECC RDIMM két, egyenként 32+8 bites alcsatornával is készülhet.

### 5.4 Jellemzői és felhasználása

| Előny | Hátrány |
|---|---|
| **1 tranzisztor + 1 kondenzátor bitenként:** **nagy sűrűség**, GB-ok egy modulon | **lassabb:** a sor aktiválása, érzékelés, előtöltés; elérési idő néhány tíz ns |
| **olcsó** bitenként | **frissítés kell:** bonyolultabb vezérlő, kis időveszteség |
| Nagy kapacitás kis lapkaterületen | A nyitás után a cellák töltését helyre kell állítani. |

**Tipikus felhasználás:**

- **főmemória** (operatív tár) a számítógépekben és telefonokban (LPDDR),
- **videomemória** (GDDR, HBM),
- gyorsítótár a háttértárakban (SSD- és lemezvezérlők).

### 5.5 SRAM és DRAM összevetése

| | **SRAM** | **DRAM** |
|---|---|---|
| Tárolóelem | flip-flop (két visszacsatolt inverter) | kondenzátor töltése |
| Tranzisztor bitenként | **6** (régen 4 + 2 ellenállás) | **1** (+ 1 kondenzátor) |
| Frissítés | **nem kell** | **kell**, az időzítés típusfüggő |
| Olvasás | nem romboló | **romboló**, visszaírás kell |
| Hozzáférés | gyors, közvetlen cellakiolvasás | a nyitott sorból gyorsabb, sorváltásnál lassabb |
| Sűrűség, ár | kicsi sűrűség, **drága** | nagy sűrűség, **olcsó** |
| Felhasználás | **gyorsítótár**, regiszterek, mikrovezérlők | **főmemória**, videomemória |

## 6. A gyorsítótár (cache) működési elve

### 6.1 Miért kell, és miért működik?

- A CPU sokkal gyorsabban tud feldolgozni egy adatot, mint ahogy a főmemóriából megkapja. Például 3 GHz-en egy 60 ns-os várakozás 180 órajelciklusnak felel meg.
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
- **Hiány** (*miss*) esetén a kért blokkot a következő szintről kérjük. Egy L1-hiányt az L2 is kiszolgálhat. A főmemóriáig csak akkor jutunk el az egyszerű modellben, ha egyik gyorsítótárban sincs meg az adat.
- *h* a találatok száma osztva az összes hozzáférés számával. Az 1 − *h* a **hiányarány**. Egy gyorsítótáras, soros keresésnél minden olvasásért fizetünk *c* időt. Hiány esetén ehhez még *m* többletidő járul a következő szintről való kiszolgálásért.

$$
t_{\mathrm{avg}}=h c+(1-h)(c+m)=c+(1-h)m.
$$

- **Példa:** c = 1 ns, m = 60 ns.

| Találati arány | Átlagos elérési idő |
|---|---|
| 50% | 31 ns |
| 95% | 4 ns |
| 99% | 1,6 ns |

**Példa tömbbel.** Legyen a gyorsítótár kezdetben üres. Egy 64 bájtos blokk határán kezdődő tömbből 16 egymás melletti, egyenként 4 bájtos egész számot olvasunk sorban. Az első olvasás hiány, a betöltött blokkban viszont mind a 16 szám benne van. Kiszorítás és előbetöltés nélkül a másik 15 olvasás találat. A térbeli lokalitás így **15/16 = 93,75%** találati arányt eredményez. Ha ezután újra az első számot kérjük és még bent van, az már időbeli lokalitás.

- Ha egy kezdetben hiányzó szót *k*-szor olvasunk, és a blokk közben érvényes marad a tárban, akkor h = (k − 1)/k.
- **Kétszintű példa:** L1 1 ns, 95%-os találat; L2 4 ns, a hozzá érkezőknél 80%-os találat; DRAM 80 ns. Az átlag 1 + 0,05 · (4 + 0,2 · 80) = **2 ns**.

```mermaid
flowchart TB
    A["CPU: olvasás az A címről"] --> L["A cím felbontása:<br/>TAG | INDEX | OFFSET"]
    L --> S["Az INDEX kiválasztja a halmazt"]
    S --> C{"van érvényes sor,<br/>amelynek a TAG-je egyezik?"}
    C -- "igen: TALÁLAT" --> H["az OFFSET szerinti bájtok<br/>a sorból → CPU (~1 ns)"]
    C -- "nem: HIÁNY" --> V{"Van szabad sor<br/>a halmazban?"}
    V -- igen --> F
    V -- nem --> R["Kiszorítandó sor kijelölése"]
    R --> D{"Módosított a sor<br/>a visszaíró tárban?"}
    D -- igen --> WB["Visszaírás a következő szintre"]
    D -- nem --> F
    WB --> F["A kért blokk betöltése<br/>címke és érvényesség beállítása"]
    F --> H
```

### 6.3 Leképezés: hova kerülhet egy blokk?

A memóriacímet a gyorsítótár három részre bontja:

- **offset:** a bájt helye a blokkon belül,
- **index:** melyik sor vagy halmaz,
- **tag (címke):** a cím maradéka, ezt tárolja a sor, hogy tudjuk, **melyik** memóriablokk van benne.

Az **érvényességi bit** mutatja, hogy használható-e a sor. A címke egyezése önmagában kevés, mert bekapcsolás után a tár még nem feltétlenül tartalmaz érvényes adatot. A visszaíró tár **módosított bitje** (*dirty bit*) azt jelzi, hogy a következő szint példánya elavult.

| Leképezés | Hova kerülhet egy blokk? | Keresés | Előny | Hátrány |
|---|---|---|---|---|
| **Direkt** (*direct-mapped*) | **pontosan egy** sorba: index = blokkszám mod sorok száma | egyetlen tag-összevetés | egyszerű, gyors, olcsó | **ütközési hiány:** két, ugyanarra a sorra képződő blokk folyton kiszorítja egymást |
| **Teljesen asszociatív** | **bármelyik** sorba, egyetlen halmaz van | az összes érvényes címke szóba jön | nincs leképezési kényszerből eredő ütközés | a sok párhuzamos összehasonlító költséges |
| **Halmazasszociatív**, *n*-utas | egy **halmazon** belül az *n* sor bármelyikébe | *n* összevetés párhuzamosan | jó kompromisszum | *n*-nel nő a bonyolultság |

**Számolási szabály.** Blokkszám = bájtcím egész osztása a blokkmérettel. A maradék az offset. A blokkszámot a halmazok számával osztva a maradék az index, az egész hányados a címke. Teljesen asszociatív tárnál az egyetlen halmaz kiválasztásához nulla indexbit kell.

**Számpélda (32 bites cím, 32 KiB gyorsítótár, 64 B-os blokk = 512 sor):**

A 32 KiB itt csak az adatkapacitás. A 32 768 / 64 = 512 sor mindegyikében 64 bájt van, ezért az eltolás 6 bites. Nyolcutas szervezésnél 512 / 8 = 64 halmaz marad, az index így szintén 6 bit. A címkére 32 − 6 − 6 = 20 bit jut. A 0x12345678 cím utolsó 12 bitje 0x678 = 1656. Ez 25 × 64 + 56, tehát a 25. indexű halmazban keressük a 0x12345 címkét, és az 56-os eltolású bájtot kérjük.

| Szervezés | Offset | Index | Tag | A 0x12345678 cím |
|---|---|---|---|---|
| direkt leképezésű (512 halmaz) | 6 bit | 9 bit | 17 bit | tag 0x2468, index 345, offset 56 |
| 8-utas halmazasszociatív (64 halmaz) | 6 bit | 6 bit | 20 bit | tag 0x12345, index 25, offset 56 |

**Ütközési példa.** Kezdetben üres, négysoros gyorsítótárba a 0, 4, 0, 4, 0, 4, 1, 5, 1 **blokkszámokat** kérjük. Direkt leképezésnél a 0 és a 4 egyaránt a 0. sorba kerül, így felváltva kiszorítják egymást. Kétutas tárban mindkettő elfér ugyanabban a halmazban. Ugyanez történik az 1 és az 5 párossal a másik halmazban.

| Szervezés | Eredmény (H = hiány, T = találat) | Találat |
|---|---|---|
| direkt (a 0 és a 4 ugyanarra a sorra képződik) | H H H H H H H H H | **0/9** |
| 2-utas halmazasszociatív, LRU | H H T T T T H H T | **5/9** |
| teljesen asszociatív, LRU | H H T T T T H H T | **5/9** |

### 6.4 Csere és írás

**Csere** (ha a halmaz tele van):

- **LRU** (a legrégebben használt): jó, de sok út esetén drága, ezért közelítéseket (pszeudo-LRU) használnak,
- **FIFO** esetén a legrégebben betöltött blokkot cseréljük le, akkor is, ha azóta többször olvastuk,
- **véletlen:** meglepően jó és olcsó.

**Írási stratégiák:**

| Stratégia | Működés | Előny | Hátrány |
|---|---|---|---|
| **Átíró** (*write-through*) | Az írást a gyorsítótár a következő szintre is továbbítja. | Egyszerűbb nyomon követni a módosításokat. | Több írási forgalom. Írási pufferrel a továbbítás késleltethető. |
| **Visszaíró** (*write-back*, *copy-back*) | A gyorsítótár módosítja a sort és beállítja a dirty bitet. A módosított adatot például kiszorításkor vagy kifejezett visszaíráskor adja tovább. | Több módosítás egyetlen visszaírással továbbítható. | A következő szint példánya átmenetileg elavulhat. |

**Írási hiánynál:**

- **írásra foglalás** (*write-allocate*): betölti a blokkot, és ott írja (jellemzően visszaíró cache-sel),
- **írás foglalás nélkül** (*no-write-allocate*): a következő szintnek továbbítja az írást, ezen a szinten nem foglal sort (jellemzően átíró cache-sel).

**A hiányok fajtái (a „3C”):**

- **kötelező** (*compulsory*): az első hivatkozás egy blokkra,
- **kapacitási** (*capacity*): a munkahalmaz nem fér el,
- **ütközési** (*conflict*): a leképezés miatt szorul ki egy blokk, pedig lenne hely.

### 6.5 Egyesített és osztott gyorsítótár, szintek, koherencia

- **Egyesített** (*unified*): utasítások és adatok egy gyorsítótárban.
  - Egyszerűbb, és a terhelés magától kiegyenlítődik.
- **Osztott** (*split*) gyorsítótárnál külön utasítástár (L1I) és adattár (L1D) van.
  - A csővezeték így egyszerre kérhet utasítást és adatot. Ez a Harvard-elv alkalmazása az adott szinten. Közös főmemóriával is működik. Több hozzáférési porttal egyesített tár is kiszolgálhat párhuzamos kéréseket.
  - Gyakori elrendezés az osztott L1 és az egyesített L2, L3. A szintek száma és megosztása processzorfüggő.
- **Példa többszintű gyorsítótárra**
  - **L1:** kicsi, nagyon gyors, magonként,
  - **L2:** nagyobb, magonként,
  - **L3:** nagy, a magok **közös** gyorsítótára.
  - Ha L1-ben nincs meg az adat, L2-ben keresi, ha ott sincs, L3-ban, végül a DRAM-ban.
- **Koherencia több magnál:**
  - például MESI esetén az író mag kizárólagos írási jogot szerez a blokkra, és a többi mag esetleges másolatai érvénytelenné válnak,
  - ezt protokoll végzi, például **MESI** (Modified, Exclusive, Shared, Invalid), a sín figyelésével vagy könyvtárral.
- **Programozási példa.** C-ben egy nagy kétdimenziós tömb sorfolytonos bejárásakor a belső ciklus egymás melletti elemeket ér el. Oszloponként haladva az egymást követő olvasások között egy teljes sor a távolság, így romolhat a térbeli lokalitás.

## 7. Kiegészítés – hibajelzés és hibajavítás a memóriában

A memória bitjei átbillenhetnek, például elektromos zavar vagy kozmikus sugárzás miatt. Ellenszerek:

- **Paritásbit:** egy extra bit, amely az 1-esek számát párosra (vagy páratlanra) egészíti ki.
  - Példa páros paritással: 0101100 → 01011001.
  - Minden páratlan számú bithibát jelez, a páros számúakat nem észleli. A hibás helyet nem azonosítja.
- **Hamming-távolság:** ennyi bitben tér el két kódszó.
  - *d* bithiba biztos **jelzéséhez** legalább d + 1 minimális távolság kell,
  - *d* bithiba biztos **javításához** legalább 2d + 1.
- **Hamming-kód:**
  - *m* adatbithez *r* ellenőrző bit kell, ahol m + r + 1 ≤ 2ʳ. Például 64 adatbithez 7, a kettős hiba jelzéséhez még egy, összesen 8;
  - a paritásbitek a **2 hatványainak** megfelelő pozíciókon vannak (1, 2, 4, 8…), és egymást átfedő bitcsoportokat ellenőriznek;
  - egyetlen bithibánál a hibát jelző paritásellenőrzésekhez tartozó pozíciók összege megadja a hibás bit helyét.
- **ECC memória** (szerverekben):
  - 64 adatbithez 8 ellenőrző bit (SECDED: egy hibát javít, kettőt jelez),
  - a DDR5 lapkán belüli hibajavítása az adott chipen belül működik. A modul és a vezérlő közötti adatút hibáit ez nem javítja.

## 8. Gyakori tévedések

Az örökölt anyagokban és az előadásban is vannak félreérthető megfogalmazások. A feleletben az alábbi különbségeket érdemes kiemelni.

- **Az SDRAM szinkron DRAM.** A „hibrid” megnevezés a 40. dián és a kapott PDF 3. oldalán félrevezető. A cella továbbra is kondenzátoros és frissítést igényel. A szinkron működés a memória interfészére vonatkozik.
- **Előtöltés és frissítés.** A bitvonalak olvasás előtti előkészítése SRAM-nál is előfordul. A cellák szivárgás miatti rendszeres frissítése a DRAM sajátossága.
- **DRAM-késleltetés.** A frissítés mellett az is számít, hogy ugyanabban a bankban a megfelelő sor van-e nyitva. Az 5.2. rész 4,48%-a egy feltételezett időzítésből számolt példa.
- **Frissítési gyakoriság.** A 38. dia 200–500/s értékét ne tanuld meg általános szabályként. Külön adat a teljes tár frissítési időablaka és az egymást követő parancsok közötti idő.
- **Fogyasztás.** Az SRAM frissítést nem igényel, de egy nagy sebességű gyorsítótár fogyasztása jelentős lehet. A cellaszám, az aktivitás és a gyártástechnológia is számít.
- **„Az SRAM-ot kis memóriaigényű feladatokra használják, mert nem érné meg DRAM-vezérlőt építeni.”** Ez egyes mikrovezérlőknél igaz. Az SRAM fő felhasználási területe azonban a **sebesség** miatt a **gyorsítótár**.
- **„Helyi adatelérés (temporal) és helyi elhelyezkedés (spatial).”** Magyarul **időbeli** és **térbeli lokalitás**: ugyanazt a címet hamarosan újra, illetve a szomszédos címeket hamarosan.
- **Tetszőleges hozzáférés.** A RAM adott című rekesze közvetlenül elérhető. Ez nem garantál minden kérésre azonos késleltetést.
- **Órajel és adatátviteli ráta.** DDR4-3200 esetén 1600 MHz-es I/O-órajel mellett a két órajelél miatt másodpercenként 3200 millió adatátvitel történik (3200 MT/s).
- **Hibajavítás.** Külön kezeld a lapkán belüli és a memóriacsatornán alkalmazott hibavédelmet.

## Szóbeli próba

1. Miért kell memóriahierarchia? Sorold fel a szinteket méret és sebesség szerint!
2. Milyen szempontok szerint osztályozhatók a memóriák? Mi a különbség a tetszőleges, a közvetlen és a soros hozzáférés között?
3. Mi a különbség a ROM, a PROM, az EPROM, az EEPROM és a flash között?
4. Hogyan tárol egy bitet az SRAM? Rajzold fel a 6T cella elvét! Miért nem kell frissíteni?
5. Hogyan tárol egy bitet a DRAM? Miért kell frissíteni, és milyen gyakran?
6. Mi a RAS, a CAS és az előtöltés? Miért lehet gyorsabb a nyitott sor újabb oszlopát olvasni, mint ugyanabban a bankban sort váltani?
7. Mi az SDRAM, és mit jelent a DDR? Számold ki egy DDR4-3200 csatorna sávszélességét!
8. Hasonlítsd össze az SRAM-ot és a DRAM-ot! Melyiket mire használják, és miért?
9. Mi a lokalitás elve? Miért tölt be a gyorsítótár egész blokkokat?
10. Írd fel az átlagos elérési idő képletét! Számold ki c = 1 ns, m = 60 ns és h = 95% esetén!
11. Mi a direkt leképezésű, a teljesen asszociatív és a halmazasszociatív gyorsítótár? Bontsd fel a címet tag, index és offset részre!
12. Mi a különbség az átíró és a visszaíró stratégia között? Mire jó a módosított bit?
13. Miért előnyös az osztott L1? Melyik két kérést tudja párhuzamosan kiszolgálni?
14. Mit jelez a paritásbit, és hogyan azonosítja az egyetlen hibás bit helyét a Hamming-kód?

## Források

- [Hivatalos NETCOMP-tételsor](../../README.md#netcomp) – `netcomp-2022-hu-221024020330.pdf`, NETCOMP-2022-13.
- Várady Géza, `02_szam_arch_memoriak.pdf`, 2–9. dia (tárak, címzés), 10–22. dia (hibavédelem), 23–29. dia (cache, átlagidő), 30–48. dia (modulok, SRAM, DRAM, ROM).
- `varadygeza-szamitogeparchitechturak1.pdf`, PDF 42–54. oldal, különösen a 48–49. oldal a gyorsítótárról és az 52–54. oldal a félvezető memóriákról.
- `vdocuments.site_andrew-s-tanenbaum-szamitogep-architekturak.pdf`, PDF 46–47. oldal (gyorsítótár) és 94–95. oldal (SRAM, DRAM, ROM).
- Örökölt kidolgozások – `13_2022.docx`, az SRAM, DRAM és a gyorsítótár működésének részei, valamint `13_NETCOMP-2022-13.pdf`, 1–4. oldal. A vitás megfogalmazásokat a 8. rész pontosítja.
- [Harvey Mudd College – SRAM, 6T SRAM Cell és SRAM Read](https://pages.hmc.edu/harris/class/e158/10/lect19.pdf#page=2) és [DRAM – töltésmegosztás és helyreállítás, 2. fejezet](https://ghose.cs.illinois.edu/papers/18micro_cal.pdf#page=3).
- [ISSI – 256 Mb DDR SDRAM, 1. oldal](https://www.issi.com/WW/pdf/43-46R83200B-16160B.pdf#page=1), a 8192 frissítési ciklus / 64 ms példa. [Kingston – DDR5 Memory Standard](https://media.kingston.com/kingston/articles/MKF_954-DDR5-Collateral_us.pdf#page=2), alcsatornák és ECC.
- [University of Toronto – Caches](https://www.eecg.toronto.edu/~steffan/teaching/permanent/ece243/cache_lecture/), címfelbontás, érvényességi bit, írás és csere.
