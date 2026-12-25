# NETCOMP-2022-2 – Passzív és aktív hálózati építőelemek

> Mutassa be a számítógép hálózatokban használt passzív és aktív építőelemeket.

**A felelet váza:** mi a különbség a passzív és az aktív elem között → passzív elemek: átviteli közegek (réz, koax, optika), csatlakozók és rendezőelemek, strukturált kábelezés → aktív elemek a rétegek szerint: hálózati kártya, repeater és hub, híd és switch, router, hozzáférési pont, modem → ütközési és szórási tartományok → összefoglaló táblázat.

## 1. Passzív és aktív elem – mi a különbség?

| Szempont | Passzív elem | Aktív elem |
|---|---|---|
| Mit csinál a jellel? | csak **vezeti**, **összeköti** vagy **rendezi**. Nem erősíti, nem értelmezi, nem dönt. | **feldolgozza**: újragenerálja, értelmezi a keretet vagy csomagot, és dönt a továbbításról |
| Tápellátás | nem kell neki | kell neki (saját tápról vagy PoE-n át) |
| Réteg | csak a fizikai réteg (1.) | az 1. rétegtől felfelé, eszköztől függően a 2–3. rétegig vagy afölé |
| Konfigurálható? | nem | gyakran igen (címek, táblák, VLAN, útválasztás) |
| Példák | kábel, csatlakozó, fali aljzat, patch panel, rack, optikai rendező | hálózati kártya, repeater, hub, switch, router, hozzáférési pont, modem |

Gyakorlati ökölszabály, hogy az aktív eszköz árammal működik, a passzív anélkül. A pontos megkülönböztetés azonban az, hogy **beavatkozik-e a jelbe vagy az adatforgalomba**. Egy PoE-t vivő UTP-kábel például áramot is szállít, mégis passzív elem marad, mert a jelet nem dolgozza fel.

## 2. Passzív elemek

### 2.1 Sodrott érpár (twisted pair)

Két szigetelt rézvezetéket spirálisan összesodornak. A két ér által felvett zaj így közel azonos lesz, és a vevő a kettő **különbségét** figyeli, ezért a zaj nagyrészt kiesik. Emellett csökken a párok közötti **áthallás** (crosstalk) és a kisugárzás. Az egy kábelben futó párokat eltérő sodrási sűrűséggel készítik, hogy kevésbé zavarják egymást. A hálózati kábel **4 érpárból** (8 érből) áll.

**Árnyékolás szerint**

- **UTP** (*Unshielded Twisted Pair*): nincs árnyékolás. Olcsó, vékony, könnyen szerelhető, ezért ez a legelterjedtebb.
- **FTP / ScTP** (*Foiled / Screened TP*): az egész érköteg körül van egy fólia- vagy hálóárnyékolás.
- **STP** (*Shielded TP*): a párok egyenként is árnyékoltak, és gyakran az egész köteg is. Ez jobb zavarvédelmet ad, de drágább és nehezebb szerelni. Az árnyékolást földelni kell, különben antennaként működhet.
- A mai szabványos jelölés (ISO/IEC 11801) két mezőben írja le a köteg és a párok árnyékolását: **U/UTP** (sehol nincs), **F/UTP** (csak a köteg körül fólia), **S/FTP** (a köteg körül háló, a párok körül fólia).

**Kategóriák** (a követelmények a frekvenciasávra és az áthallásra is vonatkoznak):

| Kategória | Sávszélesség | Tipikus Ethernet | Megjegyzés |
|---|---|---|---|
| Cat5 | 100 MHz | 100 Mb/s (100BASE-TX) | elavult |
| Cat5e | 100 MHz | 1 Gb/s (1000BASE-T) | szigorúbb áthallási előírások |
| Cat6 | 250 MHz | 1 Gb/s, 10 Gb/s rövid távon (kb. 55 m-ig) | |
| Cat6A | 500 MHz | 10 Gb/s 100 m-en | ma ez a jellemző új telepítés |
| Cat7 / Cat7A | 600 / 1000 MHz | 10 Gb/s | csak árnyékolt (S/FTP), ISO-szabvány |
| Cat8 | 2000 MHz | 25 / 40 Gb/s | max. 30 m, adatközponti rövid kapcsolat |

