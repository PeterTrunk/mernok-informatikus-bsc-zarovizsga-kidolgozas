# NETCOMP-2022-13 – Memóriatípusok, SRAM, DRAM, gyorsítótár (lényegkivonat)

> Ismertesse a különböző memóriatípusok jellemzőit, az SRAM-ok és DRAM-ok működési elvét, tipikus felhasználásukat. Milyen elven működnek a gyorsítótárak?

## 1. Memóriatípusok és jellemzőik

**Memóriahierarchia:** regiszterek → L1/L2/L3 gyorsítótár (SRAM) → főmemória (DRAM) → háttértár (SSD, merevlemez) → archív tár. Lefelé nő a kapacitás és az elérési idő, csökken a bitenkénti ár.

| Szempont | Fajták |
|---|---|
| Hely | elsődleges (regiszter, cache, főmemória), másodlagos (lemez, SSD), harmadlagos (szalag) |
| Adatmegőrzés | **felejtő** (SRAM, DRAM) vagy **nem felejtő** (ROM, flash, lemez) |
| Írhatóság | csak olvasható, egyszer írható, többször írható |
| Hozzáférés | tetszőleges (RAM), közvetlen (lemez), soros (szalag) |
| Fizikai elv | félvezető, mágneses, optikai |

Jellemző paraméterek: kapacitás, elérési idő, ciklusidő, sávszélesség, ár, fogyasztás, élettartam.

**Nem felejtő félvezető memóriák:**

| Típus | Írás / törlés | Felhasználás |
|---|---|---|
| **ROM** | gyártáskor, nem törölhető | firmware nagy szériában |
| **PROM** | egyszer programozható | kis szériák |
| **EPROM** | programozó; UV-fénnyel törölhető | fejlesztés, régi BIOS |
| **EEPROM** | elektromosan, bájtonként | beállítások |
| **Flash** | elektromosan, lap / blokk szerint; korlátozott ciklusszám | SSD, pendrive, firmware |

## 2. SRAM – statikus RAM

**Működési elv:** egy bitet egy **bistabil billenőkör (flip-flop)** tárol – két, egymásra visszacsatolt **inverter** –, amely táp mellett magától megtartja az állapotát. A **6 tranzisztoros** cellában 4 tranzisztor alkotja az invertereket, 2 hozzáférési tranzisztort a **szóvonal** nyit a **bitvonalpárhoz**. Olvasáskor az érzékelő erősítő a két bitvonal különbségéből dönt; az olvasás nem romboló. Íráskor az íróáramkör a bitvonalpárra hajtja az új értéket.

```mermaid
flowchart LR
    BL["Bitvonal BL"] --- T1["hozzáférési tranzisztor"]
    T1 --- Q["Inverter 1: Q"]
    Q --> NQ["Inverter 2: Q̄"]
    NQ --> Q
    NQ --- T2["hozzáférési tranzisztor"]
    T2 --- BLN["Bitvonal BL̄"]
    WL["Szóvonal"] -. "kinyitja" .-> T1
    WL -. "kinyitja" .-> T2
```

**Jellemzők:** gyors (~1 ns), **nem kell frissíteni**, de bitenként 6 tranzisztor → kis sűrűség, drága.
**Felhasználás:** **gyorsítótárak** (L1–L3), regisztertárak, TLB, mikrovezérlők belső RAM-ja.

## 3. DRAM – dinamikus RAM

**Működési elv:** egy bitet **egy tranzisztor és egy kondenzátor** tárol (töltés = 1 / nincs töltés = 0). A szóvonal nyitja a tranzisztort, amely a kondenzátort a bitvonalhoz köti.

- **Olvasás:** a töltés megoszlik az előtöltött bitvonallal → kis feszültségváltozás, amelyet az érzékelő erősítő felerősít. Az olvasás **romboló**, ezért a sort vissza kell írni.
- **Frissítés:** a kondenzátor töltése szivárog → a cellákat rendszeresen (pl. 64 ms-onként) frissíteni kell.
- **Szervezés:** mátrix; **sorcím (RAS)** → a teljes sor a sorpufferbe kerül → **oszlopcím (CAS)** → a kért bit; a nyitott sorból gyorsabb a további olvasás, sorváltáskor előtöltés kell.
- Típusok: **SDRAM** (órajelhez szinkronizált), **DDR** (az órajel mindkét élén visz adatot), DDR2–DDR5 (nagyobb sebesség, kisebb feszültség). Pl. DDR4-3200: 3200 MT/s × 8 bájt = 25,6 GB/s.

