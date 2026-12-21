# NETCOMP-2022-14 – Sínek: feladat, ISA, EISA, PCI, PCIe, USB, időzítés és ütemezés

> Ismertesse a sínek feladatát, (ISA, eISA, PCI, PCIe, USB); szinkron és aszinkron sínek jellemzői; sínütemezések típusai.

**A felelet váza:**

1. a sín feladata, vonalcsoportjai, a mester és a szolga, a sínmeghajtók, a szélesség és a sávszélesség;
2. **szinkron** és **aszinkron** sín, időzítési példa, teljes kézfogás;
3. **sínütemezés:**
   - centralizált: láncolt egy- és többszintű, párhuzamos kérés/engedély,
   - decentralizált: prioritásvonalak, háromvezetékes lánc;
4. a PC-sínek fejlődése: **ISA → EISA → PCI (→ AGP) → PCIe**, valamint az **USB**;
5. összehasonlítás.

## 1. A sín feladata és felépítése

A **sín** (*bus*) **jelvezetékek közös csoportja**, amely a számítógép részegységeit (CPU, memória, I/O-vezérlők) köti össze, és amelyen **címek, adatok és vezérlőjelek** haladnak.

- A pont–pont összeköttetéssel szemben a sín **több eszközt** köt össze ugyanazon a vezetékrendszeren. Ez olcsó és bővíthető, de **egyszerre csak egy** eszköz adhat rajta.
- A sín működését egy **sínprotokoll** rögzíti: elektromos jelszintek, időzítés, csatlakozók, a műveletek menete. Ennek köszönhető, hogy különböző gyártók kártyái együtt tudnak működni.

**Vonalcsoportok:**

| Vonalcsoport | Mire? | Megjegyzés |
|---|---|---|
| **Címvonalak** | melyik memóriarekeszt vagy I/O-portot érjük el | *n* címvonallal 2ⁿ rekesz címezhető |
| **Adatvonalak** | az átvitt adat | a szélesség határozza meg, hány bit megy egyszerre |
| **Vezérlővonalak** | olvasás, írás, memória vagy I/O, órajel, megszakításkérés, sínkérés és -engedély, reset, tápellátás | |

Egyes sínek a cím- és adatvonalakat **multiplexelik**: ugyanazokon a vezetékeken előbb a cím, aztán az adat megy (például a PCI). Ez kevesebb vezeték, de lassabb átvitel.

**Sínhierarchia:**

- **Belső** (lapkán belüli) sínek: a CPU belsejében, például a Mic-1 B- és C-sínje (NETCOMP-12).
- **Rendszersín** (*front-side bus*): CPU–lapkakészlet. **Memóriasín:** a memóriavezérlő és a DRAM között.
- **I/O-sínek:** ISA, PCI, PCIe, USB, SATA.
- Régebben egyetlen közös sínen volt minden. Utána **hidak** kötötték össze a gyors (CPU–memória) és a lassú (I/O) síneket:
  - **északi híd:** CPU, memória, grafika,
  - **déli híd:** PCI, ISA, USB, lemezek.
- Ma a memóriavezérlő és a PCIe-gyökér a CPU-ban van, és a perifériák pont–pont kapcsolatokon csatlakoznak.

```mermaid
flowchart TB
    CPU["CPU"] --- SYS["Rendszersín /<br/>északi híd"]
    SYS --- MEM["Memória"]
    SYS --- AGP["Grafika<br/>(AGP, később PCIe x16)"]
    SYS --- PCIB["PCI-sín"]
    PCIB --- LAN["Hálózati kártya"]
    PCIB --- SCSI["Lemezvezérlő"]
    PCIB --- SB["Déli híd /<br/>ISA-híd"]
    SB --- ISA["ISA-sín<br/>(régi kártyák)"]
    SB --- USB["USB gyökérelosztó"]
```

*Egy 1990-es–2000-es évekbeli PC sínrendszere hidakkal. A PCIe ezt a felépítést pont–pont kapcsolatokra cserélte (lásd 5.4).*

### 1.1 Mester és szolga, sínmeghajtók

- Az **aktív**, átvitelt kezdeményező eszköz a **mester** (*master*, a PCI-ben *initiator*). A **passzív**, kérésre válaszoló eszköz a **szolga** (*slave*, a PCI-ben *target*).
- Egy eszköz lehet hol mester, hol szolga. A lemezvezérlő **szolga**, amikor a CPU utasítja, és **mester**, amikor DMA-val a memóriába írja a beolvasott adatot.
- **A memória soha nem mester.**

| Mester | Szolga | Példa |
|---|---|---|
| CPU | memória | utasítás és adat beolvasása |
| CPU | I/O-eszköz | adatátvitel kezdeményezése |
| CPU | koprocesszor | lebegőpontos utasítás átadása |
| I/O-eszköz | memória | DMA |
| koprocesszor | CPU | a koprocesszor operandusokat kér a CPU-tól |

