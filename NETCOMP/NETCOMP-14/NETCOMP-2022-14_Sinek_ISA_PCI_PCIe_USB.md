# NETCOMP-2022-14 – Sínek: feladat, ISA, EISA, PCI, PCIe, USB, időzítés és ütemezés

> Ismertesse a sínek feladatát, (ISA, eISA, PCI, PCIe, USB); szinkron és aszinkron sínek jellemzői; sínütemezések típusai.

**A felelet váza**

1. a sín feladata, vonalcsoportjai, a mester és a szolga, a sínmeghajtók, a szélesség és a sávszélesség;
2. **szinkron** és **aszinkron** sín, időzítési példa, teljes kézfogás;
3. **sínütemezés:**
   - centralizált: láncolt egy- és többszintű, párhuzamos kérés/engedély,
   - decentralizált: prioritásvonalak, háromvezetékes lánc;
4. a PC-sínek fejlődése: **ISA → EISA → PCI (→ AGP) → PCIe**, valamint az **USB**;
5. összehasonlítás.

## 1. A sín feladata és felépítése

A **sín** (*bus*) a számítógép részegységei közti kommunikációt szolgálja. A klasszikus párhuzamos sínen a CPU, a memória és az I/O-vezérlők közös vezetékeken továbbítanak címeket, adatokat és vezérlőjeleket.

- A közös adatutat egy adott adatfázisban csak egy adó hajthatja meg. Több kezdeményező esetén el kell dönteni, ki kapja a következő átvitelt. A sínnek nevezett újabb csatolók felépítése eltérhet ettől. A PCIe például pont–pont kapcsolatokat használ.
- A sín működését egy **sínprotokoll** rögzíti: elektromos jelszintek, időzítés, csatlakozók, a műveletek menete. Ennek köszönhető, hogy különböző gyártók kártyái együtt tudnak működni.

**Vonalcsoportok:**

| Vonalcsoport | Mire? | Megjegyzés |
|---|---|---|
| **Címvonalak** | melyik memóriarekeszt vagy I/O-portot érjük el | *n* címvonallal 2ⁿ rekesz címezhető |
| **Adatvonalak** | az átvitt adat | a szélesség határozza meg, hány bit megy egyszerre |
| **Vezérlővonalak** | olvasás, írás, memória vagy I/O, órajel, megszakításkérés, sínkérés és -engedély, reset | A táp és a föld külön vezeték. |

A PCI-n például a cím- és adatvonalakat **multiplexelik**. Ugyanazokon a vezetékeken előbb a cím, aztán az adat megy. Ez vezetékeket takarít meg, de a címfázis alatt ezeken a vonalakon adatot nem lehet küldeni.

**Sínhierarchia:**

- **Belső** (lapkán belüli) sínek: a CPU belsejében, például a Mic-1 B- és C-sínje (NETCOMP-12).
- **Rendszersín** például régebbi PC-kben a CPU-t és a lapkakészletet összekötő *front-side bus*. A **memóriasín** a memóriavezérlő és a DRAM között fut.
- **I/O-sínek:** ISA, PCI, PCIe, USB, SATA.
- Régebbi PC-kben **hidak** kötötték össze a gyors (CPU–memória) és a lassú (I/O) síneket.
  - **északi híd:** CPU, memória, grafika,
  - **déli híd:** PCI, ISA, USB, lemezek.
- Sok mai PC-ben a memóriavezérlő és a PCIe gyökérkomplexuma a processzorba került.