**Hossz és sebesség együtt számít.** A szokásos 1000BASE-T csatorna Cat5e kábellel legfeljebb 100 m, ebből jellemzően 90 m az állandó szakasz és összesen 10 m a két oldali patch kábel. Más szabványoknál eltérhet a határ, lásd a Cat8 sort.

**RJ45 csatlakozó és bekötés.** A 8 pólusú (8P8C) RJ45 dugóban az erek sorrendjét két szabvány adja meg. A **T568A** és a **T568B** csak abban tér el, hogy a narancs és a zöld pár helyet cserél.

| Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| **T568A** | zöld-fehér | zöld | narancs-fehér | kék | kék-fehér | narancs | barna-fehér | barna |
| **T568B** | narancs-fehér | narancs | zöld-fehér | kék | kék-fehér | zöld | barna-fehér | barna |

*A „narancs-fehér” a fehér alapú, narancs csíkos ér, amely a tömör narancs ér párja.*

**MDI és MDI-X.** 10/100 Mb/s-nál egy-egy érpár egy irányt visz. Az **MDI** port (PC, router) az 1-2 páron ad és a 3-6 páron vesz. Az **MDI-X** port (switch, hub) ezt fordítva, belül keresztezve kezeli. Ezért köthető össze egyenes kábellel a PC és a switch, két azonos portú eszköz között viszont keresztkötés kell.

**Auto-MDI-X.** A port maga érzékeli, melyik érpáron érkezik a jel, és szükség esetén elektronikusan megcseréli az adó és a vevő párt. Így bármilyen eszközpárhoz jó az egyenes kábel is, és a keresztkötésű is. A gigabites (1000BASE-T) portoknál ez gyakorlatilag mindig megvan, de ez külön funkció. A gigabites átvitel mind a négy párt kétirányúan használja.

- **Egyenes kábel** (*straight-through*): mindkét végén ugyanaz a szabvány (A–A vagy B–B). Rögzített 10BASE-T vagy 100BASE-TX portoknál MDI-t köt össze MDI-X-szel, például PC-t a switch-csel.
- **Keresztkötésű kábel** (*crossover*): a kétpáros 10/100-as bekötésnél az egyik végén T568A, a másikon T568B. Azonos bekötésű portokat köt össze (PC–PC, switch–switch), mert a kétpáros 10/100-as bekötésnél az egyik oldal adó érpárját (1-2) a másik oldal vevő érpárjára (3-6) kell vezetni. Auto-MDI-X-es eszközöknél ma ritkán van rá szükség.
- **Rollover (konzol) kábel:** a pinek sorrendje teljesen megfordul (1↔8, 2↔7, …). Ezzel csatlakozunk egy router vagy switch **konzolportjára** a kezdeti konfiguráláshoz.
- **Soros (serial) kábel:** régebbi WAN-kapcsolatoknál két eszköz soros portját köti össze. A **DCE** oldal (például a modem) adja az órajelet, a **DTE** oldal (például a router) ehhez igazodik. Laborban két router közül az egyiket kell DCE-nek beállítani.

**Telepítés szerint:** a **fali (horizontális) kábel** tömör erű, mert fixen szerelik, és ez jobb az átvitelnek. A **patch (lengő) kábel** sodrott erű, hajlékony, és az eszközök bekötésére szolgál.

**Power over Ethernet (PoE):** az UTP-n tápfeszültség is átvihető, így egy IP-kamera, IP-telefon vagy hozzáférési pont külön táp nélkül működhet. A tápláló port felső teljesítményhatárai a kábelveszteség előtt a következők. 802.3af (15,4 W), 802.3at (30 W), 802.3bt (60–90 W). A tápot egy aktív eszköz, a PoE-switch vagy injektor adja.

### 2.2 Koaxiális kábel

