# NETCOMP-2022-4 – Az IPv4 protokoll, címzés és alhálózatok

> Ismertesse az IPv4 protokollt és az IPv4 címzési rendszert. Mutassa be az IPv4 alhálózatok kialakításának elvét.

**A felelet váza:** az IP szerepe és tulajdonságai → az IPv4-fejléc mezői, darabolás → a cím felépítése (hálózat- és hosztrész) → osztályos címzés és problémái → CIDR, összevonás → különleges és privát címek, kiosztás → alhálózatok: maszk, számítás lépései, példák, VLSM.

## 1. Az IPv4 protokoll

Az **IP** (*Internet Protocol*, 4-es változat: RFC 791, 1981) az Internet **hálózati rétegének** (OSI 3. réteg) protokollja. Feladata, hogy a **datagramokat** a forrás hoszttól a cél hosztig eljuttassa, akár sok, eltérő technológiájú hálózaton át.

**Tulajdonságai**

- **Összeköttetés nélküli, csomagkapcsolt:** nincs kapcsolatfelépítés. Minden datagram önállóan, a fejlécében lévő célcím alapján halad, a csomagok akár más-más úton.
- **Best effort, nem megbízható:** nincs nyugtázás és újraküldés, és nincs garancia a kézbesítésre, a sorrendre vagy a duplikáció elkerülésére. Ezeket szükség esetén a szállítási réteg (TCP) oldja meg. A hibákat az ICMP jelzi vissza.
- **Csak a fejlécet ellenőrzi:** a fejléc ellenőrző összege a fejléc sérülését észleli, a hasznos adatét nem.
- **Hálózatfüggetlen:** bármilyen adatkapcsolati technológia fölött működik. Ha a csomag nagyobb a következő szakasz **MTU**-jánál (a legnagyobb átvihető egység, Ethernetnél 1500 bájt), a DF bittől függően darabolás vagy eldobás következik.
- **Egyszerű:** a tiszta IP-továbbítás nem igényel kapcsolatonkénti állapotot, a „nehéz munka” a végpontokban történik (end-to-end elv). Ez tette olcsóvá és jól skálázhatóvá.

### 1.1 Az IPv4-fejléc

A fejléc **legalább 20 bájt**, opciókkal legfeljebb 60 bájt. 32 bites sorokban szokás ábrázolni:

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Verzió |  IHL  |   DSCP    |ECN|         Teljes hossz          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Azonosító            |Jelz.|     Darabeltolás        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|      TTL      |   Protokoll   |   Fejléc ellenőrző összege    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Forrás IP-cím                          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         Cél IP-cím                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                 Opciók (0–40 bájt)            |   Kitöltés    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