```mermaid
flowchart TB
    CPU["CPU"] ---|Rendszersín| SYS["Északi híd"]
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
- A hagyományos passzív memória ebben a modellben célpont, magától nem kezd tranzakciót.

| Mester | Szolga | Példa |
|---|---|---|
| CPU | memória | utasítás és adat beolvasása |
| CPU | I/O-eszköz | adatátvitel kezdeményezése |
| CPU | koprocesszor | lebegőpontos utasítás átadása |
| I/O-eszköz | memória | DMA |
| koprocesszor | CPU | a koprocesszor operandusokat kér a CPU-tól |

- Az eszközök jelei gyakran túl gyengék egy hosszú, sok eszközzel terhelt sínhez.
  - Az éppen **adó** fél sínmeghajtóval (*bus driver*) hajtja meg a vezetéket, a **fogadó** sínvevővel (*bus receiver*) érzékeli a jelet. Kétirányú adatvonalon mindkét funkcióra szükség lehet, erre való a **sínadóvevő** (*bus transceiver*).
  - **Olvasáskor** a CPU mesterként címet küld, majd adatot fogad. A memória az adatot küldi, mégis szolga marad. A mester szerepét a kezdeményezés dönti el.
  - **Háromállapotú** (*tri-state*) kimenetnél az éppen nem adó eszköz nagy impedanciájú állapotba kapcsol. Közös, aktív alacsony kérésvonalon felhúzó ellenállással és nyitott kollektoros kimenetekkel bármelyik kérő lehúzhatja a vonalat. Ez a kérésekre nézve **huzalozott VAGY**.

### 1.2 Szélesség és sávszélesség

Órajellel működő párhuzamos sín elméleti adatsebessége folyamatos adatfázisokban

$$
B=\frac{w}{8}\cdot f\cdot n
$$

Itt $w$ az adatút szélessége bitben, $f$ az órajel Hz-ben, $n$ az egy órajelciklusra jutó adatátvitelek száma. Az eredmény bájt/s. A címzés, irányváltás, várakozás és más mesterek forgalma csökkenti a ténylegesen elérhető sebességet.

- A **szélesebb** sín több adatot visz egyszerre, de több vezeték, nagyobb csatlakozó, több hely és **drágább**.
- A **gyorsabb** órajel előbb-utóbb ütközik az **elcsúszással** (*bus skew*): a párhuzamos vezetékeken a jelek nem pontosan egyszerre érnek célba. Fellép az **áthallás** és a kapacitív hatás is.
- Ezért tértek át a nagy sebességű rendszerek a **keskeny, soros, pont–pont** kapcsolatokra (PCIe, USB, SATA).

## 2. Sínek időzítése: szinkron és aszinkron

### 2.1 Szinkron sín

- A felek **közös órajelhez** igazítják a jeladást és a mintavételt.
- A protokoll rögzíti, melyik élen kell érvényesnek lennie a címnek, adatnak és a vezérlőjeleknek. Egy tranzakció több órajelciklust is lefoglalhat.
- Egy 100 MHz-es sín ciklusideje 10 ns.

**Olvasási példa a 42. ábra alapján, egyszerűsített időzítéssel.** Az első ciklus végére legyen érvényes a kérés. A második végén már mintát vennénk, de a memória 15 ns alatt válaszol. A jelterjedési és beállási időt most elhanyagoljuk.

| Ciklus | Történés |
|---|---|
| T1 | A mester a **címet** a címvonalakra teszi. Amikor stabil, beállítja a **MREQ** (memóriaművelet) és az **RD** (olvasás) jelet. |
| T2 | A kérés óta csak 10 ns telt el, ami kevés. A memória a **WAIT** jellel egy további ciklust kér. |
| T3 | A memória érvényes adatot ad, és elengedi a WAIT jelet. A mester a kijelölt élen mintát vesz, majd megszünteti a kérést. |

A 15 ns válaszidő két 10 ns-os ciklusba fér bele. A címfázissal együtt ez **3 ciklus, 30 ns**. Az alapesethez képest egy várakozási ciklus kellett.

- **Előnye**, hogy egyszerűbben és olcsóbban kiépíthető, ezért a szinkron sínek terjedtek el jobban. A mintavétel kiszámítható. Rögzített késleltetésnél elhagyható a külön nyugtázás, változó késleltetésnél WAIT vagy készjel is használható.
- **Hátrányai:**
  - A műveletek **csak egész ciklusokig** tarthatnak. Egy 3,1 ciklusnyi munka 4 ciklust foglal.
  - A közös órajel elosztása és a jelek eltérő terjedési ideje korlátozza a sebességet. Fix időzítésnél a leglassabb válaszra is időt kell hagyni. WAIT mellett csak a lassú tranzakció nyúlik meg.
  - A **technológiai fejlődés** nehezen hasznosítható. Ha később 8 ns-os memória jön a 15 ns-os helyett, az megszabadíthat a várakozási ciklusoktól. A 4 ns-os memória viszont már **semmit nem gyorsít**, mert a protokoll szerint az olvasás legalább 2 ciklus.
- **Példák:** PCI (33/66 MHz), a régi rendszersínek, a mai DDR-memóriasín.

### 2.2 Aszinkron sín

- **Nincs közös órajel**, amely az átviteli lépéseket kijelölné. Az átvitel hossza a felek válaszidejétől és a jelterjedéstől függ.
- **Minden eseményt egy megelőző esemény vált ki**, nem az órajel.
- A legismertebb megvalósítás a **teljes kézfogás** (*full handshake*), két jellel:
  - **MSYN** (*master synchronization*) jelzi, hogy érvényes a kérés,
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
  - a gyors és a lassú eszközpár ugyanazon a sínen a saját sebességével dolgozhat,
  - gyorsabb válasznál korábban indulhat a következő lépés. Az adatnak a nyugta megérkezésekor már stabilnak kell lennie.
- **Hátránya:**
  - a kézfogás állapotait és a jelek sorrendjét külön kezelni kell,
  - a bemutatott protokollban a két jel beállítása és visszaállítása összesen négy jelváltással jár.
- **Döntő különbség.** A szinkron PCI is használ készjeleket. Ott az órajel kijelölt élén vizsgálják őket, ezért a PCI szinkron marad.

### 2.3 Összevetés

| | **Szinkron sín** | **Aszinkron sín** |
|---|---|---|
| Időzítés | közös órajel, kijelölt élek | eseményvezérelt kézfogás (MSYN/SSYN) |
| Egy művelet hossza | a ciklusidő egész többszöröse | a kérés és válasz időigényétől függ |
| Vegyes sebességű eszközök | például WAIT-tel hosszabbítható a művelet | mindegyik a saját válaszidejével |
| Tervezési feladat | egyszerűbb, olcsóbb kiépítés, de közös órajel és időzítési határok kellenek | több vezérlőjel, helyes kézfogás, jelterjedés |
| Gyorsabb válasz hatása | akkor gyorsít, ha elmaradhat egy ciklus | a nyugta hamarabb érkezhet |
| Példa | hagyományos PCI | a fenti MSYN/SSYN alapú olvasás |

## 3. Sínütemezés (*bus arbitration*)

Az **időzítés** azt mondja meg, mikor érvényes egy jel. A **sínütemezés** azt dönti el, ki kezdheti a következő átvitelt egy közös sínen.

A CPU mellett például egy DMA-vezérlő is kérhet sínhasználatot. Egy külön megszakításvezetéken küldött kéréshez önmagában nem kell megszerezni az adatsínt.
**Mi legyen, ha egyszerre többen kérik?**

- A rögzített prioritás előnyben részesíthet egy időérzékeny I/O-eszközt, de tartós terhelésnél egy másik kérő kiéhezhet.
- **Cikluslopásnál** a DMA-vezérlő rövid időre megszerzi a sínt egy átvitelhez, majd visszaengedi. A CPU akkor kénytelen várni, ha közben ugyanazt az erőforrást használná.

```mermaid
flowchart LR
    A["Sínütemezés"] --> C["Centralizált<br/>egy döntőegység"]
    A --> D["Decentralizált<br/>elosztott döntés"]
    C --> C1["Egyszintű lánc"]
    C --> C2["Többszintű lánc"]
    C --> C3["Párhuzamos kérés és engedély"]
    D --> D1["Prioritásvonalak"]
    D --> D2["Háromvezetékes lánc"]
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
    ARB["Ütemező"] -->|engedély| D1["A nem kér"]
    D1 -->|továbbadja| D2["B kér"]
    D2 --x D3["C kér, de vár"]
    D2 -.-> REQ["Közös kérés"]
    D3 -.-> REQ
    REQ -.-> ARB
    D1 -.- REQ

