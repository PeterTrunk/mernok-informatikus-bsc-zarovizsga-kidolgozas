# SPECALK-2022-2 – Tranzakciókezelés és SQL

> Ismertesse a relációs adatbáziskezelés módszereit tranzakciókezeléssel és a SQL utasításokkal!
> - Mi a tranzakció, mi a jelentősége? Mik az ACID elvek? Milyen utasításokkal jelezhetjük a tranzakció kezdetét és végét? Mi a konkurens működés lényege, milyen zárakat (lock) alkalmazhatunk a konkurens végrehajtásból fakadó problémák kiküszöbölésére? Milyen izolációs szinteket definiálhatunk?
> - Mutassa be az SQL nyelvet! Ismertesse a DDL és DML utasításokat!. A felsoroltaknak mi a lényege, milyen műveletet végzünk velük? Ismertesse a DDL és DML közti különbséget tranzakciókezelés szempontjából.
> - Milyen adattípusok használatát támogatják az adatbáziskezelő rendszerek és az SQL nyelv? SQL programozás: tárolt eljárások (Stored Procedures), felhasználói függvények (User Defined Functions), triggerek jelentősége, használata.

**A felelet váza:**

1. a tranzakció fogalma és jelentősége, az ACID egy átutalás példáján;
2. a tranzakció határai: COMMIT, ROLLBACK, SAVEPOINT, és az Oracle implicit tranzakciókezdése;
3. konkurens végrehajtás:
   - a négy anomália,
   - a sorbarendezhetőség,
   - zárak és MVCC,
   - holtpont;
4. izolációs szintek, általánosan és Oracle-ben: olvasási konzisztencia, READ COMMITTED, SERIALIZABLE, READ ONLY;
5. az SQL nyelv: DDL, DML, DQL, DCL, TCL, és a DDL implicit COMMIT-ja Oracle-ben;
6. adattípusok, általánosan és Oracle-ben;
7. PL/SQL:
   - blokk, tárolt eljárás és függvény (paraméterátadás),
   - trigger (szekvencia, naplózás, mutáló tábla),
   - autonóm tranzakció, csomag.

A példák többsége a SPECALK-hoz tartozó **Adatbázisok 2 (Oracle)** tárgyat követi. Ahol a viselkedés rendszerfüggő, PostgreSQL-es összevetés is szerepel.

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
| **D – Durability, tartósság** | A sikeresen véglegesített változásokat a rendszer a vállalt tartóssági feltételek mellett hiba utáni helyreállításkor is megőrzi. | Újraindítás után a jóváhagyott átutalás eredménye megmarad. Ebben a tranzakciós napló segít. Oracle-ben a redo log alapján a véglegesített tranzakciók újrajátszhatók. A napló kapacitása véges, ezért rendszeres adatbázismentés is kell. |

### A tranzakció határai

A **BEGIN** vagy **START TRANSACTION** explicit tranzakciót indít például PostgreSQL-ben. SQL Serverben a tipikus alak BEGIN TRANSACTION. A **COMMIT** véglegesít, a **ROLLBACK** visszavonja a még le nem zárt módosításokat. A **SAVEPOINT** köztes mentési pontot jelöl, amelyig a ROLLBACK TO SAVEPOINT paranccsal visszaléphetünk. A tranzakció ilyenkor továbbra is nyitott. Automatikus véglegesítésnél az önálló utasítások külön tranzakcióként futhatnak, ezért egy összetartozó műveletsort célszerű egyértelműen körülhatárolni.

**Oracle-sajátosság.** Az első tranzakciót indító SQL-művelettel a tranzakció implicit elkezdődhet. A PL/SQL-ben látható BEGIN egy programblokk végrehajtható részének kezdete. A blokk END utasítása önmagában nem véglegesíti a változásokat.

### Ütemezés (history) és sorbarendezhetőség

Az Adatbázisok 2 előadás a tranzakciókat **műveletsorozatként** írja le:

- egy objektum olvasása r(x), írása w(x),
- lezárása c (*commit*), visszagörgetése a (*abort*).

Több egyszerre futó tranzakció összefésült műveletsora a **history** (ütemezés).

- Két művelet **konfliktusban** áll, ha különböző tranzakcióhoz tartoznak, ugyanarra az objektumra vonatkoznak, és **legalább az egyik írás**.
- Egy ütemezés **konfliktus-sorbarendezhető**, ha a konfliktusban álló műveletek sorrendje megegyezik valamely soros (egymás utáni) végrehajtáséval.
- Ezt a **megelőzési gráf** (*precedence graph*) mutatja meg:
  - Ti → Tj él van, ha Ti egy művelete egy vele konfliktusban álló Tj-művelet előtt áll,
  - **az ütemezés pontosan akkor konfliktus-sorbarendezhető, ha a gráf körmentes.** Ilyenkor a gráf topologikus sorrendje megad egy megfelelő soros végrehajtást.

Példa az elveszett módosításra. T1 és T2 egyaránt a korábban olvasott egyenlegből számolja ki az új összeget. A sorrend `r₁(A), r₂(A), w₁(A), w₂(A)`. Az alábbi ábrán az első élhez az is hozzájárul, hogy `w₁(A)` megelőzi `w₂(A)`-t.

```mermaid
flowchart LR
    T1(("T1")) -- "r1(A) a w2(A) előtt" --> T2(("T2"))
    T2 -- "r2(A) a w1(A) előtt" --> T1
```

*A kör miatt nincs a konfliktusok sorrendjét megőrző soros végrehajtás. A gráf ezt bizonyítja. A puszta végérték egyezéséből még nem következne a konfliktus-sorbarendezhetőség.*

