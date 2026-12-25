# NETCOMP-2022-6 – Az I/O módszerei, a DMA, a lemezfej-ütemezés és a RAID

> Ismertesse az Input/Output lehetséges módszereit az operációs rendszerekben és részletesen mutassa be a DMA működését. Ismertesse a merev lemezekről való olvasás problémáit, a fej pozicionálási stratégiáit. Ismertesse a RAID technikákat és hasonlítsa össze őket.

**A felelet váza:** az operációs rendszer I/O-feladatai, eszközök és vezérlők → hogyan éri el a CPU a vezérlő regisztereit (port- és memórialeképezés) → az átvitel módszerei: programozott, megszakításos I/O, DMA, I/O-processzor → **a DMA részletesen**: felépítés, lépések, átviteli módok, buktatók → a merevlemez felépítése és a hozzáférési idő összetevői → **lemezfej-ütemezés**: FCFS, SSTF, SCAN, C-SCAN, LOOK, C-LOOK, számpéldával → **RAID-szintek** és összehasonlításuk.

## 1. Az I/O és az operációs rendszer

Az operációs rendszer egyik fő feladata a perifériák vezérlése:

- **parancsokat ad ki** az eszközöknek,
- **kezeli a megszakításokat** és a **hibákat**,
- **egységes, eszközfüggetlen felületet** ad a programoknak. Ugyanaz a `read()` hívás működik lemezen, pendrive-on vagy hálózaton; UNIX-ban minden eszköz egy fájl, például `/dev/sda1`.

A nehézség az, hogy az eszközök nagyon különbözők: az átviteli sebességük a billentyűzet néhány bájt/s-ától a több GB/s-os NVMe SSD-ig terjed. Eltér az adategységük, a kódolásuk és a hibakezelésük is.

### 1.1 Eszközök és vezérlők

| Eszköztípus | Jellemző | Példa |
|---|---|---|
| **Blokkos** | Rögzített méretű, címezhető blokkokban tárol (szokásosan 512 B – 32 KiB). Bármelyik blokk a többitől függetlenül olvasható és írható, és lehet keresni (*seek*). | merevlemez, SSD, pendrive |
| **Karakteres** | Karakterek (bájtok) folyamát adja vagy fogadja, blokkszerkezet nélkül. Nem címezhető, keresni nem lehet benne. | billentyűzet, egér, soros port, nyomtató |
| **Egyik sem** | A határ nem éles. | óra/időzítő (csak megszakítást ad), szalag (blokkos, de az elejétől kell keresni), hálózati kártya (csomagokat ad) |

Egy I/O egység két részből áll:

- **Mechanikus rész:** maga az eszköz, például a lemezegység.
- **Elektronikus rész:** az **eszközvezérlő** (*controller*, adapter). A vezérlő például a fejről érkező bitfolyamot bájtokból álló blokká alakítja, és a **hibajavító kód** (ECC) alapján ellenőrzi.

A vezérlőnek **regiszterei** vannak:

- **parancsregiszter:** ide írja az OS, mit tegyen az eszköz,
- **állapotregiszter:** benne az állapotbitek, például kész, foglalt, hiba,
- **adatregiszter**.

Sok vezérlőnek **adatpuffere** is van, például a videokártya keretpuffere (*frame buffer*) vagy a lemezvezérlő szektorpuffere.

### 1.2 Hogyan éri el a CPU a vezérlő regisztereit?

Ez a **címzés** kérdése: hol látszanak a regiszterek. Független attól, hogy utána ki mozgatja az adatot (lásd a 2. fejezetet).

| | **Külön I/O-címtér** (*port-mapped*, izolált I/O, „I/O kapu”) | **Memórialeképezésű I/O** (*memory-mapped I/O*, MMIO) |
|---|---|---|
| Elv | Minden regiszterhez egy 8–16 bites portszám tartozik, külön címtérben. | A regiszterek és a pufferek a memória-címtér egy részén látszanak, többnyire a tetején. |
| Elérés | Külön utasítás: `IN REG, PORT` és `OUT PORT, REG`. A sínen egy jel mondja meg, hogy I/O- vagy memóriacím van rajta. | Közönséges `load`/`store`. Bármely utasítás és C-ből egy mutató is használható. |
| Védelem | Az I/O-utasítások privilegizáltak, csak kernelmódban futnak. | A lapozással: az eszköz lapjait egyszerűen nem képezzük le a felhasználói folyamatba. |
| Buktató | Assembly vagy speciális függvény kell hozzá. | Ezekre a lapokra **tiltani kell a gyorsítótárazást**, különben a CPU egy régi állapotbitet olvasna a cache-ből. |
| Példa | Intel 8086 | PDP-11, ARM, a PCIe eszközök regiszterei |

Az **x86 hibrid**. Megvannak a régi I/O-portok, a videomemória és a PCIe eszközök regiszterei viszont memórialeképezésűek.

## 2. Az I/O lebonyolításának módszerei

A módszerek történetileg egymásra épülnek. Mindegyik újabb lépés **egyre több munkát vesz le a CPU-ról**.

**Két külön döntést érdemes megkülönböztetni.** Az adatot a CPU vagy DMA viszi át. A kész állapotot lekérdezéssel vagy megszakítással észlelhetjük. A táblázat tipikus párosításokat mutat. DMA mellett is lehet lekérdezés, és egyetlen megszakítás több átvitelt is jelezhet.

| Módszer | Ki mozgatja az adatot? | Honnan tudja a CPU, hogy kész? | CPU-terhelés |
|---|---|---|---|
| **Programozott I/O** (lekérdezéses, *polling*) | a CPU, szavanként | folyamatosan olvassa az állapotbitet (**tevékeny várakozás**) | a legnagyobb |
| **Megszakításvezérelt I/O** | a CPU, szavanként | az eszköz **megszakítást** kér | közepes: nincs várakozás, de a megszakításkezelésnek ára van |
| **DMA** | a **DMA-vezérlő** | a példában egy megszakítás a **blokk végén** | kicsi: csak az elején (beállítás) és a végén |
| **I/O-csatorna, I/O-processzor** | önálló processzor | megszakítás egy egész parancssorozat végén | a legkisebb |

### 2.1 Programozott I/O és megszakításvezérelt I/O

**Programozott I/O:** a CPU kiadja a parancsot, majd **ciklusban olvassa az állapotregisztert**, amíg az eszköz el nem készül. Ezután maga másolja át a szót a memóriába.

- Egyszerű, de a CPU közben **semmi mást nem csinál**. Egy lassú eszköznél ez akár másodpercek elvesztegetését jelenti.
- Ott jó, ahol a várakozás nagyon rövid, vagy a CPU-nak úgysincs más dolga (egyszerű beágyazott rendszer).

**Megszakításvezérelt I/O:** a CPU kiadja a parancsot, a példában a szinkron olvasást kérő folyamat **blokkolódik**, és közben más folyamat fut. Amikor az eszköz kész, **megszakítást** (IRQ) kér. Ekkor:

1. a CPU elmenti a futó folyamat állapotát,
2. a megszakításvektor alapján elindítja az eszköz **megszakításkezelőjét**,
3. a kezelő nyugtázza a megszakítást a megszakításvezérlőnél (PIC/APIC),
4. átmásolja az adatot,
5. felébreszti a várakozó folyamatot.

Ha több eszköz osztozik egy megszakításvonalon, a kezelőnek végig kell kérdeznie, melyiküké a kérés.

- A példában a CPU mozgatja az adatot. Egyszavas eszközregiszternél minden szó kiválthat egy megszakítást. FIFO-puffer esetén egyetlen megszakításkor több szó is átvehető.
- Ha minden átviteli egység külön megszakítást okoz, egy 4 KiB-os blokk bájtonként **4096 megszakítás**, 32 bites szavanként 1024. Mindegyiknél le kell futnia az állapotmentésnek és a kezelőnek. Ezt a terhet szünteti meg a DMA.

