# NETCOMP-2022-5 – Routerek és forgalomirányítás

> Ismertesse a routerek felépítését és feladatát, részletezze a különböző forgalomirányítási megoldásokat.

**A felelet váza:** a router feladata (útválasztás és továbbítás) → felépítése és indulása, a csomag útja az eszközben → hogyan kerül útvonal a táblába (közvetlen, statikus, dinamikus) → az útválasztó algoritmusok osztályozása → dinamikus protokollok (RIP, OSPF, EIGRP, IS-IS, BGP) → melyik útvonal nyer (AD, metrika, leghosszabb prefix).

## 1. Mit csinál a router?

Az **útválasztó** az OSI-modell hálózati rétegében működő eszköz. Különböző IP-hálózatokat kapcsol össze. A szokásos célcím alapú továbbításkor a csomag cél-IP-címéből és a továbbítási táblából meghatározza a kimenő interfészt és a következő ugrást. A következő ugrás lehet egy szomszédos router vagy a közvetlenül elérhető címzett.

Két külön feladatot érdemes elmondani a vizsgán.

- Az **útvonalválasztás (routing)** során az útválasztó megismeri az elérhető hálózatokat, választ a lehetséges utak közül, és frissíti a tábláit. Ez a **vezérlési sík** feladata. Például egy összeköttetés megszakadásakor új útvonalat kereshet.
- A **csomagtovábbítás (forwarding)** során a már elkészített táblát használja egy konkrét csomaghoz. Ez az **adatsík** feladata. A router így sok egymást követő csomagot kezelhet ugyanazzal a korábban kiszámított útvonallal.

Az útválasztási tábla (**RIB**) az útvonalak kezelését szolgálja. A kiválasztott utakból a gyors keresésre alkalmas továbbítási tábla (**FIB**) készülhet.

**További feladatok és tulajdonságok**

- **Szórási tartományokat választ el:** a helyi Ethernet-szórást nem viszi át másik útválasztott hálózatra. Egy otthoni eszköz több LAN-portja ugyanahhoz a beépített switchhez is tartozhat (lásd a [NETCOMP-2](../NETCOMP-02/NETCOMP-2022-2_Passziv_es_aktiv_halozati_elemek.md) tételt).
- **Csomagszűrés (ACL), címfordítás (NAT), DHCP-szerver vagy DHCP relay, QoS, VPN-végpont.**
- Egy otthoni router ezenfelül switch és vezeték nélküli hozzáférési pont szerepét is elláthatja.

## 2. Felépítés, indulás és a csomag útja az eszközben

A router **speciális számítógép**: CPU-ból, memóriából, operációs rendszerből (például Cisco IOS) és interfészekből áll, de a csomagtovábbításra optimalizálták. Gyakran **moduláris** (bővíthető interfészkártyákkal), és redundáns tápegysége is lehet.

| Egység | Feladat |
|---|---|
| Bemeneti interfész | Fogadja a fizikai jelet, feldolgozza az adatkapcsolati keretet, és hozzáférhetővé teszi az IP-csomagot. A továbbítási döntés sok eszközben már itt megtörténik. |
| Kapcsolómező, belső adatút | A bemenettől a kiválasztott kimenetig viszi a csomagot. Megvalósítható például közös memóriával, busszal vagy kapcsolóhálózattal. |
| Kimeneti interfész | Szükség esetén sorba állítja a csomagokat, ütemezi a küldést, majd az adott közegnek megfelelő keretben továbbít. Ha tartósan több adat érkezik, mint amennyit a kimenet át tud vinni, a puffer megtelhet és csomagvesztés történhet. |
| Vezérlőprocesszor és szoftver | Futtatja az útválasztó protokollokat, kezeli a konfigurációt, és gondoskodik a továbbítási információk frissítéséről. Nagy sebességnél a csomagokat külön hardver is feldolgozhatja. |
| Memória és tartós tár | A RAM az aktív állapotot, táblákat és puffereket tárolja. Klasszikus oktatási példában a ROM az indítást segíti, a flash a rendszerképet, az NVRAM a mentett konfigurációt őrzi. A konkrét kialakítás eszközfüggő. |

