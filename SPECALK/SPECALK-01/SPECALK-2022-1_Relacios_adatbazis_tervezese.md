# SPECALK-2022-1 – Relációs adatbázis tervezése

> Relációs adatbázis tervezés módszerei.
> - Melyek a relációs adatmodellek fő jellemzői, komponensei? Milyen szabályok alkalmazásával képezhetünk le szemantikai modellt relációs modellbe?
> - Definiálja a funkcionális függőséget! Ismertesse az Armstrong axiómákat! Kulcs, szuperkulcs fogalma. Milyen normálformákat ismer? Normalizálás lépései.
> - primary key, foreign key, unique key, index fogalma
> - index kezelés, bfa felépítése

**A felelet váza:**

1. alapfogalmak: adatbázis, DBMS, adatbázisrendszer, adatmodell;
2. a relációs modell jellemzői és három komponense;
3. az ER-modell és leképezése táblákra (egy ER-ábrán megmutatva);
4. funkcionális függőség, kulcsok, Armstrong-axiómák, lezárt;
5. normálformák és a normalizálás lépései a rendelés példáján, egy 3NF-ben lévő, de BCNF-et sértő ellenpéldával;
6. PRIMARY KEY, FOREIGN KEY, UNIQUE, INDEX, ugyanerre a példára Oracle DDL-lel;
7. a B-fa felépítése, beszúrás lépésenként, a B+ fa, a B\*-fa és az Oracle indexe. Mikor segít az index?

A tétel négy kérdésköre a relációs modell és az egyed–kapcsolat modell leképezése, a függőségek és a normalizálás, az SQL-kulcsok és az index, végül az indexkezelés és a B-fa. A példában egy webáruház rendeléseit tervezzük meg. Ugyanazon a példán látszik, melyik döntés biztosítja az adatok helyességét, és melyik teszi gyorsabbá a keresést.

## 0. Alapfogalmak

| Fogalom | Jelentés |
|---|---|
| **Adatbázis** (DB) | Egy szakterület tartósan (perzisztensen) tárolt, összefüggő adatainak összessége. Egy adatmodell szerkezetét követi, és a hatékonysághoz, az integritáshoz és az adatvédelemhez szükséges metaadatokat is tárolja. |
| **Adatbázis-kezelő rendszer** (DBMS) | Az adatbázishoz szabályozott hozzáférést adó szoftver. Lekérdezést, módosítást, tranzakciókezelést, jogosultságkezelést és helyreállítást biztosít. Relációs változata az RDBMS, például Oracle, PostgreSQL, MySQL, SQL Server. |
| **Adatbázisrendszer** (DBS) | Az adatbázis, a DBMS és az adatbázist használó alkalmazások együttese. |
| **Adatmodell** | Matematikai alapú formalizmus a valóság adatainak leírására: szerkezet, műveletek és integritási szabályok. Fajtái például a hierarchikus, a hálós, a relációs, az objektumrelációs és a dokumentumalapú (NoSQL) modell. |

**Az absztrakció szintjei.** A **szemantikai** (fogalmi) modell emberközeli, a lényeget emeli ki, de nem teljes. Ilyen az ER-modell. Az **adatbázis** (logikai) modell gépközeli és teljes, például a relációs séma. Ezt követi a **fizikai** szint: táblaterek, indexek, particionálás.

## 1. A relációs modell és a szemantikai modell leképezése

A **szemantikai modell** a szakterület fogalmait írja le. Megmondja például, hogy egy vevő több rendelést adhat le, és egy rendelés több terméket tartalmazhat. A **logikai tervezés** során ezekből relációs sémákat és megszorításokat készítünk. A **fizikai tervezés** során választunk például indexet a gyakori lekérdezésekhez.

**A relációs modell fő jellemzői** (E. F. Codd, 1970):

- **Matematikai alapon áll:** a reláció halmaz, a műveletek a relációs algebrából jönnek.
- Az adatbázis **egyenrangú táblákból** áll. Nincs rögzített hozzáférési út vagy szülő–gyerek hierarchia, mint a hierarchikus és a hálós modellben.
- **A kapcsolatok az adatértékeken keresztül** valósulnak meg (kulcs és idegen kulcs). Nincsenek mutatók.
- **Halmazorientált műveletek:** egy utasítás sorok egész halmazán dolgozik. Soronkénti, rekordorientált feldolgozás is lehetséges, például kurzorral.
- **Adatfüggetlenség:** a logikai séma nem függ a fizikai tárolástól. Egy index felvétele nem változtatja meg a lekérdezéseket.
- **Szabványos, deklaratív nyelv** (SQL): azt írjuk le, *mit* kérünk, a *hogyan*-t a lekérdezéstervező dönti el.

| A relációs modell komponense | Mit jelent? | Példa |
|---|---|---|
| Adatszerkezet | A séma a reláció nevét és attribútumait adja meg, az attribútumokhoz értéktartomány tartozik. Egy adott állapotban a reláció az azonos szerkezetű sorok halmaza. | A Termék sémája termékazonosítót és nevet tartalmaz. Egy sor egy konkrét terméket ír le. |
| Műveletek | A relációs algebra műveletei relációkból új relációt képeznek. A szelekció sorokat választ, a projekció attribútumokat választ, az összekapcsolás egyezési feltétel alapján párosít sorokat. | Kiválasztjuk egy vevő rendeléseit, majd a rendelésazonosító alapján hozzájuk kapcsoljuk a tételeket. |
| Integritási feltételek | Megadják a megengedett adatbázis-állapotokat. Ide tartozik az értéktartomány, az egyediség, az egyed- és a hivatkozási integritás. | A darabszám pozitív, a rendelés azonosítója egyedi, minden tétel létező rendelésre hivatkozik. |

Az elméleti relációban nincs sorsorrend és nincs két azonos sor. SQL-lekérdezés eredményében ismétlődés előfordulhat, a megjelenítés sorrendjét pedig az ORDER BY írja elő.

**A szerkezet elemei:**

- **Értéktartomány** (*domain*): a megengedett értékek halmaza és a rajta értelmezett műveletek, például NUMBER(10), DATE, egy CHECK-feltétel.
- **Attribútum** (mező, oszlop): név és értéktartomány. Egy cellában egyetlen, atomi érték áll.
- **Sor** (rekord, *tuple*): egy egyed egy előfordulása.
- **Reláció** (tábla): azonos szerkezetű sorok névvel ellátott halmaza.
- **Relációséma:** R(A₁, …, Aₙ), a reláció neve és attribútumai.

