# NETCOMP-2022-5 – Routerek és forgalomirányítás

> Ismertesse a routerek felépítését és feladatát, részletezze a különböző forgalomirányítási megoldásokat.

## 1. Mit csinál a router?

Az **útválasztó** az OSI-modell hálózati rétegében működő eszköz. Különböző IP-hálózatokat kapcsol össze. A szokásos célcím alapú továbbításkor a csomag cél-IP-címéből és a továbbítási táblából meghatározza a kimenő interfészt és a következő ugrást. A következő ugrás lehet egy szomszédos router vagy a közvetlenül elérhető címzett.

Két külön feladatot érdemes elmondani a vizsgán.

- Az **útvonalválasztás (routing)** során az útválasztó megismeri az elérhető hálózatokat, választ a lehetséges utak közül, és frissíti a tábláit. Ez a vezérlési sík feladata. Például egy összeköttetés megszakadásakor új útvonalat kereshet.
- A **csomagtovábbítás (forwarding)** során a már elkészített táblát használja egy konkrét csomaghoz. Ez az adatsík feladata. A router így sok egymást követő csomagot kezelhet ugyanazzal a korábban kiszámított útvonallal.

Az útválasztási tábla (RIB) az útvonalak kezelését szolgálja. A kiválasztott utakból a gyors keresésre alkalmas továbbítási tábla (FIB) készülhet. Egy otthoni router ezenfelül DHCP-szerver, címfordító, tűzfal, switch és vezeték nélküli hozzáférési pont szerepét is elláthatja.

## 2. Felépítés és a csomag útja az eszközben

| Egység | Feladat |
|---|---|
| Bemeneti interfész | Fogadja a fizikai jelet, feldolgozza az adatkapcsolati keretet, és hozzáférhetővé teszi az IP-csomagot. A továbbítási döntés sok eszközben már itt megtörténik. |
| Kapcsolómező, belső adatút | A bemenettől a kiválasztott kimenetig viszi a csomagot. Megvalósítható például közös memóriával, busszal vagy kapcsolóhálózattal. |
| Kimeneti interfész | Szükség esetén sorba állítja a csomagokat, ütemezi a küldést, majd az adott közegnek megfelelő keretben továbbít. Ha tartósan több adat érkezik, mint amennyit a kimenet át tud vinni, a puffer megtelhet és csomagvesztés történhet. |
| Vezérlőprocesszor és szoftver | Futtatja az útválasztó protokollokat, kezeli a konfigurációt, és gondoskodik a továbbítási információk frissítéséről. Nagy sebességnél a csomagokat külön hardver is feldolgozhatja. |
| Memória és tartós tár | A RAM az aktív állapotot, táblákat és puffereket tárolja. Klasszikus oktatási példában a ROM az indítást segíti, a flash a rendszerképet, az NVRAM a mentett konfigurációt őrzi. A konkrét kialakítás eszközfüggő. |

**Lerajzolható vázlat**

```text
        vezérlőprocesszor → útvonalválasztás → továbbítási tábla
                                                    ↓
bejövő keret → bemenet és célcímkeresés → kapcsolómező → kimeneti sor → új keret
```

### Példa két Ethernet-hálózat között

Az A gép címe 192.168.1.10/24, az alapértelmezett átjárója 192.168.1.1. A B gép címe 192.168.2.20/24. Ugyanannak a routernek a második interfésze 192.168.2.1/24. A példa címfordítás nélküli, mindkét interfész működik.

1. A saját /24-es maszkjával A megállapítja, hogy B másik hálózaton van. A saját táblája az átjáróhoz irányítja. Ha kell, ARP-val feloldja a 192.168.1.1 címet. Az első keret cél-MAC-címe az átjáróé, az IP-csomag célja már B.
2. A router feldolgozza a beérkezett keretet. A 192.168.2.20 címhez megtalálja a közvetlenül csatlakozó 192.168.2.0/24 hálózatot. Továbbításkor csökkenti a TTL-t, és frissíti az IPv4-fejléc ellenőrző összegét. Ha a TTL elfogyna, eldobná a csomagot, és rendszerint ICMP Time Exceeded üzenetet küldene.
3. A kimeneti hálózaton szükség esetén ARP-val megkeresi B MAC-címét. Az új Ethernet-keret forrása a router kimeneti interfészének MAC-címe, célja B MAC-címe. A csomagban továbbra is A és B IP-címe szerepel.