**Felépítése** belülről kifelé: tömör réz **belső vezető** → **szigetelő** (dielektrikum) → fonott **külső vezető**, ami egyben árnyékolás → műanyag **védőburkolat**. A két vezető közös tengelyű (koaxiális), ezért jól árnyékolt. A sodrott érpárnál nagyobb távolságra és nagyobb frekvencián használható.

- **50 Ω:** digitális átvitel. A régi Ethernet ilyen kábelen futott, sín topológiában: 10BASE5 vastag koax 500 m-ig, 10BASE2 vékony koax 185 m-ig, BNC-csatlakozóval és mindkét végén lezáró ellenállással.
- **75 Ω:** analóg átvitel, kábeltévé. Ma ezen fut a **HFC** (kábelinternet) előfizetői szakasza és a műholdvevők bekötése.

LAN-okban a koaxot mára teljesen kiszorította a sodrott érpár és az optika.

### 2.3 Optikai kábel (fényvezető szál)

A bitet **fényimpulzus** viszi: fény van vagy nincs. A szál részei:

- **mag** (*core*): üveg vagy műanyag, nagyobb törésmutatóval,
- **héj** (*cladding*): kisebb törésmutatójú üvegréteg,
- **védőbevonat**, húzásálló szálak, külső köpeny.

Mivel a mag törésmutatója nagyobb a héjénál, a határfelületre elég lapos szögben érkező fény **teljes visszaverődést** szenved, és hajlításnál is a magban marad. Az adó LED vagy lézer, a vevő fotodióda.

| | Többmódusú (multimode, MMF) | Egymódusú (single-mode, SMF) |
|---|---|---|
| Magátmérő | 50 vagy 62,5 µm | kb. 9 µm |
| Fényforrás | LED, VCSEL (850 / 1300 nm) | lézer (1310 / 1550 nm) |
| Terjedés | sok fényút (módus), ezek eltérő hossza szétkeni az impulzust (**módusdiszperzió**) | gyakorlatilag egyetlen fényút |
| Távolság | néhány száz m – kb. 2 km | több tíz, akár több száz km |
| Költség | olcsóbb aktív eszközök | drágább lézeres adók |
| Tipikus hely | épületen belül, adatközpont | gerinchálózat, FTTH, nagy távolságok |

**Előnyök:** nagyon nagy sávszélesség, kis csillapítás (nagy távolság erősítés nélkül), érzéketlen az elektromágneses zavarokra, nem sugároz, ezért nehéz lehallgatni. Nincs földhurok, és villámvédelmi szempontból is előnyös, mert nem vezet áramot. Vékony és könnyű.
**Hátrányok:** drágább szerelni (hegesztés, csatlakozózás), sérülékeny a túlhajlításra, és a végpontokon optikai–elektromos átalakítás kell.
**Csatlakozók:** SC, LC (kis méretű, ma a legelterjedtebb), ST. Az eszközökben gyakran cserélhető **SFP/SFP+** modul fogadja a szálat.

### 2.4 Vezeték nélküli közeg

A rádióhullám **átviteli közeg**, nem eszköz. Hatással vannak rá a visszaverődés, a többutas terjedés, a csillapítás és az interferencia. A hozzá tartozó passzív elem az **antenna** (körsugárzó vagy irányított). A jelet előállító és feldolgozó hozzáférési pont és vezeték nélküli kártya viszont aktív.

### 2.5 Rendező- és szerelési elemek, strukturált kábelezés

- **Fali aljzat:** itt végződik a fali kábel a munkaállomásnál.
- **Patch panel (rendezőpanel):** a rackben ide futnak be a fali kábelek. Rövid patch kábelekkel tetszőlegesen átköthetők a switch portjaira. Tesztelés és átrendezés így a fix kábelezés megbontása nélkül lehetséges.
- **Rack szekrény:** szabványos, **19 hüvelykes** szerelési rendszerhez készült, zárható fémszekrény (a 19 hüvelyk az előlap névleges szélessége), álló vagy fali kivitelben. Az eszközök magassága **U** egységben adott, 1 U = 44,45 mm. Benne vannak a patch panelek, a switchek, a routerek, a szerverek és a szünetmentes táp.
- **Optikai rendező:** a szálak végződtetésére és hegesztésére szolgál.
- **Kábelcsatorna, kábeltálca, rendezők:** a kábelek vezetésére szolgálnak.