```mermaid
flowchart LR
  subgraph VS["Vezérlési sík (CPU, szoftver)"]
    RP["Útválasztó protokollok<br/>RIP, OSPF, BGP,<br/>statikus útvonalak"] --> RIB["RIB<br/>útválasztási tábla"]
  end
  subgraph AS["Adatsík (interfészek, hardver)"]
    IN["Bemeneti interfész<br/>keret → IP-csomag"] --> LK["Célcímkeresés<br/>a FIB-ben"]
    LK --> SF["Kapcsolómező"]
    SF --> Q["Kimeneti sor,<br/>ütemezés"]
    Q --> OUT["Kimeneti interfész<br/>új keret"]
  end
  RIB -->|"a legjobb utak"| FIB["FIB<br/>továbbítási tábla"]
  FIB -.-> LK
```

**Memóriák egy Cisco routeren**

| Memória | Felejtő? | Tartalom |
|---|---|---|
| **RAM** | igen | futó operációs rendszer, **running-config** (aktuális konfiguráció), útválasztási és ARP-táblák, csomagpufferek |
| **ROM** | nem | **bootstrap** (rendszerbetöltő), **POST** (bekapcsolási önteszt), minimális vészüzemi rendszer (ROMmon) |
| **Flash** | nem | az operációs rendszer képfájlja (IOS) |
| **NVRAM** | nem | **startup-config** (mentett konfiguráció) |

**Interfészek.** Az Ethernet-port lehet réz- vagy optikai csatlakozású, és LAN- vagy WAN-oldalon is használható. A konzolport helyi felügyeletre szolgál. Az AUX egyes régebbi típusokon külön menedzsmentport.
**Típusok:** szolgáltatói (ISP) gerincrouter, vállalati router, SOHO / otthoni router.

**Indulási példa klasszikus Cisco IOS-eszközön** – a betöltési sorrend az eszköztől és a beállításoktól függ. A hálózati betöltéshez előzetes konfiguráció és elérhető szerver kell.

```mermaid
flowchart TD
  P["Bekapcsolás"] --> POST["POST – hardver-önteszt (ROM)"]
  POST --> BS["Bootstrap betöltése a ROM-ból"]
  BS --> IOS{"IOS megtalálható<br/>a flash-ben?"}
  IOS -->|igen| L["IOS betöltése a RAM-ba"]
  IOS -->|"nem"| T{"TFTP-szerveren?"}
  T -->|igen| L
  T -->|nem| RM["ROMmon vészüzem"]
  L --> CFG{"Van startup-config<br/>az NVRAM-ban?"}
  CFG -->|igen| RUN["Betöltés a RAM-ba<br/>mint running-config"]
  CFG -->|nem| SET["Setup mód /<br/>üres konfiguráció"]
```

A módosítások a **running-configban** (RAM) történnek. Újraindítás után csak az marad meg, amit a startup-configba mentettünk (`copy running-config startup-config`).

### Példa két Ethernet-hálózat között

Az A gép címe 192.168.1.10/24, az alapértelmezett átjárója 192.168.1.1. A B gép címe 192.168.2.20/24. Ugyanannak a routernek a második interfésze 192.168.2.1/24. A példa címfordítás nélküli, mindkét interfész működik.

1. A saját /24-es maszkjával A megállapítja, hogy B másik hálózaton van. A saját táblája az átjáróhoz irányítja. Ha kell, ARP-val feloldja a 192.168.1.1 címet. Az első keret cél-MAC-címe az átjáróé, az IP-csomag célja már B.
2. A router feldolgozza a beérkezett keretet. A 192.168.2.20 címhez megtalálja a közvetlenül csatlakozó 192.168.2.0/24 hálózatot. Továbbításkor csökkenti a TTL-t, és frissíti az IPv4-fejléc ellenőrző összegét. Ha a TTL elfogyna, eldobná a csomagot, és rendszerint ICMP Time Exceeded üzenetet küldene.
3. A kimeneti hálózaton szükség esetén ARP-val megkeresi B MAC-címét. Az új Ethernet-keret forrása a router kimeneti interfészének MAC-címe, célja B MAC-címe. A csomagban továbbra is A és B IP-címe szerepel.