```mermaid
flowchart TB
    subgraph IRQ["Megszakításvezérelt I/O"]
        direction TB
        B1["Olvasási parancs az I/O-modulnak"] --> B2["A CPU mást futtat"]
        B2 --> B3["Megszakítás: kész"]
        B3 --> B4["Kezelő: állapot ellenőrzése"]
        B4 --> B5["Szó olvasása a vezérlőből"]
        B5 --> B6["Szó írása a memóriába"]
        B6 --> B7{"Van még adat?"}
        B7 -- igen --> B1
        B7 -- nem --> B8["Folyamat felébresztése"]
    end
    subgraph PIO["Programozott I/O"]
        direction TB
        A1["Olvasási parancs az I/O-modulnak"] --> A2["Állapotregiszter olvasása"]
        A2 --> A3{"Kész?"}
        A3 -- "nem: újra olvassa<br/>(tevékeny várakozás)" --> A2
        A3 -- hiba --> A9["Hibakezelés"]
        A3 -- igen --> A4["Szó olvasása a vezérlőből"]
        A4 --> A5["Szó írása a memóriába"]
        A5 --> A6{"Van még adat?"}
        A6 -- igen --> A1
        A6 -- nem --> A7["Tovább"]
    end
```

A **megszakítás pontos**, ha a gépet jól definiált állapotban hagyja:

- az utasításszámláló (IP) egy ismert helyre mentődött,
- az előtte álló utasítások mind lefutottak,
- az utána következők egyike sem változtatott látható állapotot.

A futószalagos, sorrenden kívül végrehajtó CPU-knál ezt külön hardver biztosítja. Ha nincs ilyen hardver, a megszakítás **pontatlan**, és sok belső állapotot kell menteni.

### 2.2 I/O-csatorna és I/O-processzor

A fejlődés következő lépcsője: az I/O-modulnak **saját processzora** van. Ilyen például egy SCSI-vezérlő, vagy az IBM nagygépek csatornái, amelyek a memóriában lévő **csatornaprogramot** hajtják végre. Végül az I/O-processzor már **önálló kis számítógép** saját memóriával, például egy intelligens hálózati kártya. A CPU csak a „mit”-et adja meg, a „hogyan” teljesen a kártya dolga.

### 2.3 A folyamat szemszöge: blokkoló, nem blokkoló, aszinkron

Ez nem a hardveres módszer, hanem az, hogy a **rendszerhívás** hogyan viselkedik a hívó folyamat felé:

- **Blokkoló (szinkron):** a hívás csak akkor tér vissza, amikor az adat megvan. Közben a folyamat alszik, a CPU-t más kapja. Ez a legegyszerűbb, és ez az alapértelmezett.
- **Nem blokkoló:** a hívás azonnal visszatér azzal, ami éppen rendelkezésre áll, akár semmivel. A folyamat később újra próbálkozik, vagy `select`/`poll`/`epoll` segítségével vár egyszerre több eszközre.
- **Aszinkron:** a folyamat elindítja a műveletet és dolgozik tovább. Az OS **értesíti**, amikor az egész átvitel kész (jelzés, callback, befejezési sor, például Windows IOCP vagy Linux `io_uring`).

### 2.4 Az I/O-szoftver rétegei

```mermaid
flowchart TB
    U["<b>Felhasználói I/O-szoftver</b><br/>read() hívás, könyvtárak, spooling"]
    F["<b>Eszközfüggetlen OS-szoftver</b><br/>elnevezés, védelem, pufferelés, blokk-cache,<br/>egységes meghajtófelület, hibajelentés"]
    D["<b>Eszközmeghajtó (driver)</b><br/>regiszterek beállítása, parancs kiadása,<br/>majd blokkol a megszakításig"]
    I["<b>Megszakításkezelő</b><br/>állapot kiolvasása, meghajtó felébresztése"]
    H["<b>Hardver</b><br/>vezérlő + DMA végzi a műveletet"]
    U -- "1. I/O-kérés" --> F
    F -- "2. ha nincs a cache-ben" --> D
    D -- "3. parancs" --> H
    H -- "4. megszakítás" --> I
    I -- "5. ébresztés" --> D
    D -- "6. kész" --> F
    F -- "7. adat a folyamatnak" --> U
```

A rétegek feladata:

- **Hibakezelés:** a lehető legalacsonyabb szinten történik. A vezérlő ECC-vel javít, ha az nem megy, a meghajtó újrapróbálja. A magasabb réteg csak akkor tud a hibáról, ha alul nem oldható meg.
- **Pufferelés** (az eszközfüggetlen rétegben). Jelölje T egy blokk beolvasási idejét az eszközről, C a feldolgozás idejét, M a kernelpufferből a folyamatba másolás idejét. Egy blokkra jutó idő:
  - **Puffer nélkül:** T + C.
  - **Egyszeres puffer:** amíg a folyamat az egyik blokkot dolgozza fel, az OS már olvassa a következőt. Ez kb. max(C, T) + M.
  - **Dupla puffer:** két kernelpuffer felváltva töltődik és ürül. Ez kb. max(C, T).
  - **Körpuffer:** ha az I/O-nak hosszabb ideig is lépést kell tartania a folyamattal.
  - Mindegyik a **termelő–fogyasztó** (korlátos tároló) probléma egy esete.
- **Eszközmeghajtó:** az eszközfüggő kód. Régen belefordították a kernelbe, ma **dinamikusan betölthető modul**. Újra beléptethető (*re-entrant*) kell legyen, mert amíg egy kérésnél blokkol, újabb kérés érkezhet hozzá.

## 3. A DMA (Direct Memory Access) részletesen

### 3.1 Az alapötlet

A **közvetlen memória-hozzáférés** azt jelenti, hogy a perifériavezérlő és a memória között az adatot **nem a CPU, hanem egy külön vezérlő** (DMAC, *DMA controller*) mozgatja a rendszersínen. A CPU csak

1. **az elején** beprogramozza a DMA-vezérlőt, és
2. **a végén** kap egyetlen megszakítást.

A klasszikus példában a DMA-vezérlő egyszerű hardveres állapotgép. A következő regiszterekkel írjuk le a működését.

| Regiszter | Tartalma |
|---|---|
| **Memóriacím-regiszter** | Hova írjon vagy honnan olvasson. Átvitelenként nő. |
| **Számláló** (*byte/word count*) | Hány bájt vagy szó van még hátra. Átvitelenként csökken, 0-nál vége. |
| **Vezérlőregiszter** | Irány (eszköz → memória vagy fordítva), átviteli egység (bájt vagy szó), átviteli mód (lásd 3.4), melyik eszköz (csatorna) |
| **Állapotregiszter** | kész, hiba, melyik csatorna végzett |

Egy DMA-vezérlő több **csatornát** is kezelhet, például a klasszikus PC-s Intel 8237 négyet. Minden csatornának saját regiszterkészlete van.

```mermaid
flowchart LR
    subgraph BUS["közös rendszersín"]
        CPU["CPU"]
        DMA["DMA-vezérlő<br/>memóriacím · számláló<br/>vezérlés · állapot"]
        LV["Lemezvezérlő<br/>belső puffer + ECC"]
        MEM["Memória"]
    end
    DISK[("Lemezegység")]
    CPU -- "1. beállítja" --> DMA
    DMA -- "2. átvitelt kér" --> LV
    LV -- "3. szó a memóriába" --> MEM
    LV -. "4. nyugta" .-> DMA
    DMA -. "megszakítás,<br/>ha a számláló 0" .-> CPU
    DISK --- LV
```

### 3.2 Egy lemezblokk beolvasása lépésről lépésre

**DMA nélkül** (Tanenbaum):

