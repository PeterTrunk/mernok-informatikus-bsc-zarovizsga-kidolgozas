# SPECALK-2022-2 – Tranzakciókezelés és SQL

## A hivatalos tétel kérdései

1. Mi a tranzakció és mi a jelentősége? Mit jelentenek az ACID-elvek? Hogyan kezdünk és zárunk le tranzakciót? Milyen problémákat okozhat a konkurens végrehajtás, milyen zárak és izolációs szintek használhatók?
2. Milyen nyelv az SQL? Mire szolgálnak a DDL- és DML-utasítások, és mit jelent a különbségük a tranzakciókezelés szempontjából?
3. Milyen adattípusokat használhatunk? Mire való a tárolt eljárás, a felhasználói függvény és a trigger?

## 1. Tranzakció és ACID

A **tranzakció** egy vagy több adatbázis-műveletből álló logikai végrehajtási egység. A műveletek összetartozását az üzleti feladat határozza meg. Ha 1000 Ft-ot vezetünk át A számláról B-re, a terhelés és a jóváírás együtt alkot egy átutalást. Ha a terhelés után hiba történik, a félbemaradt utalás hatását vissza kell vonni.

| Elv | Jelentés | Mit követel meg az átutalásnál? |
|---|---|---|
| **A – Atomicity, atomiság** | A tranzakció adatbázisbeli módosításai együtt jutnak érvényre vagy együtt vonódnak vissza. | Egy sikertelen jóváírás után a terhelés sem válhat véglegessé. |
| **C – Consistency, konzisztencia** | Helyes tranzakció az érvényes állapotból a meghatározott szabályoknak megfelelő állapotba vezet. A megszorítások és az alkalmazás logikája együtt biztosítják ezt. | Díjmentes belső utalásnál a két egyenleg összege változatlan. Az összegmegmaradást a művelet megírásakor is biztosítani kell. |
| **I – Isolation, elkülönítés** | Meghatározza, mit érzékelhetnek az egyidejű tranzakciók egymás műveleteiből. A legerősebb tárgyalt szinten a sikeres eredmény megfelel valamely soros sorrendnek. | Két egyidejű terhelés ne költhesse el ugyanazt a fedezetet. Az ellenőrzést és a módosítást ennek megfelelően kell megtervezni. |
| **D – Durability, tartósság** | A sikeresen véglegesített változásokat a rendszer a vállalt tartóssági feltételek mellett hiba utáni helyreállításkor is megőrzi. | Újraindítás után a jóváhagyott átutalás eredménye megmarad. Ebben a tranzakciós napló segít. |

### A tranzakció határai

A **BEGIN** vagy **START TRANSACTION** explicit tranzakciót indít például PostgreSQL-ben. SQL Serverben a tipikus alak BEGIN TRANSACTION. A **COMMIT** véglegesít, a **ROLLBACK** visszavonja a még le nem zárt módosításokat. A **SAVEPOINT** köztes mentési pontot jelöl, amelyig a ROLLBACK TO SAVEPOINT paranccsal visszaléphetünk. A tranzakció ilyenkor továbbra is nyitott. Automatikus véglegesítésnél az önálló utasítások külön tranzakcióként futhatnak, ezért egy összetartozó műveletsort célszerű egyértelműen körülhatárolni.

**Oracle-sajátosság.** Az első tranzakciót indító SQL-művelettel a tranzakció implicit elkezdődhet. A PL/SQL-ben látható BEGIN egy programblokk végrehajtható részének kezdete. A blokk END utasítása önmagában nem véglegesíti a változásokat.

## 2. Konkurens működés, zárolás és izoláció

**Konkurens végrehajtáskor** több tranzakció időben átfedve dolgozik. Amíg az egyik művelet várakozik, a másik hasznos munkát végezhet. Ha ugyanazokat az adatokat használják, a műveletek sorrendje befolyásolhatja a látott értékeket.

