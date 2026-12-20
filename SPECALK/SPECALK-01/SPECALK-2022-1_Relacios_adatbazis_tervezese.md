# SPECALK-2022-1 – Relációs adatbázis tervezése

A tétel négy kérdésköre a relációs modell és az egyed–kapcsolat modell leképezése, a függőségek és a normalizálás, az SQL-kulcsok és az index, végül az indexkezelés és a B-fa. A példában egy webáruház rendeléseit tervezzük meg. Ugyanazon a példán látszik, melyik döntés biztosítja az adatok helyességét, és melyik teszi gyorsabbá a keresést.

## 1. A relációs modell és a szemantikai modell leképezése

A **szemantikai modell** a szakterület fogalmait írja le. Megmondja például, hogy egy vevő több rendelést adhat le, és egy rendelés több terméket tartalmazhat. A **logikai tervezés** során ezekből relációs sémákat és megszorításokat készítünk. A **fizikai tervezés** során választunk például indexet a gyakori lekérdezésekhez.

| A relációs modell komponense | Mit jelent? | Példa |
|---|---|---|
| Adatszerkezet | A séma a reláció nevét és attribútumait adja meg, az attribútumokhoz értéktartomány tartozik. Egy adott állapotban a reláció az azonos szerkezetű sorok halmaza. | A Termék sémája termékazonosítót és nevet tartalmaz. Egy sor egy konkrét terméket ír le. |
| Műveletek | A relációs algebra műveletei relációkból új relációt képeznek. A szelekció sorokat választ, a projekció attribútumokat választ, az összekapcsolás egyezési feltétel alapján párosít sorokat. | Kiválasztjuk egy vevő rendeléseit, majd a rendelésazonosító alapján hozzájuk kapcsoljuk a tételeket. |
| Integritási feltételek | Megadják a megengedett adatbázis-állapotokat. Ide tartozik az értéktartomány, az egyediség, az egyed- és a hivatkozási integritás. | A darabszám pozitív, a rendelés azonosítója egyedi, minden tétel létező rendelésre hivatkozik. |

Az elméleti relációban nincs sorsorrend és nincs két azonos sor. SQL-lekérdezés eredményében ismétlődés előfordulhat, a megjelenítés sorrendjét pedig az ORDER BY írja elő.

### Egyed–kapcsolat (ER) modellből táblák

| Mit látunk az ER-modellben? | Leképezési szabály |
|---|---|
| Erős egyedtípus | Saját tábla. A tulajdonságokból oszlopok, a kiválasztott azonosítóból elsődleges kulcs lesz. Egy egyed-előfordulásnak egy sor felel meg. |
| Összetett, többértékű, származtatott attribútum | Az összetett címet szükség szerint irányítószámra, városra, utcára bontjuk. Több telefonszámhoz külön VevőTelefon(vevőID, szám) tábla célszerű. A rendelés összegét rendszerint a tételekből számítjuk. |
| 1:N kapcsolat | Az „egy” oldal kulcsa a „sok” oldalra kerül idegen kulcsként. Egy rendeléshez egy vevő tartozik, ezért a Rendelés sorában van a vevőID. Kötelező vevő esetén az oszlop NOT NULL. |
| 1:1 kapcsolat | Az egyik oldalra idegen kulcs kerül UNIQUE megszorítással. Célszerű arra az oldalra tenni, ahol a részvétel kötelező, így NOT NULL is előírható. A másik oldal kötelező részvétele külön ellenőrzést igényelhet. |
| N:M kapcsolat | Kapcsolótáblát készítünk mindkét egyed idegen kulcsával. A kapcsolat saját adatai is ide kerülnek. A RendeltTétel tárolja, hogy melyik rendelésben melyik termékből hány darabot kértek és milyen egységáron. |
| Gyenge egyed | Az azonosításhoz a tulajdonos kulcsa és egy helyi részazonosító együtt kell. Ha tételsorszámot használunk, a kulcs lehet (rendelésID, sorszám). |
| Rekurzív kapcsolat | A szerepek ugyanahhoz az egyedtípushoz tartoznak. Egy vezető több dolgozójához a Dolgozó.vezetőID a Dolgozó saját kulcsára hivatkozhat. |

## 2. Funkcionális függőség, kulcsok és Armstrong-axiómák

**X → Y** akkor érvényes funkcionális függőség, ha a reláció minden megengedett állapotában bármely két, X-en megegyező sor Y-on is megegyezik. X és Y attribútumhalmazok lehetnek. A szabályt a szakterület jelentése indokolja. Attól, hogy egy mai mintában minden vevő neve különböző, a név még nem határozza meg a vevőazonosítót.

**Szuperkulcs** az az attribútumhalmaz, amely a sor minden attribútumát meghatározza. **Kulcsjelölt** a tartalmazásra nézve minimális szuperkulcs. Bármelyik attribútumát elhagyva megszűnik a garantált azonosítás. Egy táblának több kulcsjelöltje is lehet. Közülük egyet választunk elsődleges kulcsnak. **Prímattribútum** bármely kulcsjelölt valamelyik tagja.