1. A vezérlő bitenként beolvassa a blokkot a saját pufferébe.
2. Ellenőrzi az ECC-t.
3. Megszakítást kér.
4. Az OS egy ciklusban, **bájtonként vagy szavanként** átmásolja a blokkot a vezérlő regiszteréből a memóriába.

**DMA-val** (a számok megegyeznek az ábrákon látható számokkal):

1. **A CPU beprogramozza a DMA-vezérlőt.** Beírja a memóriacímet, a számlálót (a blokk méretét) és az irányt. Utasítja a lemezvezérlőt, hogy olvassa be a blokkot a belső pufferébe, és ellenőrizze az ECC-t. Ezután a CPU **mást futtat**.
2. Ha a puffer megtelt és az ECC rendben van, **a DMA-vezérlő átvitelt kér** a lemezvezérlőtől. Ehhez előbb **megszerzi a sínt** (lásd lent), majd a sínre teszi a memóriacímet, és jelez a lemezvezérlőnek (DACK).
3. **A lemezvezérlő egy szót a memóriába ír**, a sínen lévő címre. Számára ez egy közönséges memóriaírás.
4. **A lemezvezérlő nyugtát küld** a DMA-vezérlőnek. A DMA-vezérlő **növeli a címet és csökkenti a számlálót**.
5. Amíg a számláló nem 0, **a 2–4. lépés ismétlődik**.
6. Ha a számláló 0, a DMA-vezérlő **megszakítást kér**. Az OS-nek már nem kell másolnia, **az adat a memóriában van**.

**A sín megszerzése (busz-arbitráció).** Egy közös sínen egyszerre csak egy **sínmester** (*bus master*) lehet.

- Az eszköz a **DREQ** (*DMA request*) vonalon jelez a DMA-vezérlőnek.
- A DMA-vezérlő a **HOLD** (*bus request*) vonalon kéri a sínt a CPU-tól.
- A CPU az aktuális sínciklus végén elengedi a sínt, és **HLDA**-val (*hold acknowledge*, *bus grant*) jelzi, hogy átadta.
- A DMA-vezérlő **DACK**-kal kiválasztja az eszközt, és lebonyolítja az átvitelt.
- A végén elengedi a HOLD-ot, és a sín visszakerül a CPU-hoz.

```mermaid
sequenceDiagram
    participant CPU
    participant DMA as DMA-vezérlő
    participant LV as Lemezvezérlő
    participant MEM as Memória
    CPU->>DMA: 1. cím, számláló, irány
    CPU->>LV: parancs: blokk a pufferbe
    Note over CPU: közben más folyamat fut
    Note over LV: beolvasás, ECC-ellenőrzés
    LV->>DMA: DREQ: kész az adat
    DMA->>CPU: HOLD: sínkérés
    CPU-->>DMA: HLDA: sín átadva
    loop amíg a számláló > 0
        DMA->>LV: 2. DACK + cím a sínen
        LV->>MEM: 3. egy szó a pufferből
        LV-->>DMA: 4. nyugta
        Note over DMA: cím + 1, számláló − 1
    end
    DMA->>CPU: megszakítás: kész
    Note over CPU: az adat már a memóriában
```

### 3.3 Miért kell puffer a vezérlőben?

- **Ellenőrzés:** az átvitel előtt a vezérlő ellenőrizheti az ECC-t, így hibás adat nem kerül a memóriába.
- **Időzítés:** ha a lemez olvasása elindult, a bitek **állandó sebességgel jönnek**, akár kész a vezérlő, akár nem. Ha a vezérlő közvetlenül a memóriába írna, minden szónál meg kellene szereznie a sínt. Ha a sín éppen foglalt, a következő bájt elveszne. A pufferből viszont akkor lehet a memóriába írni, amikor a sín szabad.

### 3.4 Átviteli módok

| Mód | Működés | Hatás a CPU-ra |
|---|---|---|
| **Egyszavas mód, cikluslopás** (*single transfer, cycle stealing*) | A DMA-vezérlő minden szóhoz külön megszerzi a sínt, egy sínciklusra „ellopja” a CPU-tól, majd visszaadja. | A CPU csak elszórt ciklusokra lassul, közben dolgozik. |
| **Blokkos mód, burst** (*block/burst mode*) | A DMA-vezérlő megszerzi a sínt, és **a teljes blokkot** (vagy egy burstnyit) egyben átviszi, csak utána adja vissza. | Leggyorsabb átvitel, de a CPU addig nem fér a sínhez. A cache-ből dolgozva ez kevésbé zavarja. |
| **Átlátszó mód** (*transparent*) | Csak akkor visz át, amikor a CPU éppen nem használja a sínt. | A CPU-t egyáltalán nem lassítja, viszont az átvitel lassú és bonyolultan vezérelhető. |

Ki írja a memóriába az adatot?

- **Egyciklusú DMA** (*fly-by*): az eszköz közvetlenül a memóriába ír, a DMA-vezérlő csak a címet adja. Ez a fenti lemezpélda.
- **Kétciklusú DMA** (*flow-through*): a DMA-vezérlő előbb beolvassa a szót a saját regiszterébe, majd kiírja. Lassabb, de így **memória → memória** másolás is lehetséges.

### 3.5 Harmadik feles DMA és sínmester eszközök

- **Harmadik feles** (*third-party*) DMA: egy központi DMA-vezérlő dolgozik az eszköz helyett. Ilyen a klasszikus 8237 az ISA sínen, ma a beágyazott mikrovezérlők DMA-egysége.
- **Saját DMA** (*first-party*, *bus mastering*): ma a PCI/PCIe eszközök (hálózati kártya, NVMe SSD, GPU) **maguk válnak sínmesterré**, saját DMA-motorjuk van.
  - A meghajtó a memóriában **leírólistát** (*descriptor ring*) készít: melyik címre hány bájt menjen.
  - Az eszköz ezt maga dolgozza fel. Így egy átvitel több, nem összefüggő memóriadarabot is kitölthet (**scatter-gather**).

### 3.6 Előnyök, hátrányok, buktatók

**Előnyök**

- A CPU **tehermentesül**: blokkonként egy megszakítás, nem szavanként.
- A CPU és az I/O **párhuzamosan** dolgozik. Ez a multiprogramozás egyik alapja.
- Nagy, folyamatos átviteli sebesség.

**Hátrányok és buktatók**

- **Versengés a sínért:** a DMA-átvitel alatt a CPU memóriaelérései várhatnak. Több DMA-eszköz egymással is verseng.
- **Gyorsítótár-koherencia:** a DMA a memóriát írja, a CPU cache-ében pedig régi adat lehet. Erre két megoldás van:
  - a hardver figyeli (*snooping*) és érvényteleníti a cache-sorokat,
  - nem koherens rendszeren a meghajtó a DMA-kezelő felületen át, az adatirány szerint szinkronizál. Írás előtt az eszköznek látnia kell a CPU adatait, beolvasás után a CPU-nak az eszköz eredményét.
- **Melyik cím kerül a vezérlőbe?** A meghajtó a pufferhez az eszköz számára használható **DMA-címet** kér. Ez egyszerű gépen megegyezhet a fizikai címmel, IOMMU mellett eltérhet tőle. A CPU virtuális mutatóját nem lehet egyszerűen beírni. A leképezésnek és a mögötte lévő memóriának az átvitel végéig érvényesnek kell maradnia. Közvetlenül használt, lapozható felhasználói puffernél ehhez a lapok rögzítése (*pinning*) is szükséges lehet.
- **Biztonság:** egy rosszindulatú DMA-képes eszköz bármit olvashatna a memóriából (DMA-támadás, például Thunderboltra dugott eszközzel). Ez ellen az **IOMMU** véd: az eszköz is csak a neki leképezett címeket érheti el.
- **Kis átvitel.** A beállítás költsége meghaladhatja a nyereséget. Ha például csak egy állapotregiszter értékére van szükség, egyszerűbb közvetlenül kiolvasni.

