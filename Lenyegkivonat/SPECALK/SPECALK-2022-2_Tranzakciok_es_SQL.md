# SPECALK-2022-2 – Tranzakciókezelés és SQL (lényegkivonat)

> Ismertesse a relációs adatbáziskezelés módszereit tranzakciókezeléssel és a SQL utasításokkal!
> - Mi a tranzakció, mi a jelentősége? Mik az ACID elvek? Milyen utasításokkal jelezhetjük a tranzakció kezdetét és végét? Mi a konkurens működés lényege, milyen zárakat (lock) alkalmazhatunk a konkurens végrehajtásból fakadó problémák kiküszöbölésére? Milyen izolációs szinteket definiálhatunk?
> - Mutassa be az SQL nyelvet! Ismertesse a DDL és DML utasításokat!. A felsoroltaknak mi a lényege, milyen műveletet végzünk velük? Ismertesse a DDL és DML közti különbséget tranzakciókezelés szempontjából.
> - Milyen adattípusok használatát támogatják az adatbáziskezelő rendszerek és az SQL nyelv? SQL programozás: tárolt eljárások (Stored Procedures), felhasználói függvények (User Defined Functions), triggerek jelentősége, használata.

## 1. Tranzakció és ACID

**Tranzakció:** egy vagy több adatbázis-műveletből álló logikai egység, amely vagy teljes egészében végrehajtódik, vagy egyáltalán nem. **Jelentősége:** hiba és párhuzamos használat mellett is helyes, konzisztens adatokat biztosít. Példa: átutalásnál a terhelés és a jóváírás csak együtt történhet meg.

| Elv | Jelentés |
|---|---|
| **A**tomicity – atomiság | Minden művelet érvényre jut, vagy egyik sem (hiba esetén visszagörgetés). |
| **C**onsistency – konzisztencia | Érvényes állapotból érvényes állapotba visz (megszorítások, üzleti szabályok). |
| **I**solation – elkülönítés | Az egyidejű tranzakciók nem zavarják egymást; a legerősebb szinten az eredmény egy soros végrehajtásnak felel meg. |
| **D**urability – tartósság | A véglegesített változás hiba, újraindítás után is megmarad (tranzakciós napló). |

## 2. A tranzakció kezdete és vége

- **Kezdet:** `BEGIN` / `START TRANSACTION` (PostgreSQL, MySQL), `BEGIN TRANSACTION` (SQL Server). Oracle-ben nincs ilyen utasítás: a tranzakció az első DML-lel implicit indul (a PL/SQL `BEGIN` csak programblokk kezdete).
- **Vége:** `COMMIT` véglegesít, `ROLLBACK` visszavon.
- **Köztes pont:** `SAVEPOINT név`, majd `ROLLBACK TO SAVEPOINT név` – részleges visszavonás, a tranzakció nyitva marad.
- Autocommit módban minden utasítás külön tranzakció.

## 3. Konkurens működés, zárak, izolációs szintek

**Konkurens működés:** több tranzakció időben átfedve fut, ami jobb kihasználtságot ad, de ugyanazon adatokon a műveletek sorrendje hibát okozhat. Cél: az eredmény egyezzen meg valamely soros végrehajtáséval (**sorbarendezhetőség**).

**Problémák:**

| Jelenség | Lényeg |
|---|---|
| Elveszett módosítás | Két tranzakció ugyanabból a régi értékből számol, az egyik írása felülírja a másikét. |
| Piszkos olvasás | Más még nem véglegesített (később visszagörgetett) adatát olvassuk. |
| Nem ismételhető olvasás | Ugyanaz a sor két olvasásnál más értéket ad, mert közben valaki módosította és véglegesítette. |
| Fantomolvasás | Ugyanaz a feltételes lekérdezés másodszorra új (vagy eltűnt) sorokat ad. |

**Zárak:**