A **strukturált kábelezés** szabványos, hierarchikus rendszer. A munkahelyi aljzatoktól a fali kábel a szinti rendezőig (rackig) fut, az épületek és szintek rendezőit pedig gerinckábel (gyakran optika) köti össze. Előnye, hogy bármely aljzat bármely eszközre átköthető.

```mermaid
flowchart LR
  PC["Munkaállomás"] -->|"patch kábel"| AJ["Fali aljzat"]
  AJ -->|"fali (horizontális) kábel, max. 90 m"| PP["Patch panel<br/>(rack)"]
  PP -->|"patch kábel"| SW["Switch<br/>(rack)"]
  SW -->|"gerinckábel, gyakran optika"| MAG["Épületi / központi rendező"]
```

*A PC–switch csatorna összesen legfeljebb 100 m: 90 m fali kábel és kb. 10 m patch kábel együtt.*

## 3. Aktív elemek

### 3.1 Hálózati kártya (NIC)

A **hálózati kártya** (*Network Interface Card*) a végberendezést a közeghez illeszti. Az 1. és 2. rétegben dolgozik: kódolja és dekódolja a jelet, keretet képez, kezeli a közeghozzáférést és a hibaellenőrzést (FCS/CRC). Ma általában az alaplapra integrált, vezetékes és vezeték nélküli változatban is létezik.

Az Ethernet- és Wi-Fi-interfészek szokásos **MAC-címe 48 bites**. Gyárilag kiosztott, 24 bites OUI-ra épülő címnél az első három bájt a kiosztó szervezetet azonosítja. Helyileg beállított vagy véletlenszerűsített címnél ebből nem következtethetünk a gyártóra. A cím az adott adatkapcsolati hálózaton használatos, a router a következő Ethernet-szakaszon új keretet készít.

### 3.2 Repeater (jelismétlő) – 1. réteg

A közegben a jel csillapodik és torzul, ezért a szegmens hossza korlátos. A **repeater** a beérkező jelet **újragenerálja** (nem csak felerősíti, hanem helyreállítja a jelalakot és az időzítést), és továbbküldi. Nem értelmezi az adatot, nem szűr, nem választ útvonalat, csak a szegmens hosszát növeli. A két oldalnak azonos hálózati technológiájúnak kell lennie.

A régi, 10 Mb/s-os koaxiális Ethernetben az **5-4-3 szabály** korlátozta a használatát: két állomás között legfeljebb 5 szegmens és 4 repeater lehetett, és ebből csak 3 szegmensre lehetett állomást kötni. A rokon **médiakonverter** két különböző közeget köt össze, például rezet optikával.

### 3.3 Hub (többportos repeater) – 1. réteg

Az egyik portján érkező jelet **minden más portjára** kiküldi. A csatlakozó gépek tehát egy közös közegen osztoznak: egy **ütközési tartományt** alkotnak, a sávszélesség megosztott, és csak **félduplex** működés lehetséges. Fizikailag csillag topológiájú, logikailag sín.

- **Aktív hub:** tápellátása van, és újragenerálja a jelet. Ez a szokásos hub.
- **Passzív hub:** csak összekötési pont, nem erősít. Ez valójában passzív elem, ma gyakorlatilag nem használják.

A hubot mára teljesen kiszorította a switch.

### 3.4 Híd (bridge) és switch (kapcsoló) – 2. réteg

A **híd** két (néhány) LAN-szegmenst köt össze, és a keretek **cél-MAC-címe** alapján dönt: ha a címzett ugyanazon az oldalon van, nem engedi át a keretet. Ezzel szétválasztja az ütközési tartományokat. A **switch** lényegében sokportos, hardveresen gyorsított híd.

**A switch működése:** a switch egy **MAC-címtáblát** (CAM-tábla, „kapcsolótábla”) épít, amely MAC-cím → port párokat tartalmaz.

