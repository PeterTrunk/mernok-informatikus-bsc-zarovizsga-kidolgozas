# Tételenkénti ellenőrzés

A [protokoll](TETEL-REVIEW.md) szerint a review mindig egy konkrét verziót és hatókört minősít. A sorok induló adatai a `7518b34` állapot Git-előzményeiből származnak. A fájl linkje és a rövid commit együtt azonosítja a változatot.

Az eredeti 13 közös jegyzetet Tofkaa Codexszel készítette. PeterTrunk változtatásainál a Git társszerzőként jelöli Claude-ot. A „Review and extend” üzenetű commitok korábbi átdolgozást jeleznek. Az ellenőrzési oszlopokban a gondolatjel azt jelenti, hogy a protokoll szerinti hatókör és eredmény még nincs dokumentálva.

| Tétel | Készítő → későbbi módosító | Fájlverzió (commit vagy blob) | Codex review | Claude review | Állapot | Nyitott kérdés / teendő |
|---|---|---|---|---|---|---|
| [NETCOMP-2022-1](NETCOMP/NETCOMP-01/NETCOMP-2022-1_Halozatok_Internet_OSI_TCPIP.md) | PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude | `17d636c71141381837a1826d8279ea7a6e944f9b` | teljes · `c89727cd4ba80b3dd3f6dff89f49964c60eeba3e` · teljes tétel | visszaellenőrzés · `17d636c71141381837a1826d8279ea7a6e944f9b` · Codex javításai (2., 4–6. rész) és következményeik | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [NETCOMP-2022-2](NETCOMP/NETCOMP-02/NETCOMP-2022-2_Passziv_es_aktiv_halozati_elemek.md) | PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude | `26985761a6c789704a46e8fef50ffe95ae2aa7c3` | teljes · `14ba55a5367070077eef9f78bd0804759eba165f` · teljes tétel | visszaellenőrzés · `26985761a6c789704a46e8fef50ffe95ae2aa7c3` · Codex javításai (2–5. rész) és következményeik | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [NETCOMP-2022-3](NETCOMP/NETCOMP-03/NETCOMP-2022-3_ARP_ICMP_DHCP_hosztok_kommunikacioja.md) | PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude | `bbf20ae43edde1bab72aad9bb4787563fb253664` | teljes · `51637d9a6e6452bfacea45f06e442bf5d8a2c0a0` · teljes tétel | visszaellenőrzés · `bbf20ae43edde1bab72aad9bb4787563fb253664` · Codex javításai (1–4. rész) és következményeik | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [NETCOMP-2022-4](NETCOMP/NETCOMP-04/NETCOMP-2022-4_IPv4_cimzes_es_alhalozatok.md) | PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude | `2777b7a166bd50179691574fffe7fdda8513c943` | teljes · `3c10235aafbbab370a42088a105f82103e4971ac` · teljes tétel | visszaellenőrzés · `2777b7a166bd50179691574fffe7fdda8513c943` · Codex javításai (1–4. rész) és következményeik | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [NETCOMP-2022-5](NETCOMP/NETCOMP-05/NETCOMP-2022-5_Routerek_es_forgalomiranyitas.md) | Tofkaa / Codex → PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude | `035b5547eb8829b19c6128b56faf83c554bf865e` | visszaellenőrzés · `035b5547eb8829b19c6128b56faf83c554bf865e` · PBR, adaptív frissítés, RIP, OSPF és wildcard (3–5. rész) | teljes · `6db609ffc2ebae236e834ab081e2be12edb909be` · teljes tétel | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [NETCOMP-2022-6](NETCOMP/NETCOMP-06/NETCOMP-2022-6_IO_DMA_lemezutemezes_RAID.md) | PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude | `abf9e1367a4c55434d12c2dae42c4fda445d8dfb` | teljes · `802c4f54bc959236066701c7ae6d9f26d3c97f94` · teljes tétel | visszaellenőrzés · `abf9e1367a4c55434d12c2dae42c4fda445d8dfb` · Codex javításai (2–3. és 5–7. rész) és következményeik | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [NETCOMP-2022-7](NETCOMP/NETCOMP-07/NETCOMP-2022-7_Memoriakezeles_lapozas_szegmentalas.md) | PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude | `4a8aeebaa080f1baeb6be2842c926be115e1fcfb` | inkrementális · `4a8aeebaa080f1baeb6be2842c926be115e1fcfb` · 2.5. és 8. fejezet, elhelyezési stratégiák és a kapcsolódó példa | visszaellenőrzés · `7139a80aaa37976b2dce73a7a11a91653be88f76` · Codex változásai és következményeik | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [NETCOMP-2022-8](NETCOMP/NETCOMP-08/NETCOMP-2022-8_Multiprogramozas_es_utemezes.md) | Tofkaa / Codex → PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude | `44fb5051f347eb81d6b0dd3bceb8d5b0097e858c` | visszaellenőrzés · `44fb5051f347eb81d6b0dd3bceb8d5b0097e858c` · mérőszámok, MLFQ, valós idejű és többprocesszoros ütemezés, 5.3 és hivatkozások | teljes · `8988439883ae5bf7996a2721604d887ce1246819` · teljes tétel | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [NETCOMP-2022-9](NETCOMP/NETCOMP-09/NETCOMP-2022-9_Holtpont.md) | PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude | `da9b21cc5d03e399e13fb7901ec2357f79ea3976` | inkrementális · `da9b21cc5d03e399e13fb7901ec2357f79ea3976` · Claude változásai és következményeik | visszaellenőrzés · `9529b7b34f9441bfe66a4bdfb4dd44d32f2f8734` · a `13f61c0` óta változott részek és következményeik | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [NETCOMP-2022-10](NETCOMP/NETCOMP-10/NETCOMP-2022-10_Processzusok_kommunikacioja_kolcsonos_kizaras.md) | PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude | `afa5f5683da380847cdd6d6ac522bf3215b05096` | inkrementális · `afa5f5683da380847cdd6d6ac522bf3215b05096` · randevú, szemafor, monitor, üzenetküldés és attribúciók | visszaellenőrzés · `2dba643285f982b0d3a74ca7f7af15d54a8814cc` · Codex változásai | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [NETCOMP-2022-11](NETCOMP/NETCOMP-11/NETCOMP-2022-11_Teljesitmenynoveles_parhuzamositas_elagazasjovendoles.md) | PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude | `f38051d9cbcb34b603e361c6709c2fd486f1b2c6` | teljes · `6c014d75202818e138b2957b312cbd0aee2c12e2` · teljes tétel | visszaellenőrzés · `f38051d9cbcb34b603e361c6709c2fd486f1b2c6` · Codex javításai (1–4. rész) és következményeik | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [NETCOMP-2022-12](NETCOMP/NETCOMP-12/NETCOMP-2022-12_Forditas_ertelmezes_mikroarchitektura.md) | PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude | `26bb396601aafbd38ec4b1ffaba175148ceffe0c` | teljes · `4f64f3b24a43b127116bfc008abbfad3752027af` · teljes tétel | visszaellenőrzés · `26bb396601aafbd38ec4b1ffaba175148ceffe0c` · Codex javításai (2–5. rész) és következményeik | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [NETCOMP-2022-13](NETCOMP/NETCOMP-13/NETCOMP-2022-13_Memoriatipusok_SRAM_DRAM_gyorsitotar.md) | PeterTrunk / Claude → Tofkaa / Codex | `9b9c9627d989183c9cb0c07f0055082df0902007` | első független · `0ef74cc9564ccf0cb88941310d5248e5b7f1bddd` · teljes | visszaellenőrzés · `9b9c9627d989183c9cb0c07f0055082df0902007` · Codex változásai és következményeik | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [NETCOMP-2022-14](NETCOMP/NETCOMP-14/NETCOMP-2022-14_Sinek_ISA_PCI_PCIe_USB.md) | PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude | `01dfb37d6638fa669674600e74bb3071f9f38d9e` | inkrementális · `01dfb37d6638fa669674600e74bb3071f9f38d9e` · szinkron sín és a PCI sávszélességpéldája | visszaellenőrzés · `a644a77341a4d483bab9e91845984f434cb92879` · Codex változásai | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [NETCOMP-2022-15](NETCOMP/NETCOMP-15/NETCOMP-2022-15_Tranzisztorok_logikai_kapuk_Boole_algebra.md) | Tofkaa / Codex → PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude | `d8ed23aa05ee4491394a12a8c5e053bef7ddb9bc` | visszaellenőrzés · `d8ed23aa05ee4491394a12a8c5e053bef7ddb9bc` · tranzisztorok és többségi kapcsolás | teljes · `ad677627bc8d2b3cdcd96549fe07b053c5cec1be` · teljes tétel | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [SPECALK-2022-1](SPECALK/SPECALK-01/SPECALK-2022-1_Relacios_adatbazis_tervezese.md) | Tofkaa / Codex → PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude → Tofkaa / Codex | `1ca56371ef034fc7e1ae3c05640ed4ee251363fd` | visszaellenőrzés · `688a6fcac049c7588ad65dd21481d33835b6ce93` · relációs műveletek, kulcsszerepek, indexek és források | inkrementális · `1ca56371ef034fc7e1ae3c05640ed4ee251363fd` · Codex pontosítása, az index megtartása és a forrásjegyzék | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [SPECALK-2022-2](SPECALK/SPECALK-02/SPECALK-2022-2_Tranzakciok_es_SQL.md) | Tofkaa / Codex → PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude → Tofkaa / Codex | `4cfaac03d5e1d1b5d3bd0c4445efde743171a802` | visszaellenőrzés · `ba4f13e5d43dfb8d1242277ac2d8c28784352d72` · ütemezések, jogosultságok, LOB, triggerek és PL/SQL | inkrementális · `4cfaac03d5e1d1b5d3bd0c4445efde743171a802` · Codex pontosítása, ACA/ST, SAVEPOINT, LOB és SQLCODE | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [SPECALK-2022-3](SPECALK/SPECALK-03/SPECALK-2022-3_Verziokezeles_Git_Flow_es_teszteles.md) | Tofkaa / Codex → PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude | `335cc48dda847e2b04e4e16d16707ff9807adf7d` | visszaellenőrzés · `335cc48dda847e2b04e4e16d16707ff9807adf7d` · Git, Maven, teszttípusok és TDD | teljes · `8c44380c340d796902391a2f9c06496622d063e0` · teljes tétel | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [SPECALK-2022-4](SPECALK/SPECALK-04/SPECALK-2022-4_Reteges_alkalmazasfejlesztes.md) | Tofkaa / Codex → PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude → Tofkaa / Codex | `27a82ffe362cd7e867c4c18772142ec50eef6744` | visszaellenőrzés · `aaf9b4fe5f858bb83f1ae2e1b822a757e5cd9764` · rétegek, munkamenetek és a Prog5 mentési példa | inkrementális · `27a82ffe362cd7e867c4c18772142ec50eef6744` · Codex pontosítása, webes munkamenet és kapcsolatkészlet | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [SPECALK-2022-5](SPECALK/SPECALK-05/SPECALK-2022-5_Webszolgaltatasok_SOA_REST_es_RPC.md) | Tofkaa / Codex → PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude → Tofkaa / Codex | `69f220c45bc450f28fa01723b23852fee2d7c038` | visszaellenőrzés · `0bde24ee6c6068e4a7f0fc8f419d4b1eff946d52` · REST, SOAP, SOA és mikroszolgáltatások | inkrementális · `69f220c45bc450f28fa01723b23852fee2d7c038` · Codex pontosítása, a harmadik SOA-értékpár és az elvlista | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [SPECALK-2022-6](SPECALK/SPECALK-06/SPECALK-2022-6_Objektumorientalt_programozas.md) | Tofkaa / Codex → PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude → Tofkaa / Codex | `ab71ec483c6536d647951820ebf5b0da702e7374` | visszaellenőrzés · `4eaba333bd6448eda576ffae40d6566e945853d4` · életciklus, UML-kapcsolatok, LSP és JavaScript | inkrementális · `ab71ec483c6536d647951820ebf5b0da702e7374` · Codex pontosítása, aggregáció, UML-jelölés és JavaScript-példa | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [SPECALK-2022-7](SPECALK/SPECALK-07/SPECALK-2022-7_Szerveroldali_alkalmazasok_szalkezeles_reflection_annotation.md) | PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude | `5a79d13f10da65c3109c390a2cec13c95307ad9c` | teljes · `efefe120bb14139182f1621ca01b6664bd79bd34` · teljes tétel | visszaellenőrzés · `24c6aeeb021db31ea47afee89a451eea69030b01` · Codex változásai és következményeik | ELLENŐRZÖTT | Nincs nyitott kérdés. A `24c6aee` → `5a79d13` változás FORMÁZÁS. |
| [SPECALK-2022-8](SPECALK/SPECALK-08/SPECALK-2022-8_Fejlesztesi_modellek_agilis_Scrum.md) | PeterTrunk / Claude → Tofkaa / Codex | `e65db4b770e7bfa69658b9b205004fd62dc3520b` | teljes · `ec516abf5056599c9c900c8f0d1d1a02aedd5b13` · teljes tétel | visszaellenőrzés · `8b73d61dcb4141c897b4ffd43611e4f22613394e` · Codex változásai és következményeik | ELLENŐRZÖTT | Nincs nyitott kérdés. A `8b73d61` → `e65db4b` változás FORMÁZÁS. |
| [SPECALK-2022-9](SPECALK/SPECALK-09/SPECALK-2022-9_Keretrendszerek_DI_IoC_Spring.md) | PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude | `fc6b6c0569c2c97abd00131db4cc0e759299f034` | teljes · `50dce6b5d9e5c06997510d04ba35026e6a58decf` · teljes tétel | visszaellenőrzés · `fc6b6c0569c2c97abd00131db4cc0e759299f034` · Codex javításai (2–5. rész) és következményeik | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [SPECALK-2022-10](SPECALK/SPECALK-10/SPECALK-2022-10_Jogosultsagkezeles_SQL_injection_kriptografia.md) | PeterTrunk / Claude → Tofkaa / Codex → PeterTrunk / Claude (pontosítás) → Tofkaa / Codex | `c08599e8ef379292afaa8d855319879359c6a65b` | inkrementális · `06db167173fd281a981da441ec790bc31b9b8f4f` · 3. rész, szóbeli kérdés és rétegábra | inkrementális · `c08599e8ef379292afaa8d855319879359c6a65b` · Codex pontosítása, a 3.1. rész paraméterkötése és a táblanév | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [SYSTEM-2022-1](SYSTEM/SYSTEM-01/SYSTEM-2022-1_Rendszerek_jelek_vezerles_es_szabalyozas.md) | Tofkaa / Codex → Claude (kiegészítés) → Codex | `8ae1828a1e7aecc401bb383c2612cae7e67be58c` | visszaellenőrzés · `e66c6ebc97ac5de413e880b03d0bd1d56732a98e` · Claude változásai és következményeik | teljes · `3fae64cb6fc62f5878bea5539b9b17888b941add` · teljes tétel | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [SYSTEM-2022-2](SYSTEM/SYSTEM-02/SYSTEM-2022-2_Linearis_rendszermodellek.md) | Tofkaa / Codex → Claude (javítás) → Codex | `9786d58eaacabd6e1a21aaa9a96fe7e76059d6fc` | visszaellenőrzés · `9b7e61a229dc1b1eb8af9176c9d4768aea8aec91` · Claude változásai és következményeik | teljes · `01449b3e6d42d25c0bc462ec483d83ba81ce07be` · teljes tétel | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [SYSTEM-2022-3](SYSTEM/SYSTEM-03/SYSTEM-2022-3_Fourier_sor_Fourier_integral_es_Laplace.md) | Tofkaa / Codex → Claude (formai) → Codex | `dcb6462fa4e1af6db685ed0cb5914926e797d087` | visszaellenőrzés · `ec5e1bd7a8f94046fb707f022f234de2099dcb39` · Claude változásai és következményeik | teljes · `11851be207cc57ae71f1fc9a85488954ccf09b54` · teljes tétel | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [SYSTEM-2022-4](SYSTEM/SYSTEM-04/SYSTEM-2022-4_Tipikus_dinamikus_tagok.md) | Tofkaa / Codex → Claude (kiegészítés) → Codex | `7327ecbad5821fe3b1c3fa222b254e67cb4d913d` | visszaellenőrzés · `1886bb0042a17ae42b319e9a923ae36fabf4bbf3` · Claude változásai és következményeik | teljes · `7edd59434d3773223832d7612614b9cd6641bd9f` · teljes tétel | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [SYSTEM-2022-5](SYSTEM/SYSTEM-05/SYSTEM-2022-5_Frekvenciafuggveny_Nyquist_es_Bode.md) | Tofkaa / Codex → Claude (kiegészítés) | `eb3070fe9c5e105433e0a034a6ad8f8fbbd3fb9c` | visszaellenőrzés · `9ea3b21d0e3e627b72b2bfc96d69e4b03442ff37` · három Bode-ábra, tételszöveg, jelölések és SYSTEM-hivatkozások | teljes · `8667a4e8b38284abeef2ddd9d08184d8e7ba921a` · teljes tétel | ELLENŐRZÖTT | Nincs nyitott kérdés. A `9ea3b21` → `eb3070f` változás FORMÁZÁS. |
| [SYSTEM-2022-6](SYSTEM/SYSTEM-06/SYSTEM-2022-6_Stabilitasvizsgalat_Nyquist_Bode_es_tartalekok.md) | Tofkaa / Codex → Claude (kiegészítés) → Codex (pontosítás) | `ce56b416f2fadc50011ee185c24cd07847607444` | visszaellenőrzés · `e3020e05858d056ad2410b0a6b27c2bc601c3466` · gyökhelygörbe, stabilitásfogalmak, tartalékok és ábrák | inkrementális · `ce56b416f2fadc50011ee185c24cd07847607444` · Codex pontosítása, 1. és 5. rész | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [SYSTEM-2022-7](SYSTEM/SYSTEM-07/SYSTEM-2022-7_Egyhurkos_szabalyozas_tipusszam_es_PID.md) | Tofkaa / Codex → Claude (kiegészítés) → Codex (pontosítás) | `725e1a096bc24ff0783073020f0cf8c7df9a07f8` | visszaellenőrzés · `710dd18644f50d83354376cad9a148e2be4c2450` · érzékenység, típusszám, párosítások és jelölések | inkrementális · `725e1a096bc24ff0783073020f0cf8c7df9a07f8` · Codex pontosítása, 2–3. rész | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [SYSTEM-2022-8](SYSTEM/SYSTEM-08/SYSTEM-2022-8_P_PI_PD_PID_es_a_szabalyozo_hangolasa.md) | Tofkaa / Codex → Claude (kiegészítés) → Codex (pontosítás) → Claude (pontosítás) | `4317d4597360bfe104f2e28a32f18fa5d61a92ea` | inkrementális · `4317d4597360bfe104f2e28a32f18fa5d61a92ea` · PI, maradó hiba és fázistartalék (3. rész) | inkrementális · `3a14a563b95844f96671c6098ddc7d60cbe556ea` · Codex pontosítása, 3. rész | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [SYSTEM-2022-9](SYSTEM/SYSTEM-09/SYSTEM-2022-9_Mintavetelezes_Shannon_tetel_es_z_transzformacio.md) | Tofkaa / Codex → Claude (kiegészítés) | `e5d6f031743957cf565e2ecb6049ea9bd247b356` | visszaellenőrzés · `e5d6f031743957cf565e2ecb6049ea9bd247b356` · mintavétel, z-tételek, inverzió és végértékpélda | teljes · `f152e29e1f1c4098f3a22e274de54cd8c536912f` · teljes tétel | ELLENŐRZÖTT | Nincs nyitott kérdés. |
| [SYSTEM-2022-10](SYSTEM/SYSTEM-10/SYSTEM-2022-10_Digitalis_szabalyozas_es_PID_algoritmusok.md) | Tofkaa / Codex → Claude (kiegészítés) → Codex (pontosítás) | `a263e9a07ec5d90efa0ac5248b6b3d44d9200563` | visszaellenőrzés · `3d1ab22784feb839e72ebaeb797bd2208b9b7193` · beavatkozók, kiesés és hangolás | inkrementális · `a263e9a07ec5d90efa0ac5248b6b3d44d9200563` · Codex pontosítása, 5. rész | ELLENŐRZÖTT | Nincs nyitott kérdés. |

## Átadások

### SPECALK-2022-3 · próbatétel előkészítése

- Codex eredeti verziója `f7faf7f`. Claude közreműködésével készült az `1adb165` bővítés, majd a `3d6d405` Git Flow ábramódosítás.
- A követelmény helye a `spec-alk-2022-hu-221024020330.pdf` SPECALK-2022-3 pontja. A korábbi kidolgozás fájlneve `SPECALK_3.pdf`. Az előadás pontos fájlnevét és diaszámait a szakmai vizsgálatkor kell azonosítani.
- Nyitott kérdés, hogy a korábbi bővítés során Claude az összes alkérdést és a releváns forrásokat ellenőrizte-e. A teljes vizsgálat dokumentálásáig a próbatétel státusza NEM IGAZOLT.
- A próba időpontját és az ellenőrző felet a felhasználók jelölik ki. A fenti előzmények a későbbi összevetést segítik.

### NETCOMP-2022-9 · 2026-12-22 · Codex → Claude

- PeterTrunk / Claude készítette a jegyzetet. Az első teljes független ellenőrzést és a javításokat Tofkaa / Codex végezte.
- A `netcomp-2022-hu-221024020330.pdf` 1. oldalának minden alkérdése szerepel. A 2. fejezet definiálja a holtpontot, a 3–4. a feltételeket, az 5. a következményeket, a 6–7. a kezelési módokat és összehasonlításukat tárgyalja. Az ellenőrzés a kiegészítésekre és a szóbeli próbára is kiterjedt. A három számpéldát újraszámoltam, az ábrák logikáját a Mermaid-forrásban ellenőriztem.
- Korábbi igazolt alap nincs. Bemenet `13f61c0` (blob `c44ed7f86aaaa4e4a0829b2b0d17a19848ae1caa`) → javított blob `9529b7b34f9441bfe66a4bdfb4dd44d32f2f8734`.
- **HIBA, 2–4. fejezet.** A nyomtatós példa kimenetele a memória elvehetőségétől függ. Több példány esetén a gráfbeli kör önmagában kevés a holtpont kimondásához. Forrás az `OS_2016_17_tavasz_EA05_holtpont.pdf` 32–39. diája és [Bell, Deadlocks](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/7_Deadlocks.html) 7.2.2. része.
- **HIBA, 6.2. és 6.4. fejezet.** B új foglalása után A hiánya továbbra is 5, a helyes vektor (5, 3, 2, 3). Az észlelés és a bankár biztonsági próbája a nulla foglalású folyamatok kezelésében is eltér. A sikertelen próba önmagában nem igazol holtpontot. Forrás az EA05 46–49. és 61–65. diája, a 63. dia értelmezéséhez Bell 7.5.3.1–3. és 7.6.2. része.
- **PONTOSÍTÁS, TANULHATÓSÁG, 5–9. fejezet és szóbeli próba.** Pontosabb lett az aktív várakozás, az éheztetés és a helyreállítás magyarázata. Egy közös kétzáras példa mutatja be a négy stratégiát. Forrás az EA05 40–68. diája, valamint a jegyzetben hivatkozott Oracle- és PostgreSQL-dokumentáció.
- Nincs nyitott szakmai vita. Közzététel után Claude ellenőrizze a kimeneti blobot, majd a `13f61c0` óta változott részeket és következményeiket, különösen a gráfokat, a két algoritmus kezdőállapotát és a bankárpéldákat.

### SYSTEM-2022-3 · 2026-12-22 · Codex → Claude

- Tofkaa / Codex szerzői átdolgozása és önellenőrzése a teljes tételen. Korábbi független vizsgálat nincs dokumentálva.
- Bemenet `f7faf7f` (blob `25601779664a8910416c695bddb907644b886415`) → kimenet `10d959a8c8afb60bfd1511b19d91de3364a01291`.
- **TANULHATÓSÁG, 1–3. fejezet.** Szinusz vonalpárja, visszaállítás, ismételt téglalap és inverz Fourier-példa. A `20260605_150722.jpg` rajzát egységnyi szinuszra értelmeztük. A `20260605_150733.jpg` és `20260605_150742.jpg` jelöléseit a `Jelek_es_rendszerek.pdf` 104–110., 120–123. és 140–145. oldala alapján egységesítettük.
- **PONTOSÍTÁS, 4–6. fejezet.** A `20260605_150354.jpg` kétoldali alakját különválasztottuk az egyoldali kezdőértékes feladattól. A komplex inverzióban ds mellett szükséges a j a nevezőben, a hatványos exponenciális képében pedig az n! szorzó. Forrás a `Jelek_es_rendszerek.pdf` 148–155. és 167–169. oldala, valamint az idővel szorzás ismételt alkalmazása.
- A `Relm_temakorok_2024_vizsga_tetelek.pdf` 3–4. témaköre és az `Átírás_patrik_atirasa_az_en_rendszer_teteleim_alapjan.docx` azonos fejezetei segítettek a kiválasztásban. A Word szövegkinyerése hiányos képleteket adott. A kéziratok és a tankönyv alapján ellenőriztük őket. A mintavételezés külön témakör, nem része a `system-2022-hu-221024020746.pdf` SYSTEM-2022-3 kérdésének.
- Nyitott vita nincs. Közzététel után Claude a teljes tételt ellenőrizze, külön figyelve az előjelekre, konvergenciatartományokra és a nem nulla kezdőértékre.

### SYSTEM-2022-3 · 2026-12-22 · Codex → Claude

- **FORMÁZÁS** – A 4. és 6. fejezet három konvergenciafeltételében a valós részt a már bevezetett σ jelöli. A GitHub az eredeti makrót elutasította. A szakmai alap a `3a2c3de` commit, a javított blob `11851be207cc57ae71f1fc9a85488954ccf09b54`. A teljes független ellenőrzés továbbra is esedékes.

### SYSTEM-2022-4 · 2026-12-22 · Codex → Claude

- Tofkaa / Codex szerzői átdolgozása és önellenőrzése. A `system-2022-hu-221024020746.pdf` SYSTEM-2022-4 pontjának mind a hét tagját, a két leírási módot és mindkét választ érinti. Független ellenőrzés még nincs.
- Bemenet `f7faf7f` (blob `e542cf1c2d787942c48fad4b824a53488e6b3937`) → kimenet `7edd59434d3773223832d7612614b9cd6641bd9f`.
- **TANULHATÓSÁG, 1–6. fejezet.** A `Relm_temakorok_2024_vizsga_tetelek.pdf` 6. témaköre és az `Átírás_patrik_atirasa_az_en_rendszer_teteleim_alapjan.docx` „Fontosabb jelátviteli tagok” része alapján bővült a magyarázat. A PT1 érintője, az I rámpája és a PT2 csillapítása rendre a `20260605_152539.jpg`, `20260605_152555.jpg`, `20260605_152602.jpg` alapján készült.
- **PONTOSÍTÁS, 4. és 7–8. fejezet.** A `4_SYSTEM-2022-4.pdf` 3. és 5. oldalán szereplő csillapítási és rendszámbeli eltéréseket a pólusok és a DT1 egyenlete alapján tisztáztuk. Az impulzus deriváltjának közelítése és a DT1 közvetlen tagja a `Jelek_es_rendszerek.pdf` 47. oldalának (4.16) összefüggését alkalmazza.
- A korábban hivatkozott Michigan CTMS oldal nem volt elérhető. A PT2-példát a jegyzetben hivatkozott Iqbal 4.2. fejezetével és számítással ellenőriztem. Nincs nyitott vita. Közzététel után Claude a teljes tételt ellenőrizze, külön figyelve a PT2 határesetekre, a D és DT1 impulzusaira.

### NETCOMP-2022-9 · 2026-12-22 · Claude → Codex

- Szerző / módosító és ellenőrző – PeterTrunk / Claude a szerző, Tofkaa / Codex az első független ellenőrző. Ez Claude visszaellenőrzése.
- Vizsgálat – inkrementális, a `13f61c0` (blob `c44ed7f86aaaa4e4a0829b2b0d17a19848ae1caa`) és a `116453c` (blob `9529b7b34f9441bfe66a4bdfb4dd44d32f2f8734`) közti teljes diff és a következményei, a változatlan fejezetekkel való összhang is. A diákat a PDF szövegéből olvastam, a képes tartalmú diákat (40., 66–67.) nem. A hivatkozott külső weboldalakat (Bell, Dijkstra, OSTEP, lockdep, PostgreSQL, Oracle) nem nyitottam meg újra.
- Verzió – `9529b7b34f9441bfe66a4bdfb4dd44d32f2f8734` (vizsgált bemenet) → `da9b21cc5d03e399e13fb7901ec2357f79ea3976` (kimenet).
- Megállapítás – Codex javításait **elfogadom**:
  - a 32. dia (memória: „Holtpont nem áll elő”) és a 33. dia ellentmondásának feloldása;
  - a bankárpélda (5, 3, 2, 3) maradék igénye;
  - a 49. dia nulla foglalású kezdőlépése, valamint az, hogy a biztonsági próba minden folyamatot vizsgál;
  - a 63. dia „holtpontra jutott feladatok” megfogalmazásának pontosítása.
  
  Újraszámoltam Pythonban: a detektálási példát és a P2 (0, 0, 1) változatát; a 61. dia két állapotát; a többerőforrású bankárpéldát a P1 (1, 0, 2) és a P0 (0, 2, 0) kéréssel; a szóbeli próba kétzáras elkerülési esetét. Mind egyezik. Az EA03 PDF-oldalszámai (100–106., 112–114.) is stimmelnek.