**A relációs algebra alapműveletei:**

- **szelekció** (σ): sorok kiválasztása feltétel alapján,
- **projekció** (π): oszlopok kiválasztása,
- **Descartes-szorzat** (×),
- **unió** (∪), **különbség** (−),
- **átnevezés** (ρ).

Belőlük származtatható például az **összekapcsolás** (⋈, *join*), a **metszet** (∩) és az **osztás** (÷). Az SQL a WHERE-rel szelekciót, a SELECT-listával projekciót, a JOIN-nal összekapcsolást végez.

### Egyed–kapcsolat (ER) modellből táblák

Az **ER-modell** (Chen, 1976) egyszerű, grafikus szemantikai modell. Három eleme van:

- **egyedtípus:** a modellezett világ elkülöníthető dolgainak halmaza, például Vevő, Termék,
- **kapcsolat:** az egyedek közötti összefüggés, számossággal (1:1, 1:N, N:M) és a részvétel kötelező vagy opcionális voltával,
- **tulajdonság:** egyszerű, kulcs-, összetett, többértékű vagy származtatott.

A **gyenge egyed** önmagában nem azonosítható, csak a tulajdonos egyedhez fűződő kapcsolatán keresztül. Ilyen a rendelés tételsora.

A webáruház ER-modellje, rögtön a leképezés eredményével (táblák, kulcsok, idegen kulcsok):

```mermaid
erDiagram
    VEVO ||..o{ RENDELES : "lead"
    RENDELES ||--|{ RENDELT_TETEL : "tartalmaz"
    TERMEK ||--o{ RENDELT_TETEL : "szerepel"
    VEVO ||--o{ VEVO_TELEFON : "elerheto"
    VEVO {
        number vevoID PK
        varchar nev
        varchar iranyitoszam
        varchar varos
        varchar utca
    }
    VEVO_TELEFON {
        number vevoID PK,FK
        varchar telefonszam PK
    }
    RENDELES {
        number rendelesID PK
        number vevoID FK "NOT NULL"
        date datum
    }
    TERMEK {
        number termekID PK
        varchar cikkszam UK
        varchar nev
    }
    RENDELT_TETEL {
        number rendelesID PK,FK
        number termekID PK,FK
        number darab "CHECK > 0"
        number eladasiAr
    }
```

A szaggatott vonal jelzi, hogy a vevő kulcsa nem része a rendelés azonosítójának. A folytonos kapcsolatoknál a szülő kulcsa az azonosító része. **Egy végleges rendeléshez legalább egy tétel kell.** A későbbi idegen kulcs csak azt garantálja, hogy minden tételhez van rendelés. A másik irányt külön kell ellenőrizni, például véglegesítéskor és az utolsó tétel törlésekor.

- *a Vevő–Rendelés 1:N kapcsolat idegen kulcsként a „sok” oldalra került,*
- *a Rendelés–Termék N:M kapcsolatból kapcsolótábla lett (RENDELT_TETEL) a kapcsolat saját adataival,*
- *a többértékű telefonszám külön táblába került,*
- *az összetett cím mezőkre bomlott.*

| Mit látunk az ER-modellben? | Leképezési szabály |
|---|---|
| Erős egyedtípus | Saját tábla. A tulajdonságokból oszlopok, a kiválasztott azonosítóból elsődleges kulcs lesz. Egy egyed-előfordulásnak egy sor felel meg. |
| Összetett, többértékű, származtatott attribútum | Az összetett címet szükség szerint irányítószámra, városra, utcára bontjuk. Több telefonszámhoz külön VevőTelefon(vevőID, szám) tábla célszerű. A rendelés összegét rendszerint a tételekből számítjuk. |
| 1:N kapcsolat | Az „egy” oldal kulcsa a „sok” oldalra kerül idegen kulcsként. Egy rendeléshez egy vevő tartozik, ezért a Rendelés sorában van a vevőID. Kötelező vevő esetén az oszlop NOT NULL. |
| 1:1 kapcsolat | Az egyik oldalra idegen kulcs kerül UNIQUE megszorítással. Célszerű arra az oldalra tenni, ahol a részvétel kötelező, így NOT NULL is előírható. A másik oldal kötelező részvétele külön ellenőrzést igényelhet. |
| N:M kapcsolat | Kapcsolótáblát készítünk mindkét egyed idegen kulcsával. A kapcsolat saját adatai is ide kerülnek. A RendeltTétel tárolja, hogy melyik rendelésben melyik termékből hány darabot kértek és milyen egységáron. |
| Gyenge egyed | Az azonosításhoz a tulajdonos kulcsa és egy helyi részazonosító együtt kell. Ha tételsorszámot használunk, a kulcs lehet (rendelésID, sorszám). |
| Rekurzív kapcsolat | A szerepek ugyanahhoz az egyedtípushoz tartoznak. Egy vezető több dolgozójához a Dolgozó.vezetőID a Dolgozó saját kulcsára hivatkozhat. |

**Az általános szabály, amiből a fentiek következnek** (`SPECALK_1.pdf`, 4. o.):

1. A kapcsolathoz felveszünk egy relációt, amelynek attribútumai a résztvevő egyedek kulcsai és a kapcsolat saját tulajdonságai.
2. Ha ennek a relációnak a kulcsa megegyezik valamelyik résztvevő egyed kulcsával, a kapcsolatreláció **beolvasztható** abba az egyedtáblába.
   - 1:N-nél ez a „sok” oldal, ezért kerül oda az idegen kulcs.
   - N:M-nél nincs ilyen egyezés, ezért marad külön kapcsolótábla.

Ugyanez a **rekurzív N:M** kapcsolatra: például „alkatrész része alkatrésznek” esetén egy Összetétel(főID, részID, darab) tábla jön létre, két, ugyanarra a táblára mutató idegen kulccsal.

**1:1 kapcsolat a részvétel szerint:**