- **Megosztott (S, olvasási) zár:** többen olvashatnak egyszerre; S–S kompatibilis.
- **Kizárólagos (X, írási) zár:** módosításhoz; S–X és X–X ütközik.
- Granularitás: sor, lap, tábla – a finomabb zár több párhuzamosságot enged, de több adminisztrációval jár.
- **Kétfázisú zárolás (2PL):** növekvő fázisban csak szerez, csökkenő fázisban csak elenged zárat → sorbarendezhetőség. A szigorú 2PL a zárakat COMMIT/ROLLBACK-ig tartja.
- Explicit sorzárolás: `SELECT … FOR UPDATE`.
- **Holtpont:** két tranzakció egymás zárjára vár; a DBMS felismeri, és az egyiket megszakítja (Oracle-ben az utasítást görgeti vissza). Megelőzés: azonos zárolási sorrend.
- Sok rendszer (Oracle, PostgreSQL) **MVCC**-t használ: az olvasó a korábbi véglegesített változatot látja, nem vár az íróra.

**Izolációs szintek (SQL-szabvány):**

| Szint | Piszkos olv. | Nem ismételhető olv. | Fantom |
|---|---|---|---|
| READ UNCOMMITTED | lehet | lehet | lehet |
| READ COMMITTED | kizárt | lehet | lehet |
| REPEATABLE READ | kizárt | kizárt | lehet |
| SERIALIZABLE | kizárt | kizárt | kizárt |

Beállítás: `SET TRANSACTION ISOLATION LEVEL …`. Oracle: READ COMMITTED (alapértelmezett) és SERIALIZABLE, plusz READ ONLY mód.

## 4. Az SQL nyelv, DDL és DML

**SQL:** szabványos, deklaratív, halmazorientált nyelv relációs adatbázisokhoz: azt adjuk meg, milyen eredmény kell, a végrehajtás módját az optimalizáló választja.

| Csoport | Utasítások | Mit végzünk vele? |
|---|---|---|
| **DDL** (adatdefiníció) | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` | Séma-objektumok (tábla, index, nézet …) létrehozása, módosítása, törlése. |
| **DML** (adatmanipuláció) | `INSERT`, `UPDATE`, `DELETE`, `MERGE` | Sorok beszúrása, módosítása, törlése. |
| DQL (lekérdezés) | `SELECT` | Adatok lekérdezése (gyakran a DML része). |
| DCL | `GRANT`, `REVOKE` | Jogosultságok. |
| TCL | `COMMIT`, `ROLLBACK`, `SAVEPOINT` | Tranzakciókezelés. |

**Különbség tranzakciókezelés szempontjából:**

- A **DML** a tranzakció része: COMMIT-ig nem végleges, ROLLBACK-kel visszavonható.
- A **DDL** rendszerfüggő. Oracle-ben (és MySQL-ben) a DDL előtt és után **implicit COMMIT** történik, ezért nem görgethető vissza, és a korábbi nyitott DML-t is véglegesíti. PostgreSQL-ben a DDL is tranzakcióban fut, visszavonható.
- Ezért Oracle-ben a `TRUNCATE` (DDL) nem vonható vissza, a `DELETE` (DML) igen.

## 5. Adattípusok

| Család | Példák |
|---|---|
| Egész, pontos tizedes | `INTEGER`, `BIGINT`, `NUMERIC(p,s)` / `DECIMAL`, Oracle: `NUMBER(p,s)` – pénzhez pontos ábrázolás |
| Lebegőpontos | `REAL`, `DOUBLE PRECISION` |
| Karakteres | `CHAR(n)` fix, `VARCHAR(n)` / Oracle `VARCHAR2(n)` változó hossz, `CLOB` / `TEXT` hosszú szöveg |
| Bináris | `BLOB`, `VARBINARY`, PostgreSQL `BYTEA` |
| Dátum, idő | `DATE`, `TIME`, `TIMESTAMP`, `INTERVAL` |
| Egyéb | `BOOLEAN`, rendszerfüggően `JSON`, `XML`, `UUID`; Oracle `ROWID` |

A `NULL` hiányzó vagy ismeretlen értéket jelöl; vizsgálata `IS NULL`.

## 6. Tárolt eljárás, felhasználói függvény, trigger

Az SQL procedurális kiegészítése (Oracle: PL/SQL, SQL Server: T-SQL, PostgreSQL: PL/pgSQL) változót, elágazást, ciklust, kivételkezelést ad. **Jelentősége:** a logika az adatok mellett, a szerveren fut (kevesebb hálózati forgalom), újrahasználható, és jogosultság szempontjából elrejti a táblákat (elég az EXECUTE jog).

| Eszköz | Indítás | Használat |
|---|---|---|
| **Tárolt eljárás** | Kifejezett hívás (`CALL` / `EXEC`, PL/SQL blokkból). IN, OUT, IN OUT paraméterek. | Többlépéses üzleti művelet, pl. átutalás ellenőrzéssel és két UPDATE-tel. |
| **Felhasználói függvény** | Kifejezésben, akár `SELECT`-ben; értéket ad vissza (`RETURN`). | Számítás, pl. átutalási díj. SQL-ből hívva nem módosíthat adatot. |
| **Trigger** | Esemény (INSERT/UPDATE/DELETE, DDL, bejelentkezés) hatására automatikusan. | Naplózás, auditálás, származtatott érték, összetett szabály, kulcsgenerálás. |

**Trigger jellemzői:** időzítés `BEFORE`, `AFTER`, `INSTEAD OF` (nézetre); sorszintű (`FOR EACH ROW`, `:OLD` és `:NEW` értékek) vagy utasításszintű. A kiváltó utasítás tranzakciójában fut.

```sql
CREATE OR REPLACE FUNCTION atutalasi_dij (p_osszeg IN NUMBER) RETURN NUMBER IS
BEGIN
    RETURN GREATEST(100, ROUND(p_osszeg * 0.003));
