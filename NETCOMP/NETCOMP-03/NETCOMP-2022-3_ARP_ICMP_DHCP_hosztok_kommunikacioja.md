# NETCOMP-2022-3 – ARP, ICMP, DHCP és két hoszt kommunikációja

> Ismertesse az ARP, ICMP, DHCP protokollok működését, valamint mutassa be két hoszt kommunikációjának folyamatát azonos alhálózat és különböző alhálózat esetében.

**A felelet váza.** Az IPv4-címet és a maszkot beállíthatjuk kézzel vagy DHCP-vel. Útvonalválasztáskor eldől, hogy közvetlenül a célgépnek vagy egy átjárónak küldünk. Etherneten az ARP oldja fel a következő állomás IPv4-címét MAC-címre. Az ICMP hibajelzésre és diagnosztikára szolgál.

**Hol helyezkednek el?**

| Protokoll | Réteg | Mibe csomagolva? | Azonosító |
|---|---|---|---|
| **ARP** | a 2. és 3. réteg határán | közvetlenül Ethernet-keretben, **nem** IP-csomagban | EtherType 0x0806 |
| **ICMP** | 3. (hálózati), az IP szerves része | IP-csomagban | IP protokollszám 1 |
| **DHCP** | 7. (alkalmazási) | DHCP → UDP → IPv4 → keret | szerver: UDP 67, kliens: UDP 68 |

## 1. ARP – címfeloldás (Address Resolution Protocol)

**A probléma.** Az IP-cím logikai cím, a keretet viszont az Ethernet a **MAC-cím** alapján kézbesíti. Ha egy hoszt egy IP-címre akar küldeni a **saját helyi hálózatán**, ki kell derítenie a hozzá tartozó MAC-címet. Ez az ARP feladata (RFC 826): **IP-cím → MAC-cím**.

**Az ARP-csomag fontos mezői:** hardvertípus (Ethernet), protokolltípus (IPv4), művelet (1 = kérés, 2 = válasz), **küldő MAC- és IP-címe**, **cél MAC- és IP-címe**. A kérésben a cél MAC-címe még ismeretlen, a célhardvercím mezőjét általában nullázzák. Ettől különbözik a külső Ethernet-keret broadcast célcíme.

**Működés**

1. A küldő először az **ARP-gyorsítótárában** (ARP-tábla, ARP cache) keresi a cél IP-címét. Ha ott van, nincs szükség ARP-ra.
2. Ha nincs ott, **ARP-kérést** (*ARP Request*) küld **broadcastként** (cél-MAC: `FF:FF:FF:FF:FF:FF`). A kérés lényege: „Kié a 192.168.1.20? Mondja meg a 192.168.1.10-nek.” A szegmens minden gépe megkapja.
3. A többi gép nem válaszol, de a küldőről már meglévő bejegyzését frissítheti. A **célgép felismeri a saját címét**, és két dolgot tesz:
   - a kérésből **rögtön elmenti a küldő IP–MAC párját** a saját táblájába, így később neki nem kell ARP-kérést küldenie,
   - **ARP-választ** (*ARP Reply*) küld **unicastként**, közvetlenül a kérdezőnek, benne a saját MAC-címével.
4. A kérdező elmenti a párt a gyorsítótárba, és elküldi a várakozó IP-csomagot a megismert MAC-címre.

```mermaid
sequenceDiagram
    participant A as A (192.168.1.10, MAC-A)
    participant SW as Switch
    participant B as B (192.168.1.20, MAC-B)
    participant X as Többi gép
    Note over A: nincs az ARP-táblában
    A->>SW: ARP-kérés, cél-MAC FF-FF-FF-FF-FF-FF
    SW->>B: szórás a VLAN továbbító portjain
    SW->>X: a bemenő port kivételével
    Note over X: nem ő a cél, nem válaszol
    Note over B: elmenti A IP–MAC párját
    B->>A: ARP-válasz (unicast), 192.168.1.20 = MAC-B
    Note over A: elmenti, majd küld MAC-B-re
```

**További fontos részletek**