**Miért működik ez RIP vagy OSPF nélkül is?** A router mindkét célhálózatot közvetlenül eléri. Az oda-vissza kommunikációhoz B-nek is ismernie kell a visszautat, például a 192.168.2.1 átjárón keresztül. A teljes folyamatot szekvenciadiagrammal és ugrásonkénti címtáblázattal a [NETCOMP-3](../NETCOMP-03/NETCOMP-2022-3_ARP_ICMP_DHCP_hosztok_kommunikacioja.md) mutatja be.

## 3. Hogyan kerül egy útvonal a táblába?

| Megoldás | Működés | Mikor célszerű? |
|---|---|---|
| Közvetlenül csatlakozó | A működő, IP-címmel és maszkkal beállított interfész hálózatát az útválasztó közvetlenül elérhetőként ismeri. | A routerre kötött helyi hálózatoknál. |
| Statikus | Az üzemeltető megadja a célprefixet és a következő ugrást vagy kimenetet. Kiszámítható, kevés protokollforgalommal jár. Egy távoli hiba felismeréséhez külön felügyelet kellhet. | Egyetlen kijáratú telephelynél, stabil útvonalnál vagy tartalék útként. |
| Dinamikus | A routerek protokollüzenetekkel megosztják az elérhetőségi vagy topológiai információkat. Változáskor újraszámolhatják az utakat. Ez memóriát, feldolgozást és hálózati forgalmat igényel. | Több útvonalat kínáló, változó hálózatokban. |

Az **alapértelmezett útvonal** IPv4-ben 0.0.0.0/0. Nulla kezdőbit egyezését követeli meg, ezért minden címre illeszkedik, és csak konkrétabb találat hiányában nyer. Beállítható statikusan, illetve dinamikusan is hirdethető. Ha semmilyen illeszkedő út nincs, a router eldobja a csomagot, és adott esetben ICMP elérhetetlenségi üzenetet küld.

A **lebegő statikus útvonal** (*floating static route*) tartalék. Ugyanahhoz a prefixhez az elsődleges útvonalénál nagyobb adminisztratív távolságot állítunk be. Például egy 110-es OSPF-út mellett a 130-as statikus út csak az elsődleges út kiesésekor nyerhet, ha a következő ugrása elérhető és nincs nála jobb jelölt.

A **szabályalapú útválasztás** (*policy-based routing*, PBR) kivétel a célcím alapú döntés alól. Az üzemeltető által megadott szabály a forráscím, a protokoll vagy a port alapján is választhat következő ugrást. Például a vendéghálózat forgalmát másik internetkijáraton küldheti ki, mint a vállalati forgalmat. Ami egyik szabálynak sem felel meg, az a szokásos táblakeresés szerint halad tovább.

**Így néz ki egy útválasztási tábla** (Cisco, `show ip route`, rövidítve):

```text
Gateway of last resort is 203.0.113.1 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 203.0.113.1
C     192.168.1.0/24 is directly connected, GigabitEthernet0/0
L     192.168.1.1/32 is directly connected, GigabitEthernet0/0
O     10.20.0.0/16 [110/20] via 192.168.1.2, 00:12:31, GigabitEthernet0/0
R     10.20.30.0/24 [120/3] via 192.168.1.3, 00:00:17, GigabitEthernet0/0
```

Az első betű a **forrás**: C = közvetlen, L = az interfész saját címe, S = statikus (a csillag alapértelmezett útvonalra jelölt bejegyzést jelent), R = RIP, O = OSPF, D = EIGRP, B = BGP. A szögletes zárójelben **[adminisztratív távolság / metrika]** áll, a „via” után a következő ugrás.

## 4. Az útválasztó algoritmusok osztályozása

**Elvárt tulajdonságok:** helyesség, egyszerűség, **robusztusság** (hibák, topológiaváltozás után újraindítás nélkül helyreáll), **stabilitás** (konvergál, nem ingadozik), igazságosság és **optimalitás**. Az utóbbi kettő gyakran ellentmond egymásnak.

