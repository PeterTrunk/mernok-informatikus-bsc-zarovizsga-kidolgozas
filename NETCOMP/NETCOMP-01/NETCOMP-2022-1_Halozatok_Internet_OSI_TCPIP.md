# NETCOMP-2022-1 – Hálózatok, az Internet felépítése, OSI és TCP/IP

> Ismertesse a számítógép hálózatok célját és felosztását kiterjedés valamint topológia szerint. Mutassa be az Internet felépítését. Ismertesse az ISO-OSI rétegmodellt valamint az Internet alapját képező ötrétegű TCP/IP modellt.

**A felelet váza:** cél → felosztás kiterjedés szerint → átviteli technológia és topológia → az Internet: széle, hozzáférés, mag, hálózatok hálózata → miért rétegezünk → OSI (7 réteg) → TCP/IP (5 réteg) → összehasonlítás.

## 1. Mire valók a számítógép-hálózatok?

A **számítógép-hálózat** önálló számítógépek és más eszközök összekapcsolt rendszere, amelyek közös szabályok, azaz **protokollok** szerint adatot cserélnek. A célokat érdemes két csoportban elmondani.

**Szervezeti, üzleti célok**

- **Erőforrás-megosztás.** A hardvert, például a nyomtatót vagy a tárolót, és az adatot, például a közös adatbázist, mindenki elérheti, függetlenül attól, hogy fizikailag hol van. Ezeket jellemzően **szerverek** szolgálják ki a **kliensek** felé.
- **Kommunikáció és együttműködés.** Ide tartozik az e-mail, a videokonferencia, a közös dokumentumszerkesztés, az e-business (például automatikus rendelés a beszállítótól) és az e-kereskedelem.
- **Teljesítményelosztás, skálázhatóság.** A terhelés több gép között szétosztható, a kapacitás gépek hozzáadásával bővíthető. Ez az elosztott rendszerek alapja.
- **Megbízhatóság.** Az azonos feladatú, redundáns elemek hiba esetén helyettesítik egymást, például egy webszolgáltatás mögötti szerverfürt tagjai.
- **Költségcsökkentés.** Drága eszközből elég egy, és a több kisebb gép gyakran olcsóbb egy nagy központi gépnél.

**Otthoni, személyes célok:** információszerzés (web, hírek, e-közigazgatás), kommunikáció (e-mail, azonnali üzenetküldés, közösségi média), szórakozás (streaming, játék), e-kereskedelem és az okoseszközök (IoT).

**Két alapvető működési modell**

- **Kliens–szerver:** a kliens kérést küld, a szerver kiszolgálja. Például a böngésző és a webszerver így működik.
- **P2P (peer-to-peer):** nincs állandó szerepkiosztás, minden résztvevő egyszerre kliens és szerver is lehet. Ilyen például a BitTorrent.

## 2. Felosztás kiterjedés szerint

| Típus | Jellemző kiterjedés | Példa, technológia | Tulajdonos |
|---|---|---|---|
| **PAN** – Personal Area Network | ~1–10 m, egy személy körül | Bluetooth-os fejhallgató, vezeték nélküli egér, telefon és óra | magánszemély |
| **LAN** – Local Area Network | szoba, épület, campus (~10 m – 1 km) | Ethernet, Wi-Fi (IEEE 802.11) | egy szervezet vagy háztartás |
| **MAN** – Metropolitan Area Network | egy város (~10 km) | kábeltévé-hálózat kétirányúsítva, városi optikai gyűrű, WiMAX (802.16) | szolgáltató, önkormányzat |
| **WAN** – Wide Area Network | ország, kontinens (100–1000 km) | szolgáltatói gerinchálózat, vállalati telephelyek összekötése | jellemzően szolgáltatók |
| **GAN** / Internet | az egész Föld | hálózatok hálózata | sok független szervezet |

A határok nem élesek, az értékek tájékoztató jellegűek. A lényeg az, hogy a méret növekedésével változik a technológia, a tulajdonviszony és a késleltetés.

**A LAN három jellemzője** (ebben különbözik a többi hálózattól):

1. **Kiterjedés.** A korlátozott távolság és az ismert közeg alapján megbecsülhető a jel legnagyobb terjedési ideje. A csomag teljes késleltetésére ebből még nincs garancia, hiszen például a switch kimenetén sorba is állhat.
2. **Átviteli technológia.** Hagyományosan adatszóró közeg (lásd a 3. pontot), gyors (100 Mb/s – 10 Gb/s és felette) és alacsony hibaarányú.
3. **Topológia.** Klasszikusan sín vagy gyűrű, ma szinte mindig csillag (switch-csel).

Ha az adatszóró közeget többen használják, el kell dönteni, ki adhat. Ez a **csatornakiosztás**:

- **Statikus:** a csatornát előre rögzített időrésekre osztjuk (például körbeforgó sorrendben). Egyszerű, de az üres időrés kihasználatlan marad.
- **Dinamikus:** igény szerinti kiosztás. Ez lehet **centralizált**, amikor egy ütemező (arbiter) dönt, vagy **decentralizált**, amikor az állomások maguk döntenek. Az utóbbira példa a klasszikus Ethernet CSMA/CD módszere.

**A WAN felépítése.** A felhasználói gépeket **hosztoknak** nevezzük, ezeket egy **kommunikációs alhálózat** köti össze. Az alhálózat két elemből áll:

- **Átviteli vonalak:** biteket visznek réz, üveg vagy rádió közegen.
- **Kapcsolóelemek:** ma ezek jellemzően **routerek**, amelyek a bejövő vonalról kimenő vonalat választanak.

A hosztok általában a felhasználók tulajdonában vannak, az alhálózat pedig a szolgáltatóéban. A WAN-ok jellemzően **csomagkapcsoltak, tárol-és-továbbít (store-and-forward)** elven működnek. Minden router teljesen megkapja a csomagot, eltárolja, majd továbbküldi a következő ugrás felé.

## 3. Felosztás átviteli technológia szerint

| | Adatszóró (broadcast) hálózat | Kétpontos (pont-pont) hálózat |
|---|---|---|
| Csatorna | egyetlen közös csatorna, minden állomás veszi | gépek páronkénti összeköttetéseiből áll |
| Címzés | a címmező mondja meg, kinek szól. A többiek eldobják, de lehallgathatják („sniffelés”). | a csomag több köztes ponton halad át, útvonalat kell választani |
| Jellemző | kisebb, helyi hálózatok, rádiós rendszerek | nagy hálózatok, WAN |
| Példák | klasszikus (hubos) Ethernet, Wi-Fi, műholdas adás | bérelt vonal, router–router kapcsolat |

Küldési módok: **unicast** (egy címzett), **broadcast** (mindenki) és **multicast** (egy csoport).

## 4. Felosztás topológia szerint

A **fizikai topológia** a kábelezés és az eszközök tényleges elrendezése. A **logikai topológia** azt írja le, hogyan halad a jel vagy az adat. A kettő eltérhet. A hubos Ethernet például fizikailag csillag, logikailag sín, mert a hub minden portra kiküldi a jelet.

```mermaid
flowchart TB
  subgraph HALO["Teljes háló: N=4 → 6 kapcsolat"]
    direction TB
    ha[A] --- hb[B] & hc[C] & hd[D]
    hb --- hc & hd
    hc --- hd
  end
  subgraph FA["Fa"]
    direction TB
    f0[gyökér] --- f1[elosztó 1] & f2[elosztó 2]
    f1 --- fa1[A] & fa2[B]
    f2 --- fa3[C]
  end
  subgraph GYURU["Gyűrű"]
    direction TB
    ga[A] --- gb[B] --- gc[C] --- gd[D] --- ga
  end
  subgraph CSILLAG["Csillag"]
    direction TB
    k{{switch}} --- ca[A] & cb[B] & cc[C] & cd[D]
  end
  subgraph SIN["Sín"]
    direction TB
    sa[A] & sb[B] & sc[C] --- bus["═══ közös kábel ═══"]
  end
```

| Topológia | Felépítés | Előny | Hátrány | Példa |
|---|---|---|---|---|
| **Sín (bus)** | minden állomás egy közös kábelre csatlakozik, a két végén lezáró | olcsó, kevés kábel | a sín szakadása az egész hálózatot leállítja, ütközések, nehéz hibakeresés | régi koax Ethernet (10BASE2) |
| **Csillag (star)** | minden állomás egy központi eszközhöz (hub, switch) kapcsolódik | egy kábel vagy gép hibája csak azt az egy gépet érinti, könnyű bővíteni | a központ kiesése mindent leállít (*single point of failure*), több kábel | mai switch-es Ethernet, Wi-Fi hozzáférési pont |
| **Gyűrű (ring)** | zárt lánc, minden állomás két szomszédjához kapcsolódik, az adat állomásról állomásra halad | vezérjeles (*token*) hozzáférésnél ütközésmentes, kiszámítható adási lehetőség | egyszeres gyűrűben egy szakadás megszakítja a kört. A kettős gyűrű (FDDI) ellenkező irányban visszahurkol. | Token Ring, FDDI, szolgáltatói optikai gyűrűk |
| **Fa (tree)** | hierarchikusan egymásra épülő csillagok | jól strukturált, bővíthető | bármely két pont között pontosan egy út van, így egy belső elem kiesése egy egész alhálózatot levág | épületi hálózat (mag, elosztó, hozzáférési switch-ek) |
| **Háló (mesh)** | **teljes:** mindenki mindenkivel, **részleges:** csak egyes kapcsolatok | nagy redundancia, több alternatív útvonal | a teljes háló drága: N csomóponthoz **N(N−1)/2** kapcsolat kell (N=6 → 15) | Internet-gerinc (részleges), kritikus hálózatok |
| **Hibrid** | az előzők kombinációja | rugalmas, a részekhez a megfelelő topológia választható | bonyolultabb tervezés, üzemeltetés | gyakorlatilag minden nagy hálózat |

