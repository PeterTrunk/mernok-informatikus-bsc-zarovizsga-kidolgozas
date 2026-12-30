# NETCOMP-2022-4 – Az IPv4 protokoll, címzés és alhálózatok (lényegkivonat)

> Ismertesse az IPv4 protokollt és az IPv4 címzési rendszert. Mutassa be az IPv4 alhálózatok kialakításának elvét.

## 1. Az IPv4 protokoll

Az **IP** (RFC 791) a hálózati réteg protokollja: a **datagramokat** forrástól célig juttatja el, akár sok eltérő hálózaton át.

- **Összeköttetés nélküli, csomagkapcsolt:** minden datagram önállóan halad.
- **Best effort:** nincs nyugtázás, újraküldés, sorrendgarancia (ezt a TCP pótolja; hibát az ICMP jelez).
- **Csak a fejlécet ellenőrzi** (fejléc ellenőrző összeg).
- **Hálózatfüggetlen:** bármilyen adatkapcsolati réteg fölött; ha a csomag nagyobb az MTU-nál, darabolás.

**A fejléc fő mezői** (20–60 bájt):

| Mező | Jelentés |
|---|---|
| Verzió, IHL | 4; a fejléc hossza 32 bites szavakban |
| DSCP / ECN | szolgáltatási osztály (QoS), torlódásjelzés |
| Teljes hossz | a datagram hossza, max. 65 535 bájt |
| Azonosító, jelzők (DF, MF), darabeltolás | darabolás: azonos azonosító, DF = ne darabold, MF = még jön darab, eltolás 8 bájtos egységben |
| **TTL** | minden router csökkenti; 0-nál eldobás + ICMP Time Exceeded |
| Protokoll | felső protokoll: 1 ICMP, 6 TCP, 17 UDP |
| Fejléc ellenőrző összeg | minden router újraszámolja |
| Forrás- és cél-IP-cím | 32 + 32 bit, útközben nem változik (NAT nélkül) |

**Darabolás:** ha a datagram nagyobb a következő szakasz MTU-jánál és DF = 0, a router darabol; DF = 1 esetén eldobja és ICMP „Fragmentation needed” üzenetet küld (Path MTU Discovery). Összerakni csak a célhoszt rakja össze. Példa: 4000 bájt (20 + 3980) 1500-as MTU-n → 1480 + 1480 + 1020 bájt adat, eltolás 0, 185, 370.

## 2. Az IPv4 címzési rendszer

A cím **32 bites**, pontozott decimális alakban írjuk (`192.168.1.10`). Két része: **hálózatrész** és **hosztrész**; a határt a **maszk / prefixhossz** adja meg. A cím egy **interfészt** azonosít. Típusok: unicast, broadcast, multicast (anycast).

**Osztályos címzés** (régi):

| Osztály | Kezdő bitek | Első bájt | Maszk | Hoszt/hálózat |
|---|---|---|---|---|
| A | 0 | 1–126 | /8 | 2²⁴ − 2 |
| B | 10 | 128–191 | /16 | 2¹⁶ − 2 |
| C | 110 | 192–223 | /24 | 254 |
| D | 1110 | 224–239 | – | multicast |
| E | 1111 | 240–255 | – | kísérleti |

A −2: a **hálózatcím** (hosztrész csupa 0) és a **broadcast** (hosztrész csupa 1) nem osztható ki. Problémák: címpazarlás, nagy útválasztási táblák.

**CIDR** (osztály nélküli címzés): tetszőleges prefixhossz (`203.0.113.0/26`), igényhez illő blokk, **útvonal-összevonás** (pl. 200.1.8.0/24 – 200.1.11.0/24 → 200.1.8.0/22), továbbítás a leghosszabb egyező prefix szerint.

**Különleges címek:**

| Tartomány | Jelentés |
|---|---|
| 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 | **privát** (RFC 1918), NAT-tal jutnak ki |
| 127.0.0.0/8 | loopback |
| 169.254.0.0/16 | link-local (APIPA) |
| 0.0.0.0 | „még nincs címem” / alapértelmezett útvonal |
| 255.255.255.255 | korlátozott broadcast |
| 224.0.0.0/4 | multicast |

Kiosztás: IANA → RIR (RIPE NCC) → LIR/ISP → ügyfél. A címek elfogytak; tartós megoldás az IPv6.

## 3. Alhálózatok kialakításának elve

**Cél:** kisebb szórási tartományok (külön VLAN/szegmens), hatékonyabb címhasználat, elkülönítés, hierarchikus útválasztás.

**Elv:** a hosztrészből **biteket kölcsönzünk** az alhálózat azonosítására. A **maszk** a hálózatrész helyén 1, a hosztrész helyén 0.

- hálózatcím = IP **ÉS** maszk; broadcast = hálózatcím **VAGY** (**NEM** maszk)
- $s$ kölcsönvett és $h$ megmaradó hosztbit esetén:

$$\text{alhálózatok száma} = 2^{s}, \qquad \text{hoszt alhálózatonként} = 2^{h} - 2, \qquad \text{blokkméret} = 2^{h}$$

| Prefix | Maszk | Blokk | Hoszt |
|---|---|---|---|
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /30 | 255.255.255.252 | 4 | 2 |

**Lépések:** igények felmérése → hosztbitek ($2^h - 2 \geq$ igény) → alhálózatbitek ($2^s \geq$ igény) → új maszk → alhálózatok felsorolása blokkméretenként (hálózatcím, első/utolsó hoszt, broadcast).

**Példa (egyenlő alhálózatok):** 192.168.1.0/24 négy részre → 2 bit → /26, 62 hoszt:

| Hálózatcím | Hoszttartomány | Broadcast |
|---|---|---|
| 192.168.1.0/26 | .1 – .62 | .63 |
| 192.168.1.64/26 | .65 – .126 | .127 |
| 192.168.1.128/26 | .129 – .190 | .191 |
| 192.168.1.192/26 | .193 – .254 | .255 |

**Példa (egy címből):** 192.168.2.84/28 → blokk 16 → hálózat .80, broadcast .95, kiosztható .81–.94.

**VLSM:** egy blokkon belül különböző méretű alhálózatok, a legnagyobb igénytől kezdve. Pl. 192.168.10.0/24-ből: 100 gép → /25 (.0), 50 → /26 (.128), 20 → /27 (.192), két pont-pont → /30 (.224, .228). VLSM-hez osztály nélküli útválasztó protokoll kell (RIPv2, OSPF).

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [NETCOMP-2022-4 – Az IPv4 protokoll, címzés és alhálózatok](../../NETCOMP/NETCOMP-04/NETCOMP-2022-4_IPv4_cimzes_es_alhalozatok.md)

- Fejlécrajz bitpozíciókkal, minden mező részletes magyarázata (ToS → DSCP, opciók), darabolási táblázat.
- Osztálytáblázat hálózatszámokkal, az osztályos rendszer problémái; CIDR-összevonás bináris levezetéssel.
- Teljes különleges címtáblázat (irányított broadcast, CGNAT 100.64.0.0/10), címelfogyás dátumai.
- Gyakori prefixek /31 és /32-vel; tervezési folyamatábra; nehezebb példa (172.16.45.200/20); VLSM-felezési ábra.
- Gyakori tévedések, szóbeli próba megoldásokkal.