| Armstrong-axióma | Szabály | Mire használjuk? |
|---|---|---|
| Reflexivitás | Ha Y ⊆ X, akkor X → Y. | A (rendelésID, termékID) pár meghatározza a saját rendelésID tagját. |
| Bővítés | Ha X → Y, akkor XZ → YZ. Itt az egymás mellé írás halmazunió. | Ugyanazon attribútumok hozzáadása mindkét oldalhoz érvényes függést ad. |
| Tranzitivitás | Ha X → Y és Y → Z, akkor X → Z. | A rendelésID meghatározza a vevőID-t, az pedig a vevő nevét. Így a rendelésID a vevő nevét is meghatározza. |

Az axiómák helyesek és teljesek a funkcionális függőségekre. Levezethető például az **egyesítés** (X → Y és X → Z alapján X → YZ) és a **felbontás** (X → YZ alapján X → Y). Az **X⁺ attribútumlezárt** kiszámításakor X-ből indulunk. Ha egy ismert függőség bal oldala már benne van a halmazban, hozzáadjuk a jobb oldalát, amíg a halmaz bővül. Ha minden attribútumot elérünk, X szuperkulcs. A minimalitást külön ellenőrizzük.

## 3. Normalizálás egy rendelés példáján

**Cél.** Minden tényt olyan relációban tároljunk, amelynek kulcsától a tény függ. Ha a vevő neve minden tételsorban ismétlődik, egy névváltozás több módosítást kíván, és eltérő nevek maradhatnak az adatbázisban. Ha a terméket csak rendelés részeként tároljuk, az első eladás előtt nehéz felvenni, az utolsó tétel törlésével pedig a neve is elveszik. Ezek a **módosítási, beszúrási és törlési anomáliák**.

**Kiinduló szabályok.** A példában egy rendelésen belül minden termék egyetlen sorban szerepel. Egy rendelés egy vevőé. A terméknév azonosító alapján meghatározott. A tényleges eladási ár rendelésenként eltérhet.

1. **1NF.** Egy mezőben a választott tartomány egyetlen értéke szerepel, ismétlődő oszlopcsoport nincs. A „termékek listája” helyett termékenként egy sort veszünk fel: T(rendelésID, termékID, vevőID, vevőNév, termékNév, darab, eladásiÁr).
2. **Határozzuk meg a függőségeket.** RendelésID → vevőID, vevőID → vevőNév, termékID → termékNév, valamint (rendelésID, termékID) → darab, eladásiÁr. A két azonosító együttes lezártja a teljes séma. Csak a rendelésből a termék, csak a termékből a rendelés nem állapítható meg. A pár tehát kulcsjelölt.
3. **2NF.** Az 1NF mellett minden nem prím attribútum teljesen függ minden kulcsjelölttől. Az összetett kulcs valódi részétől függő adatokat különválasztjuk. Eredmény: Rendelés(rendelésID, vevőID, vevőNév), Termék(termékID, termékNév), RendeltTétel(rendelésID, termékID, darab, eladásiÁr). Az eladási ár a tételben marad, mert a megállapodott árat a termékazonosító önmagában nem rögzíti.
4. **3NF.** Minden nem triviális X → A függőségre X szuperkulcs vagy A prím attribútum. A Rendelés táblában a vevőID → vevőNév megsérti ezt. Leválasztjuk a Vevő(vevőID, vevőNév) táblát, így a Rendelésben csak a rendelésID és a vevőID marad.
5. **Ellenőrizzük a felbontást.** A veszteségmentes összekapcsolás pontosan az eredeti sorokat adja vissza, hamis kombinációk nélkül. A vevőadatok leválasztásakor a közös vevőID a Vevő kulcsa, így egy rendelés egyetlen hozzá tartozó vevősort kaphat vissza. A példa függőségei a felbontás után külön-külön, egy-egy táblán belül ellenőrizhetők. Ez a **függőségmegőrzés**.

**BCNF** esetén minden nem triviális funkcionális függőség bal oldala szuperkulcs. Ez szigorúbb a 3NF-nél, mert nincs kivétel a prím jobb oldalra. A példában megadott függőségek mellett a négy végső tábla BCNF-ben is van. **4NF** esetén minden nem triviális többértékű függőség meghatározója szuperkulcs. Például ha egy oktató nyelvei és oktatott tantárgyai egymástól függetlenek, a két kapcsolatot külön tároljuk. **5NF** az olyan összekapcsolási függőségekkel foglalkozik, amelyek több kisebb reláció veszteségmentes összekapcsolását teszik lehetővé. Ebben a normálformában a nem triviális összekapcsolási függőségeket a kulcsjelöltek indokolják.

## 4. PRIMARY KEY, FOREIGN KEY, UNIQUE és INDEX