- **A gyorsítótár bejegyzései elévülnek.** Az időtartam operációs rendszertől függ, jellemzően néhány perc. Így a megváltozott hozzárendelések (például hálózati kártya csere után) idővel frissülnek. Kézzel is beállítható **statikus bejegyzés**. Megtekintés: `arp -a`.
- **Az ARP-kérés nem lépi át a routert**, mert a broadcast az adott szórási tartományban marad. Távoli célhoz ezért nem a cél, hanem a **kiválasztott következő router** MAC-címét kérdezzük le (lásd a 4. fejezetet).
- **Címpróba és bejelentés.** Az ARP Probe a cím használata előtt kérdez rá a kiszemelt IPv4-címre, a küldő IP-mezője `0.0.0.0`. Az ARP Announcement már a saját címet adja meg küldőként és célként is. Ez a kéretlen címbejelentés (gratuitous ARP) például egy eszközcsere után segít frissíteni a gyorsítótárakat.
- **Proxy ARP:** a router a másik hálózaton lévő gép helyett válaszol a saját MAC-címével. Régi, ma kerülendő megoldás.
- **RARP** (Reverse ARP, RFC 903): a fordított irány, MAC → IP. A lemez nélküli gépek így kértek IP-címet induláskor. Hátránya, hogy minden alhálózaton kellett RARP-szerver, mert a broadcast nem lépi át a routert. Utódja a **BOOTP**, majd a **DHCP**, amely UDP-n fut, és relay ügynökkel több alhálózatot is kiszolgál.
- **Biztonság:** az ARP-nek nincs hitelesítése, ezért bárki küldhet kéretlen, hamis választ. **ARP-mérgezéssel (ARP spoofing)** a támadó a saját MAC-címét köti például az átjáró IP-címéhez, és így közbeékelődik (*man-in-the-middle*). Védekezés: statikus bejegyzések, switchen **Dynamic ARP Inspection** (DHCP snoopinggal együtt), titkosított kapcsolatok.
- **IPv6-ban nincs ARP**, a feladatot az ICMPv6-alapú **Neighbor Discovery (NDP)** látja el.

## 2. ICMP – hibajelzés és diagnosztika (Internet Control Message Protocol)

Az IP **best effort** működésű: ha egy csomag nem kézbesíthető, magától nem szól senkinek. Az **ICMP** (RFC 792) az IP kísérő protokollja, amely **hibákat jelez vissza a feladónak**, és **diagnosztikai** kérdés–válasz üzeneteket ad. Önálló IP-csomagban utazik (protokollszám 1), de nem szállítási protokoll: nem visz alkalmazásadatot, és nincsenek portjai.

**Felépítése:** **típus** (type), **kód** (code, a típuson belüli pontosítás), ellenőrző összeg, majd típusfüggő adat. A **hibaüzenetek** tartalmazzák a hibát okozó csomag IP-fejlécét és az adatrészből legalább az első 8 bájtot, ha van ennyi (bennük a TCP/UDP portokkal), így a feladó tudja, melyik kapcsolatáról van szó.

| Típus | Üzenet | Ki küldi, mikor? |
|---|---|---|
| 8 / 0 | **Echo Request / Echo Reply** (visszhang kérés és válasz) | elérhetőségi teszt, erre épül a `ping`. A válaszból a körbejárási idő (RTT) is mérhető. |
| 3 | **Destination Unreachable** (a cél elérhetetlen) | a router, ha nincs útvonala (0: hálózat, 1: hoszt elérhetetlen), vagy a célgép, ha az UDP-port zárva (3: port elérhetetlen). A 4-es kód: darabolni kellene, de a DF bit be van állítva. Erre épül a **Path MTU Discovery**. |
| 11 | **Time Exceeded** (időtúllépés) | a router, ha a TTL 0-ra csökkent (0. kód), vagy a célgép, ha a fragmentek nem érkeztek meg időben (1. kód) |
| 5 | **Redirect** (átirányítás) | a router jelzi a hosztnak, hogy ugyanazon a hálózaton van jobb következő ugrás az adott célhoz |
| 12 | **Parameter Problem** | hibás IP-fejléc |
| 13 / 14 | Timestamp Request / Reply | időbélyeg-kérés. Órák szinkronizálására ma már az NTP-t használjuk. |
| 4 | *Source Quench* (forráslefojtás) | a túlterhelt router lassításra kérte a feladót. **Elavult** (RFC 6633), a torlódást ma a TCP kezeli. |

