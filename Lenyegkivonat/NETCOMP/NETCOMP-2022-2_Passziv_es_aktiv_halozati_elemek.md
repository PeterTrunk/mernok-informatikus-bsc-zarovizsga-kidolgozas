# NETCOMP-2022-2 – Passzív és aktív hálózati építőelemek (lényegkivonat)

> Mutassa be a számítógép hálózatokban használt passzív és aktív építőelemeket.

## 1. Passzív és aktív elem

| | Passzív elem | Aktív elem |
|---|---|---|
| Mit csinál a jellel? | Csak vezeti, összeköti, rendezi; nem erősít, nem dönt. | Feldolgozza: újragenerálja, értelmezi a keretet/csomagot, dönt a továbbításról. |
| Tápellátás | Nem kell | Kell (saját táp vagy PoE) |
| Réteg | Fizikai (1.) | 1. rétegtől felfelé |
| Példa | Kábel, csatlakozó, aljzat, patch panel, rack | Hálózati kártya, repeater, hub, switch, router, AP, modem |

## 2. Passzív elemek

### Sodrott érpár

- Két összesodort rézér; a zaj mindkét érre hasonlóan hat, a vevő a különbséget figyeli → kevesebb zaj és áthallás. Hálózati kábelben 4 érpár.
- Árnyékolás: **UTP** (nincs, legelterjedtebb), **FTP** (fólia a köteg körül), **STP / S/FTP** (párok is árnyékolva, földelni kell).
- Kategóriák: Cat5e (1 Gb/s), Cat6, **Cat6A** (10 Gb/s 100 m-en), Cat7, Cat8 (25/40 Gb/s, 30 m). Ethernet-csatorna max. **100 m** (90 m fali + 10 m patch).
- **RJ45** csatlakozó, T568A / T568B bekötés. Kábeltípusok: **egyenes** (különböző eszközök, pl. PC–switch), **keresztkötésű** (azonos eszközök, pl. PC–PC; ma az Auto-MDI-X miatt ritkán kell), **rollover** (konzolport).
- Fali kábel tömör erű, patch kábel sodrott erű, hajlékony. **PoE:** tápfeszültség az UTP-n (IP-kamera, AP).

### Koaxiális kábel

Belső vezető → szigetelő → fonott külső vezető (árnyékolás) → burkolat. Jól árnyékolt. 50 Ω: régi Ethernet (10BASE5, 10BASE2, sín); 75 Ω: kábeltévé, kábelinternet (HFC). LAN-okban elavult.

### Optikai kábel

A bitet fényimpulzus viszi; a mag törésmutatója nagyobb a héjénál → **teljes visszaverődés**.

| | Többmódusú (MMF) | Egymódusú (SMF) |
|---|---|---|
| Mag | 50 / 62,5 µm | ~9 µm |
| Fényforrás | LED, VCSEL | lézer |
| Távolság | ~2 km-ig | több tíz–száz km |
| Hely | épületen belül, adatközpont | gerinchálózat, FTTH |

Előny: nagy sávszélesség, kis csillapítás, zavarérzéketlen, nehezen lehallgatható. Hátrány: drága szerelés, sérülékeny. Csatlakozók: SC, LC, ST; SFP-modul.

### Vezeték nélküli közeg

A rádióhullám közeg; passzív eleme az **antenna**.

### Rendező- és szerelési elemek, strukturált kábelezés

Fali aljzat, **patch panel** (a fali kábelek végződése a rackben, átköthető a switchre), **19"-os rack** (magasság U-ban), optikai rendező, kábelcsatorna. **Strukturált kábelezés:** szabványos, hierarchikus rendszer – aljzat → fali kábel → szinti rendező → gerinckábel → központi rendező.

```mermaid
flowchart LR
  PC["Munkaállomás"] -->|"patch kábel"| AJ["Fali aljzat"]
  AJ -->|"fali kábel, max. 90 m"| PP["Patch panel (rack)"]
  PP -->|"patch kábel"| SW["Switch (rack)"]
  SW -->|"gerinckábel, optika"| MAG["Központi rendező"]
```

## 3. Aktív elemek

| Eszköz | Réteg | Működés |
|---|---|---|
| **Hálózati kártya (NIC)** | 1–2 | A gépet a közeghez illeszti: jelkódolás, keretezés, közeghozzáférés, CRC. 48 bites **MAC-cím**. |
| **Repeater** | 1 | A csillapodott jelet **újragenerálja**, a szegmenst hosszabbítja; nem szűr. |
| **Hub** | 1 | Többportos repeater: minden portra kiküldi a jelet; egy ütközési tartomány, félduplex. Elavult. |
| **Híd, switch** | 2 | A **cél-MAC-cím** alapján továbbít; MAC-táblát tanul a forráscímekből; ismeretlen célnál és broadcastnál eláraszt; portonként külön ütközési tartomány, full duplex. VLAN, STP (hurokvédelem), store-and-forward / cut-through. |
| **Router** | 3 | Különböző IP-hálózatokat köt össze a **cél-IP-cím** és az útválasztási tábla alapján; szórási tartományt bont; statikus vagy dinamikus útválasztás (RIP, OSPF, BGP). |
| **Hozzáférési pont (AP)** | 2 | Híd a vezeték nélküli (802.11) és a vezetékes hálózat között; beacon keretek SSID-vel, cellák, roaming. |
| **Modem** | 1 | Modulálja/demodulálja a vivőjelet (DSL, kábelmodem); optikánál ONT. |
| **Tűzfal, átjáró** | 3–7 | Szabályok alapján enged/tilt; protokollfordítás. |

## 4. Ütközési és szórási tartomány

- **Ütközési tartomány:** az egyidejű adás ütközik. Hub, repeater **nem bontja**; switch, híd, router **portonként bontja**.
- **Szórási tartomány:** ameddig a broadcast eljut. Hub, switch nem bontja (VLAN-nal igen); **router bontja**.

| Eszköz | Réteg | Ütközési tartomány | Szórási tartomány |
|---|---|---|---|
| Hub, repeater | 1 | nem bontja | nem bontja |
| Switch, híd | 2 | bontja | nem bontja (VLAN-nal igen) |
| Router | 3 | bontja | bontja |

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [NETCOMP-2022-2 – Passzív és aktív hálózati építőelemek](../../NETCOMP/NETCOMP-02/NETCOMP-2022-2_Passziv_es_aktiv_halozati_elemek.md)

- Az aktív/passzív besorolás pontos szempontja (PoE-s kábel), ISO/IEC 11801 árnyékolási jelölések, kategóriatáblázat sávszélességgel.
- RJ45 T568A/B bekötési táblázat, MDI és MDI-X, Auto-MDI-X, soros kábel (DCE/DTE), PoE-szabványok teljesítménye.
- Koax és optika részletes felépítése, módusdiszperzió, optika előnyei, hátrányai.
- Rack méretek, strukturált kábelezés 100 m-es felosztása.
- NIC és MAC-cím (OUI, helyi cím), 5-4-3 szabály, médiakonverter, aktív és passzív hub.
- A switch tanulási és továbbítási algoritmusa folyamatábrán, VLAN és trönk, STP, kapcsolási módok, menedzselhető és L3 switch.
- Router felépítése (flash, NVRAM), AP működése, home gateway, UPS.
- Kidolgozott tartományszámolási példa ábrával; összefoglaló táblázat; gyakori tévedések; szóbeli próba.