| Jelenség | Két munkamenetben mi történik? |
|---|---|
| Piszkos olvasás (dirty read) | T1 átír 10 000 Ft-ot 9000-re. T2 már látja a 9000-et, majd T1 visszagörget. T2 egy végül elvetett értékkel számolt. |
| Nem ismételhető olvasás | T2 kétszer olvassa ugyanazt a sort. Közben T1 véglegesít egy módosítást, így T2 előbb 10 000-et, majd 9000-et kap. |
| Fantomolvasás | T2 kétszer lekéri az összes nyitott rendelést. Közben T1 beszúr és véglegesít egy megfelelőt. A második listában új sor jelenik meg. |
| Elveszett módosítás | Mindketten 10 000-et olvasnak. T1 1000-et, T2 2000-et vonna le. Ha a régi értékből számított 9000-et és 8000-et írják vissza egymás után, a helyes 7000 helyett 8000 maradhat. |

**Mitől különbözik az utolsó két olvasási probléma?** Nem ismételhető olvasásnál egy már azonosított sor értéke változik. Fantomnál az adott feltételnek megfelelő sorok köre változik. Az elveszett módosítás már írási probléma.

### Zárak és verziók

**Megosztott zár (S)** mellett a klasszikus zárolási modellben több tranzakció olvashatja ugyanazt az erőforrást. **Kizárólagos zár (X)** módosításhoz kell. Azonos erőforráson S és S kompatibilis, az S–X és X–X páros ütközik. Egyes rendszerek **frissítési zárat (U)** is használnak az olvasás után módosítandó sor lefoglalására. A szándékzárak egy magasabb szinten jelzik, hogy a tranzakció alatta finomabb zárakat használ.

Zárolhatunk egy sort, lapot vagy teljes táblát. A finomabb zár több párhuzamos munkát enged, több adminisztrációval járhat. A tartományzár egy feltétel szerinti kulcstartományt is védhet az új beszúrásoktól. A meglévő sorok zárolása önmagában nem mindig védi a még hiányzó sorok helyét.

**Többverziós konkurenciakezelésnél (MVCC)** egy olvasó korábbi, számára látható sorváltozatot kaphat, miközben egy író már dolgozik az új változaton. PostgreSQL-ben ezért egy szokásos SELECT gyakran várakozás nélkül olvassa a korábban véglegesített adatot. A SELECT ... FOR UPDATE kifejezetten lefoglalja a kiválasztott sorokat a későbbi módosításhoz.

**Holtpont** keletkezhet, ha T1 már zárolta A-t és B-re vár, T2 pedig B-t tartja és A-ra vár. A körkörös várakozást az adatbázis-kezelő az egyik tranzakció megszakításával oldhatja fel. Ha minden átutalás növekvő számlaazonosító szerint foglalja le a két sort, ez a konkrét kör elkerülhető.

### A négy izolációs szint

A táblázat a klasszikus SQL-szintek minimális garanciáit adja. A „lehetséges” azt jelenti, hogy az adott szint megengedi a jelenséget. Egy konkrét adatbázis-kezelő erősebb garanciát is adhat.

| Izoláció | Piszkos olvasás | Nem ismételhető olvasás | Fantomolvasás |
|---|---|---|---|
| READ UNCOMMITTED | lehetséges | lehetséges | lehetséges |
| READ COMMITTED | kizárt | lehetséges | lehetséges |
| REPEATABLE READ | kizárt | kizárt | lehetséges |
| SERIALIZABLE | kizárt | kizárt | kizárt |

**SERIALIZABLE** esetén a sikeresen véglegesített tranzakciók együttes hatása megfelel valamely egymás utáni végrehajtásnak. Ennek biztosításához a rendszer megszakíthat egy ütköző tranzakciót, amelyet az alkalmazás újrapróbálhat. PostgreSQL-ben a READ UNCOMMITTED úgy viselkedik, mint a READ COMMITTED, a REPEATABLE READ pedig a fantomolvasást is kizárja. Ettől még összetettebb, soros végrehajtással össze nem egyeztethető eredmények előfordulhatnak.