## 4. A merevlemez és az olvasás problémái

### 4.1 Felépítés

```mermaid
erDiagram
    MEREVLEMEZ ||--|{ LEMEZTANYER : "tartalmaz"
    LEMEZTANYER ||--|{ FELULET : "1-2 oldal"
    FELULET ||--|| FEJ : "olvassa, írja"
    FEJMOZGATO_KAR ||--|{ FEJ : "együtt mozgatja"
    FELULET ||--|{ SAV : "koncentrikus körök"
    CILINDER ||--|{ SAV : "azonos sugarú sávok"
    SAV ||--|{ SZEKTOR : "felosztva"
    MEREVLEMEZ {
        int fordulatszam "5400-15000 rpm"
    }
    SAV {
        int sorszam "0 = legkülső"
    }
    SZEKTOR {
        int sorszam "1-től"
        int meret "512 B vagy 4 KiB"
    }
```

- A **lemeztányérok** közös tengelyen, **állandó szögsebességgel** forognak (5400–15 000 rpm). Mindkét oldalukon mágneses réteg van.
- Felületenként egy **író-olvasó fej** van. A fejek **közös karon** mozognak, ezért egyszerre mindegyik ugyanazon a sugáron áll. Az egymás alatti, azonos sugarú sávok együtt alkotnak egy **cilindert**. Ha az adat egy cilinderen belül van, a fej mozgatása nélkül olvasható.
- A fej néhány nanométeres **légpárnán** lebeg. Egy porszem is fejütközést okozhat, ezért a lemezt tisztatérben szerelik.
- A **sáv** (*track*) **szektorokra** oszlik. A szektor a lemez legkisebb címezhető egysége: hagyományosan 512 bájt, az *Advanced Format* lemezeken 4 KiB. Fejléc, ECC és szektorközi rés is tartozik hozzá.
- **Zónás rögzítés** (ZBR, *zoned bit recording*): a külső sávok hosszabbak, ezért **több szektor** fér rájuk. Állandó szögsebességnél a külső sávok gyorsabban haladnak el a fej alatt, így **kívül nagyobb az átviteli sebesség**, nagyjából kétszerese a belsőnek.
- **Címzés:**
  - **CHS** (cilinder, fej, szektor): a régi BIOS-korlát 1024 × 255 × 63 × 512 B ≈ 8,4 GB volt.
  - **LBA** (*Logical Block Addressing*): a szektorok sorfolytonosan számozva. A 28 bites ATA-cím 137 GB-ig, a 48 bites 128 PiB-ig ér. Az MBR partíciós tábla 32 bites címei 2 TiB-ig, ezért kell a nagy lemezekhez GPT.
  - A mai lemez **elrejti a valódi geometriáját**: kifelé csak LBA-számokat mutat.

### 4.2 Mennyi ideig tart egy blokk beolvasása?

```mermaid
flowchart LR
    Q["Várakozás a sorban<br/>(más kérések előtte)"] --> S["Keresés (seek)<br/>fej a cilinderre<br/>átl. 3–10 ms"]
    S --> R["Forgási késleltetés<br/>szektor a fej alá<br/>átl. fél fordulat"]
    R --> T["Átvitel<br/>a fej alatt<br/>µs-ok"]
    T --> D["DMA a memóriába,<br/>megszakítás"]
```

$$T_{\text{kérés}} = T_{\text{várakozás}} + \underbrace{T_{\text{keresés}} + T_{\text{forgás}}}_{\text{pozicionálás}} + T_{\text{átvitel}}, \qquad T_{\text{forgás}} \approx \frac{1}{2r}, \qquad T_{\text{átvitel}} = \frac{b}{rN}$$

ahol *r* a fordulatszám (fordulat/s), *b* az átvitt bájtok száma, *N* a bájtok száma egy sávon.

- **Keresési idő** (*seek time*): a fej sugárirányú mozgatása a jó cilinderre. Gyorsítás, fékezés és beállás. Átlagosan 3–10 ms, szomszédos sávra 1 ms alatt. **Ez a domináns tag.**
- **Forgási késleltetés** (*rotational latency*): a fej már a sávon van, de meg kell várni, amíg a keresett szektor alá fordul. Átlagosan **fél fordulat**.

| Fordulatszám | Egy fordulat | Átlagos forgási késleltetés |
|---|---|---|
| 5400 rpm | 11,1 ms | 5,6 ms |
| 7200 rpm | 8,3 ms | 4,2 ms |
| 10 000 rpm | 6,0 ms | 3,0 ms |
| 15 000 rpm | 4,0 ms | 2,0 ms |

- **Átviteli idő:** egy 512 bájtos szektor 20–40 MB/s mellett **13–26 µs**, mai lemezeken még kevesebb.

**Számpélda – miért ez a fő probléma?** Egy 7200 rpm-es lemez átlagos keresési ideje 9 ms, folyamatos átviteli sebessége 150 MB/s. Egy véletlen helyen lévő 4 KiB-os blokk:

- 9 ms keresés + 4,17 ms forgás + 0,03 ms átvitel ≈ **13,2 ms**,
- ez kb. **76 kérés/s** (IOPS),
- és csak **≈ 0,31 MB/s**.

Ugyanez a lemez egymás utáni blokkokat 150 MB/s-mal olvas, **közel 500-szor gyorsabban**. A lemezidő túlnyomó részét tehát a **mechanikus pozicionálás** viszi el, nem az átvitel. Ezért számít ennyire:

- **a kérések sorrendje:** ezt a lemezfej-ütemező dönti el (5. fejezet),
- **az adatok elhelyezése a lemezen:** ez a fájlrendszer dolga, a töredezettség például növeli a keresések számát.

### 4.3 További problémák

- **Szektor-fésülés** (*interleaving*, közéillesztés): régen a vezérlő nem tudta elég gyorsan feldolgozni és továbbadni a szektort. Mire kész lett, a következő szektor már elfordult a fej alól, és **egy teljes fordulatot** kellett várni. Ezért a logikailag egymást követő szektorokat fizikailag egy vagy két szektornyi kihagyással helyezték el. **A mai lemezek ezt nem használják**: egyszerre beolvassák az egész sávot a vezérlő gyorsítótárába (*track buffer*, előreolvasás).
- **A geometria rejtett:** az OS csak LBA-számokat lát. A zónák és az áthelyezett hibás szektorok miatt a „közeli LBA = közeli cilinder” feltevés csak **közelítés**. Ezért a modern lemez **maga is átrendezi** a kéréseket a saját sorában, mert ő ismeri a valódi geometriát és a forgási helyzetet:
  - SATA-n **NCQ** (*Native Command Queuing*), legfeljebb 32 parancs,
  - SCSI/SAS-on **TCQ**.
- **Hibák** és kezelésük (a lemezmeghajtó és a vezérlő dolga):

| Hiba | Példa | Kezelés |
|---|---|---|
| Programozási hiba | nem létező szektor vagy cilinder kérése | A vezérlő ellenőrzi a paramétereket, és hibát jelez. |
| Átmeneti ECC-hiba | porszem a fej alatt | A művelet újrapróbálása. |
| Tartós ECC-hiba | fizikailag sérült blokk | **Hibás blokként** megjelölni és kerülni. A vezérlő a **tartalék szektorok** egyikére képezi le (*sector sparing*), vagy eltolja utána a szektorokat (*slipping*). |
| Keresési hiba | a 6. cilinderre küldött fej a 7.-re áll | A vezérlő **újrakalibrál** (*recalibrate*): a fejet a 0. cilinderre viszi, és onnan újra számol. |
| Vezérlőhiba | a vezérlő nem fogad parancsot | A vezérlő **visszaállítása** (*reset*). |

