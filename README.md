# Mérnök informatikus BSc – záróvizsga-kidolgozások

Saját, magyar nyelvű tanulási jegyzetek a 2022-es záróvizsga-tételsorokhoz.
A gyűjtemény jelenleg 25 kidolgozást tartalmaz a 35 tételhez.

A jegyzetek Markdown-formátumúak. A matematikai képleteket a GitHub matematikai megjelenítője jeleníti meg.
A forrásmegjelölések között helyi tananyagok is szerepelnek. Ezek neve hivatkozási adatként szolgál, a fájlokat a repository nem tartalmazza.

## Tartalom

- [NETCOMP – Hálózati és számítógépes ismeretek](#netcomp)
- [SPECALK – Alkalmazásfejlesztő specializáció](#specalk)
- [SYSTEM – Műszaki rendszerek információtechnológiája](#system)

## Mappaszerkezet

Minden kategórián belül önálló, kétjegyű sorszámmal jelölt mappa tartozik az egyes tételekhez, például a NETCOMP/NETCOMP-08 vagy a SYSTEM/SYSTEM-04.
Az elkészült jegyzetek közvetlenül a tételmappában találhatók. A további tételek README-fájlja a követelményt és a kidolgozás állapotát tartalmazza.

## Tételsorok

A követelmények az egyetemi, 2022-es hivatalos tételsorok szövegét követik. Az alábbi felsorolás az összes fő- és részkérdést tartalmazza.

<a id="netcomp"></a>

## NETCOMP – Hálózati és számítógépes ismeretek

### NETCOMP-2022-1

[Kidolgozás](NETCOMP/NETCOMP-01/NETCOMP-2022-1_Halozatok_Internet_OSI_TCPIP.md)

Ismertesse a számítógép hálózatok célját és felosztását kiterjedés valamint topológia szerint. Mutassa be az Internet felépítését. Ismertesse az ISO-OSI rétegmodellt valamint az Internet alapját képező ötrétegű TCP/IP modellt.


### NETCOMP-2022-2

[Kidolgozás](NETCOMP/NETCOMP-02/NETCOMP-2022-2_Passziv_es_aktiv_halozati_elemek.md)

Mutassa be a számítógép hálózatokban használt passzív és aktív építőelemeket.


### NETCOMP-2022-3

[Kidolgozás](NETCOMP/NETCOMP-03/NETCOMP-2022-3_ARP_ICMP_DHCP_hosztok_kommunikacioja.md)

Ismertesse az ARP, ICMP, DHCP protokollok működését, valamint mutassa be két hoszt kommunikációjának folyamatát azonos alhálózat és különböző alhálózat esetében.


### NETCOMP-2022-4

[Kidolgozás](NETCOMP/NETCOMP-04/NETCOMP-2022-4_IPv4_cimzes_es_alhalozatok.md)

Ismertesse az IPv4 protokollt és az IPv4 címzési rendszert. Mutassa be az IPv4 alhálózatok kialakításának elvét.


### NETCOMP-2022-5

[Kidolgozás](NETCOMP/NETCOMP-05/NETCOMP-2022-5_Routerek_es_forgalomiranyitas.md)

Ismertesse a routerek felépítését és feladatát, részletezze a különböző forgalomirányítási megoldásokat.


### NETCOMP-2022-6

[Kidolgozás](NETCOMP/NETCOMP-06/NETCOMP-2022-6_IO_DMA_lemezutemezes_RAID.md)

Ismertesse az Input/Output lehetséges módszereit az operációs rendszerekben és részletesen mutassa be a DMA működését. Ismertesse a merev lemezekről való olvasás problémáit, a fej pozicionálási stratégiáit. Ismertesse a RAID technikákat és hasonlítsa össze őket.


### NETCOMP-2022-7

[Kidolgozás](NETCOMP/NETCOMP-07/NETCOMP-2022-7_Memoriakezeles_lapozas_szegmentalas.md)

Ismertesse a statikus és dinamikus memóriafoglalási stratégiákat röviden. Ismertesse a lapozásos virtuális memóriakezelési stratégiákat, eljárásokat, problémákat és megoldásokat. Ismertesse a szegmentálásos virtuális memóriakezelést. Hasonlítsa őket össze.


### NETCOMP-2022-8

[Kidolgozás](NETCOMP/NETCOMP-08/NETCOMP-2022-8_Multiprogramozas_es_utemezes.md)

Ismertesse a multi-programozás lényegét, processzusok állapotait és modelljeit, illetve hasonlítsa össze a processzusokat és szálakat. Ismertesse az operációs rendszer által használható ütemezési módszereket. Tekintse át és hasonlítsa össze őket.


### NETCOMP-2022-9

[Kidolgozás](NETCOMP/NETCOMP-09/NETCOMP-2022-9_Holtpont.md)

Ismertesse mi az a holtpont, milyen feltételei vannak a kialakulásának, milyen problémákat eredményez. Ismertesse a probléma megoldásának különböző megoldásait!


### NETCOMP-2022-10

[Kidolgozás](NETCOMP/NETCOMP-10/NETCOMP-2022-10_Processzusok_kommunikacioja_kolcsonos_kizaras.md)

Ismertesse a processzusok kommunikációjára használható módszereket. Ismertesse a problémákat, pl. kölcsönös kizárás és megoldásokat.


### NETCOMP-2022-11

[Kidolgozás](NETCOMP/NETCOMP-11/NETCOMP-2022-11_Teljesitmenynoveles_parhuzamositas_elagazasjovendoles.md)

Ismertesse a teljesítménynövelés lehetőségeit, az egyes lehetőségek korlátait, a mai tervezési elvekben megjelenő teljesítménynövelési módszereket (ciklusszám növelés, ciklushossz csökkentés, párhuzamosítás). Ismertesse az utasításszintű és processzorszintű párhuzamosítás jellemzőit. Ismertesse az elágazás jövendölés jelentőségét, a lehetséges stratégiákat.


### NETCOMP-2022-12

[Kidolgozás](NETCOMP/NETCOMP-12/NETCOMP-2022-12_Forditas_ertelmezes_mikroarchitektura.md)

Ismertesse a fordítás és értelmezés menetét, különbségeit, a nyelvi szintek jelentőségét. Hogy jelenik meg az értelmezés a CPU-ban? Ismertesse a számítógép architektúra absztrakt szintjeit, a szintek feladatát. Ismertesse a mikroarchitektúra szint feladatait. Mi az adatút, mi irányítja a működését? Mik a mikroutasítások? Mely regisztereken keresztül kommunikál a memóriával az adatút?


### NETCOMP-2022-13

[Kidolgozás](NETCOMP/NETCOMP-13/NETCOMP-2022-13_Memoriatipusok_SRAM_DRAM_gyorsitotar.md)

Ismertesse a különböző memóriatípusok jellemzőit, az SRAM-ok és DRAM-ok működési elvét, tipikus felhasználásukat. Milyen elven működnek a gyorsítótárak?


### NETCOMP-2022-14

[Kidolgozás](NETCOMP/NETCOMP-14/NETCOMP-2022-14_Sinek_ISA_PCI_PCIe_USB.md)

Ismertesse a sínek feladatát, (ISA, eISA, PCI, PCIe, USB); szinkron és aszinkron sínek jellemzői; sínütemezések típusai.


### NETCOMP-2022-15

[Kidolgozás](NETCOMP/NETCOMP-15/NETCOMP-2022-15_Tranzisztorok_logikai_kapuk_Boole_algebra.md)

A tranzisztorok mely tulajdonsága teszi őket alkalmassá arra, hogy a számítógépek elemi komponensei lehessenek? Mik az elemi kapuk, mi a Boole-algebra? Mi az áramköri ekvivalencia?


<a id="specalk"></a>

## SPECALK – Alkalmazásfejlesztő specializáció

### SPECALK-2022-1

[Kidolgozás](SPECALK/SPECALK-01/SPECALK-2022-1_Relacios_adatbazis_tervezese.md)

Relációs adatbázis tervezés módszerei.

- Melyek a relációs adatmodellek fő jellemzői, komponensei? Milyen szabályok alkalmazásával képezhetünk le szemantikai modellt relációs modellbe?
- Definiálja a funkcionális függőséget! Ismertesse az Armstrong axiómákat! Kulcs, szuperkulcs fogalma. Milyen normálformákat ismer? Normalizálás lépései.
- primary key, foreign key, unique key, index fogalma
- index kezelés, bfa felépítése

### SPECALK-2022-2

[Kidolgozás](SPECALK/SPECALK-02/SPECALK-2022-2_Tranzakciok_es_SQL.md)

Ismertesse a relációs adatbáziskezelés módszereit tranzakciókezeléssel és a SQL utasításokkal!

- Mi a tranzakció, mi a jelentősége? Mik az ACID elvek? Milyen utasításokkal jelezhetjük a tranzakció kezdetét és végét? Mi a konkurens működés lényege, milyen zárakat (lock) alkalmazhatunk a konkurens végrehajtásból fakadó problémák kiküszöbölésére? Milyen izolációs szinteket definiálhatunk?
- Mutassa be az SQL nyelvet! Ismertesse a DDL és DML utasításokat!. A felsoroltaknak mi a lényege, milyen műveletet végzünk velük? Ismertesse a DDL és DML közti különbséget tranzakciókezelés szempontjából.
- Milyen adattípusok használatát támogatják az adatbáziskezelő rendszerek és az SQL nyelv? SQL programozás: tárolt eljárások (Stored Procedures), felhasználói függvények (User Defined Functions), triggerek jelentősége, használata.

### SPECALK-2022-3

[Kidolgozás](SPECALK/SPECALK-03/SPECALK-2022-3_Verziokezeles_Git_Flow_es_teszteles.md)

Ismertesse a verziókezelők fajtáit, nevezzen meg verziókezelő programokat!

- Fejtse ki a különbséget az elosztott és a központi verziókezelés között.
- Gyakorlati példákkal mutassa be az alábbi fogalmak lényegét: branch, tag, commit, merge, rebase, fetch. Mutassa be a Git Flow folyamatát.
- Mutassa be a tesztelés lehetőségeit és life-cycle folyamatok kezelését a forrás-kódra vonatkozóan.

### SPECALK-2022-4

[Kidolgozás](SPECALK/SPECALK-04/SPECALK-2022-4_Reteges_alkalmazasfejlesztes.md)

Ismertesse a réteges alkalmazás fejlesztés lényegét, sorolja fel annak előnyét, milyen rétegeket tud megkülönböztetni, melyiknek mi a feladata?

- Prezentálja egy példa alkalmazás felépítését

### SPECALK-2022-5

[Kidolgozás](SPECALK/SPECALK-05/SPECALK-2022-5_Webszolgaltatasok_SOA_REST_es_RPC.md)

Ismertesse a webszolgáltatások típusait, melyiknek mi a formátuma, lényege, eszköze.

- Milyen publikus web szolgáltatásokat ismer?
- Mutassa be a SOA és annak elveinek lényegét
- Mi a különbség a REST és az RPC között?

### SPECALK-2022-6

[Kidolgozás](SPECALK/SPECALK-06/SPECALK-2022-6_Objektumorientalt_programozas.md)

Ismertesse az objektumorientált programozás fogalmát, elveit, eszközeit:

- Osztály, objektum, interfész
- Osztályok, objektumok közötti kapcsolatok típusai
- SOLID elvek és megvalósításuk eszközei

### SPECALK-2022-7

[Előkészített tételmappa](SPECALK/SPECALK-07/README.md)

Ismertesse a szerver oldali alkalmazások működését és felépítését! (Választhat az Enterprise Java, Spring, NodeJS vagy ASP.NET technológiák közül.)

- Ismertesse a szálkezelést, a kritikus pontjait és azok megoldási lehetőségét, Reflection és Annotation lényegét!
- Ismertesse a fentiek felhasználási területeit.
- Milyen keretrendszerek milyen módon épülnek a fenti apparátusokra.

### SPECALK-2022-8

[Előkészített tételmappa](SPECALK/SPECALK-08/README.md)

Ismertesse a nagy szoftverrendszerek fejlesztési modelljeit! (Vízesés, evolúciós, iteratív, spirál modell, RUP)

- Mi jellemzi az agilis módszertanokat? Milyen alapelveket vallanak az agilis módszerek? Mi a Scrum lényege?

### SPECALK-2022-9

[Előkészített tételmappa](SPECALK/SPECALK-09/README.md)

Ismertesse a keretrendszerek használatához kapcsolódó tervezési és implementációs fogalmakat.

- Ismertesse a Dependency Injection programtervezési mintát, milyen scope-okat ismer?
- Mi az az IOC container, mi a működési elve?
- Mutassa be a Spring keretrendszert! Milyen modulokat ismer?

### SPECALK-2022-10

[Előkészített tételmappa](SPECALK/SPECALK-10/README.md)

Ismertesse a jogosultságkezelési biztonsági elveket rétegenként szoftverfejlesztés kapcsán!

- Ismertesse a SQL injection lényegét, milyen módszereket ismer ennek elkerülésére?
- Ismertesse a hálózati adatbiztonság kihívásait és megoldásukat az alkalmazás fejlesztés viszonylatában. Mutassa be az AES, RSA, DH algoritmusok felhasználását, példákon keresztül, pl. webes szolgáltatáshoz tanúsítvány kérés, jelszó titkosítás, stb.
- Mutassa be egy választott szerver oldali rendszerrel a jogosultság kezelést.

<a id="system"></a>

## SYSTEM – Műszaki rendszerek információtechnológiája

### SYSTEM-2022-1

[Kidolgozás](SYSTEM/SYSTEM-01/SYSTEM-2022-1_Rendszerek_jelek_vezerles_es_szabalyozas.md)

Rendszerek jellemzése, leírási módjaik. Jelek osztályozása. Vezérlés és szabályozás. A szabályozási kör felépítése. A szabályozással szemben támasztott követelmények.


### SYSTEM-2022-2

[Kidolgozás](SYSTEM/SYSTEM-02/SYSTEM-2022-2_Linearis_rendszermodellek.md)

Lineáris rendszermodellek: bemenet/kimenet modellek és tulajdonságaik. Vizsgáló jelek és tulajdonságaik. Nevezetes válaszfüggvények. Az átviteli függvény. Rendszervizsgálat idő- és operátortartományban.


### SYSTEM-2022-3

[Kidolgozás](SYSTEM/SYSTEM-03/SYSTEM-2022-3_Fourier_sor_Fourier_integral_es_Laplace.md)

Fourier-sor, Fourier-integrál, a spektrum fogalma. A Fourier- és Laplace-transzformáció alkalmazhatósága, azonosságai. Inverz-transzformációk.


### SYSTEM-2022-4

[Kidolgozás](SYSTEM/SYSTEM-04/SYSTEM-2022-4_Tipikus_dinamikus_tagok.md)

Tipikus dinamikus tagok leírása idő- és operátortartományban (Nullad-, első- és másodrendű tag, tiszta integráló és egytárolós integráló tag, tiszta deriváló és közelítő deriváló tag). Jellemzésük, jellemző paramétereik hatásának bemutatása az átmeneti, illetve a súlyfüggvény segítségével.


### SYSTEM-2022-5

[Előkészített tételmappa](SYSTEM/SYSTEM-05/README.md)

Rendszervizsgálat frekvenciatartományban. Frekvenciafüggvény (átviteli karakterisztika) származtatása és ábrázolási módjai. A Nyquist- és Bode-diagram sajátosságai. Tipikus dinamikus tagok (Nullad-, első- és másodrendű tag, tiszta integráló és egytárolós integráló tag, tiszta deriváló és közelítő deriváló tag) frekvenciafüggvényei.


### SYSTEM-2022-6

[Előkészített tételmappa](SYSTEM/SYSTEM-06/README.md)

Rendszerek stabilitásvizsgálata: általános stabilitási definíciók és kritériumok. Szabályozási körök stabilitásvizsgálata Nyquist- és Bode-diagramokkal. Erősítési- és fázistartalék.


### SYSTEM-2022-7

[Előkészített tételmappa](SYSTEM/SYSTEM-07/README.md)

Folytonos idejű rendszerek szabályozása: az egyhurkos szabályozási kör elemei, eredő átviteli függvényeinek meghatározása. Szabályozások típusszám szerinti csoportosítása. Az arányos, integráló és deriváló tag szerepe a szabályozóban.


### SYSTEM-2022-8

[Előkészített tételmappa](SYSTEM/SYSTEM-08/README.md)

P-, PI-, PD- és PID-szabályozók jellemzése idő- és frekvenciatartományban (differenciálegyenlet, átmeneti függvény, átviteli karakterisztika). A PID-szabályozó jellemző paraméterei, hatásuk a szabályozás minőségi jellemzőire, a paraméterbeállítás módszerei.


### SYSTEM-2022-9

[Előkészített tételmappa](SYSTEM/SYSTEM-09/README.md)

Diszkrét idejű rendszerek: a mintavételezés típusai, fizikai és matematikai mintavételezés fogalma, a Shannon-tétel értelmezése idő- és frekvenciatartományban. Az impulzusátviteli függvény fogalma, a z- és inverz z-transzformáció.


### SYSTEM-2022-10

[Előkészített tételmappa](SYSTEM/SYSTEM-10/README.md)

Digitális szabályozások: a digitális PID-algoritmus származtatása. A folytonos és diszkrét idejű PID-algoritmus összehasonlítása. A pozíció- és sebességalgoritmus jellemzői. A diszkrét idejű szabályozót tartalmazó szabályozási kör hatásvázlata, a tartószerv fogalma, működésének értelmezése.