**Szabályok a hibaüzenetekre:** nem küldünk ICMP-hibaüzenetet ICMP-hibaüzenetre, broadcast vagy multicast címre küldött csomagra, illetve fragmentált csomag nem első darabjára. Ez megakadályozza a hibaüzenet-lavinát.

**Diagnosztikai eszközök**

- **ping:** Echo Requestet küld, és a válaszokból elérhetőséget, RTT-t és csomagvesztést mér. A válasz hiánya nem bizonyítja, hogy a gép nem működik, mert a tűzfalak gyakran tiltják az ICMP-t.
- **traceroute / tracert:** útvonal-feltérképezés a TTL segítségével. Az első próbacsomagot TTL = 1-gyel küldi, ezt az első router eldobja és **Time Exceeded** üzenetet küld vissza, így kiderül a címe. Ezután TTL = 2, 3, … következik, ugrásonként jellemzően 3 próbával. A végét a **célgép** válasza jelzi. A Windows `tracert` ICMP Echo-t használ, erre **Echo Reply** érkezik. A Unix `traceroute` alapból magas UDP-portra küld, erre **Port Unreachable** érkezik. A `* * *` azt jelenti, hogy az adott router nem válaszolt.

## 3. DHCP – automatikus címkiosztás (Dynamic Host Configuration Protocol)

**Feladata** (RFC 2131): a hálózatra csatlakozó gép automatikusan megkapja a működéshez szükséges beállításokat:

- **IP-cím** és **alhálózati maszk**,
- **alapértelmezett átjáró** (default gateway),
- **DNS-szerverek**,
- a **bérleti idő** (lease time), és további opciók, például tartománynév vagy NTP-szerver.

Ügyfél–kiszolgáló protokoll **UDP-n**: a szerver a **67-es**, a kliens a **68-as** porton figyel. A BOOTP továbbfejlesztése. DHCP-szerver lehet egy router (otthon jellemzően ez), egy Windows vagy Linux szerver, illetve a szolgáltató eszköze.

**Előnyei:** kevesebb a kézi beállítás és az elírás, kisebb a címütközés esélye, a címek **újrahasznosíthatók** (a távozó gépek címét más kaphatja meg), és a beállítások központilag módosíthatók.

**Címkiosztási módok** (RFC 2131):

- **kézi (statikus foglalás):** a rendszergazda egy kliensazonosítóhoz vagy hardvercímhez mindig ugyanazt a címet rendeli, például nyomtatónak vagy szervernek,
- **automatikus:** a szerver a tartományból (*pool*) **végleges** címet ad,
- **dinamikus:** a cím a tartományból **meghatározott időre**, bérletbe kerül kiadásra. Ez a szokásos mód.

### 3.1 A címszerzés lépései – DORA

A kliensnek kezdetben **nincs IP-címe**, ezért forrásként `0.0.0.0`-t, célként a `255.255.255.255` korlátozott broadcast címet használja. Az összetartozó üzeneteket a kliens által választott **tranzakcióazonosító (xid)** és a kliens MAC-címe (*chaddr*) köti össze.

1. **D – DHCPDISCOVER** (kliens → broadcast): „Van itt DHCP-szerver? Címet kérek.”
2. **O – DHCPOFFER** (szerver → kliens): ajánlat, benne a felkínált IP-cím, a maszk, az átjáró, a DNS-szerver, a bérleti idő és a szerver azonosítója. Több szerver is ajánlhat. Az ajánlat broadcastként vagy unicastként megy, attól függően, hogy a kliens tud-e már cím nélkül unicastot fogadni (ezt a kérésben egy broadcast jelzőbit mutatja).
3. **R – DHCPREQUEST** (kliens → **broadcast**): a kliens kiválaszt egy ajánlatot, és azt kéri, megnevezve a választott szervert. Azért broadcast, hogy a **többi szerver is értesüljön** arról, hogy nem az ő ajánlatukat fogadták el, és felszabadíthassák a félretett címet.
4. **A – DHCPACK** (szerver → kliens): a szerver megerősíti a bérletet, és elküldi a végleges paramétereket. Ha közben a cím már nem adható, **DHCPNAK**-ot küld, és a kliens elölről kezdi.