| Részvétel | Javasolt leképezés |
|---|---|
| mindkét oldal kötelező (totális–totális) | Összevonhatók. Külön tábláknál egy NOT NULL UNIQUE idegen kulccsal minden hivatkozó sornak pontosan egy párja van, de a hivatkozott sor még maradhat pár nélkül. Erre további ellenőrzés kell. |
| az egyik oldal kötelező | Az idegen kulcs a **kötelező** oldalra kerül, NOT NULL UNIQUE megszorítással. |
| mindkét oldal opcionális | NULL-t megengedő UNIQUE idegen kulcs, ha az adott rendszer több NULL-t megenged. Külön kapcsolótáblánál mindkét idegen kulcs kötelező és külön-külön egyedi. A pár egyedisége önmagában még N:M-et engedne. |

## 2. Funkcionális függőség, kulcsok és Armstrong-axiómák

**X → Y** akkor érvényes funkcionális függőség, ha a reláció minden megengedett állapotában bármely két, X-en megegyező sor Y-on is megegyezik. X és Y attribútumhalmazok lehetnek. A szabályt a szakterület jelentése indokolja. Attól, hogy egy mai mintában minden vevő neve különböző, a név még nem határozza meg a vevőazonosítót.

**A függőségek fajtái:**

- **Triviális:** Y ⊆ X, mindig teljesül. Például (rendelésID, termékID) → rendelésID.
- **Teljes:** X → Y, és X egyetlen valódi részhalmazától sem függ Y.
- **Részleges:** Y már X egy valódi részétől is függ. A 2NF ezt a kulcsjelöltek és a nem prím attribútumok között tiltja.
- **Tranzitív:** X → Y és Y → Z, miközben Y nem határozza meg X-et. Ekkor Z tranzitívan függ X-től. Ha X kulcsjelölt, Y nem szuperkulcs és Z egy Y-on kívüli nem prím attribútum, akkor Y → Z sérti a 3NF-et.

**Szuperkulcs** az az attribútumhalmaz, amely a sor minden attribútumát meghatározza. **Kulcsjelölt** a tartalmazásra nézve minimális szuperkulcs. Bármelyik attribútumát elhagyva megszűnik a garantált azonosítás. Egy táblának több kulcsjelöltje is lehet. Közülük egyet választunk elsődleges kulcsnak. **Prímattribútum** bármely kulcsjelölt valamelyik tagja.

**Kulcsfajták:**

- az **elsődleges kulcs** a kiválasztott kulcsjelölt,
- a többi kulcsjelölt **alternatív kulcs** (SQL-ben UNIQUE + NOT NULL),
- az **idegen kulcs** egy másik (vagy ugyanazon) tábla kulcsára hivatkozik,
- a **helyettesítő kulcs** (*surrogate key*) jelentés nélküli, generált azonosító (szekvencia, IDENTITY),
- a **természetes kulcs** a szakterületből jön, például cikkszám vagy adóazonosító.

Az idegen kulcs hivatkozik, az indexkulcs a keresést segíti. Egyik szerep sem követel önmagában egyediséget. Egy oszlop több szerepet is betölthet. Egy 1:1 kapcsolatban például ugyanaz az oszlop elsődleges és idegen kulcs is lehet, ilyenkor az egyediséget az elsődleges kulcs adja.

| Armstrong-axióma | Szabály | Mire használjuk? |
|---|---|---|
| Reflexivitás | Ha Y ⊆ X, akkor X → Y. | A (rendelésID, termékID) pár meghatározza a saját rendelésID tagját. |
| Bővítés | Ha X → Y, akkor XZ → YZ. Itt az egymás mellé írás halmazunió. | Ugyanazon attribútumok hozzáadása mindkét oldalhoz érvényes függést ad. |
| Tranzitivitás | Ha X → Y és Y → Z, akkor X → Z. | A rendelésID meghatározza a vevőID-t, az pedig a vevő nevét. Így a rendelésID a vevő nevét is meghatározza. |

Az axiómák helyesek és teljesek a funkcionális függőségekre. Levezethető például az **egyesítés** (X → Y és X → Z alapján X → YZ) és a **felbontás** (X → YZ alapján X → Y). Az **X⁺ attribútumlezárt** kiszámításakor X-ből indulunk. Ha egy ismert függőség bal oldala már benne van a halmazban, hozzáadjuk a jobb oldalát, amíg a halmaz bővül. Ha minden attribútumot elérünk, X szuperkulcs. A minimalitást külön ellenőrizzük.

**Lezárt kiszámítása a példán.** Jelölés: R = rendelésID, T = termékID, V = vevőID, VN = vevőNév, TN = termékNév, D = darab, A = eladási ár. A függőségek:

- R → V,
- V → VN,
- T → TN,
- RT → DA.

| Lépés | Felhasznált függőség | {R, T}⁺ |
|---|---|---|
| kezdés | – | {R, T} |
| 1. | R → V | {R, T, V} |
| 2. | V → VN | {R, T, V, VN} |
| 3. | T → TN | {R, T, V, VN, TN} |
| 4. | RT → DA | {R, T, V, VN, TN, D, A}: **minden attribútum** |

- **{R, T} tehát szuperkulcs.**
- **Minimális is:** {R}⁺ = {R, V, VN} és {T}⁺ = {T, TN}, egyik sem a teljes séma.
- **{R, T} az egyetlen kulcsjelölt.** R és T egyik függőség jobb oldalán sem szerepel, ezért mindkettőt eleve fel kell venni. A maradék öt attribútumot egymástól függetlenül hozzáadhatjuk vagy elhagyhatjuk. Így 2⁵ = 32 szuperkulcs van, és csak a legszűkebb minimális.

**Két további fogalom:**

- **A függőséghalmaz lezártja** (F⁺): az F-ből az axiómákkal levezethető összes függőség. Két függőséghalmaz akkor **ekvivalens**, ha a lezártjuk azonos.
- **Minimális (irreducibilis) fedés:** F-fel ekvivalens, tovább már nem egyszerűsíthető halmaz. Több ilyen is lehet, a függőségek száma sem feltétlenül a lehető legkisebb. A jobb oldalak egyeleműek, a bal oldalak nem szűkíthetők, és egyik függőség sem hagyható el. A 3NF-be bontó szintézis algoritmus ebből indul.

## 3. Normalizálás egy rendelés példáján