- **SSD-n** a fenti mechanikus problémák **nincsenek**: nincs fej és nincs forgás, a véletlen és a soros olvasás közel azonos sebességű. Ezért SSD-n a lemezfej-ütemezés szerepe kicsi. Linuxon gyakran `none` vagy `mq-deadline` az ütemező. Az SSD-nek más gondjai vannak: blokkonkénti törlés, TRIM, kopáskiegyenlítés.

## 5. Lemezfej-ütemezés (a fej pozicionálási stratégiái)

Egy lemezhez egyszerre sok kérés érkezhet. A meghajtó **várakozási sort** tart fenn, és minden kérés befejezésekor eldönti, melyik legyen a következő. A célok **ellentmondanak egymásnak**:

- **átbocsátás:** kevés fejmozgás, sok kérés másodpercenként,
- **átlagos válaszidő** és annak **szórása:** kiszámíthatóság,
- **méltányosság:** egyetlen kérés se éhezzen ki.

### 5.1 Az algoritmusok

- **FCFS / FIFO** (*First Come, First Served*): a kéréseket érkezési sorrendben szolgálja ki.
  - Méltányos, nincs éheztetés.
  - Sok folyamatnál viszont **véletlenszerű** fejmozgást ad: nagy összes elmozdulás, kis átbocsátás.
- **SSTF** (*Shortest Seek Time First*): mindig a **jelenlegi fejpozícióhoz legközelebbi** kérést szolgálja ki.
  - Az összes elmozdulás jóval kisebb.
  - Sűrű terhelésnél viszont a fej **a lemez közepe körül marad**, és a **szélső cilinderek kérései kiéhezhetnek**. A méltányosság sérül.
  - Ez a CPU-ütemezésben az SJF megfelelője.
- **SCAN, lift algoritmus** (*elevator*): a fej **az egyik végtől a másikig** halad, és az útba eső kéréseket szolgálja ki. **A lemez széléig** megy, ott irányt vált. Egy irányjelző bit (FEL/LE) tárolja az irányt.
  - Nincs éheztetés.
  - Az összes elmozdulásnak van felső korlátja: körönként legfeljebb a cilinderszám kétszerese.
  - Hátránya: a középső cilinderek kétszer olyan gyakran kerülnek sorra, mint a szélsők. Egy éppen elhagyott szélső kérés majdnem két teljes utat vár.
- **C-SCAN** (*Circular SCAN*): csak **egy irányban** szolgál ki. A végére érve a fej **visszaugrik a lemez elejére**, és a visszaút alatt nem szolgál ki. A lemezt körnek tekinti, ezért **egyenletesebb a várakozási idő**.
- **LOOK** és **C-LOOK:** a SCAN és a C-SCAN gyakorlati változatai. A fej **csak az adott irány utolsó kéréséig** megy, nem a lemez széléig. A C-LOOK a legtávolabbi kéréshez ugrik vissza. Tanenbaum „lift” algoritmusa valójában ilyen.
- **N-lépéses SCAN:** a sort N méretű adagokra bontják, és mindig csak a lezárt adagot pásztázzák. Az **FSCAN** esetén két sor van, és a pásztázás alatt érkező kérések a másikba kerülnek. Így az újonnan érkező kérések nem tudják a fejet „egy helyben tartani”.
- **Határidős ütemezők** (például Linux *deadline*): alapvetően rendezett, pásztázó sorrend. Minden kérésnek azonban **határideje** is van, és a lejárt kérés előrébb kerül. Így korlátos a késés.

```mermaid
flowchart TB
    K["Egy kérés kiszolgálva"] --> Q{"Van várakozó kérés<br/>az aktuális irányban?"}
    Q -- igen --> N["A legközelebbi kérés<br/>ebben az irányban"]
    N --> K
    Q -- nem --> V{"Melyik változat?"}
    V -- SCAN --> E["Fej a lemez széléig,<br/>majd irányváltás"]
    V -- LOOK --> L["Azonnali irányváltás"]
    V -- "C-SCAN" --> C1["Fej a széléig, ugrás a túlsó szélre,<br/>az irány nem változik"]
    V -- "C-LOOK" --> C2["Ugrás a túlsó oldal legtávolabbi<br/>kéréséhez, az irány nem változik"]
    E --> K
    L --> K
    C1 --> K
    C2 --> K
```

### 5.2 Számpélda

A lemezen 200 cilinder van (0–199). A fej az **53.** cilinderen áll, a várakozási sor érkezési sorrendben: **98, 183, 37, 122, 14, 124, 65, 67**. A SCAN és a LOOK a 0 felé indul, a C-változatok felfelé. (Silberschatz klasszikus példája, az előadás ábrái is ezt használják.)

| Algoritmus | Kiszolgálási sorrend | Összes fejmozgás |
|---|---|---|
| **FCFS** | 98, 183, 37, 122, 14, 124, 65, 67 | **640** cilinder |
| **SSTF** | 65, 67, 37, 14, 98, 122, 124, 183 | **236** |
| **SCAN** (lefelé) | 37, 14, *(0)*, 65, 67, 98, 122, 124, 183 | **236** |
| **LOOK** (lefelé) | 37, 14, 65, 67, 98, 122, 124, 183 | **208** |
| **C-SCAN** (felfelé) | 65, 67, 98, 122, 124, 183, *(199 → 0)*, 14, 37 | 183 + 199 visszaugrás = **382** |
| **C-LOOK** (felfelé) | 65, 67, 98, 122, 124, 183, *(→ 14)*, 37 | 153 + 169 visszaugrás = **322** |

Az előadás ábráján „SCAN – 208 cilinder” szerepel. Ez szigorú értelemben **LOOK**, mert a fej nem megy le a 0. cilinderig. A SCAN pontosan 236 lenne.

A C-változatok összege azért nagyobb, mert a hosszú visszaugrást is beszámoltuk. Ez egyetlen gyors mozdulat, kiszolgálás nélkül. A C-változatok célja nem a kisebb összeg, hanem az **egyenletesebb várakozási idő**.

A fej útja a kiszolgálás során (vízszintesen a lépések, függőlegesen a cilinder):

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2b6cb0"
---
xychart-beta
    title "FCFS – 640 cilinder: cikázik a lemezen"
    x-axis ["start", "1", "2", "3", "4", "5", "6", "7", "8"]
    y-axis "cilinder" 0 --> 199
    line [53, 98, 183, 37, 122, 14, 124, 65, 67]
```

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2b6cb0"
---
xychart-beta
    title "SSTF – 236 cilinder: mindig a legközelebbi"
    x-axis ["start", "1", "2", "3", "4", "5", "6", "7", "8"]
    y-axis "cilinder" 0 --> 199
    line [53, 65, 67, 37, 14, 98, 122, 124, 183]
```

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2b6cb0"
---
xychart-beta
    title "LOOK – 208 cilinder: egy le-, egy felfelé pásztázás"
    x-axis ["start", "1", "2", "3", "4", "5", "6", "7", "8"]
    y-axis "cilinder" 0 --> 199
    line [53, 37, 14, 65, 67, 98, 122, 124, 183]
