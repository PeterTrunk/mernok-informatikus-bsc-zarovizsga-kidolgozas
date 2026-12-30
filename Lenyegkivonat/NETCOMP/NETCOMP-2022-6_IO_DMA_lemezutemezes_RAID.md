# NETCOMP-2022-6 – I/O módszerei, DMA, lemezfej-ütemezés, RAID (lényegkivonat)

> Ismertesse az Input/Output lehetséges módszereit az operációs rendszerekben és részletesen mutassa be a DMA működését. Ismertesse a merev lemezekről való olvasás problémáit, a fej pozicionálási stratégiáit. Ismertesse a RAID technikákat és hasonlítsa össze őket.

## 1. Az I/O lehetséges módszerei

Az OS parancsokat ad az eszközöknek, kezeli a megszakításokat és hibákat, és egységes, eszközfüggetlen felületet ad (`read()`). Az eszköz **vezérlőjének** regiszterei vannak (parancs-, állapot-, adatregiszter), ezeket a CPU **külön I/O-címtéren** (port, `IN`/`OUT`) vagy **memórialeképezéssel** (MMIO, közönséges load/store) éri el.

| Módszer | Ki mozgatja az adatot? | Honnan tudja a CPU, hogy kész? | CPU-terhelés |
|---|---|---|---|
| **Programozott I/O** (polling) | CPU, szavanként | Folyamatosan olvassa az állapotbitet (tevékeny várakozás) | legnagyobb |
| **Megszakításvezérelt I/O** | CPU, szavanként | Az eszköz **megszakítást** kér; közben más folyamat fut | közepes (sok megszakítás) |
| **DMA** | DMA-vezérlő | Egy megszakítás a **blokk végén** | kicsi |
| **I/O-csatorna / I/O-processzor** | Önálló processzor | Megszakítás egy parancssorozat végén | legkisebb |

A folyamat felől a hívás lehet **blokkoló**, **nem blokkoló** vagy **aszinkron**. Az I/O-szoftver rétegei: felhasználói szoftver → eszközfüggetlen OS-réteg (pufferelés, cache, hibajelzés) → eszközmeghajtó → megszakításkezelő → hardver.

## 2. A DMA működése

A **DMA** (Direct Memory Access) esetén a periféria és a memória között egy külön **DMA-vezérlő** mozgatja az adatot a rendszersínen; a CPU csak az elején beprogramozza, a végén egy megszakítást kap.

**Regiszterei:** memóriacím (átvitelenként nő), számláló (átvitelenként csökken), vezérlő (irány, egység, mód, csatorna), állapot.

**Egy lemezblokk beolvasása:**

1. A CPU beállítja a DMA-vezérlőt (cím, számláló, irány), és utasítja a lemezvezérlőt, hogy olvassa a blokkot a pufferébe (ECC-ellenőrzés). A CPU közben mást futtat.
2. A DMA-vezérlő megszerzi a sínt (DREQ → HOLD → HLDA), és átvitelt kér a lemezvezérlőtől (DACK + cím).
3. A lemezvezérlő egy szót a memóriába ír.
4. Nyugta; a DMA-vezérlő növeli a címet, csökkenti a számlálót.
5. A 2–4. lépés ismétlődik, amíg a számláló 0 nem lesz.
6. A DMA-vezérlő **megszakítást** kér: az adat már a memóriában van.

```mermaid
sequenceDiagram
    participant CPU
    participant DMA as DMA-vezérlő
    participant LV as Lemezvezérlő
    participant MEM as Memória
    CPU->>DMA: 1. cím, számláló, irány
    CPU->>LV: parancs: blokk a pufferbe
    Note over CPU: közben más folyamat fut
    LV->>DMA: DREQ: kész az adat
    DMA->>CPU: HOLD: sínkérés
    CPU-->>DMA: HLDA: sín átadva
    loop amíg a számláló > 0
        DMA->>LV: 2. DACK + cím a sínen
        LV->>MEM: 3. egy szó
        LV-->>DMA: 4. nyugta
    end
    DMA->>CPU: megszakítás: kész
```

**Átviteli módok:** **cikluslopás** (szavanként veszi el a sínt), **blokkos / burst** (az egész blokkot egyben, a CPU addig nem fér a sínhez), **átlátszó** (csak amikor a CPU nem használja a sínt).
**Előny:** a CPU tehermentesül, párhuzamos I/O és számítás. **Buktatók:** versengés a sínért, cache-koherencia, fizikai/DMA-cím kell, biztonság (IOMMU). Ma a PCIe-eszközök maguk sínmesterek (bus mastering, scatter-gather).

## 3. A merevlemez olvasásának problémái

Felépítés: tányérok közös tengelyen, felületenként fej, közös kar; sáv → szektor (512 B / 4 KiB), azonos sugarú sávok = cilinder; címzés ma LBA.

$$T_{\text{kérés}} = T_{\text{várakozás}} + T_{\text{keresés}} + T_{\text{forgás}} + T_{\text{átvitel}}, \qquad T_{\text{forgás}} \approx \frac{1}{2r}$$

- **Keresési idő** (fej a cilinderre): átl. 3–10 ms – **domináns**.
- **Forgási késleltetés:** átl. fél fordulat (7200 rpm → 4,2 ms).
- **Átvitel:** µs-ok.

Egy véletlen 4 KiB-os blokk ≈ 13 ms (≈ 76 IOPS), míg a soros olvasás közel 500-szor gyorsabb → a **mechanikus pozicionálás** a fő probléma, ezért számít a kérések sorrendje. További gondok: rejtett geometria (a lemez maga is átrendez: NCQ), hibás szektorok, keresési hiba. SSD-n nincs fej és forgás.