A kliens ezután gyakran **ARP-próbával** ellenőrzi, hogy senki más nem használja-e a címet. Ha ütközést talál, **DHCPDECLINE**-nal visszautasítja.

```mermaid
sequenceDiagram
    participant C as Kliens (0.0.0.0, MAC-C)
    participant S as DHCP-szerver (192.168.1.1)
    C->>S: DHCPDISCOVER, 0.0.0.0:68 → 255.255.255.255:67, xid = 42
    S->>C: DHCPOFFER, ajánlat 192.168.1.10/24, átjáró, DNS, bérlet 24 óra
    C->>S: DHCPREQUEST (broadcast), a 192.168.1.10-et kérem a 192.168.1.1 szervertől
    S->>C: DHCPACK, a bérlet érvényes
    Note over C: ARP-próba, majd a cím használata (BOUND)
```

### 3.2 Bérlet, megújítás, elengedés

A dinamikusan kiosztott cím a **bérleti időre** érvényes. A szerver megadhatja a T1 és a T2 időzítőt. Az alábbi százalékok az alapértékek. Nyolcórás bérletnél 4 óra után indul a megújítás, 7 óra után a kliens már más szervertől is kérhet hosszabbítást.

- **T1 = a bérleti idő 50%-a:** a kliens **unicast** DHCPREQUEST-tel a saját szerverétől kéri a meghosszabbítást (RENEWING).
- **T2 = a bérleti idő 87,5%-a:** ha a szerver nem válaszolt, **broadcastként** bármely szervertől kéri (REBINDING).
- **A bérlet lejárta után** a kliens nem használhatja tovább a címet, és elölről kezdi (INIT).
- Ha a kliens kilép, **DHCPRELEASE**-zel visszaadhatja a címet. Ha nem teszi, például mert egyszerűen kihúzták a kábelét, a szerver **nem tudhatja**, hogy elment, a cím csak a bérlet lejártával szabadul fel.
- **DHCPINFORM:** egy kézi címmel rendelkező gép csak a többi paramétert (például DNS) kéri.

```mermaid
stateDiagram-v2
    [*] --> INIT
    INIT --> SELECTING: DISCOVER elküldve
    SELECTING --> REQUESTING: OFFER megjött, REQUEST elküldve
    REQUESTING --> BOUND: ACK
    REQUESTING --> INIT: NAK
    BOUND --> RENEWING: T1 (50%), unicast REQUEST
    RENEWING --> BOUND: ACK
    RENEWING --> INIT: NAK
    RENEWING --> REBINDING: T2 (87,5%), broadcast REQUEST
    REBINDING --> BOUND: ACK
    REBINDING --> INIT: lejárt a bérlet vagy NAK
    BOUND --> [*]: RELEASE
```

### 3.3 DHCP relay – szerver másik alhálózatban

A DHCPDISCOVER broadcast, ezért **nem jut át a routeren**. Ha a szerver másik alhálózaton van, egy erre beállított eszköz, például a router **DHCP relay ügynökként** (Cisco-n `ip helper-address`) működik: a kliens broadcastját **unicastként** továbbítja a szervernek. Közben a csomagba beírja a fogadó interfésze címét (*giaddr*). A szerver ebből tudja, melyik alhálózat tartományából adjon címet, és a választ is a relaynek küldi vissza. Így egy központi DHCP-szerver sok alhálózatot kiszolgálhat.

**Ha nincs válasz:** a Windows és más rendszerek **APIPA**-címet (169.254.0.0/16, link-local) adnak maguknak. Ezzel csak a helyi szegmensen lehet kommunikálni. Hibakeresésnél ez árulkodó jel: „nem érte el a DHCP-szervert”.