1. **Tanulás:** minden beérkező keret **forrás-MAC-címét** felveszi a táblába azzal a porttal együtt, amelyen a keret érkezett. A bejegyzés egy idő után elévül.
2. **Továbbítás és szűrés:** a **cél-MAC-címet** keresi a táblában. Ha megtalálja, csak arra az egy portra küldi a keretet. Ha a cél ugyanazon a porton van, ahonnan a keret jött, eldobja (szűrés).
3. **Elárasztás (flooding).** Ismeretlen egyedi cél vagy broadcast esetén a switch a bejövő port kivételével az adott VLAN továbbításra jogosult portjaira küld. Az ábra egyszerű modelljében a multicastot is így kezeli. Például IGMP-snoopinggal az IPv4-csoportforgalom szűkíthető.

```mermaid
flowchart TD
  IN["Keret érkezik az X portra"] --> LEARN["Tanulás: forrás-MAC → X port<br/>bejegyzés a MAC-táblába"]
  LEARN --> BC{"Broadcast vagy<br/>multicast a cél?"}
  BC -->|igen| FLOOD["Elárasztás: a VLAN továbbító portjaira,<br/>kivéve X-et"]
  BC -->|nem| LOOK{"Szerepel a cél-MAC<br/>a táblában?"}
  LOOK -->|nem| FLOOD
  LOOK -->|"igen, Y porton"| SAME{"Y = X?"}
  SAME -->|igen| DROP["Szűrés: eldobja"]
  SAME -->|nem| FWD["Továbbítás csak az Y portra"]
```

**A switch további jellemzői**

- **Portonként elkülönül a közeg.** Közvetlen, full duplex összeköttetésen nincs ütközés. Ha az egyik portra hub csatlakozik, a hub közös, fél duplex szegmensén továbbra is lehet ütközés.
- **A szórási tartomány határa a VLAN.** Egy VLAN több switchre is kiterjedhet, és egy switchen több VLAN létezhet. Közöttük router vagy L3 switch továbbít. A trönk több VLAN kereteit viszi, rendszerint 802.1Q-címkével.
- **Hurokvédelem:** redundáns kapcsolatoknál a broadcast keretek végtelen körözhetnének (*broadcast storm*), mert az Ethernet keretnek nincs TTL-je. A **Spanning Tree Protocol (STP, 802.1D)** feszítőfát épít, és logikailag lezárja a fölösleges utakat.
- **Kapcsolási módok:** a **store-and-forward** a teljes keretet beolvassa és az FCS-sel ellenőrzi (hibás keretet nem továbbít, de lassabb). A **cut-through** a cél-MAC (az első 6 bájt) beolvasása után azonnal továbbít. A **fragment-free** az első 64 bájt után kezd továbbítani, így kiszűri az ütközésből eredő töredékeket.
- **Menedzselhető és nem menedzselhető switch:** a menedzselhető switch konfigurálható (VLAN, STP, port-security, megfigyelés), a nem menedzselhető csak „dugd be és működik”.
- **L3 (többrétegű) switch:** switch, amely hardveresen IP-útválasztást is végez, jellemzően VLAN-ok között.

### 3.5 Router (forgalomirányító) – 3. réteg

A **router** különböző IP-hálózatokat köt össze. A csomag **cél-IP-címe** és a továbbítási táblája alapján választja ki a kimenő interfészt és a következő ugrást. Minden interfésze **külön szórási tartomány**, mert a broadcastot nem továbbítja. Útvonalat statikusan vagy dinamikus protokollokkal (RIP, OSPF, EIGRP, BGP) tanul. Továbbításkor csökkenti a TTL-t, és a kimeneti közegnek megfelelő új keretbe teszi a csomagot.

Felépítése: CPU, RAM, flash, NVRAM és interfészek. Egy Cisco routeren a flash az operációs rendszert (IOS), az NVRAM a mentett konfigurációt tárolja. Típusai: szolgáltatói (ISP) router, vállalati router, SOHO / otthoni router. A felépítést és az útválasztást részletesen a [NETCOMP-5](../NETCOMP-05/NETCOMP-2022-5_Routerek_es_forgalomiranyitas.md) tárgyalja.