**Cél.** Minden tényt olyan relációban tároljunk, amelynek kulcsától a tény függ. Ha a vevő neve minden tételsorban ismétlődik, egy névváltozás több módosítást kíván, és eltérő nevek maradhatnak az adatbázisban. Ha a terméket csak rendelés részeként tároljuk, az első eladás előtt nehéz felvenni, az utolsó tétel törlésével pedig a neve is elveszik. Ezek a **módosítási, beszúrási és törlési anomáliák**.

**Kiinduló szabályok.** A példában egy rendelésen belül minden termék egyetlen sorban szerepel. Egy rendelés egy vevőé. A terméknév azonosító alapján meghatározott. A tényleges eladási ár rendelésenként eltérhet.

```mermaid
flowchart LR
    U["Nem normalizált:<br/>egy rendelés egy sor,<br/>a termékek listája egy mezőben"] -- "ismétlődő csoport<br/>sorokra bontása" --> N1["1NF<br/>T(R, T, V, VN, TN, D, A)<br/>kulcs: (R, T)"]
    N1 -- "részleges függések<br/>R → V, VN és T → TN<br/>leválasztása" --> N2["2NF<br/>Rendelés(R, V, VN)<br/>Termék(T, TN)<br/>RendeltTétel(R, T, D, A)"]
    N2 -- "tranzitív függés<br/>V → VN<br/>leválasztása" --> N3["3NF (és BCNF)<br/>Vevő(V, VN)<br/>Rendelés(R, V)<br/>Termék(T, TN)<br/>RendeltTétel(R, T, D, A)"]
```

1. **1NF.** Egy mezőben a választott tartomány egyetlen értéke szerepel, ismétlődő oszlopcsoport nincs. A „termékek listája” helyett termékenként egy sort veszünk fel: T(rendelésID, termékID, vevőID, vevőNév, termékNév, darab, eladásiÁr).
2. **Határozzuk meg a függőségeket.** RendelésID → vevőID, vevőID → vevőNév, termékID → termékNév, valamint (rendelésID, termékID) → darab, eladásiÁr. A két azonosító együttes lezártja a teljes séma. Csak a rendelésből a termék, csak a termékből a rendelés nem állapítható meg. A pár tehát kulcsjelölt.
3. **2NF.** Az 1NF mellett minden nem prím attribútum teljesen függ minden kulcsjelölttől. Az összetett kulcs valódi részétől függő adatokat különválasztjuk. Eredmény: Rendelés(rendelésID, vevőID, vevőNév), Termék(termékID, termékNév), RendeltTétel(rendelésID, termékID, darab, eladásiÁr). Az eladási ár a tételben marad, mert a megállapodott árat a termékazonosító önmagában nem rögzíti.
4. **3NF.** Minden nem triviális X → A függőségre X szuperkulcs vagy A prím attribútum. A Rendelés táblában a vevőID → vevőNév megsérti ezt. Leválasztjuk a Vevő(vevőID, vevőNév) táblát, így a Rendelésben csak a rendelésID és a vevőID marad.
5. **Ellenőrizzük a felbontást.** A veszteségmentes összekapcsolás pontosan az eredeti sorokat adja vissza, hamis kombinációk nélkül. A vevőadatok leválasztásakor a közös vevőID a Vevő kulcsa, így egy rendelés egyetlen hozzá tartozó vevősort kaphat vissza. A példa függőségei a felbontás után külön-külön, egy-egy táblán belül ellenőrizhetők. Ez a **függőségmegőrzés**.

**Veszteségmentes kettébontás feltétele** (Heath-tétel): R(X, Y, Z) felbontása R₁(X, Y) és R₂(X, Z) táblára veszteségmentes, ha X → Y vagy X → Z teljesül. Vagyis a közös attribútumhalmaz legalább az egyik rész kulcsa.

**BCNF** esetén minden nem triviális funkcionális függőség bal oldala szuperkulcs. Ez szigorúbb a 3NF-nél, mert nincs kivétel a prím jobb oldalra. A példában megadott függőségek mellett a négy végső tábla BCNF-ben is van. **4NF** esetén minden nem triviális többértékű függőség meghatározója szuperkulcs. Például ha egy oktató nyelvei és oktatott tantárgyai egymástól függetlenek, a két kapcsolatot külön tároljuk. **5NF** az olyan összekapcsolási függőségekkel foglalkozik, amelyek több kisebb reláció veszteségmentes összekapcsolását teszik lehetővé. Ebben a normálformában a nem triviális összekapcsolási függőségeket a kulcsjelöltek indokolják.

**Ellenpélda: 3NF, de nem BCNF.** Konzultáció(hallgató, tárgy, oktató). A szabályok:

- egy hallgatónak egy tárgyból egy konzulense van: (hallgató, tárgy) → oktató,
- minden oktató egyetlen tárgyat tanít: oktató → tárgy.

A kulcsjelöltek ekkor (hallgató, tárgy) és (hallgató, oktató). Pythonnal ellenőriztem.

- **3NF:** az oktató → tárgy függés jobb oldala, a tárgy, **prím** attribútum, ezért a 3NF teljesül.
- **BCNF:** az oktató nem szuperkulcs, ezért a BCNF sérül.
- **Ára:** ha egy oktató tárgya változik, minden hallgatósorában át kell írni.
- **BCNF-felbontás:** OktatóTárgy(**oktató**, tárgy) és Konzultáció(**hallgató, oktató**). Ez veszteségmentes. Viszont a (hallgató, tárgy) → oktató függés már **egyik táblán belül sem** ellenőrizhető, tehát **elveszik a függőségmegőrzés**.
- Ezért mondjuk, hogy a 3NF-be bontás mindig elvégezhető veszteségmentesen **és** függőségmegőrzően, a BCNF-be bontás nem mindig.

| Normálforma | Követelmény | Mit szüntet meg? |
|---|---|---|
| 1NF | minden mezőben egyetlen, a választott tartomány szerint atomi érték | ismétlődő csoportok |
| 2NF | 1NF + minden nem prím attribútum minden kulcsjelölttől teljesen függ | redundancia az összetett kulcs része miatt |
| 3NF | minden nem triviális X → A esetén X szuperkulcs vagy A prím (szerepel valamelyik kulcsjelöltben) | nem szuperkulcstól függő nem prím attribútumok okozta redundancia |
| BCNF | minden nem triviális X → A-ra X szuperkulcs | a 3NF-ben még megengedett, nem szuperkulcsból prím attribútumba mutató nem triviális függések |
| 4NF | BCNF + minden nem triviális többértékű függés (X ↠ Y) bal oldala szuperkulcs | független többértékű tények keresztszorzata |
| 5NF | minden nem triviális összekapcsolási függés kulcsjelöltekből következik | csak több táblára bontva megszüntethető redundancia |