Az örökölt anyag a topológiákat az átviteli technológia szerint is csoportosítja (Tanenbaum nyomán).

- **Pont-pont alhálózatok:** csillag, gyűrű, fa, teljes háló.
- **Adatszóró (üzenetszórásos, multipont) alhálózatok:** sín, gyűrű, rádiós.

A gyűrű mindkettőben szerepel: az összeköttetései pont-pont jellegűek, de a körbefutó adatot minden állomás látja.

## 5. Az Internet felépítése

### 5.1 Mi az Internet? – két nézőpont

**Az alkotórészek felől:**

- **Hosztok (végberendezések):** PC, telefon, szerver és IoT-eszközök, amelyek hálózati alkalmazásokat futtatnak.
- **Kommunikációs kapcsolatok:** optikai kábel, réz, rádió, műhold. A legfontosabb jellemzőjük az **átviteli sebesség** (sávszélesség, bit/s).
- **Csomagkapcsolók:** routerek és switchek, amelyek a csomagokat továbbítják.
- **ISP-k (Internet Service Provider):** a hosztok internetszolgáltatókon keresztül csatlakoznak, az ISP-k pedig egymáshoz. Az Internet ezért **hálózatok hálózata**.
- **Protokollok:** például IP, TCP, HTTP, 802.11. A protokoll határozza meg a hálózati entitások között küldött üzenetek **formátumát és sorrendjét**, valamint az üzenetek küldésekor, fogadásakor végrehajtott **lépéseket**.
- **Szabványok.** Az IETF internetes szabványait RFC-ként teszik közzé. Az RFC-sorozatban tájékoztató és kísérleti dokumentumok is vannak.

**A szolgáltatás felől:** az Internet olyan infrastruktúra, amely elosztott alkalmazásoknak (web, e-mail, VoIP, streaming, játék) nyújt szolgáltatást. Az alkalmazások egy **programozói felületen** (socket API) keresztül veszik igénybe, hasonlóan ahhoz, ahogy a postai szolgáltatást a feladási szabályok betartásával használjuk.

### 5.2 A hálózat széle, a hozzáférési hálózat és a mag

| Rész | Mi tartozik ide? |
|---|---|
| **Hálózat széle (edge)** | hosztok: kliensek és szerverek. A szerverek gyakran adatközpontokban vannak. |
| **Hozzáférési hálózat (access)** | a hosztot az első routerhez (*edge router*) kötő vezetékes vagy vezeték nélküli kapcsolat |
| **Hálózat magja (core)** | összekapcsolt routerek hálója, a hálózatok hálózata |

**Hozzáférési hálózatok röviden**

- **DSL:** a meglévő telefonvonalon, dedikált érpáron fut, a hang és az adat más frekvencián halad. A szolgáltatói oldalon a DSLAM fogadja.
- **Kábel (HFC):** hibrid optikai–koax hálózat, frekvenciaosztásos csatornákkal. A háztartások a fejállomásig **osztoznak** a közegen, a szolgáltatói végpont a CMTS. Aszimmetrikus: a letöltés gyorsabb a feltöltésnél.
- **FTTx:** az optika különböző pontokig érhet, például az utcai elosztóig (FTTC), az épületig (FTTB) vagy a lakásig (FTTH).
- **Vállalati Ethernet és Wi-Fi.**
- **Mobilhálózat:** 3G, 4G (LTE), 5G, akár több km-es cellákkal.

Otthon egyetlen dobozban (*home gateway*) gyakran együtt van a modem, a router, a NAT, a tűzfal, a switch és a Wi-Fi hozzáférési pont.

**A mag: csomagkapcsolás.** A hoszt az alkalmazás üzenetét **L bites csomagokra** bontja, és **R bit/s** sebességgel küldi. Egy csomag kiküldése **L/R** ideig tart (átviteli késleltetés). A routerek **tárol-és-továbbít** elven működnek. Ha a kimenetre gyorsabban érkezik adat, mint amennyit az elvisz, a csomagok **sorban állnak** (késleltetés), és ha a puffer megtelik, **eldobódnak** (csomagvesztés). Egy csomag teljes késleltetése egy csomópontban:

$$
d_{\text{csomóponti}}=d_{\text{feldolgozási}}+d_{\text{sorban állási}}+d_{\text{átviteli}}+d_{\text{terjedési}}
$$

**Két külön időt mérünk.** Az átviteli idő $L/R$, ennyi idő alatt kerül az összes bit a vonalra. A terjedési idő $d/s$, ahol $d$ a távolság méterben, $s$ a jel sebessége m/s-ban. Például 1500 bájt kiküldése 100 Mb/s mellett 0,12 ms. A jel 20 km-t $2\cdot10^8$ m/s sebességgel 0,10 ms alatt tesz meg. Sorban állás és feldolgozás nélkül így 0,22 ms múlva ér oda az utolsó bit. A gyorsabb adatkapcsolat csak az első időt rövidíti.

A két alapfunkció: a **forwarding** (továbbítás) helyi művelet, a csomagot a bemenetről a megfelelő kimenetre teszi. A **routing** (útválasztás) hálózatszintű, az útvonal meghatározása. Ezt részletesen a [NETCOMP-5](../NETCOMP-05/NETCOMP-2022-5_Routerek_es_forgalomiranyitas.md) tárgyalja.

**Alternatíva: vonalkapcsolás** (például a klasszikus telefonhálózat). Itt a vég-vég erőforrás a „hívás” idejére le van foglalva. A lefoglalt átviteli kapacitás rendelkezésre áll, de a vonal tétlen, ha éppen nincs adat. Példa: egy 1 Mb/s-os vonalon a felhasználók aktív állapotban 100 kb/s-ot használnak, és csak az idő 10%-ában aktívak, egymástól függetlenül. Vonalkapcsolással **10**, csomagkapcsolással kb. **35** felhasználó szolgálható ki, mert kicsi a valószínűsége (kb. 0,0424%, azaz 0,000424), hogy egyszerre 10-nél többen legyenek aktívak. Ez annak az esélye, hogy a pillanatnyi igény meghaladja a kapacitást. A puffer átmenetileg elnyelheti a többletet. A csomagkapcsolás ára a torlódás lehetősége. Ezt protokollok kezelik (megbízható átvitel, torlódásvezérlés), a garantált minőséghez pedig QoS-megoldások kellenek.

### 5.3 Hálózatok hálózata – hogyan kötjük össze az ISP-ket?

Az előadás lépésenként vezeti le a mai szerkezetet.

1. **Mindenki mindenkivel?** N ISP-hez O(N²) kapcsolat kellene, ez nem skálázható.
2. **Egy globális tranzitszolgáltató** összeköthetné a hozzáférési hálózatokat. Ez egy gondolatkísérlet a szerkezet megértéséhez.
3. Ha ez jó üzlet, megjelennek a **versenytárs globális ISP-k**. Ezeket össze kell kötni: közvetlen **peering** kapcsolattal vagy **IXP-ken** (*Internet eXchange Point*) keresztül.
4. **Regionális ISP-k** jönnek létre, amelyek a hozzáférési hálózatokat gyűjtik össze és kötik a nagyobb ISP-khez.
5. **Tartalomszolgáltatói hálózatok** (Google, Microsoft, Akamai) saját hálózatot építenek, hogy közelebb kerüljenek a felhasználókhoz. Gyakran megkerülik a felsőbb szinteket.

```mermaid
flowchart TB
  T1A["Tier-1 ISP (A)"] ---|peering| IXP1(["IXP"])
  CP["Tartalomszolgáltató hálózat<br/>(pl. Google)"] ---|peering| IXP1
  T1B["Tier-1 ISP (B)"] ---|peering| IXP1
  T1A -->|tranzit| R1["Regionális ISP (Tier-2)"]
  T1B -->|tranzit| R2["Regionális ISP (Tier-2)"]
  R1 -->|tranzit| A1["Hozzáférési ISP (Tier-3)"]
  R1 -->|tranzit| A2["Hozzáférési ISP (Tier-3)"]
  R1 ---|peering| IXP2(["IXP, pl. BIX"])
  R2 ---|peering| IXP2
  R2 -->|tranzit| A3["Hozzáférési ISP (Tier-3)"]
  A1 --> H1["otthoni hálózat"]
  A2 --> H2["intézményi hálózat"]
  A3 --> H3["mobilhálózat"]
```

*A „tranzit” nyíl a szolgáltatótól az őt fizető ügyfél felé mutat. A „peering” vonal egyenrangú forgalomcserét jelöl, itt IXP-n keresztül.*