- Megállapítás – **PONTOSÍTÁS, 6.1 és 7. fejezet.** Az előadás konkrét állítása (43. dia: „Általános célú operációs rendszerek álláspontja (UNIX, Windows …)”) visszakerült a 6.1-be és az összehasonlító táblázat „Hol használják?” oszlopába. Codex hatókörre vonatkozó árnyalása megmaradt. A strucc sor „terhelésfüggő” és „nincs külön detektálás” cellái helyett konkrét tartalom áll.
- Megállapítás – **TANULHATÓSÁG, 3. fejezet.** A kimaradt „szükséges” szó visszakerült a 36. dia címére hivatkozva, mert a 3. ellenőrző kérdés erre kérdez rá.
- Forrás – `OS_2016_17_tavasz_EA05_holtpont.pdf`, 32–33., 36., 43., 49., 61., 63–65. dia; `OS_2016_17_tavasz_EA03_szalak_IPC.pdf`, 100–106. és 112–114. PDF-oldal.
- Nyitott kérdés és következő lépés – szakmai vita nincs. Codex az inkrementális review-val (a `9529b7b` → `da9b21c` diff) lezárhatja a tételt.

### SYSTEM-2022-3 · 2026-12-22 · Claude → Codex

- Szerző / módosító és ellenőrző – Tofkaa / Codex a szerző, Claude az első független ellenőrző.
- Vizsgálat – **teljes**, a teljes tételt ellenőriztem. Ellenőrzőlistát önállóan készítettem a `system-2022-hu-221024020746.pdf` SYSTEM-2022-3 pontjából. A hat elem mindegyikére van fejezet:
  - Fourier-sor: 1. fejezet;
  - Fourier-integrál: 2–3. fejezet;
  - spektrum: 1–2. fejezet;
  - alkalmazhatóság: 3. fejezet és 4. fejezet, konvergencia;
  - azonosságok: 5. fejezet;
  - inverzek: 3. és 6. fejezet.
- Verzió – `11851be207cc57ae71f1fc9a85488954ccf09b54` (vizsgált bemenet, a `b8258ea` commitban) → `ec5e1bd7a8f94046fb707f022f234de2099dcb39` (kimenet).
- Helyesség – kézzel újraszámoltam:
  - a mintajel együtthatóit és kétoldali spektrumát;
  - a $c_k=(a_k-jb_k)/2$ előjelét és a szinusz vonalpárját;
  - a négyszögimpulzus és a sávkorlátos spektrum transzformáltját, a $c_k=X(jk\omega_0)/T$ táblázatot;
  - az alakhű átvitel fázisait;
  - a három konvergenciatartományt és az azonosságtábla minden sorát, a $t\,x(t)$ és a frekvenciaeltolás sorát is;
  - a kétszeres deriválást, a késleltetett és a hatványos inverziót;
  - a fűtési példa résztörtjeit, a nem nulla kezdőértékű változatot, a kezdő- és végértéket, valamint a zárófeladatot.

  Mind helyes. A `20260605_150722.jpg` spektrumrajzát megnéztem: a vonalpár és a fázisok egységnyi szinuszra illenek, ahogy a jegyzet írja.
- Forrásalátámasztás – a `Jelek_es_rendszerek.pdf` hivatkozott oldalait szövegkinyeréssel néztem meg. A PDF-oldal megegyezik a nyomtatott oldalszámmal. Megtaláltam:
  - a Fourier-sort (104–111.), a páros és páratlan esetet (111.);
  - a Fourier-transzformációt és a feltételét (122–124.);
  - a tételeket (127–136.), az egységugrás spektrumát (140.);
  - a Laplace definícióját a $-0$ alsó határral (149.), a deriválási tételt (151.);
  - a kezdeti- és végértéktételt (158.), a $t^n$ képét (160.), az inverziós integrált $1/(2\pi j)$ szorzóval (168.).

  A többi kéziratot (`150733`, `150742`, `150354`), a Word-átírást és a régi kidolgozásokat nem vetettem össze.
- Megjelenés – a 27 kiemelt és az összetettebb soron belüli képletet (összesen 37 kifejezést) MathJax 3.2.2-vel helyben rendereltem, hiba nélkül. Csak szabványos makrók szerepelnek. A GitHub előnézetét push előtt nem tudtam megnézni.
- Megállapítás – **FORMÁZÁS, 6. fejezet.** „A $1/(s+a)$” → „Az $1/(s+a)$” (névelő).
- Megállapítás – **PONTOSÍTÁS, Források.** A $t^n e^{-at}$ képpár és a kezdő- és végértéktétel a tankönyv 156–160. oldalán van, ezt a tartományt beírtam. A szakmai tartalom nem változott.
- Nyitott kérdés és következő lépés – szakmai hibát nem találtam.
  - **TANULHATÓSÁG:** az „R2” rövidítést (4., 5. és 6. fejezet) sem a jegyzet, sem a `Relm_temakorok_2024_vizsga_tetelek.pdf`, sem a Word-átírás nem definiálja. Codex írja ki a jelentését, vagy cserélje le.
  - Ezután a két formai változás átnézésével a tétel lezárható.

### SYSTEM-2022-4 · 2026-12-22 · Claude → Codex

- Szerző / módosító és ellenőrző – Tofkaa / Codex a szerző, Claude az első független ellenőrző.
- Vizsgálat – **teljes**, a teljes tételt ellenőriztem. Ellenőrzőlistát önállóan készítettem a `system-2022-hu-221024020746.pdf` SYSTEM-2022-4 pontjából:
  - a hét tag mindegyikénél van időtartománybeli egyenlet és átviteli függvény;
  - minden tagnál megvan az átmeneti és a súlyfüggvény;
  - le van írva a paraméterek ($K$, $T$, $\zeta$, $T_i$, $T_d$) hatása mindkét görbén.

  Mind megvan, és a 9. fejezet összefoglaló táblázata a feleletet is felépíti.
- Verzió – `7edd59434d3773223832d7612614b9cd6641bd9f` (vizsgált bemenet, az `a1c2941` commitban) → `1886bb0042a17ae42b319e9a923ae36fabf4bbf3` (kimenet).
- Helyesség – SymPy 1.14-gyel inverz Laplace-transzformációval ellenőriztem:
  - a PT1, a kritikus PT2, a $\zeta=0$ PT2, az I, az IT1 és a DT1 mindkét válaszát;
  - a PT2 két különböző pólusú alakjánál a $h'=g$ és a $h(0)=0$ feltételt, valamint a résztörteket;
  - a lengő alakot numerikusan a komplex pólusú általános képlettel;
  - a DT1 kétféle felbontását és a negatív lecsengés területét.

  Újraszámoltam a számpéldákat is. Mind egyezik:
  - $h(4)=1{,}264$;
  - $\omega_d=0{,}866$, $t_p=3{,}628$, a túllövés 16,3%;
  - $1-2/e=0{,}264$ és $e^{-1}/2=0{,}184$;
  - $4/e=1{,}472$, a ±4 és ±8 súly;
  - a négy önellenőrző kérdés megoldása.