A gyakorlatban **3NF-ig vagy BCNF-ig** normalizálunk.

A **denormalizálás** tudatos, ellenőrzött visszalépés a teljesítményért, például adattárházban vagy egy gyakran olvasott, számított összegnél. Ilyenkor a redundáns adat helyességéről (triggerrel, alkalmazáskóddal, materializált nézettel) gondoskodni kell.

## 4. PRIMARY KEY, FOREIGN KEY, UNIQUE és INDEX

| Fogalom | Jelentés | Példa |
|---|---|---|
| PRIMARY KEY | A választott elsődleges azonosító egyedi és minden összetevője kötelező. Táblánként legfeljebb egy ilyen megszorítás van, több oszlopot is tartalmazhat. | RendeltTétel elsődleges kulcsa (rendelésID, termékID). |
| FOREIGN KEY | A megadott hivatkozásnak a céloldalon létező, hivatkozható egyedi kulcsértékhez kell tartoznia. Kötelező kapcsolatnál NOT NULL is kell. | RendeltTétel.termékID a Termék.termékID-re hivatkozik. |
| UNIQUE | Egy oszlop vagy oszlopkombináció egyediségét írja elő. Több ilyen megszorítás is lehet. A NULL kezelése rendszerfüggő. | Kötelező, egyedi cikkszámhoz UNIQUE és NOT NULL együtt ad alternatív azonosítót. |
| INDEX | Segéd-adatszerkezet adott oszlopok vagy kifejezések szerinti gyors kereséshez. A közönséges indexben ismétlődhetnek a kulcsértékek. | A vevőID-re létrehozott index segíthet egy adott vevő rendeléseinek listázásakor. |

Az **indexkulcs** az indexbe rendezett vagy más módon leképezett érték. Több rendelés tartozhat azonos vevőhöz, ezért a vevőID jó indexkulcs lehet, miközben a Rendelés táblát nem azonosítja egyértelműen. Az adatbázis-kezelő gyakran egyedi index segítségével érvényesíti a PRIMARY KEY vagy UNIQUE megszorítást. Az indexelés fizikai hozzáférési út kialakítása. A **denormalizálás** a logikai sémába szándékosan bevitt redundancia, például a számítható rendelésösszeg külön tárolása.

**A megszorítások és az index különbsége:**

- A **megszorítás** (*constraint*) **logikai szabály**: megmondja, milyen adat megengedett. Az ellenőrzés rendszerint az utasítás végéig megtörténik. Halasztott ellenőrzésnél a COMMIT is meghiúsulhat.
- Az **index** fizikai hozzáférési út. A hagyományos index az olvasást gyorsíthatja, cserébe helyet foglal és karbantartást igényel. Egyedi indexszel egyediség is kikényszeríthető.
- A többi megszorítás: **NOT NULL** (kötelező kitöltés), **CHECK** (soron belüli logikai feltétel, például darab > 0).

**A példa Oracle-szintaxissal** (a DB2 előadás „out-of-line”, külön ALTER TABLE-ös stílusában):

```sql
CREATE TABLE vevo (
    vevo_id   NUMBER(10)    NOT NULL,
    nev       VARCHAR2(100) NOT NULL
);
CREATE TABLE termek (
    termek_id NUMBER(10)    NOT NULL,
    cikkszam  VARCHAR2(20)  NOT NULL,
    nev       VARCHAR2(100) NOT NULL
);
CREATE TABLE rendeles (
    rendeles_id NUMBER(10) NOT NULL,
    vevo_id     NUMBER(10) NOT NULL,          -- kötelező kapcsolat
    datum       DATE DEFAULT SYSDATE NOT NULL
);
CREATE TABLE rendelt_tetel (
    rendeles_id NUMBER(10)   NOT NULL,
    termek_id   NUMBER(10)   NOT NULL,
    darab       NUMBER(5)    NOT NULL,
    eladasi_ar  NUMBER(12,2) NOT NULL
);

ALTER TABLE vevo     ADD CONSTRAINT vevo_pk     PRIMARY KEY (vevo_id);
ALTER TABLE termek   ADD CONSTRAINT termek_pk   PRIMARY KEY (termek_id);
ALTER TABLE termek   ADD CONSTRAINT termek_uk   UNIQUE (cikkszam);         -- alternatív kulcs
ALTER TABLE rendeles ADD CONSTRAINT rendeles_pk PRIMARY KEY (rendeles_id);
ALTER TABLE rendeles ADD CONSTRAINT rendeles_vevo_fk
      FOREIGN KEY (vevo_id) REFERENCES vevo (vevo_id);
ALTER TABLE rendelt_tetel ADD CONSTRAINT tetel_pk PRIMARY KEY (rendeles_id, termek_id);
ALTER TABLE rendelt_tetel ADD CONSTRAINT tetel_rendeles_fk
      FOREIGN KEY (rendeles_id) REFERENCES rendeles (rendeles_id) ON DELETE CASCADE;
ALTER TABLE rendelt_tetel ADD CONSTRAINT tetel_termek_fk
      FOREIGN KEY (termek_id) REFERENCES termek (termek_id);
ALTER TABLE rendelt_tetel ADD CONSTRAINT tetel_darab_ck CHECK (darab > 0);

-- Az idegen kulcsokhoz az Oracle NEM hoz létre indexet, ezért kézzel:
CREATE INDEX rendeles_vevo_datum_ix ON rendeles (vevo_id, datum);
CREATE INDEX tetel_termek_ix        ON rendelt_tetel (termek_id);
```

**Oracle-sajátosságok** (DB2, 4. előadás):