- **Tier-1 ISP:** nemzetközi gerinchálózattal rendelkező szolgáltató, amely a teljes Internetet tranzitdíj fizetése nélkül, más Tier-1 hálózatokkal kötött peeringgel éri el. Példa: AT&T, NTT.
- **Tier-2:** regionális vagy nemzeti szolgáltató. Részben peeringel, részben tranzitot vásárol Tier-1-től.
- **Tier-3:** helyi, hozzáférési ISP, amely jellemzően csak vásárol.
- **Tranzit vs. peering:** a **tranzitért** az ügyfél-ISP fizet a szolgáltatójának, és cserébe az egész Internetet eléri rajta keresztül. **Peeringnél** két egyenrangú hálózat jellemzően díj nélkül cseréli a saját és ügyfelei forgalmát.
- **POP (Point of Presence):** az a pont, ahol az ügyfél csatlakozik a szolgáltató hálózatához.
- **IXP:** semleges helyszín, ahol sok ISP routere egy közös switch-elt hálózatra csatlakozik és forgalmat cserél. A hazai forgalom így hazai maradhat, nem kell külföldi kerülőn haladnia. Magyarországon a **BIX** (Budapest) ilyen.
- **Multihoming:** egy ISP egyszerre több szolgáltatóhoz is csatlakozhat a megbízhatóság érdekében.

### 5.4 Rövid történet

| Év | Esemény |
|---|---|
| 1961–64 | Kleinrock sorbanállás-elmélete és Baran munkája megalapozza a csomagkapcsolást |
| 1969 | **ARPANET** (az USA védelmi minisztériumának ARPA kutatási ügynöksége), 4 csomópont. A csomópontok IMP-k (*Interface Message Processor*), a mai routerek elődei. |
| 1971–73 | NCP protokoll, első e-mail program, az ARPANET nemzetközivé válik (Egyesült Királyság, Norvégia) |
| 1974 | **Cerf és Kahn**: hálózatok összekapcsolásának architektúrája. Elvei: autonómia, best effort, állapot nélküli routerek, decentralizált irányítás. |
| 1983. jan. 1. | Az ARPANET átáll **TCP/IP**-re, ezt tekintjük az Internet születésének. Ugyanebben az évben jelenik meg a DNS. |
| 1986–1995 | Az amerikai NSFNET kutatási és oktatási gerinchálózatát a kereskedelmi hálózatok térnyerésével 1995-ben leállítják. |
| 1990-es évek | **WWW** (Berners-Lee: HTML, HTTP), böngészők (Mosaic, Netscape), webes kereskedelem |
| 2005– | milliárdnyi eszköz, mobil szélessáv, közösségi média, felhő, saját tartalomszolgáltatói hálózatok, IoT |

## 6. Rétegmodellek

### 6.1 Miért rétegezünk?

A hálózat bonyolult rendszer: hosztok, routerek, különféle közegek, alkalmazások, hardver és szoftver. A **rétegezés** modularitást ad.

- Minden réteg egy jól meghatározott **szolgáltatást** nyújt a felette lévőnek, saját belső műveleteivel és az alatta lévő réteg szolgáltatásaira építve.
- A rétegek csak a szomszédjukkal érintkeznek, szabványos **interfészen** keresztül. Egy réteg megvalósítása így lecserélhető, ha az interfész nem változik. Például a Wi-Fi és az Ethernet felcserélése nem érinti a TCP-t.
- Két gép azonos rétegei logikailag egymással „beszélgetnek” a réteg **protokollja** szerint. Fizikailag azonban az adat lefelé halad a küldőnél, átmegy a közegen, és felfelé halad a fogadónál.

**Beágyazás (encapsulation).** Küldéskor minden réteg hozzáfűzi a saját **fejlécét** (a keretnél a végére egy ellenőrző mezőt is) a felülről kapott adathoz. Az alsó réteg nem értelmezi a felső réteg fejlécét, egyszerűen adatnak tekinti. Fogadáskor minden réteg leválasztja és feldolgozza a sajátját.

```mermaid
flowchart TB
  M["Alkalmazási réteg: <b>üzenet</b><br/>[M]"]
  S["Szállítási réteg: <b>szegmens</b> (UDP-nél datagram)<br/>[Ht | M]"]
  P["Hálózati réteg: <b>csomag / datagram</b><br/>[Hn | Ht | M]"]
  F["Adatkapcsolati réteg: <b>keret</b><br/>[Hl | Hn | Ht | M | FCS]"]
  B["Fizikai réteg: <b>bitek</b> jelként a közegen"]
  M -->|"+ szállítási fejléc (portok)"| S
  S -->|"+ IP-fejléc (IP-címek)"| P
  P -->|"+ keretfejléc (MAC-címek) és FCS"| F
  F -->|"kódolás jellé"| B
```