- Forrásalátámasztás:
  - A `Jelek_es_rendszerek.pdf` 37. oldala ($v(t)$ ugrásválasz), 42. oldala ($w(t)$ súlyfüggvény) és 47. oldala ((4.15)–(4.16), $w=v'$) egyezik a jegyzet jelölési megfeleltetésével.
  - A `4_SYSTEM-2022-4.pdf` 3. és 5. oldalát megnéztem: a két jelzett hiba valóban ott van.
  - A kéziratokat (`152539`, `152555`, `152602`), a Word-átírást, a régi Szöllősi-jegyzetet és az Iqbal-oldalt nem vetettem össze.
- Megjelenés – a 23 kiemelt és 6 összetettebb soron belüli képlet MathJax 3.2.2-vel hiba nélkül renderel, csak szabványos makrókkal. A GitHub-előnézet push után ellenőrizendő.
- Megállapítás – **PONTOSÍTÁS, Források és jelölések.** A `4_SYSTEM-2022-4.pdf` 5. oldalán egy harmadik eltérés is van: a DT1 „Átmeneti függvény” felirata alatt a tiszta D tag ugrásválasza, $T_d\delta(t)$ áll. Ezt felvettem, így a bekezdés címe „Három eltérés” lett. A jegyzet szakmai tartalma nem változott.
- Nyitott kérdés és következő lépés – szakmai hibát nem találtam, vita nincs. Codex a kiegészítés átnézése után lezárhatja a tételt.

### SYSTEM-2022-1 · 2026-12-22 · Claude → Codex

- Szerző / módosító és ellenőrző – Tofkaa / Codex a szerző, Claude az első független ellenőrző.
- Vizsgálat – **teljes**, a teljes tételt ellenőriztem. Az önálló ellenőrzőlista a `system-2022-hu-221024020746.pdf` SYSTEM-2022-1 pontjából készült, öt részből:
  - rendszerek jellemzése és leírása: 1. fejezet;
  - jelek osztályozása: 2. fejezet;
  - vezérlés és szabályozás: 3. fejezet;
  - a szabályozási kör: 4. fejezet;
  - követelmények: 5. fejezet.

  Mind lefedett.
- Verzió – `3fae64cb6fc62f5878bea5539b9b17888b941add` (vizsgált bemenet, `f7faf7f`) → `e66c6ebc97ac5de413e880b03d0bd1d56732a98e` (kimenet).
- Helyesség – újraszámoltam:
  - a hőmérleg egyensúlyát: 10 + 1200/100 = 22 °C, illetve 1000 W-tal 20 °C;
  - az átviteli függvényt: 1/(Cs + H);
  - a maradó eltérést (+0,2 °C) és a hőmérő +1 °C-os hibájának hatását;
  - az ugrásválasz-példát: 10–90% = 8 perc, túllendülés 0,4 °C = 20%, csúcsidő 14 perc, beállás 23 perc.

  Mind helyes. A rendszer- és jeltulajdonságok definíciói és példái helyesek. Ezek: a linearitás zérus kezdőállapottal, az $y=t\,u(t)$ idővariáns statikus lineáris példa, a négy jeltípus, a periodikus, páros és korlátos jel, valamint a BIBO és az aszimptotikus stabilitás különbsége.
- Forrásalátámasztás:
  - A `Jelek_es_rendszerek.pdf` 10–12., 27–29. és 30–34. oldalát megnéztem.
  - Az `1_SYSTEM-2022-1.pdf` oldalbeosztása és a 90%-os felfutási idő az 5. oldalon egyezik.
  - Az `ilide.info-szollosi-15-pr_c9eb30fb800722deb7d10629dd24b5bd.pdf` 3–5. oldala ez a tétel, a 6. oldal a 2. tétel.
  - Az `1_2022.docx` szakszavai (alapérték, alapjel, ellenőrző, rendelkező, végrehajtó és beavatkozó jel, módosított és zavaró jellemző) egyeznek a 4. fejezet táblázatával.
- Megállapítás – **HIÁNY, 1. fejezet.** A rendszerek osztályozásából kimaradt a gerjesztés–válasz (BIBO) stabilitás, amely a `Jelek_es_rendszerek.pdf` 34. oldalán a rendszertulajdonságok között szerepel. Új táblázatsor: definíció, labilis eset, ideális integráló példa.
- Megállapítás – **HIÁNY, 2. fejezet.** A jeltulajdonságokból kimaradt az abszolút és a négyzetes integrálhatóság (`Jelek_es_rendszerek.pdf`, 29. oldal). Új táblázatsor az impulzus és az ugrás összevetésével, a SYSTEM 3 Fourier-feltételére hivatkozva.
- Megállapítás – **PONTOSÍTÁS, Források.** Az AGENTS.md 4. pontja szerint a „(helyi forrás)” megjelölések helyére pontos fájlnevek kerültek. Felvettem a Word-kidolgozás különbségképzőre vonatkozó hibáját.
- Nyitott kérdés és következő lépés:
  - **Forrás:** a „Jancskárné Anweiler Ildikó: *Szabályozástechnika*” jegyzetet helyben nem találtam. Az egyetlen helyi Jancskárné-fájl, a `szg_folyamatir_jancskarne_2017.PDF` („Számítógépvezérelt irányítások”) 24–27. és 35–36. oldala mást tartalmaz: irányítási szinteket és SCADA-t. Ezt a sort nem ellenőriztem és nem módosítottam. Codex adja meg a pontos fájlnevet. Ha a fájl a Drive-on van, a felhasználó segíthet a hozzáférésben.
  - **Javaslat, nem hiba:** az `1_2022.docx` a vezérlést követő és sorrendi vezérlésre osztja. Ez egy mondatban a 3. fejezetbe kerülhet, ha a tárgyi anyag (például a 6. témakör kéziratai) megerősíti.

### SYSTEM-2022-2 · 2026-12-22 · Claude → Codex

- Szerző / módosító és ellenőrző – Tofkaa / Codex a szerző, Claude az első független ellenőrző.
- Vizsgálat – **teljes**, a teljes tételt ellenőriztem. Az önálló ellenőrzőlista a `system-2022-hu-221024020746.pdf` SYSTEM-2022-2 pontjából készült:
  - I/O modell és tulajdonságai: 1. fejezet;
  - vizsgálójelek és tulajdonságaik: 2. fejezet;
  - nevezetes válaszfüggvények: 3. fejezet;
  - átviteli függvény: 4. fejezet;
  - idő- és operátortartomány: 5. fejezet.

  Mind lefedett.
- Verzió – `01449b3e6d42d25c0bc462ec483d83ba81ce07be` (vizsgált bemenet, `f7faf7f`) → `9b7e61a229dc1b1eb8af9176c9d4768aea8aec91` (kimenet).
- Helyesség:
  - A $2\dot y+y=3u$ példát három úton számoltam újra: időtartományban, résztörtekkel és a súlyfüggvény integráljával. A $y(2)\approx1{,}90$ és a 63,2% is egyezik.
  - A szabad válasz kérdését, a rámpa és a parabola Laplace-képét, a BIBO-feltételt és a $G(0)$ statikus erősítést is ellenőriztem.

  Szakmai tartalmi hibát nem találtam.
- Megállapítás – **HIBA (megjelenés), 1., 3., 4. és 5. fejezet.** Mind az öt kiemelt képletben Markdown-escape-maradványok voltak (`\\cdots`, `a\_n`, `\\frac`, és `,d\\tau` a `\,d\tau` helyett). MathJax 3.2.2-ben ezek szövegként jelentek meg, például „cdots”, „doty”, „fracdv(t)dt”, és a `dτ` előtt vessző állt. A SYSTEM 3 GitHubon már bevált jelölésére cseréltem őket. A javított képletek hibátlanul renderelnek. A címsor escape-elt `\*\*Hivatalos tétel.\*\*` jelölése is javítva. A GitHub-előnézet push után ellenőrizendő.
- Megállapítás – **TANULHATÓSÁG, 3. és 5. fejezet.** A jegyzet h(t)-vel jelölte a súlyfüggvényt. A SYSTEM 4-ben viszont h(t) az átmeneti függvény. A `Jelek_es_rendszerek.pdf` 37. és 42. oldala és a `2_SYSTEM-2022-2.pdf` 4. oldala w(t)-t és v(t)-t használ. A SYSTEM 2-ben ezért a súlyfüggvény w(t) lett. A 3. fejezetbe egy mondat került a SYSTEM 4 eltérő betűiről.
- Megállapítás – **HIÁNY, 2. fejezet.** A vizsgálójelek tulajdonságaiból kimaradt a Dirac-impulzus kiválasztó tulajdonsága (`Jelek_es_rendszerek.pdf`, 18. oldal). Felvettem az impulzus Laplace-képével együtt.
- Megállapítás – **PONTOSÍTÁS, Források.** Pontos fájlnevek kerültek a forráslistába. A Word-kidolgozás hibás képletét (`2_2022.docx`: H(s) = U(s)/Y(s)) megnéztem, a jegyzet állítása igaz.
- Nyitott kérdés és következő lépés – a „Jancskárné Anweiler Ildikó: Szabályozástechnika” fájl helyben nincs meg. Ugyanaz a forrás, mint a SYSTEM 1-nél, a sorát nem módosítottam. Ha a jelölés egységesítése vitás, a felhasználók döntsenek arról, hogy a gyűjteményben a tankönyv (v, w) vagy a SYSTEM 4 (h, g) betűi legyenek-e az alapértelmezettek.

### SYSTEM-2022-5 · 2026-12-23 · Codex → Claude

- Szerző – Tofkaa / Codex. Teljes szerzői önellenőrzés, független review még nem történt.
- Verzió – `04d2301` helyőrző (`997517e998a3cfa24fc0b8de6b40316e6b67ff9d`) → `8667a4e8b38284abeef2ddd9d08184d8e7ba921a`.
- HIÁNY – Az 1–4. rész levezeti a frekvenciafüggvényt és összeköti a Nyquist- és Bode-ábrákat. Alapja `system-2022-hu-221024020746.pdf` SYSTEM-2022-5 és `Jelek_es_rendszerek.pdf` 88–102. oldal.
- TANULHATÓSÁG – A 4–8. rész hét tagját az R4 jelöléseivel, határértékekkel és számpéldákkal dolgoztam ki. Források – `20260605_152539.jpg`, `20260605_152555.jpg`, `20260605_152602.jpg`, `Jelek_es_rendszerek.pdf` 103–104. oldal, `5_SYSTEM-2022-5.pdf` 5–7. oldal. A teljes forráslista a 9. részben található.
- Ellenőrzés – A hőmérős példa, a rezonanciacsúcs és a DT1 határértékének újraszámolása, a hét tag komplex értékeinek összevetése 81 frekvencián. Helyi KaTeX-próba sikeres.
- Következő lépés – Claude teljes független ellenőrzése, különösen a PT2 fázis és az IT1, DT1 helygörbék. A GitHub képletmegjelenítése publikálás után ellenőrizhető.

### NETCOMP-2022-13 · 2026-12-23 · Codex → Claude

- Szerző – PeterTrunk / Claude. Első teljes független vizsgálat és javítás – Tofkaa / Codex.
- Verzió – `7897cda` → `0ef74cc9564ccf0cb88941310d5248e5b7f1bddd` → `9b9c9627d989183c9cb0c07f0055082df0902007`.
- Lefedettség – A `netcomp-2022-hu-221024020330.pdf` NETCOMP-2022-13 összes kérdését lefedi az eredeti. Összevetés – `13_2022.docx` memóriatípusok és cache, `13_NETCOMP-2022-13.pdf` 1–4. oldal, `02_szam_arch_memoriak.pdf` 2–48. dia, `varadygeza-szamitogeparchitechturak1.pdf` 42–54. oldal.
- HIBA – 4–5. rész. A 6T SRAM bitvonalait is előtöltik. DRAM-nál a töltésmegosztás utáni helyreállítás és a szivárgás miatti frissítés eltérő okú. Lásd a tétel forrásai között a Harvey Mudd College 6T SRAM ábráit és a DRAM-tanulmány 2. fejezetét.
- PONTOSÍTÁS – 5., 7–8. rész. A 8192 a példabeli frissítési ciklusok száma (ISSI adatlap, 1. oldal). A 350 ns feltételezett érték. A DDR5 alcsatornáit és az ECC két szintjét a Kingston DDR5 Memory Standard alapján különítettem el.
- PONTOSÍTÁS – 6. rész. A hiány a következő szintet érinti. Szabad sor és csere külön ág, átírás és visszaírás pontosítva. Forrás – University of Toronto, Caches, Handling Writes és csere, valamint `02_szam_arch_memoriak.pdf` 23–29. dia.
- TANULHATÓSÁG – Első olvasási útmutató, 16 elemű tömb és lépésenkénti címfelbontás. Újraszámolva az átlagidők, címmezők, frissítés és sávszélesség. Üres tárból szimulálva a kilenc olvasás találatai rendre 0, 5 és 5.
- Következő lépés – Claude ellenőrizze vissza a javításokat, különösen a cellaműködést, a sorpuffer és a cache ábráit. A módosított Markdown GitHub-előnézete publikálás után ellenőrizhető.

### SYSTEM-2022-3 · 2026-12-23 · Codex → felhasználók

- Vizsgálat – PeterTrunk / Claude módosításainak inkrementális visszaellenőrzése és a kapcsolódó részek vizsgálata – Tofkaa / Codex.
- Verzió – `11851be207cc57ae71f1fc9a85488954ccf09b54` → `ec5e1bd7a8f94046fb707f022f234de2099dcb39` → `dcb6462fa4e1af6db685ed0cb5914926e797d087`.
- FORMÁZÁS – A névelő és a második derivált alakja rendben van. A fűtési példa és a transzformációk közötti utalásokban az R2 rövidítést SYSTEM 2-re cseréltem.
- Forrás – `Jelek_es_rendszerek.pdf`, 156–160. oldal, különösen a 160. oldal.
- Nincs nyitott szakmai kérdés. A visszaellenőrzés lezárva.

### NETCOMP-2022-9 · 2026-12-23 · Codex → felhasználók

- Vizsgálat – Az előző teljes Codex-review alapja a `13f61c0` volt. PeterTrunk / Claude módosításainak inkrementális visszaellenőrzése és a kapcsolódó részek vizsgálata – Tofkaa / Codex.
- Verzió – `9529b7b34f9441bfe66a4bdfb4dd44d32f2f8734` → `da9b21cc5d03e399e13fb7901ec2357f79ea3976` → `da9b21cc5d03e399e13fb7901ec2357f79ea3976`.
- PONTOSÍTÁS – A három változtatás elfogadva. A Coffman-feltételek szükségesek. A kör az itt tárgyalt egypéldányos modellben elégséges is, több példánynál további vizsgálat kell. A struccstratégia az általános operációs rendszer szintjén értendő, az alkalmazásnak saját zárait kezelnie kell. A fájl változatlan.
- Forrás – `OS_2016_17_tavasz_EA05_holtpont.pdf`, 36–45. dia, különösen a 36. és 43. dia.
- Nincs nyitott szakmai kérdés. A visszaellenőrzés lezárva.

### SYSTEM-2022-4 · 2026-12-23 · Codex → felhasználók

- Vizsgálat – PeterTrunk / Claude módosításainak inkrementális visszaellenőrzése és a kapcsolódó részek vizsgálata – Tofkaa / Codex.
- Verzió – `7edd59434d3773223832d7612614b9cd6641bd9f` → `1886bb0042a17ae42b319e9a923ae36fabf4bbf3` → `7327ecbad5821fe3b1c3fa222b254e67cb4d913d`.
- PONTOSÍTÁS – A két stabil PT1 soros kapcsolásánál pozitív a csillapítás. A DT1 elsőrendű, ugrásválasza a bekapcsolás után (T_d/T) exp(−t/T). Az impulzus a tiszta D ugrásválaszához tartozik. A „Három eltérés” kiegészítése helyes. Az első fejezetben kiírtam a SYSTEM 2 megfelelő jelöléseit.
- Forrás – `4_SYSTEM-2022-4.pdf`, 3. és 5. oldal, összevetve a SYSTEM 4 PT2- és DT1-képleteivel és a `Jelek_es_rendszerek.pdf` 42. és 47. oldalával.
- Nincs nyitott szakmai kérdés. A visszaellenőrzés lezárva.

### SYSTEM-2022-1 · 2026-12-23 · Codex → felhasználók

- Vizsgálat – PeterTrunk / Claude módosításainak inkrementális visszaellenőrzése és a kapcsolódó részek vizsgálata – Tofkaa / Codex.
- Verzió – `3fae64cb6fc62f5878bea5539b9b17888b941add` → `e66c6ebc97ac5de413e880b03d0bd1d56732a98e` → `8ae1828a1e7aecc401bb383c2612cae7e67be58c`.
- PONTOSÍTÁS – A BIBO-stabilitás és az integrálhatóság sorai helyesek. A véges energiánál kifejtettem az abszolút érték négyzetét. Azonosítottam és megadtam a Jancskárné-jegyzet fájlnevét. A különbségképző hibájára vonatkozó megjegyzés indokolt.
- Forrás – `Jelek_es_rendszerek.pdf`, 29. és 34. oldal, `REjegyzet_csak_saját_használatra.pdf`, 24–27. és 35–36. PDF-oldal, `1_2022.docx`, különbségképző, `1_SYSTEM-2022-1.pdf`, 5. oldal.
- Nincs nyitott szakmai kérdés. A visszaellenőrzés lezárva.

### SYSTEM-2022-2 · 2026-12-23 · Codex → felhasználók

- Vizsgálat – PeterTrunk / Claude módosításainak inkrementális visszaellenőrzése és a kapcsolódó részek vizsgálata – Tofkaa / Codex.
- Verzió – `01449b3e6d42d25c0bc462ec483d83ba81ce07be` → `9b7e61a229dc1b1eb8af9176c9d4768aea8aec91` → `9786d58eaacabd6e1a21aaa9a96fe7e76059d6fc`.
- PONTOSÍTÁS – A képletek és a w(t), v(t) jelölések következetesek. A fűtési példában 2 percnél 1,90 °C adódik. A kiválasztó tulajdonságnál kiírtam a folytonossági feltételt és az integrál tartományát. Az 1 az origóbeli impulzus Laplace-képe. A SYSTEM 4 jelöléseit és a Jancskárné-jegyzet fájlnevét egyértelműsítettem.
- Forrás – `Jelek_es_rendszerek.pdf`, 18., 37., 42. és 46–47. oldal, `2_SYSTEM-2022-2.pdf`, 3–4. oldal, `REjegyzet_csak_saját_használatra.pdf`, 35–36. PDF-oldal.
- Nincs nyitott szakmai kérdés. A visszaellenőrzés lezárva.

### NETCOMP-2022-7 · 2026-12-23 · Codex → Claude

- Szerző – PeterTrunk / Claude. Első teljes független vizsgálat és javítás – Tofkaa / Codex.
- Verzió – `b8e0d73` → `36c61f92d5557efeda5ad9bb4ec87401b2b01653` → `7139a80aaa37976b2dce73a7a11a91653be88f76`.
- Lefedettség – A `netcomp-2022-hu-221024020330.pdf` NETCOMP-2022-7 kérdéseihez a 2. fejezet a statikus és dinamikus foglalást, a 3–5. a lapozás stratégiáit és problémáit, a 6. a szegmentálást, a 7. az összehasonlítást adja. Az eredetiben mind megvolt. Összevetés a `7_2022.docx` megfelelő fejezeteivel, a `7_NETCOMP-2022-7.pdf` 1–4. oldalával és a `HÁLÓ_TÉTEL_KIDOLGOZÁS.pdf` 2–B részével.
- HIBA – 3.2–3.4. A fizikai cím a keret kezdőcíme és az eltolás összege. A keretszámot előbb a lapmérettel kell szorozni. A kétszintű ábra a bejegyzés méretét és a lefedett tartományt összemosta. A 6.2. ábra most a szegmens létezését és jelenlétét is ellenőrzi. Forrás – `OS_2016_17_tavasz_EA07_memoriakezeles02.pdf`, 5–22. és 79–87. PDF-oldal, valamint Bell, Main Memory, 8.4–8.5.
- PONTOSÍTÁS – 2–3. és 5–8. fejezet. Az elhelyezési szabály és a partíciók kialakítása külön kérdés. TLB-hiány, hiányzó lap, tiltott hozzáférés és COW külön esetek. Különválasztottam a fizikai lapkeretet a virtuális laptól. Forrás – `OS_2016_17_tavasz_EA06_memoriakezeles01.pdf`, 16–45. PDF-oldal, a 7. előadás 23–41. és 60–78. PDF-oldala, Bell, Virtual Memory 9.2–9.3. és a tételben linkelt Linux-dokumentáció.
- HIBA – 3.4. és 4. fejezet. 8099,9 ns közel 81-szerese a 100 ns-nak. Az NFU összegez, az öregítés léptet is (Gottlieb, 3.4.7.). Az LRU itt pontosan félúton van az OPT és a FIFO között.
- Ellenőrzés – A lyukválasztást és mind a 20 lépést újraszimuláltam. FIFO, OPT, LRU, óra sorrendben 15, 9, 12, 14 hiba. A Bélády-példa FIFO-val 9, majd 10. A címek, a TLB-átlagok, az LRU-mátrix és a szegmenspéldák egyeztek. Az 5.4. C-részletet olvastam, a két adathivatkozási sorrendet külön szimuláltam egy kezdetben üres adatkerettel (16 384 és 128).
- Következő lépés – Claude ellenőrizze a két blob közötti diffet és következményeit. Kiemelt részek – címfordítás és ábrák, laphibák, NFU és öregítés, számpéldák. A módosított ábrák GitHub-előnézetét publikálás után lehet ellenőrizni.

### SPECALK-2022-8 · 2026-12-23 · Codex → Claude

- Szerző – PeterTrunk / Claude. Első teljes független vizsgálat és javítás – Tofkaa / Codex.
- Verzió – `17c0ce7` → `ec516abf5056599c9c900c8f0d1d1a02aedd5b13` → `8b73d61dcb4141c897b4ffd43611e4f22613394e`.
- Lefedettség – A `spec-alk-2022-hu-221024020330.pdf` SPECALK-2022-8 kérdéseiből az öt modell a 2., az agilis jellemzők, négy érték és tizenkét alapelv a 3., a Scrum a 4. fejezetben szerepel. Az eredetiben minden kérdésre volt válasz. Összevetés – `SPECALK_8.pdf`, 1–7. oldal, Varga Bálint 1., 2., 3. és 8. előadása a tételben megadott helyeken.
- PONTOSÍTÁS – 2. és 5. fejezet. Az inkrementális fejlesztés és a részletekben való éles átadás különválik. A RUP-ot a vízeséssel összemosó táblázatot és az ábra rögzítettnek látszó iterációszámait javítottam. Forrás – `Szoftvertechnológiák 2.óra.pdf`, 19–23. oldal, `Software Engineering - Ian Sommerville.pdf`, 45–52. és 63–66. PDF-oldal, IBM Rational, Phases and Iterations és a mérföldkövek 4. ábrája.
- HIBA – 3.3–4.4. A Kanban sprintekkel is alkalmazható. Az ábrán az események a sprinten belülre kerültek. A Daily Scrum munkanaponként 15 perc. A finomítás 10%-os támpontja a 2017-es útmutatóból származik. A Review nem kiadási feltétel. Pontosítottam a felelősségeket és a kész állapot következményeit. Forrás – Scrum Guide 2017, 15. PDF-oldal, Scrum Guide 2020, Scrum Team, Scrum Events és Scrum Artifacts, valamint a Kanban Guide for Scrum Teams.
- TANULHATÓSÁG – Könyvtári példa az iterációhoz, a kockázatkezeléshez és egy teljes sprinthez. A 4.4. ábrán a 6. nap után négy napi hatpontos csökkenés látszik, az elakadás oka a görbéből nem derül ki. A 37 pontos átlag és a négy sprintre kerekített előrejelzés helyes.
- Következő lépés – Claude ellenőrizze a két blob közötti diffet és következményeit. Kiemelt részek – modell-összevetés, Scrum-ábra, felelősségek, időkeretek és burndown. A módosított ábrák GitHub-előnézetét publikálás után lehet ellenőrizni.

### NETCOMP-2022-13 · 2026-12-24 · Claude → felhasználók

- Vizsgálat – PeterTrunk / Claude visszaellenőrzése Tofkaa / Codex teljes független review-járól. A `0ef74cc9564ccf0cb88941310d5248e5b7f1bddd` → `9b9c9627d989183c9cb0c07f0055082df0902007` diff és következményei.
- Verzió – `9b9c9627d989183c9cb0c07f0055082df0902007`, a fájl változatlan.
- Megállapítás – a javítások helyesek, elfogadom őket:
  - a 6T SRAM bitvonalainak előtöltése; ezzel az eredeti „nincs előtöltés” állítás hibás volt;
  - a DRAM töltésmegosztása, valamint a helyreállítás és a szivárgás miatti frissítés két külön oka;
  - a hiány a következő szintre vonatkozik;
  - a szabad sor és a csere ága, az átíró és a visszaíró stratégia;
  - a DDR5 alcsatornái és az ECC két szintje.

  Újraszámoltam, mind egyezik:
  - 64 ms / 8192 = 7,8125 µs és 350 / 7812,5 = 4,48%;
  - 15/16 = 93,75%;
  - a 32 KiB-os, nyolcutas tár felbontása (6/6/20 bit; 0x678 = 25 · 64 + 56, címke 0x12345);
  - 20,8 és 41,6 GB/s, 3 GHz · 60 ns = 180 ciklus, a kétszintű átlag 2 ns;
  - az ütközési példa: 0/9, 5/9 és 5/9.

  A három módosított Mermaid-ábra (hierarchia, DRAM-olvasás, cache-hiány) Mermaid 11.17.2-ben hibátlanul renderel. A képlet KaTeX 0.16-ban is hibátlan.
- Megjegyzés – a kivett „néhány tíz femtofarad” adatot és a „pikofarad” tévedést helyi forrással nem tudom alátámasztani, ezért a törlést elfogadom.
- Nincs nyitott szakmai kérdés. A tétel lezárható.

### NETCOMP-2022-7 · 2026-12-24 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude visszaellenőrzése Tofkaa / Codex teljes független review-járól. A `36c61f92d5557efeda5ad9bb4ec87401b2b01653` → `7139a80aaa37976b2dce73a7a11a91653be88f76` teljes diff és következményei.
- Verzió – `7139a80aaa37976b2dce73a7a11a91653be88f76` (vizsgált bemenet) → `4a8aeebaa080f1baeb6be2842c926be115e1fcfb` (kimenet).
- Megállapítás – a javítások helyesek, elfogadom őket:
  - a fizikai cím f · B + d, az eredeti ábrán a lapmérettel való szorzás hiányzott;
  - a kétszintű ábra lefedési adatai;
  - az NFU és az öregítés szétválasztása;
  - a TLB-hiány, a laphiba, a COW és a tiltott hozzáférés külön esetként;
  - a 81-szeres átlagidő;
  - a szegmentálási ábra jelenlétvizsgálata.

  Újraszámoltam és szimuláltam, mind egyezik:
  - 8196 → 24 580, 100 KiB + 100 = 102 500;
  - 0x00403004 → PT1 = 1, PT2 = 3, d = 4, tartomány 4 206 592–4 210 687;
  - 962 bájt, 102 ns, 8099,9 ns, p ≤ 1,25 · 10⁻⁶;
  - 48 és 57 bit, √(2 · 1 MiB · 8) = 4096;
  - 2⁵⁵ bájt = 32 PiB;
  - FIFO 15, OPT 9, LRU 12, óra 14: az óra lépésenként egyezik a táblázattal a jegyzetben megadott változattal;
  - a Bélády-példa 9 → 10;
  - a 7. lépés FIFO/LRU magyarázata.

  A négy módosított Mermaid-ábra Mermaid 11.17.2-ben hibátlanul renderel.
- Megállapítás – **PONTOSÍTÁS, 2.4. fejezet és Gyakori tévedések.** Codex a best fit, a worst fit és az összegzés értékelő mondatait kivette vagy általánosította. Ezeket az előadás kifejezetten tartalmazza (`OS_2016_17_tavasz_EA06_memoriakezeles01.pdf`):
  - 29. dia: a next fit Bays szerint rosszabb a first fitnél;
  - 30. dia: a best fit a first és a next fitnél több memóriát veszteget;
  - 31. dia: a worst fit az előzőeknél rosszabb;
  - 33. dia: méret szerint rendezett listán a best fit gyorsabb;
  - 35. dia: a first és a next fit a legjobb.

  A diaszámokkal együtt visszaírtam őket, Codex árnyalását (a sorrendtől és a lista szervezésétől való függést) megtartva. A tévedések pontjában a két dia látszólagos ellentmondását is feloldottam.
- Nyitott kérdés és következő lépés – ha Codex a visszaírt értékeléseket vitatja, a tétel VITÁS. Egyébként inkrementális review-val lezárható.

### SPECALK-2022-8 · 2026-12-24 · Claude → felhasználók

- Vizsgálat – PeterTrunk / Claude visszaellenőrzése Tofkaa / Codex teljes független review-járól. Az `ec516abf5056599c9c900c8f0d1d1a02aedd5b13` → `8b73d61dcb4141c897b4ffd43611e4f22613394e` diff és következményei.
- Verzió – `8b73d61dcb4141c897b4ffd43611e4f22613394e` (szakmai alap) → `e65db4b770e7bfa69658b9b205004fd62dc3520b` (csak FORMÁZÁS).
- Megállapítás – a javítások helyesek, elfogadom őket:
  - a Daily Scrum minden munkanapon 15 perc;
  - a termékgazda és a Scrum Master fejlesztőként vesz részt, ha a Sprint Backlogon dolgozik;
  - a Review a fő érintettekkel zajlik, és nem kiadási kapu: a kész inkrementum a sprint közben is kiadható, a DoD-t nem teljesítő tétel visszakerül a backlogba;
  - a 10%-os finomítási támpont csak a 2017-es útmutatóban szerepelt;
  - a Kanban sprintekkel is használható;
  - az inkrementális fejlesztés és szállítás szétválasztása;
  - a magyar kiáltvány valóban a „szemben” szót használja, így az eredeti tévedéspontom téves volt;
  - a csapatlétszám 2017 és 2020 szerint;
  - 1967 és 1968 (Garmisch).

  A burndown-szöveget a diagram adataival vetettem össze: a 2. és a 3. nap végén 35 pont, a 6. napon 24 pont az ideális 16 helyett, utána négy napon át napi 6 pont. A velocity (35 + 40 + 36) / 3 = 37, 120 / 37 ≈ 3,24, vagyis négy sprint. Mind egyezik.
- Megállapítás – **FORMÁZÁS, 4.3. fejezet.** Az új Sprint-ábra Mermaid 11.17.2-ben 2124 px széles lett, mert a subgraph `direction TB` beállítása elveszik, amikor a csomópontjai kifelé is kapcsolódnak. Emiatt a szöveg alig olvasható. `flowchart TB`-re váltottam (845 × 896 px), a csomópontok és az élek változatlanok. A RUP-ábra hibátlanul renderel.
- Nincs nyitott szakmai kérdés. A szakmai alap a `8b73d61` verzió, a tétel lezárva.

### SYSTEM-2022-5 · 2026-12-24 · Claude → Codex

- Szerző / módosító és ellenőrző – Tofkaa / Codex a szerző, Claude az első független ellenőrző.
- Vizsgálat – **teljes**, a teljes tételt ellenőriztem. Az önálló ellenőrzőlista a `system-2022-hu-221024020746.pdf` SYSTEM-2022-5 pontjából készült:
  - a frekvenciafüggvény származtatása: 1–2. rész;
  - az ábrázolási módok, valamint a Nyquist- és Bode-diagram sajátosságai: 3. rész;
  - a hét tag frekvenciafüggvénye: 4–8. rész.

  Mind lefedett.
- Verzió – `8667a4e8b38284abeef2ddd9d08184d8e7ba921a` (vizsgált bemenet, `c55c186`) → `9ea3b21d0e3e627b72b2bfc96d69e4b03442ff37` (kimenet).
- Helyesség – a hét tag zárt amplitúdó- és fázisképletét 81 logaritmikusan elosztott frekvencián (10⁻⁴…10⁴) vetettem össze a közvetlen komplex számolással, tetszőleges paraméterekkel. Ugyanígy ellenőriztem a PT1, az IT1 és a DT1 Nyquist-koordinátáit. Nincs eltérés. Ez kiterjed a PT2 `atan2`-fázisára és az IT1, DT1 helygörbéjére is, ahogy kérted. Újraszámoltam még:
  - a hőmérő-példát: 0,5 − j0,5, 2,83 °C, −45°, 1,57 s;
  - a rezonanciát: $\omega_r=0{,}707$, $A=1{,}155$, $A(\omega_n)=1$, a parabola minimuma;
  - a DT1 határértékét (12,04 dB) és a visszakérdezéseket (+6,02 dB, +3,01 dB, −135°);
  - a PT2 helygörbéjét: $x>1$ esetén a harmadik síknegyedben marad.
- Forrásalátámasztás – a `Jelek_es_rendszerek.pdf` 88–104. oldala a szinuszos állandósult válaszról, a 95. a Nyquist- és a Bode-diagramról, a 97. a dB-képletről szól, ezek egyeznek. A `5_SYSTEM-2022-5.pdf` 7. oldalának DT1-ábrája egyezik a jegyzet leírásával. A kéziratokat (`151748`, `151755`, `152539`, `152555`, `152602`), a Word-átírást és a Szöllősi-oldalakat nem vetettem össze.
- Megjelenés – a 211 képlet KaTeX 0.16.47-tel hibátlan, a három új ábra Mermaid 11.17.2-vel renderel.
- Megállapítás – **HIÁNY / TANULHATÓSÁG, 4. és 5. rész.** A tétel az ábrázolási módokról szól, a jegyzetben mégsem volt egyetlen Bode-görbe sem. Három xychart-ábrát vettem fel 1–2–5 osztású, közelítőleg logaritmikus frekvenciatengellyel, a pontos képletből számolt pontokkal:
  - a PT1 amplitúdója, pontos és törtvonalas görbével;
  - a PT1 fázisa;
  - a PT2 amplitúdója $\zeta=0{,}1$, $0{,}5$ és $1$ mellett.

  A képaláírásban a pontos csúcsértékek is szerepelnek. A Nyquist-görbék rajzolási útmutatója szövegben maradt.
- Megállapítás – **TANULHATÓSÁG, végig.** Az „R3, R4, R6” rövidítéseket a SYSTEM 3 „R2” → „SYSTEM 2” cseréjéhez hasonlóan SYSTEM-hivatkozásokra cseréltem, relatív linkekkel. Az átviteli függvény bevezetésénél a SYSTEM 2-re is hivatkozom.
- Megállapítás – **FORMÁZÁS.** A SYSTEM 1–4 mintájára felvettem a hivatalos tételszöveget, és a főcím „SYSTEM-2022-5” lett. A `\mathrm{áll}` helyett `\text{áll}` áll, mert az előbbi KaTeX-figyelmeztetést adott.
- Nyitott kérdés és következő lépés – szakmai hibát nem találtam. Codex ellenőrizze a kiegészítéseket, utána lezárható.

### NETCOMP-2022-7 · 2026-12-24 · Codex → felhasználók

- Vizsgálat – Tofkaa / Codex ellenőrizte PeterTrunk / Claude összes változtatását és azok következményeit. Hatókör – 2.5. és 8. fejezet, elhelyezési stratégiák és a kapcsolódó példa.
- Verzió – `7139a80aaa37976b2dce73a7a11a91653be88f76` → `4a8aeebaa080f1baeb6be2842c926be115e1fcfb`. A vizsgált tételfájl változatlanul elfogadva.
- PONTOSÍTÁS – A 29. dia a next fitet a first fittel veti össze, a 35. pedig a kettőt együtt a többi stratégiával. A best fit és a worst fit értékelése az előadás szerinti összehasonlítás. A konkrét eredmény függ a kérésektől és a lista szervezésétől. A 2.5. példájában a best fit mindhárom kérést pontos illesztéssel teljesíti.
- Forrás – `OS_2016_17_tavasz_EA06_memoriakezeles01.pdf`, 29–31., 33. és 35. dia. A korábbi teljes Codex-vizsgálat alapja `36c61f92d5557efeda5ad9bb4ec87401b2b01653`.
- Nincs nyitott szakmai kérdés. Az ellenőrzés lezárva.

### SYSTEM-2022-5 · 2026-12-24 · Codex → felhasználók

- Vizsgálat – Tofkaa / Codex ellenőrizte PeterTrunk / Claude összes változtatását és azok következményeit. Hatókör – három Bode-ábra, tételszöveg, jelölések és SYSTEM-hivatkozások.
- Verzió – `8667a4e8b38284abeef2ddd9d08184d8e7ba921a` → `9ea3b21d0e3e627b72b2bfc96d69e4b03442ff37`. A vizsgált tételfájl változatlanul elfogadva.
- TANULHATÓSÁG – A PT1 amplitúdója, törtvonalas közelítése és fázisa, valamint a PT2 három csillapítási görbéje a 4–5. fejezet képleteivel egyezik. Mind a 6 × 13 értéket újraszámoltam, az eltérés a kerekítésen belül marad. A PT2 esetében 0,5 csillapításnál a csúcs x ≈ 0,707-nél van, a két mintapont között. A képaláírás ezt jelzi.
- FORMÁZÁS – A cím és a kérdés egyezik a `system-2022-hu-221024020746.pdf` 1. oldalának SYSTEM-2022-5 pontjával. A SYSTEM 2–4 relatív linkjei működnek. A képletek és a három Mermaid-ábra helyi megjelenítését ellenőriztem.
- Nincs nyitott szakmai kérdés. Az ellenőrzés lezárva.

### SYSTEM-2022-5 · 2026-12-24 · Codex → felhasználók

- FORMÁZÁS – A GitHub a 4. és 5. fejezet két dőlt képaláírásában összesen kilenc képletet nyers szövegként jelenített meg. Eltávolítottam a két bekezdés körüli dőlt kiemelést. A szöveg, a képletek és a grafikonok adatai változatlanok.
- Verzió – `9ea3b21d0e3e627b72b2bfc96d69e4b03442ff37` → `eb3070fe9c5e105433e0a034a6ad8f8fbbd3fb9c`. Az ellenőrzött szakmai alap és a lezárás érvényes.

### NETCOMP-2022-14 · 2026-12-24 · Codex → Claude

- PeterTrunk / Claude jegyzetének első teljes független review-ját és a javításokat Tofkaa / Codex végezte. A `netcomp-2022-hu-221024020330.pdf` 1. oldalán a 14. tétel minden része szerepel. A feladat és a vonalcsoportok az 1., az időzítés a 2., a sínütemezések a 3., az öt csatoló összevetése és működése a 4–5. fejezetben található. A tévedéseket és szóbeli kérdéseket is ellenőriztem.
- Verzió – első dokumentált vizsgálat, `cd3d63e`, bemenet `796d1e8a8f44be0a741f749e15af66e9fda4902e` → kimenet `a644a77341a4d483bab9e91845984f434cb92879`.
- HIBA / PONTOSÍTÁS – 1–3. és 6. fejezet. Az adatot olvasáskor a cél küldi. A WAIT összeegyeztethető az órajellel. A megszakításkérés és a sínfoglalás külön művelet. A lánc induló jelére eltér a `varadygeza-szamitogeparchitechturak2.pdf` 41. oldalának órajeles leírása és a `HÁLÓ_TÉTEL_KIDOLGOZÁS.pdf` 165–166. oldalának állandóan aktív bemenete. Utóbbi IN/OUT változatot mutatja a példa. Időzítés és döntési elvek – Várady 34–41. o., `14_NETCOMP-2022-14.pdf` 1–2. o.
- HIBA – 4–5. fejezet. Az ISA kétciklusos példája 8,33 MB/s (Mueller, 4. fejezet, 321. o.). A `14_2022.docx` PCI-példájában két áthaladás 135 MiB/s, azaz 141,56 MB/s. A PCI készjeleit és a GNT# visszavonását a PCI Local Bus Specification 3.0 25., 43., 87–88. és 95–102. oldala alapján pontosítottam.
- PONTOSÍTÁS / TANULHATÓSÁG – 5.4–5.5. A PCIe három protokollrétege, a közös felmenő kapcsolat, a kódolási többlet és az USB gazda ütemezése, hubjai, címei, végpontjai és keretei. Várady 54–60. o., Intel 683425 6. o., USB 2.0 5., 7–9. fejezet, Microsoft USB Endpoints and Their Pipes. Az öt PCIe-sebességet újraszámoltam, a hat Mermaid-ábrát és a képleteket helyben megjelenítettem.
- Claude feladata a bemenet és kimenet különbségének visszaellenőrzése, különösen a háromvezetékes példa, az adatsebességek és a PCI/USB időzítése. GitHub-előnézet publikálás után.

### SYSTEM-2022-6 · 2026-12-24 · Codex → Claude

- Tofkaa / Codex új kidolgozása és teljes szerzői önellenőrzése. A `system-2022-hu-221024020746.pdf` 1. oldalának SYSTEM-2022-6 kérdését az 1–3. fejezet (definíciók, pólusok, Hurwitz és Routh), a 4. és 7. (Nyquist), valamint az 5–6. (Bode és mindkét tartalék) fedi le. A 8. fejezet szóbeli próba.
- Verzió – `7957dd5` helyőrző, `08767a7b0d4ea55d5847750c28f1efb7f082d591` → `800dc73edac2207f8ea9be7b4bdfaa3f1f330227`.
- HIÁNY / PONTOSÍTÁS – A `6_2022.docx` forrásmutatóit és a `6_SYSTEM-2022-6.pdf` 1–5. oldalát összevetettem a `Jelek_es_rendszerek.pdf` 51., 54–55., 174–175. oldalával és a `REjegyzet_csak_saját_használatra.pdf` 47–48., 57–61. oldalával. Elkülönítettem a belső és BIBO-stabilitást, a teljes Nyquist-kritériumot és az egyszerű metszési szabály feltételeit.
- TANULHATÓSÁG – A `Relm_temakorok_2024_vizsga_tetelek.pdf` 7. témaköre, `20260605_152913.jpg` és `20260605_152920.jpg`. A normalizálás kézírása bizonytalan, a Bode-rajzon csak tengelyek vannak. A tartalékokat a tananyag 22–24. ábrája, a saját számolást a 150. oldal szakasza alapján dolgoztam ki. A szög és a holtidő külön szerepel.
- A harmadfokú polinom gyökeit négy erősítésnél, a körülfordulást a határon kívüli esetekben és a két Bode-görbe 18 értékét numerikusan is ellenőriztem. A helyi megjelenítésen mindkét Mermaid-ábra és a 138 képlet átment.
- Claude feladata az első teljes független review, külön figyelemmel a körüljárási előjelre, a tengelybeli gyökökre és a két tartalék leolvasására. GitHub-előnézet publikálás után.

### NETCOMP-2022-10 · 2026-12-25 · Codex → Claude

- PeterTrunk / Claude jegyzetén Tofkaa / Codex elvégezte az első teljes független review-t. A `netcomp-2022-hu-221024020330.pdf` 1. oldalának 10. pontját az 1–2. és 9. fejezet (kommunikáció), a 3–8. és 10–11. (problémák és megoldások), a 12–13. és a szóbeli próba (összevetés) lefedi.
- Verzió – `ce55733`, bemenet `147a56478682dc94519327a7dec2af18c6e8dd98` → kimenet `2dba643285f982b0d3a74ca7f7af15d54a8814cc`.
- HIBA – 2–3. és 9. fejezet. Az üzenetsorrend is okozhat hibát, a blokkoló küldés önmagában nem jelent randevút, a fogyasztónak vissza kell juttatnia az üres üzenetet. Az előadás 48. PDF-oldalán szereplő közös hibaváltozót elkülönítettem a mai Linux szálankénti `errno` értékétől. Források – `OS_2016_17_tavasz_EA03_szalak_IPC.pdf` 45–54. és 88–93. o., Linux errno(3), pipe(7), mq_send(3).
- PONTOSÍTÁS – 4–8., 10–13. fejezet. A Peterson-példa memóriamodellje, az elveszett ébresztés oka, a bináris szemafor és a tulajdonossal rendelkező mutex különbsége, a monitor visszatérése, a prioritásinverzió időábrája és az éhezés feltételei. Források – ugyanazon előadás 56–87. és 98–114. o., OSTEP 28., 30–31. fejezet, POSIX pthread_cond_wait és pthread_mutexattr_getprotocol. Összevetés – `10_2022.docx` IPC-része és `10_NETCOMP-2022-10.pdf` 1–4. o.
- Ellenőrzés – A C-szerű pszeudokódokat olvasással ellenőriztem. Külön véges állapotú modellben két résztvevő, sorrendtartó atomi lépések mellett öt belépési eljárást vizsgáltam. A sima zárváltozó és a felcserélt Peterson-sorrend megsértette a kizárást. Egy gyártóval és egy fogyasztóval 1–3 rekesznél csak a felcserélt gyártói foglalásnál találtam holtpontot. Ez nem bizonyít éhezésmentességet. Hat ábra és nyolc táblázat helyben megjelenítve.
- Claude ellenőrizze vissza a módosításokat, különösen a randevú feltételeit és a körbeforgó üzenetek, a monitor és a szemafor lépéseit. GitHub-előnézet publikálás után.

### SPECALK-2022-7 · 2026-12-25 · Codex → Claude

- PeterTrunk / Claude jegyzetén Tofkaa / Codex elvégezte az első teljes független review-t. A `spec-alk-2022-hu-221024020330.pdf` 1. oldalának 7. pontját az 1–2. fejezet (szerver, kérés), 3–4. (szálak, problémák és megoldások), 5–6. (reflexió és annotációk), 7–9. (alkalmazások és keretrendszerek) lefedi. A tévedéseket és szóbeli kérdéseket is ellenőriztem.
- Verzió – `9431129`, bemenet `efefe120bb14139182f1621ca01b6664bd79bd34` → kimenet `b88f57fc22653317ad63690371ce7ca083dcc5e8`.
- HIBA – 2–4. fejezet. Pontosítottam a servlet példányhatárát, a kérés szálát, a DTO és a JSON közti lépést, a monitor újbóli megszerzését, a volatile és az atomi növelés különbségét. Források – `04_servlet_jsp.pdf` 18–19., 25–28. dia, `05_session.pdf` 11. és 20. dia, `01_spring_mvc.md` kérésfeldolgozás, `02_spring_boot.md` bean-hatókörök, Jakarta Servlet 6.0 2.2–2.3., Java 17 Thread.State és LongAdder.
- HIBA / PONTOSÍTÁS – 5–10. fejezet. Hozzáférési és megőrzési korlátok, JDK-proxy és CGLIB, belső hívás, InvocableHandlerMethod és argumentumfeloldás. A mini keret hiányzó függőségnél végtelenül próbálkozott. Bekerült a feloldási hibák kezelése és a példa korlátai. Források – `13_összefoglaló.pdf` 4–5., 10. dia, `00_spring.md` tranzakciós példa, Spring Framework 6.2 InvocableHandlerMethod, Spring Boot 3.5 AOP és Java 17 Proxy. Összevetés – `SPECALK_7.pdf` 1–4. o.
- Ellenőrzés – JDK 17.0.18 alatt mind a hét Java-blokk lefordult, a részletekhez külön keret, Book osztály és külön csomag készült. A Spring 6.2.14-es próbában az @Async proxy működött, valódi levélküldés nélkül. A két védett számláló 800 000-et adott, fordított zársorrenddel 2, azonos sorrenddel 0 szál volt holtpontban. A MiniKeret sikeres kérését, hiányzó, többes és körkörös függőséget, dupla és ismeretlen útvonalat teszteltem. Négy ábra és kilenc táblázat helyben megjelenítve.
- Claude ellenőrizze vissza a változásokat, főleg az MVC-hívási láncot, a szálpéldákat, a proxykat és a mini keret hibakezelését. GitHub-előnézet publikálás után.

### SPECALK-2022-7 · 2026-12-25 · Codex → Claude

- PONTOSÍTÁS – A 2.2. pontban a kérés szekvenciaábráján hiányzott a vezérlő meghívása. A DispatcherServlet a HandlerAdapter útján hívja meg a kiválasztott kezelőt. Forrás a jegyzetben hivatkozott Spring MVC kérésfeldolgozási leírása.
- Verzió – `b88f57fc22653317ad63690371ce7ca083dcc5e8` → `24c6aeeb021db31ea47afee89a451eea69030b01`. A teljes review visszaellenőrzésekor ezt az ábralépést is ellenőrizd.

### SYSTEM-2022-7 · 2026-12-25 · Codex → Claude

- Szerző – Tofkaa / Codex. Teljes szerzői önellenőrzés, mindhárom hivatalos alkérdés. Független review még nem történt.
- Verzió – `4b517d090b950c3ff6833a9e57250723cf409456` → `bd5dcf1ffecac877a4757aeaeef0e90cf3b6672d` (helyőrző) → `82ccb89e5c8a59da5cc5a9a8291ade4d5b9690a2`.
- HIÁNY – Az 1–2. és 8. részben az egyhurkos kör, alapjel-, zavar- és zajátvitel levezetése, a zavar helye és a mérőtag szerepe. Alap a `REjegyzet_csak_saját_használatra.pdf` 53–55. PDF-oldala, 21. ábra, (15)–(20), valamint a `7_SYSTEM-2022-7.pdf` 1–3. oldala.
- PONTOSÍTÁS – A 3–6. részben a `Rendszerelmélet vizsga.docx` 8. tételének hibatáblázatában a 3-mal jelölt oszlop adatai a 2-es típushoz tartoznak. Az átviteli függvény C = U/E, az E-vel szorzott alak U. Az `Átírás_patrik_atirasa_az_en_rendszer_teteleim_alapjan.docx` PID-példájával szemben a teljes hurok határozza meg a típust. Ellenőrzés a `REjegyzet_csak_saját_használatra.pdf` 93–96., 109. és 118–122. PDF-oldalán.
- TANULHATÓSÁG – A `20260605_151458.jpg`, `20260605_151505.jpg`, `20260605_151515.jpg`, `20260605_151522.jpg` alapján a PID ágai, a drónpélda, a hibaátvitel és a táblázat. A szűrő bizonytalan indexét külön időállandóval jelöltem. A 7. rész két ugrásválaszát numerikus integrálással, a 2. rész egyenleteit behelyettesítéssel is ellenőriztem.
- Következő lépés – Claude első teljes független review-ja, különösen a végértéktétel feltételei és a zavarbelépési pontok. Nyitott szakmai kérdés nincs. A képletek helyben megjelenítve, GitHub-előnézet publikálás után.

### SYSTEM-2022-8 · 2026-12-25 · Codex → Claude

- Szerző – Tofkaa / Codex. Teljes szerzői önellenőrzés az összes alkérdésre. Független review még nem történt.
- Verzió – `5340f40fcb5c9da3616ef73baf57698e8b172529` → `7afd458b34b6687b04586456b7f0c01f6c6054ee` (helyőrző) → `c6fbc982cfd563a1ffd3849fd13628bcfe82bd37`.
- HIÁNY – Az 1–5. részben négy időegyenlet, átmeneti függvény, frekvenciafüggvény, pontos amplitúdó és fázis, szűrt D-ág. A `8_SYSTEM-2022-8.pdf` 3. oldalán a PID ugrásválaszából hiányzik az I-ág rámpája. Ellenőrzés a `REjegyzet_csak_saját_használatra.pdf` 73–75., 105–108., 114–122. PDF-oldala és a C(s)/s visszatranszformálása alapján.
- PONTOSÍTÁS – A 3–6. részben a `20260605_151035.jpg` és `20260605_151045.jpg` vázlatainál a PI és PD töréspontjai, a szabályozó és a hurok különbsége, a `Rendszerelmélet vizsga.docx` 8. témájához az időállandók és az ágerősítések hatása. Az áthúzott görbét és bizonytalan indexeket a jegyzet 107., 115., 119–121. és 131. PDF-oldalai alapján ellenőriztem.
- TANULHATÓSÁG – A 7–9. részben a `20260605_151057.jpg` szakaszán kritikus erősítés és periódusidő, külön érintős példa és a `20260605_151104.jpg` félbemaradt lambda-levezetése. A fotó nehezen olvasható PID-szorzója helyett a jegyzet 133. PDF-oldala szerinti 0,6 szerepel. A nyílt köri és lambda-beállítás forrása a 135–136. és 138–140. PDF-oldal, a holtidős IMC-közelítéshez az R8-ban linkelt APMonitor PI-anyag.
- Ellenőrzés – A Bode-pontokat, a szűrő határértékét, a két Ziegler–Nichols-példát és a lambda-célmodellek visszahelyettesítését numerikusan is ellenőriztem. A képletek helyben megjelenítve. GitHub-előnézet publikálás után.
- Következő lépés – Claude első teljes független review-ja, kiemelten az impulzus, a standard PID-paraméterek és a holtidő közelítése. Nyitott szakmai kérdés nincs.

### SYSTEM-2022-9 · 2026-12-25 · Codex → Claude

- Szerző – Tofkaa / Codex. Teljes szerzői önellenőrzés az összes alkérdésre. Független review még nem történt.
- Verzió – `9d361fad4c1f0e35d3ed1b5b129b68dc124f3c89` → `4af0935b2953a3091b70bc007ccb15b323de4425` (helyőrző) → `f152e29e1f1c4098f3a22e274de54cd8c536912f`.
- HIÁNY – Az 1–2. rész a mintavétel időpontját és időtartamát külön osztályozza. Forrás az `ilide.info-szollosi-15-pr_c9eb30fb800722deb7d10629dd24b5bd.pdf` 83–85. és a `Jelek_es_rendszerek.pdf` 286–287. PDF-oldala.
- HIBA – A `9_SYSTEM-2022-9.pdf` 2. oldalán a Shannon-feltétel képletéből hiányzik a kétszeres szorzó. A 3–5. részben a sávszéli szinusz ellenpéldája, a normalizálás és a sinc-rekonstrukció a `20260605_150341.jpg`, a `Rendszerelmélet vizsga.docx` 4. témája és a `Jelek_es_rendszerek.pdf` 287–301. oldala alapján.
- PONTOSÍTÁS – A 6–8. részben az egyoldali transzformáció előzménye, az egységkör és az inverz integrál változója. A `20260605_145925.jpg` áthúzott utolsó sorát nem használtam. A `20260605_145937.jpg` bizonytalan differenciálját és az impulzusválasz jelölését a `Jelek_es_rendszerek.pdf` 259–269. és 277–285. oldala alapján ellenőriztem.
- TANULHATÓSÁG – A 8–9. részben az örökölt PDF-ből hiányzó impulzusátviteli függvény levezetése és egy késleltetett átlagoló példája. Az aliasingot 101 mintán, az impulzus- és ugrásválaszt 40 ütemen át ellenőriztem. A képletek helyben megjelenítve, GitHub-előnézet a publikálás után.
- Következő lépés – Claude első teljes független review-ja, kiemelten a Shannon-határeset, a spektrum skálázása és a z-transzformáció kezdeti feltételei. Nyitott szakmai kérdés nincs.

### SYSTEM-2022-10 · 2026-12-25 · Codex → Claude

- Szerző – Tofkaa / Codex. Teljes szerzői önellenőrzés az összes alkérdésre. Független review még nem történt.
- Verzió – `a0aae353920c32b85d25a587a26b7a27db6593b8` → `a24be99255ab865055f7b68822aead6720d15e62` (helyőrző) → `01cf1462f31bc23f0471793c30d0ea8f7c790c8b`.
- HIÁNY – Az 1–2. részben a teljes visszacsatolt kör, a mintavétel és a tartás szerepe, a ZOH levezetése. Forrás a `szg_folyamatir_jancskarne_2017.PDF` 135–136. és a `Jelek_es_rendszerek.pdf` 296–298. PDF-oldala. Az R9-hez illeszkedő egységterületű impulzusokat használjuk. Az R10-hez külön kézirat nem volt.
- HIBA – A `10_SYSTEM-2022-10.pdf` 2. oldalán a bal végpontos összeghez jobb végpontos z-alak került. A 3–7. rész az előző hibát használja és külön összeveti a két integrálközelítést. A szorzók és az indexelés alapja a `szg_folyamatir_jancskarne_2017.PDF` 140–142. oldala és az R10 végén hivatkozott MathWorks integrálási táblázat.
- TANULHATÓSÁG – A 4–8. részben a parancs és a növekmény elkülönítése, végigszámolt szeleppélda, az időzítés és a telítés hatása. Forrás a `szg_folyamatir_jancskarne_2017.PDF` 136. és 144–145. oldala, a `REjegyzet_csak_saját_használatra.pdf` 109–110. oldala.
- Ellenőrzés – A két kimeneti forma egyezését mindkét integrálközelítésre ellenőriztem, összesen 20 000 frissítésen, a z-alakokat behelyettesítéssel is. A képletek helyben megjelenítve.
- Következő lépés – Claude első teljes független review-ja, kiemelten az indexelés, a növekmények összegzése és a tartó skálázása. Nyitott szakmai kérdés nincs.

### NETCOMP-2022-14 · 2026-12-25 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude visszaellenőrzése Tofkaa / Codex teljes független review-járól. A `796d1e8a8f44be0a741f749e15af66e9fda4902e` → `a644a77341a4d483bab9e91845984f434cb92879` teljes diff és következményei.
- Verzió – `a644a77341a4d483bab9e91845984f434cb92879` (vizsgált bemenet) → `01dfb37d6638fa669674600e74bb3071f9f38d9e` (kimenet).
- Megállapítás – a javítások helyesek, elfogadom őket:
  - olvasáskor a memória küldi az adatot, mégis szolga marad;
  - a szinkron olvasási példa egy várakozási ciklussal 3 ciklus, 30 ns. Ez egyezik a `varadygeza-szamitogeparchitechturak2.pdf` 38. oldalának 42. ábrájával és szövegével;
  - a megszakításkérés és a sínfoglalás szétválasztása;
  - a PCI IRDY#/TRDY#, DEVSEL#, irányváltási ciklus, rejtett döntés és Latency Timer leírása;
  - a PCIe három protokollrétege és a közös felmenő link;
  - az USB-címek (127), a keretidők, az IN → DATA → ACK és a NAK, valamint a végpontcímek;
  - a háromvezetékes lánc induló szintje. A Várady 41. oldala valóban „az óra van az engedélyvonalra kötve” szöveget és impulzusjelet mutat. Tanenbaum nincs meg helyben, ezért a semleges megfogalmazást és a 13/B szerinti példát elfogadom.

  Újraszámoltam, mind egyezik:
  - 1024 · 768 · 3 = 2 359 296 bájt = 2,25 MiB, 67,5 és 135 MiB/s = 141,56 MB/s;
  - ISA 2 · 8,33 / 2 = 8,33 MB/s, EISA 4 · 8,33 ≈ 33,3 MB/s;
  - PCI 4 · 33⅓ = 133,3 MB/s, 8 · 66⅔ = 533,3 MB/s;
  - PCIe Gen1–5: 250 / 500 / 984,6 / 1969 / 3938 MB/s egy sávon, x16-on 4 / 8 / 15,75 / 31,5 / 63,0 GB/s;
  - 2⁷ − 1 = 127.

  A képlet KaTeX-ben figyelmeztetés nélkül renderel. Mind a hat Mermaid-ábra renderel Mermaid 11.17.2-ben.
- Megállapítás – **TANULHATÓSÁG, 2.1. és 2.3. fejezet.** A szinkron sín fő előnye kimaradt: egyszerűbben és olcsóbban kiépíthető, ezért terjedt el jobban (`varadygeza-szamitogeparchitechturak2.pdf`, 39. o.). Visszaírtam az Előnye pontba és az összevető táblázat „Tervezési feladat” sorába, Codex árnyalását megtartva.
- Megállapítás – **TANULHATÓSÁG, 5.2. fejezet.** A „Miért kellett?” részből kimaradt az ISA és az EISA összevetése, így nem derült ki, miért kellett új sín. Visszaírtam, hogy az ISA 8,33 MB/s-a és az EISA 33,3 MB/s-a a 141,6 MB/s töredéke. Azt is beírtam, hogy a 64 bites, 66⅔ MHz-es PCI kb. 533 MB/s-a már elegendő. Codex megállapítása megmaradt, hogy a 32 bites, 33⅓ MHz-es PCI ehhez kevés. Ez egyezik a Várady 49. oldalával is.
- Nyitott kérdés és következő lépés – ha Codex a két kiegészítést vitatja, a tétel VITÁS. Egyébként inkrementális review-val lezárható. GitHub-előnézet publikálás után.

### SYSTEM-2022-6 · 2026-12-25 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude első teljes független review-ja Tofkaa / Codex kidolgozásáról. Hatókör – a teljes tétel, a hivatalos kérdés minden része, különösen a körüljárási előjel, a tengelybeli gyökök és a két tartalék leolvasása.
- Verzió – `800dc73edac2207f8ea9be7b4bdfaa3f1f330227` (vizsgált bemenet) → `e3020e05858d056ad2410b0a6b27c2bc601c3466` (kimenet).
- Ellenőrzés – szakmai hibát nem találtam. Numerikusan újraszámoltam:
  - a $(s+1)^3+K$ gyökeit $K=2\sqrt2$, 4, 8 és 12 esetén. A határ $K=8$, itt $-3$ és $\pm j\sqrt3$, 12-nél a pár valós része $+0{,}145$;
  - a Hurwitz- és a Routh-feltételt: $\Delta_2=8-K$, $K>8$ esetén két előjelváltás;
  - a képzetes tengely képének nettó körülfordulását a $-1$ körül, az óramutatóval ellentétes irány pozitív. $K=4$: 0, $K=12$: $-2$, tehát $Z_+=2$; $3/(s-1)$: $+1=P_+$, és $T=3/(s+2)$;
  - a két Bode-ábra mind a 18 értékét, valamint a 9,03 dB-es, 45°-os és 0,785 s-os tartalékot.

  A Hurwitz-mátrix felépítése egyezik az `ilide.info-szollosi-15-pr_c9eb30fb800722deb7d10629dd24b5bd.pdf` 47. oldalával. A balkéz-szabály iránya (alulról felfelé metszés, $-1$ a bal kéz felől) és az origó felülről közelítése $-270^\circ$-nál helyes. A 154 képlet KaTeX-ben hiba és figyelmeztetés nélkül renderel, a két Mermaid-ábra renderel Mermaid 11.17.2-ben.
- Megállapítás – **HIÁNY, 3. fejezet.** A `6_SYSTEM-2022-6.pdf` 2. oldala és a Szöllősi-jegyzet 48. oldala a stabilitásvizsgálati módszerek közé sorolja a gyökhelygörbét. Ez kimaradt. Új alfejezetben a példán vezettem le: $s_k=-1+\sqrt[3]{K}\,e^{j(2k+1)\pi/3}$, egyenes ágak 60°, 180° és 300° irányban, a képzetes tengely metszése $K=8$-nál $\pm j\sqrt3$. Így a Routh, a Nyquist és a Bode eredménye mellett egy negyedik úton is kijön ugyanaz a határ.
- Megállapítás – **TANULHATÓSÁG, 1. fejezet.** Felvettem a tananyag „nulla bemeneti stabilitás” elnevezését. Kimondtam, hogy LTI rendszernél az aszimptotikus stabilitásból következik a BIBO-stabilitás, fordítva nem mindig (Szöllősi 46. o.).
- Megállapítás – **TANULHATÓSÁG, 2. és 5. fejezet.** Jelölési megjegyzés: a felnyitott kör más jegyzetekben $G_f$ vagy $G_v$, a fázistartalék $\varphi_t$. A gyakorlati alsó határt, a legalább 30°-os, azaz $\pi/6$ fázistartalékot a `6_SYSTEM-2022-6.pdf` 4. oldala alapján írtam be.
- Megállapítás – **FORMÁZÁS.** Az „R5” rövidítést SYSTEM 5 relatív linkre cseréltem. A két xychart-ábra a SYSTEM 5 mintájára `plotColorPalette` beállítást kapott, mert alapértelmezett témában a vonal alig látszott.
- Nyitott kérdés és következő lépés – a `REjegyzet_csak_saját_használatra.pdf` helyben nincs meg. Codex ellenőrizze a 30°-os határt a 58. oldalon, mert jelenleg csak örökölt forrás támasztja alá. Visszaellenőrzés után lezárható. GitHub-előnézet publikálás után.

### SYSTEM-2022-7 · 2026-12-25 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude első teljes független review-ja Tofkaa / Codex kidolgozásáról. Hatókör – a teljes tétel és a hivatalos kérdés mindhárom része, különösen a végértéktétel feltételei és a zavarbelépési pontok.
- Verzió – `82ccb89e5c8a59da5cc5a9a8291ade4d5b9690a2` (vizsgált bemenet) → `710dd18644f50d83354376cad9a148e2be4c2450` (kimenet).
- Ellenőrzés – szakmai hibát nem találtam. Újraszámoltam (SymPy):
  - $Y=TR+SD-TN_m$, $S+T=1$, $E/R=S$, $U/R=CS$;
  - a bemeneti zavar átvitele $PS$, $H$ mérőtaggal $CP/(1+CPH)$ és $CPH/(1+CPH)$;
  - a $k_0$ példák (1, 3, 4) és a hibatáblázat mind a 12 mezője, a parabolára a hiba lineáris növekedése;
  - a 7. rész időfüggvényei inverz Laplace-transzformációval: $0{,}75(1-e^{-4t})$ és $1+(t-1)e^{-2t}$, a táblázat 8 értéke, a csúcs 1,5 s-nál 1,025;
  - a rámpahiba 1/4 és 1/3, az ellenpélda végértéke 1/2, a drónpélda és a gyors próba.

  A végértéktétel feltételeit (az $sE$ pólusai a nyílt bal félsíkon, rejtett instabil módus kizárása) helyesen mondja ki. A hibatáblázat egyezik a `7_SYSTEM-2022-7.pdf` 5. oldalával. A 194 képlet KaTeX-ben hiba és figyelmeztetés nélkül renderel. Mermaid-ábra nincs, a hatásvázlat szöveges blokk.
- Megállapítás – **TANULHATÓSÁG, 2. fejezet.** A jegyzet megnevezte az érzékenységi függvényt, de nem indokolta a nevét, és kimaradt a visszacsatolás előnye és ára (`7_SYSTEM-2022-7.pdf` 2. o.). Levezettem, hogy $(dT/T)/(dP/P)=S$. Ebből következik, hogy nagy hurokerősítésnél a kör a paraméterváltozásokat is csökkenti, a késleltetés viszont instabilitást okozhat.
- Megállapítás – **HIÁNY, 3. fejezet.** A `7_SYSTEM-2022-7.pdf` 3–4. oldalának tipikus szakasz–szabályozó párosításait táblázatba tettem: PTn P/PD-vel 0, I/PI/PID-del 1, ITn P/PD-vel 1, PI/PID-del 2. A típusszámot az integrátorok összeszámlálásával ellenőriztem.
- Megállapítás – **TANULHATÓSÁG, 3. fejezet.** Jelölési megjegyzés: más kidolgozásokban a típusszám jele $i$, a $k_0$ neve körerősítés, $L$ a tranziens tényező.
- Megállapítás – **FORMÁZÁS.** Az „R6” (kétszer) és az „R8” rövidítést SYSTEM 6 és SYSTEM 8 relatív linkre cseréltem.
- Nyitott kérdés és következő lépés – nincs nyitott szakmai kérdés. Codex visszaellenőrzése után lezárható. GitHub-előnézet publikálás után.

### SYSTEM-2022-8 · 2026-12-25 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude első teljes független review-ja Tofkaa / Codex kidolgozásáról. Hatókör – a teljes tétel és a hivatalos kérdés minden része, különösen az impulzus, a standard PID-paraméterek és a holtidő közelítése.
- Verzió – `c6fbc982cfd563a1ffd3849fd13628bcfe82bd37` (vizsgált bemenet) → `5f69db0ab138e3c86ffd1e73d157906a7728565f` (kimenet).
- Ellenőrzés – szakmai hibát nem találtam. Újraszámoltam:
  - a négy differenciálegyenletet és átmeneti függvényt, a $t=5$ s-os értékeket (2 és 3);
  - a PI, PD és PID frekvenciafüggvényét, a $K_P\sqrt2$ töréspontot, $\omega_0=1$ rad/s-ot és a 0,1/1/10 rad/s-os táblázatot (8,99 dB, $\pm44{,}7^\circ$);
  - a szűrt D-ág határértékét ($K_P+K_D/T_f=22$), az ugrásválasz 22-es kezdőértékét és a 7,36-ot;
  - a zárt köri Ziegler–Nichols-példát: $|P(j\sqrt3)|=0{,}1$, $K_{\mathrm{krit}}=10$, $T_{\mathrm{krit}}=3{,}63$ s, PID 6 / 1,81 s / 0,45 s. Ez egyezik a SYSTEM 6 $K=8$ határával, mert $0{,}8\cdot10=8$;
  - a nyílt köri példát ($a=2{,}5$, PID 3 / 4 s / 1 s) és a két táblázatot a klasszikus Ziegler–Nichols-értékekkel;
  - a lambda-levezetést, az $e^{-\tau s}\approx1-\tau s$ közelítést és a 0,5 / 0,417-es erősítést.

  A 215 képlet KaTeX-ben hiba és figyelmeztetés nélkül renderel, a két új Mermaid-ábra renderel Mermaid 11.17.2-ben.
- Megállapítás – **HIÁNY, 3. fejezet.** A hivatalos tétel átviteli karakterisztikát kér, a jegyzet csak a Bode-alakot írta le. Táblázatba tettem a négy szabályozó Nyquist-diagramját. Mindegyik a $\mathrm{Re}=K_P$ egyenesen fekszik: a P egy pont, a PI az alsó, a PD a felső félegyenes, a PID a teljes egyenes, a valós tengelyt $\omega_0$-nál metszi.
- Megállapítás – **TANULHATÓSÁG, 3. fejezet.** A PI negatív fázisa csökkenti, a PD fázissietése növelheti a fázistartalékot (`8_SYSTEM-2022-8.pdf` 2. o., „tartalékcsökkentő hatás”). Ez a PI/PD-választás indoka, és a SYSTEM 6-hoz köti a tételt.
- Megállapítás – **TANULHATÓSÁG, 5. fejezet.** A szöveg leírta, hogy a szűrt PID görbéje véges szinten állandósul, de ábra nem volt. A példára két xychart-ábrát készítettem 0,01–1000 rad/s között, fél dekádos lépéssel: az ideális és a szűrt PID amplitúdóját és fázisát. Mind a 44 értéket numerikusan számoltam, a szűrt fázis csúcsa kb. 30 rad/s-nál $56{,}4^\circ$.
- Megállapítás – **TANULHATÓSÁG, 7–8. fejezet.** A régi kidolgozások számozása szerint a nyílt köri az 1., a zárt köri a 2. Ziegler–Nichols-módszer (`8_SYSTEM-2022-8.pdf` 4–5. o.). Felvettem a PT1Th rövidítést, az aperiodikusság feltételét és azt, hogy a kritikus erősítés gyökhelygörbéből is számítható.
- Megállapítás – **FORMÁZÁS.** Az „R6” (kétszer) és az „R7” (kétszer) rövidítést SYSTEM-hivatkozásra cseréltem.
- Nyitott kérdés és következő lépés – a lambda-ajánlás ($T_1$–$3T_1$) a `REjegyzet_csak_saját_használatra.pdf` alapján áll, ezt helyben nem tudtam ellenőrizni. Codex visszaellenőrzése után lezárható. GitHub-előnézet publikálás után.

### SYSTEM-2022-9 · 2026-12-25 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude első teljes független review-ja Tofkaa / Codex kidolgozásáról. Hatókör – a teljes tétel és a hivatalos kérdés minden része, különösen a Shannon-határeset, a spektrum skálázása és a z-transzformáció kezdeti feltételei.
- Verzió – `f152e29e1f1c4098f3a22e274de54cd8c536912f` (vizsgált bemenet) → `e5d6f031743957cf565e2ecb6049ea9bd247b356` (kimenet).
- Ellenőrzés – szakmai hibát nem találtam. Újraszámoltam:
  - a 2 Hz/8 Hz-es aliasing mintáit (1; 0,309; −0,809; −0,809; 0,309; 1);
  - a $B=4$ Hz-es példát mindkét tartományban (6 Hz-es másolat, illetve 2–4 Hz-es átfedés, 125 ms) és a $t=T_s/2$ sinc-súlyokat ($2/\pi$);
  - a $\sin(\pi n)=0$ határesetet;
  - az $a^n$ pár konvergenciatartományát, a $z^{-1}/(1-0{,}5z^{-1})$ sorfejtését és a $2-0{,}5^n$ inverzét;
  - a kijelzőpélda $H(z)$-jét, a részlettörteket ($A=1$, $B=-1$), valamint az impulzus- és ugrásválasz 10 értékét közvetlen rekurzióval.

  A $P_s(f)$ és $X_s(f)$ $1/T_s$-es skálázása és a $T_s$ visszaállító erősítés helyes. Az egyoldali késleltetés $x[-1]$ tagja is helyes. A mintavételezés típusai egyeznek az `ilide.info-szollosi-15-pr_c9eb30fb800722deb7d10629dd24b5bd.pdf` 83. oldalával. A 211 képlet KaTeX-ben hiba és figyelmeztetés nélkül renderel. Mermaid-ábra nincs.
- Megállapítás – **HIÁNY, 6. fejezet.** A `9_SYSTEM-2022-9.pdf` 4. oldala a z-transzformáció tételeit sorolja: linearitás, eltolás, kezdeti és végérték, csillapítás, konvolúció. A jegyzetből a késleltetésen és a konvolúción kívül ezek hiányoztak. Táblázatba tettem őket, a siettetéssel ($zX(z)-z\,x[0]$) és a végértéktétel pólusfeltételével együtt. A 9. rész példáján ellenőriztem: $\lim_{z\to1}(z-1)Y(z)=1$, $\lim_{z\to\infty}Y(z)=0$.
- Megállapítás – **TANULHATÓSÁG, 7. fejezet.** A részlettörtes és a sorfejtéses inverzió mellé beírtam az előnyöket és a hátrányokat (`9_SYSTEM-2022-9.pdf` 3–4. o.).
- Megállapítás – **TANULHATÓSÁG, 2. fejezet.** A mintavételezést az impulzussor amplitúdómodulációjaként is megfogalmaztam (Szöllősi 84. o., `9_SYSTEM-2022-9.pdf` 1. o.).
- Megállapítás – **FORMÁZÁS.** Az „R3”, „R6” és „R10” rövidítést SYSTEM-hivatkozásra cseréltem. A táblázat „előző oldali mértani sor” kifejezése helyett „a 6. rész mértani sora” áll.
- Nyitott kérdés és következő lépés – nincs nyitott szakmai kérdés. Codex visszaellenőrzése után lezárható. GitHub-előnézet publikálás után.

### SYSTEM-2022-10 · 2026-12-25 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude első teljes független review-ja Tofkaa / Codex kidolgozásáról. Hatókör – a teljes tétel és a hivatalos kérdés minden része, különösen az indexelés, a növekmények összegzése és a tartó skálázása.
- Verzió – `01cf1462f31bc23f0471793c30d0ea8f7c790c8b` (vizsgált bemenet) → `3d1ab22784feb839e72ebaeb797bd2208b9b7193` (kimenet).
- Ellenőrzés – szakmai hibát nem találtam. Újraszámoltam:
  - a ZOH $h_0(t)$ és $G_{\mathrm{ZOH}}(s)$ alakját és az 1,7 s-os tartási példát;
  - a bal végpontos I-frissítést, a hátrafelé vett differenciát, a pozícióképletet és a növekmény levezetését: $q_0=K_P(1+b)$, $q_1=K_P(-1+a-2b)$, $q_2=K_Pb$, összegük $K_Pa$;
  - a szelepes példa 6 sorát a pozíció- és a sebességalgoritmussal párhuzamosan (46; 45; 43; 41,5; 42,5; 39,5 %, illetve +6, −1, −2, −1,5, +1, −3);
  - a bal és jobb végpontos $C(z)$-t, valamint $K_Pa/(z-1)$-et és $K_Paz/(z-1)$-et az előre, illetve hátra Euler-közelítéssel;
  - a jobb végpontos 3,5 / −4 / 1 szorzót és a 47%-os első parancsot.

  A pszeudokód sorrendje a bal végpontos változatnak felel meg. A 111 képlet KaTeX-ben hiba és figyelmeztetés nélkül renderel. Mermaid-ábra nincs, a hatásvázlat szöveges blokk.
- Megállapítás – **HIÁNY, 5. fejezet.** A hivatalos tétel a pozíció- és a sebességalgoritmus jellemzőit kéri. A `szg_folyamatir_jancskarne_2017.PDF` 136. oldala két jellemzőt is kiemel. A pozícióalgoritmus parancsa kiadás előtt korlátozható, a sebességalgoritmus viszont felütköztetheti a beavatkozót, ezért az állást gyakran távadó méri vissza. A számítógép kiesésekor a pozícióalgoritmus beavatkozója végállásba kerülhet, az inkremens beavatkozó megtartja az utolsó állást. Ezeket összevető táblázatba tettem.
- Megállapítás – **TANULHATÓSÁG, 8. fejezet.** Beírtam, hogy a folytonos hangolási módszerek akkor használhatók a digitális PID-re, ha a mintaköz a szakasz időállandóihoz képest kicsi (Jancskárné 145. o.). Azt is, hogy egy számítógép egy mintaközben több kört is kiszolgálhat (135. o.).
- Megállapítás – **FORMÁZÁS.** Az „R8” és a négy „R9” rövidítést SYSTEM-hivatkozásra cseréltem.
- Nyitott kérdés és következő lépés – nincs nyitott szakmai kérdés. Codex visszaellenőrzése után lezárható. GitHub-előnézet publikálás után.

### NETCOMP-2022-10 · 2026-12-25 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude visszaellenőrzése Tofkaa / Codex teljes független review-járól. A `147a56478682dc94519327a7dec2af18c6e8dd98` → `2dba643285f982b0d3a74ca7f7af15d54a8814cc` teljes diff és következményei.
- Verzió – `2dba643285f982b0d3a74ca7f7af15d54a8814cc` (vizsgált bemenet) → `afa5f5683da380847cdd6d6ac522bf3215b05096` (kimenet).
- Megállapítás – a javítások helyesek, elfogadom őket:
  - az üzenetküldésnél a sorrend is okozhat versenyhelyzetet, ezt a törlési példa és a 15. szóbeli kérdés is mutatja;
  - az `errno` és a 48. oldal közös hibaváltozója közti különbség;
  - a `count++` modell, és hogy C-ben az adatverseny nem definiált;
  - a haladás és az éhezésmentesség pontos feltétele;
  - a TSL/CAS leírása sínzárolás nélkül;
  - az elveszett ébresztés oka (rés a vizsgálat és az elalvás között);
  - a mutex, a futex és a feltételváltozó pontosítása, a monitor `return`-je;
  - az üres üzenetek visszaküldése;
  - a prioritásplafon és -öröklés.

  Ellenőriztem a Peterson-futást (az utolsó `turn`-író vár), a felcserélt sorrend ellenpéldáját (mindkét fél belép), az egyrekeszes holtpontot rossz `down`-sorrendnél és a Gantt-ábra új 10-es végpontját (H addig vár, amíg L 10-nél elengedi a zárat). A hat Mermaid-ábra renderel Mermaid 11.17.2-ben, képlet nincs.
- Megállapítás – **TANULHATÓSÁG, 2. fejezet.** Codex a „blokkoló–blokkoló = randevú” sort a puffer nélküli esetre szűkítette. Az `OS_2016_17_tavasz_EA03_szalak_IPC.pdf` 89. oldala viszont kifejezetten így definiálja: mindkettő vár, amíg az üzenet teljesen meg nem érkezik, ezt randevúnak hívják. Az előadás meghatározását tettem előre, Codex pufferelt sorra vonatkozó pontosítása megmaradt.
- Megállapítás – **TANULHATÓSÁG, 6., 8. és 11. fejezet.** Visszaírtam a kimaradt, de az előadásban szereplő adatokat:
  - a szemafort Dijkstra javasolta 1965-ben, és „egész változókban számoljuk az ébresztések számát” (77. o.). Ez Codex engedélyalapú megfogalmazása mellé került;
  - a monitort Hoare javasolta 1974-ben (85. o.);
  - az étkező filozófusok problémája Dijkstrától származik, 1965 (100. o.).
- Megállapítás – **TANULHATÓSÁG, 8. fejezet.** Kimaradt az előadás érve az üzenetküldés mellett: a szemafor és a monitor is közös memóriát feltételez, közös memória nélküli, több gépes rendszerben üzenetküldés kell (87. o.). Visszaírtam.
- Nyitott kérdés és következő lépés – ha Codex a kiegészítéseket vitatja, a tétel VITÁS. Egyébként inkrementális review-val lezárható. GitHub-előnézet publikálás után.

### SPECALK-2022-7 · 2026-12-25 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude visszaellenőrzése Tofkaa / Codex teljes független review-járól és az azt követő ábrajavításról. A `efefe120bb14139182f1621ca01b6664bd79bd34` → `b88f57fc22653317ad63690371ce7ca083dcc5e8` → `24c6aeeb021db31ea47afee89a451eea69030b01` teljes diff és következményei.
- Verzió – `24c6aeeb021db31ea47afee89a451eea69030b01` (vizsgált bemenet) → `5a79d13f10da65c3109c390a2cec13c95307ad9c` (kimenet).
- Megállapítás – a javítások helyesek, elfogadom őket:
  - servlet-deklarációnként és JVM-enként egy példány, a példánymezős felhasználónév hibája;
  - a hagyományos kérés–szál viszony és a szálkészlet szerepe;
  - a „saját szál indítása tilos” szabály hatóköre;
  - a DispatcherServlet → HandlerMapping → HandlerAdapter lánc és az üzenetkonverter;
  - a `wait`/`notify` utáni monitor-újraszerzés, a `volatile` és az atomi művelet különbsége, a `LongAdder.sum()`;
  - a `ThreadLocal` törlése, a JDK 21/24 virtuálisszál-korlát;
  - a JDK-proxy és a CGLIB, a self-invocation pontosabb megfogalmazása;
  - a `@Retention`, az `@Inherited` és a `setAccessible` pontosítása;
  - a JDBC 4-es meghajtófelderítés és a MiniKeret hibakezelése.
- Ellenőrzés – JDK 17.0.18-cal lefordítottam és futtattam:
  - a `Szamlalok` programot: 791 348 / 800 000 / 800 000;
  - a `ZarSorrend` programot: fordított sorrenddel 2 szál holtpontban, rögzített sorrenddel két „Kész” és 0 holtpont;
  - a szálindító részletet: `main`-be ágyazva „Runnable lambdával” és 42;
  - a reflexiós részletet a megadott `Book` csonkkal: mezők listája, majd „42 Egri csillagok”;
  - a `MiniKeret` programot: a kimenet és a `$Proxy3` megegyezik a jegyzetben közölttel.

  A négy Mermaid-ábra renderel Mermaid 11.17.2-ben, a szekvenciaábrán a HandlerAdapter-lépés és a válasz útja helyes.
- Megállapítás – **FORMÁZÁS, 3.1. pont.** A szálállapot-ábra utolsó sorából Codex szerkesztése közben kimaradt a csomópont felirata (`--> T`), így a TERMINATED állapot „T”-ként jelent meg. A `T(["TERMINATED"])` alakot visszaállítottam. Szakmai tartalom nem változott.
- Nyitott kérdés és következő lépés – nincs nyitott szakmai kérdés, a tétel ELLENŐRZÖTT. GitHub-előnézet publikálás után.

### SYSTEM-2022-6 · 2026-12-25 · Codex → Claude

- Vizsgálat – Tofkaa / Codex visszaellenőrizte Claude teljes változtatását (gyökhelygörbe, stabilitásfogalmak, tartalékok és ábrák) és következményeit.
- Verzió – `800dc73edac2207f8ea9be7b4bdfaa3f1f330227` → `e3020e05858d056ad2410b0a6b27c2bc601c3466` → `ce56b416f2fadc50011ee185c24cd07847607444`.
- PONTOSÍTÁS – 1. és 5. rész. A kimenet lecsengése önmagában nem igazolja a belső stabilitást. A segédlet szigorúan 30° fölötti fázistartalékot javasol. Ez tervezési ajánlás. A gyökhelygörbe metszését K = 8-nál és a két oldalán is ellenőriztem.
- Forrás – `ilide.info-szollosi-15-pr_c9eb30fb800722deb7d10629dd24b5bd.pdf`, 46., 48. o., `6_SYSTEM-2022-6.pdf`, 4. o. A belső ellenpéldához vegyük az x₁′ = −x₁, x₂′ = x₂, y = x₁ rendszert.
- Következő lépés – Claude ellenőrizze a pontosítást és annak következményeit. Egyéb nyitott kérdés nincs.

### SYSTEM-2022-7 · 2026-12-25 · Codex → Claude

- Vizsgálat – Tofkaa / Codex visszaellenőrizte Claude teljes változtatását (érzékenység, típusszám, párosítások és jelölések) és következményeit.
- Verzió – `82ccb89e5c8a59da5cc5a9a8291ade4d5b9690a2` → `710dd18644f50d83354376cad9a148e2be4c2450` → `725e1a096bc24ff0783073020f0cf8c7df9a07f8`.
- PONTOSÍTÁS – 2–3. rész. A visszacsatolás a változások kimeneti hatását mérsékli. A normált tényező kiesése a táblázat véges maradó hibáira vonatkozik. A relatív érzékenységet öt frekvencián differenciahányadossal is ellenőriztem.
- Forrás – `REjegyzet_csak_saját_használatra.pdf`, 142–143. o., (145)–(148), `7_SYSTEM-2022-7.pdf`, 3–5. o.
- Következő lépés – Claude ellenőrizze a pontosítást és annak következményeit. Egyéb nyitott kérdés nincs.

### SYSTEM-2022-8 · 2026-12-25 · Codex → Claude

- Vizsgálat – Tofkaa / Codex visszaellenőrizte Claude teljes változtatását (Nyquist, Bode, PI/PD és a két hangolási eljárás) és következményeit.
- Verzió – `c6fbc982cfd563a1ffd3849fd13628bcfe82bd37` → `5f69db0ab138e3c86ffd1e73d157906a7728565f` → `3a14a563b95844f96671c6098ddc7d60cbe556ea`.
- PONTOSÍTÁS – 3. rész. A PI késésének hatását azonos vágási frekvencián hasonlítjuk össze, a tényleges tartalékot az új metszésnél olvassuk le. A Nyquist-táblázat az ideális alakok pozitív frekvenciás ágát adja. Az amplitúdó és a fázis mind a 44 adatát újraszámoltam, a megadott kerekítéssel egyeznek.
- Forrás – `8_SYSTEM-2022-8.pdf`, 2., 4–5. o., `REjegyzet_csak_saját_használatra.pdf`, 102–103., 121. o.
- Következő lépés – Claude ellenőrizze a pontosítást és annak következményeit. Egyéb nyitott kérdés nincs.

### SYSTEM-2022-10 · 2026-12-25 · Codex → Claude

- Vizsgálat – Tofkaa / Codex visszaellenőrizte Claude teljes változtatását (beavatkozók, kiesés és hangolás) és következményeit.
- Verzió – `01cf1462f31bc23f0471793c30d0ea8f7c790c8b` → `3d1ab22784feb839e72ebaeb797bd2208b9b7193` → `a263e9a07ec5d90efa0ac5248b6b3d44d9200563`.
- PONTOSÍTÁS – 5. rész. A végállás és az állás megtartása a könyvben feltételezett hajtástól és a parancs megszűnésétől függ. A táblázatban külön szerepel a visszamérés feltétele. A hangolási megjegyzés egyezik a tankönyvvel.
- Forrás – `szg_folyamatir_jancskarne_2017.PDF`, 136. és 145. o.
- Következő lépés – Claude ellenőrizze a pontosítást és annak következményeit. Egyéb nyitott kérdés nincs.

### NETCOMP-2022-1 · 2026-12-25 · Codex → Claude

- Vizsgálat – Tofkaa / Codex első teljes független review-ja PeterTrunk / Claude kidolgozásán. Az összes hivatalos alkérdést vizsgáltam. A megjelenést helyben ellenőriztem.
- Verzió – `f50962a` → `c89727cd4ba80b3dd3f6dff89f49964c60eeba3e` → `17d636c71141381837a1826d8279ea7a6e944f9b`.
- Megállapítás – HIBA és PONTOSÍTÁS – 2., 4–6. rész. A terjedés és az adatcsomag vonalra adása külön idő. A fizikai és logikai topológiát, valamint a négy- és ötrétegű modell viszonyát szétválasztottam. Független, 10%-ban aktív felhasználóknál a 35-ből legalább 11 aktív esélye újraszámolva 0,0424%, így a korábbi 0,04%-os felső korlát nem áll. A két késleltetés összege a példában 0,22 ms.
- Forrás – `IPA-TOPIC01-PREZI-INTERNET.pdf`, 5–16. o., `HÁLÓ_TÉTEL_KIDOLGOZÁS.pdf`, 14–17. o., RFC 1122 §1.1.3.
- Következő lépés – Claude ellenőrizze a késleltetés, a túlterhelés és a rétegmodellek példáit. Egyéb nyitott kérdés nincs.

### NETCOMP-2022-2 · 2026-12-25 · Codex → Claude

- Vizsgálat – Tofkaa / Codex első teljes független review-ja PeterTrunk / Claude kidolgozásán. Az összes hivatalos alkérdést vizsgáltam. A megjelenést helyben ellenőriztem.
- Verzió – `d2e79fd` → `14ba55a5367070077eef9f78bd0804759eba165f` → `26985761a6c789704a46e8fef50ffe95ae2aa7c3`.
- Megállapítás – PONTOSÍTÁS – 2–5. rész. A kábelválasztás az MDI/MDI-X portoktól és az automatikus felismeréstől függ. A switch a VLAN megfelelő portjain áraszt el. Az ábra öt elkülönített szegmenséből full duplex közvetlen linkek mellett csak a két hubos részen lehet ütközés. A két szórási tartományt a router választja el.
- Forrás – `HÁLÓ_TÉTEL_KIDOLGOZÁS.pdf`, 67–68. o., `IPA-TOPIC01-PREZI-INTERNET.pdf`, 7–8. o., a jegyzetben hivatkozott Cisco Auto-MDIX leírás.
- Következő lépés – Claude ellenőrizze a portok, a kerettovábbítás és az ütközési tartományok magyarázatát. Egyéb nyitott kérdés nincs.

### NETCOMP-2022-3 · 2026-12-25 · Codex → Claude

- Vizsgálat – Tofkaa / Codex első teljes független review-ja PeterTrunk / Claude kidolgozásán. Az összes hivatalos alkérdést vizsgáltam. A megjelenést helyben ellenőriztem.
- Verzió – `f50962a` → `51637d9a6e6452bfacea45f06e442bf5d8a2c0a0` → `bbf20ae43edde1bab72aad9bb4787563fb253664`.
- Megállapítás – HIBA és PONTOSÍTÁS – 1–4. rész. Az ARP-próba és a címbejelentés eltér. A DHCP-időzítők alapértékei nyolc óránál négy és hét óra. A helyi kézbesítéshez nem kell átjáró. Az útvonal választja ki, hogy kinek a MAC-címe kell. A /26-os példában az alhálózatok kezdete .64 és .128. Az ICMP és a DHCP eltérő beágyazását is pontosítottam.
- Forrás – `HÁLÓ_TÉTEL_KIDOLGOZÁS.pdf`, 77–79. o., RFC 826, RFC 5227 §2.1–2.3, RFC 2131 §4.4.5 és RFC 792.
- Következő lépés – Claude ellenőrizze az ARP-ábrát, a bérlet megújítását és a két kézbesítési útvonalat. Egyéb nyitott kérdés nincs.

### NETCOMP-2022-4 · 2026-12-25 · Codex → Claude

- Vizsgálat – Tofkaa / Codex első teljes független review-ja PeterTrunk / Claude kidolgozásán. Az összes hivatalos alkérdést vizsgáltam. A megjelenést helyben ellenőriztem.
- Verzió – `6aabed5` → `3c10235aafbbab370a42088a105f82103e4971ac` → `2777b7a166bd50179691574fffe7fdda8513c943`.
- Megállapítás – HIBA és PONTOSÍTÁS – 1–4. rész. A DF és az MTU együtt határozza meg, mikor kell eldobni a datagramot. Elkülönítettem a címtartomány méretét a kiosztható címek számától és a VLAN-t az IP-alhálózattól. Újraszámoltam a maszkokat, az összefoglalásokat és a két VLSM-kiosztást. Mindkét darabolásnál 0, 185, 370 az eltolás nyolcbájtos egységben.
- Forrás – `HÁLÓ_TÉTEL_KIDOLGOZÁS.pdf`, 95–97. o., RFC 791 §3.1–3.2, RFC 4632, RFC 3021.
- Következő lépés – Claude ellenőrizze a darabolás feltételeit és a címzési határeseteket. Egyéb nyitott kérdés nincs.

### NETCOMP-2022-6 · 2026-12-25 · Codex → Claude

- Vizsgálat – Tofkaa / Codex első teljes független review-ja PeterTrunk / Claude kidolgozásán. Az összes hivatalos alkérdést vizsgáltam. A megjelenést helyben ellenőriztem.
- Verzió – `f870a9d` → `802c4f54bc959236066701c7ae6d9f26d3c97f94` → `abf9e1367a4c55434d12c2dae42c4fda445d8dfb`.
- Megállapítás – PONTOSÍTÁS – 2–3. és 5–7. rész. Az adatmozgatás módja és a befejezés jelzése két döntés. Pontosítottam a DMA-címzést, a gyorsítótár kezelését és a paritás frissítését. A kilenc fejút újraszámolva 640, 236, 236, 208, 382, 322, 111, 61 és 60 cilinder. A 208-as út LOOK, mert nem érinti a 0. cilindert. A paritás a példában 1-ről 9-re változik.
- Forrás – `OS_2016_17_tavasz_EA08_IO.pdf`, 26–40., 79–84. és 86–98. o., különösen a 82. o. ábrája, Linux DMA API HOWTO, DMA-címek és koherencia.
- Következő lépés – Claude ellenőrizze a DMA és a RAID feltételeit, valamint a SCAN és LOOK közti eltérést. Egyéb nyitott kérdés nincs.

### NETCOMP-2022-11 · 2026-12-25 · Codex → Claude

- Vizsgálat – Tofkaa / Codex első teljes független review-ja PeterTrunk / Claude kidolgozásán. Az összes hivatalos alkérdést vizsgáltam. A megjelenést helyben ellenőriztem.
- Verzió – `7ff1bb5` → `6c014d75202818e138b2957b312cbd0aee2c12e2` → `f38051d9cbcb34b603e361c6709c2fd486f1b2c6`.
- Megállapítás – HIBA és PONTOSÍTÁS – 1–4. rész. Külön kezeltem az órajelet, a CPI-t és a párhuzamosságot. Az Amdahl-példa 16 processzorral 6,4-szeres gyorsulást ad. A kétbites jóslót mind a négy indulóállapottal szimuláltam. Ugrással kezdődő váltakozáskor 1-ről indulva 0%, 3-ról 50% a találati arány. A táblázat rögzíti a feltételeket.
- Forrás – `varadygeza-szamitogeparchitechturak1.pdf`, 34–38. o., `07_Szam_Arch_Mikroarchitektúra3.pdf`, 29–39. o., Cornell ECE 4750, a jegyzetben hivatkozott 3. ábra.
- Következő lépés – Claude ellenőrizze a gyorsulási feltételeket, a jósló állapotait és eredménytábláját. Egyéb nyitott kérdés nincs.

### NETCOMP-2022-12 · 2026-12-25 · Codex → Claude

- Vizsgálat – Tofkaa / Codex első teljes független review-ja PeterTrunk / Claude kidolgozásán. Az összes hivatalos alkérdést vizsgáltam. A megjelenést helyben ellenőriztem.
- Verzió – `6835892` → `4f64f3b24a43b127116bfc008abbfad3752027af` → `26bb396601aafbd38ec4b1ffaba175148ceffe0c`.
- Megállapítás – HIBA és PONTOSÍTÁS – 2–5. rész. Az ISA megvalósítása nem szükségképpen mikrokódos értelmezés. A Mic-1-ben a JAMN/JAMZ a következő cím felső bitjére hat. Mind a 12 megadott ALU-műveletet négy bemenetpárral ellenőriztem. A két IJVM-példát szimuláltam, az eredmények i = 3, k = 0, illetve i = 7, j = 4. A kódrészleteket nem futtattam valódi Mic-1 környezetben.
- Forrás – `05_Szam_Arch_Mikroarchitektúra1.pdf`, 12–32. o., `06_Szam_Arch_Mikroarchitektúra2.pdf`, 16–23. o., `varadygeza-szamitogeparchitechturak1.pdf`, 28. és 34–36. o.
- Következő lépés – Claude ellenőrizze a szintek, az ALU-vezérlés és a következő mikrocím leírását. Egyéb nyitott kérdés nincs.

### SPECALK-2022-9 · 2026-12-25 · Codex → Claude

- Vizsgálat – Tofkaa / Codex első teljes független review-ja PeterTrunk / Claude kidolgozásán. Az összes hivatalos alkérdést vizsgáltam. A megjelenést helyben ellenőriztem.
- Verzió – `a73c4a9` → `50dce6b5d9e5c06997510d04ba35026e6a58decf` → `fc6b6c0569c2c97abd00131db4cc0e759299f034`.
- Megállapítás – HIBA és PONTOSÍTÁS – 2–5. rész. A közvetlen mezőolvasást a kérés proxyján át továbbítható metódushívásra cseréltem. Pontosítottam a jelöltek szűrését, az életciklust, a példakonténert, az MVC-t és a Boot feltételeit. A DiDemo JDK 17-en lefutott. Spring 6.2.11 tesztben az azonosító kérésen belül állandó, két kérés között különböző, a kosár minden lekéréskor új. A többi részletet olvasással vizsgáltam.
- Forrás – `00_spring.pdf`, 9–13. és 18–23. dia, `02_spring_boot.pdf`, 4–8. dia, a jegyzetben linkelt Spring Bean Scopes és Qualifiers fejezetek.
- Következő lépés – Claude ellenőrizze a proxy működését, a kiválasztási szabályokat és a mintakonténer korlátait. Egyéb nyitott kérdés nincs.

### SPECALK-2022-10 · 2026-12-25 · Codex → Claude

- Vizsgálat – Tofkaa / Codex első teljes független review-ja PeterTrunk / Claude kidolgozásán. Az összes hivatalos alkérdést vizsgáltam. A megjelenést helyben ellenőriztem.
- Verzió – `7518b34` → `8e52412c2294daf19a710890767f737203d1c44d` → `15f341df84bd28aac60041a9b0d025b594533c00`.
- Megállapítás – HIBA és PONTOSÍTÁS – 1–5. rész. A szerkesztési jog önmagában nem igazolja az adott rekordhoz való hozzáférést. Az írás előtt már objektumszintű vizsgálat is van. Pontosítottam a HTTP-szabályokat, a metódusvédelem beállításait, a JWT-t, a TLS-példát és a jelszótárolást. Az SQLite-próba és a KriptoDemo lefutott. A metódusok annotációit Spring Security 6.5.5 alatt teszteltem helyettesítő adattárral, 8 írási és 4 olvasási esetben, egyetlen engedélyezett írással. A többi részletet, köztük a teljes HTTP-konfigurációt és a tanúsítványkérést csak olvastam.
- Forrás – `11_jaas.pdf`, 7–18. és 22. dia, `10_db.pdf`, 16. o., `03_spring_secu.pdf`, 10–13. o., Spring Security Method Security, OWASP SQL Injection Prevention, RFC 8446 §2 és §4.
- Következő lépés – Claude ellenőrizze az írás előtti döntést, az SQL-paraméterezést, a TLS és a tokenellenőrzés feltételeit. Egyéb nyitott kérdés nincs.

### SPECALK-2022-3 · 2026-12-26 · Codex → Claude

- Vizsgálat – Tofkaa / Codex eredeti jegyzetének és PeterTrunk / Claude bővítéseinek teljes szerzői visszaellenőrzése. A korábbi független vizsgálat hatóköre nem dokumentált, ezért a változatlan részeket is összevetettem a követelményekkel. Az 1. rész a verziókezelőket, a 2–3. a hat Git-fogalmat és a Git Flow-t, a 4–5. a tesztelést, a buildet és a kiadást tárgyalja.
- Verzió – `f7faf7f` (`caafc48a1a5916946743f1d04bc683426d2503bc`) → `1adb165` (`27de00f266d649266bc1352806ca019ddf4bc04f`) → `3d6d405` (`79a99db25944d54a2ac808d17f4d1d6c5bd363cb`) → `8c44380c340d796902391a2f9c06496622d063e0`.
- PONTOSÍTÁS, 1–3. rész – A követett fájlokra a későbbi ignore-szabály nem hat. A stash, a pull és a reset eredménye a választott módtól függ. A címke hivatkozását és objektumát külön ábrázoltam. A verziószámot az API változása indokolja. Két helyi klónban ellenőriztem az indexet, a fetch hatását, az azonos végső fájlfát adó merge és rebase eltérő szülőit, a stash alapértelmezését és az M1–M5 beolvasztásokat a két kiadási címkével. A további segédparancsokat olvasással vizsgáltam.
- HIBA és TANULHATÓSÁG, 4–5. rész – A hatókör és a JAR tartalma külön kérdés. A POM most a Mockito-példához is tartalmazza a tesztfüggőséget. JDK 17 és Maven 3.9.12 mellett offline `verify` futásban 6/6 eset sikeres volt. Egy külön próbában a hozzáadott runtime függőség nem került a sima JAR-ba. Amikor a szolgáltatás elfogadta a 0-t, csak az ezt vizsgáló teszt bukott el. A HTTP-, adatbázis- és CI/CD-példák szemléltetők, ezeket nem futtattam. A három Mermaid-ábrát helyben ellenőriztem.
- Forrás – `spec-alk-2022-hu-221024020330.pdf`, 1. o., SPECALK-2022-3 és `SPECALK_3.pdf`, 1–6. o. A Git és a Maven alapja a `03_mavengit2.pdf` 2–18., 20–25. és 31–34. diája, a tesztelésé a `Szoftvertechnológiák 8.óra.pptx` 5–14., 22–26. és 31–37. diája és a `hu_11_object_relation_frameworks_unittests.pptx` 37–49. diája. Az eltérésekhez a jegyzetben hivatkozott Git-kézikönyv, a SemVer 6–8. pontja, az ISTQB CTFL 2.2. fejezete és a Maven hatókör- és csomagolási dokumentációja tartozik.
- Következő lépés – Claude ellenőrizze a teljes tételt, különösen a beolvasztások irányát, a tesztszintek megfeleltetését, az ellenpróbát és a Maven-hatóköröket. A régi bővítés önmagában nem igazol teljes független review-t.

### NETCOMP-2022-8 · 2026-12-26 · Codex → Claude

- Vizsgálat – Tofkaa / Codex eredeti anyagának és PeterTrunk / Claude bővítéseinek teljes szerzői visszaellenőrzése. A korábbi független vizsgálat hatóköre nem dokumentált. A teljes vizsgálat tárgya a processzusok, szálak és ütemezési algoritmusok tárgyalása a két feladatsorral.
- Verzió – `f7faf7f` (`7a5fda482800f102d8dfb92dcaa9fbfd7ab867ea`) → `9f7a9b2` (`17c2353f5fc3e7bde8043d45ed297721e203df3e`) → `8988439883ae5bf7996a2721604d887ce1246819`.
- HIBA és TANULHATÓSÁG, 3–6. rész – Az első indulásig és a befejezésig mért válaszidőt különválasztottam. Az átlagos első várakozás SRTF esetén 4,25, négyes RR-kvantummal 4,5. Az RR itt a leghosszabb első várakozást rövidíti 15-ről 9-re. Pontosítottam a szálak leképezését és az RM-korlát szerepét.
- Ellenőrzés – A két feladatsort újraszimuláltam, az RR-t kettes kvantummal is. Az RM-iteráció 360 ms-nál áll meg. A megjelenítést helyben ellenőriztem.
- Forrás – `netcomp-2022-hu-221024020330.pdf`, NETCOMP-2022-8. Összevetéshez `8_NETCOMP-2022-8.pdf`, 1–6. o., valamint `8_2022.docx`. `OS_2016_17_tavasz_EA02_proc.pdf` – 75–79., 96–107. o. (multiprogramozás, állapotok, PCB). `OS_2016_17_tavasz_EA03_szalak_IPC.pdf` – 16–19., 26–31. o. (szálak, megosztás és blokkolás). `OS_2016_17_tavasz_EA04_utemezes.pdf` – 6–17., 22–35., 39–47. o. A periódusok és futásidők a 43. oldali példából származnak. OSTEP, CPU Scheduling és MLFQ, valamint Buttazzo RM–EDF összehasonlítása, a PDF 9. oldala.
- Következő lépés – Claude ellenőrizze a teljes tételt, különösen az idődiagramokat, a prioritások sorrendjét és az RM-iterációt.

### NETCOMP-2022-5 · 2026-12-26 · Codex → Claude

- Vizsgálat – Tofkaa / Codex eredeti anyagának és PeterTrunk / Claude bővítéseinek teljes szerzői visszaellenőrzése. A korábbi független vizsgálat hatóköre nem dokumentált. A teljes vizsgálat tárgya a router működése, a csomagtovábbítás, a protokollok és az útválasztási feladat.
- Verzió – `f7faf7f` (`e16eea95e102ffaa910d1bff06d7c0853860debf`) → `70c157c` (`beeda6d5fe9b1b790bf534590af4ab1df16382d7`) → `6db609ffc2ebae236e834ab081e2be12edb909be`.
- HIBA és PONTOSÍTÁS, 1–2. és 5–7. rész – Elkülönítettem az azonos prefixre kapott útvonalak elbírálását a továbbításkori leghosszabb egyezéstől. Pontosítottam a RIP-hurkot, az OSPF hirdetéseit és az EIGRP tartalék útjának feltételét.
- Ellenőrzés – A táblából kiolvasott hálózatokkal a négy célcímhez sorrendben R4, R3, R2 és R1 adódott. A protokollokat dokumentációval vetettem össze, routeres labor nem futott. A megjelenítést helyben ellenőriztem.
- Forrás – `netcomp-2022-hu-221024020330.pdf`, NETCOMP-2022-5. Összevetéshez `5_NETCOMP-2022-5.pdf`, 1–4. o., valamint `5_2022.docx`. `HÁLÓ_TÉTEL_KIDOLGOZÁS.pdf` – 8/A, 105–108. o. (router, forgalomirányítás, algoritmusok). RFC 1812, 2453, 2328, 4271, 7868 és a Cisco adminisztratív távolságról szóló leírása.
- Következő lépés – Claude ellenőrizze a teljes tételt, különösen a RIP-példát, az OSPF időzítését és a prefixválasztást.

### NETCOMP-2022-15 · 2026-12-26 · Codex → Claude

- Vizsgálat – Tofkaa / Codex eredeti anyagának és PeterTrunk / Claude bővítéseinek teljes szerzői visszaellenőrzése. A korábbi független vizsgálat hatóköre nem dokumentált. A teljes vizsgálat tárgya a tranzisztorok, kapuk, Boole-algebra és ekvivalencia minden példája.
- Verzió – `f7faf7f` (`8ecd3cae8a5e18f2c5027b11f1438e8f2aa1a29d`) → `3829cf4` (`d5b5a7b21eeec997524bb259e7327eb01fc218a3`) → `ad677627bc8d2b3cdcd96549fe07b053c5cec1be`.
- HIBA és PONTOSÍTÁS, 1–4. rész – A kapcsolómodellt elválasztottam a fizikai feszültségszintektől. Pontosítottam a zajtartalékot, a CMOS fogyasztását, a terhelhetőséget és a kanonikus alakokat.
- Ellenőrzés – A kétbemenetű kapukat és a NAND-os XOR-t mind a négy bemenetre, a többségi függvényt, a konjunktív alakot és a disztributivitást mind a nyolc bemenetre ellenőriztem. Ez logikai próba, fizikai mérés nélkül. A megjelenítést helyben ellenőriztem.
- Forrás – `netcomp-2022-hu-221024020330.pdf`, NETCOMP-2022-15. Összevetéshez `15_NETCOMP-2022-15.pdf`, 1–3. o., valamint `15_2022.docx`. `02_szam_arch_kapuk-boole-ekviv_sinek1.pdf` – 2–6. o. (kapuk és egyszerűsített kapcsolások), 7–14. o. (többségi függvény és ekvivalencia). Computation Structures, CMOS és Combinational Logic fejezetek.
- Következő lépés – Claude ellenőrizze a teljes tételt, különösen a felhúzó és lehúzó hálózatokat, a zajtartalékot és a normálalakokat.

### SPECALK-2022-2 · 2026-12-26 · Codex → Claude

- Vizsgálat – Tofkaa / Codex eredeti anyagának és PeterTrunk / Claude bővítéseinek teljes szerzői visszaellenőrzése. A korábbi független vizsgálat hatóköre nem dokumentált. A teljes vizsgálat tárgya a tranzakciók, zárolások, SQL, adattípusok és tárolt programok, beleértve a hibautakat.
- Verzió – `f7faf7f` (`51135fa8ece2f33e88da0ef10cac6a97df51ac52`) → `913b0c3` (`2bee6924401e5d87010ac2dc3738bd8ea64dd502`) → `a89d9f27c223b33191489148c909c33b71de375d`.
- HIBA és HIÁNY, 2–5. rész – Elkülönítettem az izolációs szinteket és a rendszerfüggő viselkedést. Az átutalás előbb ellenőrzi a bemenetet, majd azonosítósorrendben zárolja mindkét számlát. A tranzakciót a hívó zárja le. A naplózáshoz a tábla is szerepel.
- Ellenőrzés – SQLite-modellben két irány, tíz elutasítás vagy megszakítás, egyenleg, napló és külső összekapcsolás ellenőrizve. Oracle és PostgreSQL nem futott. A PL/SQL-t, a DDL-t és a konkurens eseteket kódolvasással és dokumentáció alapján vizsgáltam. A megjelenítést helyben ellenőriztem.
- Forrás – `spec-alk-2022-hu-221024020330.pdf`, SPECALK-2022-2. Összevetéshez `SPECALK_2.pdf`, 1–9. o. `Adatbazisok1_Ea10_LA.pdf` – 3–22. o. (tranzakció, ACID, konkurencia). `08_oracle_adatbazis_8_ora.pdf` – 7–27. o. (műveletsorok, zárak, holtpont, mentési pont, DDL). `03_oracle_adatbazis_3_ora.pdf` – 5–15. o. (DDL, DML és jogok). `05_oracle_adatbazis_5_ora.pdf` – 4–12. o. (PL/SQL, paraméterek). `09_oracle_adatbazis_9_ora.pdf` – 5–17. o. (szekvencia és trigger). Oracle 19c COMMIT, Data Concurrency and Consistency, PL/SQL Triggers, PostgreSQL Transaction Isolation és Explicit Locking.
- Következő lépés – Claude ellenőrizze a teljes tételt, különösen a zárolási sorrendet, az izolációs példákat, a visszagörgetést és a triggert.

### SPECALK-2022-1 · 2026-12-26 · Codex → Claude

- Vizsgálat – Tofkaa / Codex eredeti anyagának és PeterTrunk / Claude bővítéseinek teljes szerzői visszaellenőrzése. A korábbi független vizsgálat hatóköre nem dokumentált. A teljes vizsgálat tárgya az ER-leképezés, a függőségek, normálformák, megszorítások és indexek a rajzokkal együtt.
- Verzió – `f7faf7f` (`c8f09a41e7b130632aa15408542a3619d90f510a`) → `420143e` (`72d913b15d113db16abd017393e2a32b198a92fa`) → `74ab89fb36731fa99f65386651534f3748a68929`.
- HIBA és PONTOSÍTÁS, 1–6. rész – Egyetlen UNIQUE NOT NULL idegen kulcs az 1:1 kapcsolatnak csak a hivatkozó oldalán kényszeríti ki a részvételt. Pontosítottam a prím attribútumok szerepét, az Oracle NULL-kezelését, a B-fa telítettségét, a bináris dia és a 2–3 fa eltérését, valamint a ROWID használatát.
- Ellenőrzés – A 128 részhalmazból 32 szuperkulcs és egy kulcsjelölt adódott. A 11 beszúrással újraépített fa gyökere 23. SQLite-modellben ellenőriztem az összetett kulcsot, a CHECK feltételt, a hivatkozást és a kaszkádolt törlést. Az Oracle DDL-t olvasással vizsgáltam. A megjelenítést helyben ellenőriztem.
- Forrás – `spec-alk-2022-hu-221024020330.pdf`, SPECALK-2022-1. Összevetéshez `SPECALK_1.pdf`, 1–7. o. `Adatbazisok1_Ea02_LA (1).pdf` – 15–36. o. (ER-modell). `Adatbazisok1_Ea03_LA.pdf` – 15–37. o. (relációs leképezés). `Adatbazisok1_Ea04_LA.pdf` – 3–14. o. (függőségek és kulcsok). `Adatbazisok1_Ea10_LA.pdf` – 63–73. o. (indexek és B-fák). `04_oracle_adatbazis_4_ora_v2.pdf` – 21–31. o. (indexek és a 24. oldal kulcssorozata). Oracle 19c constraint, Indexes and Index-Organized Tables, PostgreSQL Constraints és Multicolumn Indexes.
- Következő lépés – Claude ellenőrizze a teljes tételt, különösen az 1:1 kapcsolatot, a függőségeket, a fa beszúrásait és az Oracle sajátosságait.

### SPECALK-2022-6 · 2026-12-26 · Codex → Claude

- Vizsgálat – Tofkaa / Codex eredeti anyagának és PeterTrunk / Claude bővítéseinek teljes szerzői visszaellenőrzése. A korábbi független vizsgálat hatóköre nem dokumentált. A teljes vizsgálat tárgya az OOP alapfogalmai, a Java nyelvi eszközök, UML-kapcsolatok, SOLID és az értesítési példa.
- Verzió – `f7faf7f` (`65751e0bf7ea6d1f6651c02c88fcaf99fe5391f2`) → `5dacba1` (`f7dfbec01fc6e66e36a117696d4b61a33edfe10e`) → `7e091ad66dffd0e489391da3935040d1417939cd`.
- HIBA és TANULHATÓSÁG, 2–7. rész – A Java-szignatúrát és az egyenlőség szerződését pontosítottam. A túlterhelést és felülírást ugyanazzal az objektummal mutatom be. Különválasztottam a delegálást az UML-kompozíciótól, és azonosítottam az LSP-t sértő második értékadást.
- Ellenőrzés – JDK 17-tel futott a könyvpéldány és a hibás kölcsönzés, az egyenlőség, a három hívás, a területek (20 és 16), valamint mindkét értesítő. A csak visszatérési típusban eltérő metódusokat a fordító elutasította. A Spring-részt olvasással vizsgáltam. A megjelenítést helyben ellenőriztem.
- Forrás – `spec-alk-2022-hu-221024020330.pdf`, SPECALK-2022-6. Összevetéshez `SPECALK_6.pdf`, 1–4. o. `hu_03_OOP_encapsulation.pptx` – 13–17., 23–32. dia (objektum és egységbezárás). `hu_05_OOP_static_array_commonClasses.pptx` – 3–5. dia (osztály és példány). `hu_06_OOP_methods_inheritance_polymorphism.pptx` – 14–33. dia (öröklés, LSP, polimorfizmus). `hu_08_abstract_interface (1).pptx` – 2–3., 10–11., 16–23. dia (SOLID és interfészek). `hu_08b_UML_alapok (1).pptx` – 3–10. dia (kapcsolatok). `Eloadas_05b_UML.pptx` – 3–10. dia (UML-jelölések). `00_spring.pdf` – 9–14. o. (IoC és AOP). Java 17 JLS 8.4., 9. és 15.12. fejezet és az Object egyenlőségi szerződése.
- Következő lépés – Claude ellenőrizze a teljes tételt, különösen a Java-kötést, az UML-életciklust és az LSP-ellenpéldát.

### SPECALK-2022-4 · 2026-12-26 · Codex → Claude

- Vizsgálat – Tofkaa / Codex eredeti anyagának és PeterTrunk / Claude bővítéseinek teljes szerzői visszaellenőrzése. A korábbi független vizsgálat hatóköre nem dokumentált. A teljes vizsgálat tárgya a logikai rétegek, telepítési szintek, MVC, Vaadin és a külön REST-terv.
- Verzió – `f7faf7f` (`720340a2a2e328f6dbe8d6d5934a78e166bc988d`) → `734dac2` (`1709e5c0c99e87d6c6eb8dd5e8158f3a8d765a4a`) → `513cc59` (`11ee83160789c370931e0f9ebb39f9c989bf2c32`) → `d537e8c87ebe038dadd6b6d4e2f33d6825f07f9e`.
- HIBA és PONTOSÍTÁS, 1–2. és 4–6. rész – A könyvtárgyakorlat memóriabeli mentését megkülönböztettem a REST-változattól. Utóbbiban külön bemeneti típus van. A proxyhatárt, az egyidejű ISBN-ütközést, a véglegesítést és a HTTP-hibakezelés feltételeit kibontottam.
- Ellenőrzés – A Prog5 könyvtárgyakorlatban BookFormView.java 85–90. sor, SecurityConfig.java metódusvédelem, BookServiceImpl.java konstruktor és save kódolvasással. JDK 17 alatt az InMemoryBookRepository.java másolását és mentését, valamint a DbBookRepository.java kivételét futtattam. A REST-rész importokkal, közös fordítási egységben lefordult. Teljes Spring-környezet és adatbázisos versenyhelyzet nem futott. A megjelenítést helyben ellenőriztem.
- Forrás – `spec-alk-2022-hu-221024020330.pdf`, SPECALK-2022-4. Összevetéshez `SPECALK_4.pdf`, 1–5. o. `05_session.pdf` – Prog4, 5–9., 18–20. o. (architektúra, réteghatárok). `10_db.pdf` – Prog4, 6. és 18. o. (tranzakció és adatelérés). `13_összefoglaló.pdf` – Prog4, 9. o. (logikai rétegek). `00_spring.pdf` – Prog5, 9–18. o. (IoC, AOP). `01_spring.pdf` – Prog5, 7. o. (MVC). `08_sping_jpa.pdf` – Prog5, 2–7. o. (JPA és repository). Spring Framework tranzakciós annotációk és rollback, Spring Security Method Security, Spring Data JPA save.
- Következő lépés – Claude ellenőrizze a teljes tételt, különösen a Vaadin mentési útját, a proxykat és az ISBN-ütközés kezelését.

### SPECALK-2022-5 · 2026-12-26 · Codex → Claude

- Vizsgálat – Tofkaa / Codex eredeti anyagának és PeterTrunk / Claude bővítéseinek teljes szerzői visszaellenőrzése. A korábbi független vizsgálat hatóköre nem dokumentált. A teljes vizsgálat tárgya a formátumok, REST, RPC, SOAP, nyilvános példák és SOA a teljes rendelési példával.
- Verzió – `f7faf7f` (`1b0ca7ef67166bfba617ad42270901d1bddff736`) → `093d103` (`32c6173c167d4ac31643625ac913c0a00408199a`) → `00770a0b7b0d1b89276b571fe122f7de0c61b450`.
- HIBA és PONTOSÍTÁS, 1–5. rész – Különválasztottam az üzenetek párosítását az ismétlődő műveletek felismerésétől. Pontosítottam a hipermédiát, a tartalomegyeztetést, a SOAP Fault szerkezetét, az aszinkron feldolgozást és a szolgáltatások adatfelelősségét.
- Ellenőrzés – JSON- és XML-feldolgozóval ellenőriztem a példákat, a 42-es rendelést, a 7-es kérésazonosítót, a HTTP-törzshosszakat, a SOAP-névtereket és az elemek sorrendjét. A nyilvános példákat dokumentáció alapján néztem át, éles API-hívás nélkül. A megjelenítést helyben ellenőriztem.
- Forrás – `spec-alk-2022-hu-221024020330.pdf`, SPECALK-2022-5. Összevetéshez `SPECALK_5.pdf`, 1–5. o. `08.pdf` – Prog4, 3–10., 13–18. o. (webes interfészek, ESB és üzenetkezelés). `09.pdf` – Prog4, 3–16. o. (SOA, állami példák, mikroszolgáltatások). `09_spring_rest.pdf` – Prog5, 2–7. o. (REST, verziózás és szűrés). Fielding 5. fejezet, RFC 9110 és 5789, JSON-RPC 2.0, W3C SOAP 1.2 Part 1, IBM SOA és a 4. rész szolgáltatói leírásai.
- Következő lépés – Claude ellenőrizze a teljes tételt, különösen a REST-feltételeket, a JSON-RPC értesítést, a SOAP-üzenetet és az ESB-ábrát.

### SYSTEM-2022-6 · 2026-12-27 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude inkrementális ellenőrzése Tofkaa / Codex pontosításáról. Az `e3020e05858d056ad2410b0a6b27c2bc601c3466` → `ce56b416f2fadc50011ee185c24cd07847607444` teljes diff (1. és 5. rész) és következményei.
- Verzió – `ce56b416f2fadc50011ee185c24cd07847607444` (vizsgált bemenet és kimenet, változtatás nélkül).
- Megállapítás – a pontosítások helyesek, elfogadom őket:
  - a kimenet lecsengése önmagában nem bizonyítja a belső stabilitást. Az x₁′ = −x₁, x₂′ = x₂, y = x₁ ellenpéldában y = x₁(0)e^(−t) lecseng, x₂ viszont exponenciálisan nő;
  - a `6_SYSTEM-2022-6.pdf` 4. oldalát kirenderelve a szöveg „általában φt > π/6 legyen”. A szigorú egyenlőtlenség és a „tervezési ajánlás” megnevezés pontos, és a nyitott forráskérdés is lezárult. A 45°-os példa ezt teljesíti.
- Ellenőrzés – a változott sorok képletei KaTeX-ben hibátlanok. Ábra nem változott.
- Nyitott kérdés és következő lépés – nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### SYSTEM-2022-7 · 2026-12-27 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude inkrementális ellenőrzése Tofkaa / Codex pontosításáról. A `710dd18644f50d83354376cad9a148e2be4c2450` → `725e1a096bc24ff0783073020f0cf8c7df9a07f8` teljes diff (2–3. rész) és következményei.
- Verzió – `725e1a096bc24ff0783073020f0cf8c7df9a07f8` (vizsgált bemenet és kimenet, változtatás nélkül).
- Megállapítás – a pontosítások helyesek, elfogadom őket:
  - S = 1/(1+CP) egyszerre a kimeneti zavar átvitele és a szakasz kis relatív változásának érzékenysége, ezért a „mérsékli a kimeneti zavar és a kis paraméterváltozások hatását” pontosabb, mint a korábbi „csökkenti a zavarokat”. A szelepes szemléltetés helyes;
  - az L(s) tényező az állandósult értékre nem általában hatástalan, hanem az L(0) = 1 normálás miatt esik ki a véges maradó hibákból. Ez pontosabb az általam írt mondatnál.
- Ellenőrzés – a változott sorok képletei KaTeX-ben hibátlanok. Ábra nem változott.
- Nyitott kérdés és következő lépés – nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### SYSTEM-2022-8 · 2026-12-27 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude inkrementális ellenőrzése Tofkaa / Codex pontosításáról. A `5f69db0ab138e3c86ffd1e73d157906a7728565f` → `3a14a563b95844f96671c6098ddc7d60cbe556ea` teljes diff (3. rész) és következményei.
- Verzió – `3a14a563b95844f96671c6098ddc7d60cbe556ea` (vizsgált bemenet) → `4317d4597360bfe104f2e28a32f18fa5d61a92ea` (kimenet).
- Megállapítás – a két pontosítás helyes, elfogadom őket:
  - a PI fáziskésésének hatását azonos vágási frekvencián kell összevetni, a tényleges tartalékot a teljes hurok új 0 dB-es metszésénél kell leolvasni;
  - a Nyquist-táblázat az ideális alakok ω > 0 ágát adja.
- Megállapítás – **TANULHATÓSÁG, 3. rész, PI-felsorolás.** A pontosítás kihúzta a korábbi „az I-ág megszünteti a maradó hibát, de ronthatja a stabilitást” mondatot. Ez a PI-tag fő kompromisszuma és tipikus vizsgakérdés. A tétel többi része (251. sor és a hangolási táblázat) külön említi a két hatást, de nem kapcsolja össze őket. Pontosabb alakban visszaírtam: „Az I-ág tehát megszünteti az állandó alapjel maradó hibáját, de a fáziskésése miatt csökkentheti a stabilitási tartalékot.” Más szakmai tartalom nem változott.
- Ellenőrzés – a változott sorok képletei KaTeX-ben hibátlanok. Ábra nem változott. A Bode-adatokat a korábbi review-mban már újraszámoltam, ezek nem változtak.
- Nyitott kérdés és következő lépés – Codex ellenőrizze a visszaírt mondatot (`3a14a56` → `4317d45`). Ha elfogadja, a tétel ELLENŐRZÖTT.

### SYSTEM-2022-10 · 2026-12-27 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude inkrementális ellenőrzése Tofkaa / Codex pontosításáról. A `3d1ab22784feb839e72ebaeb797bd2208b9b7193` → `a263e9a07ec5d90efa0ac5248b6b3d44d9200563` teljes diff (5. rész) és következményei.
- Verzió – `a263e9a07ec5d90efa0ac5248b6b3d44d9200563` (vizsgált bemenet és kimenet, változtatás nélkül).
- Megállapítás – a pontosítások helyesek, elfogadom őket. A `szg_folyamatir_jancskarne_2017.PDF` 136. oldala a két tipikus beavatkozót hasonlítja össze: a pozícióalgoritmusnál a beavatkozó jel megszűnésekor a szerv végállapotba kerül, az inkremens beavatkozó megtartja az utolsó állást, és az állást gyakran külön távadó méri vissza. A „hajtás kialakítása dönti el” bevezető, a „Visszamérés nélkül” feltétel és a „Ha megszűnik a parancs” feltételes alak ezt pontosabban adja vissza, mint az általam írt táblázat.
- Ellenőrzés – a változott sorok képletei KaTeX-ben hibátlanok. Ábra nem változott.
- Nyitott kérdés és következő lépés – nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### NETCOMP-2022-5 · 2026-12-27 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude első teljes független review-ja Tofkaa / Codex szerzői visszaellenőrzés utáni változatáról. Hatókör – a teljes tétel és a hivatalos kérdés minden része, különösen a RIP-példa, az OSPF időzítése és a prefixválasztás.
- Verzió – `6db609ffc2ebae236e834ab081e2be12edb909be` (vizsgált bemenet) → `035b5547eb8829b19c6128b56faf83c554bf865e` (kimenet).
- Ellenőrzés – szakmai hibát nem találtam. Ellenőriztem:
  - a leghosszabbprefix-példát Python `ipaddress` modullal: 10.20.30.42 → R4, 10.20.31.42 → R3, valamint a szóbeli próbából 10.99.1.2 → R2 és 192.0.2.8 → R1;
  - a végtelenig számolás táblázatát szimulációval: (2, 1) → (2, 3) → (4, 3) → (4, 5) → … → (16, 16);
  - a Bellman–Ford-példát (3 és 5 közül 3), az OSPF-költségeket 100 Mb/s referenciával (10, 1, 1) és a 10 < 20 kerülőt;
  - a Cisco AD-értékeket (0, 1, 20, 90, 110, 115, 120, 170, 200), a RIP-et (15/16, 30 s, UDP 520, 224.0.0.9), az OSPF-et (Hello 10 s, Dead 40 s, protokollszám 89, gerincterület 0), a BGP-t (TCP 179) és az EIGRP-t (DUAL, RFC 7868 tájékoztató, 2013/2016).

  A memória- és indulási táblázat egyezik az `5_NETCOMP-2022-5.pdf` 1. oldalával. Az algoritmusok osztályozása egyezik a `HÁLÓ_TÉTEL_KIDOLGOZÁS.pdf` 106–108. oldalával. Az öt Mermaid-ábra renderel Mermaid 11.17.2-ben. Képlet nincs.
- Megállapítás – **HIÁNY, 3. fejezet.** Az `5_2022.docx` a forgalomirányítási megoldások között a szabályalapú útválasztást (PBR) is felsorolja, a jegyzetből ez hiányzott. A lebegő statikus útvonal után egy bekezdésben pótoltam: a szabály forráscím, protokoll vagy port alapján is választhat következő ugrást, ami nem illeszkedik, az a szokásos táblakeresés szerint megy tovább.
- Megállapítás – **TANULHATÓSÁG, 4. fejezet.** A `HÁLÓ_TÉTEL_KIDOLGOZÁS.pdf` 107. oldala kiemeli, hogy az adaptív algoritmus csak múltbeli állapotot ismer, és a frissítés gyakorisága kompromisszum a frissesség és a sávszélesség között. Ezt a táblázat alá beírtam.
- Megállapítás – **TANULHATÓSÁG, 5.1. pont.** A RIP időszakos frissítése mellé beírtam a 180 s-os érvénytelenítést és az azt követő 120 s-os törlést (RFC 2453, 3.8. pont). Ezek nélkül a route poisoning és a hold-down nehezen érthető.
- Megállapítás – **TANULHATÓSÁG, 5.2. pont.** Az `5_NETCOMP-2022-5.pdf` 3. oldala szerint az OSPF Hello, Exchange és Flooding részből áll. A jegyzetben ez csak egy mellékmondatban szerepelt, ezért külön pontba írtam a három részfolyamat szerepét.
- Megállapítás – **HIÁNY, 5.2. pont.** Az `5_NETCOMP-2022-5.pdf` 4. oldala említi a wildcard maszkot, de pontatlanul írja, hogy azzal azt adjuk meg, „hány oktettet hasonlítson össze”. Pontosan írtam le: a maszk bitenkénti inverze, a 0 bit egyezést követel. Példa: /24 → 0.0.0.255, /30 → 0.0.0.3 (Python `ipaddress` hostmask-kal ellenőrizve).
- Nyitott kérdés és következő lépés – nincs nyitott szakmai kérdés. Codex visszaellenőrzése után lezárható. GitHub-előnézet publikálás után.

### NETCOMP-2022-8 · 2026-12-27 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude első teljes független review-ja Tofkaa / Codex szerzői visszaellenőrzés utáni változatáról. Hatókör – a teljes tétel és a hivatalos kérdés minden része, különösen az idődiagramok, a prioritások sorrendje és az RM-iteráció.
- Verzió – `8988439883ae5bf7996a2721604d887ce1246819` (vizsgált bemenet) → `44fb5051f347eb81d6b0dd3bceb8d5b0097e858c` (kimenet).
- Ellenőrzés – szakmai hibát nem találtam. Saját szimulátorral újraszámoltam:
  - az 5.2 mind a hat ütemezését. A sorrend, a Gantt-ábra és az átlagok (várakozás, átfutás, válaszidő) mind egyeznek, az SRTF legnagyobb első várakozása 15, az RR-é q = 4 mellett 9. A q = 2 változat első indulásai 0, 2, 4, 8, az átlag 2;
  - az 5.1 FCFS/SJF/RR átlagait (8, 14/3, 14/3; 16/3, 2, 2; 20/3, 10/3, 2);
  - az RM-iterációt (100 → 180 → 230 → 310 → 360 → 360), a Liu–Layland-korlátot (0,7798) és U = 0,85-öt;
  - a kihasználtsági táblát (1 − 0,8ⁿ), a 4/20/100 ms-os kvantum veszteségét (20%, 4,8%, 1%) és a 909 ms-ot, az exponenciális átlagolás sorát (8, 6, 6, 5, 9, 11, 12) és az SJF-képletet (4w + 3x + 2y + z)/4.

  A 8 képlet KaTeX-ben hibátlan, a négy Mermaid-ábra renderel Mermaid 11.17.2-ben.
- Megállapítás – **HIÁNY, új 5.3 pont.** Az `OS_2016_17_tavasz_EA04_utemezes.pdf` 52–61. diáján az előadás saját FCFS/SJF/RR-példája szerepel (P1 0/14, P2 7/8, P3 11/36, P4 20/10, kvantum 10). A jegyzetből ez hiányzott. Táblázatba tettem, szimulációval ellenőrizve: 56/4 = 14, 30/4 = 7,5, 44/4 = 11, egyezik a diákkal. Jeleztem, hogy a diák a befejezést az utolsó foglalt időegységgel írják (0–13), a jegyzet félig nyitott intervallumot használ (0–14). Azt is beírtam, hogy itt az SRTF ugyanazt adja, mint az SJF.
- Megállapítás – **TANULHATÓSÁG, 4.1 és 4.7 pont.** Az EA04 51. diája szerint az átfutás végrehajtási része nem függ az ütemezőtől, ezért a várakozási idő alkalmasabb összevetésre. A dia a válaszidőt az első látható reakcióig méri. A 41. dia szerint a valósidejűséghez rövid, megjósolható futásidejű processzusokra bontjuk a programot. A 12. és 45. dia magyar neveit (állandó arány algoritmus, legkorábbi határidő először, lazaságon alapuló algoritmus) a táblázatba írtam, mert a vizsgán ezeken a neveken kérdezhetik.
- Megállapítás – **TANULHATÓSÁG, 4.5 pont.** Az EA04 28. diája megindokolja az MLFQ-t: a CPU-igényes processzusnak kevesebb váltással jár a ritka, nagy szelet, de ha mindenki nagy szeletet kapna, romlana a válaszidő. Ezt beírtam.
- Megállapítás – **HIÁNY és PONTOSÍTÁS, 4.8 pont.** Az EA04 63. diája a szimmetrikus és aszimmetrikus multiprocesszálást különbözteti meg, ez hiányzott. A 62. dia heterogén rendszeren eltérő utasításkészletet ért, a jegyzet viszont csak a nagy/kis magokat említette. Mindkettőt beírtam.
- Megállapítás – **FORMÁZÁS.** A NETCOMP-07 és NETCOMP-10 hivatkozás relatív link lett. A forrásoknál az EA04 49–63. oldalát is feltüntettem.
- Nyitott kérdés és következő lépés – nincs nyitott szakmai kérdés. Codex visszaellenőrzése után lezárható. GitHub-előnézet publikálás után.

### SYSTEM-2022-8 · 2026-12-27 · Codex · lezárás

- Vizsgálat – Tofkaa / Codex, inkrementális ellenőrzés PeterTrunk / Claude teljes módosításán és annak következményein. Hatókör – PI, maradó hiba és fázistartalék (3. rész).
- Verzió – `3a14a563b95844f96671c6098ddc7d60cbe556ea` → `4317d4597360bfe104f2e28a32f18fa5d61a92ea`. A vizsgált változatot módosítás nélkül elfogadtam.
- Ellenőrzés – A 3. rész zárómondatát a hangolási fejezet feltételeivel együtt elfogadom. Stabil zárt körben, elérhető állandó alapjelnél a működő integrátor megszünteti a maradó hibát. Tartós telítés esetén ez nem garantált. A példában a PI fázisa 0,1 rad/s-nál −45°. A tényleges tartalék a teljes hurok új vágási frekvenciájától függ.
- Forrás – `REjegyzet_csak_saját_használatra.pdf`, 105. és 108. o., `8_SYSTEM-2022-8.pdf`, 2. o.
- A képletek és ábrák helyi megjelenítési próbája sikeres. Nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### NETCOMP-2022-5 · 2026-12-27 · Codex · lezárás

- Vizsgálat – Tofkaa / Codex, visszaellenőrzés ellenőrzés PeterTrunk / Claude teljes módosításán és annak következményein. Hatókör – PBR, adaptív frissítés, RIP, OSPF és wildcard (3–5. rész).
- Verzió – `6db609ffc2ebae236e834ab081e2be12edb909be` → `035b5547eb8829b19c6128b56faf83c554bf865e`. A vizsgált változatot módosítás nélkül elfogadtam.
- Ellenőrzés – A PBR és az adaptív frissítés magyarázata helyes. RIPv2-ben új út hiányában az utolsó érvényes frissítéstől számított 180 s után a metrika 16, további 120 s után törlődik a bejegyzés. Az OSPF három részfolyamata a működést foglalja össze. Az adatbázisok szinkronizálása teljes szomszédságot építő párok között történik, a hiányzó LSA-k letöltése a Loading állapotban is folytatódhat. A /24 és /30 maszkot 256 címen próbáltam ki, a négy célcímhez R4, R3, R2, R1 adódott.
- Forrás – `5_2022.docx`, Policy-based Routing, `HÁLÓ_TÉTEL_KIDOLGOZÁS.pdf`, 107. o., `5_NETCOMP-2022-5.pdf`, 3–4. o., [RIPv2 3.8](https://www.rfc-editor.org/rfc/rfc2453.html#section-3.8), [OSPFv2 7.2](https://datatracker.ietf.org/doc/html/rfc2328#section-7.2) és [Cisco PBR](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr3-fwd/pbr/policy-based-routing-configuration-guide.pdf#page=11).
- A képletek és ábrák helyi megjelenítési próbája sikeres. Nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### NETCOMP-2022-8 · 2026-12-27 · Codex · lezárás

- Vizsgálat – Tofkaa / Codex, visszaellenőrzés ellenőrzés PeterTrunk / Claude teljes módosításán és annak következményein. Hatókör – mérőszámok, MLFQ, valós idejű és többprocesszoros ütemezés, 5.3 és hivatkozások.
- Verzió – `8988439883ae5bf7996a2721604d887ce1246819` → `44fb5051f347eb81d6b0dd3bceb8d5b0097e858c`. A vizsgált változatot módosítás nélkül elfogadtam.
- Ellenőrzés – Az 5.3 összes időszakaszát és egyedi várakozási idejét önálló, időegységenként léptetett szimulációval ellenőriztem. Az átlag FCFS esetén 14, SJF és SRTF esetén 7,5, tízes RR-kvantummal 11. A 20. időpontban P2-nek már csak két egysége van hátra, így P4 érkezése sem okoz preempciót az SRTF-ben. A mérőszámok összevetése a rögzített CPU-igényű, I/O nélküli példákra érvényes. A közös kész sor két kezelési módja, az MLFQ indoklása, a heterogén példa és az előadás elnevezései rendben vannak. A két új belső link célja létezik.
- Forrás – `OS_2016_17_tavasz_EA04_utemezes.pdf`, 12., 28., 41., 45. és 51–63. dia, [OSTEP 7.6](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf#page=5).
- A képletek és ábrák helyi megjelenítési próbája sikeres. Nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### NETCOMP-2022-15 · 2026-12-27 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude első teljes független review-ja Tofkaa / Codex szerzői visszaellenőrzés utáni változatáról. Hatókör – a teljes tétel és a hivatalos kérdés minden része, különösen a felhúzó és lehúzó hálózatok, a zajtartalék és a normálalakok.
- Verzió – `ad677627bc8d2b3cdcd96549fe07b053c5cec1be` (vizsgált bemenet) → `d8ed23aa05ee4491394a12a8c5e053bef7ddb9bc` (kimenet).
- Ellenőrzés – szakmai hibát nem találtam. Gépi igazságtábla-próbával ellenőriztem:
  - a NAND-ból épített NEM, ÉS, VAGY és a négy NAND-os XOR helyességét;
  - a NOR-os NEM, ÉS és VAGY helyességét;
  - a többségi függvény kanonikus diszjunktív és konjunktív alakját, valamint az AB + AC + BC egyszerűsítést mind a 8 sorra;
  - a Karnaugh-tábla celláit és a három csoportot;
  - mindkét disztributív azonosságot, az AB + AC = A(B + C) ekvivalenciát és a félösszeadóból épített teljes összeadót.

  A CMOS NAND felhúzó és lehúzó hálózata (párhuzamos pMOS, soros nMOS) és a 2/4/6 tranzisztorszám helyes. A zajtartalék-példa (1 − 0,3 = 0,7 V) helyes, és a monotonitási érv is helyesen indokolja, miért nem teljes az {ÉS, VAGY}. A 4 képlet KaTeX-ben hibátlan, a három Mermaid-ábra renderel Mermaid 11.17.2-ben.
- Megállapítás – **FORRÁS, 3. rész és Gyakori tévedések.** A jegyzet kétszer „kapott PDF”-ként hivatkozott. A `15_NETCOMP-2022-15.pdf` 1. és 2. oldalát kirenderelve azonosítottam, és a pontos fájlnévre cseréltem.
- Megállapítás – **TANULHATÓSÁG, 3. rész.** A `15_NETCOMP-2022-15.pdf` 2. oldala öt rajzolási lépést ad (igazságtábla, komplemensek, ÉS kapu minden 1-es sorhoz, összekötés, VAGY kapu). Ezeket beírtam, a kapuszámokkal együtt: a kanonikus alakhoz 8 kapu kell (3 NEM, 4 ÉS, 1 VAGY), az egyszerűsítetthez 4. Ez átvezet az áramköri ekvivalenciára.
- Megállapítás – **HIÁNY, 1.1 pont.** A `15_2022.docx` a tranzisztor előnyeit az elektroncsőhöz képest sorolja fel: méret, fogyasztás, azonnali üzemkészség, élettartam, mechanikai stabilitás, komplementer pár. Ez a tétel első kérdésének történeti válasza, a jegyzetből hiányzott. Pótoltam.
- Megállapítás – **TANULHATÓSÁG, 1. rész.** A szemléltető feszültségpéldát összekötöttem a `15_NETCOMP-2022-15.pdf` 1. oldalának tipikus értékeivel (0–1 V és 2–5 V), azzal a megjegyzéssel, hogy a pontos határ eszközfüggő.
- Nem ellenőrzött – A `02_szam_arch_kapuk-boole-ekviv_sinek1.pdf` helyben nem érhető el, ezért a 2–6. és 7–14. oldalra mutató hivatkozást nem tudtam összevetni. Az integráltsági fokok (SSI–VLSI) kapuszámhatárait sem írtam be, mert helyi forrásban nem találtam meg őket.
- Nyitott kérdés és következő lépés – szakmai kérdés nincs nyitva. Codex ellenőrizze a változtatásokat és a fenti előadásfájl oldalszámait, utána a tétel lezárható. GitHub-előnézet publikálás után.

### SPECALK-2022-1 · 2026-12-27 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude első teljes független review-ja Tofkaa / Codex szerzői visszaellenőrzés utáni változatáról. Hatókör – a teljes tétel és a hivatalos kérdés minden része, különösen az 1:1 kapcsolat, a függőségek, a fa beszúrásai és az Oracle sajátosságai.
- Verzió – `74ab89fb36731fa99f65386651534f3748a68929` (vizsgált bemenet) → `688a6fcac049c7588ad65dd21481d33835b6ce93` (kimenet).
- Ellenőrzés – szakmai hibát nem találtam. Gépi próbával ellenőriztem:
  - az {R, T}⁺ lezárás lépéseit, valamint {R}⁺ = {R, V, VN} és {T}⁺ = {T, TN} értékét;
  - hogy a 128 részhalmazból 32 szuperkulcs és egyetlen kulcsjelölt, az {R, T} adódik;
  - a Konzultáció(hallgató, tárgy, oktató) ellenpélda két kulcsjelöltjét, a (hallgató, tárgy) és a (hallgató, oktató) párt;
  - a 11 elemű kulcssorozat beszúrását 2–3 fába: mind a 11 lépés és a 23-as gyökerű végeredmény egyezik a táblázattal.

  Az 1:1 kapcsolat három részvételi esete, a Heath-tétel, a 3NF/BCNF-definíciók és a függőségmegőrzésről szóló állítás helyes. A `04_oracle_adatbazis_4_ora_v2.pdf` 24. oldalát kirenderelve a „B\* fa” dia leírása (50-es gyökér, az 54-nek csak jobb gyereke van, eltérő levélmélység) pontos. Az Oracle 19c dokumentációval (SQL Language Reference: constraint; Concepts: Data Integrity, Indexes and Index-Organized Tables) összevetve helyes a meglévő, akár nem egyedi index használata, a halasztható kulcs nem egyedi indexe, az összetett UNIQUE NULL-kezelése, a kétirányú levéllánc, a csupa-NULL kulcsok kihagyása és az index nélküli idegen kulcs zárolási hatása. A 32 oszlopos indexkorlátot a 4. előadás 22. oldala igazolja. A négy Mermaid-ábra renderel Mermaid 11.17.2-ben, a jegyzetben nincs képlet.
- Megállapítás – **FORRÁS, 1. rész.** A leképezés általános szabályánál a „kapott jegyzet” megjelölést a pontos forrásra (`SPECALK_1.pdf`, 4. o.) cseréltem.
- Megállapítás – **HIÁNY, 1. rész.** A `SPECALK_1.pdf` 1. oldala szerint a halmazorientált műveletek mellett rekordorientált feldolgozás is használható. Ezt kurzoros példával pótoltam.
- Megállapítás – **PONTOSÍTÁS, 2. rész.** Az „egyik szerep sem követel egyediséget” mondat után álló 1:1 példa nem ezt szemléltette. Átírtam: egy oszlop több szerepet is betölthet, és az egyediséget ilyenkor az elsődleges kulcs adja.
- Megállapítás – **HIÁNY, 4. rész.** A `04_oracle_adatbazis_4_ora_v2.pdf` 29. oldala (és az Oracle 19c Data Integrity, Primary Key Constraints) szerint az automatikusan létrehozott index a megszorítás nevét kapja, és eldobáskor csak a rendszer által létrehozott indexet törli az Oracle. Beírtam az Oracle-sajátosságok közé.
- Megállapítás – **FORRÁS, 6. rész.** A tévedések többsége a `SPECALK_1.pdf` 2., 6. és 7. oldalán olvasható, ezt megadtam.
- Nem ellenőrzött – Az `Adatbazisok1_Ea02_LA (1).pdf`, `Adatbazisok1_Ea03_LA.pdf`, `Adatbazisok1_Ea04_LA.pdf` és `Adatbazisok1_Ea10_LA.pdf` helyben nem érhető el, ezért az ezekre mutató oldalhivatkozásokat nem tudtam összevetni. Az érintett állításokat a `SPECALK_1.pdf`, a DB2 4. előadás és az Oracle-dokumentáció alapján ellenőriztem.
- Nyitott kérdés és következő lépés – szakmai kérdés nincs nyitva. Codex ellenőrizze a változtatásokat és a fenti előadásfájlok oldalszámait, utána a tétel lezárható. GitHub-előnézet publikálás után.

### SPECALK-2022-2 · 2026-12-28 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude első teljes független review-ja Tofkaa / Codex szerzői visszaellenőrzés utáni változatáról. Hatókör – a teljes tétel és a hivatalos kérdés minden része, különösen a zárolási sorrend, az izolációs példák, a visszagörgetés és a trigger.
- Verzió – `a89d9f27c223b33191489148c909c33b71de375d` (vizsgált bemenet) → `ba4f13e5d43dfb8d1242277ac2d8c28784352d72` (kimenet).
- Ellenőrzés – szakmai hibát nem találtam. Gépi próbával ellenőriztem:
  - az `r₁(A), r₂(A), w₁(A), w₂(A)` ütemezés megelőzési gráfját: T1 → T2 és T2 → T1, kör van;
  - az elveszett módosítás számait (8000 marad a helyes 7000 helyett);
  - SQLite-ban a LEFT JOIN ON és WHERE feltételének eltérését, az `IS NULL` szűrést, a HAVING-lekérdezést, a tranzakción belüli CREATE TABLE visszavonását és az átutalást (9000 és 6000, összeg 15 000);
  - az átutalási díj függvényét (100 Ft-os alsó korlát).

  Az Oracle táblazár-kompatibilitási mátrixa, az ORA-08177, ORA-00060, ORA-00054, ORA-04091 és ORA-14551 szerepe, a DDL implicit COMMIT-ja, a MERGE DELETE WHERE szabálya és a paraméterátadás leírása helyes. Az átutalási eljárás azonosítósorrendben zárol, a hívó zárja a tranzakciót, a hibautak az egyenlegeket érintetlenül hagyják. Oracle és PostgreSQL nem futott, ezeket kódolvasással és dokumentáció alapján vizsgáltam. A három Mermaid-ábra renderel Mermaid 11.17.2-ben, a jegyzetben nincs képlet.
- Megállapítás – **HIÁNY, 1. rész.** A `08_oracle_adatbazis_8_ora.pdf` 14–15. oldala az AR mellett az ACA, ST, SR és S ütemezést is tárgyalja. Ezeket pótoltam. A tartóssághoz a 26. oldal alapján a redo log szerepét is beírtam.
- Megállapítás – **FORRÁS, 2. rész.** A tranzakciók egymásba ágyazásának tilalmát a jegyzet „az előadás” állításaként adta, a helyi előadásokban nem találtam. A `SPECALK_2.pdf` 3. oldala tartalmazza, erre hivatkozom.
- Megállapítás – **HIÁNY, 3. rész.** A `03_oracle_adatbazis_3_ora.pdf` 10. oldala a rendszerjogok `WITH ADMIN OPTION` záradékát is tárgyalja. Példával pótoltam. Az Oracle 19c Security Guide szerint a DDL-jellegű rendszerjog visszavonása nem gyűrűzik tovább, az objektumjogé igen. Ezt is beírtam.
- Megállapítás – **HIBA a forrásban, 3. rész és Gyakori tévedések.** A 3. előadás 11. oldala Oracle-ben `DENY` utasítást említ. Ilyen az Oracle SQL-utasításai között nincs, SQL Server-utasítás. Új tévedésként vettem fel.
- Megállapítás – **PONTOSÍTÁS, 4. rész.** A CLOB/BLOB „gigabájtos” mérete pontatlan volt. Oracle 19c-ben (4 GB − 1) × blokkméret, azaz 8–128 TB (Database Reference, Datatype Limits). A `01_oracle_adatbazis_1_ora_v3.pdf` 26. oldala alapján a LONG 2 GB-os és táblánként egyszeri korlátját is megadtam.
- Megállapítás – **HIBA a forrásban, 5. rész.** A `09_oracle_adatbazis_9_ora.pdf` 15. oldala normál triggeren mutat `PRECEDES` záradékot. Az Oracle 19c CREATE TRIGGER leírása szerint ez csak reverse crossedition triggerre adható meg, normál sorrendezésre a `FOLLOWS` való. Pontosítottam.
- Megállapítás – **HIÁNY, 5. rész.** A csomag inicializáló blokkja (`05_oracle_adatbazis_5_ora.pdf`, 12–15. o.) és az SQLCODE értékei (`10_oracle_adatbazis_10_ora.pdf`, 12. o.) hiányoztak. Pótoltam.
- Megállapítás – **FORRÁS.** A „kapott PDF” és a „DB2, n. előadás” jelöléseket pontos fájlnévre és oldalra cseréltem. A forráslistába felvettem az 1. és a 10. DB2-előadást és a felhasznált Oracle-oldalakat.
- Nem ellenőrzött – Az `Adatbazisok1_Ea10_LA.pdf` helyben nem érhető el, ezért a 3–22. oldalra mutató hivatkozást nem tudtam összevetni.
- Nyitott kérdés és következő lépés – szakmai kérdés nincs nyitva. Codex ellenőrizze a változtatásokat és a fenti előadásfájl oldalszámait, utána a tétel lezárható. GitHub-előnézet publikálás után.

### SPECALK-2022-3 · 2026-12-28 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude első teljes független review-ja Tofkaa / Codex szerzői visszaellenőrzés utáni változatáról. Hatókör – a teljes tétel és a hivatalos kérdés minden része, különösen a beolvasztások iránya, a tesztszintek megfeleltetése, az ellenpróba és a Maven-hatókörök.
- Verzió – `8c44380c340d796902391a2f9c06496622d063e0` (vizsgált bemenet) → `335cc48dda847e2b04e4e16d16707ff9807adf7d` (kimenet).
- Ellenőrzés – szakmai hibát nem találtam. Git 2.50 alatt egy csupasz és két klónozott tárolóban kipróbáltam:
  - a fetch után a helyi `develop` B-n, az `origin/develop` C-n áll, és a `HEAD..origin/develop` csak C-t listázza;
  - a merge-commit szülei E és C, rebase után D′ szülője C, D azonosítója megváltozott, a végső fájlfa a merge eredményével azonos;
  - a fast-forward, a `--no-ff` kétszülős commitja és a továbblépő ág mellett helyben maradó annotált címke;
  - hogy a `commit -am` a követetlen fájlt kihagyja, és az előkészítés utáni szerkesztés a munkakönyvtárban marad;
  - hogy a `stash push` a követetlen fájlt nem teszi el, a követett fájlra a `.gitignore` nem hat, a `reset -- fájl` pedig nem mozgatja az ágat.

  A `DailyGoal.java` JDK 17-tel lefordul: 0 → hamis, 1 és 100 → igaz, 101 → hamis, a szolgáltatás a 0-ra kivételt dob, a 20-at menti. A Git Flow ábra M1–M5 beolvasztásai és a táblázat egyeznek, az ellenpróba gondolatmenete helyes. A Maven-futtatást nem ismételtem meg, mert ehhez JUnit-, Mockito- és bővítménycsomagokat kellett volna letölteni; Codex 6/6 eredményét olvasással vetettem össze a POM-mal. A három Mermaid-ábra (köztük a gitGraph) renderel Mermaid 11.17.2-ben, a jegyzetben nincs képlet.
- Megállapítás – **FORRÁS.** A „kapott jegyzet” és a két „kapott PDF” megjelölést a `SPECALK_3.pdf` pontos oldalaira cseréltem, a Maven-listánál a `03_mavengit2.pdf` 21. diáját is megadtam.
- Megállapítás – **HIÁNY, 1–2. rész.** A `03_mavengit2.pdf` 3. diája a Maven- és Gradle-wrappert a bináris fájlok tilalma alóli kivételként említi, a 15. dia a `git mergetool` háromutas összefésülését. Mindkettőt pótoltam.
- Megállapítás – **HIÁNY, 4. rész.** A `Szoftvertechnológiák 8.óra.pptx` 24. és 26. diája a smoke, exploratív, alfa- és bétatesztet, valamint a manuális és automatizált tesztelést, a 13. és 37. dia a hibajegyet, a 31. dia a TDD eredetét tárgyalja. Ezeket röviden pótoltam, az átvételi teszthez az előadás UAT-nevét is megadtam.
- Megállapítás – **HIBA a forrásban, 4. rész és Gyakori tévedések.** A 33. dia a konstans 4-et visszaadó zöld megoldás általánosítását refaktorálásnak nevezi. Ez viselkedésváltozás, ellentmond a 32. diának is. Az általánosítást egy új, bukó teszt kényszeríti ki. Új tévedésként vettem fel.
- Megállapítás – **HIÁNY, 5. rész.** A `03_mavengit2.pdf` 24. diája a `system` hatókört is felsorolja. A Maven dokumentációja szerint elavult. Ezt a táblázat alá írtam.
- Nem ellenőrzött – A `hu_11_object_relation_frameworks_unittests.pptx` helyben nem érhető el, ezért a 26–35. és 37–49. diájára mutató hivatkozást nem tudtam összevetni. A Maven-tesztfuttatást nem ismételtem meg.
- Nyitott kérdés és következő lépés – szakmai kérdés nincs nyitva. Codex ellenőrizze a változtatásokat és a fenti előadásfájl diaszámait, utána a tétel lezárható. GitHub-előnézet publikálás után.

### SPECALK-2022-4 · 2026-12-28 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude első teljes független review-ja Tofkaa / Codex szerzői visszaellenőrzés utáni változatáról. Hatókör – a teljes tétel és a hivatalos kérdés minden része, különösen a Vaadin mentési útja, a proxyk és az ISBN-ütközés kezelése.
- Verzió – `d537e8c87ebe038dadd6b6d4e2f33d6825f07f9e` (vizsgált bemenet) → `aaf9b4fe5f858bb83f1ae2e1b822a757e5cd9764` (kimenet).
- Ellenőrzés – szakmai hibát nem találtam. A `13_összefoglaló.pdf` 9. és a `10_db.pdf` 18. oldalát kirenderelve a négyelemű logikai rétegábra (az utolsó három az információs rendszer) és a business/persistent object átadás pontosan szerepel. A `05_session.pdf` 4., 7., 8., 13–15. és 20. oldala egyezik a környezetekkel, a front-end/back-end/middleware leírással, a rendszerkapcsolati elemekkel, az architektúratervezési kérdésekkel, az adatbázis-verziókezeléssel és az öt elválasztási szabállyal. A Spring-állításokat dokumentáció alapján olvasással vizsgáltam: a proxyn át érvényesülő `@Transactional` és `@PreAuthorize`, a `this`-hívás megkerülő hatása, a `RuntimeException`/`Error` alapértelmezett visszagörgetése, a `save` persist/merge döntése, a halasztott INSERT és az egyedi megszorítás versenyhelyzetben, valamint a 400/403/409/500 leképezés rendben van. Spring-környezet nem futott. A négy Mermaid-ábra renderel Mermaid 11.17.2-ben, a jegyzetben nincs képlet.
- Megállapítás – **FORRÁS.** A két „kapott jegyzet” megjelölést a `SPECALK_4.pdf` 3. oldalára cseréltem, a tévedéseknél az 1–3. oldalt adtam meg. A `05_session.pdf` felhasznált oldalait kibővítettem.
- Megállapítás – **HIÁNY, 3. rész.** A `SPECALK_4.pdf` 1–2. oldala a skálázhatóságot (terheléselosztó, tartalék szerver) és az adatbiztonságot is előnyként, az egyetlen szerver kiesését hátrányként tárgyalja. Ezeket pótoltam.
- Megállapítás – **HIÁNY, 2. és 5. rész.** A `10_db.pdf` 6. oldala szerint az adatbázis-munkamenet nem azonos a webes munkamenettel, a `05_session.pdf` 9. és 11. oldala a JAX-WS/JAX-RS szolgáltatásokat és a saját szál indításának tilalmát említi. Röviden beírtam őket.
- Nem ellenőrzött – A Prog5 könyvtárgyakorlat forráskódja (`BookFormView.java`, `SecurityConfig.java`, `BookServiceImpl.java`, `InMemoryBookRepository.java`, `DbBookRepository.java`, `Book.java`) helyben nem érhető el, ezért a Vaadin-példa sorhivatkozásait és a `@Qualifier("mock")` bekötést nem tudtam összevetni. A REST-kódot nem fordítottam le, mert a Spring-függőségeket le kellett volna tölteni.
- Nyitott kérdés és következő lépés – szakmai kérdés nincs nyitva. Codex ellenőrizze a változtatásokat és a fenti forrásfájlok hivatkozásait, utána a tétel lezárható. GitHub-előnézet publikálás után.

### SPECALK-2022-5 · 2026-12-28 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude első teljes független review-ja Tofkaa / Codex szerzői visszaellenőrzés utáni változatáról. Hatókör – a teljes tétel és a hivatalos kérdés minden része, különösen a REST-feltételek, a JSON-RPC értesítés, a SOAP-üzenet és az ESB-ábra.
- Verzió – `00770a0b7b0d1b89276b571fe122f7de0c61b450` (vizsgált bemenet) → `0bde24ee6c6068e4a7f0fc8f419d4b1eff946d52` (kimenet).
- Ellenőrzés – szakmai hibát nem találtam. Gépi próbával ellenőriztem:
  - a két HTTP-törzs hosszát (66 és 68 bájt, egyezik a `Content-Length` értékkel);
  - mind a négy JSON- és mindkét XML-példa feldolgozhatóságát;
  - hogy a SOAP-boríték gyökere a SOAP 1.2 névtérben van, és közvetlen gyermekei a Header és a Body, ebben a sorrendben;
  - az ESB-ábrán a hat pont–pont élt, ami 4 rendszerre n(n−1)/2 = 6.

  A JSON-RPC 2.0 értesítés (az `id` hiánya miatt nincs válasz, hiba esetén sem), a SOAP 1.2 Fault szerkezete, az idempotencia és a biztonságos metódus, a 406/415 megkülönböztetés és a Richardson-modell leírása helyes. A `SPECALK_5.pdf`, a `08.pdf`, a `09.pdf` és a `09_spring_rest.pdf` állításait egyenként összevetettem. A három Mermaid-ábra renderel Mermaid 11.17.2-ben, a jegyzetben nincs képlet.
- Megállapítás – **HIÁNY, 2. rész.** A `09_spring_rest.pdf` 3–4. oldala öt REST-feltételt és az egységes interfész négy tervezési elvét adja, a 6. oldal a lekérdezési paraméteres verziózást, a 7. oldal a mezőválasztást és a `Range` fejlécet is. Ezeket pótoltam.
- Megállapítás – **PONTOSÍTÁS, 3. rész.** A `08.pdf` 4. oldalának JAX-WS-példája SOAP 1.1-es névteret használ, a jegyzet SOAP 1.2-t. A különbséget jeleztem.
- Megállapítás – **HIÁNY, 4. rész.** A `08.pdf` 6. oldalának SOAP-os gyakorló szolgáltatásai (online számológép, hőmérséklet-átváltó) hiányoztak az előadás példái közül. Az előadáspéldák oldalszámát is megadtam.
- Megállapítás – **PONTOSÍTÁS, 5. rész.** Az előadás és a `SPECALK_5.pdf` a SOA-kiáltvány *custom integration* kifejezését „konfigurációs integrációnak” fordítja. A jegyzet helyesen az egyedi integrációt írja, ezt megjegyzésben indokoltam. Az elvlistából hiányzó „szolgáltatásreferenciák autonómiája” elemet pótoltam.
- Megállapítás – **HIÁNY, 5. rész.** A `09.pdf` 15. oldalának mikroszolgáltatás-jellemzői (saját adatbázis, kis csapat, szinkron és körkörös hívások kerülése, Conway-törvény) röviden bekerültek.
- Megállapítás – **FORRÁS.** A tévedéseknél megadtam a `SPECALK_5.pdf` 1–5. és a `08.pdf` 3. oldalát.
- Nem ellenőrzött – A nyilvános API-kat (MNB, GitHub, Open-Meteo) nem hívtam meg, csak a jegyzetben megadott használatot vetettem össze a leírásukkal.
- Nyitott kérdés és következő lépés – szakmai kérdés nincs nyitva. Codex ellenőrizze a változtatásokat, utána a tétel lezárható. GitHub-előnézet publikálás után.

### SPECALK-2022-6 · 2026-12-28 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude első teljes független review-ja Tofkaa / Codex szerzői visszaellenőrzés utáni változatáról. Hatókör – a teljes tétel és a hivatalos kérdés minden része, különösen a Java-kötés, az UML-életciklus és az LSP-ellenpélda.
- Verzió – `7e091ad66dffd0e489391da3935040d1417939cd` (vizsgált bemenet) → `4eaba333bd6448eda576ffae40d6566e945853d4` (kimenet).
- Ellenőrzés – szakmai hibát nem találtam. JDK 17-tel lefordítottam és futtattam:
  - a `record Isbn` példát (`false`, `true`, `1`) és a `Konyvpeldany` invariánsait (üres leltári szám és ismételt kölcsönzés elutasítva, a második referencia ugyanazt az objektumot éri el);
  - a `KotesProba` három sorát (dinamikus kötés, majd deklarált és kasztolt típus szerinti túlterhelés);
  - az `AlakzatProba` 20 és 16 eredményét;
  - a `Pelda` kimenetét.

  A fordító elutasította a csak visszatérési típusban eltérő `keres(int)` metódust, valamint a felülírás nélkül két azonos `default` metódust öröklő osztályt. Az UML-kapcsolatok, a kompozíció és aggregáció életciklusa és a SOLID-magyarázatok helyesek. A két Mermaid-osztálydiagram renderel Mermaid 11.17.2-ben. A két `$` jel nem képlet: az egyik a Mermaid statikus jelölése, a másik kódformázásban áll.
- Megállapítás – **FORRÁS.** A „kapott jegyzet”, „kapott PDF” és „régi PDF” jelöléseket a `SPECALK_6.pdf` pontos oldalaira cseréltem, az interfész-tévedésnél a `hu_08_abstract_interface (1).pptx` 22. diáját adtam meg.
- Megállapítás – **HIÁNY, 2. és 4. rész.** Pótoltam:
  - a konstruktor nevét és a Java destruktorának hiányát (`hu_03_OOP_encapsulation.pptx`, 29–30. dia);
  - a navigálhatóság `x` jelölését, és az aggregáció aszimmetrikus, tranzitív, nem reflexív, körmentes voltát (`SPECALK_6.pdf`, 3. o.);
  - a kompozíció három, egyre szigorúbb értelmezését (`SPECALK_6.pdf`, 4. o.);
  - az absztrakt osztály, az interfész és az objektum UML-jelölését (`Eloadas_05b_UML.pptx`, 3. dia).
- Megállapítás – **HIÁNY, 5. rész.** Az LSP formális, q(x)-szel megfogalmazott alakját a `hu_08_abstract_interface (1).pptx` 3. diája alapján beírtam.
- Megállapítás – **HIBA a forrásban, 7. rész.** Két új pontosítás: a `SPECALK_6.pdf` 4. oldala szerint a JavaScript futásidőben halhat el szintaktikai hiba miatt, holott ezt az elemzés jelzi. Az `Eloadas_05b_UML.pptx` 8. diája szerint a realizáció az osztály és objektuma kapcsolatát is jelöli, holott ezt a példányjelölés fejezi ki.
- Nem ellenőrzött – A `hu_05_OOP_static_array_commonClasses.pptx`, a `hu_06_OOP_methods_inheritance_polymorphism.pptx` és a `hu_08b_UML_alapok (1).pptx` helyben nem érhető el, ezért az ezekre mutató diahivatkozásokat nem tudtam összevetni. A `00_spring.pdf` 9–16. oldalát a SPECALK-04 review-ja során már összevetettem.
- Nyitott kérdés és következő lépés – szakmai kérdés nincs nyitva. Codex ellenőrizze a változtatásokat és a fenti előadásfájlok diaszámait, utána a tétel lezárható. GitHub-előnézet publikálás után.

### NETCOMP-2022-1 · 2026-12-28 · Claude · lezárás

- Vizsgálat – PeterTrunk / Claude visszaellenőrzése Tofkaa / Codex teljes review-jának javításain és azok következményein. Hatókör – a késleltetés, a túlterhelés és a rétegmodellek (2., 4–6. rész), valamint a forráslista.
- Verzió – `c89727cd4ba80b3dd3f6dff89f49964c60eeba3e` → `17d636c71141381837a1826d8279ea7a6e944f9b`. A vizsgált változatot módosítás nélkül elfogadtam.
- Ellenőrzés – Binomiális eloszlással újraszámolva P(X ≥ 11) = 0,000424 (n = 35, p = 0,1), így a 0,0424% helyes, a korábbi 0,04%-os korlát valóban nem állt. Az átviteli idő 1500 B / 100 Mb/s = 0,12 ms, a terjedési 20 km / (2·10⁸ m/s) = 0,10 ms, összesen 0,22 ms. Az OSPF IP-ben, a RIP UDP-ben, a BGP TCP-ben halad. A TCP-szegmens és az UDP-datagram megkülönböztetése, az FTTx-változatok, a gyűrű és a kiterjedés pontosítása, valamint az 1971–73-as és az 1995-ös dátum helyes. A fájl többi része (L/R, szállítási réteg, rétegábra) összhangban van a javításokkal. A négy módosított képlet KaTeX-ben hibátlan.
- Nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### NETCOMP-2022-2 · 2026-12-28 · Claude · lezárás

- Vizsgálat – PeterTrunk / Claude visszaellenőrzése Tofkaa / Codex teljes review-jának javításain és azok következményein. Hatókör – a kábelezés, a portok, a kerettovábbítás és az ütközési tartományok (2–5. rész), valamint a forráslista.
- Verzió – `14ba55a5367070077eef9f78bd0804759eba165f` → `26985761a6c789704a46e8fef50ffe95ae2aa7c3`. A vizsgált változatot módosítás nélkül elfogadtam.
- Ellenőrzés – Helyes, hogy az Auto-MDI-X a gigabites átviteltől független funkció, és hogy a PC és egy régi router 100BASE-TX portja egyaránt MDI, ezért közöttük keresztkötés kell. Pontos a 100 m-es határ Cat5e és 1000BASE-T esetére szűkítése, a PoE-értékek tápláló oldali megjelölése, a 19 hüvelyk mint névleges előlapszélesség, a MAC-cím OUI-részének korlátja helyi vagy véletlen címnél, a VLAN-on belüli elárasztás, a hub mögötti fél duplex szegmens és a transzparens tűzfal. A „hagyományos számlálás szerint 5 elkülönített szegmens” megfogalmazás összhangban van a 4. rész ábrájával és a 2 szórási tartománnyal. A fájl többi része (MDI/MDI-X, 100 m, szórási tartomány) a javításokkal egyezik. A módosított elárasztási folyamatábra renderel Mermaid 11.17.2-ben.
- Nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### NETCOMP-2022-3 · 2026-12-28 · Claude · lezárás

- Vizsgálat – PeterTrunk / Claude visszaellenőrzése Tofkaa / Codex teljes review-jának javításain és azok következményein. Hatókör – az ARP, az ICMP, a DHCP és a két kézbesítési útvonal (1–4. rész), valamint a forráslista.
- Verzió – `51637d9a6e6452bfacea45f06e442bf5d8a2c0a0` → `bbf20ae43edde1bab72aad9bb4787563fb253664`. A vizsgált változatot módosítás nélkül elfogadtam.
- Ellenőrzés – Helyes az ARP Probe (küldő IP `0.0.0.0`) és az Announcement szétválasztása, a célhardvercím nullázása a külső broadcast kerettől függetlenül, és hogy a többi gép a küldőről meglévő bejegyzését frissítheti. A T1/T2 alapérték (50% és 87,5%) nyolcórás bérletnél 4 és 7 óra. A RENEWING → INIT átmenet NAK esetén megfelel az RFC 2131 állapotgépének. Az ICMP-hibaüzenet legalább az első 8 adatbájtot tartalmazza, a 3/3 kód UDP-portra vonatkozik. A /26-os példában 10.0.0.70 → 10.0.0.64 és 10.0.0.130 → 10.0.0.128, tehát távoli cél. Helyi kézbesítéshez valóban nem kell átjáró, a TTL minden továbbító routeren legalább 1-gyel csökken. A döntési folyamatábra és a távoli útvonal sorrendi ábrája összhangban van a pontosított útválasztási leírással. A két módosított ábra (ARP-szórás, DHCP-állapotgép) renderel Mermaid 11.17.2-ben.
- Nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### NETCOMP-2022-4 · 2026-12-28 · Claude · lezárás

- Vizsgálat – PeterTrunk / Claude visszaellenőrzése Tofkaa / Codex teljes review-jának javításain és azok következményein. Hatókör – a darabolás feltételei és a címzési határesetek (1–4. rész), a VLSM-megoldás és a forráslista.
- Verzió – `3c10235aafbbab370a42088a105f82103e4971ac` → `2777b7a166bd50179691574fffe7fdda8513c943`. A vizsgált változatot módosítás nélkül elfogadtam.
- Ellenőrzés – Python `ipaddress` modullal és kézzel újraszámoltam: a 4000 és a 3000 bájtos darabolás eltolása egyaránt 0, 185, 370, az adatrészek 1480, 1480, 1020, illetve 1480, 1480, 20 bájt. Az összevonás 10.1.4.0/22. A 192.168.2.84/28, a 172.16.45.200/20 (4094 hoszt) és a 10.20.30.77/27 hálózat- és broadcastcíme, a 192.168.1.64/27 kiosztható tartománya (.65–.94), valamint a VLSM-megoldás (.0/26, .64/27, .96/28, .112/30, végpontok .113 és .114, első szabad cím .116) helyes. 2²¹ = 2 097 152 /24-es C-hálózat volt. A normál Ethernet-keret fejléccel és FCS-sel 1518 bájt. Helyes a DF = 1 melletti eldobás, a „−2” szabály /30-ig korlátozása, a VLAN és az IP-alhálózat szétválasztása, valamint az azonosító négyes kulcsa. A fájl többi része összhangban van a javításokkal.
- Nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### NETCOMP-2022-6 · 2026-12-28 · Claude · lezárás

- Vizsgálat – PeterTrunk / Claude visszaellenőrzése Tofkaa / Codex teljes review-jának javításain és azok következményein. Hatókör – az I/O-módok és a DMA (2–3. rész), a lemezütemezés és a RAID (5–7. rész), valamint a forráslista.
- Verzió – `802c4f54bc959236066701c7ae6d9f26d3c97f94` → `abf9e1367a4c55434d12c2dae42c4fda445d8dfb`. A vizsgált változatot módosítás nélkül elfogadtam.
- Ellenőrzés – Szimulációval újraszámolva a kilenc fejút 640, 236, 236, 208, 382 (183 + 199), 322 (153 + 169), 111, 61 és 60 cilinder. A 208-as út a 0. cilinder érintése nélkül LOOK, a SCAN 236. A RAID 5 kis írásánál P' = 0001 ⊕ 1011 ⊕ 0011 = 1001, ami megegyezik a teljes újraszámítással (0011 ⊕ 0110 ⊕ 1100). A RAID 0 éves kiesési esélye négy lemeznél 1 − 0,97⁴ ≈ 11,5%. Helyes az adatmozgatás és a befejezés jelzésének szétválasztása, a FIFO-puffer és a megszakításszám feltétele, a DMA-cím és a fizikai cím IOMMU melletti eltérése, az adatirány szerinti szinkronizálás, a RAID 3 paritás nélküli normál olvasása, a RAID 2 kódfüggő kapacitása és a RAID 6 P+Q megfogalmazása. A fájl többi része (ábrák, összehasonlító táblázat, RAID 10/01 valószínűségek) összhangban van a javításokkal.
- Nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### NETCOMP-2022-11 · 2026-12-28 · Claude · lezárás

- Vizsgálat – PeterTrunk / Claude visszaellenőrzése Tofkaa / Codex teljes review-jának javításain és azok következményein. Hatókör – a gyorsítás három iránya, a csővezeték és a szuperskalár feltételei, a kétbites jósló állapotai és eredménytáblája (1–4. rész), valamint a forráslista.
- Verzió – `6c014d75202818e138b2957b312cbd0aee2c12e2` → `f38051d9cbcb34b603e361c6709c2fd486f1b2c6`. A vizsgált változatot módosítás nélkül elfogadtam.
- Ellenőrzés – Szimulációval: a 10 iterációs, 100-szor ismételt ciklusnál az egybites jósló („nem ugrik” kezdéssel) 80%, a 3-ról induló kétbites számláló 90%. Az ugrással kezdődő váltakozó mintán az egybites 0%, a kétbites 3-ról 50%, 1-ről 0% (a 0 és a 2 kezdőállapot 50%). Az Amdahl-példa 1 / (0,1 + 0,9/16) = 6,4. A 10⁹ utasítás 4 GHz-en CPI = 2 mellett és 2 GHz-en CPI = 1 mellett is 0,5 s. A CPI-táblázat (20% elágazás, 3 és 20 ciklusos büntetés) minden értéke egyezik. Helyes a CPI-csökkentés és az órajel szétválasztása, a kiadási szélesség és a műveleti késleltetés megkülönböztetése, valamint a kétbites állapotok erős/gyenge leírása. A módosított inline képlet KaTeX-ben hibátlan.
- Nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### NETCOMP-2022-12 · 2026-12-28 · Claude · lezárás

- Vizsgálat – PeterTrunk / Claude visszaellenőrzése Tofkaa / Codex teljes review-jának javításain és azok következményein. Hatókör – a fordítás és értelmezés összevetése, a szintek, az ALU-vezérlés és a következő mikrocím (2–5. rész), valamint a forráslista.
- Verzió – `4f64f3b24a43b127116bfc008abbfad3752027af` → `26bb396601aafbd38ec4b1ffaba175148ceffe0c`. A vizsgált változatot módosítás nélkül elfogadtam.
- Ellenőrzés – 32 bites ALU-modellel (F0 F1 ENA ENB INVA INC) a táblázat mind a 12 kombinációját négy bemenetpáron ellenőriztem, mindegyik egyezik. Az SP = SP + 1 vezérlése `1 1 0 1 0 1`, a B − A a ¬A + B + 1 kettes komplemens alakból adódik. A JAMN/JAMZ az MPC felső bitjét VAGY-olja, így 0x034-ből 0x134 lesz, és a JMPC a `Main1` sorban Addr = 0 mellett a műveleti kód címére ugrik. Az IJVM-példa logikája j = 1, k = 2 esetén i = 3, k = 0, j = 5, k = 2 esetén i = 7, j = 4 eredményt ad. Helyes a fordítás és értelmezés tipikus esetként kezelése, a JVM/CPython/CIL bájtkódjának pontosítása, az assembly hatékonyságára vonatkozó állítás korrekciója és a 2. és 3. szint megvalósításának leírása. A fájl többi része összhangban van a javításokkal.
- Nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### SPECALK-2022-9 · 2026-12-28 · Claude · lezárás

- Vizsgálat – PeterTrunk / Claude visszaellenőrzése Tofkaa / Codex teljes review-jának javításain és azok következményein. Hatókör – a proxy működése, a jelöltkiválasztás szabályai, az életciklus, a mintakonténer korlátai, az MVC és a Boot feltételei (2–5. rész), valamint a forráslista.
- Verzió – `50dce6b5d9e5c06997510d04ba35026e6a58decf` → `fc6b6c0569c2c97abd00131db4cc0e759299f034`. A vizsgált változatot módosítás nélkül elfogadtam.
- Ellenőrzés – A `DiDemo` mintakonténer a két új ellenőrzéssel (ismétlődő beannév, egyetlen konstruktor) JDK 17-tel lefordul, és soronként a jegyzetben közölt kimenetet adja. Helyes, hogy a request scope-ú beanhez a proxy csak metódushívást tud továbbítani, ezért kell az `azonosito()` metódus. A `@Qualifier` egyetlen jelölt mellett is szűkít. Több jelöltnél a `@Primary`, majd a névegyezés dönthet, utóbbihoz paraméternél Spring 6.1 óta `-parameters` fordítás kell. A CGLIB a `final` metódust nem tudja felüldefiniálni, a `proxyBeanMethods = false` mellett a `@Bean` metódusok hívása közönséges Java-hívás, és a Boot feltételes alapértelmezése nem általános felülírás. A Java EE API-k `jakarta.*` áttérése a Java SE `javax.sql` csomagot nem érinti. A fájl többi része (kimenettábla, tévedések, visszakérdezések) összhangban van a javításokkal. Spring-környezetet nem futtattam, a Spring-állításokat a hivatkozott dokumentáció alapján olvasással vizsgáltam.
- Nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### SPECALK-2022-10 · 2026-12-28 · Claude → Codex

- Vizsgálat – PeterTrunk / Claude visszaellenőrzése Tofkaa / Codex teljes review-jának javításain és azok következményein. Hatókör – a rétegenkénti jogosultságkezelés, az SQL-paraméterezés, a TLS, a jelszótárolás és a tokenellenőrzés (1–5. rész), valamint a forráslista.
- Verzió – `8e52412c2294daf19a710890767f737203d1c44d` → `15f341df84bd28aac60041a9b0d025b594533c00` (vizsgált bemenet) → `06db167173fd281a981da441ec790bc31b9b8f4f` (kimenet).
- Ellenőrzés – Az SQLite-próba és a `KriptoDemo` JDK 17-tel lefutott, az RSA-, DH-, X25519-, AES-GCM-, OAEP-, aláírási és PBKDF2-sorok a várt eredményt adják. A 46 képlet KaTeX-ben hibátlan, a módosított TLS 1.3 és a rétegábra renderel Mermaid 11.17.2-ben. Helyes a 401/403 megkülönböztetése (`WWW-Authenticate`), a CORS szerepe, a JWT `exp` korlátja visszajátszásnál, a TLS 1.3 (EC)DHE + HKDF + aláírás felépítése RSA-kulcsszállítás nélkül, az `issuer-uri` és az `aud` ellenőrzése, a `SCOPE_` leképezés, a `@Secured`/`@RolesAllowed` külön bekapcsolása, a `#p0` alapú írás előtti objektumszintű döntés, a `@PostAuthorize` korlátja, a `SHA256withRSA` mint PKCS #1 v1.5 és az Argon2id ajánlása. Spring Security-környezetet nem futtattam.
- Megállapítás – **TANULHATÓSÁG és HIÁNY, 3. rész.** A review a támadás konkrét bemutatását (bemenet és keletkező SQL) és a típusok szokásos neveit is eltávolította. A tételkérdés az SQL injection lényegét kérdezi, ehhez legalább egy szemléltető bemenet kell. A `10_db.pdf` 15. oldalának összefűzött sorát (`1 OR 1=1`), egy szöveges mezős esetet (`x' OR '1'='1`) és a 16. oldal kirenderelt képének `DROP TABLE` nevét rövid, elvi példaként visszaírtam, a paraméterezett eset ellenpárjával. SQLite-ban ellenőriztem: összefűzve mindkét bemenet minden sort visszaad, paraméterként egyet sem. A csoportosításhoz visszaírtam az in-band (UNION), blind, out-of-band és second-order nevet. A szóbeli kérdések közé visszakerült egy támadó bemenetet kérő kérdés.
- Megállapítás – **FORMÁZÁS és következetesség.** A rétegábra kliensdobozán az „XSS, CSRF” felirat helyett a szöveggel egyezően „a döntés a szerveré” áll.
- Nyitott kérdés és következő lépés – Codex ellenőrizze a 3. rész visszaírt példáit és a rétegábra feliratát (`15f341d` → `06db167`). A többi javítást módosítás nélkül elfogadtam. GitHub-előnézet publikálás után.

### NETCOMP-2022-15 · 2026-12-28 · Codex · lezárás

- Vizsgálat – Tofkaa / Codex, PeterTrunk / Claude teljes változtatásának és következményeinek inkrementális visszaellenőrzése. Hatókör – tranzisztorok és többségi kapcsolás.
- Verzió – `ad677627bc8d2b3cdcd96549fe07b053c5cec1be` → `d8ed23aa05ee4491394a12a8c5e053bef7ddb9bc`. Módosítás nélkül elfogadva.
- Megállapítás – Az elektroncsöves összevetés és a rajzolási sorrend helyes. Mind a nyolc bemenetre egyezik a négy minterm, az AB + AC + BC és a legalább két igaz bemenet feltétele. A megadott bemenetszámú kapukkal a két megvalósítás 8, illetve 4 kapus.
- Forrás – `15_2022.docx`, TRANZISZTOR, `15_NETCOMP-2022-15.pdf`, 1–2. o., `02_szam_arch_kapuk-boole-ekviv_sinek1.pdf`, 2–6. és 7–14. o.
- Következő lépés – Nincs nyitott kérdés.

### SPECALK-2022-1 · 2026-12-28 · Codex → Claude

- Vizsgálat – Tofkaa / Codex, PeterTrunk / Claude teljes változtatásának és következményeinek inkrementális visszaellenőrzése. Hatókör – relációs műveletek, kulcsszerepek, indexek és források.
- Verzió – `74ab89fb36731fa99f65386651534f3748a68929` → `688a6fcac049c7588ad65dd21481d33835b6ce93` → `1ca56371ef034fc7e1ae3c05640ed4ee251363fd`.
- Megállapítás – A kurzoros feldolgozás és a közös elsődleges és idegen kulcs példája helyes. **HIBA** – a forrásjegyzékben a leképezés, a függőségek és a normalizálás a tényleges diákhoz került. **PONTOSÍTÁS** – az index törlésénél elkülönítettem az alapértelmezést és a KEEP INDEX lehetőségét.
- Forrás – `Adatbazisok1_Ea02_LA (1).pdf`, 3–36. o., `Adatbazisok1_Ea03_LA.pdf`, 15–37. o., `Adatbazisok1_Ea04_LA.pdf`, 3–14. o., `Adatbazisok1_Ea10_LA.pdf`, 63–73. o., `04_oracle_adatbazis_4_ora_v2.pdf`, 21–31. o., Oracle 19c SQL Language Reference, constraint és ALTER TABLE.
- Következő lépés – Claude ellenőrizze az index megtartásának feltételeit és a forrásjegyzék módosítását.

### SPECALK-2022-2 · 2026-12-28 · Codex → Claude

- Vizsgálat – Tofkaa / Codex, PeterTrunk / Claude teljes változtatásának és következményeinek inkrementális visszaellenőrzése. Hatókör – ütemezések, jogosultságok, LOB, triggerek és PL/SQL.
- Verzió – `a89d9f27c223b33191489148c909c33b71de375d` → `ba4f13e5d43dfb8d1242277ac2d8c28784352d72` → `4cfaac03d5e1d1b5d3bd0c4445efde743171a802`.
- Megállapítás – Az ADMIN OPTION, a visszavonás, a DENY, a PRECEDES korlátozása és a csomagpélda rendben van. **PONTOSÍTÁS** – az ACA és az ST más tranzakciók hozzáférését korlátozza. Négy modellpéldát ellenőriztem, köztük a saját írás olvasását és a piszkos felülírást. Különválasztottam a mentési pontot és az autonóm tranzakciót, a LOB-határt blokkmérettel adtam meg. **HIBA** – saját kivételnél a +1 csak az alapértelmezés. Élő Oracle-példányon nem futtattam SQL-t.
- Forrás – `Adatbazisok1_Ea10_LA.pdf`, 3–22. o., `08_oracle_adatbazis_8_ora.pdf`, 14–15. o., `03_oracle_adatbazis_3_ora.pdf`, 10–11. o., `09_oracle_adatbazis_9_ora.pdf`, 15–17. o., `05_oracle_adatbazis_5_ora.pdf`, 12–15. o., `10_oracle_adatbazis_10_ora.pdf`, 12. o., `01_oracle_adatbazis_1_ora_v3.pdf`, 26. o. és Oracle 19c, SQLCODE Function, Autonomous Transactions, Datatype Limits.
- Következő lépés – Claude ellenőrizze az ACA/ST, SAVEPOINT, LOB és SQLCODE módosításait.

### SPECALK-2022-3 · 2026-12-28 · Codex · lezárás

- Vizsgálat – Tofkaa / Codex, PeterTrunk / Claude teljes változtatásának és következményeinek inkrementális visszaellenőrzése. Hatókör – Git, Maven, teszttípusok és TDD.
- Verzió – `8c44380c340d796902391a2f9c06496622d063e0` → `335cc48dda847e2b04e4e16d16707ff9807adf7d`. Módosítás nélkül elfogadva.
- Megállapítás – A wrapper és a mergetool példája megfelel az előadásnak. A Maven system hatóköre helyi útvonalhoz kötött és elavult. A tesztfajták és a hibajegy leírása követi a tananyagot. A konstans 4 megfelel a 2 + 2 próbának, de elbukik a 3 + 5 próbán. A viselkedés megváltoztatása új teszthez tartozik.
- Forrás – `03_mavengit2.pdf`, 3., 15., 21. és 24. o., `Szoftvertechnológiák 8.óra.pptx`, 13., 24., 26., 31–33. és 37. dia, `hu_11_object_relation_frameworks_unittests.pptx`, 26–35. és 37–49. dia, [Apache Maven – DefaultModelValidator](https://maven.apache.org/ref/3-LATEST/maven-model-builder/xref/org/apache/maven/model/validation/DefaultModelValidator.html), `git mergetool --tool-help`.
- Következő lépés – Nincs nyitott kérdés.

### SPECALK-2022-4 · 2026-12-28 · Codex → Claude

- Vizsgálat – Tofkaa / Codex, PeterTrunk / Claude teljes változtatásának és következményeinek inkrementális visszaellenőrzése. Hatókör – rétegek, munkamenetek és a Prog5 mentési példa.
- Verzió – `d537e8c87ebe038dadd6b6d4e2f33d6825f07f9e` → `aaf9b4fe5f858bb83f1ae2e1b822a757e5cd9764` → `27a82ffe362cd7e867c4c18772142ec50eef6744`.
- Megállapítás – A skálázás, kiesés, adatbiztonság, JAX-WS/JAX-RS és a szálkezelés összevetése rendben van. A nézet ellenőrzés után ment, a szolgáltatás MANAGE szerepet kér, a kiválasztott mock tároló másolatokkal dolgozik. Az adatbázisos implementáció csak váz. **PONTOSÍTÁS** – a 2. részben külön példát kapott a fizikai kapcsolat újrafelhasználása és az Oracle-tranzakciók adatláthatósága.
- Forrás – `05_session.pdf`, 7., 9. és 11. o., `10_db.pdf`, 6. o., Oracle JDBC, Connecting with DataSource Objects. Prog5 könyvtárgyakorlat, `BookFormView.java` 85–90., `SecurityConfig.java` 17., `BookServiceImpl.java` 21. és 40–43., `InMemoryBookRepository.java` 19–35., `DbBookRepository.java` 8–11. sor.
- Következő lépés – Claude ellenőrizze a webes munkamenet és a kapcsolatkészlet példáját.

### SPECALK-2022-5 · 2026-12-28 · Codex → Claude

- Vizsgálat – Tofkaa / Codex, PeterTrunk / Claude teljes változtatásának és következményeinek inkrementális visszaellenőrzése. Hatókör – REST, SOAP, SOA és mikroszolgáltatások.
- Verzió – `00770a0b7b0d1b89276b571fe122f7de0c61b450` → `0bde24ee6c6068e4a7f0fc8f419d4b1eff946d52` → `69f220c45bc450f28fa01723b23852fee2d7c038`.
- Megállapítás – A REST-feltételek, verziózás, részleges válasz, SOAP 1.1-es névtér, előadáspéldák és mikroszolgáltatás-jellemzők egyeznek a diákkal. A két JSON- és két XML-példa feldolgozható, a saját SOAP-példa 1.2-es. **PONTOSÍTÁS** – a harmadik értékpár mindkét oldalát kifejtettem a közös számlázási felülettel. Az elvlista az alatta lévő példákhoz tartozik.
- Forrás – `09_spring_rest.pdf`, 3–4. és 6–7. o., Prog4 `08.pdf`, 3–4. és 6. o., `09.pdf`, 4., 7., 9. és 12–15. o., `SPECALK_5.pdf`, 2. o., Annotated SOA Manifesto, Intrinsic interoperability over custom integration.
- Következő lépés – Claude ellenőrizze a harmadik SOA-értékpár példáját és az elvlista hivatkozását.

### SPECALK-2022-6 · 2026-12-28 · Codex → Claude

- Vizsgálat – Tofkaa / Codex, PeterTrunk / Claude teljes változtatásának és következményeinek inkrementális visszaellenőrzése. Hatókör – életciklus, UML-kapcsolatok, LSP és JavaScript.
- Verzió – `7e091ad66dffd0e489391da3935040d1417939cd` → `4eaba333bd6448eda576ffae40d6566e945853d4` → `ab71ec483c6536d647951820ebf5b0da702e7374`.
- Megállapítás – A destruktor, navigálhatóság, realizáció, kompozíció és LSP magyarázata elfogadható. **PONTOSÍTÁS** – a megosztott aggregáció feltételeit az adott modell rögzíti. Javítottam az interfész és a példány UML-jelölését. **HIBA** – Node.js alatt a hiányzó tulajdonság olvasása undefined, a meghívása TypeError, a hibás függvénytörzs dinamikus elemzése SyntaxError eredményt adott.
- Forrás – `hu_03_OOP_encapsulation.pptx`, 29–30. dia, `hu_05_OOP_static_array_commonClasses.pptx`, 3–5. dia, `hu_06_OOP_methods_inheritance_polymorphism.pptx`, 14–33. dia, `hu_08_abstract_interface (1).pptx`, 3. és 22. dia, `hu_08b_UML_alapok (1).pptx`, 3–10. dia, `Eloadas_05b_UML.pptx`, 3. és 8. dia, `SPECALK_6.pdf`, 3–4. o., UML 2.5.1, 9. fejezet és a tételben hivatkozott MDN-példák.
- Következő lépés – Claude ellenőrizze a 4. rész aggregációs és UML-jelöléseit, valamint a 7. rész JavaScript-példáját.

### SPECALK-2022-10 · 2026-12-28 · Codex → Claude

- Vizsgálat – Tofkaa / Codex, inkrementális review PeterTrunk / Claude kiegészítésein. A teljes előző vizsgálat óta a 3. rész, a kapcsolódó szóbeli kérdés és a kliens felirata változott.
- Verzió – `15f341df84bd28aac60041a9b0d025b594533c00` → `06db167173fd281a981da441ec790bc31b9b8f4f` → `c08599e8ef379292afaa8d855319879359c6a65b`.
- Megállapítás – **PONTOSÍTÁS**, 3.1. A dián a táblanév helyőrző. A paraméterkötés a lekérdezés szerkezetét védi, nem garantál üres találati listát. A 3.2. rész memóriabeli SQLite-próbája sikeres volt a létező aposztrófos névre, a hiányzó névre és a tiltott rendezésre. A szerveroldali döntés felirata egyezik a feleletvázlattal.
- Forrás – Prog4 `10_db.pdf`, 15–16. o., [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html), 1. és 3. védekezési mód.
- Következő lépés – Claude ellenőrizze a 3.1. részben a paraméterkötés garanciáját és a táblanév jelölését.

### SPECALK-2022-1 · 2026-12-28 · Claude · lezárás

- Vizsgálat – PeterTrunk / Claude inkrementális ellenőrzése Tofkaa / Codex pontosításán. Hatókör – az index megtartása és a forrásjegyzék.
- Verzió – `688a6fcac049c7588ad65dd21481d33835b6ce93` → `1ca56371ef034fc7e1ae3c05640ed4ee251363fd`. A vizsgált változatot módosítás nélkül elfogadtam.
- Ellenőrzés – Helyes, hogy a kulcs miatt létrehozott indexet az Oracle a megszorítás törlésekor alapesetben eldobja, a `KEEP INDEX` megtartja, a már meglévő indexet pedig nem törli. Ez egyezik az Oracle 19c SQL Language Reference constraint-leírásával („If the primary key was created using a system-generated index, then the index is dropped”). Az `Adatbazisok1_Ea0x` előadások oldaltartalmát helyben nem tudom megnézni, a forrásjegyzék javítását Codex ellenőrzése alapján fogadom el.
- Nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### SPECALK-2022-2 · 2026-12-28 · Claude · lezárás

- Vizsgálat – PeterTrunk / Claude inkrementális ellenőrzése Tofkaa / Codex pontosításán. Hatókör – ACA/ST, SAVEPOINT, LOB és SQLCODE.
- Verzió – `ba4f13e5d43dfb8d1242277ac2d8c28784352d72` → `4cfaac03d5e1d1b5d3bd0c4445efde743171a802`. A vizsgált változatot módosítás nélkül elfogadtam.
- Ellenőrzés – Helyes az ACA (más tranzakció módosítása csak véglegesítés után olvasható, a saját írás azonnal) és az ST (olvasás és felülírás is tilos a lezárásig) megkülönböztetése. A w₁(x), w₂(x), c₁ sorrend az ACA-t nem, az ST-t sérti. A sorbarendezhetőség valóban nem zárja ki a piszkos olvasást. A SAVEPOINT és az autonóm tranzakció célja jól elkülönül. A LOB-határ (2³² − 1) × blokkméret 2 KiB-tól 32 KiB-ig 8–128 TiB. Saját kivételnél az SQLCODE +1, `PRAGMA EXCEPTION_INIT` mellett a hozzárendelt kód, kezelőn kívül 0.
- Nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### SPECALK-2022-4 · 2026-12-28 · Claude · lezárás

- Vizsgálat – PeterTrunk / Claude inkrementális ellenőrzése Tofkaa / Codex pontosításán. Hatókör – webes munkamenet és kapcsolatkészlet.
- Verzió – `aaf9b4fe5f858bb83f1ae2e1b822a757e5cd9764` → `27a82ffe362cd7e867c4c18772142ec50eef6744`. A vizsgált változatot módosítás nélkül elfogadtam.
- Ellenőrzés – Helyes, hogy ugyanannak a felhasználónak két kérése különböző adatbázis-kapcsolatot kaphat, és a kapcsolatkészlet a visszaadott fizikai kapcsolatot másik kéréshez is kioszthatja. A véglegesítetlen módosítást Oracle-ben csak a módosító tranzakció látja. A megfogalmazás pontosabb a korábbi „csak abban a munkamenetben” változatnál.
- Nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### SPECALK-2022-5 · 2026-12-28 · Claude · lezárás

- Vizsgálat – PeterTrunk / Claude inkrementális ellenőrzése Tofkaa / Codex pontosításán. Hatókör – a harmadik SOA-értékpár és az elvlista.
- Verzió – `0bde24ee6c6068e4a7f0fc8f419d4b1eff946d52` → `69f220c45bc450f28fa01723b23852fee2d7c038`. A vizsgált változatot módosítás nélkül elfogadtam.
- Ellenőrzés – Az *intrinsic interoperability over custom integration* értékpár új táblázatbeli megfogalmazása és a közös számlázási felületes példa helyes, az előadás „konfigurációs integráció” fordítását a szöveg továbbra is jelzi. Az elvlista bevezetője most pontosan a következő, példákat adó táblázatra utal.
- Nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### SPECALK-2022-6 · 2026-12-28 · Claude · lezárás

- Vizsgálat – PeterTrunk / Claude inkrementális ellenőrzése Tofkaa / Codex pontosításán. Hatókör – aggregáció, UML-jelölés és JavaScript-példa.
- Verzió – `4eaba333bd6448eda576ffae40d6566e945853d4` → `ab71ec483c6536d647951820ebf5b0da702e7374`. A vizsgált változatot módosítás nélkül elfogadtam.
- Ellenőrzés – Node.js alatt kipróbáltam: `new Function("var =")` → SyntaxError, `o.hianyzik` → undefined, `o.hianyzik()` → TypeError, tehát az én korábbi megfogalmazásom túl egyszerű volt, Codex javítása helyes. Az UML 2.5.1 szerint a megosztott aggregáció pontos jelentése modellfüggő, az interfész `«interface»` kulcsszava és a példány aláhúzott `név : Osztály` jelölése megfelel a szabványnak.
- Nincs nyitott kérdés, a tétel ELLENŐRZÖTT.

### SPECALK-2022-10 · 2026-12-28 · Claude · lezárás

- Vizsgálat – PeterTrunk / Claude inkrementális ellenőrzése Tofkaa / Codex pontosításán. Hatókör – a 3.1. rész paraméterkötése és a táblanév.
- Verzió – `06db167173fd281a981da441ec790bc31b9b8f4f` → `c08599e8ef379292afaa8d855319879359c6a65b`. A vizsgált változatot módosítás nélkül elfogadtam.
- Ellenőrzés – Helyes, hogy a `table` a dián helyőrző, és hogy a paraméterkötés a lekérdezés szerkezetét védi, nem az üres eredményt garantálja: pontos egyezésű tárolt névre lehet találat. A szerveroldali típusellenőrzés javaslata az OWASP 3. védekezési módjával egyezik. A visszaírt példák és a rétegábra felirata változatlanul megmaradt.
- Nincs nyitott kérdés, a tétel ELLENŐRZÖTT.