### Két munkamenetes vizsgapélda

A számlán kezdetben 10 000 Ft van. T2 READ COMMITTED szinten dolgozik. A példa PostgreSQL normál, zárolást külön nem kérő olvasására vonatkozik.

| Idő | T1 | T2 |
|---|---|---|
| 1 | Megkezdi az átutalást és levon 1000 Ft-ot A-ról. | |
| 2 | Még nyitott a tranzakció. | Lekéri A egyenlegét. A korábbi 10 000 Ft-ot látja. |
| 3 | Jóváírja az összeget B-n és véglegesít. | |
| 4 | | Ugyanabban a tranzakcióban újra lekérdezi A-t. Most 9000 Ft-ot lát. |

T2 az első olvasáskor véglegesített értéket kapott, így elkerülte a piszkos olvasást. A két lekérdezés eltérő eredménye megmutatja a nem ismételhető olvasást. PostgreSQL REPEATABLE READ mellett, ha T2 első olvasása a fenti időpontban volt, a második is 10 000 Ft-ot adna.

## 3. Az SQL nyelv és utasításcsoportjai

Az **SQL (Structured Query Language)** relációs adatbázisok kezelésére használt, alapvetően deklaratív, halmazorientált nyelv. Megadjuk, milyen sorokra és milyen eredményre van szükségünk. A konkrét hozzáférési útvonalat, például egy index használatát a lekérdezéstervező választja ki.

| Csoport | Feladat | Utasítások |
|---|---|---|
| DDL – adatdefiníció | A séma objektumainak meghatározása és módosítása. | CREATE létrehoz, ALTER megváltoztat, DROP megszüntet egy objektumot. |
| DML – adatmanipuláció | A táblákban tárolt sorok kezelése. | INSERT beszúr, UPDATE módosít, DELETE töröl. A MERGE feltétel szerint többféle módosítást végezhet. |
| DQL – lekérdezés | Adatok lekérése. Egyes felosztások a DML-hez sorolják. | SELECT |
| DCL – jogosultságkezelés | Hozzáférések kezelése. | GRANT, REVOKE |
| TCL – tranzakciókezelés | Összetartozó műveletek lezárása vagy visszavonása. | COMMIT, ROLLBACK, SAVEPOINT |

### Összefüggő SQL-példa

A következő egyszerűsített PostgreSQL-példában a számlák azonosítója egyedi. Az egyenlegre megadott megszorítás negatív értéket nem enged. A két számlát előre létrehozzuk.

```sql
CREATE TABLE szamla (
    id INTEGER PRIMARY KEY,
    egyenleg NUMERIC(14, 2) NOT NULL CHECK (egyenleg >= 0)
);

INSERT INTO szamla (id, egyenleg)
VALUES (1, 10000), (2, 5000);

BEGIN;
SELECT id, egyenleg FROM szamla
WHERE id IN (1, 2) ORDER BY id FOR UPDATE;

UPDATE szamla SET egyenleg = egyenleg - 1000 WHERE id = 1;
UPDATE szamla SET egyenleg = egyenleg + 1000 WHERE id = 2;
COMMIT;
```

Az első utasítás a szerkezetet hozza létre, a második sorokat vesz fel. A tranzakció a két sort azonosító szerint zárolja. A végeredmény 9000 és 6000 Ft, az összeg továbbra is 15 000 Ft. Ha a második UPDATE után COMMIT helyett ROLLBACK következne, a két eredeti egyenleg maradna. Valódi átutalásnál az alkalmazásnak a jóváhagyás előtt ellenőriznie kell, hogy mindkét különböző számla megvan, az összeg pozitív, és mindkét módosítás pontosan egy sort érintett. A nulla érintett sor is lehet szabályos SQL-végrehajtás.

**Lekérdezés a SPECALK 1 rendelési példájához.** Tegyük fel, hogy a rendeles táblában rendelésenként egy sor szerepel. Azokat a vevőket keressük, akik legalább három lezárt rendelést adtak le.