- Az eszközök jelei gyakran túl gyengék egy hosszú, sok eszközzel terhelt sínhez.
  - A mester egy **sínmeghajtón** (*bus driver*, digitális erősítő) át kapcsolódik, a szolga egy **sínvevőn** (*bus receiver*) át.
  - Ha egy eszköz mindkét szerepet betölti, egy **sínadóvevőt** (*bus transceiver*) használ.
  - Ezek **háromállapotú** (*tri-state*) kimenetek: ha az eszköz nem ad, „lekapcsolódik” a vonalról (nagy impedancia). Más vonalakon **nyitott kollektoros** kimenet van, ahol több eszköz egyidejű jele **huzalozott VAGY** kapcsolatot ad.

### 1.2 Szélesség és sávszélesség

$$\text{sávszélesség} = \text{adatszélesség (bájt)} \times \text{órajel} \times \text{átvitel/ciklus}$$

- A **szélesebb** sín több adatot visz egyszerre, de több vezeték, nagyobb csatlakozó, több hely és **drágább**.
- A **gyorsabb** órajel előbb-utóbb ütközik az **elcsúszással** (*bus skew*): a párhuzamos vezetékeken a jelek nem pontosan egyszerre érnek célba. Fellép az **áthallás** és a kapacitív hatás is.
- Ezért tértek át a nagy sebességű rendszerek a **keskeny, soros, pont–pont** kapcsolatokra (PCIe, USB, SATA).

## 2. Sínek időzítése: szinkron és aszinkron

### 2.1 Szinkron sín

- Egy vonalán egy **kristályoszcillátor** négyszögjele (órajele) halad, régen jellemzően 5–100 MHz.
- **Minden síntevékenység** ennek a **sínciklusnak** az **egész számú többszöröséig** tart.
- Egy 100 MHz-es sín ciklusideje 10 ns.

**Olvasási példa (Tanenbaum).** 100 MHz-es sín, a memória elérési ideje 15 ns. Az olvasás 3 sínciklus (T1–T3):

| Ciklus | Történés |
|---|---|
| T1 | A mester a **címet** a címvonalakra teszi. Amikor stabil, beállítja a **MREQ** (memóriaművelet) és az **RD** (olvasás) jelet. |
| T2 | A memória dekódolja a címet, és keresi az adatot. Ha nem készül el időben, a **WAIT** jellel **várakozási ciklusokat** kér. |
| T3 | A memória az adatvonalakra teszi az adatot. A mester a ciklus egy rögzített pontján **beolvassa**, majd negálja a MREQ és az RD jelet. |

- **Előnye:** egyszerű tervezni és megépíteni, kevés vezérlőjel kell, nincs visszajelzés.
- **Hátrányai:**
  - A műveletek **csak egész ciklusokig** tarthatnak. Egy 3,1 ciklusnyi munka 4 ciklust foglal.
  - A sín sebességét a **leglassabb** eszközhöz kell igazítani, a gyors eszközök nem használhatják ki a képességeiket.
  - A **technológiai fejlődés** nehezen hasznosítható. Ha később 8 ns-os memória jön a 15 ns-os helyett, az megszabadíthat a várakozási ciklusoktól. A 4 ns-os memória viszont már **semmit nem gyorsít**, mert a protokoll szerint az olvasás legalább 2 ciklus.
- **Példák:** PCI (33/66 MHz), a régi rendszersínek, a mai DDR-memóriasín.

### 2.2 Aszinkron sín

- **Nincs közös órajel.** A sínciklus hossza **tetszőleges** lehet, és **eszközpáronként eltérhet**.
- **Minden eseményt egy megelőző esemény vált ki**, nem az órajel.
- A legismertebb megvalósítás a **teljes kézfogás** (*full handshake*), két jellel:
  - **MSYN** (*master synchronization*): a mester jelzi, hogy készen van,
  - **SSYN** (*slave synchronization*): a szolga jelzi, hogy elvégezte.

```mermaid
sequenceDiagram
    participant M as Mester
    participant S as Szolga
    Note over M: cím, MREQ, RD a sínen
    M->>S: 1. MSYN beállítása
    Note over S: elvégzi a munkát<br/>(adat a sínre)
    S->>M: 2. SSYN beállítása
    Note over M: beolvassa az adatot
    M->>S: 3. MSYN negálása
    S->>M: 4. SSYN negálása
    Note over M,S: kész, jöhet a következő átvitel
```

- **Előnyei:**
  - **független az időzítéstől:** a gyors és a lassú eszközpár **ugyanazon a sínen** a saját sebességével dolgozik,
  - a **technológiai fejlődés** azonnal kihasználható (gyorsabb memória, gyorsabb kézfogás).