```mermaid
flowchart TD
  ALG["Útválasztó algoritmusok"] --> NA["Nem adaptív:<br/>a döntéshez nem használnak<br/>friss hálózati állapotot"]
  ALG --> AD["Adaptív:<br/>a topológia vagy a költségek<br/>változására reagálnak"]
  NA --> NA1["Statikus táblák"]
  NA --> NA2["Elárasztás"]
  NA --> NA3["Véletlen továbbítás"]
  AD --> C["Központosított:<br/>központi számítás"]
  AD --> I["Elszigetelt:<br/>csak helyi információ<br/>(fordított tanulás, forró krumpli)"]
  AD --> D["Elosztott:<br/>a szomszédok információt cserélnek"]
  D --> DV["Távolságvektor<br/>(RIP, EIGRP)"]
  D --> LS["Kapcsolatállapot<br/>(OSPF, IS-IS)"]
  D --> PV["Útvonalvektor<br/>(BGP)"]
```

| Módszer | Működés | Előny / hátrány |
|---|---|---|
| **Statikus** | rögzített táblák, kézi beállítás | egyszerű, kiszámítható / nem követi a változást |
| **Elárasztás** (*flooding*) | a csomagot minden kimenetre továbbküldi, a bejövő kivételével. A végtelen sokszorozódást ugrásszámlálóval vagy sorszámmal (a már látott csomagot eldobja) kell korlátozni. | mindig célba ér, és az egyik példány biztosan a legrövidebb úton megy. Robusztus, ezért katonai célra és az OSPF LSA-terjesztésére is használják. / Óriási többletforgalom. |
| **Véletlen** | véletlen kimenetre küld | egyszerű / kiszámíthatatlan, lassú |
| **Központosított adaptív** | egy vezérlő gyűjti az állapotot, számol, és elosztja a szabályokat | átfogó kép áll rendelkezésre / kiesésekor az új döntések elmaradhatnak, a meglévő szabályok még működhetnek |
| **Elszigetelt adaptív** | csak a saját megfigyelései alapján dönt. *Forró krumpli:* a legrövidebb sorú kimenetre. *Fordított tanulás:* a beérkező csomag forráscíméből és ugrásszámából tanulja meg, merre van a feladó (a switchek MAC-tanulása is ilyen). | nincs vezérlőforgalom / nem lát rá az egész hálózatra |
| **Elosztott adaptív** | a routerek rendszeresen információt cserélnek a szomszédaikkal, mindegyik maga számol | **ez a mai gyakorlat**, skálázható és hibatűrő |

Az adaptív algoritmus sem a hálózat pillanatnyi állapotát látja, hanem azt, amit a legutóbbi üzenetek hoztak. A gyakoribb frissítés frissebb képet ad, de több sávszélességet és feldolgozást igényel. A frissítési gyakoriság ezért kompromisszum.

## 5. Dinamikus útválasztó protokollok

Az **autonóm rendszer (AS)** egységes útválasztási politika szerint működő hálózatok együttese, saját AS-számmal. A belső útválasztó protokollok (**IGP**: RIP, OSPF, EIGRP, IS-IS) egy AS-en belül működnek, és a legjobb (legolcsóbb) utat keresik. Az autonóm rendszerek közötti útvonalcserét (**EGP**) az interneten a **BGP** végzi, ahol a **szabályok** (üzleti politika) is számítanak. A protokollokat az alapján is megkülönböztetjük, hogy a router mit tud meg a szomszédaitól, és ebből hogyan dönt.

### 5.1 Távolságvektor – RIP

A router a szomszédaitól megtudja, hogy azok milyen költséggel érik el az egyes hálózatokat. Egy szomszédon át vezető út költségéhez hozzáadja a szomszéd elérésének költségét, majd a legkisebb összeget választja. Ez a **Bellman–Ford-elv**: *d(cél) = min (c(szomszéd) + d_szomszéd(cél))*. Ha két szomszéd 2, illetve 4 ugrást hirdet, és hozzájuk egy-egy ugrás az út, akkor 3 és 5 közül a 3-at választjuk. A router a topológiát nem ismeri, csak azt, hogy „merre, milyen messze” (*routing by rumor*).