### 3.6 Vezeték nélküli hozzáférési pont (Access Point, AP)

Infrastruktúra módú WLAN-ban (IEEE 802.11, Wi-Fi) a kliensek az AP-hoz kapcsolódnak. Az AP **2. rétegbeli híd** a vezeték nélküli és a vezetékes Ethernet hálózat között. Időnként **beacon kereteket** sugároz, amelyekben a hálózat neve (**SSID**) is szerepel, és ez alapján a kliensek csatlakozhatnak. A lefedett terület a **cella**, mérete az adóteljesítménytől, az antennától és a környezettől függ. Nagyobb területen több, átfedő cellájú AP kell, ezek között a kliens **roamingolhat**. Nagy hálózatokban az AP-kat központi **WLAN-vezérlő** kezeli.

### 3.7 Modem és egyéb aktív eszközök

- **Modem (modulátor–demodulátor).** A biteknek megfelelően modulálja a vivőjelet, vételkor visszanyeri az adatokat. Például a DSL-modem telefonérpárt, a kábelmodem koaxiális csatlakozást használ. Az optikai hozzáférés hálózatvégződtető eszköze az ONT/ONU.
- **Otthoni router (home gateway):** egy dobozban modem, router, NAT, DHCP-szerver, tűzfal, switch és Wi-Fi AP.
- **Tűzfal:** szabályok alapján engedi vagy tiltja a forgalmat a 3–4. rétegben, a fejlettebbek egészen az alkalmazási rétegig (7.).
- **Átjáró (gateway):** eltérő protokollú hálózatok között fordít, akár az alkalmazási rétegben.
- **Kiegészítő infrastruktúra:** a **szerverek** szolgáltatásokat nyújtanak, és a hálózat végpontjai, nem továbbítóelemei. A **szünetmentes táp (UPS)** akkumulátorról tovább táplálja az eszközöket áramkimaradáskor, és kiszűri a hálózati feszültség zavarait. A rackben az aktív eszközök mellett kap helyet.

## 4. Ütközési és szórási tartományok

- **Ütközési tartomány** (*collision domain*): azon eszközök köre, amelyek egyidejű adása ütközik. A **hub és a repeater nem bontja**, a **switch, a híd és a router portonként bontja**.
- **Szórási tartomány** (*broadcast domain*): ameddig egy broadcast keret eljut. A hub és a switch **nem bontja** (VLAN nélkül), a **router bontja**.

**Példa.** A router egyik interfészén egy switch van, a másikon egy hub. A switchre két PC és egy másik hub kapcsolódik, a hubokon két-két PC.

```mermaid
flowchart TB
  R(("Router"))
  subgraph BD1["1. szórási tartomány"]
    SW["Switch"]
    PC1[PC1]
    PC2[PC2]
    H1["Hub 1"]
    PC3[PC3]
    PC4[PC4]
  end
  subgraph BD2["2. szórási tartomány"]
    H2["Hub 2"]
    PC5[PC5]
    PC6[PC6]
  end
  R --- SW
  R --- H2
  SW --- PC1
  SW --- PC2
  SW --- H1
  H1 --- PC3
  H1 --- PC4
  H2 --- PC5
  H2 --- PC6
```

- **Szórási tartomány: 2**, mert a routernek két LAN-interfésze van.
- **A hagyományos számlálás szerint 5 elkülönített szegmens van.** Ezek: router–switch, switch–PC1, switch–PC2, a switch–Hub 1 port a Hub 1-gyel, PC3-mal és PC4-gyel együtt, valamint a router–Hub 2 port Hub 2-vel, PC5-tel és PC6-tal együtt. Ha a közvetlen kapcsolatok full duplexek, tényleges ütközés csak a két hubos szegmensen lehet.

## 5. Összefoglaló táblázat