**Biztonság:** a szokásos DHCPv4-telepítésekben nincs hitelesítés. Egy **hamis (rogue) DHCP-szerver** rossz átjárót vagy DNS-t oszthat ki, és így eltérítheti a forgalmat. A **DHCP-kimerítéses** támadás sok hamis MAC-címmel elfogyasztja a címtartományt. Védekezés: **DHCP snooping** a switchen (csak a megbízható porton engedélyezi a szerverválaszokat) és port-security. Nyílt Wi-Fin a DHCP bárkinek címet ad, ezért ott a hozzáférés-védelem (WPA2/WPA3, 802.1X) a lényeges.

## 4. Két hoszt kommunikációja

### 4.1 Az első döntés: helyi vagy távoli a cél?

Először az útválasztási tábla leghosszabb illeszkedő prefixe dönt. Ha nincs megfelelő útvonal, a küldés meghiúsul. **Az alábbi példában** egyetlen közvetlen hálózat és egy alapértelmezett útvonal van. Ilyenkor elég a saját és a cél IP-címet ugyanazzal a maszkkal bitenként ÉS-elni, majd összehasonlítani a két eredményt.

- ha **egyezik**, a cél **ugyanabban az alhálózatban** van, ezért **közvetlen kézbesítés** következik: ARP a **célgép** IP-címére,
- ha **nem egyezik**, a cél **távoli**, ezért a csomag az **alapértelmezett átjárónak** megy: ARP az **átjáró** IP-címére.

| Saját cím | Cél | Hálózatcímek | Eredmény |
|---|---|---|---|
| 192.168.1.10/24 | 192.168.1.20 | 192.168.1.0 = 192.168.1.0 | helyi |
| 192.168.1.10/24 | 192.168.2.30 | 192.168.1.0 ≠ 192.168.2.0 | távoli, az átjárónak megy |
| 10.0.0.70/26 | 10.0.0.130 | 10.0.0.64 ≠ 10.0.0.128 | **távoli**, pedig „hasonlít”. A /26 64-es blokkokra oszt. |

```mermaid
flowchart TD
  S["IP-csomag küldése a cél-IP-re"] --> M{"saját IP ÉS maszk<br/>=<br/>cél IP ÉS maszk?"}
  M -->|"igen: helyi"| L["Következő ugrás = maga a cél"]
  M -->|"nem: távoli"| G["Következő ugrás = alapértelmezett átjáró"]
  L --> C{"Van a következő ugrás<br/>IP-címéhez bejegyzés<br/>az ARP-táblában?"}
  G --> C
  C -->|igen| F["Keret: cél-MAC = a következő ugrás MAC-címe,<br/>cél-IP = a végső cél"]
  C -->|nem| A["ARP-kérés (broadcast)<br/>→ ARP-válasz (unicast)"]
  A --> F
```

**Helyi kommunikációhoz** elegendő a helyes IP-cím, maszk és közös adatkapcsolati hálózat. Átjáró a távoli célhoz kell. Ha név alapján kapcsolódunk, előbb címet kell kapnunk, például a gyorsítótárból vagy DNS-lekérdezéssel. A DNS-szerverhez is ugyanezzel a döntéssel jutunk el.

### 4.2 Azonos alhálózat

**Felállás:** A = 192.168.1.10/24 (MAC-A), B = 192.168.1.20/24 (MAC-B), egy switchen. A pingeli B-t.

1. A megállapítja, hogy B **helyi** (192.168.1.0 = 192.168.1.0).
2. Ha B MAC-címe nincs az ARP-táblájában, **ARP-kérést** küld broadcastként. **B válaszol**, és közben megjegyzi A címpárját.
3. A elküldi az **ICMP Echo Requestet**. A keret forrása MAC-A, célja MAC-B. Az IP-csomag forrása 192.168.1.10, célja 192.168.1.20.
4. Az ARP-válaszból B portját már megtanuló **switch** a MAC-táblája alapján csak B portjára továbbítja a keretet. Router nem vesz részt.
5. Ha a 2. lépésben volt ARP-kérés, B az **Echo Replyt** már ARP nélkül küldi vissza, mert a 2. lépésben megtanulta A MAC-címét.

### 4.3 Különböző alhálózat