```sql
SELECT vevo_id, COUNT(*) AS darab
FROM rendeles
WHERE allapot = 'lezart'
GROUP BY vevo_id
HAVING COUNT(*) >= 3
ORDER BY darab DESC;
```

A WHERE egyes sorokat szűr a csoportosítás előtt. A GROUP BY vevőnként képez csoportot. A COUNT megszámolja a sorokat, a HAVING a kész csoportokat szűri, az ORDER BY pedig az eredményt rendezi.

### Visszagörgethető-e a DDL?

Az utasítás feladatát a DDL vagy DML besorolás jelzi. A visszagörgetés szabályát a konkrét adatbázis-kezelő és az adott utasítás együtt határozza meg.

- **PostgreSQL-ben** egy explicit tranzakción belüli szokásos CREATE TABLE és az azt követő INSERT is visszavonható. A BEGIN → CREATE TABLE proba → INSERT → ROLLBACK sorozat után a frissen létrehozott tábla is eltűnik.
- **Oracle-ben** a rendszer a szintaktikailag érvényes DDL előtt implicit COMMIT-ot hajt végre, majd sikeres DDL után is véglegesít. Ha egy meglévő táblába beszúrunk, aztán sikeres CREATE TABLE következik, a későbbi ROLLBACK már a korábbi beszúrást sem vonja vissza. Egy önálló, még le nem zárt INSERT viszont visszavonható.

**Vizsgán különítsd el a törléseket.** A DELETE a kiválasztott sorokat törli, WHERE nélkül az összeset. A TRUNCATE egy egész tábla tartalmát üríti, tranzakciós viselkedése rendszerfüggő. A DROP TABLE magát a táblát is megszünteti.

## 4. Adattípusok

| Típuscsalád | Példák és döntési szempont |
|---|---|
| Egész és pontos tizedes | INTEGER, BIGINT, DECIMAL vagy NUMERIC. A NUMERIC(14,2) összesen 14 számjegyet enged, ebből kettőt a tizedesjel után. Pénzösszeghez előnyös a pontos ábrázolás. |
| Közelítő szám | REAL, DOUBLE PRECISION. Mérésekhez használható, kerekítési eltérés előfordulhat. |
| Karakteres | CHAR fix hosszúsághoz, VARCHAR változó hosszhoz, TEXT vagy CLOB hosszú szöveghez. A CLOB karakteres nagy objektum. |
| Bináris | BINARY, VARBINARY, BLOB vagy PostgreSQL-ben BYTEA. Kép vagy dokumentum bájtjaihoz. |
| Időbeli | DATE, TIME, TIMESTAMP, INTERVAL. Az időpont és az időtartam eltérő fogalmak. A pontos típuskínálat rendszerfüggő. |
| Logikai és speciális | BOOLEAN, illetve rendszerfüggően UUID, JSON, XML. A NULL hiányzó vagy ismeretlen értéket jelöl. Vizsgálatához IS NULL használható. |

## 5. Tárolt eljárás, felhasználói függvény és trigger

Az adatbázis-kezelők eljárási nyelvi kiegészítései változókat, elágazást, ciklust és hibakezelést is biztosíthatnak. Oracle esetén PL/SQL, SQL Server esetén T-SQL, PostgreSQL esetén például PL/pgSQL használható. A három programozási eszközt a meghívás módja és a kívánt eredmény alapján lehet megkülönböztetni.

| Eszköz | Hogyan indul? | Mire használjuk? |
|---|---|---|
| Tárolt eljárás (stored procedure) | A hívó kifejezetten végrehajtja. PostgreSQL-ben például CALL atutalas(1, 2, 1000). | Többlépéses feladat egységes végrehajtására. Az eljárás ellenőrizheti a számlákat, zárolhat, és elvégezheti a két módosítást. A tranzakcióhatárokat a konkrét megvalósításban kell meghatározni. |
| Felhasználói függvény (UDF) | Névvel és argumentumokkal hívjuk meg, például egy SELECT kifejezésében. | Visszaad egy eredményt, például kiszámítja az átutalási díjat. Egyes rendszerek táblát visszaadó függvényt is támogatnak. |
| Trigger | Adott esemény hatására az adatbázis-kezelő automatikusan indítja. | Például egy egyenlegmódosítás után naplózza az érintett számla azonosítóját, a régi és az új egyenleget. |