- Az Oracle a PRIMARY KEY és a UNIQUE érvényesítéséhez használhat megfelelő meglévő, akár nem egyedi indexet is. Ennek hiányában azonnali, nem halasztható megszorításhoz jellemzően egyedi indexet készít. Halasztható megszorításnál a köztes ismétlődések miatt nem egyedi indexre van szükség.
- Az elsődleges kulcshoz automatikusan létrehozott index alapértelmezésben a megszorítás nevét kapja. Ha az Oracle a kulcs miatt hozta létre az indexet, a megszorítás törlésekor alapesetben az indexet is törli. A `KEEP INDEX` záradékkal megtarthatjuk. Ha a kulcs ellenőrzésére már meglévő indexet használt, azt alapértelmezésben megtartja.
- A FOREIGN KEY-hez **nem** hoz létre indexet. Érdemes kézzel indexelni, mert gyorsíthatja az összekapcsolást. Ráadásul index nélkül a szülősor törlése vagy kulcsmódosítása a gyerektábla teljes bejárásával és szélesebb zárolással járhat.
- **ON DELETE CASCADE:** a szülő törlése a gyerekeket is törli. A másik lehetőség az **ON DELETE SET NULL**. Ha egyiket sem adjuk meg, a törlés hibát ad, amíg van hivatkozó sor.
- Oracle-ben a `UNIQUE(a, b)` mellett több `(NULL, NULL)` sor lehet. Két `(1, NULL)` viszont ütközik, mert a nem NULL részek megegyeznek. Alternatív kulcsnál minden összetevőre kell a NOT NULL.

## 5. Indexkezelés és a B-fa

A **B-fa** rendezett, kiegyensúlyozott, többágú keresőfa. Egy csomópontban több rendezett kulcs fér el. Egy belső csomópont k kulcsa k+1 gyermektartományt választ el. Minden levél azonos mélységben van. A csomópontokat tipikusan tárolási lapokhoz méretezik. A nagy elágazás miatt sok rekord között is kevés szintet kell bejárni.

**Az itt használt jelölésben** d ≥ 1 a gyökéren kívüli csomópontok minimális kulcsszáma. A „rend” szó más könyvekben a maximális gyerekszámot is jelölheti.

- minden csomópontban legfeljebb 2d kulcs van,
- a gyökér kivételével minden csomópontban legalább *d* kulcs van (legalább félig telített),
- egy *k* kulcsú belső csomópontnak k + 1 gyereke van,
- különböző kulcsoknál az első részfában az első kulcsnál kisebbek, az utolsóban az utolsónál nagyobbak vannak, a többi részfát két szomszédos kulcs határolja,
- **minden levél azonos mélységben** van.

A belső gyökérnek legalább két, a többi belső csomópontnak legalább d + 1 gyereke van. Rögzített d mellett a magasság O(log n). Kereséskor szintenként egy csomópontot vizsgálunk. Módosításkor a szülő és a szomszédos testvér is szerepet kaphat, de szintenként csak állandó számú csomópontot érintünk.

| Művelet | Mi történik? |
|---|---|
| Keresés | A gyökértől indulunk. Ha a gyökérben 30 és 70 választja el a tartományokat, az 52-es kulccsal a középső gyermekbe lépünk. A további csomópontokon ugyanezt ismételjük. |
| Beszúrás | Megkeressük az érték helyét. Ha a beszúrással túllépnénk a csomópont kapacitását, szétválasztjuk, és egy elválasztó kulcs kerül a szülőbe. A szétválás a gyökérig terjedhet, ekkor a fa magassága eggyel nő. |
| Törlés | Ha egy csomópont a minimális telítettség alá kerülne, testvércsomópontból átrendezéssel kaphat kulcsot, vagy két csomópont összevonható. A levelek azonos mélysége megmarad. |

### 5.1 Beszúrás lépésenként

Az előadás kulcssorozata: 17, 14, 19, 23, 67, 76, 54, 12, 50, 72, 9. A legkisebb, **legfeljebb 2 kulcsos** csomópontokkal (d = 1, ez a 2–3 fa) építjük fel. Ha egy csomópontba egy harmadik kulcs kerülne, a **középső kulcs felmegy** a szülőbe, a csomópont pedig kettéválik. Pythonnal szimulálva:

| Beszúrás | A fa a beszúrás után (szintenként) | Mi történt? |
|---|---|---|
| 17, 14 | [14, 17] | a gyökér egyben levél |
| 19 | [17] → [14] [19] | túlcsordulás: a 17 felmegy, **a fa magassága nő** |
| 23 | [17] → [14] [19, 23] | |
| 67 | [17, 23] → [14] [19] [67] | a [19, 23, 67] levél vált ketté, a 23 felment |
| 76 | [17, 23] → [14] [19] [67, 76] | |
| 54 | [23] → [17] [67] → [14] [19] [54] [76] | a levél [54, 67, 76] vált, a 67 felment. A gyökér [17, 23, 67] is túlcsordult, ezért a 23 új gyökér lett: **láncolt hasítás a gyökérig** |
| 12, 50, 72 | [23] → [17] [67] → [12, 14] [19] [50, 54] [72, 76] | csak levelekbe kerülnek, nincs hasítás |
| 9 | [23] → [12, 17] [67] → [9] [14] [19] [50, 54] [72, 76] | a [9, 12, 14] levél vált, a 12 felment |

A végeredmény. Minden levél azonos, második mélységben van:

```mermaid
flowchart TB
    R["23"] --> A["12 | 17"]
    R --> B["67"]
    A --> L1["9"]
    A --> L2["14"]
    A --> L3["19"]
    B --> L4["50 | 54"]
    B --> L5["72 | 76"]
    classDef leaf fill:#d4edda,stroke:#1e8449,color:#000
    class L1,L2,L3,L4,L5 leaf
```

**Keresés:** az 54 keresése a gyökérnél 23 < 54, ezért jobbra. A 67-es csomópontnál 54 < 67, ezért balra. Az [50 | 54] levélben megvan. Ez **3 csomópont-olvasás** 11 kulcs között. A tényleges indexblokk mérete és a kulcsok hossza határozza meg, hány bejegyzés fér el.

**Miért kevés a szint?** Ha egy B+ fa belső blokkjából 200 gyermek érhető el, és egy levélben 200 bejegyzés fér el, akkor három teljes szint kapacitása 200³ = 8 millió, négyé 200⁴ = 1,6 milliárd bejegyzés. A tényleges telítettség ennél kisebb lehet. A bejárt blokkok egy része már a memóriában lehet, így a szintek száma nem adja meg a fizikai lemezolvasások számát.

### 5.2 B-fa, B+ fa, B*-fa és az Oracle-index