**Felállás:** A = 192.168.1.10/24 (MAC-A), átjárója a router G0 interfésze: 192.168.1.1 (MAC-R1). A router G1 interfésze 192.168.2.1 (MAC-R2). C = 192.168.2.30/24 (MAC-C), az átjárója 192.168.2.1. A pingeli C-t. Mindkét hálózat közvetlenül csatlakozik a routerhez, ezért **útválasztó protokoll nem kell**: a közvetlenül csatlakozó hálózatok automatikusan bekerülnek a táblájába.

```mermaid
sequenceDiagram
    participant A as A (192.168.1.10)
    participant R as Router (G0 .1.1, G1 .2.1)
    participant C as C (192.168.2.30)
    Note over A: a cél távoli → átjáró
    A->>R: ARP-kérés (broadcast) – kié a 192.168.1.1?
    R->>A: ARP-válasz – MAC-R1
    A->>R: Keret MAC-A → MAC-R1, benne IP 192.168.1.10 → 192.168.2.30, TTL 64
    Note over R: cél a 192.168.2.0/24, kimenet G1. TTL 63, új fejléc-ellenőrzőösszeg
    R->>C: ARP-kérés (broadcast a G1 oldalon) – kié a 192.168.2.30?
    C->>R: ARP-válasz – MAC-C
    R->>C: Új keret MAC-R2 → MAC-C, az IP-címek változatlanok, TTL 63
    Note over C: Echo Reply az átjárón át
    C->>R: Keret MAC-C → MAC-R2, IP 192.168.2.30 → 192.168.1.10
    R->>A: Keret MAC-R1 → MAC-A
```

1. A a maszkkal megállapítja, hogy C **távoli**, ezért az **átjárónak** küld.
2. A **az átjáró (192.168.1.1) MAC-címét** kérdezi le ARP-vel, **nem C-ét**. A helyi ARP-kérés a router túloldalán lévő C-hez nem jut el.
3. A keretet a router kapja: **cél-MAC az átjáróé**, de a **cél-IP továbbra is C-é**.
4. A router kicsomagolja az IP-csomagot, a **célhálózat** (192.168.2.0/24) alapján megkeresi a kimenő interfészt, **csökkenti a TTL-t**, és újraszámolja az IP-fejléc ellenőrző összegét. Ha a TTL 0-ra csökkenne, eldobná a csomagot, és **ICMP Time Exceeded** üzenetet küldene. Ha nem volna útvonala, **ICMP Destination Unreachable** üzenetet küldene.
5. A kimenő oldalon a router ARP-vel kideríti **C MAC-címét**, és **új keretet** készít: forrás MAC-R2, cél MAC-C.
6. C a válaszát a **saját átjáróján** keresztül küldi vissza. A router MAC-címét valószínűleg már ismeri, mert a router ARP-kérése tartalmazta.

**Mi változik ugrásonként?**

| Szakasz | Forrás-MAC | Cél-MAC | Forrás-IP | Cél-IP | TTL |
|---|---|---|---|---|---|
| A → router (192.168.1.0/24) | MAC-A | MAC-R1 | 192.168.1.10 | 192.168.2.30 | 64 |
| router → C (192.168.2.0/24) | MAC-R2 | MAC-C | 192.168.1.10 | 192.168.2.30 | 63 |

**A MAC-címek szakaszonként cserélődnek, az IP-címek végig ugyanazok** (NAT nélkül). A MAC-cím a „következő megálló”, az IP-cím a „végállomás”. Több router esetén a 4–5. lépés minden routeren megismétlődik, a köztes útvonalakat a routerek táblái (statikus vagy dinamikus útvonalak) adják. Ezt részletesen a [NETCOMP-5](../NETCOMP-05/NETCOMP-2022-5_Routerek_es_forgalomiranyitas.md) tárgyalja.

### 4.4 Összefoglalás

| | Azonos alhálózat | Különböző alhálózat |
|---|---|---|
| Döntés a maszk alapján | a hálózatcímek egyeznek | a hálózatcímek eltérnek |
| ARP kinek a címére? | a **célgépére** | az **átjáróéra** (majd a router a célgépére) |
| Kell router? | nem, közvetlen kapcsolat is elég | igen, itt az alapértelmezett átjáró |
| Keret cél-MAC-címe | a célgépé | az első szakaszon a routeré |
| TTL | nem változik | minden továbbító routeren legalább 1-gyel csökken |
| Tipikus hiba | rossz maszk, ezért távolinak hiszi a helyi gépet | rossz vagy hiányzó átjáró, a túloldali gépnél hiányzó visszaút |