**Miért működik ez RIP vagy OSPF nélkül is?** A router mindkét célhálózatot közvetlenül eléri. Az oda-vissza kommunikációhoz B-nek is ismernie kell a visszautat, például a 192.168.2.1 átjárón keresztül.

## 3. Hogyan kerül egy útvonal a táblába?

| Megoldás | Működés | Mikor célszerű? |
|---|---|---|
| Közvetlenül csatlakozó | A működő, IP-címmel és maszkkal beállított interfész hálózatát az útválasztó közvetlenül elérhetőként ismeri. | A routerre kötött helyi hálózatoknál. |
| Statikus | Az üzemeltető megadja a célprefixet és a következő ugrást vagy kimenetet. Kiszámítható, kevés protokollforgalommal jár. Egy távoli hiba felismeréséhez külön felügyelet kellhet. | Egyetlen kijáratú telephelynél, stabil útvonalnál vagy tartalék útként. |
| Dinamikus | A routerek protokollüzenetekkel megosztják az elérhetőségi vagy topológiai információkat. Változáskor újraszámolhatják az utakat. Ez memóriát, feldolgozást és hálózati forgalmat igényel. | Több útvonalat kínáló, változó hálózatokban. |

Az **alapértelmezett útvonal** IPv4-ben 0.0.0.0/0. Nulla kezdőbit egyezését követeli meg, ezért minden címre illeszkedik, és csak konkrétabb találat hiányában nyer. Beállítható statikusan, illetve dinamikusan is hirdethető. Ha semmilyen illeszkedő út nincs, a router eldobja a csomagot, és adott esetben ICMP elérhetetlenségi üzenetet küld.

## 4. Dinamikus útválasztási megoldások

Az **autonóm rendszer (AS)** egységes útválasztási politika szerint működő hálózatok együttese. A belső útválasztó protokollok (IGP) egy AS-en belül működnek. Az autonóm rendszerek közötti útvonalcserét az interneten a BGP végzi. A protokollokat az alapján is megkülönböztetjük, hogy a router mit tud meg a szomszédaitól, és ebből hogyan dönt.

### Távolságvektor – RIP

A router a szomszédaitól megtudja, hogy azok milyen költséggel érik el az egyes hálózatokat. Egy szomszédon át vezető út költségéhez hozzáadja a szomszéd elérésének költségét, majd a legkisebb összeget választja. Ez a Bellman–Ford-elv. Ha két szomszéd 2, illetve 4 ugrást hirdet, és hozzájuk egy-egy ugrás az út, akkor 3 és 5 közül a 3-at választjuk.

A RIP metrikája az ugrásszám. **A legnagyobb elérhető távolság 15, a 16 már elérhetetlent jelent.** A RIPv1 nem továbbítja a maszkot. A RIPv2 a maszkot is hirdeti, így változó hosszúságú prefixeket is kezel. Hátrány, hogy hiba után a szomszédok átmenetileg egymás elavult információira támaszkodhatnak. Például a split horizon szabály szerint a router az adott interfészen tanult útvonalat ugyanarra az interfészre nem hirdeti vissza elérhetőként.

### Kapcsolatállapot – OSPF

A router felderíti a szomszédait, és a saját kapcsolatainak állapotáról, költségéről küld leírásokat. Ezeket a routerek az adott területen elterjesztik. Az így felépített topológiai adatbázisból minden router saját magát gyökérnek tekintve számít legrövidebbút-fát a Dijkstra-algoritmussal. A kiválasztott út a kapcsolati költségek összegét minimalizálja.