A klasszikus **B-fában** belső csomópont kulcsához is tartozhat rekordhivatkozás, így a keresés ott is véget érhet. A **B+ fában** a belső szintek útjelzőként működnek, az adatbejegyzések a levelekben vannak. Az egymáshoz kapcsolt leveleken a kezdőkulcs megkeresése után sorban folytatható egy tartomány bejárása. Ezért hasznos például egy adott időszak rendeléseinek kereséséhez.

A **B\*-fa** túlcsorduláskor először a testvérrel próbálja újraosztani a kulcsokat. Ha az is tele van, két csomópontból hármat képez. Ezzel a gyökér körüli kivételektől és a kerekítéstől eltekintve legalább körülbelül kétharmados telítettséget biztosít. A B+ jelölés az adatok elhelyezésére, a B\* az újraelosztás szabályára utal.

```mermaid
flowchart TB
    ROOT["Gyökérblokk (root)"] --> BR1["Ágblokk (branch)"]
    ROOT --> BR2["Ágblokk (branch)"]
    BR1 --> LF1["Levélblokk<br/>kulcs + ROWID párok<br/>◀ lánc ▶"]
    BR1 --> LF2["Levélblokk<br/>kulcs + ROWID párok<br/>◀ lánc ▶"]
    BR2 --> LF3["Levélblokk<br/>kulcs + ROWID párok<br/>◀ lánc ▶"]
    LF2 -. "ROWID alapján<br/>egyetlen blokkolvasás" .-> TBL[("Tábla (heap)<br/>adatblokkok")]
    classDef leaf fill:#d4edda,stroke:#1e8449,color:#000
    class LF1,LF2,LF3 leaf
```

*A „◀ lánc ▶” jelölés: a levélblokkok kétirányú láncolt listát alkotnak, ezen halad a tartománykeresés.*

**Az Oracle hagyományos B-tree indexe halomtáblán** a levelek szerepe alapján a B+ fához hasonlít.

- **Gyökér- és ágblokkok** (*root*, *branch*) a kulcstartományokkal.
- **Levélblokkok:** minden indexelt értékhez a **kulcsot és a ROWID-t** tárolják. A ROWID a sor fizikai címe: objektum, fájl, blokk, blokkon belüli sorhely.
- A **levelek kétirányú láncolt listát** alkotnak, így a tartománykeresés a leveleken végighaladva folytatható.
- **Index alapú keresés:**
  1. a gyökértől a levélig olvas,
  2. kiolvassa a ROWID-t,
  3. ha további oszlopok kellenek, a ROWID alapján közvetlenül megkeresi a táblablokkot. Gyorsítótárból ez lemezolvasás nélkül is sikerülhet. Láncolt sornál több blokk is kellhet.
- **IOT** (*index-organized table*): maga a tábla tárolódik az elsődleges kulcs B-fájában. Ilyenkor nincs külön ROWID-ugrás.

**Egyéb indextípusok (Oracle):**

| Index | Mire jó? |
|---|---|
| **Egyedi** (UNIQUE) | egyediség kikényszerítése, pontos keresés |
| **Összetett** (több oszlopos, legfeljebb 32 oszlop) | több oszlopra szűrő vagy rendező lekérdezések |
| **Függvényalapú** | kifejezésre szűrünk, például `CREATE INDEX … ON vevo (UPPER(nev))` |
| **Bitmap** | Kis kardinalitású oszlopokra (állapot, nem), adattárházban. Sok párhuzamos írásnál (OLTP) kerülendő, mert egy módosítás sok sort zárol. |
| **Fordított kulcsú** (*reverse key*) | Növekvő szekvenciakulcsnál a beszúrásokat szétteríti a levelek között. Tartománykeresésre nem jó. |

**Index-hozzáférési módok** a végrehajtási tervben:

- **INDEX UNIQUE SCAN:** egy érték egyedi indexen,
- **INDEX RANGE SCAN:** tartomány vagy nem egyedi érték,
- **INDEX FULL SCAN:** a teljes index logikai, rendezett sorrendben,
- **INDEX FAST FULL SCAN:** a teljes index fizikai sorrendben, több blokkos olvasással. Gyors, de az eredmény nem rendezett.

**Mikor érdemes indexet létrehozni?** Ha gyakran kérjük le egy vevő rendeléseit időrendben, a (vevőID, dátum) összetett index megfelelő lehet. Először a vevő szerinti tartományt találjuk meg, azon belül már dátum szerinti a sorrend. A kizárólag dátum szerinti kereséshez más oszlopsorrend lehet célszerű. A lekérdezéstervező a szelektivitás és a költség alapján akár teljes táblabejárást is választhat. Minden index tárhelyet igényel, és a beszúrás, törlés vagy indexelt érték módosítása közben az adatbázis-kezelőnek fenn kell tartania. A hasznát a releváns lekérdezések végrehajtási tervével és mérésével ellenőrizzük.

**Mikor maradhat el a várt gyorsulás?**

- **A lekérdezés nem a vezető oszlopra szűr.** A (vevőID, dátum) index egy csak dátumra szűrő lekérdezésnél nem ad egyetlen szűk kulcstartományt. Az optimalizáló választhat például *skip scan* műveletet vagy teljes bejárást.
- **Függvény vagy konverzió van az oszlopon.** A `WHERE UPPER(nev) = 'KISS'` mellett egy sima `nev` index általában nem ad közvetlen kulcskeresést. Erre az `UPPER(nev)` kifejezésen létrehozott index lehet alkalmas.
- **A LIKE minta jokerrel kezdődik**, például `'%alma'`.
- **Kicsi a szelektivitás.** Ha a sorok nagy részét úgyis vissza kell adni, a teljes bejárás olcsóbb lehet.
- **A keresett érték NULL.** Oracle-ben egy hagyományos egyoszlopos B-fa index a csupa-NULL kulcsokat nem tárolja, ezért az `IS NULL` feltételt nem gyorsítja.
- **Írásigényes táblánál** egy új index többletköltsége különösen beszúrásnál, törlésnél és az indexelt értékek módosításánál jelentkezik.

**Oszlopsorrend.** A `WHERE vevo_id = 7 AND datum >= DATE '2026-01-01'` feltételhez a `(vevo_id, datum)` indexben a 7-es vevő keresett időszaka egybefüggő tartomány. Fordított sorrendben az időszakon belül más vevők sorai is közéjük esnek. Ha gyakran csak dátumra keresünk, az már más igény. Az oszlopok különböző értékeinek száma önmagában nem dönt. Garantált eredménysorrendhez `ORDER BY` kell.