- **Helyreállítható** (*recoverable*) ütemezés: egy tranzakció csak akkor véglegesíthet, ha minden olyan tranzakció már véglegesített, amelytől piszkos adatot olvasott. Különben egy később visszagörgetett adatra épülő, már véglegesített eredmény maradna. Ezt nevezi az előadás „AR history”-nak.
- Az előadás (`08_oracle_adatbazis_8_ora.pdf`, 14–15. o.) két külön kérdést vizsgál. Mikor férhetünk hozzá más tranzakció módosításához, és milyen sorrendben hajthatók végre a műveletek?
  - **Kaszkádmentes ütemezésben** (ACA, *avoiding cascading aborts*) más tranzakció módosítását csak annak véglegesítése után olvashatjuk. A saját írásunkat azonnal olvashatjuk.
  - **Szigorú ütemezésben** (ST, *strict*) ha T1 írt egy adatelemet, T2 azt sem olvasni, sem felülírni nem tudja T1 véglegesítéséig vagy visszagörgetéséig. Ha T2 olvasás nélkül felülírná T1 még le nem zárt módosítását, az önmagában az ACA-t nem sértené, az ST-t igen.
  - **Sorbarendezhetőség** (SR, *serializable*) esetén az eredmény egy soros végrehajtással ekvivalens. **Soros** (S, *serial*) ütemezésben a tranzakciók ténylegesen egymás után futnak. A sorbarendezhetőség önmagában nem zárja ki a piszkos olvasást.
- A **kétfázisú zárolás** (2PL) biztosítja a sorbarendezhetőséget:
  - egy növekvő fázisban a tranzakció csak zárakat szerez, egy csökkenő fázisban csak elenged,
  - a szigorú 2PL az írási zárakat a tranzakció végéig (`COMMIT` vagy `ROLLBACK`) tartja. Ettől még kialakulhat holtpont.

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

### Oracle: olvasási konzisztencia, izoláció és zárak

Az Oracle **többverziós** rendszer. A módosítás előtti értékeket az **undo** (visszagörgetési) szegmensek őrzik. Ebből két dolog következik:

- **Utasításszintű olvasási konzisztencia.** Oracle `READ COMMITTED` mellett a normál `SELECT` másoknak a lekérdezés kezdetéig véglegesített változásait és a saját tranzakció korábbi módosításait látja.
- **Mikor kell várni?** Egy sor írása rendszerint nem blokkolja a normál, konzisztens olvasást. Másik író vagy `SELECT … FOR UPDATE` viszont várhat ugyanarra a sorra. A `NOWAIT` ilyen zárütközéskor hibát kér várakozás helyett.

```mermaid
sequenceDiagram
    participant T1 as T1 (átutalás)
    participant DB as Oracle (adat + undo)
    participant T2 as T2 (lekérdezés)
    T1->>DB: UPDATE A: 10 000 → 9 000
    Note over DB: a régi érték (10 000)<br/>az undo-ba kerül
    T2->>DB: SELECT A
    DB-->>T2: 10 000 (az undo-ból)
    Note over T2: nem vár, nem lát<br/>piszkos adatot
    T1->>DB: COMMIT
    T2->>DB: SELECT A (új utasítás)
    DB-->>T2: 9 000
```

**Izolációs szintek Oracle-ben:**