```

**Ellenőrző példa az örökölt jegyzetből (Tanenbaum).** A lemezen 40 cilinder van, a fej a 11.-en áll, a sor: 1, 36, 16, 34, 9, 12.

- **FCFS:** 111 cilinder.
- **SSTF:** 12, 9, 16, 1, 34, 36 → 61 cilinder.
- **Lift felfelé** (szigorúan véve LOOK): 12, 16, 34, 36, 9, 1 → 60 cilinder.

### 5.3 Összehasonlítás

| Algoritmus | Átbocsátás | Válaszidő szórása | Éheztetés | Megjegyzés |
|---|---|---|---|---|
| FCFS | kicsi | kicsi (de nagy átlag) | nincs | csak kis terhelésnél jó |
| SSTF | nagy | **nagy** | **lehetséges** | jó átlag, de nem méltányos |
| SCAN / LOOK | nagy | közepes | nincs | jó általános választás |
| C-SCAN / C-LOOK | nagy | **kicsi** | nincs | egyenletes kiszolgálás nagy terhelésnél |
| N-lépéses SCAN, FSCAN, deadline | nagy | korlátos | nincs | „ragadós” kérések és határidők ellen |

Kis terhelésnél, amikor a sorban legfeljebb egy kérés vár, **mindegyik algoritmus FCFS-ként viselkedik**. Az ütemezés csak nagy terhelésnél számít.

### 5.4 Egyéb módszerek a kiszolgálási idő csökkentésére

- **Az összetartozó adatok egymás mellett:** egy fájl blokkjai egymás után, egy cilinderen belül, a metaadat az adat közelében. Ide tartozik a töredezettségmentesítés is.
- **A leggyakrabban használt adatok a középső cilindereken:** onnan a legkisebb az átlagos keresési távolság bármelyik másik kéréshez.
- **Lemezgyorsítótár** (*disk cache*, *buffer cache*): a gyakran használt blokkok másolata a **RAM-ban**, így az ismételt olvasáshoz nem kell lemezművelet.
- **Egyszerre több blokk olvasása és írása:** előreolvasás, írások összegyűjtése és rendezett kiírása.
- **Adattömörítés:** kevesebb bájtot kell átvinni.

## 6. RAID

### 6.1 Alapfogalmak

A **RAID** (*Redundant Array of Inexpensive Disks*) Patterson, Gibson és Katz 1988-as cikkéből ered. Később *Independent* lett a betűszó I-je. A RAID **több fizikai lemezből egyetlen logikai (virtuális) lemezt** épít. Az OS ezt egy közönséges lemeznek látja, **nem kell új interfész**. A cikk az egy nagy, drága lemez (**SLED**, *Single Large Expensive Disk*) olcsó alternatívájaként javasolta.

**Céljai:**

1. **nagy logikai lemez**,
2. **hibatűrés** redundanciával: egy vagy több lemez kiesése ne okozzon adatvesztést,
3. **nagyobb sebesség** a párhuzamos olvasással és írással.

A szintek **nem fejlődési vagy minőségi sorrendet** jelölnek, hanem különböző megoldásokat. A cikk az 1–5. szintet definiálta. Később jött a 0 (redundancia nélküli csíkozás) és a 6.

**Építőkövek**

- **Csíkozás** (*striping*): a logikai lemezt **csíkokra** (*strip*, a blokknál nagyobb egység, például 64 KiB) osztjuk, és ezeket **felváltva** tesszük a lemezekre. Egy nagy kérés több lemezt dolgoztat párhuzamosan, sok kis kérés pedig eloszlik a lemezek között.
- **Tükrözés** (*mirroring*): minden adat két (vagy több) lemezen.
- **Paritás:** a csíkok bitenkénti **XOR**-ja. Ha egy lemez kiesik, a hiányzó adat a többi XOR-jaként kiszámolható:

$$P = D_1 \oplus D_2 \oplus D_3 \quad\Rightarrow\quad D_2 = D_1 \oplus D_3 \oplus P$$

  Számpélda: D1 = 1011, D2 = 0110, D3 = 1100 → P = **0001**. Ha D2 kiesik: 1011 ⊕ 1100 ⊕ 0001 = **0110**. ✔

  A paritás csak **ismert helyű** hibát (törlést) javít. Tudni kell, melyik lemez esett ki, ezt a lemez jelzi. Egy csendben sérült bitnél a paritás csak annyit mutat, hogy valami nem stimmel, de azt nem, hogy hol.
- **Tartalék lemez** (*hot spare*) és **újraépítés** (*rebuild*): ha egy lemez kiesik, a vezérlő a tartalékra automatikusan visszaszámolja a tartalmát. Az újraépítés alatt a tömb **sérült** (*degraded*) módban fut: lassabb, és nincs (vagy csökkent) a védelme.
- **Megvalósítás:**
  - **hardveres:** RAID-vezérlőkártya, saját processzorral és gyakran akkumulátoros írási gyorsítótárral,
  - **szoftveres:** az OS végzi, például Linux `mdadm`, Windows Storage Spaces, ZFS. Ez ma egyre gyakoribb, mert a CPU bőven elbírja a paritásszámítást.

**A RAID nem mentés!** A redundáns szintek meghatározott számú lemez kiesését viselik el. A RAID 0 ezt sem biztosítja. A véletlen törlés, a zsarolóvírus, a fájlrendszer-hiba vagy a tűz ellen nem: a törlés azonnal minden lemezre „tükröződik”.

### 6.2 A RAID-szintek

A táblázatokban az oszlopok a lemezek, a sorok a csíkok. *A1, A2…* adatcsíkok, *P* és *Q* paritáscsíkok.

**RAID 0 – csíkozás redundancia nélkül**

| Lemez 0 | Lemez 1 | Lemez 2 |
|---|---|---|
| A1 | A2 | A3 |
| A4 | A5 | A6 |

- Kapacitás: **n × C**, teljes. Olvasás és írás ideális esetben **n-szeres** sebességű.
- **Nincs hibatűrés.** Bármelyik lemez kiesése az **egész tömb** adatvesztését jelenti, és a kiesés esélye a lemezek számával nő. Ha egy lemez éves meghibásodási valószínűsége 3%, akkor 4 lemeznél a tömbé 1 − 0,97⁴ ≈ **11,5%**.
- Ideiglenes adatokhoz, videóvágáshoz, gyorsítótárnak jó.
- **Nem azonos** az egyszerű összefűzéssel (JBOD, *spanning*), ahol a lemezek egymás után töltődnek, és nincs párhuzamosság.

**RAID 1 – tükrözés**

| Lemez 0 | Lemez 1 |
|---|---|
| A1 | A1 |
| A2 | A2 |

- Kapacitás: **egy lemeznyi**, kétlemezes tükörnél a nyers kapacitás fele.
- **Olvasás** gyorsabb, mert bármelyik példányból olvashat, és két kérés párhuzamosan mehet. **Írás** egy lemez sebességével megy, mindkét lemezre.
- n lemezes tükör **n − 1** lemez kiesését is túléli. Egyszerű, gyors újraépítés (csak másolás), de **drága**.

**RAID 2 – bitszintű csíkozás Hamming-kóddal**

- A biteket csíkozza a lemezekre, és külön lemezeken **Hamming-kódot** tárol, a memóriák ECC-jéhez hasonlóan. Például 4 adatlemezhez 3 ECC-lemez tartozik.
- A lemezek forgását szinkronizálni kell.
- **Elavult**, nem használják: a lemezek ma szektoronként saját ECC-t tárolnak, a kiesett lemezt pedig maguk jelzik, így elég egy paritáslemez.

**RAID 3 – bájtszintű csíkozás, külön paritáslemezzel**

- Kis (bájtnyi) csíkok, egy dedikált paritáslemez. Az adatműveletben a szinkronban forgó **adatlemezek** együtt vesznek részt. Ép tömb normál olvasásához a paritásra nincs szükség.
- Nagy, soros átvitelnél (például videó) gyors. Viszont **egyszerre csak egy kérést** tud kiszolgálni, mert minden kérés az összes lemezt lefoglalja.
- Ma ritka.

**RAID 4 – blokkszintű csíkozás, külön paritáslemezzel**

| Lemez 0 | Lemez 1 | Lemez 2 | Lemez 3 (paritás) |
|---|---|---|---|
| A1 | A2 | A3 | P(A) |
| B1 | B2 | B3 | P(B) |

- Nagy csíkok: egy kis olvasás **egyetlen lemezt** érint, így több független olvasás párhuzamosan mehet.
- **Minden írás** módosítja a paritást, ezért a **paritáslemez szűk keresztmetszet**. Az írás nem párhuzamosítható, a lemezek terhelése egyenetlen.

**RAID 5 – blokkszintű csíkozás, elosztott (körbeforgó) paritással**

| Lemez 0 | Lemez 1 | Lemez 2 | Lemez 3 |
|---|---|---|---|
| A1 | A2 | A3 | **P(A)** |
| B1 | B2 | **P(B)** | B3 |
| C1 | **P(C)** | C2 | C3 |
| **P(D)** | D1 | D2 | D3 |

- A RAID 4 javítása: a paritás **csíkonként más lemezre** kerül, így nincs kitüntetett paritáslemez, és a terhelés egyenletes.
- **Legalább 3 lemez** kell. Kapacitás: **(n − 1) × C**. **Egy lemez** kiesését viseli el.
- Sok független olvasás szétosztható a lemezek között. A **kis írás** viszont drága, mert a paritást is frissíteni kell (*read-modify-write*): egy logikai írás **4 fizikai I/O** (lásd az ábrát).
- Sérült módban minden olvasás, amely a kiesett lemezt érintené, **az összes többi lemez** olvasásával jár.
- Az újraépítés alatt egy **második hiba** (vagy egy olvashatatlan szektor a maradék lemezeken) **adatvesztést** okoz. Nagy lemezeknél az újraépítés órákig vagy napokig tart, ezért ez valós kockázat.
- Áramszünetnél a csík és a paritás közötti eltérés („írási lyuk”, *write hole*) ellen akkumulátoros vezérlő-gyorsítótár vagy napló véd.

```mermaid
flowchart LR
    W["Logikai írás:<br/>D1 helyére D1'"] --> R1["1. régi D1 olvasása"]
    W --> R2["2. régi P olvasása"]
    R1 --> X["P' = P ⊕ D1 ⊕ D1'"]
    R2 --> X
    X --> W1["3. D1' írása"]
    X --> W2["4. P' írása"]