A RIP metrikája az **ugrásszám**. **A legnagyobb elérhető távolság 15, a 16 már elérhetetlent jelent.** Ezért a RIP csak kis hálózatokba való. Az időszakos frissítés névleg **30 másodpercenként** az adott interfészen hirdethető összes útvonalat tartalmazza (UDP 520-as port). Ha egy útvonalról 180 másodpercig nem érkezik frissítés, a router érvénytelennek tekinti (16-os metrika), és további 120 másodperc múlva törli a táblából. A **RIPv1 osztályos**: nem továbbítja a maszkot, broadcastként hirdet, és nincs hitelesítése. A **RIPv2 osztály nélküli**: a maszkot is hirdeti, így VLSM-et és CIDR-t is kezel, multicastként (224.0.0.9) hirdet, és hitelesítést is támogat.

**A végtelenig számolás problémája (count-to-infinity).** A fő hátrány, hogy hiba után a szomszédok átmenetileg egymás elavult információira támaszkodhatnak. Legyen a lánc A – B – X, mindkét szakasz költsége 1. A cél X, és most nem használunk hurokmegelőzést. Ha a B–X kapcsolat megszakad, B a régi hirdetés alapján azt hiheti, hogy A-n keresztül eléri X-et, pedig A útja éppen B-n át vezetett.

| Lépés | A távolsága X-hez | B távolsága X-hez |
|---|---|---|
| a hiba előtt | 2 (B-n át) | 1 (közvetlen) |
| a B–X kapcsolat kiesik, B meghallja A hirdetését | 2 | **3 (A-n át!)** |
| A meghallja B új értékét | 4 | 3 |
| B meghallja A új értékét | 4 | 5 |
| … | … | … |
| végül | 16 = elérhetetlen | 16 = elérhetetlen |

Közben a csomagok A és B között **körbejárnak**, amíg a TTL el nem fogy.

**Ellenszerek**

- **Split horizon:** a router az adott interfészen tanult útvonalat ugyanarra az interfészre nem hirdeti vissza.
- **Poison reverse:** visszahirdeti, de elérhetetlenként (16).
- **Route poisoning és kiváltott frissítés** (*triggered update*). A megszűnt elérhetőséget a router 16-os metrikával jelzi. A változás külön frissítést válthat ki, amelyhez rövid késleltetés tartozhat.
- **Hold-down.** Egyes megvalósítások átmenetileg korlátozzák a kiesett célra vonatkozó, bizonytalan információ elfogadását.

### 5.2 Kapcsolatállapot – OSPF

A router felderíti a szomszédait, és a saját kapcsolatainak állapotáról, költségéről küld leírásokat. Ezeket a routerek az adott területen elterjesztik. Az így felépített topológiai adatbázisból minden router saját magát gyökérnek tekintve számít legrövidebbút-fát a **Dijkstra-algoritmussal**. A kiválasztott út a kapcsolati költségek összegét minimalizálja.

```mermaid
flowchart LR
  H["1. Hello-csomagok:<br/>szomszédok felderítése"] --> LSA["2. LSA-k elárasztása:<br/>a saját kapcsolatok<br/>állapota és költsége"]
  LSA --> DB["3. LSDB: közös topológiai kép<br/>területenként, konvergencia után"]
  DB --> SPF["4. SPF (Dijkstra):<br/>legrövidebbút-fa<br/>saját magától"]
  SPF --> T["5. A legjobb utak<br/>a RIB-be, FIB-be"]
```