Ha a közvetlen kapcsolat költsége 20, a két köztes szakaszé 5 és 5, az OSPF a 10 összköltségű kerülőt választja. Ugyanebben a helyzetben az ugrásszámot figyelő RIP a rövidebb ugrásszámú utat részesítheti előnyben. Nagy OSPF-hálózatban a területekre bontás korlátozza a részletes topológiai információ terjedését. Az IS-IS szintén kapcsolatállapot-alapú protokoll.

### EIGRP és BGP

Az **EIGRP** fejlett távolságvektor-alapú belső protokoll. A DUAL algoritmussal választ hurokmentes utakat. Alapbeállításban a metrikájában az út legkisebb sávszélessége és az összesített késleltetés is szerepet kap.

A **BGP** útvonalvektor-alapú. A meghirdetett prefix mellett útvonaljellemzőket is küld, köztük az érintett autonóm rendszerek sorozatát (AS_PATH). A saját AS számának felismerése segít a hurkok megelőzésében. A választást az üzemeltető szabályai is befolyásolják. Egy hálózat például előnyben részesítheti egyik szolgáltatóját akkor is, ha rajta keresztül több AS-t érint az út.

**Konvergencia** során egy változás után az érintett routerek frissítik információikat, amíg ismét egymással összhangban lévő, stabil útvonalakat használnak. Az egyes routerek más helyen vannak, ezért a tábláik tartalma eltérhet. Az átmenetben rövid kiesés vagy továbbítási hurok is felléphet.

## 5. Útvonalválasztási példa – melyik szám mikor számít?

**A tábla felépítésekor** egy protokoll a saját metrikájával hasonlítja össze az adott prefixhez vezető utakat. Azonos prefixhez több forrás is kínálhat útvonalat. Cisco-eszközökön a források közötti preferenciát az adminisztratív távolság (AD) fejezi ki. Alapesetben például a statikus úté 1, az OSPF-é 110, a RIP-é 120. Ezek beállítható, gyártófüggő értékek. Az OSPF 110-es AD-je és a RIP 3 ugrásos metrikája különböző kérdésre válaszol.

**Továbbításkor** a már kiválasztott útvonalak közül a célcímre illeszkedő leghosszabb prefixet keressük. Tegyük fel, hogy az alábbi bejegyzések mind aktívak.

| Célprefix | Következő ugrás | Forrás |
|---|---|---|
| 0.0.0.0/0 | R1 | statikus |
| 10.0.0.0/8 | R2 | statikus |
| 10.20.0.0/16 | R3 | OSPF |
| 10.20.30.0/24 | R4 | RIP |

A **10.20.30.42** cím mind a négyre illeszkedik. A /24 rögzíti a legtöbb kezdőbitet, ezért R4 következik. A **10.20.31.42** már eltér a harmadik oktettben, így R3 a következő ugrás. Ha a /24 kiesik, az első címhez is a /16 lesz a legpontosabb találat. Ha viszont ugyanahhoz a /24-hez OSPF és RIP is ajánl utat, a fenti alapértékekkel az OSPF útja kerülne előnybe a tábla összeállításánál.

## Szóbeli próba

1. Rajzold fel a bemenetet, a kapcsolómezőt és a kimenetet. Hol jelenik meg a vezérlőprocesszor munkájának eredménye?
2. Mutasd be A és B példáján, hogyan változnak a MAC-címek és a TTL, és melyik eszköz indítja a második ARP-kérést.
3. Magyarázd el, miért lehet egy alapértelmezett útvonal statikus vagy dinamikus is.
4. Hasonlítsd össze, mit hirdet a RIP, az OSPF és a BGP. Mondj olyan esetet, amikor két protokoll eltérő utat választana.
5. Takard le a táblázat alatti megoldást. Merre menne a 10.99.1.2 és a 192.0.2.8 címre küldött csomag? Az első R2, a második R1 felé.

## Források

- [Hivatalos NETCOMP-tételsor](../../README.md#netcomp) · Kapott Word – felépítés és protokollok (helyi forrás) · Kapott PDF – 1–4. oldal (helyi forrás)
- A RIP metrikája, a 16 jelentése és a maszk hirdetése. [RFC 2453 – RIP Version 2](https://www.rfc-editor.org/rfc/rfc2453.html)