Útközben az eszközök csak a szükséges rétegig „bontják ki” a csomagot. A **switch** a 2. rétegig, a keretfejlécig (MAC-cím) dolgozik. A **router** a 3. rétegig: a kerettől megszabadul, az IP-fejléc alapján dönt, majd a kimeneti közegnek megfelelő **új keretbe** teszi a csomagot. Csak a két **hoszt** dolgozza fel mind az öt réteget.

```mermaid
flowchart LR
  HA["<b>Forrás hoszt</b><br/>5 alkalmazási<br/>4 szállítási<br/>3 hálózati<br/>2 adatkapcsolati<br/>1 fizikai"]
  SW["<b>Switch</b><br/>2 adatkapcsolati<br/>1 fizikai"]
  RT["<b>Router</b><br/>3 hálózati<br/>2 adatkapcsolati<br/>1 fizikai"]
  HB["<b>Cél hoszt</b><br/>5 alkalmazási<br/>4 szállítási<br/>3 hálózati<br/>2 adatkapcsolati<br/>1 fizikai"]
  HA ==>|keret| SW ==>|keret| RT ==>|új keret| HB
```

### 6.2 Az ISO-OSI referenciamodell

Az **OSI** (*Open Systems Interconnection*, nyílt rendszerek összekapcsolása) modellt az **ISO** (*International Organization for Standardization*) dolgozta ki. Szabványként 1984-ben jelent meg (ISO 7498). A célja az volt, hogy a gyártók zárt, egymással nem kompatibilis megoldásai (például IBM SNA, DECnet) helyett legyen egy közös keret. **Nyílt rendszer** az, amely képes más rendszerekkel kommunikálni.

A modell **hét rétegű**. A rétegek kialakításának elvei:

- minden réteg más absztrakciós szintet képviseljen,
- minden rétegnek jól definiált feladata legyen,
- a rétegek határán a lehető legkevesebb információ áramoljon,
- a rétegek száma elég nagy legyen a különböző feladatok szétválasztásához, de ne legyen kezelhetetlenül sok.

| # | Réteg | Feladat | Adategység (PDU) | Példa protokoll, eszköz |
|---|---|---|---|---|
| 7 | **Alkalmazási** (application) | a felhasználói alkalmazások által igénybe vett hálózati szolgáltatások | üzenet / adat | HTTP, FTP, SMTP, DNS |
| 6 | **Megjelenítési** (presentation) | az adatábrázolás egységesítése: kódolás, karakterkészlet-konverzió (ASCII–EBCDIC), tömörítés, titkosítás, absztrakt adatszerkezetek | adat | ASN.1, JPEG, MIME. A TLS-t is gyakran ide sorolják, bár a TCP/IP-ben nem illeszkedik tisztán egy rétegbe. |
| 5 | **Viszony** (session) | viszony (session) felépítése, fenntartása, bontása; párbeszéd-irányítás (ki adhat), vezérjel-kezelés, **szinkronizáció**: ellenőrzőpontok, hiba után onnan folytatható az átvitel | adat | NetBIOS, RPC |
| 4 | **Szállítási** (transport) | **vég-vég** kapcsolat két folyamat között: darabolás és összerakás, sorrendhelyesség, hibamentesség, forgalomszabályozás, multiplexelés (portok). Ez az első valóban vég-vég réteg, az alatta lévők csak a közvetlen szomszéddal kommunikálnak. | szegmens | TCP, UDP |
| 3 | **Hálózati** (network) | az alhálózat működtetése: **logikai címzés**, **útvonalválasztás** forrástól a célig, torlódáskezelés, eltérő hálózatok összekapcsolása | csomag | IP, ICMP; **router** |
| 2 | **Adatkapcsolati** (data link) | a bitfolyam **keretekbe** szervezése, **fizikai (MAC) címzés**, hibajelzés (CRC), forgalomszabályozás a szomszédok között. A **közeghozzáférési (MAC) alréteg** dönti el, ki adhat a közös csatornán. | keret | Ethernet, Wi-Fi, PPP; **switch**, híd |
| 1 | **Fizikai** (physical) | **bitek** átvitele a közegen: jelszintek, időzítés, csatlakozók, kábelek, a közeg jellemzői. Az elküldött 1-es a túloldalon is 1-es legyen. | bit | kábelek, optika, rádió; **hub**, repeater |

**Memorizáláshoz:** alulról felfelé **F**izikai, **A**datkapcsolati, **H**álózati, **Sz**állítási, **V**iszony, **M**egjelenítési, **A**lkalmazási.

**Miért nem terjedt el az OSI protokollkészlet?** (Tanenbaum szerint)