| Fogalom | Jelentés | Példa |
|---|---|---|
| PRIMARY KEY | A választott elsődleges azonosító egyedi és minden összetevője kötelező. Táblánként egy ilyen megszorítás van, több oszlopot is tartalmazhat. | RendeltTétel elsődleges kulcsa (rendelésID, termékID). |
| FOREIGN KEY | A megadott hivatkozásnak a céloldalon létező, hivatkozható egyedi kulcsértékhez kell tartoznia. Kötelező kapcsolatnál NOT NULL is kell. | RendeltTétel.termékID a Termék.termékID-re hivatkozik. |
| UNIQUE | Egy oszlop vagy oszlopkombináció egyediségét írja elő. Több ilyen megszorítás is lehet. A NULL kezelése rendszerfüggő. | Kötelező, egyedi cikkszámhoz UNIQUE és NOT NULL együtt ad alternatív azonosítót. |
| INDEX | Segéd-adatszerkezet adott oszlopok vagy kifejezések szerinti gyors kereséshez. A közönséges indexben ismétlődhetnek a kulcsértékek. | A vevőID-re létrehozott index segíthet egy adott vevő rendeléseinek listázásakor. |

Az **indexkulcs** az indexbe rendezett vagy más módon leképezett érték. Több rendelés tartozhat azonos vevőhöz, ezért a vevőID jó indexkulcs lehet, miközben a Rendelés táblát nem azonosítja egyértelműen. Az adatbázis-kezelő gyakran egyedi index segítségével érvényesíti a PRIMARY KEY vagy UNIQUE megszorítást. Az indexelés fizikai hozzáférési út kialakítása. A **denormalizálás** a logikai sémába szándékosan bevitt redundancia, például a számítható rendelésösszeg külön tárolása.

## 5. Indexkezelés és a B-fa

A **B-fa** rendezett, kiegyensúlyozott, többágú keresőfa. Egy csomópontban több rendezett kulcs fér el. Egy belső csomópont k kulcsa k+1 gyermektartományt választ el. Minden levél azonos mélységben van. A csomópontokat tipikusan tárolási lapokhoz méretezik. A nagy elágazás miatt sok rekord között is kevés szintet kell bejárni.

| Művelet | Mi történik? |
|---|---|
| Keresés | A gyökértől indulunk. Ha a gyökérben 30 és 70 választja el a tartományokat, az 52-es kulccsal a középső gyermekbe lépünk. A további csomópontokon ugyanezt ismételjük. |
| Beszúrás | Megkeressük az érték helyét. Ha a csomópont megtelik, szétválasztjuk, és egy elválasztó kulcs kerül a szülőbe. A szétválás a gyökérig terjedhet, ekkor a fa magassága eggyel nő. |
| Törlés | Ha egy csomópont a minimális telítettség alá kerülne, testvércsomópontból átrendezéssel kaphat kulcsot, vagy két csomópont összevonható. A levelek azonos mélysége megmarad. |

A klasszikus **B-fában** belső csomópont kulcsához is tartozhat rekordhivatkozás, így a keresés ott is véget érhet. A **B+ fában** a belső szintek útjelzőként működnek, az adatbejegyzések a levelekben vannak. Az egymáshoz kapcsolt leveleken a kezdőkulcs megkeresése után sorban folytatható egy tartomány bejárása. Ezért hasznos például egy adott időszak rendeléseinek kereséséhez.

**Mikor érdemes indexet létrehozni?** Ha gyakran kérjük le egy vevő rendeléseit időrendben, a (vevőID, dátum) összetett index megfelelő lehet. Először a vevő szerinti tartományt találjuk meg, azon belül már dátum szerinti a sorrend. A kizárólag dátum szerinti kereséshez más oszlopsorrend lehet célszerű. A lekérdezéstervező a szelektivitás és a költség alapján akár teljes táblabejárást is választhat. Minden index tárhelyet igényel, és a beszúrás, törlés vagy indexelt érték módosítása közben az adatbázis-kezelőnek fenn kell tartania. A hasznát a releváns lekérdezések végrehajtási tervével és mérésével ellenőrizzük.

## Rövid szóbeli próba

1. Rajzold fel a Vevő → Rendelés → RendeltTétel és a Termék → RendeltTétel 1:N kapcsolatokat. Mutasd meg az idegen kulcsokat.
2. Mondd ki a funkcionális függőség definícióját és a három Armstrong-axiómát. Vezesd le a rendelésID → vevőNév függést.
3. Indokold a tétel összetett kulcsának minimalitását. Mutasd meg, melyik függés miatt választottad külön a Termék táblát a 2NF, és a Vevő táblát a 3NF elérésénél.
4. Magyarázd el, hogy ugyanaz a vevőID miért lehet egyszerre idegen kulcs és indexelt oszlop, miközben sok rendelésben megismétlődik.
5. Rajzolj egy kétszintű B-fát, keresd meg benne az 52-t, majd mondd el, mi történhet egy megtelt levélbe történő beszúráskor.

## Helyi források

- A követelmény és az eredeti kidolgozás. A PDF 1–4. oldalán a modell és a leképezések, 4–7. oldalán a függőségek, kulcsok és indexek szerepelnek. [Hivatalos tételsor](../../README.md#specalk) · Kapott SPECALK 1 (helyi forrás)
- A saját Adatbázisok 1 előadásaid a logikai tervezéshez. Relációs adatmodell (helyi forrás) · Adatstruktúra helyessége (helyi forrás) · Normalizálás (helyi forrás)