## 4. Fejpozicionálási (lemezütemezési) stratégiák

| Algoritmus | Működés | Tulajdonság |
|---|---|---|
| **FCFS** | Érkezési sorrendben. | Méltányos, de sok fejmozgás. |
| **SSTF** | Mindig a legközelebbi kérés. | Kevés mozgás, de a szélső kérések **kiéhezhetnek**. |
| **SCAN** (lift) | A fej az egyik széltől a másikig halad, útközben kiszolgál, a lemez szélén fordul. | Nincs éheztetés; a közép kedvezményezett. |
| **C-SCAN** | Csak egy irányban szolgál ki, a végén visszaugrik az elejére. | Egyenletesebb várakozás. |
| **LOOK / C-LOOK** | Mint a SCAN / C-SCAN, de csak az utolsó kérésig megy. | Gyakorlati változat. |

**Példa:** 200 cilinder, fej az 53.-on, sor: 98, 183, 37, 122, 14, 124, 65, 67.

| Algoritmus | Sorrend | Összes fejmozgás |
|---|---|---|
| FCFS | 98, 183, 37, 122, 14, 124, 65, 67 | 640 |
| SSTF | 65, 67, 37, 14, 98, 122, 124, 183 | 236 |
| SCAN (lefelé) | 37, 14, (0), 65, 67, 98, 122, 124, 183 | 236 |
| LOOK (lefelé) | 37, 14, 65, 67, 98, 122, 124, 183 | 208 |
| C-SCAN (felfelé) | 65 … 183, (199 → 0), 14, 37 | 382 |
| C-LOOK (felfelé) | 65 … 183, (→ 14), 37 | 322 |

## 5. RAID technikák és összehasonlításuk

A **RAID** több fizikai lemezből egy logikai lemezt épít: nagy kapacitás, **hibatűrés** (redundancia), **sebesség** (párhuzamosság). Építőkövek: **csíkozás**, **tükrözés**, **paritás** (XOR):

$$P = D_1 \oplus D_2 \oplus D_3 \quad\Rightarrow\quad D_2 = D_1 \oplus D_3 \oplus P$$

Példa: D1 = 1011, D2 = 0110, D3 = 1100 → P = 0001; D2 kiesése után 1011 ⊕ 1100 ⊕ 0001 = 0110.

| Szint | Elv | Min. lemez | Kapacitás | Hibatűrés | Jellemző |
|---|---|---|---|---|---|
| **0** | Csíkozás, redundancia nélkül | 2 | n·C | 0 | Gyors, de egy hiba = minden adat elvész |
| **1** | Tükrözés | 2 | C | n − 1 | Gyors olvasás, drága |
| **2** | Bitszintű csíkozás + Hamming-kód | – | – | 1 | Elavult |
| **3** | Bájtszintű csíkozás + paritáslemez | 3 | (n−1)·C | 1 | Egyszerre egy kérés |
| **4** | Blokkszintű csíkozás + paritáslemez | 3 | (n−1)·C | 1 | A paritáslemez szűk keresztmetszet íráskor |
| **5** | Blokkszintű csíkozás, **elosztott paritás** | 3 | (n−1)·C | 1 | Egyenletes terhelés; kis írás = 4 I/O |
| **6** | Kettős elosztott paritás (P, Q) | 4 | (n−2)·C | 2 | Nagy lemezekhez; kis írás = 6 I/O |
| **10** | Tükörpárok csíkozva | 4 | n·C/2 | 1 biztosan (párokként több) | Gyors, megbízható, drága |

A RAID 10 jobb a RAID 01-nél (második hiba túlélése 2/3 vs. 1/3). **A RAID nem mentés:** törlés, vírus, fájlrendszer-hiba ellen nem véd.

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [NETCOMP-2022-6 – Az I/O módszerei, a DMA, a lemezfej-ütemezés és a RAID](../../NETCOMP/NETCOMP-06/NETCOMP-2022-6_IO_DMA_lemezutemezes_RAID.md)

- Eszköztípusok (blokkos, karakteres), vezérlők; port- és memórialeképezésű I/O összevetése, x86 hibrid.
- Programozott és megszakításos I/O folyamatábrán, pontos megszakítás; I/O-processzor; blokkoló/nem blokkoló/aszinkron hívás; az I/O-szoftver rétegei ábrával, pufferelési stratégiák.
- DMA: regisztertáblázat, ábra, DMA nélküli összevetés, busz-arbitráció jelei, miért kell puffer, egy- és kétciklusú DMA, harmadik feles és saját DMA, buktatók részletesen.
- Merevlemez felépítése (ER-ábra, ZBR, CHS/LBA korlátok), kiszolgálási idő ábrája és számpéldája, fordulatszám-táblázat, szektor-fésülés, NCQ, hibakezelési táblázat, SSD.
- N-lépéses SCAN, FSCAN, deadline; döntési folyamatábra; fejútgrafikonok; Tanenbaum-példa; összehasonlító táblázat; egyéb gyorsítási módszerek.
- RAID történet, hot spare, újraépítés, szoftveres és hardveres RAID; szintek elrendezési táblázatai, RAID 0 meghibásodási valószínűsége, RAID 5 read-modify-write ábrával és számpéldával, write hole, RAID 10 vs. 01 ábrával, RAID 50/60/7; teljes összehasonlítás 4 × 4 TB-tal, „háromszög”, választási folyamatábra.
- Gyakori tévedések, szóbeli próba.
