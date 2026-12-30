# NETCOMP-2022-3 – ARP, ICMP, DHCP és két hoszt kommunikációja (lényegkivonat)

> Ismertesse az ARP, ICMP, DHCP protokollok működését, valamint mutassa be két hoszt kommunikációjának folyamatát azonos alhálózat és különböző alhálózat esetében.

| Protokoll | Réteg | Mibe csomagolva? |
|---|---|---|
| **ARP** | 2. és 3. réteg határa | közvetlenül Ethernet-keretben (EtherType 0x0806) |
| **ICMP** | 3. (az IP része) | IP-csomagban (protokollszám 1) |
| **DHCP** | 7. (alkalmazási) | UDP-n, szerver 67, kliens 68 |

## 1. ARP – címfeloldás

**Feladat:** a helyi hálózaton az **IP-cím → MAC-cím** hozzárendelés kiderítése, mert a keretet az Ethernet MAC-cím alapján kézbesíti.

1. A küldő először az **ARP-gyorsítótárban** keres.
2. Ha nincs ott, **ARP-kérést** küld **broadcastként** (`FF:FF:FF:FF:FF:FF`): „Kié a 192.168.1.20?”
3. A célgép felismeri a saját címét, elmenti a kérdező IP–MAC párját, és **unicast ARP-választ** küld a MAC-címével.
4. A kérdező eltárolja a párt, és elküldi a csomagot.

```mermaid
sequenceDiagram
    participant A as A (192.168.1.10)
    participant B as B (192.168.1.20)
    A->>B: ARP-kérés (broadcast): kié a 192.168.1.20?
    Note over B: elmenti A IP–MAC párját
    B->>A: ARP-válasz (unicast): MAC-B
    Note over A: gyorsítótárba, majd küld MAC-B-re
```

A bejegyzések elévülnek; az ARP-kérés nem lépi át a routert. Hitelesítés nincs → ARP-mérgezés lehetséges. IPv6-ban az NDP váltja fel.

## 2. ICMP – hibajelzés és diagnosztika

Az IP best effort, magától nem jelez hibát. Az **ICMP** a feladónak **hibát jelez vissza**, és diagnosztikai üzeneteket ad. Felépítés: típus, kód, ellenőrző összeg, adat (hibánál a hibás csomag fejléce + 8 bájt).

| Típus | Üzenet | Mikor? |
|---|---|---|
| 8 / 0 | **Echo Request / Reply** | `ping`: elérhetőség, RTT |
| 3 | **Destination Unreachable** | nincs útvonal (hálózat/hoszt), zárt port, darabolni kellene, de DF=1 |
| 11 | **Time Exceeded** | a TTL elfogyott (erre épül a `traceroute`) |
| 5 | **Redirect** | jobb következő ugrás a hálózaton |
| 12 | **Parameter Problem** | hibás fejléc |

**traceroute:** TTL = 1, 2, 3, … próbacsomagok; minden router Time Exceeded-et küld vissza, így kiderül az útvonal; a célt az Echo Reply vagy a Port Unreachable jelzi. ICMP-hibára nem küldünk ICMP-hibát.

## 3. DHCP – automatikus címkiosztás

**Feladat:** a gép automatikusan megkapja az **IP-címet, maszkot, alapértelmezett átjárót, DNS-szervereket** és a **bérleti időt**. Kiosztási módok: kézi (foglalás), automatikus (végleges), **dinamikus** (bérlet).

**DORA:**

1. **DHCPDISCOVER** – kliens, broadcast (`0.0.0.0` → `255.255.255.255`).
2. **DHCPOFFER** – szerver ajánlata (cím, maszk, átjáró, DNS, bérlet).
3. **DHCPREQUEST** – kliens, broadcast: elfogadja az egyik ajánlatot (a többi szerver is értesül).
4. **DHCPACK** – szerver megerősíti (NAK, ha már nem adható).

```mermaid
sequenceDiagram
    participant C as Kliens (0.0.0.0)
    participant S as DHCP-szerver
    C->>S: DHCPDISCOVER (broadcast)
    S->>C: DHCPOFFER
    C->>S: DHCPREQUEST (broadcast)
    S->>C: DHCPACK
```

**Bérlet:** T1 (50%) – unicast megújítás a saját szervertől; T2 (87,5%) – broadcast bármely szervertől; lejárat után újrakezdés. DHCPRELEASE: a cím visszaadása. **DHCP relay:** a router a broadcastot unicastként továbbítja a másik alhálózatban lévő szervernek. Válasz nélkül APIPA-cím (169.254.0.0/16).

## 4. Két hoszt kommunikációja

**Első döntés:** a saját és a cél IP-címet a maszkkal ÉS-eljük; egyező hálózatcím → **helyi**, eltérő → **távoli** (az alapértelmezett átjárónak megy).

### Azonos alhálózat

A = 192.168.1.10/24, B = 192.168.1.20/24, egy switchen.

1. A megállapítja: B helyi.
2. ARP-kérés **B címére** (ha nincs a táblában), B válaszol.
3. A elküldi a keretet: MAC-A → MAC-B, IP 192.168.1.10 → 192.168.1.20.
4. A switch csak B portjára továbbít; router nem vesz részt.

### Különböző alhálózat

A = 192.168.1.10/24, átjáró 192.168.1.1 (router G0, MAC-R1); C = 192.168.2.30/24 (router G1: 192.168.2.1, MAC-R2).

1. A megállapítja: C távoli → az átjárónak küld.
2. ARP-kérés **az átjáró** címére (nem C-ére).
3. Keret: MAC-A → MAC-R1, de a cél-IP C-é.
4. A router a célhálózat alapján kiválasztja a kimenetet, **csökkenti a TTL-t** (0-nál eldobja + ICMP Time Exceeded; nincs út → Destination Unreachable).
5. A kimenő oldalon ARP C-re, majd **új keret**: MAC-R2 → MAC-C.
6. C a válaszát a saját átjáróján át küldi vissza.

| Szakasz | Forrás-MAC | Cél-MAC | Forrás-IP | Cél-IP | TTL |
|---|---|---|---|---|---|
| A → router | MAC-A | MAC-R1 | 192.168.1.10 | 192.168.2.30 | 64 |
| router → C | MAC-R2 | MAC-C | 192.168.1.10 | 192.168.2.30 | 63 |

**A MAC-címek szakaszonként cserélődnek, az IP-címek végig ugyanazok** (NAT nélkül).

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [NETCOMP-2022-3 – ARP, ICMP, DHCP és két hoszt kommunikációja](../../NETCOMP/NETCOMP-03/NETCOMP-2022-3_ARP_ICMP_DHCP_hosztok_kommunikacioja.md)

- ARP-csomag mezői, ARP Probe és Announcement (gratuitous ARP), proxy ARP, RARP–BOOTP–DHCP fejlődés, ARP-mérgezés és Dynamic ARP Inspection, NDP.
- ICMP teljes típustáblázata (Timestamp, elavult Source Quench), hibaüzenet-szabályok, Path MTU Discovery, a ping és a traceroute korlátai (Windows vs. Unix).
- DHCP előnyei, DORA cím- és portadatokkal, xid, broadcast jelzőbit, ARP-próba és DHCPDECLINE, DHCPINFORM, állapotgép-ábra, relay és giaddr, rogue DHCP és DHCP snooping.
- Döntési folyamatábra, a 10.0.0.70/26 csapda, név alapú kapcsolódás és DNS.
- Teljes szekvenciadiagram a routeres esetre, összefoglaló táblázat tipikus hibákkal, gyakori tévedések, szóbeli próba.