## 6. Gyakori tévedések

Ezek az örökölt jegyzetekben és az előadásanyagban is előfordulnak, többségük a `SPECALK_1.pdf` 2., 6. és 7. oldalán.

- **„Az indexelés denormalizálás.”** Nem az: a **denormalizálás** a *logikai* sémába bevitt redundancia. Az index *fizikai* hozzáférési út, a séma és a lekérdezések eredménye nem változik tőle. Igaz viszont, hogy mindkettő az olvasást gyorsítja az írás rovására.
- **A „B\* fa” feliratú dia** (4. előadás, 24. oldal) 50-es gyökerű bináris keresőfát mutat. Az 54-nek csak jobb gyereke van, a levelek különböző mélységűek. A kulcsok sorrendje jó, de a B-fa azonos levélmélységét ezen az ábrán nem lehet szemléltetni. Ugyanezeket a kulcsokat az 5.1. pontban 2–3 fába szúrjuk be.
- **„B-fa: az adatok a fa külső csúcsaiban, a levelekben helyezkednek el.”** Ez a **B+ fára** (és az Oracle-indexre) igaz. A klasszikus B-fában a belső csomópontok kulcsaihoz is tartozik adat.
- **„Módosításkor az egész fát újra kell építeni.”** A változás a gyökérig terjedhet, közben szintenként néhány csomópontot érint. Ez rögzített kapacitás mellett O(log n) munka.
- **„Minden idegen kulcs azonosítja a sort.”** Egy vevőnek több rendelése is lehet. A vevő azonosítója a rendelésben ismétlődhet akkor is, ha indexet készítünk rá.
- **„Az Oracle minden idegen kulcsot automatikusan indexel.”** Az idegen kulcs létrehozása ezt nem garantálja. A tételsorok elsődleges kulcsának indexe már a rendelésazonosítóval kezdődik, ezért a példában csak a termék szerinti kereséshez kellett új index a tételsorokra.
- **„BCNF: minden függőség csak jelölt kulcsból indul ki.”** Pontosabban: minden **nem triviális** függőség bal oldala **szuperkulcs**. A triviális függések (például RT → R) mindig megengedettek.
- **„4NF: minden nem triviális többértékű függőség egyben FD is, A → B és A → C.”** A helyes megfogalmazás: minden nem triviális X ↠ Y többértékű függésben **X szuperkulcs**.
- **„A 3NF-et célszerű BCNF-fel helyettesíteni.”** Nem mindig lehet: a BCNF-be bontás elveszítheti a **függőségmegőrzést**. Lásd a hallgató–tárgy–oktató példát. A 3NF-be bontás mindig elvégezhető veszteségmentesen és függőségmegőrzően.
- **„A UNIQUE megszorítás nem enged ismétlődést, tehát NULL-ból is csak egy lehet.”** Oracle-ben több csupa-NULL sor is felvehető. Ezért kell alternatív kulcsnál UNIQUE **és** NOT NULL.

## Rövid szóbeli próba

1. Rajzold fel a Vevő → Rendelés → RendeltTétel és a Termék → RendeltTétel 1:N kapcsolatokat. Mutasd meg az idegen kulcsokat.
2. Mondd ki a funkcionális függőség definícióját és a három Armstrong-axiómát. Vezesd le a rendelésID → vevőNév függést.
3. Indokold a tétel összetett kulcsának minimalitását. Mutasd meg, melyik függés miatt választottad külön a Termék táblát a 2NF, és a Vevő táblát a 3NF elérésénél.
4. Magyarázd el, hogy ugyanaz a vevőID miért lehet egyszerre idegen kulcs és indexelt oszlop, miközben sok rendelésben megismétlődik.
5. Rajzolj egy kétszintű B-fát, keresd meg benne az 52-t, majd mondd el, mi történhet egy megtelt levélbe történő beszúráskor.
6. Sorold fel a relációs modell fő jellemzőit és három komponensét! Melyik relációs algebrai műveletnek mi felel meg az SQL-ben?
7. Számítsd ki az {R, T}⁺ lezártat a példa függőségeiből, és mutasd meg, hogy {R} és {T} külön nem kulcs!
8. Mondj példát olyan relációra, amely 3NF-ben van, de nem BCNF-ben! Mit veszítünk a BCNF-be bontással?
9. Építsd fel a 17, 14, 19, 23, 67, 76, 54 sorozatból a legfeljebb 2 kulcsos B-fát! Hol nő a fa magassága?
10. Miben különbözik a B-fa, a B+ fa és a B\*-fa? Mit tárol az Oracle-index levele?
11. Milyen indexet hoz létre magától az Oracle, és melyiket nem? Miért érdemes az idegen kulcsot indexelni?
12. Mondj három esetet, amikor egy létező index nem gyorsít egy lekérdezést!

## Források

- [Hivatalos tételsor](../../README.md#specalk) – `spec-alk-2022-hu-221024020330.pdf`, SPECALK-2022-1. Összevetéshez `SPECALK_1.pdf`, 1–7. o.
- `Adatbazisok1_Ea02_LA (1).pdf` – 3–11. o. (relációs modell), 12–36. o. (az ER-modell leképezése relációkra).
- `Adatbazisok1_Ea03_LA.pdf` – 15–37. o. (funkcionális függőségek és normálformák).
- `Adatbazisok1_Ea04_LA.pdf` – 3–14. o. (dekompozíció és normalizálási példa).
- `Adatbazisok1_Ea10_LA.pdf` – 63–73. o. (indexek és B-fák).
- `04_oracle_adatbazis_4_ora_v2.pdf` – 21–31. o. (indexek és a 24. oldal kulcssorozata).
- [PostgreSQL – megszorítások](https://www.postgresql.org/docs/current/ddl-constraints.html), [Összetett indexek](https://www.postgresql.org/docs/current/indexes-multicolumn.html), [Oracle – B-tree és ROWID](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/indexes-and-index-organized-tables.html), [Oracle – kulcsok és NULL](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/constraint.html).
- [Oracle 19c – indexek és kulcsmegszorítások](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/data-integrity.html), [ALTER TABLE – KEEP INDEX](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-TABLE.html).