```

Számpélda az előző értékekkel: D1 = 1011 helyére D1' = 0011 kerül. Ekkor P' = 0001 ⊕ 1011 ⊕ 0011 = **1001**, és valóban 0011 ⊕ 0110 ⊕ 1100 = 1001. A többi adatcsíkot (D2, D3) nem kellett elolvasni.

**RAID 6 – kettős elosztott paritás**

| Lemez 0 | Lemez 1 | Lemez 2 | Lemez 3 |
|---|---|---|---|
| A1 | A2 | **P(A)** | **Q(A)** |
| B1 | **P(B)** | **Q(B)** | B2 |
| **P(C)** | **Q(C)** | C1 | C2 |
| **Q(D)** | D1 | D2 | **P(D)** |

- Csíkonként **két független paritás**. A *P* a szokásos XOR, a *Q* egy másik kód, tipikusan Reed–Solomon (Galois-test fölötti súlyozott összeg). Két egyenletből két ismeretlen, vagyis **bármely két lemez** kiesése javítható.
- **Legalább 4 lemez** kell. Kapacitás: **(n − 2) × C**. Egy kis írás **6 fizikai I/O**: 3 olvasás (adat, P, Q) és 3 írás.
- **Nagy kapacitású lemezeknél előnyös lehet**: a hosszú újraépítés alatt is marad egy lemeznyi védelem.

**Egymásba ágyazott szintek: RAID 10 és RAID 01**

- **RAID 10 (1+0):** előbb **tükrözünk** (párok), majd a párokat **csíkozzuk**.
- **RAID 01 (0+1):** előbb **csíkozunk** (két RAID 0 tömb), majd a két tömböt **tükrözzük**.

Mindkettő legalább 4 lemez, a kapacitás n × C / 2, a sebesség azonos. **A hibatűrés viszont nem**:

```mermaid
flowchart TB
    subgraph R01["RAID 01: tükrözött csíkok"]
        direction TB
        M["RAID 1 tükrözés"] --> SA["RAID 0 csík A – leállt"]
        M --> SB["RAID 0 csík B – egyedül viszi"]
        SA --> E1[("L1 ✗ hibás")]
        SA --> E2[("L2 – már nem számít")]
        SB --> E3[("L3 – ez nem eshet ki")]
        SB --> E4[("L4 – ez nem eshet ki")]
    end
    subgraph R10["RAID 10: csíkozott tükörpárok"]
        direction TB
        S["RAID 0 csíkozás"] --> M1["RAID 1 tükör"]
        S --> M2["RAID 1 tükör"]
        M1 --> D1[("L1 ✗ hibás")]
        M1 --> D2[("L2 – ez nem eshet ki")]
        M2 --> D3[("L3 – kieshet")]
        M2 --> D4[("L4 – kieshet")]
    end
    classDef bad fill:#f8d7da,stroke:#c0392b,color:#000
    classDef crit fill:#fff3cd,stroke:#b7950b,color:#000
    classDef ok fill:#d4edda,stroke:#1e8449,color:#000
    class D1,E1,SA bad
    class D2,E3,E4 crit
    class D3,D4,E2 ok
```

Négy lemeznél tegyük fel, hogy az újraépítés előtt még egy lemez kiesik, és a három megmaradt lemez bármelyike azonos eséllyel hibásodik meg. Ekkor a második hibát így viseli el a tömb.

- **RAID 10:** csak az 1 tükörtárs kiesése végzetes, a túlélés esélye **2/3**.
- **RAID 01:** egy kiesés az egész A csíkot leállítja, így a B oldal mindkét lemeze kritikus. A túlélés esélye csak **1/3**.

A RAID 10 újraépítése is olcsóbb, mert csak egy lemezt kell másolni. **Ezért a RAID 10 a jobb választás.**

- Hasonlóan épül a **RAID 50** (RAID 5 tömbök csíkozva) és a **RAID 60**.
- A **RAID 7** nem szabványos szint, hanem egy cég saját, gyorsítótáras, beágyazott processzoros megoldásának márkaneve.

### 6.3 Összehasonlítás

*n* lemez, egyenként *C* kapacitással. Az olvasási szorzók sok független kérés elméleti felső becslései. Egyetlen blokk olvasása nem lesz ennyiszer gyorsabb. A kis írás költségét gyorsítótár nélküli, részleges csíkfrissítésre adjuk meg. Teljes csík írásakor az új adatokból közvetlenül képezhető a paritás. Az utolsó oszlop 4 darab 4 TB-os lemezzel számol.

| Szint | Min. lemez | Hasznos kapacitás | Hibatűrés | Olvasás | Kis írás ára | Tipikus használat | 4 × 4 TB |
|---|---|---|---|---|---|---|---|
| **0** | 2 | n·C | **0** lemez | n× | 1 I/O | ideiglenes adat, gyorsítótár | 16 TB |
| **1** | 2 | C (kétlemezes tükörnél n·C/2) | n − 1 | akár n× | n írás (egyidejűleg) | rendszerlemez, kis szerver | 4 TB (4-es tükör) |
| **2** | kódfüggő | k·C, ha k adatlemez van | egyszeres hibajavítás | soros: gyors | kódfüggő | pl. 4 adat + 3 ellenőrző lemez | — |
| **3** | 3 | (n−1)·C | 1 | soros: gyors, egyszerre 1 kérés | minden lemez | elavult, régen videó | 12 TB |
| **4** | 3 | (n−1)·C | 1 | (n−1)× | 4 I/O, paritáslemez-torlódás | ritka (NetApp WAFL) | 12 TB |
| **5** | 3 | (n−1)·C | 1 | ≈ n× | **4 I/O** | fájlszerver, olvasásközpontú | 12 TB |
| **6** | 4 | (n−2)·C | **2** | ≈ n× | **6 I/O** | nagy lemezek, archívum, NAS | 8 TB |
| **10** | 4 | n·C / 2 | 1 biztosan, párokként akár n/2 | n× | 2 I/O | adatbázis, virtualizáció | 8 TB |
| **01** | 4 | n·C / 2 | 1 biztosan | n× | 2 I/O | kerülendő, a RAID 10 jobb | 8 TB |

Az előadás összegzése egy „háromszög”. **Megbízhatóság** (1, 5, 6, 10), **teljesítmény** (0, 1, 10) és **alacsony költség** (0, 5) közül **egyszerre legfeljebb kettőt** kaphatunk meg:

- a RAID 10 megbízható és gyors, de drága,
- a RAID 5 megbízható és olcsó, de lassan ír,
- a RAID 0 gyors és olcsó, de nem véd.

```mermaid
flowchart LR
    Q0{"Kell hibatűrés?"} -- nem --> R0["RAID 0"]
    Q0 -- igen --> Q1{"Csak 2 lemez van?"}
    Q1 -- igen --> R1["RAID 1"]
    Q1 -- nem --> Q2{"Sok kis véletlen írás,<br/>gyors újraépítés kell?"}
    Q2 -- igen --> R10["RAID 10"]
    Q2 -- nem --> Q3{"Nagy vagy sok lemez,<br/>hosszú újraépítés?"}
    Q3 -- nem --> R5["RAID 5"]
    Q3 -- igen --> R6["RAID 6"]