- **Rossz időzítés:** mire elkészült, a TCP/IP már elterjedt az egyetemeken.
- **Rossz technológia:** a rétegek számát nem műszaki megfontolás határozta meg. A viszony- és a megjelenítési réteg szinte üres, az adatkapcsolati és a hálózati réteg túlzsúfolt. A szolgáltatások és protokollok túl bonyolultak lettek.
- **Rossz megvalósítások:** az első implementációk lassúak és nehézkesek voltak.
- **Rossz politika:** kormányzati, bürokratikus terméknek tartották, míg a TCP/IP az ingyenes UNIX (BSD) részeként gyorsan terjedt.

Az OSI **referenciamodellként** ma is hasznos, a hálózati szakma ennek a rétegszámozását használja („L2 switch”, „L3 router”, „L7 tűzfal”). A **protokolljai** viszont nem terjedtek el.

### 6.3 A TCP/IP modell (ötrétegű Internet-protokollkészlet)

A TCP/IP a gyakorlatból született: **először voltak a protokollok**, a modell ezeket írja le. Az eredeti, szabványban (RFC 1122) rögzített változat **négy rétegű**: kapcsolati (link), Internet, szállítási és alkalmazási. Az oktatásban (Kurose–Ross, Tanenbaum) használt **ötrétegű** modell a négyrétegű legalsó, kapcsolati rétegét **fizikai** és **adatkapcsolati** rétegre bontja, így jobban követi a valós felépítést.

| # | Réteg | Feladat | PDU | Protokollok |
|---|---|---|---|---|
| 5 | **Alkalmazási** | hálózati alkalmazások és az őket támogató szolgáltatások. Az OSI viszony- és megjelenítési funkcióit, ha kellenek, az alkalmazás maga valósítja meg. | üzenet | HTTP, SMTP, FTP, DNS, DHCP, SSH |
| 4 | **Szállítási** | folyamatok közötti adatátvitel (portok). A **TCP** összeköttetés-alapú és megbízható: sorrendhelyes, hibamentes bájtfolyamot ad, forgalomszabályozást és torlódásvezérlést végez. Az **UDP** összeköttetés nélküli, nem megbízható, de gyors és kis többletterhű (DNS, VoIP, streaming, játék). | szegmens (UDP: datagram) | TCP, UDP |
| 3 | **Hálózati (Internet)** | a csomagok eljuttatása forrástól célig, akár több hálózaton át. **Best effort**: nincs garancia a kézbesítésre vagy a sorrendre. Az útvonalakat vezérlő protokollok ezt a réteget szolgálják, de eltérően utaznak. Az OSPF közvetlenül IP-ben, a RIP UDP-ben, a BGP TCP-ben halad. | datagram / csomag | IPv4, IPv6, ICMP, OSPF |
| 2 | **Adatkapcsolati** | átvitel két **szomszédos** csomópont között, keretezés, MAC-címzés, hibajelzés, közeghozzáférés | keret | Ethernet, 802.11 (Wi-Fi), PPP |
| 1 | **Fizikai** | bitek „a vezetéken” | bit | réz, optika, rádió |

Az **ARP** az IP-címet MAC-címre fordítja, így a 2. és a 3. réteg határán áll. Részletesen a [NETCOMP-3](../NETCOMP-03/NETCOMP-2022-3_ARP_ICMP_DHCP_hosztok_kommunikacioja.md) tárgyalja.

**A homokóra-elv.** Felül sok alkalmazás és alul sok átviteli technológia van, de középen egyetlen közös protokoll, az **IP**. Bármilyen alkalmazás futhat bármilyen hálózaton, ha az IP mindkettőhöz illeszkedik („IP over everything, everything over IP”). Ez az Internet bővíthetőségének a kulcsa.

```mermaid
flowchart TB
  APP["HTTP · SMTP · DNS · SSH · RTP · ..."] --> TR["TCP · UDP"]
  TR --> IP(("IP"))
  IP --> LINK["Ethernet · Wi-Fi · PPP · LTE · DSL · ..."]
  LINK --> PHY["réz · optika · rádió"]
```

### 6.4 Az OSI és a TCP/IP megfeleltetése és összehasonlítása

```mermaid
flowchart LR
  hO["<b>ISO-OSI (7)</b>"] ~~~ h5["<b>TCP/IP (5)</b>"] ~~~ h4["<b>TCP/IP (4, RFC 1122)</b>"]
  o7[7 Alkalmazási] --> t5[Alkalmazási]
  o6[6 Megjelenítési] --> t5
  o5[5 Viszony] --> t5
  o4[4 Szállítási] --> t4[Szállítási]
  o3[3 Hálózati] --> t3[Hálózati / Internet]
  o2[2 Adatkapcsolati] --> t2[Adatkapcsolati]
  o1[1 Fizikai] --> t1[Fizikai]
  t5 --> f4[Alkalmazási]
  t4 --> f3[Szállítási]
  t3 --> f2[Internet]
  t2 --> f1[Kapcsolati / hálózat-hozzáférési]
  t1 --> f1
```