END;
/
CREATE OR REPLACE TRIGGER szamla_aud_trg
AFTER UPDATE OF egyenleg ON szamla
FOR EACH ROW
BEGIN
    INSERT INTO szamla_naplo (szamla_id, regi, uj)
    VALUES (:OLD.id, :OLD.egyenleg, :NEW.egyenleg);
END;
/
```

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SPECALK-2022-2 – Tranzakciókezelés és SQL](../../SPECALK/SPECALK-02/SPECALK-2022-2_Tranzakciok_es_SQL.md)

- Ütemezés (history), konfliktus-sorbarendezhetőség és megelőzési gráf; helyreállítható, kaszkádmentes (ACA), szigorú (ST) ütemezés.
- Két munkamenetes időrendi példák; frissítési és szándékzár, tartományzár.
- Oracle részletesen: undo-alapú olvasási konzisztencia (szekvenciadiagrammal), ORA-08177, írásferdülés, TX/TM zárak és a táblazár-kompatibilitási mátrix, `FOR UPDATE NOWAIT / WAIT / SKIP LOCKED`, ORA-00060, autonóm tranzakció.
- SELECT logikai kiértékelési sorrendje, JOIN-típusok és a LEFT JOIN csapda, MERGE, SELECT INTO két jelentése, DCL példák (ADMIN/GRANT OPTION, szerepkörök).
- Összefüggő átutalási SQL-példa; GROUP BY / HAVING lekérdezés; implicit COMMIT példája, DELETE / TRUNCATE / DROP összevetése.
- Oracle-adattípusok részletei (NUMBER skála, üres sztring = NULL, LOB-korlátok, DATE, BOOLEAN 23ai-tól, %TYPE, %ROWTYPE, kollekciók).
- PL/SQL: miért kell, blokkszerkezet, teljes átutalási eljárás, paraméterátadási módok és NOCOPY, SQL-ből hívható függvény feltételei, szekvencia, triggersorrend, FOLLOWS/PRECEDES, rendszertriggerek, mutáló tábla, csomag, kivételkezelés.
- Gyakori tévedések, szóbeli feleletvázlat és ellenőrző kérdések.