**Paraméterek.** Az IN bemenet, az OUT eredményt ad vissza a hívónak, az IN OUT kezdeti értéket vesz át és módosított értéket adhat vissza. A pontos szintaxis nyelvfüggő. Egy függvény kiszámított értéke a RETURN utasítással is megadható.

**Triggeridőzítés.** A BEFORE a művelet előtt, az AFTER utána fut. Az INSTEAD OF az eredeti művelet helyett végezhet feladatot, például nézet módosításakor. Soronkénti triggernél az OLD a korábbi, a NEW az új sorállapot. INSERT esetén az új, DELETE esetén a régi, UPDATE esetén mindkettő értelmezhető. Egy 100 sort módosító UPDATE soronkénti triggere 100-szor, az utasításszintű egyszer fut. Az AFTER időpont az eseményhez viszonyít, így a normál, azonos tranzakcióban végzett naplózás is visszagördülhet.

**Melyiket választanád?** A díj kiszámítása függvény, a teljes átutalás elindítása eljárás, a minden írási útvonalon elvárt automatikus naplózás trigger lehet. Egy egyszerű feltételhez, például az egyenleg alsó korlátjához a CHECK közvetlenül kifejezi a szabályt.

## Szóbeli feleletvázlat és ellenőrző kérdések

Indíts az átutalással, és rendelj mind a négy ACID-elvhez egy konkrét követelményt. Mutasd be ugyanazt két munkamenettel, majd magyarázd el az izolációt és a zárakat. A számlatábla létrehozásával térj át a DDL-re, az egyenleg módosításával a DML-re. Zárásként indokold az adattípusokat, majd mondd el, hová tennéd a díjszámítást, az átutalást és a naplózást.

1. **Miért lehet hibás egy sikeresen végrehajtott UPDATE?** Ha nulla sort érintett, a célzott jóváírás elmaradhatott.
2. **Miért láthat két különböző egyenleget egy READ COMMITTED tranzakció?** A két olvasás között más véglegesíthetett egy módosítást.
3. **Miért kell a zárolási sorrendre ügyelni?** Ellentétes sorrendben két átutalás egymás erőforrására várhat.
4. **Miért kell adatbázis-kezelőt megnevezni a CREATE TABLE visszavonásakor?** A PostgreSQL és az Oracle más tranzakciós szabályt alkalmaz.
5. **Hogyan különbözteted meg a CLOB-ot és a BLOB-ot?** Az első karaktereket, a második bináris adatot tárol.
6. **Mit jelent, ha az AFTER trigger lefutott?** A kiváltó művelet megtörtént, de a véglegesítés még hátralehet.

## Források és célzott visszaolvasás

- [Hivatalos tételsor](../../README.md#specalk) · Kapott SPECALK 2 PDF (helyi forrás). Az 1–4. oldal a tranzakciókat, az 5–6. oldal az SQL-t, a 7–9. oldal a tárolt programokat tárgyalja.
- A saját Adatbázisok 1 előadásaid. 8. előadás – SQL (helyi forrás) · 9. előadás – tárolt programok (helyi forrás) · 10. előadás – tranzakciókezelés (helyi forrás)
- Az adatbázis-kezelők eltérő szabályai. [Oracle – implicit COMMIT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/COMMIT.html) · [PostgreSQL – izolációs szintek](https://www.postgresql.org/docs/current/transaction-iso.html) · [PostgreSQL – ROLLBACK](https://www.postgresql.org/docs/current/sql-rollback.html)