- **Hátránya:**
  - bonyolultabb, több vezérlőjel és visszacsatolás kell,
  - minden átvitel négy jelváltás, ami extra késleltetés.
- Ezért **a legtöbb sín szinkron**, az aszinkron jelleget pedig „várakozási” vagy „kész” jelekkel közelítik (WAIT, TRDY#).

### 2.3 Összevetés

| | **Szinkron sín** | **Aszinkron sín** |
|---|---|---|
| Ütemezés | közös órajel, sínciklusok | eseményvezérelt kézfogás (MSYN/SSYN) |
| Egy művelet hossza | a ciklusidő egész többszöröse | tetszőleges, eszközpáronként más |
| Vegyes sebességű eszközök | a leglassabbhoz igazodik | mindegyik a saját sebességével |
| Bonyolultság | egyszerűbb, kevesebb vezérlőjel | bonyolultabb, visszacsatolás kell |
| Új, gyorsabb alkatrészek | korlátozottan hasznosíthatók | kihasználhatók |
| Példa | PCI, régi rendszersín, DDR | régi DEC Unibus, Motorola 68000 aszinkron sínje |

## 3. Sínütemezés (*bus arbitration*)

Nem csak a CPU lehet sínmester:

- az I/O-vezérlőknek DMA-hoz vagy megszakításkéréshez,
- a koprocesszoroknak és a többi CPU-nak is szüksége van a sínre.

**Mi legyen, ha egyszerre többen kérik?** Kell egy **sínütemező** mechanizmus, amely eldönti, ki lesz a következő mester.

- Gyakran az **I/O-eszközök kapnak elsőbbséget**. Egy forgó lemezt nem lehet megállítani, adat veszhet el.
- A CPU a „maradék” sínidőt kapja (lásd **cikluslopás**, NETCOMP-06).

```mermaid
flowchart TB
    A["Sínütemezés"] --> C["Centralizált<br/>(egy dedikált sínütemező dönt)"]
    A --> D["Decentralizált<br/>(nincs ütemező, az eszközök maguk döntenek)"]
    C --> C1["Egyszintű láncolt<br/>(daisy chaining)"]
    C --> C2["Többszintű (prioritásos)<br/>láncolt"]
    C --> C3["Párhuzamos: eszközönként külön<br/>kérés- és engedélyvonal (PCI: REQ#/GNT#)"]
    D --> D1["Prioritásvonalak: minden eszköz<br/>látja a többiek kérését"]
    D --> D2["Láncolt, 3 vezetékkel<br/>(kérés, foglalt, ütemezési lánc)"]
```

### 3.1 Centralizált ütemezés

**Egyszintű láncolt ütemezés** (*daisy chaining*):

- Egyetlen, **huzalozott VAGY** kapcsolású **kérésvonal** van. Az ütemező csak azt látja, hogy **valaki** kér, azt nem, hogy ki.
- Ha van kérés, az ütemező kiadja az **engedélyt** (*grant*). Ez egy **láncon** halad végig, eszközről eszközre.
- Az az eszköz, amely kért, **elnyeli** az engedélyt, és nem adja tovább. Ő lesz a mester. Amelyik nem kért, továbbadja.
- Így **az ütemezőhöz legközelebbi kérő nyer.** A prioritást a **fizikai sorrend** adja.
- **Hátránya:** a lánc végén lévő eszközök éhezhetnek, ha az elejiek gyakran kérnek.

```mermaid
flowchart LR
    ARB["Sínütemező"] -- "engedély" --> D1["1. eszköz"]
    D1 -- "engedély<br/>(ha nem kért)" --> D2["2. eszköz"]
    D2 -- "engedély<br/>(ha nem kért)" --> D3["3. eszköz"]
    D3 -- "…" --> D4["n. eszköz"]
    D1 -.-> ARB
    D2 -.-> ARB
    D3 -.-> ARB
    D4 -. "kérés (közös, huzalozott VAGY vonal)" .-> ARB
```

- **Többszintű (prioritásos) láncolt ütemezés:**
  - több kérés- és engedélyvonal-pár van, **prioritási szintenként egy**,
  - minden eszköz valamelyik szintre csatlakozik,
  - az ütemező a **legmagasabb prioritású** kérő szintnek ad engedélyt, és azon a szinten belül a láncsorrend dönt.
  - Így egy fizikailag távolabbi, de magasabb prioritású eszköz is előbb kaphat sínt.
- **Gyorsítás:** egyes ütemezőknek van egy **nyugtázó** vonaluk. Amikor a nyertes átvette a sínt, a kérésvonal felszabadul, és a következő mester már az aktuális átvitel **alatt** kiválasztható.
- **Párhuzamos (független) kérés és engedély:**
  - minden eszköznek **saját** kérés- és engedélyvonala van az ütemezőhöz (PCI: **REQ#** és **GNT#**),
  - az ütemező bármilyen algoritmust használhat: rögzített prioritás, körbenforgó, igazságos,
  - a PCI-szabvány **nem írja elő** az algoritmust, csak azt, hogy **igazságos** legyen, egy eszköz se várjon túl sokáig.

### 3.2 Decentralizált ütemezés

Nincs külön ütemező, az eszközök **maguk** döntenek.

1. **Prioritásvonalakkal:**
   - például 16 eszköz és **16 prioritásos kérésvonal**. Minden eszköz **minden vonalat lát**,
   - aki kérni akar, beállítja a saját vonalát, majd megnézi, kér-e **nála magasabb prioritású**. Ha igen, vár, ha nem, ő a mester,
   - több vezeték kell, de **megspórolható az ütemező**. Hasonló elven ütemez a régi SCSI-sín.
2. **Láncolt elrendezés három vezetékkel**, az eszközök számától függetlenül:
   - **kérésvonal** (huzalozott VAGY): van-e kérő,
   - **foglalt** (*busy*) vonal: az aktuális mester állítja be,
   - **ütemezési lánc:** az eszközökön végigfűzve, IN és OUT kivezetéssel. A lánc **eleje a tápfeszültségre** van kötve, vagyis mindig be van állítva.
   - **Működése:**
     - ha senki nem kér, a beállított jel végigfut a láncon;
     - a kérő eszköz, ha a sín szabad és az **IN bemenete magas**, **negálja az OUT** kimenetét. Így minden utána következő eszköz negált IN-t lát, és maga is negálja az OUT-ot;
     - amikor a jelek elültek, **egyetlen** eszköznél lesz IN magas és OUT negált. Ő a mester: beállítja a foglalt jelet, és kezdi az átvitelt.
   - Eredményként **a lánc elejéhez legközelebbi kérő** kapja a sínt, mint a centralizált láncolásnál. Itt viszont **nincs ütemező**, ezért olcsóbb, gyorsabb, és az ütemező meghibásodásától sem kell tartani.

További decentralizált elv: **ütközésérzékelés**. Mindenki adhat, és ütközés esetén visszalép, ahogy a régi Ethernet. A CAN-sín bitenkénti „domináns nyer” ütemezése szintén decentralizált.

## 4. Sínek összehasonlító áttekintése

| Sín | Év | Szélesség, órajel | Csúcs-sávszélesség | Topológia, jelleg | Megjegyzés |
|---|---|---|---|---|---|
| **PC-sín** (IBM PC) | 1981 | 8 bit adat, 20 bit cím, 4,77 MHz | ~4,8 MB/s | párhuzamos, közös | 62 érintkezős élcsatlakozó |
| **ISA** (PC/AT) | 1984 | **16 bit**, **8,33 MHz**, 24 bit cím (16 MB) | **~16,7 MB/s** | párhuzamos, közös, szinkron | a PC-sín **bővítése** egy második élcsatlakozóval, visszafelé kompatibilis |
| **MCA** (IBM PS/2) | 1987 | 32 bit | ~20–40 MB/s | párhuzamos | IBM-szabadalom, nem terjedt el |
| **EISA** | 1988 | **32 bit**, 8,33 MHz | **~33 MB/s** | párhuzamos, ISA-kompatibilis | *Extended ISA*. Az ipar válasza az MCA-ra, többprocesszoros támogatással. |
| **PCI** | 1992 (Intel) | **32/64 bit**, **33/66 MHz**, multiplexelt cím és adat | **133 MB/s** (32 bit, 33 MHz) – **~528 MB/s** (64 bit, 66 MHz) | párhuzamos, közös, **szinkron**, centralizált ütemezés (REQ#/GNT#) | Az Intel szabadon felhasználhatóvá tette. Plug-and-play konfiguráció. |
| **AGP** | 1997 | 32 bit, 66 MHz, 1x–8x | 266 MB/s – 2,1 GB/s | **pont–pont**, csak grafika | a grafikus kártya külön útja |
| **PCIe** | 2004 (Intel) | **soros sávok** (x1–x16) | 1.0: 250 MB/s/sáv/irány … 5.0: ~3,9 GB/s/sáv/irány | **pont–pont**, kapcsolós, **csomagkapcsolt** | „nem is sín”, réteges protokoll |
| **USB** | 1996 | **soros**, 1 adat-érpár (USB 3-tól több) | 1,5 Mbit/s … 480 Mbit/s … 5–80 Gbit/s | **fa** topológia, gazdagép vezérel | olcsó külső eszközökhöz, tápellátással |

## 5. A PC-sínek fejlődése

### 5.1 ISA és EISA

- Az **IBM PC** sínje 8 bites adatutat és 20 címvonalat (1 MB) adott, a kártyák 62 érintkezős élcsatlakozóval csatlakoztak.
- A 80286-os **PC/AT** (1984) már 16 bites adatot és 16 MB-ot tudott. Az IBM **nem dobta el** a régi sínt, hiszen akkor a meglévő kártyák nem működtek volna. Ehelyett egy **második élcsatlakozót** tett a régi mellé a további vonalaknak. Így a régi 8 bites és az új 16 bites kártyák is működtek.
- Amikor az IBM a **PS/2**-vel egy új, szabadalmaztatott sínt (**MCA**) hozott, részben a klóngyártók kiszorítására, a többi gyártó **saját szabványt** fogadott el. Ez az **ISA** (*Industry Standard Architecture*): lényegében a **8,33 MHz-es PC/AT sín**, teljes visszafelé kompatibilitással.
  - **16 bit, 8,33 MHz:** 2 bájt × 8,33 MHz ≈ **16,7 MB/s**.
- Az **EISA** (*Extended ISA*) **32 bitesre** bővítette az ISA-t, és új szolgáltatásokat adott hozzá, például a többprocesszoros rendszerek támogatását. Az ISA-kártyákat is elfogadta. Sávszélessége ~33,3 MB/s.
- Az ISA-t a kompatibilitás miatt sokáig megtartották a PC-kben, mire az Intel és a Microsoft megegyezett a kivezetéséről (a 2000-es évek elejére eltűnt).

### 5.2 PCI

**Miért kellett?** A grafikus felület és a mozgókép a sávszélesség-igényt megugrasztotta. Egy 1024 × 768 pontos, 3 bájt/pont felbontású kép 2,25 MB.

- 30 kép/s mellett ez 67,5 MB/s.
- Az adat **kétszer** megy át a sínen (lemezről a memóriába, onnan a grafikus kártyára), így **135 MB/s** kellene.
- Ezt sem az ISA (16,7 MB/s), sem az EISA (33,3 MB/s) nem bírta.

**A PCI** (*Peripheral Component Interconnect*, Intel, 1990–1992):

- **Szinkron**, 32 bites, 33 MHz-es sín (30 ns-os ciklus), **133 MB/s**. Később **64 bites, 66 MHz**-es változat is lett (~528 MB/s).
- **Multiplexelt** cím- és adatvonalak (AD), egy olvasás menete:
  1. a mester a **címet** teszi a sínre,
  2. a címet leveszi, és a **sín iránya megfordul** (holt ciklus),
  3. a szolga a kért **adatot** teszi a sínre. Ha nem tud ilyen gyorsan válaszolni, **várakozási állapotokat** iktat be (TRDY#).
- **Sorozatos** (*burst*) átvitel: egy címhez sok egymást követő adat mehet.
- **Centralizált ütemezés:**
  - eszközönként **REQ#** és **GNT#** vonal,
  - az engedély **egy tranzakcióra** szól, de a tranzakció hossza nincs megszabva,
  - ha másnak nem kell a sín, a mester több tranzakciót is végezhet egymás után. Ha az ütemező **visszavonja a GNT#-t**, a mesternek az aktuális átvitel után el kell engednie a sínt;
  - így gyors mesterváltás és hosszú átvitelek is lehetségesek.
- **Plug-and-play:** az eszközök **konfigurációs tere** alapján az operációs rendszer automatikusan osztja ki a címeket és a megszakításokat, nincs jumperezés.
- Az Intel a szabadalmakat **mindenki számára megnyitotta**, ezért terjedt el gyorsan.
- A grafikus kártyáknak külön **AGP** (*Accelerated Graphics Port*) jött: AGP 1.0 1x = 264 MB/s, AGP 3.0 8x = 2,1 GB/s, pont–pont a lapkakészlethez.

### 5.3 A párhuzamos sínek korlátai

- Az egyre több gyors eszköz (grafika, gigabites hálózat, lemezvezérlők) **túl gyors** lett a PCI-hez.
- Az órajel tovább emelése a **párhuzamos sínnél** az **elcsúszás**, az **áthallás** és a kapacitív hatások miatt nem megy.
- Az Intel minden új gyors eszköznek **külön portot** adott a lapkakészleten (AGP és társai), ami nem hosszú távú megoldás.
- A PCI-kártyák **nagyok**, nem férnek el noteszgépekben és kis eszközökben.

### 5.4 PCI Express (PCIe)

Az Intel 2004-ben vezette be. Nevében PCI, de **„nem is sín”**. Gyökeresen szakít az ISA/EISA/PCI hagyománnyal, sok ötletet a **kapcsolt Ethernet** hálózatoktól vett át.

```mermaid
flowchart TB
    CPU["CPU"] --- RC["Gyökérkomplexum<br/>(csatolólapka / ma a CPU-ban)"]
    MEM["Memória"] --- RC
    RC == "x16" ==> GPU["Grafikus kártya"]
    RC == "x4" ==> NVME["NVMe SSD"]
    RC == "x4" ==> SW["PCIe-kapcsoló"]
    SW == "x1" ==> NIC["Hálózati kártya"]
    SW == "x1" ==> SND["Hangkártya"]
    SW == "x1" ==> USBC["USB-vezérlő"]
```

*Minden eszköznek saját, pont–pont kapcsolata van a gyökérhez vagy egy kapcsolóhoz. A kapcsolók fát alkothatnak.*

**Három alapvető különbség a PCI-hez képest:**

1. **Központi kapcsoló** a több leágazású közös sín helyett. Minden eszköz **saját, pont–pont** kapcsolattal csatlakozik, így nem kell osztozni.
2. **Keskeny, soros** kapcsolat a széles párhuzamos sín helyett.
   - Egy **sáv** (*lane*) két egyirányú csatorna (adás és vétel, **teljes duplex**). Mindegyik **differenciális érpár** (két vezeték), ami **nagy zajtűrést** ad.
   - Az órajelet a jelfolyamba kódolják, ezért **nincs elcsúszási probléma**.
   - Több sáv köthető össze: **x1, x2, x4, x8, x16**.
3. **Csomagkapcsolt** kommunikáció.
   - A PCI-ben a mester **parancsot** ad a szolgának. A PCIe-ben az egyik eszköz **csomagot küld** a másiknak: **fejléc** (vezérlési információ, ez váltja ki a sok vezérlőjelet) és **hasznos adat**.
   - Egy PCIe-s PC tulajdonképpen egy **kis csomagkapcsolt hálózat**.

**További előnyök:**

- **hibajelző kód** (CRC) és **újraküldés**, ami nagyobb megbízhatóságot ad,
- **hosszabb kapcsolat** a lapka és a kapcsoló között, akár ~50 cm,
- **bővíthető:** egy eszköz lehet újabb kapcsoló, így **fastruktúra** épülhet,
- **melegcsere** (*hot plug*): működés közben csatlakoztatható,
- **kis csatlakozók**, kisebb eszközök,
- **szoftveresen kompatibilis** a PCI-vel: ugyanaz a konfigurációs modell, a meghajtóknak nem kell változniuk.

**Rétegek** (a hálózati protokollkészletekhez hasonlóan):

| Réteg | Feladata |
|---|---|
| **Szoftverréteg** | Kapcsolat az operációs rendszerhez. A PCI-vel kompatibilis konfiguráció és címzés. |
| **Tranzakciós réteg** | A síntevékenységek (memória-, I/O-, konfigurációs olvasás és írás, üzenetek) **csomagokká** alakítása, folyamatvezérlés kreditekkel. |
| **Kapcsolati réteg** (*link*) | A csomagok megbízható átvitele egy kapcsolaton: **sorszám**, **CRC**, **nyugta**, újraküldés. |
| **Fizikai réteg** | Bitek továbbítása a sávokon: kódolás (8b/10b, 128b/130b), soros-párhuzamos átalakítás. |

A csomag felépítése: `| keret | sorszám | fejléc | hasznos adat | CRC | keret |`

**Sebességek** (irányonként, kódolási többlettel számolva):

| Generáció | Átviteli ráta | Kódolás | 1 sáv | x16 |
|---|---|---|---|---|
| PCIe 1.0 (2003) | 2,5 GT/s | 8b/10b | 250 MB/s | 4 GB/s |
| PCIe 2.0 (2007) | 5 GT/s | 8b/10b | 500 MB/s | 8 GB/s |
| PCIe 3.0 (2010) | 8 GT/s | 128b/130b | ~985 MB/s | ~15,8 GB/s |
| PCIe 4.0 (2017) | 16 GT/s | 128b/130b | ~1,97 GB/s | ~31,5 GB/s |
| PCIe 5.0 (2019) | 32 GT/s | 128b/130b | ~3,94 GB/s | ~63 GB/s |

### 5.5 USB (Universal Serial Bus)

1993–1996, egy cégcsoport (Compaq, DEC, IBM, Intel, Microsoft, NEC és mások) dolgozta ki **olcsó, lassú külső eszközökhöz** (billentyűzet, egér, nyomtató, kamera). A PCI és a PCIe ezekhez túl drága, és a régi módszer (kártya a gépbe, jumperek, újraindítás) nehézkes volt.

**Tervezési célok:**

- ne kelljen **kapcsolókat és átkötéseket** (jumper) állítani,
- ne kelljen a gépet **kinyitni**,
- **egyféle kábel** legyen minden eszközhöz, és az eszközök **ezen kapják az áramot** is,
- **sok eszköz**, legalább **127** csatlakoztatható legyen egy géphez (7 bites cím),
- **valós idejű** eszközöket (hang, telefon) is kiszolgáljon,
- **menet közben** lehessen csatlakoztatni, **újraindítás nélkül**,
- **olcsó** legyen.

```mermaid
flowchart TB
    PC["Számítógép:<br/>USB-gazdavezérlő + gyökérelosztó (root hub)"] --> K["Billentyűzet"]
    PC --> H1["Elosztó (hub)"]
    PC --> P["Nyomtató"]
    H1 --> E["Egér"]
    H1 --> C["Kamera"]
    H1 --> H2["Elosztó (hub)"]
    H2 --> D["Külső lemez"]
    H2 --> M["Mikrofon"]
```

**Felépítés és működés:**

- **Fa topológia:**
  - a gyökér a gépben lévő **gyökérelosztó** (*root hub*), ez a rendszersínre (PCI, PCIe) csatlakozik,
  - a csatlakozóira eszközök vagy újabb **elosztók** (*hub*) köthetők.
  - A kábel két vége **különböző** csatlakozó (A a gép vagy elosztó, B az eszköz felé), így nem lehet két elosztót összekötni.
- **Kábel (USB 1–2):** 4 ér, **két adatvezeték** (differenciális D+ és D−), **+5 V** tápfeszültség és **föld**.
- **A gazdagép vezérel** (*host-centric*):
  - az eszközök **soha nem kezdeményeznek** maguktól, csak a gazdagép kérdésére válaszolnak (**lekérdezés**, *polling*),
  - ezért **nincs szükség sínütemezésre**: az ütemezést a gazdagép szoftvere végzi.
- **Csatlakoztatáskor:**
  1. a gyökérelosztó észleli az új eszközt, és **megszakítást** kér,
  2. az OS lekérdezi, **milyen eszköz** és **mekkora sávszélesség** kell neki,
  3. ha van elég, **címet** ad neki (1–127), és beállítja,
  4. betölti a meghajtót.
- **Bitcsatornák:** az eszköz és a gyökérelosztó között logikai **csövek** (*pipes*). Egy eszköz legfeljebb 16 csatornát kaphat.
- **Keretek:**
  - a gazdagép **1,00 ± 0,05 ms**-onként új **keretet** (*frame*) indít (USB 2.0 nagy sebességnél 125 µs-os mikrokeret),
  - a keret elején egy **SOF** (*Start of Frame*) csomag megy,
  - utána csomagok: **token** (IN, OUT: kinek szól), **DATA** (szinkronizáció, PID, hasznos adat, CRC) és **kézfogás** (ACK, NAK).
  - Egy keretben több tranzakció mehet, egy tranzakciót mindig a gazdagép indít.
- **Átviteltípusok:**
  - **vezérlő** (*control*): konfiguráció,
  - **izokron** (*isochronous*): valós idejű adatfolyam garantált sávszélességgel, újraküldés nélkül, például hang,
  - **tömeges** (*bulk*): nagy adat, ha van szabad sávszélesség, például lemez, nyomtató,
  - **megszakításos** (*interrupt*): kis adat, rendszeres lekérdezéssel, például billentyűzet, egér.
- **Jelkódolás (NRZI):**
  - a **0 bitet** **jelszintváltás**, az **1 bitet** a váltás **hiánya** jelzi,
  - így egy hosszú **0-sorozat** szabályos impulzusfolyamot ad, amiből a vevő az órajelet visszanyerheti;
  - egy hosszú **1-sorozatnál** viszont nem lenne váltás. Ezért a küldő **6 egymást követő 1-es után** beszúr egy 0-t (**bitbeszúrás**, *bit stuffing*).
  - Ellenőrzött példa: `11111111` → bitbeszúrással `111111011`.

| USB-változat | Év | Sebesség | Tipikus eszköz |
|---|---|---|---|
| USB 1.x (*low speed*) | 1996 | **1,5 Mbit/s** | billentyűzet, egér |
| USB 1.x (*full speed*) | 1996/1998 | **12 Mbit/s** | nyomtató, fényképezőgép, hang |
| USB 2.0 (*high speed*) | 2000 | **480 Mbit/s** | külső tároló, webkamera |
| USB 3.x (*SuperSpeed*) | 2008– | 5 / 10 / 20 Gbit/s | gyors SSD-k, dokkolók. Külön érpárak, teljes duplex. |
| USB4 | 2019– | 40 / 80 Gbit/s | USB-C csatlakozó, Thunderbolt-kompatibilis, PCIe és DisplayPort alagút |

## 6. Gyakori tévedések

Ezek az örökölt jegyzetekben is előfordulnak.

- **„USB 1.0: 1,5 MB/s, USB 1.1: 12 MB/s.”** A mértékegység **Mbit/s**, nem MB/s: 1,5 Mbit/s ≈ 0,19 MB/s, 12 Mbit/s = 1,5 MB/s. Ráadásul az USB 1.0 **már mindkét** sebességet (1,5 és 12 Mbit/s) ismerte, az 1.1 csak javított változat volt.
- **„EISA = Enhanced ISA.”** Helyesen **Extended ISA** (*Extended Industry Standard Architecture*).
- **„A háromvezetékes decentralizált láncban az óra van az engedélyvonalra kötve.”** A lánc eleje a **tápfeszültségre** (mindig beállított, magas szintre) van kötve, nem órajelre. Tanenbaum is így írja: a lánc feje a tápegységre van kötve.
- **„A PCIe-sáv két vezeték: egy jel és egy föld.”** A PCIe **differenciális** jelátvitelt használ. Egy irány egy **érpár** (D+ és D−), egy sáv tehát **két érpár**, négy vezeték. A zajtűrés a különbségi jelből adódik.
- **„A PCIe sín.”** Ahogy Tanenbaum is írja: **valójában nem sín**, hanem pont–pont soros kapcsolatokból és kapcsolókból álló, csomagkapcsolt összeköttetés. Közös vezetékrendszer és sínütemezés nincs.
- **„A szinkron sín jobb, mert egyszerűbb.”** Egyszerűbb, de a **leglassabb eszköz** határozza meg a tempót, és nem tudja kihasználni a gyorsabb alkatrészeket. Az aszinkron sín ebben jobb, csak bonyolultabb.
- **„Az USB-eszközök is versengenek a sínért, ezért ütemezés kell.”** Az USB-n **a gazdagép kérdez**, az eszköz csak válaszol. A sávszélesség kiosztása a gazdagép **ütemezési** feladata, nincs eszközök közötti versengés.
- **„A láncolt ütemezésben az ütemező tudja, ki kér.”** Az egyszintű láncban az ütemező csak a közös (huzalozott VAGY) kérésvonalat látja. **Ki** kapja a sínt, azt a **lánc sorrendje** dönti el: az első kérő elnyeli az engedélyt.
- **„A memória is lehet sínmester.”** **Soha:** a memória mindig szolga. DMA-nál az I/O-vezérlő a mester.

## Szóbeli próba

1. Mi a sín feladata? Milyen vonalcsoportokból áll? Mi a multiplexelt sín?
2. Mi a mester és a szolga? Mondj példákat! Lehet-e a memória mester? Mire jó a sínmeghajtó és a sínadóvevő?
3. Hogyan számítjuk a sín sávszélességét? Miért nem lehet egy párhuzamos sínt tetszőlegesen gyorsítani?
4. Hogyan működik egy szinkron sín? Írd le egy olvasás ciklusait! Mik a hátrányai?
5. Hogyan működik az aszinkron sín teljes kézfogása (MSYN, SSYN)? Mik az előnyei és a hátrányai?
6. Miért kell sínütemezés? Mi a különbség a centralizált és a decentralizált ütemezés között?
7. Hogyan működik az egyszintű láncolt ütemezés? Ki nyer, és mi a hátránya? Mit javít a többszintű változat?
8. Írd le a decentralizált háromvezetékes láncolt ütemezést!
9. Mi volt az ISA és az EISA, miért jöttek létre? Számold ki az ISA sávszélességét!
10. Miért kellett a PCI? Számold ki a mozgóképhez szükséges sávszélességet! Hogyan zajlik egy PCI-olvasás, és hogyan ütemez a PCI?
11. Miben különbözik alapvetően a PCIe a PCI-től? Mik a rétegei? Mekkora egy PCIe 3.0 x16 kapcsolat sávszélessége?
12. Milyen célokkal tervezték az USB-t? Hogyan épül fel (fa, elosztók, gazdagép), és miért nincs benne sínütemezés?
13. Mik az USB átviteltípusai és keretei? Hogyan kódolja a biteket (NRZI, bitbeszúrás)?
14. Hasonlítsd össze az ISA-t, a PCI-t, a PCIe-t és az USB-t!

## Források

- [Hivatalos NETCOMP-tételsor](../../README.md#netcomp) · Kapott Word – 2022-es kidolgozás (helyi forrás) · Kapott PDF – 1–5. oldal (helyi forrás)
- Hálózati és számítógépes ismeretek – régebbi (2018-as tételsorhoz készült) kidolgozás, sínek fejezet (helyi forrás)
- Számítógép-architektúra jegyzet (szarch.pdf): PCI, PCIe, USB, párhuzamos port (helyi forrás)
- Várady Géza: Számítógép-architektúrák 2. (PTE, TÁMOP jegyzet), a sínek fejezet (helyi forrás)
- A. S. Tanenbaum, T. Austin: *Számítógép-architektúrák*, 3.4 (Sínek: szélesség, időzítés, ütemezés, műveletek) és 3.6 (ISA, PCI, PCI Express, USB)
- PCI-SIG: *PCI Express Base Specification* (generációk, rétegek, kódolás)
- USB Implementers Forum: *Universal Serial Bus Specification* 1.1/2.0 (keretek, átviteltípusok, NRZI és bitbeszúrás)