- **Hello-üzenetek.** A szomszédok felderítését és az elérhetőség figyelését szolgálják. Például 10 másodperces Hello és 40 másodperces Dead időzítőnél 40 másodperc üzenetkimaradás után a szomszédot kiesettnek tekintjük. Az értékek beállítás- és hálózattípus-függők.
- **LSA** (*Link State Advertisement*). Az új példány az általa leírt állapotot tartalmazza. Egy kapcsolat kiesésekor például a router a kapcsolatait felsoroló leírást frissíti, így a többi router újraszámolhatja az útvonalakat. Van időszakos frissítés és kezdeti adatbázis-szinkronizálás is.
- **Három részfolyamat.** A *Hello* felépíti és figyeli a szomszédságot. Az *adatbázis-csere* (Exchange) egy új szomszédsággal szinkronizálja az LSDB-t. Az *elárasztás* (Flooding) nyugtázással terjeszti a megváltozott LSA-kat.
- **Költség** (*cost*). Egy 100 Mb/s referencia-sávszélességű Cisco-példában a referencia és a vonali sebesség hányadosából, legalább 1-es értékkel számolunk. A 10 Mb/s-os kapcsolat költsége 10, a 100 Mb/s-osé és az 1 Gb/s-osé egyaránt 1. Nagyobb referenciaértékkel a két gyorsabb kapcsolat is megkülönböztethető.
- **Területek** (*area*): nagy hálózatban a területekre bontás korlátozza a részletes topológiai információ terjedését. A **0-s terület a gerinc**, a többi terület a területhatár-routereken (ABR) át kapcsolódik hozzá. Ez csökkenti az LSDB méretét és az SPF-számítások számát.
- **Wildcard maszk** (Cisco-konfiguráció). Az OSPF `network` parancsában a hálózatot a maszk bitenkénti inverzével adjuk meg. A 0 bit egyezést követel, az 1 bit bármi lehet. A /24-hez 0.0.0.255, a /30-hoz 0.0.0.3 tartozik, tehát nem csak egész oktettek jelölhetők ki.
- Nyílt szabvány (RFC 2328), osztály nélküli, közvetlenül IP fölött fut (protokollszám 89). Közös közegen (például Ethernet) a forgalom csökkentésére kijelölt routert (DR) és tartalékát (BDR) választanak.

**Példa – metrika és döntés.** Ha a közvetlen kapcsolat költsége 20, a két köztes szakaszé 5 és 5, az OSPF a 10 összköltségű kerülőt választja. Ugyanebben a helyzetben az ugrásszámot figyelő RIP a rövidebb ugrásszámú (közvetlen) utat részesítené előnyben.

```mermaid
flowchart LR
  R1(("R1")) ---|"költség 20<br/>(RIP ezt választja: 1 ugrás)"| R3(("R3"))
  R1 ===|"költség 5"| R2(("R2"))
  R2 ===|"költség 5"| R3
```

*A vastag vonal az OSPF választása: 5 + 5 = 10 < 20.*

Az **IS-IS** szintén kapcsolatállapot-alapú protokoll, nagy szolgáltatói hálózatokban gyakori. Közvetlenül az adatkapcsolati réteg fölött fut, nem IP-ben.

### 5.3 EIGRP és BGP

Az **EIGRP** fejlett távolságvektor-alapú belső protokoll, amelyet a Cisco fejlesztett (2016 óta tájékoztató RFC 7868 írja le). A **DUAL** algoritmussal választ hurokmentes utakat. A legjobb út (*successor*) mellett lehet előre igazolt hurokmentes tartalék (*feasible successor*). Ha van ilyen, gyorsan átválthat rá. Ha nincs, a DUAL a szomszédokat is bevonhatja a keresésbe. A kezdeti útvonalcsere után a módosult útvonalakról részleges frissítés küldhető. Alapbeállításban a metrikájában az út legkisebb sávszélessége és az összesített késleltetés is szerepet kap. Régen „hibrid” protokollnak is nevezték.

A **BGP** útvonalvektor-alapú. A meghirdetett prefix mellett útvonaljellemzőket is küld, köztük az érintett autonóm rendszerek sorozatát (**AS_PATH**). A saját AS számának felismerése segít a hurkok megelőzésében. A választást az üzemeltető szabályai is befolyásolják. Egy hálózat például előnyben részesítheti egyik szolgáltatóját akkor is, ha rajta keresztül több AS-t érint az út. **TCP-n** (179-es port) fut. Az AS-ek közötti változata az **eBGP**, az AS-en belüli az **iBGP**. Az interneten ez az AS-ek közötti útvonalcsere meghatározó protokollja.