| Eszköz | OSI-réteg | Mi alapján dönt? | Ütközési tartomány | Szórási tartomány | Aktív / passzív |
|---|---|---|---|---|---|
| Kábel, csatlakozó, patch panel | 1 | nem dönt | – | – | passzív |
| Repeater, hub | 1 | nem dönt, mindenhová továbbít | nem bontja | nem bontja | aktív |
| Hálózati kártya | 1–2 | saját MAC-cím | – | – | aktív |
| Híd, switch | 2 | cél-MAC-cím, MAC-tábla | portonként bontja | nem bontja (VLAN-nal igen) | aktív |
| Hozzáférési pont | 1–2 | MAC-cím (híd a WLAN és a LAN között) | – | nem bontja | aktív |
| Router, L3 switch | 3 | cél-IP-cím, útválasztási tábla | bontja | bontja | aktív |
| Tűzfal | 3–7 | szabályok (cím, port, alkalmazás) | interfészfüggő | útválasztó módban bontja, átlátszó hídként nem feltétlenül | aktív |

## 6. Gyakori tévedések

Ezek az örökölt jegyzetekben is előfordulnak.

- **A hub nem passzív elem**, csak a ritka passzív hub az. A szokásos hub tápellátást igénylő, jelet újrageneráló aktív eszköz az 1. rétegben. Az, hogy „passzívan továbbít”, csak annyit jelent, hogy nem értelmezi a forgalmat.
- A **MAC-cím** nem „protokolltól független” azonosító. Az IEEE 802-es hálózatok 2. rétegbeli címe, csak a helyi hálózaton számít, és szoftveresen átírható.
- A **switch** a broadcastot és az ismeretlen célú kereteket nem „ugyanúgy továbbítja”, hanem **elárasztja** velük az adott VLAN többi továbbító portját. A hurkok ellen STP kell.
- Az a régi állítás, hogy a sodrott érpár „több kilométeren erősítés nélkül alkalmazható”, a telefonos (hang)átvitelre vonatkozik. **Cat5e és 1000BASE-T esetén a csatorna legfeljebb 100 m.**
- Auto-MDI-X nélkül a portkiosztás dönt. A PC és egy router hagyományos 100BASE-TX portja például egyaránt MDI lehet, ilyenkor keresztkötés kell, pedig különböző eszközökről van szó.
- A hozzáférési pont nem „SSID-csomagokat” sugároz, hanem **beacon kereteket**, amelyekben az SSID is szerepel. Működése szerint híd, nem hub.

## Szóbeli próba

1. Mi alapján soroljuk egy elemet az aktív vagy a passzív csoportba? Hová tartozik a PoE-t vivő UTP-kábel?
2. Miért sodorják az érpárokat? Mi a különbség az U/UTP és az S/FTP kábel között?
3. Mikor kell egyenes, keresztkötésű és rollover kábel? Mi az Auto-MDI-X?
4. Hasonlítsd össze az egymódusú és a többmódusú optikai szálat. Miért marad a fény a magban?
5. Rajzold fel egy munkaállomás bekötését a rackig. Hogyan oszlik meg a 100 m?
6. Írd le, hogyan tanul és hogyan továbbít a switch. Mi történik, ha a cél-MAC ismeretlen?
7. Mi a különbség a hub, a switch és a router között az ütközési és a szórási tartomány szempontjából? Számold meg a tartományokat a példában.
8. Mire jó a VLAN és az STP?

## Források

- [Hivatalos tételsor](../../README.md#netcomp), `netcomp-2022-hu-221024020330.pdf`, NETCOMP-2022-2. Összevetéshez `2_2022.docx` és `2_NETCOMP-2022-2.pdf`, 1–4. o.
- `IPA-TOPIC01-PREZI-INTERNET.pdf`, 7–8. o. (közegek), `HÁLÓ_TÉTEL_KIDOLGOZÁS.pdf`, 67–68. o. (passzív és aktív elemek).
- [Cisco – Auto-MDIX és kábelek](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst1000/hardware/installation/24_48_port_hig/b_c1000_24_48_hig/switch_installation.pdf#page=28), [Cisco – MAC-tanulás, továbbítás és elárasztás](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr2-fwd/cdp-lldp-mac-udld/cdp-lldp-mac-udld-configuration-guide.pdf#page=24), [RFC 9542 – globális és helyi MAC-címek](https://www.rfc-editor.org/rfc/rfc9542.html).
