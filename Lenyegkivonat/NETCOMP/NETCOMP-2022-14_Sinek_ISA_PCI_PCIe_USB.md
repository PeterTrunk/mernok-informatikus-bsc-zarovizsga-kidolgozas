# NETCOMP-2022-14 – Sínek: ISA, EISA, PCI, PCIe, USB, időzítés, ütemezés (lényegkivonat)

> Ismertesse a sínek feladatát, (ISA, eISA, PCI, PCIe, USB); szinkron és aszinkron sínek jellemzői; sínütemezések típusai.

## 1. A sínek feladata

A **sín** a számítógép részegységei (CPU, memória, I/O-vezérlők) közötti kommunikációt szolgálja közös vezetékeken. A működést a **sínprotokoll** rögzíti (jelszintek, időzítés, csatlakozók, műveletek), ezért különböző gyártók eszközei együttműködhetnek.

- **Vonalcsoportok:** **címvonalak** (*n* vonal → 2ⁿ cím), **adatvonalak** (szélesség), **vezérlővonalak** (olvasás/írás, órajel, megszakítás, sínkérés/-engedély, reset). Multiplexelt sínen (PCI) a cím és az adat ugyanazokon a vonalakon megy egymás után.
- **Mester** (kezdeményez, pl. CPU, DMA-vezérlő) és **szolga** (válaszol, pl. memória); egy eszköz lehet hol mester, hol szolga.
- **Sávszélesség:** $B = \frac{w}{8} \cdot f \cdot n$ (szélesség, órajel, átvitel/ciklus). A széles, gyors párhuzamos sínt az **elcsúszás** (skew) és az áthallás korlátozza → soros, pont–pont kapcsolatok (PCIe, USB).
- Hierarchia: belső sínek, rendszersín, memóriasín, I/O-sínek; régen északi és déli híd.

## 2. Síntípusok

