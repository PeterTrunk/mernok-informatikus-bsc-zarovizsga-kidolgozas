# NETCOMP-2022-1 – Hálózatok, az Internet felépítése, OSI és TCP/IP (lényegkivonat)

> Ismertesse a számítógép hálózatok célját és felosztását kiterjedés valamint topológia szerint. Mutassa be az Internet felépítését. Ismertesse az ISO-OSI rétegmodellt valamint az Internet alapját képező ötrétegű TCP/IP modellt.

## 1. A hálózatok célja

A **számítógép-hálózat** önálló számítógépek és eszközök összekapcsolt rendszere, amelyek közös szabályok (**protokollok**) szerint cserélnek adatot.

- **Erőforrás-megosztás:** hardver (nyomtató, tároló) és adat (közös adatbázis) elérése a fizikai helytől függetlenül.
- **Kommunikáció, együttműködés:** e-mail, videokonferencia, közös munka, e-kereskedelem.
- **Teljesítményelosztás, skálázhatóság:** terhelés szétosztása több gépre.
- **Megbízhatóság:** redundáns elemek helyettesítik egymást.
- **Költségcsökkentés:** drága eszközből elég egy.
- Személyes célok: információszerzés, szórakozás, IoT.

Működési modellek: **kliens–szerver** és **P2P**.

## 2. Felosztás kiterjedés szerint

| Típus | Kiterjedés | Példa |
|---|---|---|
| **PAN** | ~1–10 m, egy személy körül | Bluetooth |
| **LAN** | épület, campus (~1 km) | Ethernet, Wi-Fi |
| **MAN** | város (~10 km) | városi optikai gyűrű, kábeltévé-hálózat |
| **WAN** | ország, kontinens | szolgáltatói gerinchálózat |
| **GAN / Internet** | az egész Föld | hálózatok hálózata |

## 3. Felosztás topológia szerint

| Topológia | Felépítés | Előny | Hátrány |
|---|---|---|---|
| **Sín** | minden állomás egy közös kábelen | olcsó, kevés kábel | a sín szakadása mindent leállít, ütközések |
| **Csillag** | mindenki egy központi eszközhöz (switch) | egy hiba csak egy gépet érint, könnyen bővíthető | a központ kiesése mindent leállít |
| **Gyűrű** | zárt lánc, az adat állomásról állomásra halad | vezérjellel ütközésmentes | egy szakadás megszakítja a kört (kettős gyűrű segít) |
| **Fa** | hierarchikus csillagok | strukturált, bővíthető | egy belső elem kiesése alhálózatot vág le |
| **Háló** | teljes: mindenki mindenkivel; részleges | nagy redundancia | teljes hálóhoz N(N−1)/2 kapcsolat |
| **Hibrid** | az előzők kombinációja | rugalmas | bonyolultabb |

A **fizikai** topológia a kábelezés, a **logikai** az adat útja; eltérhet (a hubos Ethernet fizikailag csillag, logikailag sín). Átviteli technológia szerint: **adatszóró** (közös csatorna) és **pont-pont** hálózat.

## 4. Az Internet felépítése

Az Internet **hálózatok hálózata**: hosztok, kommunikációs kapcsolatok, csomagkapcsolók (routerek, switchek), internetszolgáltatók (ISP-k), és mindezt protokollok (IP, TCP, HTTP) fogják össze; a szabványok RFC-k.

| Rész | Tartalom |
|---|---|
| **Hálózat széle** | Hosztok: kliensek, szerverek (adatközpontok). |
| **Hozzáférési hálózat** | A hosztot az első routerhez köti: DSL, kábel (HFC), optika (FTTx), Ethernet, Wi-Fi, mobil (4G, 5G). |
| **Mag** | Összekapcsolt routerek hálója, **csomagkapcsolás**, tárol-és-továbbít elv. |

**ISP-hierarchia:** Tier-1 (globális gerinc, egymással peering), Tier-2 (regionális, tranzitot vásárol és peeringel), Tier-3 (hozzáférési ISP). **Tranzit:** fizetett hozzáférés az egész Internethez; **peering:** egyenrangú forgalomcsere. Az **IXP**-k (pl. BIX) közös forgalomcserélő pontok; a tartalomszolgáltatók (Google) saját hálózatot építenek.

```mermaid
flowchart TB
  T1A["Tier-1 ISP"] ---|peering| IXP1(["IXP"])
  T1B["Tier-1 ISP"] ---|peering| IXP1
  CP["Tartalomszolgáltató"] ---|peering| IXP1
  T1A -->|tranzit| R1["Regionális ISP"]
  T1B -->|tranzit| R2["Regionális ISP"]
  R1 -->|tranzit| A1["Hozzáférési ISP"]
  R2 -->|tranzit| A2["Hozzáférési ISP"]
  A1 --> H1["otthoni hálózat"]
  A2 --> H2["mobilhálózat"]
```