| Szint | Mit lát a tranzakció? | Megjegyzés |
|---|---|---|
| **READ COMMITTED** (alapértelmezett) | Utasításonként új konzisztens kép, a saját módosításokkal együtt. | Két külön lekérdezés eredménye változhat. |
| **SERIALIZABLE** | Az egész **tranzakció** az indulásakor érvényes állapotot látja, plusz a saját módosításait. | Ha olyan sort próbál módosítani, amelyet a tranzakció kezdete után más véglegesített, **ORA-08177** hibát kap („can't serialize access”). Ilyenkor az alkalmazásnak újra kell próbálnia. |
| **READ ONLY** (külön tranzakciómód) | A tranzakció eleji konzisztens képet használja, adatmódosítás nélkül. | Például `SET TRANSACTION READ ONLY` jelentéskészítéshez. |

```sql
-- Két külön lehetőség. Az első a következő tranzakcióra szól, annak első utasításaként.
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
-- Alternatíva új munkamenetben, a későbbi tranzakciók alapértékeként:
-- ALTER SESSION SET ISOLATION_LEVEL = SERIALIZABLE;
```

- A READ UNCOMMITTED és a REPEATABLE READ szintet az Oracle **nem** kínálja.
- A szabvány szerinti soros hatást és egy konkrét rendszer izolációs szintjének nevét külön kell vizsgálni. **Írásferdülés** (*write skew*) pillanatkép-alapú végrehajtásnál akkor fordulhat elő, ha a közös szabályt külön sorok módosításával lehet megsérteni.
  - Két ügyeletesből legalább egynek bent kell maradnia. Mindkét tranzakció két bent lévőt olvas, majd mindegyik csak a saját sorát állítja távollevőre. Ha mindkét írás véglegesül, senki sem marad bent. Soros végrehajtásnál a második már csak egy ügyeletest látna.
  - A saját sor zárolása önmagában kevés. Lehetőség szerint adatbázis-megszorítással érvényesítsük a szabályt, vagy minden érintett művelet ugyanazon közös rekord módosításán keresztül ütközzön. Konfliktus után új tranzakcióban kell ismét ellenőrizni a feltételt.

**Zárak Oracle-ben:**

- **Sorzár** (TX): minden módosított sorra, a COMMIT-ig vagy a ROLLBACK-ig.
  - A sor zárolására vonatkozó információ a sor adatblokkjában is megjelenik. Egy tranzakció sok sorra tarthat fenn zárat.
  - Az Oracle **soha nem emeli** a sorzárakat táblazárrá (*no lock escalation*).
- **Táblazár** (TM). Az `INSERT`, `UPDATE` és `DELETE` a sorzárak mellett tipikusan RX táblazárat is kér. Ez megengedi más tranzakciók módosításait más sorokon, miközben az ütköző szerkezetváltoztatást korlátozza.
  - Kézzel: `LOCK TABLE <tábla> IN <mód> MODE [NOWAIT]`.
- **DDL-zár:** egy ALTER TABLE kizárólagos, egy CREATE PROCEDURE megosztott zárat kér a hivatkozott objektumokra, a DDL idejére.

| Mód | Jelentés (előadás) | RS | RX | S | SRX | X |
|---|---|:-:|:-:|:-:|:-:|:-:|
| **RS** – ROW SHARE | későbbi módosítási szándék, ne sajátítsa ki senki a táblát | ✓ | ✓ | ✓ | ✓ | ✗ |
| **RX** – ROW EXCLUSIVE | éppen néhány sort módosítok (például UPDATE) | ✓ | ✓ | ✗ | ✗ | ✗ |
| **S** – SHARE | a táblát most ne módosítsa senki, olvasni lehet | ✓ | ✗ | ✓ | ✗ | ✗ |
| **SRX** – SHARE ROW EXCLUSIVE | más ne módosítson, én igen | ✓ | ✗ | ✗ | ✗ | ✗ |
| **X** – EXCLUSIVE | csak én módosíthatok, más legfeljebb olvashat | ✗ | ✗ | ✗ | ✗ | ✗ |

*A táblázat jobb oldala azt mutatja, hogy a sorban álló módú zár mellett egy másik munkamenet megkaphatja-e az oszlopban álló módú zárat. A mátrix szimmetrikus.*

**Sorok előzetes lefoglalása:**

```sql
SELECT egyenleg FROM szamla WHERE id IN (1, 2) ORDER BY id
FOR UPDATE NOWAIT;          -- azonnal hibát ad, ha más már zárolta (ORA-00054)
-- FOR UPDATE WAIT 5        -- legfeljebb 5 másodpercig vár
-- FOR UPDATE SKIP LOCKED   -- a zárolt sorokat kihagyja (sorfeldolgozó munkákhoz)
```

**Holtpont Oracle-ben:**

- Az Oracle a holtpontot **automatikusan felismeri** a várakozási gráfban, és az egyik érintett munkamenetben **ORA-00060** hibát ad.
- **Csak az utasítást** görgeti vissza, a tranzakció többi része megmarad. A munkamenetnek magának kell döntenie a COMMIT-ról vagy a ROLLBACK-ről.
- Az előadás két általános feloldási módot említ:
  - **időkorlát** (*timeout*) esetén a várakozás hibával érhet véget. Ez önmagában nem bizonyít holtpontot, és a hiba hatóköre rendszerfüggő.
  - **várakozási gráf** (*wait-for graph*): Ti → Tj él, ha Ti Tj zárjára vár. A **kör** jelenti a holtpontot.

**Autonóm tranzakció** (`PRAGMA AUTONOMOUS_TRANSACTION`):

- Egy alprogram (eljárás, függvény, trigger) **saját, független tranzakcióban** fut. Nincsenek közös zárai a hívóval, és **saját magának** kell COMMIT-ot vagy ROLLBACK-et adnia.
- Tipikus használat a **hibanaplózás**: a naplóbejegyzés akkor is megmarad, ha a fő tranzakció végül visszagörget (lásd az 5. fejezet példáját).
- **Egymásba ágyazás.** A `SPECALK_2.pdf` 3. oldalán említett két eszköz Oracle-ben eltérő célt szolgál. A `SAVEPOINT` ugyanazon tranzakción belül jelöl pontot a részleges visszavonáshoz. Az **autonóm tranzakció** önállóan véglegesít. Ha például így mentünk el egy hibanapló-bejegyzést, az a fő tranzakció visszagörgetése után is megmarad.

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

### Az SQL-utasítások részletesebben (Oracle)

**A SELECT logikai kiértékelési sorrendje** (az előadás szerint) eltér a leírás sorrendjétől:

```mermaid
flowchart LR
    F["FROM / JOIN<br/>(táblák, összekapcsolás)"] --> W["WHERE<br/>(sorok szűrése)"] --> G["GROUP BY<br/>(csoportok)"] --> H["HAVING<br/>(csoportok szűrése)"] --> S["SELECT<br/>(kifejezések, aggregátumok)"] --> O["ORDER BY<br/>(rendezés)"]
```

Ezért nem lehet a WHERE-ben a SELECT-listában adott álnévre vagy aggregátumra hivatkozni, az ORDER BY-ban viszont lehet.

**JOIN-típusok:**

- **INNER:** csak az egyező párok,
- **LEFT, RIGHT, FULL OUTER:** a nem egyező sorok is megmaradnak, NULL-lal kiegészítve,
- **CROSS:** Descartes-szorzat.

**LEFT JOIN ellenpróba.** Ha minden vevőt látni szeretnénk a lezárt rendeléseivel, az `ON` feltételben szerepeljen az `r.allapot = 'lezart'`. A megfelelő rendelés nélküli vevő így is megmarad. Ugyanez a `WHERE`-ben kiszűri a NULL-lal kiegészített sorokat. Más feltétel, például a `WHERE r.id IS NULL`, éppen a pár nélküli vevőket választhatja ki, ha a rendelésazonosító kötelező.

| DML-utasítás | Példa |
|---|---|
| **INSERT** egy sor | `INSERT INTO szamla (id, egyenleg) VALUES (3, 0);` |
| **INSERT … SELECT** több sor egy lekérdezésből | `INSERT INTO szamla_archiv SELECT * FROM szamla WHERE egyenleg = 0;` |
| **UPDATE** | `UPDATE szamla SET egyenleg = egyenleg * 1.01 WHERE id = 2;` |
| **DELETE** | `DELETE FROM szamla WHERE id = 3;` |
| **MERGE** | Egyezéskor frissíthet, eltéréskor beszúrhat. Oracle-ben a `DELETE WHERE` csak a MERGE által frissített sorokat vizsgálja, már az új értékek alapján. |

```sql
MERGE INTO szamla s
USING (SELECT 2 AS id, 500 AS osszeg FROM dual) u
ON (s.id = u.id)
WHEN MATCHED THEN
    UPDATE SET s.egyenleg = s.egyenleg + u.osszeg
WHEN NOT MATCHED THEN
    INSERT (id, egyenleg) VALUES (u.id, u.osszeg);
```

**SELECT … INTO két jelentése:**

- Oracle **PL/SQL**-ben egy lekérdezés eredményét **változókba** tölti: `SELECT egyenleg INTO v_egyenleg FROM szamla WHERE id = 1;`
  - pontosan egy sort kell visszaadnia,
  - különben **NO_DATA_FOUND** vagy **TOO_MANY_ROWS** kivétel keletkezik.
- Új tábla lekérdezésből Oracle-ben `CREATE TABLE … AS SELECT …` (DDL), meglévő táblába `INSERT INTO … SELECT …`. A `SELECT … INTO új_tábla` SQL Server-szintaxis.

**DCL – jogosultságkezelés Oracle-ben** (DB2, 3. előadás):

```sql
GRANT CREATE SESSION, CREATE TABLE TO bela;                 -- rendszerjogosultság
GRANT CREATE VIEW TO kata WITH ADMIN OPTION;                -- rendszerjog továbbadhatóan
GRANT SELECT, UPDATE (egyenleg) ON szamla TO bela;          -- objektumjog, akár oszlopszinten
GRANT SELECT ON szamla TO kata WITH GRANT OPTION;           -- továbbadható
CREATE ROLE konyveles;                                      -- szerepkör = jogok csoportja
GRANT SELECT, INSERT ON szamla TO konyveles;
GRANT konyveles TO bela;
REVOKE UPDATE ON szamla FROM bela;
```

- A közvetlenül kapott jogot és a szerepkörön át kapott jogot külön kell vizsgálni. Egy jogosultság több úton is elérhető lehet.
- Egy **szerepkör** (*role*) csak akkor él a munkamenetben, ha alapértelmezett, vagy a felhasználó engedélyezi a `SET ROLE` paranccsal.
- A rendszerjogot a `WITH ADMIN OPTION`, az objektumjogot a `WITH GRANT OPTION` teszi továbbadhatóvá (`03_oracle_adatbazis_3_ora.pdf`, 10–11. o.).
- A `WITH GRANT OPTION` alapján továbbadott objektumjog visszavonása továbbgyűrűzhet. A más forrásból érvényesen kapott hozzáférés ettől megmaradhat. Egy DDL-jellegű rendszerjog (például CREATE TABLE) visszavonása viszont nem gyűrűzik tovább azokra, akiknek a kedvezményezett az ADMIN OPTION alapján továbbadta.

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

**Oracle-példa az implicit COMMIT-ra:**

```sql
INSERT INTO szamla (id, egyenleg) VALUES (3, 100);   -- nyitott tranzakció
CREATE TABLE proba (x NUMBER);                       -- DDL: előtte és utána implicit COMMIT
ROLLBACK;                                            -- nincs mit visszavonni:
                                                     -- a 3-as számla és a proba tábla is megmarad
```

- Oracle-ben a **TRUNCATE is DDL**, ezért implicit COMMIT-tal jár, és **nem görgethető vissza**. A DELETE viszont DML, visszagörgethető, és minden törölt sorhoz undo- és redo-bejegyzést ír.
- Egy ütköző, nyitott DML-tranzakció miatt a szerkezetmódosítás várakozhat vagy hibát adhat. A DDL előtti implicit véglegesítés miatt a korábbi adatváltozás akkor is megmaradhat, ha maga a DDL meghiúsul.
- A PL/SQL statikus SQL-utasításai közé a DDL nem tartozik. Ilyenkor dinamikus SQL használható, például `EXECUTE IMMEDIATE 'CREATE TABLE proba (x NUMBER)'`.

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

**Oracle-adattípusok** (DB2, 1. előadás):

| Típus | Megjegyzés |
|---|---|
| **NUMBER(p, s)** | A `p` a pontosság (legfeljebb 38 értékes számjegy), az `s` a skála. A `NUMBER(14,2)` két tizedesre kerekít, negatív skálával a tizedesjel bal oldalán is kerekíthetünk. |
| **CHAR(n)** | fix hossz, szóközzel kitöltve |
| **VARCHAR2(n)** | Változó hossz, alapból legfeljebb 4000 bájt, 12c-től beállítással 32 767. **Az üres sztring ('') Oracle-ben NULL!** |
| **CLOB / BLOB** | Nagy karakteres, illetve bináris objektum. Oracle 19c-ben legfeljebb (2³² − 1) × az adatbázis-blokk bájtban mért mérete, azaz blokkmérettől függően körülbelül 8–128 TiB. A régi, legfeljebb 2 GB-os LONG típus csak kompatibilitás miatt maradt, táblánként egy lehet belőle. |
| **DATE** | **Dátum és idő** másodperc pontossággal. A dátumhoz hozzáadott 1 egy napot jelent. |
| **TIMESTAMP [WITH TIME ZONE]**, **INTERVAL** | törtmásodperc, időzóna, időtartam |
| **BOOLEAN** | PL/SQL-ben régóta van, SQL-oszloptípusként csak az Oracle 23ai-tól. Korábban NUMBER(1) vagy CHAR(1) helyettesítette. |
| **ROWID** | Hagyományos, kupacszervezésű táblánál a sor fizikai helyét azonosítja. Tartós üzleti kulcsnak alkalmatlan. |
| PL/SQL-típusok | `%TYPE` (egy oszlop típusa), `%ROWTYPE` (egy sor szerkezete), rekord, kollekciók (asszociatív tömb, beágyazott tábla, VARRAY) |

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

### Oracle PL/SQL részletesen

**Miért kell a procedurális kiegészítés?** A szabványos SQL-ben nincs programlogika, ezért az üzleti logika az alkalmazásba kerülne. Az előadás szerint ez:

- biztonsági kérdéseket vet fel (közvetlen táblahozzáférés),
- összemossa a szerepeket (az alkalmazásfejlesztőnek az adatmodellt is ismernie kell),
- nagy tömegű feldolgozásnál (esti zárás, díjszámítás) lassú, mert minden sor átmegy a hálózaton.

A PL/SQL ezzel szemben:

- **szorosan az SQL-re épül:** azonosak az adattípusok, és az SQL a nyelv része,
- **az adatbázisban tárolt és ott fut**, közel az adatokhoz,
- **elválasztja** az üzleti logikát a klienstől,
- **platformfüggetlen.**

**Blokkszerkezet** (a blokkok egymásba ágyazhatók):

```sql
DECLARE                 -- opcionális: változók, típusok, kurzorok, alprogramok
    v_egyenleg szamla.egyenleg%TYPE;
BEGIN                   -- kötelező: végrehajtható utasítások
    SELECT egyenleg INTO v_egyenleg FROM szamla WHERE id = 1;
    DBMS_OUTPUT.PUT_LINE('Egyenleg: ' || v_egyenleg);
EXCEPTION               -- opcionális: kivételkezelés
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('Nincs ilyen számla');
END;
/
```

**Tárolt eljárás – az átutalás.** Oracle-ben az előző példával azonos szerkezetű `szamla` táblát feltételezünk, két tizedesjegyű egyenleggel. A két számlát mindig azonosító szerint növekvő sorrendben foglaljuk le. Így az egymással ellentétes irányú utalások is ugyanabban a sorrendben kérik ezt a két zárat.

```sql
CREATE OR REPLACE PROCEDURE atutalas (
    p_honnan IN  szamla.id%TYPE,
    p_hova   IN  szamla.id%TYPE,
    p_osszeg IN  NUMBER,
    p_uj_egyenleg OUT NUMBER
) IS
    v_egyenleg szamla.egyenleg%TYPE;
    v_masik szamla.egyenleg%TYPE;
BEGIN
    IF p_honnan IS NULL OR p_hova IS NULL OR p_honnan = p_hova
       OR p_osszeg IS NULL OR p_osszeg <= 0 OR p_osszeg <> ROUND(p_osszeg, 2) THEN
        RAISE_APPLICATION_ERROR(-20001, 'Érvénytelen átutalás');
    END IF;

    IF p_honnan < p_hova THEN
        SELECT egyenleg INTO v_egyenleg FROM szamla WHERE id = p_honnan FOR UPDATE;
        SELECT egyenleg INTO v_masik FROM szamla WHERE id = p_hova FOR UPDATE;
    ELSE
        SELECT egyenleg INTO v_masik FROM szamla WHERE id = p_hova FOR UPDATE;
        SELECT egyenleg INTO v_egyenleg FROM szamla WHERE id = p_honnan FOR UPDATE;
    END IF;

    IF v_egyenleg < p_osszeg THEN
        RAISE_APPLICATION_ERROR(-20002, 'Nincs elég fedezet');
    END IF;

    UPDATE szamla SET egyenleg = egyenleg - p_osszeg WHERE id = p_honnan;
    IF SQL%ROWCOUNT <> 1 THEN
        RAISE_APPLICATION_ERROR(-20005, 'Sikertelen terhelés');
    END IF;
    UPDATE szamla SET egyenleg = egyenleg + p_osszeg WHERE id = p_hova;
    IF SQL%ROWCOUNT <> 1 THEN
        RAISE_APPLICATION_ERROR(-20003, 'Sikertelen jóváírás');
    END IF;

    p_uj_egyenleg := v_egyenleg - p_osszeg;
    -- nincs COMMIT: a tranzakció határát a hívó dönti el
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        RAISE_APPLICATION_ERROR(-20004, 'Hiányzó forrás- vagy célszámla');
END atutalas;
/

-- Hívás névvel jelölt paraméterekkel, majd a hívó zárja a tranzakciót:
DECLARE v_uj NUMBER;
BEGIN
    atutalas(p_honnan => 1, p_hova => 2, p_osszeg => 1000, p_uj_egyenleg => v_uj);
    COMMIT;
EXCEPTION
    WHEN OTHERS THEN ROLLBACK; RAISE;
END;
/
```

**Mitől lesz atomi?** A példában a hívó külön tranzakciót szán az utalásra. A hívó `COMMIT`-ja zárja le a sikeres műveletet, a hibakezelője pedig visszagörget és továbbadja a kivételt. Az ellenőrző `SELECT INTO` már a módosítások előtt jelzi a hiányzó számlát.

- 10 000 és 5000 Ft kezdeti egyenlegből 1000 Ft utalás után 9000 és 6000 Ft lesz.
- A túl nagy összeg a fedezetvizsgálatnál, a hiányzó cél a zároló lekérdezésnél állítja meg az eljárást.
- Az azonos számla, a NULL, a nulla, a negatív vagy kettőnél több értékes tizedesjegyet tartalmazó összeg hibás bemenet. Egy elutasított kérés után mindkét egyenleg maradjon változatlan.

**Paraméterátadás:**

| Mód | Működés |
|---|---|
| **IN** (alapértelmezett) | Csak bemenő. Az alprogramon belül **konstans**, csak olvasható. Kifejezés is átadható. Az Oracle **hivatkozással** adja át, nem másolja. |
| **OUT** | Csak kimenő. Változót kell átadni. Alapesetben az érték **visszamásolódik** a hívóhoz, de csak **sikeres** befejezéskor. |
| **IN OUT** | Bemenő és kimenő. Bemásolódik, és sikeres befejezéskor kimásolódik. |
| **NOCOPY** jelzés | OUT és IN OUT esetén hivatkozás szerinti átadást kér, amit a fordító figyelmen kívül hagyhat. Gyorsabb nagy kollekcióknál, de hiba esetén a részleges módosítás a hívónál is látszhat. |

A **DEFAULT** csak IN paraméternek adható. Híváskor pozíció szerinti és **névvel jelölt** (`p_osszeg => 1000`) paraméterek is megadhatók.

**Felhasználói függvény** (SQL-ből is hívható):

```sql
CREATE OR REPLACE FUNCTION atutalasi_dij (p_osszeg IN NUMBER) RETURN NUMBER
    DETERMINISTIC
IS
BEGIN
    RETURN GREATEST(100, ROUND(p_osszeg * 0.003));   -- 0,3%, legalább 100 Ft
END atutalasi_dij;
/
SELECT id, egyenleg, atutalasi_dij(egyenleg) AS dij FROM szamla;
```

**Mikor hívható egy függvény SQL-ből?**

- csak `IN` irányú paraméterei vannak,
- SQL-típusokat használ,
- egy szokásos, nem autonóm függvény lekérdezésből hívva nem módosíthat adatot (`ORA-14551`), és nem véglegesítheti a hívó tranzakcióját.

**Trigger – szekvenciából kulcs és naplózás:**

```sql
CREATE TABLE szamla_naplo (
    naplo_id NUMBER PRIMARY KEY, szamla_id NUMBER NOT NULL,
    regi NUMBER(14,2), uj NUMBER(14,2), ki VARCHAR2(128), mikor TIMESTAMP WITH TIME ZONE
);
CREATE SEQUENCE szamla_naplo_seq START WITH 1 INCREMENT BY 1;

CREATE OR REPLACE TRIGGER szamla_aud_trg
AFTER UPDATE OF egyenleg ON szamla
FOR EACH ROW                                  -- sorszintű: minden érintett sorra lefut
WHEN (NEW.egyenleg <> OLD.egyenleg)           -- a WHEN-ben kettőspont nélkül
BEGIN
    INSERT INTO szamla_naplo (naplo_id, szamla_id, regi, uj, ki, mikor)
    VALUES (szamla_naplo_seq.NEXTVAL, :OLD.id, :OLD.egyenleg, :NEW.egyenleg,
            USER, SYSTIMESTAMP);              -- a törzsben :OLD és :NEW
END;
/
```

- **Szekvencia:** a 12c előtti Oracle-ben nem volt auto-increment oszlop, ezért szekvencia és egy BEFORE INSERT trigger (`:NEW.id := seq.NEXTVAL;`) adta a kulcsot. 12c-től van `GENERATED ALWAYS AS IDENTITY`, és DEFAULT-ként is megadható a `seq.NEXTVAL`.
- **:NEW értékét csak BEFORE sorszintű triggerben** lehet módosítani. INSERT-nél csak a NEW, DELETE-nél csak az OLD értelmes.
- Hagyományos táblán a **BEFORE** és **AFTER** az eseményhez viszonyított időzítést jelöli. Az **INSTEAD OF** DML-trigger például egy egyébként nem módosítható nézeten végzett művelet helyett futhat le.
- **Végrehajtási sorrend:**
  1. utasításszintű BEFORE,
  2. minden sorra: sorszintű BEFORE, a módosítás, sorszintű AFTER,
  3. utasításszintű AFTER.
  - Azonos időzítésnél csak kifejezetten biztosított sorrendre építsünk. Oracle 11g-től a `FOLLOWS` záradék írja elő, hogy egy trigger egy másik, azonos időzítésű trigger után fusson. A `PRECEDES` csak az ún. reverse crossedition triggerekre adható meg, ezért a `09_oracle_adatbazis_9_ora.pdf` 15. oldalának normál triggeren mutatott `PRECEDES`-példája így nem működik. Egymásra épülő műveleteknél célszerű egy helyen megadni a sorrendet.
- **Rendszer- és DDL-triggerek:** `AFTER LOGON ON DATABASE`, `BEFORE DROP ON SCHEMA`, szerverhiba, indulás és leállás.
- **Mutáló tábla (ORA-04091):** egy sorszintű trigger nem kérdezheti le és nem módosíthatja azt a táblát, amelynek a módosítása kiváltotta. A megoldás utasításszintű trigger vagy **összetett** (*compound*) trigger, ahol a sorszintű rész gyűjt, az utasítás végi rész dolgoz fel.
- Egy normál DML-trigger nem adhat COMMIT-ot vagy ROLLBACK-et, és nem futtathat DDL-t, mert a kiváltó utasítás tranzakciójában fut. **Autonóm** triggerben vagy egy általa hívott autonóm eljárásban viszont lehet.

**Autonóm naplózó eljárás.** A `hiba_naplo` külön tábla, `mikor TIMESTAMP WITH TIME ZONE` és `uzenet VARCHAR2(4000)` oszloppal. Ez a napló az utalás visszagörgetése után is megmaradhat. Az előző, normál audittrigger sorai az utalással együtt gördülnek vissza.

```sql
CREATE OR REPLACE PROCEDURE hibanaplo (p_uzenet IN VARCHAR2) IS
    PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
    INSERT INTO hiba_naplo (mikor, uzenet) VALUES (SYSTIMESTAMP, p_uzenet);
    COMMIT;                       -- csak a naplósort véglegesíti
END;
/
-- A hívó hibakezelőjében: hibanaplo(SQLERRM); ROLLBACK;  -- a napló megmarad
```

**Csomag** (*package*):

- A kapcsolódó eljárásokat, függvényeket, típusokat, konstansokat és változókat egy egységbe gyűjti, ezzel elkerülhető a globális névtér telítődése.
- Két része van:
  - a **specifikáció**, a csomag nyilvános „API”-ja,
  - a **törzs** (*body*), a megvalósítás és a privát elemek.
- A csomagváltozók **munkamenetenként** külön élnek: egy számláló új munkamenetben újraindul. A törzs végén álló **inicializáló blokk** a csomag munkameneten belüli első használatakor fut le, például egy számlálót nullára állít (`05_oracle_adatbazis_5_ora.pdf`, 12–15. o.).
- Jogosultság: a hívónak elég **EXECUTE** jog. Az eljárás alapesetben a **tulajdonosa** jogaival fut (*definer's rights*), így a hívónak nem kell közvetlen táblajog. Ez egyben biztonsági eszköz.

**Kivételkezelés röviden** (DB2, 10. előadás):

- **Előre definiált kivételek:** NO_DATA_FOUND, TOO_MANY_ROWS, ZERO_DIVIDE, DUP_VAL_ON_INDEX, VALUE_ERROR.
- **Saját kivétel:** `DECLARE e EXCEPTION; … RAISE e;`
- **Oracle-hibakód kivételhez kötése:** `PRAGMA EXCEPTION_INIT`.
- **Saját hibakód a hívónak:** `RAISE_APPLICATION_ERROR(-20000…-20999, 'üzenet')`.
- A `WHEN OTHERS` ágban az **SQLCODE** a hibakódot, az **SQLERRM** a hibaüzenetet adja. Az Oracle hibakódja általában negatív, a `NO_DATA_FOUND` kódja +100. Saját kivételnél az alapérték +1, de ha a `PRAGMA EXCEPTION_INIT` segítségével hibakódot rendeltünk hozzá, azt kapjuk vissza. Kivételkezelőn kívül az `SQLCODE` értéke 0 (`10_oracle_adatbazis_10_ora.pdf`, 12. o.).

## Gyakori tévedések

Ezek az örökölt jegyzetekben és az előadásanyagban is előfordulnak.

- **„A tranzakció kezdetét a BEGIN utasítással jelöljük.”** (`SPECALK_2.pdf`, 3. o.) Oracle-ben a tranzakció az első DML-lel **implicit** indul. A PL/SQL BEGIN egy programblokk kezdete, nem tranzakcióé (lásd fent).
- **„Minél kisebb szintig zárolunk (mező), annál jobban csökken a konkurencia, és annál nagyobb a várakozás.”** Fordítva: a **finomabb** zár **több** párhuzamosságot és **kevesebb** várakozást enged, cserébe több zárat kell nyilvántartani. A durva (tábla-) zár olcsó, de sokat várakoztat.
- **„Az olvasó mindig vár az íróra.”** Oracle `READ COMMITTED` esetén a normál lekérdezés szükség esetén az undo segítségével kap konzisztens adatot. A `FOR UPDATE` zárolást is kér.
- **„SERIALIZABLE: más tranzakció nem frissíthet, nem nézhet a táblába, olyan, mint a zárolt tábla.”** Oracle-ben a SERIALIZABLE **pillanatkép-alapú**. Mások olvashatnak és írhatnak, az ütközést a később módosító tranzakció kapja meg ORA-08177 hibaként.
- **„Fantomolvasás: két lekérdezés más eredményt ad.”** Ez a nem ismételhető olvasásra is igaz. A fantom lényege, hogy a **feltételnek megfelelő sorok köre** változik (új sor jelenik meg vagy tűnik el).
- **„Bináris típusok: BINARY, VARBINARY, CLOB.”** A CLOB **karakteres**. A bináris nagy objektum a **BLOB**.
- **„IN – érték szerinti, tartalmát nem másolja.”** Ellentmondás: az Oracle az IN paramétert **hivatkozással** adja át (nem másol), de az alprogram nem módosíthatja. Az OUT és az IN OUT alapból **másolással** (érték–eredmény szerint) megy. A `NOCOPY` ettől eltérő átadást kérhet.
- **„SELECT INTO: a SELECT által definiált sorokat beszúrja egy táblába.”** (`03_oracle_adatbazis_3_ora.pdf`, 6. o.) Oracle-ben a SELECT INTO **PL/SQL-változókba** olvas egyetlen sort. Táblába másolni `INSERT INTO … SELECT`-tel vagy `CREATE TABLE … AS SELECT`-tel lehet.
- **„A trigger blokkja nem lehet autonóm tranzakció.”** (`09_oracle_adatbazis_9_ora.pdf`, 17. o.) Az Oracle megengedi a `PRAGMA AUTONOMOUS_TRANSACTION`-t triggerben is, és akkor abban lehet COMMIT. A normál DML-trigger valóban nem zárhat tranzakciót.
- **„A holtpontot az Oracle az egyik tranzakció abortálásával oldja fel.”** Az Oracle a holtpont felismerésekor csak az egyik **utasítást** görgeti vissza (ORA-00060). A tranzakció sorsáról az alkalmazás dönt.
- **„A TRUNCATE ugyanaz, mint a WHERE nélküli DELETE.”** Az eredmény hasonló, de Oracle-ben a TRUNCATE **DDL**: implicit COMMIT-tal jár, nem görgethető vissza, nem indít DELETE-triggert, és nagy táblán gyakran gyorsabb.
- **„Jogot a DENY utasítással tilthatunk.”** (`03_oracle_adatbazis_3_ora.pdf`, 11. o.) Ez SQL Server-utasítás. Az Oracle SQL-utasításai között nincs DENY, ott a jogot nem adjuk meg, vagy REVOKE-kal vonjuk vissza.
- **„Az üres sztring és a NULL különbözik.”** Az SQL-szabványban igen, de Oracle-ben a VARCHAR2 üres sztringje **NULL**, ezért `WHERE nev = ''` soha nem igaz. `IS NULL` kell.

## Szóbeli feleletvázlat és ellenőrző kérdések

Indíts az átutalással, és rendelj mind a négy ACID-elvhez egy konkrét követelményt. Mutasd be ugyanazt két munkamenettel, majd magyarázd el az izolációt és a zárakat. A számlatábla létrehozásával térj át a DDL-re, az egyenleg módosításával a DML-re. Zárásként indokold az adattípusokat, majd mondd el, hová tennéd a díjszámítást, az átutalást és a naplózást.

1. **Miért lehet hibás egy sikeresen végrehajtott UPDATE?** Ha nulla sort érintett, a célzott jóváírás elmaradhatott.
2. **Miért láthat két különböző egyenleget egy READ COMMITTED tranzakció?** A két olvasás között más véglegesíthetett egy módosítást.
3. **Miért kell a zárolási sorrendre ügyelni?** Ellentétes sorrendben két átutalás egymás erőforrására várhat.
4. **Miért kell adatbázis-kezelőt megnevezni a CREATE TABLE visszavonásakor?** A PostgreSQL és az Oracle más tranzakciós szabályt alkalmaz.
5. **Hogyan különbözteted meg a CLOB-ot és a BLOB-ot?** Az első karaktereket, a második bináris adatot tárol.
6. **Mit jelent, ha az AFTER trigger lefutott?** A kiváltó művelet megtörtént, de a véglegesítés még hátralehet.

7. **Mit lát a normál SELECT Oracle READ COMMITTED szinten?** A saját korábbi módosításokat és másoknak az utasítás indulásakor véglegesített adatait.
8. **Mi az ORA-08177, és mit kell tenni vele?** SERIALIZABLE tranzakció olyan sort módosítana, amelyet a kezdete óta más véglegesített. A tranzakciót újra kell próbálni.
9. **Melyik két Oracle-táblazár fér meg egymással: RX és RX, vagy RX és S?** Az RX és az RX igen (két munkamenet különböző sorokat módosít), az RX és az S nem.
10. **Mit csinál az Oracle holtpontnál?** ORA-00060 hibát ad, és csak az egyik munkamenet utasítását görgeti vissza.
11. **Miért nem lehet a sorszintű triggerben lekérdezni a saját táblát?** A tábla módosítás közben van (mutáló tábla, ORA-04091). Utasításszintű vagy összetett trigger kell.
12. **Miért autonóm a naplózó eljárás?** Hogy a naplósor akkor is megmaradjon, ha a fő tranzakció visszagördül.
13. **Rajzold fel két tranzakció megelőzési gráfját az elveszett módosításra!** T1 → T2 és T2 → T1, kör van, tehát nem konfliktus-sorbarendezhető.
14. **Mit ad vissza az Oracle a `WHERE nev = ''` feltételre?** Egy sort sem, mert az üres sztring NULL.

## Források

- [Hivatalos tételsor](../../README.md#specalk) – `spec-alk-2022-hu-221024020330.pdf`, SPECALK-2022-2. Összevetéshez `SPECALK_2.pdf`, 1–9. o.
- `Adatbazisok1_Ea10_LA.pdf` – 3–22. o. (tranzakció, ACID, konkurencia).
- `08_oracle_adatbazis_8_ora.pdf` – 7–27. o. (műveletsorok, zárak, holtpont, mentési pont, DDL).
- `03_oracle_adatbazis_3_ora.pdf` – 5–15. o. (DDL, DML és jogok).
- `05_oracle_adatbazis_5_ora.pdf` – 4–15. o. (PL/SQL, paraméterek és csomagok inicializálása).
- `09_oracle_adatbazis_9_ora.pdf` – 5–17. o. (szekvencia és trigger).
- `01_oracle_adatbazis_1_ora_v3.pdf` – 23–26. o. (Oracle-adattípusok).
- `10_oracle_adatbazis_10_ora.pdf` – 5–12. o. (kivételkezelés).
- [Oracle – COMMIT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/COMMIT.html), [Oracle – konzisztencia és zárolás](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html), [PostgreSQL – izoláció](https://www.postgresql.org/docs/current/transaction-iso.html), [PostgreSQL – zárak](https://www.postgresql.org/docs/current/explicit-locking.html), [Oracle – triggerek](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-triggers.html).
- Oracle 19c – [autonóm tranzakciók és triggerek](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/autonomous-transactions.html), [MERGE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/MERGE.html), [adattípusok](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Data-Types.html), [adattípus-korlátok](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/datatype-limits.html), [CREATE TRIGGER](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/CREATE-TRIGGER-statement.html), [jogok visszavonása](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/revokes-privileges-and-roles-user.html).
- [Oracle 19c – SQLCODE és a saját kivételek hibakódja](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/SQLCODE-function.html).