| Szempont | ISO-OSI | TCP/IP |
|---|---|---|
| Rétegek száma | 7 | 4 (szabvány) vagy 5 (oktatási modell) |
| Keletkezés | előbb a modell, utána a protokollok. Általános maradt, de a tervezők kevés tapasztalattal dolgoztak. | előbb a protokollok, utána a modell. Jól leírja a meglévőt, más protokollkészletre viszont nem alkalmas. |
| Fogalmak | élesen elválasztja a **szolgáltatás**, az **interfész** és a **protokoll** fogalmát (az OOP-hez hasonlóan) | ezt kezdetben nem tette meg |
| Viszony, megjelenítés | külön réteg | nincs. Ha kell, az alkalmazás valósítja meg (például a TLS, a karakterkódolás). |
| Hálózati réteg | összeköttetés-alapú és összeköttetés nélküli szolgáltatás is | csak összeköttetés nélküli (IP datagram, best effort) |
| Szállítási réteg | elsősorban összeköttetés-alapú | mindkettő: TCP (összeköttetés-alapú) és UDP (összeköttetés nélküli) |
| Szerep ma | referenciamodell, oktatás, szakmai szóhasználat (L2, L3, L7) | az Internet ténylegesen működő protokollkészlete |

**Közös vonás.** Mindkét modellben a szállítási réteg nyújt végpontok közötti szolgáltatást az alkalmazásoknak. A hálózati réteg több összeköttetésen át juttatja el a csomagot a célhoz. Az adatkapcsolati és a fizikai réteg egy-egy szakaszon dolgozik.

## 7. Gyakori tévedések

Az alábbi hibák az örökölt jegyzetekben is előfordulnak, ezért érdemes külön figyelni rájuk.

- A **TCP és az UDP a szállítási réteg** protokolljai, nem az Internet- (hálózati) rétegé.
- Az **ötrétegű** modell nem „az előző kettő egyben”. Éppen a négyrétegű modell kapcsolati rétegét bontja ketté fizikai és adatkapcsolati rétegre.
- A „statikus vagy dinamikus” az adatszóró csatorna **kiosztásának** módja. Az **átviteli technológia** az adatszóró vagy a pont-pont felosztás.
- A TCP szegmenseket, az UDP datagramokat ad át az IP-nek. Egy alkalmazásüzenet határai TCP-ben nem feltétlenül esnek egybe a szegmenshatárokkal.
- Az adatkapcsolati réteg nem mindig „hibamentes”. Az Ethernet például a CRC-vel csak **észleli** a hibás keretet és eldobja, az újraküldés a felsőbb rétegek (például a TCP) dolga.
- A gyűrű az összeköttetések alakját írja le. Az adás irányát és a hozzáférési szabályt a konkrét technológia határozza meg.

## Szóbeli próba

1. Sorold fel a hálózatok öt fő célját, és mondj mindegyikre egy példát.
2. Miben különbözik a LAN a többi hálózattól? Mi a statikus és a dinamikus csatornakiosztás?
3. Rajzold fel a csillag, a gyűrű és a teljes háló topológiát. Hány kapcsolat kell 10 gép teljes hálójához? *(45)*
4. Miért fizikailag csillag, de logikailag sín a hubos Ethernet?
5. Mi a hálózat széle, a hozzáférési hálózat és a mag? Mire jó az IXP, és mi a különbség a tranzit és a peering között?
6. Mennyi ideig tart egy 1500 bájtos csomag kiküldése 100 Mb/s-os vonalon? *(12 000 bit / 10⁸ bit/s = 0,12 ms)*
7. Sorold fel alulról az OSI hét rétegét a PDU-kkal együtt, és mondd meg, melyik eszköz meddig dolgozik.
8. Melyik OSI-rétegek „tűntek el” a TCP/IP-ből, és hová kerültek a feladataik?
9. Mutasd be egy HTTP-kérés beágyazását: mit ad hozzá az egyes rétegek fejléce?

## Források

- [Hivatalos tételsor](../../README.md#netcomp), `netcomp-2022-hu-221024020330.pdf`, NETCOMP-2022-1. Összevetéshez `1_2022.docx` és `1_NETCOMP-2022-1.pdf`, 1–4. o.
- `IPA-TOPIC01-PREZI-INTERNET.pdf`, 5–16. o. (hozzáférés, ISP-k, késleltetés, rétegek). `HÁLÓ_TÉTEL_KIDOLGOZÁS.pdf`, 1/A, 14–17. o. (topológiák és hálózati felépítés).
- [RFC 1122, 1.1.3. – a négyrétegű modell](https://www.rfc-editor.org/rfc/rfc1122.html#section-1.1.3), [NSF – az NSFNET története](https://www.nsf.gov/impacts/internet).