**Jellemzők:** nagy sűrűség, olcsó, de lassabb (néhány tíz ns) és frissítés kell.
**Felhasználás:** **főmemória**, videomemória (GDDR, HBM), háttértár-vezérlők puffere.

| | SRAM | DRAM |
|---|---|---|
| Tárolóelem | flip-flop | kondenzátor |
| Tranzisztor/bit | 6 | 1 (+ kondenzátor) |
| Frissítés | nem kell | kell |
| Olvasás | nem romboló | romboló, visszaírás |
| Sebesség | gyors | lassabb |
| Sűrűség, ár | kicsi, drága | nagy, olcsó |
| Felhasználás | gyorsítótár | főmemória |

## 4. A gyorsítótár működési elve

A CPU sokkal gyorsabb a DRAM-nál (3 GHz-en 60 ns = 180 ciklus). Ezért a CPU és a főmemória közé egy **kicsi, gyors (SRAM) tár** kerül, amely a főmemória **éppen használt részeinek másolatát** tárolja.

**A lokalitás elve miatt működik:**

- **időbeli lokalitás:** amit most használt a program, hamarosan újra használja;
- **térbeli lokalitás:** a szomszédos címeket is hamarosan használja → a cache **egész blokkokat** (cache line, ~64 B) tölt be.

**Találat / hiány:** ha az adat bent van, találat; különben a blokkot a következő szintről kell betölteni.

$$t_{\mathrm{avg}} = c + (1-h)\,m$$

Pl. *c* = 1 ns, *m* = 60 ns: *h* = 95% → 4 ns; *h* = 99% → 1,6 ns.

**Leképezés** (a cím = tag | index | offset):

| Leképezés | Hova kerülhet a blokk? | Jellemző |
|---|---|---|
| **Direkt** | pontosan egy sorba (blokkszám mod sorok száma) | egyszerű, gyors; ütközési hiányok |
| **Teljesen asszociatív** | bármelyik sorba | nincs ütközés, drága keresés |
| **Halmazasszociatív** (*n*-utas) | egy halmaz *n* sorának bármelyikébe | jó kompromisszum |

**Csere:** LRU (vagy közelítése), FIFO, véletlen. **Írás:** **átíró** (write-through: a következő szintre is ír) vagy **visszaíró** (write-back: dirty bit, kiszorításkor ír vissza); írási hiánynál write-allocate vagy no-write-allocate. **Hiányfajták:** kötelező, kapacitási, ütközési.

**Szervezés:** osztott L1 (utasítás + adat, Harvard-elv), egyesített L2/L3; magonkénti L1/L2, közös L3; több magnál **koherencia** (MESI).

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [NETCOMP-2022-13 – Memóriatípusok, SRAM, DRAM és a gyorsítótár](../../NETCOMP/NETCOMP-13/NETCOMP-2022-13_Memoriatipusok_SRAM_DRAM_gyorsitotar.md)

- Hierarchiaábra nagyságrendekkel; osztályozási táblázat részletesen; rekesz, szó, bájtsorrend (big/little endian).
- Flash működése (lebegő kapu, kopáskiegyenlítés).
- SRAM olvasása és írása részletesen, RS-tároló, előnyök és hátrányok táblázata.
- DRAM töltésmegosztás és helyreállítás, multiplexelt címzés (4 M × 1 bites példa) ábrán, sortalálat és sorütközés, frissítési költség számpéldája; FPM, EDO, SDRAM, RDRAM, DDR1–5; sávszélesség DDR5-tel; SIMM, DIMM, SO-DIMM, ECC-modul.
- Tömbös és kétszintű átlagidő-példa, cache-kereső folyamatábra, címfelbontási számpélda (0x12345678), ütközési példa (direkt vs. 2-utas vs. teljesen asszociatív).
- Csere, írási stratégiák és hiányfajták táblázatai; egyesített/osztott cache, koherencia, tömbbejárás.
- Hibajelzés és -javítás: paritás, Hamming-távolság, Hamming-kód, ECC; gyakori tévedések; szóbeli próba.