**Konvergencia** során egy változás után az érintett routerek frissítik információikat, amíg ismét egymással összhangban lévő, stabil útvonalakat használnak. Az egyes routerek más helyen vannak, ezért a tábláik tartalma eltérhet. Az átmenetben rövid kiesés vagy továbbítási hurok is felléphet.

### 5.4 Összehasonlítás

| | RIP (v2) | OSPF | EIGRP | BGP |
|---|---|---|---|---|
| Típus | IGP, távolságvektor | IGP, kapcsolatállapot | IGP, fejlett távolságvektor | EGP, útvonalvektor |
| Algoritmus | Bellman–Ford | Dijkstra (SPF) | DUAL | szabályalapú legjobbút-választás |
| Metrika | ugrásszám (max. 15) | költség (sávszélesség alapján) | sávszélesség + késleltetés | útvonaljellemzők (AS_PATH, szabályok) |
| Frissítés | időszakos és kiváltott | LSA-k elárasztása és frissítése | kezdeti csere, majd részleges frissítés | kezdeti hirdetés, majd változások TCP-n |
| Hiba utáni döntés | elavult hírek lassíthatják | hibafelismerés és új SPF-számítás | gyors váltás, ha van megfelelő tartalék | szabályok és alternatív utak függvénye |
| Mit kell tárolni? | elérhetőség és távolság | területi topológia | szomszédok és útjelöltek | elfogadott prefixek és attribútumaik |
| Alapértelmezett AD (Cisco) | 120 | 110 | 90 (belső), 170 (külső) | 20 (eBGP), 200 (iBGP) |
| Szabvány | nyílt (RFC 2453) | nyílt (RFC 2328) | Cisco (RFC 7868, tájékoztató) | nyílt (RFC 4271) |

## 6. Útvonalválasztási példa – melyik szám mikor számít?

Három különböző kérdésre három különböző szám ad választ:

1. **Metrika** – *egy protokollon belül:* az adott prefixhez vezető utak közül melyik a legjobb? RIP-nél az ugrásszám, OSPF-nél a költség.
2. **Adminisztratív távolság (AD)** – *protokollok között:* ha ugyanarra a prefixre több forrás is kínál utat, melyiknek higgyünk? Minél kisebb, annál megbízhatóbb.
3. **Leghosszabb prefix** – *továbbításkor:* a táblában lévő, a célcímre illeszkedő prefixek közül melyiket használjuk?

**A tábla felépítésekor** egy protokoll a saját metrikájával hasonlítja össze az adott prefixhez vezető utakat. Azonos prefixhez több forrás is kínálhat útvonalat. Cisco-eszközökön a források közötti preferenciát az adminisztratív távolság fejezi ki.

| Forrás | Közvetlen | Statikus | eBGP | EIGRP (belső) | OSPF | IS-IS | RIP | iBGP |
|---|---|---|---|---|---|---|---|---|
| **AD** | 0 | 1 | 20 | 90 | 110 | 115 | 120 | 200 |

Ezek beállítható, gyártófüggő értékek. Az OSPF 110-es AD-je és a RIP 3 ugrásos metrikája különböző kérdésre válaszol. Ha egy protokollon belül több egyenlő metrikájú út van, a router **terheléselosztást** végezhet közöttük (ECMP).

**Továbbításkor** a már kiválasztott útvonalak közül a célcímre illeszkedő leghosszabb prefixet keressük. Tegyük fel, hogy az alábbi bejegyzések mind aktívak.

| Célprefix | Következő ugrás | Forrás |
|---|---|---|
| 0.0.0.0/0 | R1 | statikus |
| 10.0.0.0/8 | R2 | statikus |
| 10.20.0.0/16 | R3 | OSPF |
| 10.20.30.0/24 | R4 | RIP |

A **10.20.30.42** cím mind a négyre illeszkedik. A /24 rögzíti a legtöbb kezdőbitet, ezért R4 következik. A **10.20.31.42** már eltér a harmadik oktettben, így R3 a következő ugrás. Ha a /24 kiesik, az első címhez is a /16 lesz a legpontosabb találat. Ha viszont ugyanahhoz a /24-hez OSPF és RIP is ajánl utat, a fenti alapértékekkel az OSPF útja kerülne előnybe a tábla összeállításánál.

