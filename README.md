# Mérnök informatikus BSc – záróvizsga-kidolgozások

Saját, magyar nyelvű tanulási jegyzetek a 2022-es záróvizsga-tételsorokhoz.
A gyűjtemény mind a 35 tételhez tartalmaz kidolgozást.

A jegyzetek Markdown-formátumúak. A matematikai képleteket a GitHub matematikai megjelenítője jeleníti meg.
A forrásmegjelölések között helyi tananyagok is szerepelnek. Ezek neve hivatkozási adatként szolgál, a fájlokat a repository nem tartalmazza.

## Tartalom

- [NETCOMP – Hálózati és számítógépes ismeretek](#netcomp)
- [SPECALK – Alkalmazásfejlesztő specializáció](#specalk)
- [SYSTEM – Műszaki rendszerek információtechnológiája](#system)

## Mappaszerkezet

Minden kategórián belül önálló, kétjegyű sorszámmal jelölt mappa tartozik az egyes tételekhez, például a NETCOMP/NETCOMP-08 vagy a SYSTEM/SYSTEM-04.
A jegyzetek közvetlenül a tételmappákban találhatók. A szakmai ellenőrzés állapota a [tételenkénti nyilvántartásban](REVIEW-STATUS.md) követhető.

## Tételsorok

A követelmények az egyetemi, 2022-es hivatalos tételsorok szövegét követik. Az alábbi táblázatok az összes fő- és részkérdést tartalmazzák, a részkérdéseket felsorolásjellel.

<a id="netcomp"></a>

## NETCOMP – Hálózati és számítógépes ismeretek

| Tételszám | Tétel szövege | Kidolgozás |
|:---:|---|---|
| 1. | Ismertesse a számítógép hálózatok célját és felosztását kiterjedés valamint topológia szerint. Mutassa be az Internet felépítését. Ismertesse az ISO-OSI rétegmodellt valamint az Internet alapját képező ötrétegű TCP/IP modellt. | [Kidolgozás](NETCOMP/NETCOMP-01/NETCOMP-2022-1_Halozatok_Internet_OSI_TCPIP.md) |
| 2. | Mutassa be a számítógép hálózatokban használt passzív és aktív építőelemeket. | [Kidolgozás](NETCOMP/NETCOMP-02/NETCOMP-2022-2_Passziv_es_aktiv_halozati_elemek.md) |
| 3. | Ismertesse az ARP, ICMP, DHCP protokollok működését, valamint mutassa be két hoszt kommunikációjának folyamatát azonos alhálózat és különböző alhálózat esetében. | [Kidolgozás](NETCOMP/NETCOMP-03/NETCOMP-2022-3_ARP_ICMP_DHCP_hosztok_kommunikacioja.md) |
| 4. | Ismertesse az IPv4 protokollt és az IPv4 címzési rendszert. Mutassa be az IPv4 alhálózatok kialakításának elvét. | [Kidolgozás](NETCOMP/NETCOMP-04/NETCOMP-2022-4_IPv4_cimzes_es_alhalozatok.md) |
| 5. | Ismertesse a routerek felépítését és feladatát, részletezze a különböző forgalomirányítási megoldásokat. | [Kidolgozás](NETCOMP/NETCOMP-05/NETCOMP-2022-5_Routerek_es_forgalomiranyitas.md) |
| 6. | Ismertesse az Input/Output lehetséges módszereit az operációs rendszerekben és részletesen mutassa be a DMA működését. Ismertesse a merev lemezekről való olvasás problémáit, a fej pozicionálási stratégiáit. Ismertesse a RAID technikákat és hasonlítsa össze őket. | [Kidolgozás](NETCOMP/NETCOMP-06/NETCOMP-2022-6_IO_DMA_lemezutemezes_RAID.md) |
| 7. | Ismertesse a statikus és dinamikus memóriafoglalási stratégiákat röviden. Ismertesse a lapozásos virtuális memóriakezelési stratégiákat, eljárásokat, problémákat és megoldásokat. Ismertesse a szegmentálásos virtuális memóriakezelést. Hasonlítsa őket össze. | [Kidolgozás](NETCOMP/NETCOMP-07/NETCOMP-2022-7_Memoriakezeles_lapozas_szegmentalas.md) |
| 8. | Ismertesse a multi-programozás lényegét, processzusok állapotait és modelljeit, illetve hasonlítsa össze a processzusokat és szálakat. Ismertesse az operációs rendszer által használható ütemezési módszereket. Tekintse át és hasonlítsa össze őket. | [Kidolgozás](NETCOMP/NETCOMP-08/NETCOMP-2022-8_Multiprogramozas_es_utemezes.md) |
| 9. | Ismertesse mi az a holtpont, milyen feltételei vannak a kialakulásának, milyen problémákat eredményez. Ismertesse a probléma megoldásának különböző megoldásait! | [Kidolgozás](NETCOMP/NETCOMP-09/NETCOMP-2022-9_Holtpont.md) |
| 10. | Ismertesse a processzusok kommunikációjára használható módszereket. Ismertesse a problémákat, pl. kölcsönös kizárás és megoldásokat. | [Kidolgozás](NETCOMP/NETCOMP-10/NETCOMP-2022-10_Processzusok_kommunikacioja_kolcsonos_kizaras.md) |
| 11. | Ismertesse a teljesítménynövelés lehetőségeit, az egyes lehetőségek korlátait, a mai tervezési elvekben megjelenő teljesítménynövelési módszereket (ciklusszám növelés, ciklushossz csökkentés, párhuzamosítás). Ismertesse az utasításszintű és processzorszintű párhuzamosítás jellemzőit. Ismertesse az elágazás jövendölés jelentőségét, a lehetséges stratégiákat. | [Kidolgozás](NETCOMP/NETCOMP-11/NETCOMP-2022-11_Teljesitmenynoveles_parhuzamositas_elagazasjovendoles.md) |
| 12. | Ismertesse a fordítás és értelmezés menetét, különbségeit, a nyelvi szintek jelentőségét. Hogy jelenik meg az értelmezés a CPU-ban? Ismertesse a számítógép architektúra absztrakt szintjeit, a szintek feladatát. Ismertesse a mikroarchitektúra szint feladatait. Mi az adatút, mi irányítja a működését? Mik a mikroutasítások? Mely regisztereken keresztül kommunikál a memóriával az adatút? | [Kidolgozás](NETCOMP/NETCOMP-12/NETCOMP-2022-12_Forditas_ertelmezes_mikroarchitektura.md) |
| 13. | Ismertesse a különböző memóriatípusok jellemzőit, az SRAM-ok és DRAM-ok működési elvét, tipikus felhasználásukat. Milyen elven működnek a gyorsítótárak? | [Kidolgozás](NETCOMP/NETCOMP-13/NETCOMP-2022-13_Memoriatipusok_SRAM_DRAM_gyorsitotar.md) |
| 14. | Ismertesse a sínek feladatát, (ISA, eISA, PCI, PCIe, USB); szinkron és aszinkron sínek jellemzői; sínütemezések típusai. | [Kidolgozás](NETCOMP/NETCOMP-14/NETCOMP-2022-14_Sinek_ISA_PCI_PCIe_USB.md) |
| 15. | A tranzisztorok mely tulajdonsága teszi őket alkalmassá arra, hogy a számítógépek elemi komponensei lehessenek? Mik az elemi kapuk, mi a Boole-algebra? Mi az áramköri ekvivalencia? | [Kidolgozás](NETCOMP/NETCOMP-15/NETCOMP-2022-15_Tranzisztorok_logikai_kapuk_Boole_algebra.md) |

<a id="specalk"></a>

## SPECALK – Alkalmazásfejlesztő specializáció

| Tételszám | Tétel szövege | Kidolgozás |
|:---:|---|---|
| 1. | Relációs adatbázis tervezés módszerei.<br>• Melyek a relációs adatmodellek fő jellemzői, komponensei? Milyen szabályok alkalmazásával képezhetünk le szemantikai modellt relációs modellbe?<br>• Definiálja a funkcionális függőséget! Ismertesse az Armstrong axiómákat! Kulcs, szuperkulcs fogalma. Milyen normálformákat ismer? Normalizálás lépései.<br>• primary key, foreign key, unique key, index fogalma<br>• index kezelés, bfa felépítése | [Kidolgozás](SPECALK/SPECALK-01/SPECALK-2022-1_Relacios_adatbazis_tervezese.md) |
| 2. | Ismertesse a relációs adatbáziskezelés módszereit tranzakciókezeléssel és a SQL utasításokkal!<br>• Mi a tranzakció, mi a jelentősége? Mik az ACID elvek? Milyen utasításokkal jelezhetjük a tranzakció kezdetét és végét? Mi a konkurens működés lényege, milyen zárakat (lock) alkalmazhatunk a konkurens végrehajtásból fakadó problémák kiküszöbölésére? Milyen izolációs szinteket definiálhatunk?<br>• Mutassa be az SQL nyelvet! Ismertesse a DDL és DML utasításokat!. A felsoroltaknak mi a lényege, milyen műveletet végzünk velük? Ismertesse a DDL és DML közti különbséget tranzakciókezelés szempontjából.<br>• Milyen adattípusok használatát támogatják az adatbáziskezelő rendszerek és az SQL nyelv? SQL programozás: tárolt eljárások (Stored Procedures), felhasználói függvények (User Defined Functions), triggerek jelentősége, használata. | [Kidolgozás](SPECALK/SPECALK-02/SPECALK-2022-2_Tranzakciok_es_SQL.md) |
| 3. | Ismertesse a verziókezelők fajtáit, nevezzen meg verziókezelő programokat!<br>• Fejtse ki a különbséget az elosztott és a központi verziókezelés között.<br>• Gyakorlati példákkal mutassa be az alábbi fogalmak lényegét: branch, tag, commit, merge, rebase, fetch. Mutassa be a Git Flow folyamatát.<br>• Mutassa be a tesztelés lehetőségeit és life-cycle folyamatok kezelését a forrás-kódra vonatkozóan. | [Kidolgozás](SPECALK/SPECALK-03/SPECALK-2022-3_Verziokezeles_Git_Flow_es_teszteles.md) |
| 4. | Ismertesse a réteges alkalmazás fejlesztés lényegét, sorolja fel annak előnyét, milyen rétegeket tud megkülönböztetni, melyiknek mi a feladata?<br>• Prezentálja egy példa alkalmazás felépítését | [Kidolgozás](SPECALK/SPECALK-04/SPECALK-2022-4_Reteges_alkalmazasfejlesztes.md) |
| 5. | Ismertesse a webszolgáltatások típusait, melyiknek mi a formátuma, lényege, eszköze.<br>• Milyen publikus web szolgáltatásokat ismer?<br>• Mutassa be a SOA és annak elveinek lényegét<br>• Mi a különbség a REST és az RPC között? | [Kidolgozás](SPECALK/SPECALK-05/SPECALK-2022-5_Webszolgaltatasok_SOA_REST_es_RPC.md) |
| 6. | Ismertesse az objektumorientált programozás fogalmát, elveit, eszközeit:<br>• Osztály, objektum, interfész<br>• Osztályok, objektumok közötti kapcsolatok típusai<br>• SOLID elvek és megvalósításuk eszközei | [Kidolgozás](SPECALK/SPECALK-06/SPECALK-2022-6_Objektumorientalt_programozas.md) |
| 7. | Ismertesse a szerver oldali alkalmazások működését és felépítését! (Választhat az Enterprise Java, Spring, NodeJS vagy ASP.NET technológiák közül.)<br>• Ismertesse a szálkezelést, a kritikus pontjait és azok megoldási lehetőségét, Reflection és Annotation lényegét!<br>• Ismertesse a fentiek felhasználási területeit.<br>• Milyen keretrendszerek milyen módon épülnek a fenti apparátusokra. | [Kidolgozás](SPECALK/SPECALK-07/SPECALK-2022-7_Szerveroldali_alkalmazasok_szalkezeles_reflection_annotation.md) |
| 8. | Ismertesse a nagy szoftverrendszerek fejlesztési modelljeit! (Vízesés, evolúciós, iteratív, spirál modell, RUP)<br>• Mi jellemzi az agilis módszertanokat? Milyen alapelveket vallanak az agilis módszerek? Mi a Scrum lényege? | [Kidolgozás](SPECALK/SPECALK-08/SPECALK-2022-8_Fejlesztesi_modellek_agilis_Scrum.md) |
| 9. | Ismertesse a keretrendszerek használatához kapcsolódó tervezési és implementációs fogalmakat.<br>• Ismertesse a Dependency Injection programtervezési mintát, milyen scope-okat ismer?<br>• Mi az az IOC container, mi a működési elve?<br>• Mutassa be a Spring keretrendszert! Milyen modulokat ismer? | [Kidolgozás](SPECALK/SPECALK-09/SPECALK-2022-9_Keretrendszerek_DI_IoC_Spring.md) |
| 10. | Ismertesse a jogosultságkezelési biztonsági elveket rétegenként szoftverfejlesztés kapcsán!<br>• Ismertesse a SQL injection lényegét, milyen módszereket ismer ennek elkerülésére?<br>• Ismertesse a hálózati adatbiztonság kihívásait és megoldásukat az alkalmazás fejlesztés viszonylatában. Mutassa be az AES, RSA, DH algoritmusok felhasználását, példákon keresztül, pl. webes szolgáltatáshoz tanúsítvány kérés, jelszó titkosítás, stb.<br>• Mutassa be egy választott szerver oldali rendszerrel a jogosultság kezelést. | [Kidolgozás](SPECALK/SPECALK-10/SPECALK-2022-10_Jogosultsagkezeles_SQL_injection_kriptografia.md) |

<a id="system"></a>

## SYSTEM – Műszaki rendszerek információtechnológiája

| Tételszám | Tétel szövege | Kidolgozás |
|:---:|---|---|
| 1. | Rendszerek jellemzése, leírási módjaik. Jelek osztályozása. Vezérlés és szabályozás. A szabályozási kör felépítése. A szabályozással szemben támasztott követelmények. | [Kidolgozás](SYSTEM/SYSTEM-01/SYSTEM-2022-1_Rendszerek_jelek_vezerles_es_szabalyozas.md) |
| 2. | Lineáris rendszermodellek: bemenet/kimenet modellek és tulajdonságaik. Vizsgáló jelek és tulajdonságaik. Nevezetes válaszfüggvények. Az átviteli függvény. Rendszervizsgálat idő- és operátortartományban. | [Kidolgozás](SYSTEM/SYSTEM-02/SYSTEM-2022-2_Linearis_rendszermodellek.md) |
| 3. | Fourier-sor, Fourier-integrál, a spektrum fogalma. A Fourier- és Laplace-transzformáció alkalmazhatósága, azonosságai. Inverz-transzformációk. | [Kidolgozás](SYSTEM/SYSTEM-03/SYSTEM-2022-3_Fourier_sor_Fourier_integral_es_Laplace.md) |
| 4. | Tipikus dinamikus tagok leírása idő- és operátortartományban (Nullad-, első- és másodrendű tag, tiszta integráló és egytárolós integráló tag, tiszta deriváló és közelítő deriváló tag). Jellemzésük, jellemző paramétereik hatásának bemutatása az átmeneti, illetve a súlyfüggvény segítségével. | [Kidolgozás](SYSTEM/SYSTEM-04/SYSTEM-2022-4_Tipikus_dinamikus_tagok.md) |
| 5. | Rendszervizsgálat frekvenciatartományban. Frekvenciafüggvény (átviteli karakterisztika) származtatása és ábrázolási módjai. A Nyquist- és Bode-diagram sajátosságai. Tipikus dinamikus tagok (Nullad-, első- és másodrendű tag, tiszta integráló és egytárolós integráló tag, tiszta deriváló és közelítő deriváló tag) frekvenciafüggvényei. | [Kidolgozás](SYSTEM/SYSTEM-05/SYSTEM-2022-5_Frekvenciafuggveny_Nyquist_es_Bode.md) |
| 6. | Rendszerek stabilitásvizsgálata: általános stabilitási definíciók és kritériumok. Szabályozási körök stabilitásvizsgálata Nyquist- és Bode-diagramokkal. Erősítési- és fázistartalék. | [Kidolgozás](SYSTEM/SYSTEM-06/SYSTEM-2022-6_Stabilitasvizsgalat_Nyquist_Bode_es_tartalekok.md) |
| 7. | Folytonos idejű rendszerek szabályozása: az egyhurkos szabályozási kör elemei, eredő átviteli függvényeinek meghatározása. Szabályozások típusszám szerinti csoportosítása. Az arányos, integráló és deriváló tag szerepe a szabályozóban. | [Kidolgozás](SYSTEM/SYSTEM-07/SYSTEM-2022-7_Egyhurkos_szabalyozas_tipusszam_es_PID.md) |
| 8. | P-, PI-, PD- és PID-szabályozók jellemzése idő- és frekvenciatartományban (differenciálegyenlet, átmeneti függvény, átviteli karakterisztika). A PID-szabályozó jellemző paraméterei, hatásuk a szabályozás minőségi jellemzőire, a paraméterbeállítás módszerei. | [Kidolgozás](SYSTEM/SYSTEM-08/SYSTEM-2022-8_P_PI_PD_PID_es_a_szabalyozo_hangolasa.md) |
| 9. | Diszkrét idejű rendszerek: a mintavételezés típusai, fizikai és matematikai mintavételezés fogalma, a Shannon-tétel értelmezése idő- és frekvenciatartományban. Az impulzusátviteli függvény fogalma, a z- és inverz z-transzformáció. | [Kidolgozás](SYSTEM/SYSTEM-09/SYSTEM-2022-9_Mintavetelezes_Shannon_tetel_es_z_transzformacio.md) |
| 10. | Digitális szabályozások: a digitális PID-algoritmus származtatása. A folytonos és diszkrét idejű PID-algoritmus összehasonlítása. A pozíció- és sebességalgoritmus jellemzői. A diszkrét idejű szabályozót tartalmazó szabályozási kör hatásvázlata, a tartószerv fogalma, működésének értelmezése. | [Kidolgozás](SYSTEM/SYSTEM-10/SYSTEM-2022-10_Digitalis_szabalyozas_es_PID_algoritmusok.md) |