| Mező | Bit | Jelentés |
|---|---|---|
| **Verzió** | 4 | 4 = IPv4. Ez alapján dolgozza fel a fogadó a csomagot, így az IPv4 és az IPv6 párhuzamosan élhet. |
| **IHL** (fejléchossz) | 4 | a fejléc hossza 32 bites szavakban: 5–15, azaz 20–60 bájt. Az opciók miatt változó. |
| **Szolgáltatás típusa** (ToS → DS) | 8 | eredetileg precedencia és késleltetés/átbocsátás/megbízhatóság bitek. Ma **DSCP** (6 bit, szolgáltatási osztály QoS-hez, például VoIP-prioritás) és **ECN** (2 bit, torlódásjelzés eldobás nélkül). |
| **Teljes hossz** | 16 | a teljes datagram (fejléc és adat) hossza bájtban, legfeljebb **65 535** |
| **Azonosító** | 16 | egy datagram **minden darabja ugyanazt** az azonosítót kapja, a cél a forráscím, célcím, protokoll és azonosító együttese alapján csoportosítja őket |
| **Jelzők** (flags) | 3 | 0. bit: fenntartott (0). **DF** (*Don't Fragment*): tilos darabolni. **MF** (*More Fragments*): még jön darab, az utolsó darabban 0. |
| **Darabeltolás** | 13 | a darab helye az eredeti adatrészben, **8 bájtos egységekben** (13 biten így a teljes 65 535 bájt címezhető) |
| **TTL** (*Time To Live*) | 8 | **minden továbbító router legalább 1-gyel csökkenti**. Ha 0 lesz, eldobja, és ICMP Time Exceeded üzenetet küld. Megakadályozza a végtelen körözést. Az RFC eredetileg másodpercben értelmezte, a gyakorlatban ugrásszám. Tipikus kezdőérték 64 vagy 128, legfeljebb 255. |
| **Protokoll** | 8 | melyik felső protokollnak kell átadni az adatot: 1 = ICMP, 6 = TCP, 17 = UDP, 89 = OSPF |
| **Fejléc ellenőrző összege** | 16 | csak a fejlécre számolják. **Minden router újraszámolja**, mert a TTL változik. |
| **Forrás- és cél-IP-cím** | 32 + 32 | a végpontok címe. Útközben NAT nélkül nem változik (a MAC-címekkel ellentétben). |
| **Opciók és kitöltés** | 0–320 | például útvonal-rögzítés, forrás által előírt útvonal, időbélyeg. Ritkán használják, és biztonsági okból gyakran szűrik. A kitöltés 32 bit többszörösére egészít ki. |

### 1.2 Darabolás (fragmentáció)

Ha egy router olyan szakaszra továbbítana, amelynek az MTU-ja kisebb a datagramnál, akkor:

- ha a **DF = 0**, **feldarabolja**. Minden darab teljes IP-fejlécet kap, ugyanazzal az azonosítóval, a megfelelő eltolással, az utolsó kivételével MF = 1-gyel. Az adatrész hossza (az utolsó darab kivételével) 8 többszöröse.
- ha a **DF = 1**, **eldobja**, és ICMP „Fragmentation needed” üzenetet küld (Destination Unreachable, 4-es kód). Erre épül a **Path MTU Discovery**: a forrás így megtanulja a legkisebb MTU-t az úton, és eleve kisebb csomagokat küld.

**Összerakni csak a célhoszt** rakja össze a darabokat, a routerek nem. Ha egy darab elveszik, az egész datagram elveszik.

**Példa.** Egy 4000 bájtos datagram (20 bájt fejléc és 3980 bájt adat) halad egy 1500-as MTU-jú szakaszon. Egy darabba 1500 − 20 = **1480** bájt adat fér (ez osztható 8-cal).

| Darab | Adat (bájt) | Teljes hossz | Eltolás (× 8 bájt) | MF |
|---|---|---|---|---|
| 1. | 1480 | 1500 | 0 | 1 |
| 2. | 1480 | 1500 | 185 (= 1480 / 8) | 1 |
| 3. | 1020 | 1040 | 370 (= 2960 / 8) | 0 |

## 2. Az IPv4 címzési rendszer

### 2.1 A cím felépítése

Az IPv4-cím **32 bites** szám, így kb. 4,3 milliárd cím lehetséges. Négy, ponttal elválasztott decimális bájttal írjuk le (*dotted decimal*): `192.168.1.10` = `11000000.10101000.00000001.00001010`.

- A cím **két részből** áll: **hálózatrész** (*network ID*, prefix), amely azonos minden gépnél ugyanazon a hálózaton, és **hosztrész** (*host ID*), amely a hálózaton belül azonosít.
- Hogy hol a határ a kettő között, azt ma a **prefixhossz** vagy **maszk** adja meg (lásd a 3. fejezetet), régen a cím osztálya.
- Az IP-cím egy **interfészt** azonosít, nem egy gépet. Egy routernek interfészenként van címe, egy gépnek több is lehet. NAT mögött több gép osztozhat egy nyilvános címen, és a cím változhat is (DHCP).

**Címtípusok:** **unicast** (egy interfész), **broadcast** (a hálózat összes gépe), **multicast** (egy feliratkozott csoport, 224.0.0.0/4). Létezik még az **anycast**: ugyanaz a cím több helyen van, és a legközelebbi válaszol (például DNS-gyökérszerverek).

### 2.2 Osztályos címzés (classful, 1981–1993)

Eredetileg a cím **első bitjei** határozták meg az osztályt, és ezzel a hálózatrész hosszát.

| Osztály | Kezdő bitek | Első bájt | Alapértelmezett maszk | Hálózatok száma | Hoszt hálózatonként |
|---|---|---|---|---|---|
| **A** | `0` | 1–126 (a 0 és a 127 fenntartott) | 255.0.0.0 (/8) | 2⁷ = 128, ebből 126 használható | 2²⁴ − 2 = 16 777 214 |
| **B** | `10` | 128–191 | 255.255.0.0 (/16) | 2¹⁴ = 16 384 | 2¹⁶ − 2 = 65 534 |
| **C** | `110` | 192–223 | 255.255.255.0 (/24) | 2²¹ = 2 097 152 | 2⁸ − 2 = 254 |
| **D** | `1110` | 224–239 | – | multicast csoportcímek | – |
| **E** | `1111` | 240–255 | – | kísérleti, fenntartott | – |

**Mi a −2?** Hagyományos, legfeljebb /30-as IPv4-alhálózatban két cím nem adható ki gépnek: a **hálózatcím** (a hosztrész csupa 0, például 192.168.1.0) és a **broadcast cím** (a hosztrész csupa 1, például 192.168.1.255).

**Az osztályos rendszer problémái**

- **Címpazarlás:** egy 300 gépes cégnek a C (254) kevés volt, ezért B-t kapott 65 534 címmel. A B-tartomány így gyorsan fogyott.
- **Az útválasztási táblák robbanása:** sok kis C-hálózat külön-külön bejegyzést igényelt a gerinc routereiben.

### 2.3 CIDR – osztály nélküli címzés

A **CIDR** (*Classless Inter-Domain Routing*, RFC 1519 / 4632, 1993) megszüntette az osztályhatárokat. A hálózatrész hossza **tetszőleges** lehet, és a cím után **/prefixhossz** formában adjuk meg: `203.0.113.0/26`.

- **Rugalmas kiosztás:** egy szervezet az igényéhez illeszkedő, kettőhatvány méretű blokkot kaphat (például /22 = 1024 cím).
- **Útvonal-összevonás (aggregáció, supernetting):** az egymás melletti, egy irányba vezető blokkok **egyetlen bejegyzéssel** hirdethetők. Így kisebbek a routerek táblái.
- A routerek ezért a **leghosszabb egyező prefix** (*longest prefix match*) szerint továbbítanak, ahogy a [NETCOMP-5](../NETCOMP-05/NETCOMP-2022-5_Routerek_es_forgalomiranyitas.md) is mutatja.

**Összevonás lépései:** írjuk fel a hálózatcímeket binárisan, számoljuk meg balról az **egyező bitek** számát (ez lesz a prefixhossz), a többi bitet pedig nullázzuk.

| Hálózat | 3. bájt binárisan |
|---|---|
| 200.1.8.0/24 | 000010**00** |
| 200.1.9.0/24 | 000010**01** |
| 200.1.10.0/24 | 000010**10** |
| 200.1.11.0/24 | 000010**11** |

Az első két bájt (16 bit) és a 3. bájt első 6 bitje egyezik, ez 16 + 6 = 22 bit, tehát az összevont hálózat **200.1.8.0/22**. Az összevonás csak akkor pontos, ha a blokkok együtt egy kettőhatvány méretű, a határán kezdődő tartományt adnak ki.

### 2.4 Különleges és privát címek

| Tartomány | Jelentés |
|---|---|
| hosztrész csupa 0 | **hálózatcím**, a hálózat azonosítója, gépnek nem adható |
| hosztrész csupa 1 | **irányított broadcast**, az adott hálózat összes gépe |
| 255.255.255.255 | **korlátozott broadcast**, a helyi hálózat, a router nem továbbítja (például a DHCP Discover célja) |
| 0.0.0.0 | „ez a gép, még nincs címem” (a DHCP forráscíme), illetve az útválasztásban **alapértelmezett útvonal** (0.0.0.0/0) |
| **127.0.0.0/8** | **loopback**, a gép saját magát éri el, a csomag nem megy ki a hálózatra (127.0.0.1, `localhost`) |
| **10.0.0.0/8** | **privát** (RFC 1918), 16 777 216 cím |
| **172.16.0.0/12** | **privát**, 172.16.0.0–172.31.255.255, 1 048 576 cím |
| **192.168.0.0/16** | **privát**, 192.168.0.0–192.168.255.255, 65 536 cím |
| 169.254.0.0/16 | **link-local** (APIPA), automatikus cím, ha nincs DHCP |
| 100.64.0.0/10 | szolgáltatói NAT (CGNAT) belső címtartománya |
| 224.0.0.0/4 | multicast (a régi D osztály) |
| 240.0.0.0/4 | fenntartott (a régi E osztály) |

A **privát címek** az Interneten nem útválaszthatók. Bármely szervezet szabadon használhatja őket a saját hálózatán, és kifelé a **NAT** (címfordítás) cseréli nyilvános címre.

**Ki osztja ki a címeket?** Hierarchikusan: az **IANA** (az ICANN keretében) nagy blokkokat ad a regionális regisztrátoroknak (**RIR**, Európában a **RIPE NCC**). Ezek a helyi regisztrátoroknak, jellemzően szolgáltatóknak (**LIR / ISP**) osztanak tovább, ők pedig az ügyfeleknek.

**A címek elfogyása:** az IANA szabad IPv4-készlete 2011-ben, a RIPE NCC-é 2019-ben fogyott el. Átmeneti megoldás a CIDR, a privát címek és a NAT, tartós megoldás az **IPv6** (128 bites címek).

## 3. Alhálózatok kialakítása (subnetting)

### 3.1 Miért bontunk alhálózatokra?

- **Kisebb szórási tartományok** akkor jönnek létre, ha az alhálózatokat külön VLAN-okba vagy külön fizikai szegmensekre helyezzük. Pusztán a maszk módosításával az Ethernet-broadcast még ugyanazokra a portokra jut el.
- **Hatékonyabb címhasználat:** a kapott blokk a tényleges igényekhez igazítható.
- **Szervezeti és biztonsági elkülönítés:** például külön alhálózat a vezetőségnek, a vendégeknek, a szervereknek. Közöttük a router vagy tűzfal szabályozza a forgalmat.
- **Egyszerűbb kezelés és hibakeresés, hierarchikus útválasztás:** kívülről elég az egész blokkot ismerni, a belső bontás csak a szervezet routereire tartozik.

### 3.2 Az alhálózati maszk

A **maszk** 32 bites szám, amely a hálózatrész (a prefix és az alhálózat-rész) helyén **1**, a hosztrész helyén **0**. Az egyesek **folytonosan, balról** állnak, ezért egy bájtban csak ezek az értékek fordulhatnak elő: **0, 128, 192, 224, 240, 248, 252, 254, 255**.

- **hálózatcím** = IP-cím **ÉS** maszk
- **hosztrész** = IP-cím **ÉS** (**NEM** maszk)
- **broadcast cím** = hálózatcím **VAGY** (**NEM** maszk)

Az alhálózatok kialakításakor a **hosztrészből „kölcsönveszünk” biteket** az alhálózat azonosítására. Ha *s* bitet veszünk el, és *h* hosztbit marad:

$$\text{alhálózatok száma} = 2^{s}, \qquad \text{kiosztható hosztok alhálózatonként} = 2^{h} - 2, \qquad \text{blokkméret} = 2^{h}$$

Ha a maszk egy bájtja nem 0 vagy 255, abban a bájtban a hálózatcímek lépésköze 256 − az adott bájt. Például 255.255.255.**224**-nél 256 − 224 = 32, ezért az alhálózatok 0, 32, 64, … címen kezdődnek.

**Gyakori prefixek (az utolsó bájtban)**

| Prefix | Maszk | Blokkméret | Kiosztható hoszt |
|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 (klasszikus pont-pont kapcsolat) |
| /31 | 255.255.255.254 | 2 | 2, csak pont-pont kapcsolaton (RFC 3021), nincs hálózat- és broadcast cím |
| /32 | 255.255.255.255 | 1 | egyetlen hoszt (például loopback-interfész, útvonal egy gépre) |

### 3.3 A tervezés lépései

```mermaid
flowchart TD
  A["Igények felmérése:<br/>hány alhálózat, alhálózatonként hány hoszt?"] --> B["Hosztbitek: a legkisebb h,<br/>amelyre 2^h − 2 ≥ hosztigény"]
  B --> C["Alhálózat-bitek: a legkisebb s,<br/>amelyre 2^s ≥ alhálózat-igény"]
  C --> D{"Elfér a kapott blokkban?<br/>(eredeti prefix + s + h ≤ 32)"}
  D -->|nem| E["Nagyobb címblokk kell,<br/>vagy VLSM-mel kell takarékoskodni"]
  D -->|igen| F["Új maszk = eredeti prefix + s.<br/>Blokkméret = 2^h"]
  F --> G["Alhálózatok felsorolása blokkméretenként:<br/>hálózatcím, első és utolsó hoszt, broadcast"]
  G --> H["Címek kiosztása:<br/>átjáró (gyakran az első hoszt), szerverek, DHCP-tartomány"]
```

### 3.4 1. példa – egyenlő alhálózatok (FLSM)

A **192.168.1.0/24** hálózatot **4** egyforma alhálózatra kell bontani. 2² = 4, ezért **2 bitet** veszünk kölcsön: /24 + 2 = **/26** (255.255.255.192). 6 hosztbit marad, a blokkméret 64, alhálózatonként 2⁶ − 2 = **62** hoszt.

| Alhálózat | Hálózatcím | Első hoszt | Utolsó hoszt | Broadcast |
|---|---|---|---|---|
| 1. | 192.168.1.0/26 | 192.168.1.1 | 192.168.1.62 | 192.168.1.63 |
| 2. | 192.168.1.64/26 | 192.168.1.65 | 192.168.1.126 | 192.168.1.127 |
| 3. | 192.168.1.128/26 | 192.168.1.129 | 192.168.1.190 | 192.168.1.191 |
| 4. | 192.168.1.192/26 | 192.168.1.193 | 192.168.1.254 | 192.168.1.255 |

### 3.5 2. példa – egy címből a hálózat adatai

**Feladat:** mi a hálózatcím, a broadcast cím és a kiosztható tartomány a **192.168.2.84/28** címnél?

- /28 → maszk 255.255.255.**240** = `11110000`. Az utolsó bájtban 4 hálózat- és 4 hosztbit van.
- 84 = `0101 0100`. A hosztbitek nullázása után `0101 0000` = **80**, ez a **hálózatcím: 192.168.2.80**.
- A hosztbitek csupa 1-re állításával `0101 1111` = 95, ez a **broadcast: 192.168.2.95**.
- **Kiosztható:** 192.168.2.81 – 192.168.2.94, azaz 2⁴ − 2 = **14** hoszt.

**Gyorsabban, blokkmérettel:** 256 − 240 = 16. A 16 többszörösei közül a 84 alatti legnagyobb a 80, a következő blokk 96-nál kezdődik, így a broadcast 95.

**Nehezebb változat:** **172.16.45.200/20.** A maszk 255.255.**240**.0, így a blokkméret a **3. bájtban** 16. A 45 alatti legnagyobb 16-többszörös a 32. Ezért a hálózatcím **172.16.32.0**, a broadcast **172.16.47.255**, a kiosztható tartomány 172.16.32.1 – 172.16.47.254, ami 2¹² − 2 = **4094** hoszt.

### 3.6 3. példa – változó hosszúságú maszk (VLSM)

A **VLSM** (*Variable Length Subnet Mask*) azt jelenti, hogy egy hálózaton belül **különböző méretű** alhálózatokat alakítunk ki, mindegyiket az igényhez igazítva. Így sokkal kevesebb cím vész el, mint egyforma alhálózatokkal.

**Feladat:** a 192.168.10.0/24 blokkból: „A” LAN 100 gép, „B” LAN 50 gép, „C” LAN 20 gép, valamint 2 router–router pont-pont kapcsolat.
**Módszer:** **a legnagyobb igénytől a legkisebb felé** haladunk, mindig a következő szabad, a blokkméret határán kezdődő címtől.

| Alhálózat | Igény | Prefix (kiosztható) | Hálózatcím | Hoszttartomány | Broadcast |
|---|---|---|---|---|---|
| A LAN | 100 | /25 (126) | 192.168.10.0 | .1 – .126 | .127 |
| B LAN | 50 | /26 (62) | 192.168.10.128 | .129 – .190 | .191 |
| C LAN | 20 | /27 (30) | 192.168.10.192 | .193 – .222 | .223 |
| 1. pont-pont | 2 | /30 (2) | 192.168.10.224 | .225 – .226 | .227 |
| 2. pont-pont | 2 | /30 (2) | 192.168.10.228 | .229 – .230 | .231 |
| *szabad* | | | 192.168.10.232 – .255 | | |

Egyforma alhálózatokkal ez nem férne el: a 100 gép miatt /25 kellene mindenhova, de /25-ből csak kettő van egy /24-ben.

```mermaid
flowchart TD
  N24["192.168.10.0/24"] --> A25["192.168.10.0/25<br/>A LAN (100 gép)"]
  N24 --> R25["192.168.10.128/25"]
  R25 --> B26["192.168.10.128/26<br/>B LAN (50 gép)"]
  R25 --> R26["192.168.10.192/26"]
  R26 --> C27["192.168.10.192/27<br/>C LAN (20 gép)"]
  R26 --> R27["192.168.10.224/27"]
  R27 --> P1["192.168.10.224/30<br/>1. pont-pont"]
  R27 --> P2["192.168.10.228/30<br/>2. pont-pont"]
  R27 --> F["192.168.10.232–255<br/>szabad"]
```

*A VLSM-tervezés egy blokk ismételt felezése. Mindig a még szabad, megfelelő méretű feléből adunk.*

**Alhálózatok és útválasztás:** az alhálózatokat router (vagy L3 switch) köti össze, minden alhálózat a router egy-egy interfészén (vagy VLAN-ján) van. Az osztályos útválasztó protokollok (RIPv1) nem hirdetik a maszkot, ezért a VLSM-hez osztály nélküli protokoll kell (RIPv2, OSPF, EIGRP).

## 4. Gyakori tévedések

Ezek az örökölt jegyzetekben is előfordulnak.

- Az A osztályban hálózatonként **2²⁴ − 2** (= 16 777 214) hoszt van, nem 2³² − 2.
- A privát C-tartomány **192.168.0.0 – 192.168.255.255** (192.168.0.0/16, 256 db /24). A 192.168.0.x is privát. A történeti C osztályban összesen **2 097 152** különböző /24 volt. Ebből 256 esik ebbe a privát blokkba. A maradék sem mind szabadon kiosztható.
- A címosztályt nem a maszk határozza meg, hanem a cím **első bitjei** (0, 10, 110, 1110, 1111). A maszk a hálózatrész hosszát adja meg.
- Egy /27-ben a **hosztrész** 0 és 31 értéke foglalt. A 192.168.1.64/27 esetén ezért a .64 és a .95 a két határcím, a .65–.94 közötti 30 cím osztható ki.
- Az IP **végez** hibadetektálást, de **csak a fejlécre** (fejléc ellenőrző összeg). A hasznos adat sértetlenségét és a hibajavítást a felsőbb rétegek végzik.
- A DSCP/ToS szerepét azért alakították át, mert a **ToS-biteket** a legtöbb eszköz nem vette figyelembe. Ennek az IHL-hez nincs köze.
- Ha a datagram meghaladja a kimenő interfész MTU-ját és **DF = 1**, a router nem darabolhatja fel. Eldobja a csomagot, és normál unicast esetben ICMP „Fragmentation Needed” hibával értesíti a küldőt. A küldő így kisebb csomagméretet választhat (Path MTU Discovery).
- Az IPv6 *jumbogram* 65 535 bájtnál nagyobb IPv6-hasznos terhet visz. Az Ethernet *jumbo frame* a szokásos 1500 bájtnál nagyobb **adatrészt** hordoz. A normál Ethernet-keret a fejléccel és az FCS-sel együtt is lehet 1518 bájt.
- Nem a címosztályok tették hatékonyabbá a kiosztást, hanem éppen **a megszüntetésük (CIDR)**. A **CIDR** és a **VLSM** sem ugyanaz. A CIDR az osztály nélküli kiosztás és útvonal-összevonás az Interneten, a VLSM a különböző maszkok használata egy szervezet saját alhálózatainál.
- A címeket nem az ICANN „utalja ki 2007 óta”, hanem az **IANA → RIR (RIPE NCC) → LIR/ISP** hierarchia.

## Szóbeli próba

1. Sorold fel az IP négy legfontosabb tulajdonságát. Miért „best effort”?
2. Rajzold fel az IPv4-fejlécet. Mely mezőket módosítja minden router, és miért?
3. Daraboljunk fel egy 3000 bájtos datagramot (20 + 2980 bájt) 1500-as MTU-ra. Mik lesznek a darabok eltolásai? *(0, 185, 370, az adatméretek 1480, 1480, 20)*
4. Mi a különbség az osztályos és a CIDR-címzés között? Vond össze: 10.1.4.0/24 – 10.1.7.0/24. *(10.1.4.0/22)*
5. Sorold fel a privát tartományokat és a loopback-címet. Mire jó a 169.254.x.x?
6. Mi a hálózatcím, a broadcast és a hoszttartomány a 10.20.30.77/27 címnél? *(10.20.30.64, .95, .65–.94)*
7. Egy /24-ből 6 egyforma alhálózat kell. Mekkora a maszk, és hány gép fér egy alhálózatba? *(/27, 30)*
8. Tervezz VLSM-mel: 60, 25 és 10 gépes LAN és egy pont-pont kapcsolat 172.16.0.0/24-ből.

   **Egy megoldás.** A kiosztások sorrendben `172.16.0.0/26`, `172.16.0.64/27`, `172.16.0.96/28` és `172.16.0.112/30`. A blokkok rendre 64, 32, 16 és 4 címet foglalnak. Az utolsó két végpont .113 és .114, az első szabad cím .116.

## Források

- [Hivatalos tételsor](../../README.md#netcomp), `netcomp-2022-hu-221024020330.pdf`, NETCOMP-2022-4. Összevetéshez `4_2022.docx` és `4_NETCOMP-2022-4.pdf`, 1–3. o.
- `HÁLÓ_TÉTEL_KIDOLGOZÁS.pdf`, 95–97. o. (7/A). [RFC 791, 3.1–3.2. – fejléc és darabolás](https://www.rfc-editor.org/rfc/rfc791.html#section-3.1), [RFC 6864 – IPv4-azonosító](https://www.rfc-editor.org/rfc/rfc6864.html), [RFC 1812, 5.3.1. – TTL](https://www.rfc-editor.org/rfc/rfc1812.html#section-5.3.1).
- [RFC 4632 – CIDR](https://www.rfc-editor.org/rfc/rfc4632.html), [RFC 3021 – /31](https://www.rfc-editor.org/rfc/rfc3021.html), [RFC 1918 – privát címek](https://www.rfc-editor.org/rfc/rfc1918.html), [RFC 2675 – IPv6 jumbogram](https://www.rfc-editor.org/rfc/rfc2675.html).