```

## 7. Gyakori tévedések

Ezek az örökölt jegyzetekben is előfordulnak.

- **„Memórialeképezésű I/O (Programozott I/O)”** – két különböző dolog összemosása.
  - A **port- vagy memórialeképezés** azt mondja meg, **hol látszanak** a vezérlő regiszterei.
  - A **programozott, megszakításos I/O és a DMA** azt, **ki mozgatja az adatot** és hogyan derül ki a befejeződés.
  - Memórialeképezett regiszterekkel is lehet lekérdezéses (polling) I/O-t csinálni.
- **„A DMA egy CPU típusú logikai rendszer … négysebességű adatátvitel”.** A DMA-vezérlő **nem processzor**, hanem néhány regiszterből (cím, számláló, vezérlés) álló egyszerű állapotgép. A „négysebességű” elírás, helyesen **nagysebességű**.
- **Az „egyszavas mód” és a „cikluslopás” két külön módként** szerepel. Lényegében **ugyanaz**: szavanként megszerzett és visszaadott sín. A valódi szembeállítás: egyszavas/cikluslopás ↔ blokkos (burst) ↔ átlátszó.
- **„A DMA alatt a CPU teljesen párhuzamosan dolgozik.”** Csak akkor, ha közben nem kell neki a sín. Burst módban a memóriát elérni akaró CPU **vár**, cikluslopásnál kicsit lassul. A cache sokat segít, de koherenciát is igényel.
- **„A belső zónák rövidebbek, a fej lassabban mozog felettük.”** A fej nem halad a sáv mentén, **a lemez forog alatta**. Állandó szögsebességnél a belső sáv kerületi sebessége kisebb. A zónás rögzítés miatt a **külső sávokon** több a szektor és **nagyobb az átviteli sebesség**.
- **„Egy 512 bájtos szektor 13–26 ms alatt megy át.”** Helyesen **µs**: 512 B / 40 MB/s ≈ 12,8 µs. Éppen ezért mondjuk, hogy a keresés és a forgás (ms) dominál.
- **„Hozzáférési idő = a lemezfej pozicionálása.”** A szokásos szóhasználatban a **hozzáférési idő = keresési idő + forgási késleltetés** (és tágabban az átvitel is). A „várakozási idő” a **sorban** töltött idő, ez nem a lemez tulajdonsága.
- **„A cluster a legkisebb címezhető egység a HDD-ben.”** A lemez legkisebb címezhető egysége a **szektor**. A cluster a **fájlrendszer** foglalási egysége (több szektor), a lemez semmit nem tud róla.
- **„SCAN: 208 cilinder”** (előadás) és **„lift: 60 cilinder”** (Tanenbaum). Mindkét szám a **LOOK** változatra igaz. A szigorú SCAN a lemez széléig megy: az előadás példájában 236.
- **„A leggyakrabban használt adatok legyenek a lemez közepén”** – a **középső cilindereken**, nem a tányér közepén. Onnan legkisebb az átlagos keresési távolság.
- **„Disk cache: tároljuk a leggyakoribb adatokat többször.”** A gyorsítótár a blokkok másolata a **RAM-ban**, nem a lemezen tárolt többszörös példány.
- **„RAID 0 = a lemezek egyszerű összefűzése.”** A RAID 0 **csíkozás** (ettől párhuzamos és gyors). Az egyszerű összefűzés a JBOD/spanning, ennek nincs sebességelőnye.
- **RAID 6** esetén a lényeg a két tetszőleges lemezkiesés elviselése. A P és Q paritás ennek gyakori megvalósítása, a konkrét kódolás változhat.
- **A „RAID 7” nem szabványos szint**, hanem egy cég termékének neve.
- **„A RAID véd az adatvesztés ellen.”** Csak a **lemezhiba** ellen. Törlés, vírus és fájlrendszer-hiba ellen **mentés** kell.
- **„A fej kb. 1 nm-es légpárnán repül.”** Nagyságrendileg **néhány nm**. A lényeg, hogy egy porszem (µm-es) is fejütközést okoz.

## Szóbeli próba

1. Mi a különbség a port- és a memórialeképezésű I/O között? Miért kell a memórialeképezett regiszterekre tiltani a gyorsítótárazást?
2. Hasonlítsd össze a programozott, a megszakításos és a DMA-s I/O-t abból a szempontból, hogy ki mozgatja az adatot, és hány megszakítás jut egy 4 KiB-os blokkra.
3. Milyen regiszterei vannak egy DMA-vezérlőnek? Mondd végig egy lemezblokk beolvasásának lépéseit, a sín megszerzésével együtt.
4. Miért kell puffer a lemezvezérlőben?
5. Mi a cikluslopás, és miben különbözik a burst módtól? Melyik lassítja jobban a CPU-t?
6. Milyen gondokat okoz a DMA a cache-sel és a lapozással? Mire való az IOMMU?
7. Miből áll egy lemezkérés kiszolgálási ideje? Számold ki egy 7200 rpm-es lemez átlagos forgási késleltetését.
8. Miért kb. 500-szor lassabb ugyanazon a lemezen a véletlen 4 KiB-os olvasás a sorosnál?
9. Fej az 53.-on, sor: 98, 183, 37, 122, 14, 124, 65, 67. Mennyi az FCFS és az SSTF összes fejmozgása? Mi a különbség a SCAN és a LOOK között?
10. Miért éheztethet az SSTF? Mire jó a C-SCAN a SCAN-hez képest?
11. Hogyan állítja vissza a RAID 5 egy kiesett lemez tartalmát? Mutasd meg egy 4 bites XOR-példán.
12. Miért 4 I/O egy kis írás RAID 5-ön és 6 RAID 6-on?
13. RAID 10 vagy RAID 01? Indokold a második lemezhiba túlélési esélyével.
14. Miért nem helyettesíti a RAID a mentést?

## Források

- [Hivatalos tételsor](../../README.md#netcomp), `netcomp-2022-hu-221024020330.pdf`, NETCOMP-2022-6. Összevetéshez `6_2022.docx` és `6_NETCOMP-2022-6.pdf`, 1–5. o.
- `OS_2016_17_tavasz_EA08_IO.pdf`, 26–40. o. (megszakítás és DMA, különösen 37–39.), 79–84. o. (ütemezés), 86–98. o. (RAID). `02_szam_arch_merevlemez.pdf`, 12. és 24. o. (NCQ, CHS és LBA).
- [Linux – DMA-címek és koherencia](https://docs.kernel.org/core-api/dma-api-howto.html?highlight=dma_unmap_addr_set), [Linux – paritás és félbemaradt írás](https://docs.kernel.org/5.18/driver-api/md/raid5-ppl.html).