```
*Az engedély útja A → B. A kereszt azt jelzi, hogy B nem adja tovább az engedélyt C-nek. A szaggatott vonalak egy közös kérésvonalhoz tartoznak.*

- **Többszintű (prioritásos) láncolt ütemezés:**
  - több kérés- és engedélyvonal-pár van, **prioritási szintenként egy**,
  - minden eszköz valamelyik szintre csatlakozik,
  - az ütemező a **legmagasabb prioritású** kérő szintnek ad engedélyt, és azon a szinten belül a láncsorrend dönt.
  - Így egy fizikailag távolabbi, de magasabb prioritású eszköz is előbb kaphat sínt.
- **Gyorsítás.** Külön nyugtázó vonallal jelezhető az engedély átvétele. Megfelelő protokollnál már az aktuális átvitel közben kiválasztható a következő mester.
- **Párhuzamos (független) kérés és engedély:**
  - minden eszköznek **saját** kérés- és engedélyvonala van az ütemezőhöz (PCI: **REQ#** és **GNT#**),
  - rögzített prioritásnál mindig a legmagasabb rangú kérő nyer, **körbeforgó** (*round-robin*) kiosztásnál az előző nyertes mögül folytatódik a keresés,
  - a hagyományos PCI méltányos hozzáférést követel, a konkrét algoritmust a megvalósítóra bízza.

**Példa.** A, B és C ebben a sorrendben állnak a láncban. B és C folyamatosan kér, A nem. Az egyszintű láncban A továbbadja az engedélyt, B elnyeli, így C újra és újra kimaradhat. Körbeforgó kiosztásban B után C következik. A lánc kevés vezetéket igényel, külön kérésvonalakkal viszont a döntési szabály könnyebben változtatható.

### 3.2 Decentralizált ütemezés

Nincs külön ütemező, az eszközök **maguk** döntenek.

1. **Prioritásvonalakkal:**
   - például 16 eszköz és **16 prioritásos kérésvonal**. Minden eszköz **minden vonalat lát**,
   - aki kérni akar, beállítja a saját vonalát, majd megnézi, kér-e **nála magasabb prioritású**. Ha igen, vár, ha nem, ő a mester,
   - több vezeték kell, de **megspórolható az ütemező**. Hasonló elven ütemez a régi SCSI-sín.
2. **Láncolt elrendezés három vezetékkel**, az eszközök számától függetlenül:
   - **kérésvonal** (huzalozott VAGY): van-e kérő,
   - **foglalt** (*busy*) vonal: az aktuális mester állítja be,
   - **ütemezési lánc** IN és OUT csatlakozással. A bemutatott változat elején állandó aktív szint van.
   - **Működése:**
     - ha senki nem kér, a beállított jel végigfut a láncon;
     - a kérő eszköz, ha a sín szabad és az **IN bemenete magas**, **negálja az OUT** kimenetét. Így minden utána következő eszköz negált IN-t lát, és maga is negálja az OUT-ot;
     - amikor a jelek beálltak, egyetlen kérőnél lesz IN magas és OUT negált. Ő foglalja le a sínt. A foglaltság jelzése után visszaengedheti a lánc jelét, az átvitel végén pedig feloldja a foglalást.
   - A lánc elejéhez legközelebbi kérő nyer. Megtakarítjuk a központi ütemezőt, viszont a jelnek végig kell terjednie a láncon, és a fizikai sorrend itt is meghatározza az elsőbbséget.

**Összefoglalva** a centralizált és decentralizált megoldást az különbözteti meg, hogy hol születik a döntés. Láncolás mindkettőben előfordulhat.

## 4. Sínek összehasonlító áttekintése

| Sín | Korszak | Szélesség, órajel | Példa adatsebességre | Topológia, jelleg | Megjegyzés |
|---|---|---|---|---|---|
| **PC-sín** (IBM PC) | 1981 | 8 bit adat, 20 bit cím | műveletfüggő | párhuzamos, közös | 62 érintkező |
| **ISA** (PC/AT) | 1980-as évek | 16 bit, legfeljebb 8,33 MHz, 24 bit cím | 8,33 MB/s két ciklus/szó esetén | párhuzamos, közös, órajeles, várakozással | 8 bites kártyákat is fogad |
| **EISA** | 1988 | 32 bit, 8,33 MHz | ~33 MB/s sorozatátvitelben | párhuzamos, közös, órajeles | ISA-kompatibilis |
| **PCI** | 1990-es évek | 32/64 bit, 33/66 MHz, multiplexelt | ~133 MB/s (32 bit, 33⅓ MHz) | párhuzamos, közös, szinkron | központi döntés (REQ#/GNT#) |
| **PCIe** | 2000-es évektől | soros sávok, pl. x1, x4, x16 | Gen3 x1 ~985 MB/s irányonként | pont–pont, csomagkapcsolt | több kapcsolat párhuzamosan működhet |
| **USB** | 1996-tól | soros, USB 2.0-n egy adatérpár | high speed 480 Mbit/s | fa, gazdagép vezérli | külső eszközök, tápellátás |

Az értékek különböző átviteli módokhoz tartoznak. A PCI és az EISA oszlopában folyamatos adatfázisokat, a PCIe-nél kódolás utáni kapacitást, az USB-nél jelzési sebességet adtunk meg. Egy bájt nyolc bit. A tényleges hasznos adatsebességet a protokoll és a terhelés is befolyásolja.

## 5. A PC-sínek fejlődése

### 5.1 ISA és EISA

- Az **IBM PC** sínje 8 bites adatutat és 20 címvonalat (1 MiB) adott, a kártyák 62 érintkezős élcsatlakozóval csatlakoztak.
- A 80286-os **PC/AT** (1984) már 16 bites adatutat és 24 bites címzést kapott, így 16 MiB memóriát címezhetett. Az új jelek egy második csatlakozórészre kerültek, a régi 8 bites kártyák is működtek.
- Az **ISA** (*Industry Standard Architecture*) ennek a síncsaládnak a szabványosított változata.
  - **Számítás.** Két bájt × 8,33 MHz = 16,66 MB/s csak akkor lenne elérhető, ha minden ciklusban átmenne egy szó. Egy kétciklusos 16 bites átvitelre 2 × 8,33 / 2 = **8,33 MB/s** jut. További várakozás ezt is csökkenti.
- Az IBM PS/2 gépek MCA sínjére válaszul született **EISA** (*Extended Industry Standard Architecture*) 32 bitesre bővítette az adatutat, támogatta a sínmesterként működő bővítőkártyákat és a sorozatátvitelt. Az ISA-kártyákat is elfogadta. Egy 32 bites szó/ciklus esetén 4 × 8,33 ≈ **33,3 MB/s**.

### 5.2 PCI

**Miért kellett?** Egy tömörítetlen, 1024 × 768 képpontos, képpontonként 3 bájtos kép mérete 2 359 296 bájt, azaz **2,25 MiB**.

- 30 kép/s mellett ez 67,5 MiB/s.
- Ha ugyanazon a sínen előbb a lemezvezérlőtől a memóriáig, majd onnan a grafikus kártyáig jut minden képkocka, kétszer számolunk. Ez **135 MiB/s**, azaz kb. **141,6 MB/s**.
- Az ISA két ciklusonként 16 bites átvitellel 8,33 MB/s-ot, az EISA kb. 33,3 MB/s-ot tud, tehát ennek csak töredékét. Ezért kellett új, gyorsabb sín.
- A 32 bites, 33⅓ MHz-es PCI elméleti 133,3 MB/s értéke még ennél is kevesebb. A 64 bites, 66⅔ MHz-es változat kb. 533 MB/s-a már elég rá. A külön grafikus út vagy a tömörített továbbítás csökkentheti a közös sín terhelését. Itt 1 MiB = 1 048 576 bájt, 1 MB = 1 000 000 bájt.

**A PCI** (*Peripheral Component Interconnect*, Intel, 1990–1992):

- **Szinkron**, 32 bit × 33⅓ MHz, vagyis egy adatátvitel 4 bájt, egy órajelciklus 30 ns. Folyamatos adatfázisokban **133,3 MB/s**. A 64 bites, 66⅔ MHz-es változatnál kb. 533 MB/s.
- **Multiplexelt** cím- és adatvonalak (AD), egy olvasás menete:
  1. a mester az engedély megszerzése után a szabad sínen címet és parancsot ad ki, a címzett a DEVSEL# jellel válaszol,
  2. a mester elengedi az AD vonalakat, az irányváltási ciklus elkerüli, hogy két eszköz egyszerre hajtsa meg őket,
  3. a címzett adatot ad. Átvitel azon a felfutó órajelélen történik, amelyen a mester **IRDY#** és a cél **TRDY#** jele egyaránt aktív. A # aktív alacsony szintet jelöl. Ha az egyik fél még nem kész, az adatfázis vár.
- **Sorozatos** (*burst*) átvitel: egy címhez sok egymást követő adat mehet.
- **Centralizált ütemezés:**
  - eszközönként **REQ#** és **GNT#** vonal,
  - az engedély birtokában szabad sínen indítható tranzakció. A következő mester már az előző átvitel alatt kiválasztható,
  - a **GNT# visszavonása** önmagában nem szakítja félbe az éppen folyó adatfázist. A mester időzítője (*Latency Timer*) korlátozza, mennyi ideig tarthatja még magánál a sínt versenyhelyzetben. Ha az idő lejárt és nincs engedélye, a protokoll szerint le kell zárnia a tranzakciót.
- **Plug-and-play.** Az eszközök konfigurációs tere alapján a firmware és az operációs rendszer felismerheti az eszközöket és kioszthatja az erőforrásokat.
- A grafikus kártyáknak külön **AGP** (*Accelerated Graphics Port*) készült, közvetlen kapcsolattal a lapkakészlethez.

### 5.3 A párhuzamos sínek korlátai

- Az egyre több gyors eszköz (grafika, gigabites hálózat, lemezvezérlők) **túl gyors** lett a PCI-hez.
- Az órajel további emelését a párhuzamos sínnél az **elcsúszás**, az **áthallás** és a kapacitív terhelés nehezíti.
- A közös sín kapacitásán az összes résztvevő osztozik. Az AGP a grafika terhelését levette róla, de más nagy sebességű eszközökhöz is jól bővíthető megoldás kellett.

### 5.4 PCI Express (PCIe)

A PCI Express a PCI szoftveres modelljének számos elemét megtartotta. Az adatokat soros, kétirányú pont–pont kapcsolatokon, csomagokban továbbítja.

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

*Minden végpontnak saját, pont–pont kapcsolata van a gyökérhez vagy egy kapcsolóhoz. A kapcsolók fát alkothatnak.*

**Három alapvető különbség a PCI-hez képest:**

1. **Pont–pont topológia.** Egy végpont közvetlenül a gyökérkomplexumhoz vagy kapcsolóhoz csatlakozik. Külön linkeken egyszerre folyhat forgalom, de a kapcsolótól felfelé vezető közös link kapacitásán már osztozhatnak az eszközök.
2. **Keskeny, soros** kapcsolat a széles párhuzamos sín helyett.
   - Egy **sáv** (*lane*) két egyirányú csatorna (adás és vétel, **teljes duplex**). Mindegyik **differenciális érpár** (két vezeték), ami **nagy zajtűrést** ad.
   - A vevő az időzítést az adatfolyamból nyeri vissza. Több sávnál az eltérő beérkezési időket továbbra is ki kell egyenlíteni.
   - Több sáv köthető össze: **x1, x2, x4, x8, x16**.
3. **Csomagkapcsolt** kommunikáció.
   - A címzést és a műveletet a fejléc hordozza. Az írási kérés adatot is visz. Olvasáskor a kérés elküldése után a válasz külön csomagban érkezik (*Completion with Data*).
   - Egy PCIe-s PC tulajdonképpen egy **kis csomagkapcsolt hálózat**.

**További előnyök:**

- **hibajelző kód** (CRC) és **újraküldés**, ami nagyobb megbízhatóságot ad,
- **bővíthető:** egy eszköz lehet újabb kapcsoló, így **fastruktúra** épülhet,
- **melegcsere** (*hot plug*) az ezt támogató foglalat, vezérlő és rendszer esetében,
- **kis csatlakozók**, kisebb eszközök,
- a PCI-ből ismert konfigurációs és címzési modell sok eleme megmaradt.

**A PCIe három protokollrétege.** Az operációs rendszer és az illesztőprogramok ezek fölött használják a konfigurációs és címzési szolgáltatásokat.

| Réteg | Feladata |
|---|---|
| **Tranzakciós réteg** | A síntevékenységek (memória-, I/O-, konfigurációs olvasás és írás, üzenetek) **csomagokká** alakítása, folyamatvezérlés kreditekkel. |
| **Kapcsolati réteg** (*link*) | A csomagok megbízható átvitele egy kapcsolaton: **sorszám**, **CRC**, **nyugta**, újraküldés. |
| **Fizikai réteg** | Bitek továbbítása a sávokon: kódolás (8b/10b, 128b/130b), soros-párhuzamos átalakítás. |

Egy adatot is vivő, hagyományos PCIe tranzakciós csomag egyszerűsített képe a kapcsolaton (Gen1–5)

`keretezés | sorszám | fejléc | adat | kapcsolati CRC | keretezés`

**Sebességek** egy irányban, a vonali kódolás többletét már levonva. A fejléc, a nyugtázás és más protokollforgalom a hasznos adatsebességet tovább csökkenti.

| Generáció | Átviteli ráta | Kódolás | 1 sáv | x16 |
|---|---|---|---|---|
| PCIe 1.0 (2003) | 2,5 GT/s | 8b/10b | 250 MB/s | 4 GB/s |
| PCIe 2.0 (2007) | 5 GT/s | 8b/10b | 500 MB/s | 8 GB/s |
| PCIe 3.0 (2010) | 8 GT/s | 128b/130b | ~985 MB/s | ~15,8 GB/s |
| PCIe 4.0 (2017) | 16 GT/s | 128b/130b | ~1,97 GB/s | ~31,5 GB/s |
| PCIe 5.0 (2019) | 32 GT/s | 128b/130b | ~3,94 GB/s | ~63 GB/s |

**Számítás PCIe 3.0 x16-ra.** A GT/s másodpercenként milliárd átvitelt jelent. Itt egy átvitel egy kódolt bitet hordoz. A 130 bitből 128 jut a kódolás előtti adatfolyamra. A 8 GT/s értéket ezért 128/130-dal szorozzuk, nyolccal osztjuk a bájtokhoz, majd tizenhattal szorozzuk a sávok miatt. Ez **15,75 GB/s irányonként**.

### 5.5 USB (Universal Serial Bus)

Az USB-t eredetileg egyszerűen csatlakoztatható, olcsó külső eszközökhöz fejlesztették ki. A felhasználó egy billentyűzet vagy nyomtató kedvéért korábban akár bővítőkártyát is szerelhetett a gépbe.

**Tervezési célok:**

- ne kelljen **kapcsolókat és átkötéseket** (jumper) állítani,
- ne kelljen a gépet **kinyitni**,
- az adat és a tápellátás közös kábelen is eljuthasson az eszközhöz,
- egy klasszikus USB-buszon legfeljebb **127 kiosztható eszközcím** legyen. A 7 bites címmezőben a 0 a címadás előtti állapothoz kell, a külső hubok is foglalnak címet,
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

**Felépítés és működés az USB 2.0 példáján**

- **Fa topológia:**
  - a gazdavezérlőhöz tartozik a **gyökérelosztó** (*root hub*),
  - a csatlakozóira eszközök vagy újabb **elosztók** (*hub*) köthetők.
  - A hagyományos A/B kábel A vége a gazda felőli porthoz, B vége az eszközhöz vagy egy további hub felmenő portjához csatlakozik. A hubok így egymás után is köthetők. Az USB-C csatlakozó alakja már mindkét oldalon azonos lehet.
- **Hagyományos USB 2.0 adatkábel.** D+ és D− differenciális adatérpár, +5 V tápfeszültség és föld.
- **A gazdagép vezérel** (*host-centric*):
  - a gazda indítja a tranzakciókat. Az USB 2.0-s billentyűzet eltárolja a változást, majd a gazda soron következő IN kérésére adja át,
  - a gazdavezérlő ütemezi a forgalmat. A perifériák között nincs a PCI-nél látott verseny a sínmester szerepéért.
- **Csatlakoztatáskor:**
  1. az érintett hub jelzi a port állapotváltozását, a gazda alaphelyzetbe állítja a portot,
  2. a gazda a 0-s címen, a 0-s vezérlő végponton kezdi a kommunikációt, majd egyedi címet oszt ki,
  3. a leírókból megismeri az eszközt és a lehetséges konfigurációkat,
  4. a rendszer kiválasztja a megfelelő meghajtót és konfigurációt, figyelembe véve a táp- és sávszélességigényt.
- **Végpont és cső.** A végpont az eszközön lévő adatforrás vagy adatnyelő. A *pipe* a gazda szoftvere és egy végpont közötti logikai csatorna. A végpont száma 0–15 lehet, az irány is része a végpontcímnek. Az IN a gazda felé, az OUT a gazdától az eszköz felé mutat.
- **Keretek:**
  - teljes sebességen a keret névleges ideje **1 ms**, nagy sebességen a mikrokereté **125 µs**. Egy milliszekundumba így 8 mikrokeret fér,
  - full speed módban a keret, high speed módban a mikrokeret elejét **SOF** (*Start of Frame*) csomag jelzi,
  - egy sikeres megszakításos beolvasás menete **IN → DATA → ACK**. A gazda megcímzi a végpontot, az eszköz elküldi az adatot, a gazda nyugtáz. Ha még nincs adat, az eszköz NAK-kal válaszolhat, ekkor nincs adatcsomag és ACK.
  - Egy keretben több tranzakció is elfér. Az izokron átvitelben nincs nyugtázási szakasz.
- **Átviteltípusok:**
  - **vezérlő** (*control*): konfiguráció,
  - **izokron** (*isochronous*): valós idejű adatfolyam garantált sávszélességgel, újraküldés nélkül, például hang,
  - **tömeges** (*bulk*): nagy adat, ha van szabad sávszélesség, például lemez, nyomtató,
  - **megszakításos** (*interrupt*): kis adat, rendszeres lekérdezéssel, például billentyűzet, egér.
- **Jelkódolás az USB 1.x és 2.0 adatforgalmában (NRZI)**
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
| USB4 | 2019-től | pl. 20 / 40 Gbit/s, a 2.0-s változatban 80 Gbit/s is | USB-C, a sebesség az eszköztől és a kábeltől is függ |

## 6. Gyakori tévedések

Az alábbi állítások közül több az örökölt jegyzetekben is előfordul.

- **„USB 1.0: 1,5 MB/s, USB 1.1: 12 MB/s.”** A mértékegység **Mbit/s**, nem MB/s: 1,5 Mbit/s ≈ 0,19 MB/s, 12 Mbit/s = 1,5 MB/s. Ráadásul az USB 1.0 **már mindkét** sebességet (1,5 és 12 Mbit/s) ismerte, az 1.1 csak javított változat volt.
- **„EISA = Enhanced ISA.”** Helyesen **Extended ISA** (*Extended Industry Standard Architecture*).
- **„A háromvezetékes láncban mindenképpen órajel ad engedélyt.”** A források eltérő leírást adnak. A 3.2. pontban a lánc elején állandó aktív szint van. A nyertest az IN és OUT beállt állapota és a foglaltság dönti el.
- **„A PCIe-sáv két vezeték: egy jel és egy föld.”** A PCIe **differenciális** jelátvitelt használ. Egy irány egy **differenciális érpár**, egy sáv tehát **két érpár**, négy vezeték. A zajtűrés a különbségi jelből adódik.
- **„A PCIe minden eszköze ugyanazért a sínért verseng.”** A kapcsolatok pont–pont jellegűek. Több csomag azonban célozhatja ugyanazt a kimenetet, ezért a kapcsolóban szükség lehet ütemezésre.
- **„Szinkron sínen minden művelet ugyanolyan hosszú.”** A közös órajel mellett is lehetnek várakozási ciklusok. PCI-n például a két készjel együttes érvényessége kell az adatátvitelhez.
- **„Az USB interrupt átvitelben a billentyűzet magától lefoglalja a sínt.”** Az USB 2.0 gazdavezérlője rendszeresen lekérdezi a végpontot.
- **„A láncolt ütemezésben az ütemező tudja, ki kér.”** Az egyszintű láncban az ütemező csak a közös (huzalozott VAGY) kérésvonalat látja. **Ki** kapja a sínt, azt a **lánc sorrendje** dönti el: az első kérő elnyeli az engedélyt.
- **„Olvasáskor a memória a mester, mert ő küldi az adatot.”** Az olvasást a CPU vagy a DMA-vezérlő kezdeményezi. A megcímzett memória válaszol.

## Szóbeli próba

1. Mi a sín feladata? Milyen vonalcsoportokból áll? Mi a multiplexelt sín?
2. Mi a mester és a szolga? Mondj példákat! Lehet-e a memória mester? Mire jó a sínmeghajtó és a sínadóvevő?
3. Hogyan számítjuk a sín sávszélességét? Miért nem lehet egy párhuzamos sínt tetszőlegesen gyorsítani?
4. Hogyan működik egy szinkron sín? Írd le egy olvasás ciklusait! Mik a hátrányai?
5. Hogyan működik az aszinkron sín teljes kézfogása (MSYN, SSYN)? Mik az előnyei és a hátrányai?
6. Miért kell sínütemezés? Mi a különbség a centralizált és a decentralizált ütemezés között?
7. Hogyan működik az egyszintű láncolt ütemezés? Ki nyer, és mi a hátránya? Mit javít a többszintű változat?
8. Írd le a decentralizált háromvezetékes láncolt ütemezést!
9. Hogyan bővítette az EISA az ISA-t? Mitől függ, hogy hány bájt jut egy órajelciklusra?
10. Miért kellett a PCI? Számold ki a mozgóképhez szükséges sávszélességet! Hogyan zajlik egy PCI-olvasás, és hogyan ütemez a PCI?
11. Miben különbözik alapvetően a PCIe a PCI-től? Mik a rétegei? Mekkora egy PCIe 3.0 x16 kapcsolat sávszélessége?
12. Hogyan épül fel az USB fája? Ki ütemez, és miért nincs szükség a perifériák közötti mesterkiválasztásra?
13. Mik az USB átviteltípusai és keretei? Hogyan kódolja a biteket (NRZI, bitbeszúrás)?
14. Hasonlítsd össze az ISA-t, a PCI-t, a PCIe-t és az USB-t!

## Források

- [Hivatalos NETCOMP-tételsor](../../README.md#netcomp), `netcomp-2022-hu-221024020330.pdf`, NETCOMP-2022-14.
- Várady Géza, `varadygeza-szamitogeparchitechturak2.pdf`, PDF 34–41. o. (sínek, 42–46. ábra), 49–53. o. (PCI), 54–57. o. (PCIe), 58–60. o. (USB).
- Örökölt segédletek összevetésre. `14_2022.docx`, sínütemezés és síntípusok. `14_NETCOMP-2022-14.pdf`, 1–5. o. `HÁLÓ_TÉTEL_KIDOLGOZÁS.pdf`, 162–172. o., 13/B. `szarch.pdf`, 1–3. o. A lánc induló szintjére a 13/B 165–166. oldalán szereplő IN/OUT működést követjük, Várady 41. oldalán órajeles leírás szerepel.
- [Scott Mueller, Upgrading and Repairing PCs, 15. kiadás, 4. fejezet](https://ptgmedia.pearsoncmg.com/imprint_downloads/informit/que/upgrading/fifteenth_edition/book_samples/sc04_0789729741.pdf#page=127), ISA-ciklusok és adatsebesség.
- [PCI-SIG, PCI Local Bus Specification 3.0](https://0x04.net/~mwk/doc/pci/PCI%20Local%20Bus%20Specification%20Revision%203.0.pdf), 25., 43., 87–88. és 95–102. o. Készjelek, méltányos döntés és időkorlát.
- [Intel, PCI Express, elméleti adatsebesség](https://www.intel.com/programmable/technical-pdfs/683425.pdf#page=6), Gen1–3, kódolás és protokolltöbblet.
- [USB-IF, USB 2.0 Specification](https://www.usb.org/document-library/usb-20-specification), 5., 7., 8. és 9. fejezet (átviteltípusok, kódolás, tranzakciók, konfiguráció). [Microsoft, USB-végpontok és csövek](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/usb-endpoints-and-their-pipes), [USB-IF, USB4](https://www.usb.org/usb4).