## 7. Gyakori tévedések

Ezek az örökölt jegyzetekben is előfordulnak.

- A 0 (közvetlen), 1 (statikus), 90 (EIGRP), 110 (OSPF), 120 (RIP) értékek **nem metrikák**, hanem **adminisztratív távolságok**. A metrika egy protokollon belül hasonlít össze utakat.
- A RIP-ben a **15 ugrás a legnagyobb elérhető távolság**, a 16 már elérhetetlent jelent. Nem igaz, hogy „maximum 16 ugrás”.
- A **RIPv1 osztályos**, nem támogatja a CIDR-t. A CIDR- és a VLSM-támogatás a RIPv2 újdonsága.
- Az EIGRP nem vált „nyílt szabvánnyá” a szó szoros értelmében. A Cisco 2013-ban nyilvánosságra hozta, a leírása tájékoztató (*informational*) RFC.
- A split horizon nem a hiba példája, hanem az egyik **ellenszere** a végtelenig számolásnak.
- **Szomszédfigyelés és útvonalfrissítés.** A RIP időszakos útvonalhirdetése és az OSPF Hello más célt szolgál. Az EIGRP Hello és a BGP KEEPALIVE útvonalváltozás nélkül is megjelenhet.
- Két közvetlenül csatlakozó hálózat közötti forgalomhoz **nem kell útválasztó protokoll**.

## Szóbeli próba

1. Rajzold fel a bemenetet, a kapcsolómezőt és a kimenetet. Hol jelenik meg a vezérlőprocesszor munkájának eredménye?
2. Mi van a RAM-ban, a ROM-ban, a flash-ben és az NVRAM-ban? Mi történik, ha nem mentjük a running-configot?
3. Mutasd be A és B példáján, hogyan változnak a MAC-címek és a TTL, és melyik eszköz indítja a második ARP-kérést.
4. Magyarázd el, miért lehet egy alapértelmezett útvonal statikus vagy dinamikus is. Mi a lebegő statikus útvonal?
5. Osztályozd az útválasztó algoritmusokat. Mi az elárasztás előnye és hátránya?
6. Játszd le a végtelenig számolást egy háromrouteres láncon. Mi segít ellene?
7. Írd le az OSPF működésének öt lépését. Mitől lehet gyorsabb a konvergencia, mint RIP esetén?
8. Hasonlítsd össze, mit hirdet a RIP, az OSPF és a BGP. Mondj olyan esetet, amikor két protokoll eltérő utat választana.
9. Takard le a táblázat alatti megoldást. Merre menne a 10.99.1.2 és a 192.0.2.8 címre küldött csomag? Az első R2, a második R1 felé.
10. Mit jelent egy táblabejegyzésben az `O 10.20.0.0/16 [110/20]`?

## Források

- [Hivatalos tételsor](../../README.md#netcomp) – `netcomp-2022-hu-221024020330.pdf`, NETCOMP-2022-5. Összevetéshez `5_NETCOMP-2022-5.pdf`, 1–4. o., valamint `5_2022.docx`.
- `HÁLÓ_TÉTEL_KIDOLGOZÁS.pdf` – 8/A, 105–108. o. (router, forgalomirányítás, algoritmusok).
- [RIPv2 – RFC 2453](https://www.rfc-editor.org/rfc/rfc2453.html), [OSPFv2 – RFC 2328](https://www.rfc-editor.org/rfc/rfc2328.html), [BGP – RFC 4271](https://www.rfc-editor.org/rfc/rfc4271.html), [IPv4-továbbítás – RFC 1812](https://www.rfc-editor.org/rfc/rfc1812.html), [EIGRP – RFC 7868](https://www.rfc-editor.org/rfc/rfc7868.html).
- [Cisco – adminisztratív távolság és azonos prefixek](https://www.cisco.com/c/en/us/support/docs/ip/border-gateway-protocol-bgp/15986-admin-distance.html).