## 5. Rétegezés

Minden réteg jól meghatározott **szolgáltatást** nyújt a felette lévőnek, csak a szomszédjával érintkezik **interfészen** át; két gép azonos rétegei a réteg **protokollja** szerint „beszélgetnek”. Küldéskor minden réteg hozzáfűzi a fejlécét (**beágyazás**): üzenet → szegmens → csomag → keret → bitek.

## 6. Az ISO-OSI modell (7 réteg)

| # | Réteg | Feladat | PDU, példa |
|---|---|---|---|
| 7 | **Alkalmazási** | Hálózati szolgáltatások az alkalmazásoknak. | üzenet; HTTP, SMTP, DNS |
| 6 | **Megjelenítési** | Adatábrázolás egységesítése: kódolás, tömörítés, titkosítás. | ASN.1, JPEG |
| 5 | **Viszony** | Viszony felépítése, bontása, párbeszéd-irányítás, szinkronizáció (ellenőrzőpontok). | RPC |
| 4 | **Szállítási** | **Vég-vég** kapcsolat folyamatok között: darabolás, sorrend, hibamentesség, forgalomszabályozás, portok. | szegmens; TCP, UDP |
| 3 | **Hálózati** | **Logikai címzés**, **útvonalválasztás** forrástól célig, torlódáskezelés. | csomag; IP; router |
| 2 | **Adatkapcsolati** | Keretezés, **MAC-címzés**, hibajelzés (CRC), közeghozzáférés. | keret; Ethernet; switch |
| 1 | **Fizikai** | Bitek átvitele: jelszint, időzítés, csatlakozó, közeg. | bit; hub, kábel |

Referenciamodellként ma is használjuk (L2, L3, L7), protokolljai nem terjedtek el.

## 7. Az ötrétegű TCP/IP modell

| # | Réteg | Feladat | Protokollok |
|---|---|---|---|
| 5 | **Alkalmazási** | Hálózati alkalmazások (az OSI 5–7 feladatait is az alkalmazás végzi). | HTTP, SMTP, DNS, DHCP, SSH |
| 4 | **Szállítási** | Folyamatok közötti átvitel; **TCP**: összeköttetés-alapú, megbízható; **UDP**: összeköttetés nélküli, gyors. | TCP, UDP |
| 3 | **Hálózati (Internet)** | Csomagok eljuttatása forrástól célig, best effort. | IPv4, IPv6, ICMP |
| 2 | **Adatkapcsolati** | Átvitel szomszédos csomópontok között, keretezés, MAC. | Ethernet, Wi-Fi, PPP |
| 1 | **Fizikai** | Bitek a közegen. | réz, optika, rádió |

A szabvány (RFC 1122) négy rétegű; az ötrétegű oktatási modell a kapcsolati réteget fizikaira és adatkapcsolatira bontja. Középen egyetlen közös protokoll, az **IP** áll (homokóra-elv).

**OSI és TCP/IP összevetése:** OSI 7 réteg, előbb a modell, utána a protokollok, élesen elválasztja a szolgáltatás–interfész–protokoll fogalmát; TCP/IP 4/5 réteg, előbb a protokollok, nincs külön viszony- és megjelenítési réteg, a hálózati réteg csak összeköttetés nélküli, a szállítási réteg TCP-t és UDP-t is ad.

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [NETCOMP-2022-1 – Hálózatok, az Internet felépítése, OSI és TCP/IP](../../NETCOMP/NETCOMP-01/NETCOMP-2022-1_Halozatok_Internet_OSI_TCPIP.md)

- A LAN három jellemzője, statikus és dinamikus csatornakiosztás, a WAN felépítése (hoszt, alhálózat, tárol-és-továbbít).
- Adatszóró és pont-pont hálózat táblázata, unicast/broadcast/multicast; topológiaábra; Tanenbaum-féle csoportosítás.
- Az Internet két nézőpontból; hozzáférési technológiák részletei (DSLAM, CMTS, home gateway).
- Csomóponti késleltetés képlete és számpélda (0,12 + 0,10 ms); vonal- és csomagkapcsolás összevetése (10 vs. kb. 35 felhasználó); forwarding és routing.
- Az ISP-szerkezet lépésenkénti levezetése, Tier-1/2/3, POP, multihoming; az Internet rövid története.
- Beágyazási és eszközszint-ábrák; az OSI rétegkialakítási elvei és bukásának okai; homokóra-ábra; OSI–TCP/IP megfeleltetési ábra és részletes összevetés.
- Gyakori tévedések, szóbeli próba.