## 5. Gyakori tévedések

Ezek az örökölt jegyzetekben is előfordulnak.

- „Az IP-fejléc tartalmazza a feladó hardvercímét, ezért B-nek nem kell ARP.” **Az IP-fejlécben nincs MAC-cím.** B azért nem kérdez vissza, mert az **ARP-kérésből** megtanulta A IP–MAC párját.
- Az ARP **nem kétirányú** fordító. IP-ből MAC-et ad, a fordított irány az elavult RARP (utódai a BOOTP és a DHCP).
- A DHCPREQUEST az első címszerzéskor **broadcast**, nem csak „annak a szervernek” szól, hogy a többi ajánlattevő is értesüljön. Megújításkor viszont unicast.
- A szerver nem tudja „visszavonni a bérletet, ha az eszköz már nem használja a hálózatot”. Vagy a kliens adja vissza (DHCPRELEASE), vagy a bérlet lejár.
- A „túl gyorsan küldjük” (*Source Quench*) és a „saját hálózatszám lekérdezése” ICMP-üzenetek **elavultak**. A forgalom lassítását ma a TCP torlódásvezérlése végzi.
- Két, közvetlenül csatlakozó alhálózat közötti forgalomhoz **nem kell útválasztó protokoll**. A router a közvetlenül kapcsolt hálózatait magától ismeri, protokoll vagy statikus útvonal csak a távolabbi hálózatokhoz kell.
- Távoli célnál a hoszt **nem a cél MAC-címét kérdezi le**, hanem az átjáróét.

## Szóbeli próba

1. Miért kell az ARP, és miért nem elég az IP-cím? Rajzold fel a kérés–válasz folyamatot, és mondd meg, melyik broadcast és melyik unicast.
2. Mi az a gratuitous ARP, és hogyan működik az ARP-mérgezés?
3. Hogyan működik a traceroute? Milyen ICMP-üzenetek jönnek vissza útközben és a végén?
4. Melyik ICMP-üzenet érkezik, ha a TTL elfogy, ha nincs útvonal, illetve ha a célgépen zárt az UDP-port?
5. Írd le a DORA lépéseit forrás- és célcímekkel együtt. Miért broadcast a REQUEST?
6. Mi történik T1-nél és T2-nél? Mire jó a DHCP relay?
7. Egy gép címe 169.254.12.7. Mire következtetsz?
8. A = 10.0.0.70/26, B = 10.0.0.130. Helyi vagy távoli? Kinek a MAC-címét kérdezi le A?
9. Töltsd ki a MAC- és IP-címek táblázatát egy kétrouteres útvonalra.

## Források

- [Hivatalos tételsor](../../README.md#netcomp), `netcomp-2022-hu-221024020330.pdf`, NETCOMP-2022-3. Összevetéshez `3_2022.docx` és `3_NETCOMP-2022-3.pdf`, 1–4. o.
- `HÁLÓ_TÉTEL_KIDOLGOZÁS.pdf`, 77–79. o. (5/A). [RFC 826 – ARP-feldolgozás](https://www.rfc-editor.org/rfc/rfc826.html), [RFC 5227, 2.1–2.3. – címpróba és bejelentés](https://www.rfc-editor.org/rfc/rfc5227.html#section-2.1).
- [RFC 792 – ICMP](https://www.rfc-editor.org/rfc/rfc792.html), [RFC 1122, 3.2.2. – ICMP-hibák](https://www.rfc-editor.org/rfc/rfc1122.html#section-3.2.2), [RFC 1812, 5.2–5.3. – továbbítás](https://www.rfc-editor.org/rfc/rfc1812.html#section-5.2).
- [RFC 2131, 3.1., 4.1., 4.4.5. – DHCP és időzítés](https://www.rfc-editor.org/rfc/rfc2131.html#section-4.4.5), [RFC 1542, 4. – relay](https://www.rfc-editor.org/rfc/rfc1542.html#section-4).