| Sín | Jellemzők |
|---|---|
| **ISA** | IBM PC/AT, 16 bit adat, 24 bit cím, 8,33 MHz, párhuzamos, közös; ~8,33 MB/s; a 8 bites kártyákat is fogadja. |
| **EISA** | Extended ISA (1988): 32 bites, ISA-kompatibilis, sínmester-kártyák, sorozatátvitel; ~33 MB/s. |
| **PCI** | Intel, 1990-es évek: **szinkron**, 32/64 bit, 33/66 MHz, **multiplexelt** cím/adat; 133 MB/s (32 bit, 33 MHz) – 533 MB/s; burst átvitel; **centralizált ütemezés** (eszközönként REQ#/GNT#); plug-and-play konfigurációs tér. (Grafikához: AGP.) |
| **PCIe** | **Soros, pont–pont, csomagkapcsolt**; sáv = két egyirányú differenciális érpár (teljes duplex), x1–x16 összekötés; kapcsolókkal fa; rétegek: tranzakciós, kapcsolati (sorszám, CRC, újraküldés), fizikai (8b/10b, 128b/130b). PCIe 3.0 x1 ≈ 985 MB/s, x16 ≈ 15,8 GB/s irányonként. |
| **USB** | Univerzális soros sín külső eszközökhöz: **fa topológia** (gyökérelosztó, hubok), legfeljebb 127 eszköz, **a gazdagép vezérel** (lekérdez), menet közbeni csatlakoztatás, tápellátás a kábelen; átviteltípusok: vezérlő, izokron, tömeges, megszakításos; NRZI kódolás bitbeszúrással. Sebesség: 1,5 / 12 Mbit/s (1.x), 480 Mbit/s (2.0), 5–20 Gbit/s (3.x), 40–80 Gbit/s (USB4). |

```mermaid
flowchart TB
    CPU["CPU"] --- RC["PCIe gyökérkomplexum"]
    RC == "x16" ==> GPU["Grafikus kártya"]
    RC == "x4" ==> NVME["NVMe SSD"]
    RC == "x4" ==> SW["PCIe-kapcsoló"]
    SW == "x1" ==> NIC["Hálózati kártya"]
    SW == "x1" ==> USBC["USB-vezérlő"]
```

## 3. Szinkron és aszinkron sínek

**Szinkron sín:** a felek **közös órajelhez** igazodnak, a jelek az órajel kijelölt élein érvényesek; egy művelet egész számú ciklus (szükség esetén WAIT-tel hosszabbítva). Pl. 100 MHz, 15 ns-os memória: cím (T1) + várakozás (T2) + adat (T3) = 3 ciklus.

- Előny: egyszerű, olcsó, kiszámítható → elterjedtebb (PCI, DDR-memóriasín).
- Hátrány: csak egész ciklusok; a leglassabb eszközhöz kell igazodni; a gyorsabb technológia nem mindig hasznosul.

**Aszinkron sín:** nincs közös órajel, minden eseményt egy előző esemény vált ki – **teljes kézfogás** (MSYN, SSYN):

```mermaid
sequenceDiagram
    participant M as Mester
    participant S as Szolga
    Note over M: cím, MREQ, RD a sínen
    M->>S: 1. MSYN beállítása
    S->>M: 2. SSYN beállítása (adat kész)
    M->>S: 3. MSYN negálása
    S->>M: 4. SSYN negálása
```

- Előny: minden eszközpár a saját sebességével dolgozik.
- Hátrány: bonyolultabb vezérlés, négy jelváltás.

| | Szinkron | Aszinkron |
|---|---|---|
| Időzítés | közös órajel | kézfogás |
| Művelet hossza | ciklusidő egész többszöröse | a felek válaszidejétől függ |
| Vegyes sebesség | WAIT-tel | természetes |
| Bonyolultság | egyszerűbb | bonyolultabb |

## 4. Sínütemezések típusai

Ha többen akarnak egyszerre mesterek lenni, el kell dönteni, ki kapja a sínt (**sínütemezés**).

**Centralizált** (egy ütemező dönt):

- **Egyszintű láncolt** (daisy chain): közös (huzalozott VAGY) kérésvonal; az ütemező engedélye eszközről eszközre halad, az első kérő elnyeli → a **fizikai sorrend** a prioritás; a lánc végén lévők éhezhetnek.
- **Többszintű láncolt:** prioritási szintenként külön kérés/engedély vonalpár; a legmagasabb kérő szint nyer, azon belül a lánc.
- **Párhuzamos (független) kérés/engedély:** eszközönként saját vonalpár (PCI: REQ#/GNT#); rögzített prioritás vagy körbeforgó kiosztás.

**Decentralizált** (az eszközök maguk döntenek):

- **Prioritásvonalakkal:** minden eszköz látja az összes kérésvonalat, és csak akkor lesz mester, ha nincs nála magasabb prioritású kérő (pl. SCSI).
- **Háromvezetékes lánc:** kérésvonal, foglalt (busy) vonal, ütemezési lánc (IN/OUT); a lánc elejéhez legközelebbi kérő nyer, központi ütemező nélkül.

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [NETCOMP-2022-14 – Sínek: feladat, ISA, EISA, PCI, PCIe, USB, időzítés és ütemezés](../../NETCOMP/NETCOMP-14/NETCOMP-2022-14_Sinek_ISA_PCI_PCIe_USB.md)

- Vonalcsoportok táblázata, sínhierarchia ábrája hidakkal; mester–szolga példatáblázat, sínmeghajtó, sínvevő, adóvevő, háromállapotú kimenet, huzalozott VAGY.
- Sávszélesség-képlet és a párhuzamos sínek korlátai részletesen.
- Szinkron olvasás ciklusonkénti táblázata, a technológiai fejlődés hasznosulásának példája; aszinkron sín előnyei, PCI mint szinkron sín készjelekkel; összevető táblázat.
- Sínütemezés osztályozási ábrája, láncolt ütemezés ábrája, körbeforgó példa, háromvezetékes lánc működése lépésenként.
- Síntörténeti összehasonlító táblázat; PC-sín, ISA és EISA számításai; a PCI szükségessége (videó-sávszélesség számpéldája), PCI-olvasás menete (DEVSEL#, IRDY#, TRDY#), Latency Timer.
- PCIe: három alapvető különbség, rétegek táblázata, csomagkép, generációs sebességtáblázat, x16 számítás.
- USB: tervezési célok, fa ábrája, csatlakoztatás lépései, végpont és cső, keretek (SOF, IN–DATA–ACK), átviteltípusok, NRZI és bitbeszúrás példája, változatok táblázata; gyakori tévedések; szóbeli próba.
