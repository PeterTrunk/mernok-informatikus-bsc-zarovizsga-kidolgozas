# SPECALK-2022-10 – Jogosultságkezelés rétegenként, SQL injection, AES/RSA/DH, szerveroldali jogosultságkezelés

> **Követelmény.** Ismertesse a jogosultságkezelési biztonsági elveket rétegenként szoftverfejlesztés kapcsán!
> - Ismertesse a SQL injection lényegét, milyen módszereket ismer ennek elkerülésére?
> - Ismertesse a hálózati adatbiztonság kihívásait és megoldásukat az alkalmazás fejlesztés viszonylatában. Mutassa be az AES, RSA, DH algoritmusok felhasználását, példákon keresztül, pl. webes szolgáltatáshoz tanúsítvány kérés, jelszó titkosítás, stb.
> - Mutassa be egy választott szerver oldali rendszerrel a jogosultság kezelést.

## A felelet váza

1. **Alapfogalmak.**
   - Hitelesítés (*ki vagy?*) és jogosultság-ellenőrzés (*mit tehetsz?*); AAA és CIA.
   - Biztonsági elvek: legkisebb jogosultság, mélységi védelem, alapból tiltás, teljes ellenőrzés, feladatok szétválasztása.
   - Jogosultsági modellek: DAC, MAC, **RBAC** (FUSZEMAT), ABAC.
2. **Rétegenként:** kliens → hálózat → web/API → üzleti logika → adatelérés → adatbázis → infrastruktúra, naplózás. Minden réteg önállóan is ellenőriz, mert a kliensben soha nem bízunk.
3. **SQL injection.**
   - Lényege: az adat kódként értelmeződik.
   - Típusok és a biztonságos lekérdezés bemutatása SQLite-ban.
   - Védekezés: **paraméterezett lekérdezés**, ORM/Criteria, fehérlista, legkisebb jogú DB-felhasználó, WAF, tesztelés.
4. **Hálózati adatbiztonság.**
   - Kihívások: lehallgatás, módosítás, megszemélyesítés, visszajátszás, letagadás.
   - Építőkövek: **AES** (szimmetrikus), **RSA** (aszimmetrikus, aláírás), **DH** (kulcscsere).
   - Ezek együtt a **TLS**-ben, tanúsítványkéréssel (CSR).
   - Jelszó tárolása: **sózott, lassú hash**, nem titkosítás.
5. **Választott szerveroldali rendszer: Spring Security.**
   - Szűrőlánc, hitelesítés, URL- és metódusszintű, valamint objektumszintű jogosultság.
   - Összevetés a Java EE JAAS-szal és az Oracle `GRANT`/szerepköreivel.

---

## 1. Alapfogalmak és biztonsági elvek

### 1.1. Hitelesítés és jogosultság

| Fogalom | Kérdés | Példa |
|---|---|---|
| **Azonosítás** (*identification*) | Ki állítja magáról, hogy kicsoda? | felhasználónév megadása |
| **Hitelesítés** (*authentication*, AuthN) | Bizonyítja-e? | jelszó, OTP, tanúsítvány, biometria; **MFA**: több faktor (amit tudsz, ami nálad van, ami vagy) |
| **Jogosultság-ellenőrzés** (*authorization*, AuthZ) | Megteheti-e ezt az adott erőforráson? | szerkesztheti-e a 7-es kéziratot |
| **Elszámoltathatóság** (*accounting/auditing*) | Ki, mikor, mit csinált? | auditnapló |

- A fenti **AAA** mellett a **CIA-hármas** a védendő tulajdonságokat adja: bizalmasság (*confidentiality*), sértetlenség (*integrity*) és rendelkezésre állás (*availability*). Gyakran kiegészül a hitelességgel és a letagadhatatlansággal.
- **HTTP API-ban** érvényes hitelesítési adat híján a szerver `401 Unauthorized` választ küld `WWW-Authenticate` fejléccel. Ha a hitelesített felhasználó joga kevés, tipikusan `403 Forbidden` a válasz. Űrlapos belépésnél a böngésző átirányítást is kaphat a belépőoldalra.
- Az örökölt anyag szerint a jogosultság megszorításokhoz is köthető, például napszakhoz, helyhez vagy a párhuzamos bejelentkezések számához. Ez már az attribútumalapú (ABAC) szemlélet.

### 1.2. Biztonsági tervezési elvek

A klasszikus forrás Saltzer és Schroeder 1975-ös cikke, ezt egészítik ki a mai OWASP-elvek.

| Elv | Jelentés | Példa |
|---|---|---|
| **Legkisebb jogosultság** (*least privilege*) | Minden szereplő csak a feladatához szükséges jogot kapja. | Az alkalmazás DB-felhasználója nem hozhat létre táblát és nem lehet DBA. |
| **Mélységi védelem** (*defense in depth*) | Több, egymástól független védelmi réteg. | WAF + paraméterezett SQL + legkisebb jogú DB-fiók + titkosított mentés |
| **Alapból tiltás** (*fail-safe defaults*, *deny by default*) | Ami nincs kifejezetten engedve, az tilos. Hiba esetén zárt állapot. | `anyRequest().authenticated()`, illetve `denyAll()` a végén |
| **Teljes ellenőrzés** (*complete mediation*) | Minden hozzáférést ellenőrizni kell, nem csak az elsőt, és nem csak a felületen. | A szerver minden kérésnél vizsgálja a jogot, nem csak a menü rejti el a gombot. |
| **Feladatok szétválasztása** (*separation of duties*) | Kritikus műveletet ne végezhessen egyedül egy személy. | négy szem elve: más rögzíti és más hagyja jóvá az utalást |
| **Nyílt tervezés** (Kerckhoffs-elv) | A biztonság a kulcson múljon, ne az algoritmus titkán. | szabványos AES, RSA; nincs saját „titkos” titkosítás |
| **Mechanizmus egyszerűsége** | Az egyszerűbb rendszer kevesebb hibát rejt. | egy központi jogosultsági réteg szétszórt `if`-ek helyett |
| **Ne bízz a kliensben** | Minden bemenet ellenőrizendő a szerveren. | a rejtett mezőben érkező ár vagy `role=ADMIN` nem hiteles |
| **Biztonságos alapbeállítás** | A rendszer alapállapotban biztonságos. | Spring Security alapból mindent véd, CSRF-védelem bekapcsolva |
| **Zéró bizalom** (*zero trust*) | A belső hálózat sem megbízható, minden hívás hitelesítendő. | mTLS a mikroszervizek között |

### 1.3. Jogosultsági modellek

| Modell | Ki dönt? | Példa |
|---|---|---|
| **DAC** (diszkrecionális) | Az erőforrás tulajdonosa adja tovább a jogot. | Unix fájljogok, Oracle `GRANT … WITH GRANT OPTION` |
| **MAC** (kötelező) | Központi címkék és szabályok (titkossági szintek). | SELinux, Oracle Label Security |
| **RBAC** (szerepköralapú) | Felhasználó → szerepkör → engedély. | **FUSZEMAT**, Spring `hasRole`, Oracle `CREATE ROLE` |
| **ABAC** (attribútumalapú) | A felhasználó, az erőforrás és a környezet attribútumai alapján. | „csak a saját osztálya dokumentumait, munkaidőben” |
| **ACL** | Erőforrásonkénti lista arról, hogy ki mit tehet vele. | fájlrendszer, Spring Security ACL |

A Prog4 és Prog5 előadás **FUSZEMAT**-ja (funkció–szerepkör mátrix) RBAC:
- A FUSZEMAT példájában a jogokat **szerepkörhöz** rendeljük. Munkakörváltáskor így a felhasználó szerepköreit kell módosítani.
- A felhasználó szerepkört kap. A szerepkörhöz tartozó engedélyeket az **üzemeltető** állítja (paramétertábla), azt pedig, hogy melyik funkció milyen engedélyt kér, a **programkód** határozza meg.

```mermaid
flowchart LR
    U1["Anna"] --> R1["Szerkesztő"]
    U2["Béla"] --> R2["Lektor"]
    R1 --> P1["Edit_book"]
    R1 --> P2["Read_book"]
    R1 --> P3["Read_comic"]
    R2 --> P2
    R2 --> P3
    P1 --> E1["edit.jsp"]
    P2 --> E2["book.jsp"]
    P3 --> E3["comic.jsp"]
```

Balról jobbra:
- **felhasználó → szerepkör:** az üzemeltető állítja, például LDAP- vagy AD-csoporttal;
- **szerepkör → engedély:** paramétertábla;
- **engedély → erőforrás:** a programkód rögzíti.

---

## 2. Jogosultságkezelés rétegenként

```mermaid
flowchart LR
    subgraph RET["A kérés útja: minden réteg önállóan is ellenőriz"]
        direction TB
        K["<b>Kliens</b><br/>csak kényelem,<br/>a döntés a szerveré"]
        H["<b>Hálózat</b><br/>TLS, tűzfal, WAF"]
        W["<b>Web / API</b><br/>hitelesítés, URL-szabályok"]
        S["<b>Üzleti logika</b><br/>metódus- és objektumszint"]
        D["<b>Adatelérés</b><br/>paraméterezett SQL"]
        DB["<b>Adatbázis</b><br/>GRANT, ROLE, VPD, audit"]
        K --> H --> W --> S --> D --> DB
    end
    LOG["<b>Átszövő</b><br/>naplózás, audit,<br/>patch-elés, vault"] -.- RET
```

| Réteg | Mire figyelünk? | Eszközök, példák |
|---|---|---|
| **Kliens (böngésző, mobil)** | A kliens **nem megbízható**: a gomb elrejtése csak kényelem, nem védelem. A validáció itt csak a felhasználói élményt szolgálja. Titkos kulcs, jelszó vagy üzleti szabály nem kerülhet a kliensbe. | kimeneti kódolás XSS ellen, Content Security Policy, `HttpOnly`/`Secure`/`SameSite` süti, CSRF-token |
| **Hálózat, szállítás** | Lehallgatás, módosítás, megszemélyesítés ellen (4. fejezet). Csak a szükséges portok legyenek nyitva. | TLS 1.2/1.3, HSTS, tanúsítványok, tűzfal, DMZ, VPN, WAF, rate limiting, mTLS a szolgáltatások között |
| **Web/API (kontroller)** | A védett végpontokon hitelesítés. URL- és HTTP-metódus-szintű szabályok, alapból tiltás. A CORS a más eredetű böngészős hozzáférést szabályozza, önmagában nem jogosultság-ellenőrzés. | Spring Security szűrőlánc, munkamenet (`JSESSIONID`) vagy JWT, OAuth 2.0 / OpenID Connect, `web.xml` `<security-constraint>` |
| **Üzleti logika (service)** | **Metódusszintű** jogosultság, és ami a leggyakrabban kimarad: **objektumszintű** ellenőrzés. Nem elég, hogy olvasó vagy, a 42-es rendelésnek a tiéd kell lennie (IDOR/BOLA). Ide tartoznak az üzleti szabályok is (négy szem elve, limitek). | `@PreAuthorize`, `@PostAuthorize`, `@RolesAllowed`, saját ellenőrzés a tulajdonosra |
| **Adatelérés (DAO, repository)** | Injection elleni védelem, és az alkalmazás **saját, legkisebb jogú DB-fiókkal** csatlakozik. A kapcsolódási adat nincs a kódba égetve. | `PreparedStatement`, JPA-paraméterek, Criteria API; JNDI `DataSource`, külső `.properties`, vault |
| **Adatbázis** | Objektum- és rendszerjogok, szerepkörök, sorszintű szűrés, a tárolt adat titkosítása, audit. | Oracle `GRANT`/`REVOKE`, `CREATE ROLE`, nézetek, **VPD**, Label Security, TDE, `AUDIT` |
| **Infrastruktúra, üzemeltetés** | Frissítések, nem root konténer, titkok tárolása, mentés. | Docker non-root user, Kubernetes Secret vagy Vault, függőségvizsgálat (OWASP Dependency-Check) |
| **Naplózás, monitorozás** | Ki mit csinált (biztonsági események), de jelszó és token **soha** nem kerülhet a naplóba. | auditnapló, SIEM, riasztás sok sikertelen belépésre |

Az **OWASP Top 10** (2021) első helyén a **Broken Access Control** áll, azaz a hibás jogosultságkezelés. A 2. a kriptográfiai hiba, a 3. az injection: ez a tétel három kérdése.

### Az Oracle-adatbázis rétege (Adatbázisok 2, 3. óra)

```sql
-- Szerepkör, objektumjogok a szerepkörnek, a szerepkör a felhasználónak (RBAC az adatbázisban)
CREATE ROLE konyvtar_olvaso;
GRANT SELECT ON konyvtar.konyv TO konyvtar_olvaso;
CREATE ROLE konyvtar_iro;
GRANT konyvtar_olvaso TO konyvtar_iro;                           -- szerepkör a szerepkörben
GRANT INSERT, UPDATE ON konyvtar.konyv TO konyvtar_iro;

CREATE USER app_user IDENTIFIED BY "…";                          -- az alkalmazás fiókja
GRANT CREATE SESSION TO app_user;                                -- rendszerjog: csak bejelentkezhet
GRANT konyvtar_iro TO app_user;                                  -- DDL-jogot NEM kap
ALTER USER app_user DEFAULT ROLE konyvtar_iro;

-- Jog továbbadása: objektumjognál WITH GRANT OPTION, rendszerjognál WITH ADMIN OPTION
GRANT SELECT ON konyvtar.konyv TO riport_user WITH GRANT OPTION;
REVOKE SELECT ON konyvtar.konyv FROM riport_user;                -- a továbbadott jogok is kaszkádolva elvesznek

-- Az olvasó csak a nézetre kap SELECT jogot. Az alaptáblához más szerepen át se férjen hozzá.
CREATE VIEW konyvtar.felhasznalo_publikus AS SELECT nev, szerep FROM konyvtar.felhasznalo;
GRANT SELECT ON konyvtar.felhasznalo_publikus TO konyvtar_olvaso;
```

- A **rendszerjog** műveletre szól (`CREATE SESSION`, `CREATE TABLE`), az **objektumjog** egy objektumra (`SELECT ON konyv`).
- A **szerepkör** jogok halmaza, amely felhasználónak és másik szerepkörnek is adható.
- A **sorszintű** jogosultságot a **VPD** (*Virtual Private Database*) adja: egy policy-függvény minden lekérdezéshez automatikusan hozzáfűz egy `WHERE` feltételt, például `ugyfel_id = SYS_CONTEXT(…)`. A másik eszköz az **Oracle Label Security**.
- PL/SQL-ben a tárolt eljárás alapból a **létrehozója jogaival** fut (*definer's rights*). Ezért elég az `EXECUTE` jogot megadni az eljárásra, a mögöttes táblára nem kell jog. Ez kontrollált hozzáférési pont. Ha a hívó jogaival kell futnia, a megoldás az `AUTHID CURRENT_USER`.

---

## 3. SQL injection

### 3.1. A lényeg

Az **SQL injection** (SQL-befecskendezés) akkor történik, amikor az alkalmazás a felhasználótól kapott **adatot szövegként összefűzi az SQL-utasítással**. A támadó olyan bemenetet ad, amely az SQL nyelvtana szerint már **kódként** értelmeződik, így megváltoztatja a lekérdezés jelentését. A következmény lehet:
- belépés jelszó nélkül,
- más felhasználók adatainak kiolvasása,
- adatmódosítás vagy -törlés,
- rosszabb esetben parancsfuttatás a DB-szerveren.

Ez az **injection** hibacsalád legismertebb tagja. Ugyanez az elv érvényes a JPQL/HQL-, LDAP-, OS-parancs-, XPath- és NoSQL-injectionre is.

**Példa az előadásból.** A `table` itt a táblanév helyét jelöli. A `10_db.pdf` 15. oldala a `"SELECT * FROM table WHERE id = " + id + ";"` sorról kérdezi, mi a hiba. Az, hogy a program a bemenetből építi az utasítás szövegét. Ha az `id` értéke `1 OR 1=1`, az utasítás `SELECT * FROM table WHERE id = 1 OR 1=1;` lesz, és a mindig igaz feltétel miatt minden sor visszajön. Szöveges mezőnél az aposztróf zárja le a literált. A `"… WHERE cim = '" + cim + "'"` összefűzésnél az `x' OR '1'='1` bemenetből `WHERE cim = 'x' OR '1'='1'` lesz, ez is minden sorra igaz. A 16. oldal képén egy támogatói névlistába került `ALEX CARR'); DROP TABLE BACKERS;` „név” ugyanezt a mintát idézi, egy hozzáfűzött második utasítással.

**Mit garantál a paraméterezés?** A kötött érték adat marad, az SQL szerkezetét nem változtatja meg. Ettől még lehet találat, ha pontosan ilyen nevű rekordot tárolunk. Ha egész számot várunk azonosítóként, már a szerveren ellenőrizzük a típust, és a hibás bemenetet utasítsuk el.

A jelenséget aszerint is csoportosíthatjuk, hogyan válik láthatóvá a hatása. **Közvetlen** (*in-band*) esetben az eredmény vagy a hibaüzenet árul el adatot, például ha egy `UNION SELECT` más tábla sorait fűzi a kimenethez. **Vak** (*blind*) esetben csak a válasz tartalma vagy ideje változik. Ritkább a **sávon kívüli** (*out-of-band*) eset, amikor az adatbázis maga küld adatot egy másik csatornán. **Másodlagos** (*second-order*) esetben egy korábban eltárolt értéket használnak fel később hibásan. Ez utóbbi az időpontra vonatkozik, így a többi típussal együtt is előfordulhat.

### 3.2. Miért működik az aposztrófos név is?

Az `O'Brien` érvényes szerzőnév. Az adatbázis a kötött paramétert egyetlen értékként kapja meg. A rendezési oszlop viszont a lekérdezés szerkezetéhez tartozik, ezért a program két saját, rögzített oszlopnév közül választ.

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE konyv (cim TEXT, szerzo TEXT)")
db.execute("INSERT INTO konyv VALUES (?, ?)", ("Teszt", "O'Brien"))

def keres(nev, rendezes):
    oszlopok = {"cím": "cim", "szerző": "szerzo"}
    if rendezes not in oszlopok:
        raise ValueError("Ismeretlen rendezés")
    sql = "SELECT cim FROM konyv WHERE szerzo = ? ORDER BY " + oszlopok[rendezes]
    return db.execute(sql, (nev,)).fetchall()

assert keres("O'Brien", "cím") == [("Teszt",)]
assert keres("Más", "szerző") == []
try:
    keres("O'Brien", "ár")
except ValueError:
    pass
else:
    raise AssertionError("A nem engedélyezett rendezést el kell utasítani")
db.close()
```

**Mit bizonyít a próba?** A teljes név alapján megkapjuk a könyvet, más névvel üres az eredmény, az ismeretlen rendezési kulcs pedig már az adatbázis-hívás előtt hibát ad.

### 3.3. Védekezés

| # | Módszer | Megjegyzés |
|---|---|---|
| 1 | **Paraméterezett lekérdezés** (prepared statement, kötött változó) | **Az elsődleges védelem.** A program rögzíti az SQL szerkezetét, a `?` helyére adatot köt. A végrehajtási terv esetleges újrafelhasználása külön teljesítménykérdés. |
| 2 | **ORM, JPA paraméterekkel**, Criteria API, Spring Data-metódusnevek | Csak akkor véd, ha a JPQL-t sem fűzzük össze: `:nev` paraméter, nem `"… = '" + nev + "'"`. |
| 3 | **Fehérlistás validáció** | Ahol nem lehet paraméter (oszlopnév, `ASC`/`DESC`, táblanév), ott csak előre engedélyezett értéket fogadunk el. Típusellenőrzés: az `id` legyen `long`. |
| 4 | **Tárolt eljárás** | Csak akkor véd, ha az eljárás **belül sem** fűz össze dinamikus SQL-t. Az `EXECUTE IMMEDIATE 'SELECT … ' \|\| p_nev` ugyanúgy sebezhető. PL/SQL-ben az `EXECUTE IMMEDIATE … USING p_nev` a helyes forma. |
| 5 | **Legkisebb jogú DB-fiók** | Az injection kárát korlátozza: az alkalmazás felhasználója ne lásson más sémát, és ne futtathasson DDL-t (`DROP`). |
| 6 | **Escape-elés** | Csak végső esetben, a meghajtó vagy a DB saját függvényével (`DBMS_ASSERT` Oracle-ben). Saját „aposztrófcsere” hibás. |
| 7 | **Feketelista, WAF** | Kiegészítő szűrés és észlelés. A tiltólista jogos neveket is kizárhat, és nem garantálja a lekérdezés szerkezetét. |
| 8 | **Ellenőrzés** | Kódáttekintés, statikus elemzés (SAST), sérülékenységvizsgálat (`sqlmap`, Burp, Nessus), penetrációs teszt. |

```java
// Önálló részletek különböző adatelérési megoldásokhoz.
// LIKE esetén a % és _ mintaelem marad. Pontos egyezéshez használjunk = operátort.

// JÓ: JDBC PreparedStatement
try (PreparedStatement ps = conn.prepareStatement("SELECT cim, ar FROM konyv WHERE cim LIKE ?")) {
    ps.setString(1, "%" + szo + "%");
    try (ResultSet rs = ps.executeQuery()) { … }
}

// JÓ: Spring JdbcTemplate
jdbcTemplate.query("SELECT cim, ar FROM konyv WHERE id = ?", mapper, id);

// JÓ: JPA – nevesített paraméter
em.createQuery("SELECT k FROM Konyv k WHERE k.cim = :cim", Konyv.class)
  .setParameter("cim", cim).getResultList();

// JÓ: JPA Criteria API – nincs szöveges lekérdezés
CriteriaBuilder cb = em.getCriteriaBuilder();
CriteriaQuery<Konyv> q = cb.createQuery(Konyv.class);
Root<Konyv> k = q.from(Konyv.class);
q.select(k).where(cb.equal(k.get("cim"), cim));

// JÓ: Spring Data – a lekérdezés a metódusnévből készül, paraméterezve
List<Konyv> findByCimContaining(String cim);
```

---

## 4. Hálózati adatbiztonság: kihívások és kriptográfiai megoldások

### 4.1. Kihívások és megoldások

| Fenyegetés | Sérülő tulajdonság | Megoldás | Algoritmus |
|---|---|---|---|
| **Lehallgatás** (sniffing, nyílt Wi-Fi) | bizalmasság | titkosítás | **AES**-GCM, ChaCha20 |
| **Módosítás útközben** | sértetlenség | MAC, AEAD, aláírás | HMAC-SHA-256, GCM-tag |
| **Megszemélyesítés, közbeékelődés** (MITM) | hitelesség | tanúsítvány, digitális aláírás | **RSA**, ECDSA, X.509 PKI |
| **Kulcselosztás**: honnan lesz közös titok? | – | kulcscsere | **(EC)DH** |
| **Visszajátszás** (*replay*) | frissesség | sorszám, ellenőrzött egyszer használatos azonosító | A JWT `exp` csak a felhasználás idejét korlátozza. Lejárat előtt ugyanaz a bearer token újra felhasználható. |
| **Letagadás** | letagadhatatlanság | digitális aláírás | RSA-PSS, ECDSA |
| **Utólagos visszafejtés** (ellopott szerverkulccsal) | előre titkosság (*forward secrecy*) | **efemer** kulcscsere | ECDHE |
| **Szolgáltatásmegtagadás** (DoS) | rendelkezésre állás | rate limit, CDN, tűzfal | – |
| **Ellopott jelszóadatbázis** | a jelszavak titka | **sózott, lassú hash** | bcrypt, Argon2id, PBKDF2 |

Az alkalmazásfejlesztő ebből a gyakorlatban a következőket teszi:
- **mindenhol HTTPS-t** használ (a Prog4 dia szerint „HTTPS !!!”), HSTS-sel;
- a kriptográfiát **kész, szabványos könyvtárból** veszi (JCA/JCE, Bouncy Castle, Spring Security Crypto), nem saját implementációból;
- a kulcsokat **nem égeti a kódba**, hanem keystore-ban vagy vaultban tartja.

### 4.2. Szimmetrikus és aszimmetrikus titkosítás

| | **Szimmetrikus** (AES) | **Aszimmetrikus** (RSA, ECC) |
|---|---|---|
| Kulcs | egyetlen közös titkos kulcs | kulcspár: nyilvános és titkos |
| Sebesség | nagy adatmennyiséghez hatékony | általában költségesebb műveletenként |
| Probléma | hogyan jut el a kulcs a másik félhez? | lassú, és a nyilvános kulcs hitelességét igazolni kell (PKI) |
| Felhasználás | tömeges adat titkosítása | kulcscsere, kulcscsomagolás, **digitális aláírás** |

A **hibrid** megoldásra példa a tanúsítványos TLS 1.3. A két fél (EC)DHE-vel közös titkot állít elő, ebből kulcsokat származtat. A szerver aláírással igazolja magát, a forgalmat például AES-GCM védi. Az RSA itt aláírásra szolgálhat, a TLS 1.3-ban nincs RSA-kulcsszállítás.

### 4.3. AES (Advanced Encryption Standard)

- **Eredete.** A Rijndael algoritmus (Joan Daemen, Vincent Rijmen), amelyet 2001-ben a NIST szabványosított (FIPS 197). A 56 bites kulcsú DES-t váltotta.
- **Felépítése.** Blokktitkosító, 128 bites blokkokkal; a kulcs 128, 192 vagy 256 bites, ennek megfelelően **10, 12 vagy 14 kör**.
  - Az állapot egy 4×4 bájtos mátrix.
  - Kezdő `AddRoundKey`, majd körönként `SubBytes` (nemlineáris S-box), `ShiftRows` (sorok eltolása), `MixColumns` (oszlopok keverése) és `AddRoundKey` (XOR a körkulccsal).
  - Az utolsó körben nincs `MixColumns`. A körkulcsokat a kulcsütemező (*key expansion*) állítja elő.
- **Üzemmódok.** Önmagában egy blokkot titkosít, ezért üzemmód kell hozzá:

| Mód | Jellemző | Ajánlott? |
|---|---|---|
| **ECB** | Minden blokk külön, ugyanaz a nyílt blokk ugyanazt a rejtett blokkot adja, a minták átlátszanak („ECB-pingvin”). | **Soha** |
| **CBC** | Láncolt, véletlen IV kell. Csak titkosít, sértetlenséget nem véd (padding oracle támadás). | Csak MAC-kel együtt |
| **CTR** | Folyamtitkosítóvá alakítja, párhuzamosítható. | MAC-kel |
| **GCM** | CTR + hitelesítő tag (**AEAD**): bizalmasságot **és** sértetlenséget is ad. 96 bites nonce, amely ugyanazzal a kulccsal **soha nem ismétlődhet**. | **Igen**, TLS 1.3-ban is |

**Felhasználási példák:**
- a TLS-rekordok titkosítása,
- adatbázis- vagy lemeztitkosítás (Oracle TDE, BitLocker),
- érzékeny mezők titkosítása az alkalmazásban (például bankszámlaszám),
- Wi-Fi WPA2/WPA3 (CCMP/GCMP),
- titkosított ZIP vagy 7z archívum.

### 4.4. RSA

- **Eredete.** Ron Rivest, Adi Shamir és Leonard Adleman (MIT) **1977**-ben alkotta meg, és 1978-ban publikálta. A biztonsága azon alapul, hogy nagy számot nehéz prímtényezőkre bontani.
- **Kulcsgenerálás:**
  1. Két nagy, véletlen prím: $p$ és $q$.
  2. $n = p \cdot q$ (a modulus), $\varphi(n) = (p-1)(q-1)$.
  3. Kis $e$, amelyre $\gcd(e, \varphi(n)) = 1$; a gyakorlatban $e = 65537$.
  4. $d = e^{-1} \bmod \varphi(n)$, azaz $e \cdot d \equiv 1 \pmod{\varphi(n)}$ (kiterjesztett euklideszi algoritmus).
  5. A **nyilvános kulcs** $(e, n)$, a **titkos kulcs** $(d, n)$. A $p$, $q$ és $\varphi(n)$ is titok.
- **Titkosítás és aláírás:**
  - titkosítás: $c = m^e \bmod n$ (a címzett **nyilvános** kulcsával), visszafejtés: $m = c^d \bmod n$;
  - aláírás: $s = h(m)^d \bmod n$ (a küldő **titkos** kulcsával), ellenőrzés: $s^e \bmod n = h(m)$.

**Kis számos példa** (futtatva, a lenti programban):
- $p = 61$, $q = 53$ → $n = 3233$, $\varphi = 3120$; $e = 17$ → $d = 2753$.
- Titkosítás: $m = 65$ → $c = 65^{17} \bmod 3233 = 2790$ → $2790^{2753} \bmod 3233 = 65$.
- Aláírás: $s = 65^{2753} \bmod 3233 = 588$, ellenőrzés: $588^{17} \bmod 3233 = 65$.

**A „tankönyvi” RSA nem biztonságos.** Determinisztikus (ugyanaz az üzenet ugyanazt a rejtett szöveget adja), és manipulálható. A gyakorlatban **paddinggal** használjuk: titkosításhoz **OAEP**, aláíráshoz **PSS** vagy PKCS#1 v1.5. Mindig a **hash**-t írjuk alá, nem az egész üzenetet. Kulcsméret: legalább **2048 bit** (2030 után 3072 ajánlott).

**Felhasználási példák:**
- **tanúsítványok aláírása** (a CA aláírása a nyilvános kulcsot, a nevet, az érvényességi időt és a többi tanúsított adatot együtt védi),
- a TLS-kézfogás hitelesítése (`CertificateVerify`),
- JWT aláírása (`RS256`),
- kódaláírás, e-mail (S/MIME, PGP),
- kulcscsomagolás: AES-kulcs titkosítása a címzett nyilvános kulcsával.

A TLS 1.3 az **RSA-kulcsszállítást** már nem engedi, mert nincs előre titkossága. Ott az RSA csak aláír.

### 4.5. Diffie–Hellman (DH)

- **Eredete.** Whitfield Diffie és Martin Hellman, **1976**, *New Directions in Cryptography*. Ez az első nyilvános kulcsú eljárás. **Kulcscsere**, nem titkosítás: két fél nyilvános csatornán közös titkot hoz létre úgy, hogy azt soha nem küldik át.
- **Paraméterek.** Nagy **prím** $p$ (a modulus) és egy $g$ **generátor**, mindkettő nyilvános.
  - Alice titka $x$, és elküldi $A = g^x \bmod p$-t.
  - Bob titka $y$, és elküldi $B = g^y \bmod p$-t.
  - Közös kulcs: $K = B^x = A^y = g^{xy} \bmod p$.
- **Hogyan lesz belőle használható kulcs?** A protokoll a közös titokból és a kézfogás adataiból származtatja az egyes irányok kulcsait. A TLS 1.3 ehhez HKDF-et használ.

```mermaid
sequenceDiagram
    participant A as Alice (titka: x = 8)
    participant E as Lehallgató
    participant B as Bob (titka: y = 10)
    A->>B: p = 47, g = 3, A = 3^8 mod 47 = 28
    Note over E: látja: p, g, A = 28
    B->>A: B = 3^10 mod 47 = 17
    Note over E: látja: B = 17, de x és y nélkül<br/>nem tudja kiszámolni K-t
    Note over A: K = 17^8 mod 47 = 4
    Note over B: K = 28^10 mod 47 = 4
```

Az örökölt anyag számai helyesek, futtatva ellenőrizve: $A = 28$, $B = 17$, $K = 4$.
- Ott azonban $g$-t nevezik „prímszámnak”, és $n$-et „relatív prímnek”. Valójában a **modulus kell prím legyen** (itt 47), a $g$ pedig generátor.
- A $g = 3$ itt nem az egész csoportot, hanem egy **23 elemű részcsoportot** generál ($3^{23} \equiv 1 \pmod{47}$). A valódi paraméterek is gyakran prímrendű részcsoportot használnak.

**A DH önmagában nem azonosítja a másik felet.** Közbeékelődés ellen külön hitelesítés kell. A tanúsítványos TLS-ben a kulcscserét is tartalmazó kézfogást aláírással hitelesítik. Másik lehetőség az előre megosztott kulcs (PSK) használata.

Ha minden kapcsolathoz új, eldobható DH-kulcs készül (**DHE / ECDHE**, efemer), akkor a szerver titkos kulcsának későbbi ellopása sem fejti vissza a régi forgalmat. Ez az **előre titkosság** (*forward secrecy*).

Ma jellemzően elliptikus görbés változatot használunk (**ECDH**, X25519): 256 bites kulcs nagyjából 3072 bites klasszikus DH-val egyenértékű.

**Felhasználási példák:** TLS 1.3 kulcscsere (ECDHE), SSH, IPsec/IKE, VPN (WireGuard: X25519), Signal-protokoll.

### 4.6. A három együtt: HTTPS (TLS 1.3) és a tanúsítványkérés

**Tanúsítvány kérése webes szolgáltatáshoz:**

```mermaid
sequenceDiagram
    participant Ü as Üzemeltető (szerver)
    participant CA as Hitelesítésszolgáltató (CA)
    participant B as Böngésző
    Ü->>Ü: 1. RSA-2048 vagy EC kulcspár generálása<br/>(a titkos kulcs a szerveren marad)
    Ü->>CA: 2. CSR (PKCS #35;10): nyilvános kulcs + CN/SAN,<br/>a saját titkos kulccsal aláírva
    CA->>Ü: 3. Domain-ellenőrzés (pl. ACME HTTP-01 vagy DNS-01)
    CA->>Ü: 4. X.509 tanúsítvány: a nyilvános kulcs és a név,<br/>a CA titkos kulcsával ALÁÍRVA
    B->>Ü: 5. HTTPS-kapcsolat
    Ü->>B: tanúsítványlánc
    B->>B: 6. Ellenőrzés: CA-aláírás a megbízható gyökérig,<br/>név (SAN), érvényesség, visszavonás
```

Példa a JDK `keytool` használatára Spring Boot szervernél. A szerveroldali privát kulcs végig a védett tárolóban marad.

```bash
# 1. kulcspár (RSA 2048) PKCS12 tárolóban
keytool -genkeypair -alias web -keyalg RSA -keysize 2048 \
        -dname "CN=konyvtar.example.hu, O=Pelda Kft, C=HU" \
        -ext "SAN=dns:konyvtar.example.hu,dns:www.konyvtar.example.hu" \
        -validity 90 -keystore web.p12 -storetype PKCS12
# kimenet: Generating 2048 bit RSA key pair and self-signed certificate (SHA256withRSA) ...

# 2. tanúsítványkérés (CSR) a CA-nak
keytool -certreq -alias web -keystore web.p12 \
        -ext "SAN=dns:konyvtar.example.hu,dns:www.konyvtar.example.hu" -file web.csr
# A CA a web.csr-t kapja meg. A web.p12 fájlt ne küldjük el!

# 3. a CA válaszát (aláírt tanúsítvány + lánc) visszaimportáljuk
keytool -importcert -alias web -keystore web.p12 -file konyvtar.example.hu.crt
```

Importálás előtt ellenőrizzük a kibocsátó láncát és a bizalmi gyökeret. A kiadott tanúsítvány SAN mezője fedje le a használt gépnevet. A tárolót az alkalmazáscsomagon kívül, korlátozott fájljogokkal tartsuk. A `KEYSTORE_PATH` a telepítéskor beállított abszolút fájlútvonal.

```properties
# Spring Boot: HTTPS bekapcsolása
server.port=8443
server.ssl.key-store=file:${KEYSTORE_PATH}
server.ssl.key-store-type=PKCS12
# A jelszó környezeti változóból érkezik.
server.ssl.key-store-password=${KEYSTORE_PASSWORD}
server.ssl.key-alias=web
```

**A TLS 1.3 teljes kézfogása** az alábbi példában szervertanúsítványt, X25519 kulcsegyeztetést és AES-GCM adatvédelmet használ. A kliens itt nem küld tanúsítványt.

```mermaid
sequenceDiagram
    participant K as Kliens (böngésző)
    participant S as Szerver
    K->>S: ClientHello: támogatott titkosítócsomagok,<br/>key_share (X25519 nyilvános érték)
    S->>K: ServerHello: key_share (X25519)
    Note over K,S: (EC)DHE: mindkét fél kiszámolja a közös titkot,<br/>ebből kulcsszármaztatás (HKDF)
    S->>K: {EncryptedExtensions}
    S->>K: {Certificate}: X.509 tanúsítvány és köztes lánc
    S->>K: {CertificateVerify}: a kézfogás aláírása a szerver titkos kulcsával
    S->>K: {Finished}
    K->>S: {Finished}
    K->>S: alkalmazásadat, AES-GCM-mel titkosítva
```

A kapcsos zárójelbe tett üzenetek már a kézfogási kulccsal titkosítva utaznak, így TLS 1.3-ban a tanúsítvány sem látszik a hálózaton.

| Lépés | Algoritmus | Mire? |
|---|---|---|
| `key_share` | **DH** (ECDHE, X25519) | közös titok, előre titkosság |
| `Certificate` + `CertificateVerify` | **RSA** (vagy ECDSA) aláírás | a szerver hitelessége, MITM ellen |
| rekordréteg | **AES**-128/256-GCM (vagy ChaCha20-Poly1305) | bizalmasság és sértetlenség |
| kulcsszármaztatás, Finished | SHA-256/384, HMAC, HKDF | a kézfogás sértetlensége |

A titkosítócsomag neve például `TLS_AES_128_GCM_SHA256`. A TLS 1.2 nevében még a kulcscsere és az aláírás is szerepelt: `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` = ECDHE kulcscsere, RSA-hitelesítés, AES-128-GCM, SHA-256. Ebben a névben egy sorban ott van a tétel mindhárom algoritmusa.

### 4.7. Jelszavak tárolása: hash, nem titkosítás

A Prog4 előadás 16. diája szerint:
- **soha nem tárolunk jelszót nyílt szövegként**,
- **hasheljük és sózzuk**,
- a sót ellenőrzéskor is ismerni kell. Sok könyvtár a sót és a paramétereket egyetlen kódolt értékben tárolja a lenyomattal.

A tétel „jelszó titkosítás” kifejezése tehát pontatlan: a jelszót nem visszafejthetően titkosítjuk, hanem **egyirányú** függvénnyel lenyomatoljuk.

| Követelmény | Miért? | Hogyan? |
|---|---|---|
| **Egyirányú** | Szivárgáskor se lehessen visszakapni a jelszót. | hash, nem AES |
| **Sózott** (*salt*: véletlen, felhasználónként más) | Ugyanaz a jelszó ne adjon ugyanolyan lenyomatot, és ne működjön előre számolt (rainbow) tábla. | a só a lenyomat mellé tárolva, például `$2a$10$<só><hash>` |
| **Lassú, hangolható** | Nyers erővel ne lehessen másodpercenként milliárdot próbálni. | munkafaktor: bcrypt `cost`, PBKDF2 iterációszám, Argon2 memória és idő |
| **Jelszótárolásra tervezett függvény** | Az egyszerű SHA-256 túl gyors erre a célra. | Új alkalmazásban az OWASP első ajánlása az **Argon2id**. A bcrypt főleg meglévő rendszerekben gyakori. |

Kiegészítők:
- **„bors”** (*pepper*): közös titok, nem az adatbázisban tárolva;
- **MFA**;
- **fiókzárolás és rate limit** a sikertelen belépésekre;
- a kiszivárgott jelszavak listájának ellenőrzése.

Spring Securityben: `PasswordEncoderFactories.createDelegatingPasswordEncoder()`. Ez alapból bcryptet használ, és a lenyomat elé írja az algoritmust (`{bcrypt}$2a$10$…`), így később másik algoritmusra lehet migrálni.

### 4.8. Szemléltető Java-példa (JDK 17, beépített JCA/JCE)

A kis számok kizárólag a műveletek követését szolgálják. Éles adatkapcsolathoz a platform TLS-megvalósítását használjuk.

```java
import java.math.BigInteger;
import java.nio.charset.StandardCharsets;
import java.security.*;
import java.security.spec.*;
import java.util.*;
import javax.crypto.*;
import javax.crypto.spec.*;

public class KriptoDemo {
    static final SecureRandom RND = new SecureRandom();

    public static void main(String[] args) throws Exception {
        // ---- 1. „Tankönyvi” RSA kis számokkal (csak a matematika szemléltetésére!)
        BigInteger p = BigInteger.valueOf(61), q = BigInteger.valueOf(53);
        BigInteger n = p.multiply(q);                                         // 3233
        BigInteger fi = p.subtract(BigInteger.ONE).multiply(q.subtract(BigInteger.ONE)); // 3120
        BigInteger e = BigInteger.valueOf(17);                                // lnko(e, fi) = 1
        BigInteger d = e.modInverse(fi);                                      // e·d ≡ 1 (mod fi)
        BigInteger m = BigInteger.valueOf(65);
        BigInteger c = m.modPow(e, n);                                        // titkosítás: c = m^e mod n
        System.out.println("RSA: n=" + n + " fi=" + fi + " d=" + d + " | m=" + m + " -> c=" + c
                + " -> vissza " + c.modPow(d, n));
        BigInteger s = m.modPow(d, n);                                        // aláírás: s = m^d mod n
        System.out.println("RSA-aláírás: s=" + s + ", ellenőrzés s^e mod n = " + s.modPow(e, n));

        // ---- 2. „Tankönyvi” Diffie–Hellman (az örökölt anyag számaival)
        BigInteger P = BigInteger.valueOf(47), g = BigInteger.valueOf(3);
        BigInteger x = BigInteger.valueOf(8), y = BigInteger.valueOf(10);     // Alice és Bob titka
        BigInteger A = g.modPow(x, P), B = g.modPow(y, P);                    // nyilvános értékek
        System.out.println("DH: A=" + A + " B=" + B + " | Alice: B^x=" + B.modPow(x, P)
                + " Bob: A^y=" + A.modPow(y, P));

        // ---- 3. Valódi DH: X25519 (elliptikus görbés, ahogy a TLS 1.3 használja)
        KeyPairGenerator xkpg = KeyPairGenerator.getInstance("X25519");
        KeyPair alice = xkpg.generateKeyPair(), bob = xkpg.generateKeyPair();
        byte[] kA = egyeztet(alice.getPrivate(), bob.getPublic());
        byte[] kB = egyeztet(bob.getPrivate(), alice.getPublic());
        System.out.println("X25519: közös titok " + kA.length * 8 + " bit, egyezik: " + Arrays.equals(kA, kB));

        // ---- 4. AES-256-GCM: titkosítás + sértetlenség (AEAD)
        KeyGenerator kg = KeyGenerator.getInstance("AES");
        kg.init(256);
        SecretKey aesKulcs = kg.generateKey();
        byte[] nonce = new byte[12];
        RND.nextBytes(nonce);                                                 // soha ne ismétlődjön ugyanazzal a kulccsal!
        byte[] nyilt = "Átutalás: 500 Ft Bobnak".getBytes(StandardCharsets.UTF_8);
        Cipher enc = Cipher.getInstance("AES/GCM/NoPadding");
        enc.init(Cipher.ENCRYPT_MODE, aesKulcs, new GCMParameterSpec(128, nonce));
        byte[] rejtett = enc.doFinal(nyilt);
        System.out.println("AES-GCM: " + nyilt.length + " bájt -> " + rejtett.length + " bájt (+16 bájt hitelesítő tag)");
        Cipher dec = Cipher.getInstance("AES/GCM/NoPadding");
        dec.init(Cipher.DECRYPT_MODE, aesKulcs, new GCMParameterSpec(128, nonce));
        System.out.println("  visszafejtve: " + new String(dec.doFinal(rejtett), StandardCharsets.UTF_8));
        rejtett[0] ^= 1;                                                      // egyetlen bit átírása útközben
        try {
            dec.init(Cipher.DECRYPT_MODE, aesKulcs, new GCMParameterSpec(128, nonce));
            dec.doFinal(rejtett);
        } catch (AEADBadTagException ex) {
            System.out.println("  1 bit módosítás után: AEADBadTagException – a manipuláció kiderült");
        }

        // ---- 5. Hibrid titkosítás: az AES-kulcsot RSA-OAEP-pel „csomagoljuk” a címzett nyilvános kulcsával
        KeyPairGenerator rkpg = KeyPairGenerator.getInstance("RSA");
        rkpg.initialize(2048);
        KeyPair rsa = rkpg.generateKeyPair();
        Cipher oaep = Cipher.getInstance("RSA/ECB/OAEPWithSHA-256AndMGF1Padding");
        oaep.init(Cipher.WRAP_MODE, rsa.getPublic());
        byte[] csomagolt = oaep.wrap(aesKulcs);
        oaep.init(Cipher.UNWRAP_MODE, rsa.getPrivate());
        Key kicsomagolt = oaep.unwrap(csomagolt, "AES", Cipher.SECRET_KEY);
        System.out.println("RSA-OAEP: 32 bájtos AES-kulcs -> " + csomagolt.length + " bájt, kicsomagolva egyezik: "
                + Arrays.equals(kicsomagolt.getEncoded(), aesKulcs.getEncoded()));

        // 6. SHA256withRSA itt RSASSA-PKCS1-v1_5 aláírást használ.
        byte[] szerzodes = "Fizetek 500 Ft-ot. Alice".getBytes(StandardCharsets.UTF_8);
        Signature sig = Signature.getInstance("SHA256withRSA");
        sig.initSign(rsa.getPrivate());
        sig.update(szerzodes);
        byte[] alairas = sig.sign();
        sig.initVerify(rsa.getPublic());
        sig.update(szerzodes);
        boolean ok = sig.verify(alairas);
        sig.initVerify(rsa.getPublic());
        sig.update("Fizetek 5000 Ft-ot. Alice".getBytes(StandardCharsets.UTF_8));
        System.out.println("Aláírás (" + alairas.length + " bájt): eredeti -> " + ok + ", módosított szöveg -> " + sig.verify(alairas));

        // ---- 7. Jelszó tárolása: sózott, lassú hash (PBKDF2), NEM titkosítás
        byte[] so1 = new byte[16], so2 = new byte[16];
        RND.nextBytes(so1);
        RND.nextBytes(so2);
        String h1 = pbkdf2("Titok123", so1), h2 = pbkdf2("Titok123", so2);
        System.out.println("PBKDF2 ugyanarra a jelszóra, két sóval: " + h1.substring(0, 16) + "… vs " + h2.substring(0, 16)
                + "… egyezik: " + h1.equals(h2));
        System.out.println("  belépés jó jelszóval: " + pbkdf2("Titok123", so1).equals(h1)
                + ", rosszal: " + pbkdf2("titok123", so1).equals(h1));
    }

    static byte[] egyeztet(PrivateKey sajat, PublicKey masik) throws Exception {
        KeyAgreement ka = KeyAgreement.getInstance("X25519");
        ka.init(sajat);
        ka.doPhase(masik, true);
        return ka.generateSecret();
    }

    static String pbkdf2(String jelszo, byte[] so) throws Exception {
        PBEKeySpec spec = new PBEKeySpec(jelszo.toCharArray(), so, 600_000, 256);   // 600 000 iteráció (OWASP, SHA-256)
        byte[] h = SecretKeyFactory.getInstance("PBKDF2WithHmacSHA256").generateSecret(spec).getEncoded();
        return HexFormat.of().formatHex(h);
    }
}
```

Kimenet (a kulcsok és a sók véletlenek, ezért a hexa értékek futásonként mások):

```
RSA: n=3233 fi=3120 d=2753 | m=65 -> c=2790 -> vissza 65
RSA-aláírás: s=588, ellenőrzés s^e mod n = 65
DH: A=28 B=17 | Alice: B^x=4 Bob: A^y=4
X25519: közös titok 256 bit, egyezik: true
AES-GCM: 25 bájt -> 41 bájt (+16 bájt hitelesítő tag)
  visszafejtve: Átutalás: 500 Ft Bobnak
  1 bit módosítás után: AEADBadTagException – a manipuláció kiderült
RSA-OAEP: 32 bájtos AES-kulcs -> 256 bájt, kicsomagolva egyezik: true
Aláírás (256 bájt): eredeti -> true, módosított szöveg -> false
PBKDF2 ugyanarra a jelszóra, két sóval: 289e27dd8d6a5124… vs fcc57a4f433257e0… egyezik: false
  belépés jó jelszóval: true, rosszal: false
```

---

## 5. Választott szerveroldali rendszer: Spring Security (és összevetésül JAAS)

### 5.1. A hitelesítés útja a Spring Securityben (Prog5 03)

Servlet-alkalmazásban a Spring Security `FilterChainProxy` az **első illeszkedő** `SecurityFilterChain` szűrőit futtatja a kontroller előtt. Ha egyik lánc sem illeszkedik, a kérést ezek a láncok nem védik. A kiválasztott láncon belül külön számít a hozzáférési szabályok sorrendje.

```mermaid
sequenceDiagram
    autonumber
    actor U as Felhasználó
    participant F as Szűrőlánc<br/>(UsernamePassword-<br/>AuthenticationFilter)
    participant AM as Authentication-<br/>Manager
    participant AP as DaoAuthentication-<br/>Provider
    participant UDS as UserDetails-<br/>Service
    participant PE as Password-<br/>Encoder
    participant SC as SecurityContext-<br/>Holder
    U->>F: POST /login (HTTPS)
    F->>AM: authenticate(token)
    AM->>AP: támogató provider
    AP->>UDS: loadUserByUsername
    UDS-->>AP: UserDetails
    AP->>PE: matches(jelszó, hash)
    PE-->>AP: true
    AP-->>AM: hitelesített Authentication
    AM-->>F: hitelesített Authentication
    F->>SC: setAuthentication
    F-->>U: tovább + munkamenet
```

- A **provider cserélhető**: adatbázis (`DaoAuthenticationProvider`), LDAP vagy Active Directory, X.509-tanúsítvány, OAuth 2.0 / OpenID Connect (például Keycloak), SAML 2.0, remember-me.
- Az alkalmazás a felhasználót a `SecurityContextHolder`-ből éri el. Ez szálhoz kötött (`ThreadLocal`), és munkamenetes módban a következő kérésnél a sessionből töltődik vissza.

### 5.2. A jogosultság-ellenőrzés három szintje

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity  // @PreAuthorize és @PostAuthorize alapból aktív
class BiztonsagiKonfig {

    @Bean
    SecurityFilterChain szuroLanc(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth           // 1. URL-szint – az első illeszkedő szabály nyer!
                .requestMatchers("/css/**", "/login").permitAll()
                .requestMatchers(HttpMethod.POST, "/books/*/edit").hasAuthority("Edit_book")
                .requestMatchers(HttpMethod.GET, "/books/**").hasAnyAuthority("Read_book", "Edit_book")
                .requestMatchers("/admin/**").hasRole("ADMIN")       // = ROLE_ADMIN authority
                .anyRequest().denyAll())                             // alapból tiltás
            .formLogin(Customizer.withDefaults());
        // Alapból bekapcsolva: CSRF-védelem (munkamenet-sütis alkalmazásnál maradjon is!),
        // session fixation elleni védelem (belépéskor új munkamenet-azonosító), HSTS fejléc HTTPS-en.
        return http.build();
    }

    @Bean
    PasswordEncoder jelszoKodolo() {
        return PasswordEncoderFactories.createDelegatingPasswordEncoder();   // {bcrypt}…
    }

    @Bean
    UserDetailsService felhasznalok(DataSource ds) {
        return new JdbcUserDetailsManager(ds);           // users + authorities tábla
    }
}

@Service
class KeziratSzolgaltatas {
    @PreAuthorize("hasAuthority('Edit_book') and @hozzaferes.szerkesztheti(authentication, #p0)")
    public void szerkeszt(Long id, String szoveg) { … }

    @PostAuthorize("returnObject != null and (returnObject.szerzo == authentication.name or hasRole('ADMIN'))")
    public Kezirat betolt(Long id) { … }
}
```

| Szint | Mit véd? | Hiba, ha kimarad |
|---|---|---|
| **URL** (`authorizeHttpRequests`) | Útvonal és HTTP-metódus. | Ha az olvasási szabály minden HTTP-metódusra kiterjed, egy írási kérés is átjuthat ezen a rétegen. |
| **Metódus** (`@PreAuthorize`) | Az üzleti műveletet, bárhonnan hívják (REST, ütemező, üzenetsor). | Más belépési ponton (például új API-n) védelem nélkül elérhető. Belső `this.` hívásnál nem hat (self-invocation, SPECALK-09). |
| **Objektum** (tulajdonos-ellenőrzés, ACL) | A konkrét rekordot. | **IDOR**: a `/rendeles/42`-t átírva `/rendeles/43`-ra más adatát látja (OWASP A01). |

**Mi történik szerkesztéskor?** Az URL-szabály a művelethez szükséges jogot ellenőrzi. A szolgáltatás a hívás **előtt** a konkrét kéziratot is vizsgálja. A `#p0` az első argumentum, a kézirat azonosítója. A példában a külön megírandó `hozzaferes` nevű Spring bean az adatbázisból ellenőrzi, hogy a bejelentkezett felhasználó szerkesztheti-e ezt a rekordot. A kliens által beküldött tulajdonosnévre nem hagyatkozhatunk. Ha a tulajdonos időközben változhat, a módosítás feltételében is érvényesítsük a korlátozást, és ellenőrizzük az érintett sorok számát.

**Ellenpróba.** Saját kézirat szerkesztési joggal módosítható. Más kézirata ugyanazzal a joggal, illetve saját kézirat puszta olvasási joggal már a metódus törzse előtt elakad. Az olvasási példában a `@PostAuthorize` a visszatérő objektumot ellenőrzi. Egy már végrehajtott írást nem tesz semmissé.

A `@Secured` használatához külön `securedEnabled = true`, a `@RolesAllowed` használatához `jsr250Enabled = true` kell az `@EnableMethodSecurity` annotáción.

**Állapotmentes API** esetén az egyik lehetőség az aláírt JWT hozzáférési token. A Spring Resource Server JWT-támogatásához a szűrőláncban az `oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()))` beállítást és megfelelően konfigurált `JwtDecoder`-t használunk.
- A megbízható kibocsátóhoz tartozó kulccsal és engedélyezett algoritmussal ellenőrizzük az aláírást. Az `issuer-uri` alapú konfiguráció az `iss` értékét és az időkorlátokat (`exp`, `nbf`) is vizsgálja.
- A célközönséget (`aud`) külön ellenőrizni kell, hogy a token ennek az API-nak szóljon.
- A `scope` vagy `scp` értékeiből alapértelmezésben `SCOPE_` előtagú jogosultságok lesznek. Egyedi szerepkörökhöz és az itt használt `Edit_book` joghoz külön leképezés kell.

Az ilyen, JWS formájú aláírt token tartalma olvasható. A titkosított változat neve JWE. Az aláírás önmagában nem rejti el az adatokat.

### 5.3. Összevetés: Java EE / Jakarta EE – JAAS és deklaratív biztonság (Prog4 11)

A **JAAS** (*Java Authentication and Authorization Service*) a Java része. A hitelesítést konfigurálható modulok végzik. Ha a szükséges modulok rendelkezésre állnak és az azonosítók, szerepek megfeleltetése változatlan, az adatforrás cseréje megoldható az üzleti kód módosítása nélkül. A Jakarta EE konténer szerepkörszabályai külön határozzák meg, ki hívhat egy végpontot vagy metódust.

```mermaid
flowchart LR
    APP["Alkalmazás"] -- "login()" --> LC["LoginContext<br/>(JAAS-konfiguráció alapján)"]
    LC -- "initialize, login,<br/>commit / abort" --> LM["LoginModule<br/>Kerberos / Database / LDAP"]
    LM -- "handle(callbacks)" --> CB["CallbackHandler<br/>név + jelszó bekérése"]
    LM -- "commit: Principal-ok" --> SUB["Subject<br/>(a hitelesített alany<br/>és szerepkörei)"]
```

- A `LoginModule` **kétfázisú**: a `login()` ellenőriz, a `commit()` a sikeres eredményt `Principal`-okként a `Subject`-be teszi, hiba esetén az `abort()` takarít.
- Webalkalmazásban a konténer végzi a hitelesítést:
  - **BASIC** vagy **DIGEST** (RFC 2617; a böngésző kéri be),
  - **FORM**: `POST /j_security_check` a `j_username` és `j_password` mezőkkel,
  - **CLIENT-CERT** (X.509).
- A jogosultságot deklaratívan adjuk meg:

```xml
<!-- web.xml -->
<security-constraint>
    <web-resource-collection>
        <web-resource-name>Szerkesztés</web-resource-name>
        <url-pattern>/edit/*</url-pattern>
        <http-method>POST</http-method>
    </web-resource-collection>
    <auth-constraint><role-name>szerkeszto</role-name></auth-constraint>
    <user-data-constraint><transport-guarantee>CONFIDENTIAL</transport-guarantee></user-data-constraint> <!-- HTTPS -->
</security-constraint>
<login-config>
    <auth-method>FORM</auth-method>
    <form-login-config>
        <form-login-page>/login.jsp</form-login-page>
        <form-error-page>/hiba.jsp</form-error-page>
    </form-login-config>
</login-config>
<security-role><role-name>szerkeszto</role-name></security-role>
```

```java
@Stateless
@RolesAllowed("szerkeszto")                       // Jakarta EE metódusszintű jogosultság
public class KeziratBean {
    @Resource SessionContext ctx;
    public void szerkeszt(long id) {
        String ki = ctx.getCallerPrincipal().getName();     // programozott ellenőrzés is lehetséges
        if (!ctx.isCallerInRole("szerkeszto")) throw new EJBAccessException();
    }
}
```

| | **Spring Security** | **Jakarta EE (JAAS, Jakarta Security)** | **Oracle-adatbázis** |
|---|---|---|---|
| Hitelesítés | szűrőlánc, `AuthenticationProvider` (DB, LDAP, OAuth2/OIDC, SAML) | konténer + `LoginModule` / `IdentityStore` | `CREATE USER … IDENTIFIED BY`, külső (OS, LDAP, Kerberos) |
| Szerepkör | `GrantedAuthority`, `ROLE_` előtag | `<security-role>`, csoport → szerepkör leképezés | `CREATE ROLE`, `GRANT role TO user` |
| URL-szint | `authorizeHttpRequests` | `<security-constraint>` | – |
| Metódusszint | `@PreAuthorize`, `@Secured`, `@RolesAllowed` | `@RolesAllowed`, `@PermitAll`, `@DenyAll` | `GRANT EXECUTE ON eljaras` |
| Adat- és sorszint | `@PostAuthorize`, `@PostFilter`, ACL | programozott | **VPD**, nézetek, Label Security |
| SSO | OAuth2 Login, Keycloak, SAML | OpenID Connect (Jakarta Security 3) | – |

**SSO és OTP** (Prog4 19–20. dia):
- **Single Sign-On:** egy bejelentkezés több alkalmazáshoz, például Google- vagy Facebook-fiókkal, vagy állami ügyfélkapuval (KAÜ). Protokolljai OpenID Connect, SAML és Kerberos.
- **Egyszer használatos jelszó (OTP):** SMS, e-mail, hardveres token (RSA SecurID), mobilalkalmazás (TOTP, RFC 6238). Csak akkor jelent második faktort, ha a másik hitelesítési tényezőtől független, eltérő típusú bizonyítékot ad.

---

## 6. Gyakori tévedések

1. **„Az RSA-t 1976-ban fejlesztették ki.”** (örökölt anyag) 1977-ben alkották meg, 1978-ban jelent meg. 1976 a Diffie–Hellman éve.
2. **„A DH-nál g prímszám, n pedig relatív prím hozzá.”** (örökölt anyag) A **modulus** ($p$) prím, a $g$ generátor. A számpélda (47, 3, 8, 10 → 28, 17, 4) ettől még helyes.
3. **„A DH azonosítja a másik felet.”** A kulcsegyeztetés mellé hitelesítés is kell, például a kézfogás aláírása ellenőrzött tanúsítvánnyal.
4. **„A privát kulcs általában 1024 bit.”** A kulcsméretet az algoritmussal együtt kell megadni. A példában a 2048 bit az RSA-modulus mérete. Az X25519 kulcsegyeztetésnél más a kulcs formátuma és szerepe.
5. **„Jelszó titkosítás.”** A jelszót nem titkosítjuk, mert ami titkosítva van, az kulccsal visszafejthető. Sózott, lassú hash kell: bcrypt, Argon2id, PBKDF2. Sima SHA-256 vagy MD5 nem elég.
6. **„Az aláírás titkosítás a titkos kulccsal.”** Az aláírás hitelességet és sértetlenséget igazol. Az RSA-PSS és a Java-példában szereplő `SHA256withRSA` különböző aláírási sémák.
7. **„A tárolt eljárás megvéd az SQL injectiontől.”** Csak akkor, ha belül sem fűz össze dinamikus SQL-t (`EXECUTE IMMEDIATE … USING`).
8. **„Elég kiszűrni a veszélyes karaktereket (feketelista).”** Megkerülhető kódolással, és jogos adatot is ront (O'Brien). Az elsődleges védelem a paraméterezett lekérdezés, a feketelista legfeljebb észlelésre jó.
9. **„Az ORM automatikusan véd.”** Csak paraméterekkel. Az összefűzött JPQL vagy natív lekérdezés ugyanúgy sebezhető.
10. **„Ha a gomb nem látszik, a művelet védett.”** A kliens nem megbízható: a szervernek minden kérésnél ellenőriznie kell (teljes ellenőrzés), objektumszinten is (IDOR).
11. **„A 401 azt jelenti, hogy nincs jogod.”** A 401 érvényes hitelesítést kér. A jogosultság hiánya tipikusan 403-at eredményez.
12. **„A HTTPS elég, minden más mellékes.”** A TLS csak a szállítást védi. Az injection, a hibás jogosultság és a gyenge jelszótárolás ellen nem véd.
13. **„A JWT titkosítja a benne lévő adatokat.”** Az alapeset (JWS) csak aláírt, Base64URL-kódolt, bárki elolvassa.
14. **„AES-ECB is AES, tehát biztonságos.”** Az ECB mintákat szivárogtat. AEAD módot (GCM) kell használni egyedi nonce-szal.
15. **„Az Oracle-ben DENY utasítással tilthatunk jogot.”** (Adatb2 3. óra) `DENY` az SQL Serverben van. Oracle-ben jogot csak `REVOKE`-kal lehet elvenni, tiltást pedig nézettel, VPD-vel vagy egyszerűen a jog meg nem adásával érünk el.
16. **„Jogot adunk közvetlenül a felhasználónak.”** A FUSZEMAT szerint soha: szerepkörön keresztül, mert a felhasználó bármikor távozhat vagy munkakört válthat.

---

## Szóbeli próba

- **Mi a különbség a hitelesítés és a jogosultság-ellenőrzés között?** A hitelesítés azt bizonyítja, ki vagy (jelszó, tanúsítvány, MFA). A jogosultság azt dönti el, mit tehetsz (szerepkör, engedély, tulajdonjog). HTTP API-nál jellemzően 401, illetve 403 jelzi a kétféle hibát.
- **Sorolja fel rétegenként a védelmet!**
  - kliensoldalon a gombok megjelenítésével segítjük a használatot, a döntést a szerver hozza meg,
  - hálózat: TLS, tűzfal, WAF;
  - web/API: hitelesítés és URL-szabályok;
  - üzleti logika: metódus- és objektumszint;
  - adatelérés: paraméterezett SQL, legkisebb jogú fiók;
  - adatbázis: `GRANT`, szerepkör, VPD, titkosítás, audit;
  - mindenhol: naplózás.
- **Mi a legkisebb jogosultság elve egy példán?** A riportkészítő DB-fiók csak a szükséges nézetet olvashatja. Sem az alaptáblához, sem a sémamódosításhoz nem kap jogot.
- **Mi az SQL injection, és mi az elsődleges védelem?** A bemenet SQL-kódként értelmeződik, mert összefűzzük. Paraméterezett lekérdezés: rögzített szerkezetű utasításhoz adatot kötünk. Ahol nem lehet paraméter (oszlopnév), ott fehérlista.
- **Mutasson egy támadó bemenetet!** Egy összefűzött `WHERE cim = '…'` feltételben az `x' OR '1'='1` mindig igaz feltételt ad, és minden sor visszajön. Paraméterként ugyanez csak egy nem létező cím.
- **Miért különbözik a név és a rendezési oszlop kezelése?** Az `O'Brien` név kötött adat. A rendezési oszlop SQL-azonosító, ezért előre megadott oszlopok közül választunk.
- **Miért hibrid a TLS?** Az aszimmetrikus művelet lassú, de kulcscserére és hitelesítésre kell. A tömeges adatot gyors szimmetrikus AES-GCM titkosítja.
- **Mire való a TLS-ben a DH, az RSA és az AES?** (EC)DHE: közös titok, előre titkossággal. RSA (vagy ECDSA): a szerver aláírja a kézfogást, a tanúsítványt a CA írta alá. AES-GCM: a forgalom titkosítása és sértetlensége.
- **Hogyan kér tanúsítványt egy webszolgáltatás?** Kulcspárt generál, a nyilvános kulcsból és a domainnévből CSR-t készít, a CA ellenőrzi a domaint, majd aláírt X.509 tanúsítványt ad. Ezt a szerver a titkos kulcsával együtt használja, a böngésző pedig a láncot a gyökér-CA-ig ellenőrzi.
- **Miért kell a DH mellé hitelesítés?** Nélküle egy közbeékelődő mindkét féllel külön kulcsot egyeztet, és mindent elolvas.
- **Hogyan tárolja a jelszavakat?** Sózott, lassú, egyirányú hash-sel (bcrypt vagy Argon2id), soha nem nyíltan és nem visszafejthető titkosítással. Belépéskor újra lenyomatoljuk a beírt jelszót, és összevetjük a tárolttal.
- **Mutassa be a Spring Security működését!**
  - A szűrőlánc kiolvassa a hitelesítési adatot.
  - `AuthenticationManager` → `Provider` → `UserDetailsService` + `PasswordEncoder` → hitelesített `Authentication` a `SecurityContext`-ben.
  - A jogosultságot URL-szinten (`authorizeHttpRequests`), metódusszinten (`@PreAuthorize`) és objektumszinten (tulajdonos-ellenőrzés) vizsgálja.
- **Mi a FUSZEMAT?** Funkció–szerepkör mátrix: a felhasználó szerepkört kap, a szerepkör engedélyeket, az engedély véd egy funkciót. Ebben a modellben szerepkörön át kap jogot a felhasználó.
- **Mi a JAAS előnye?** A hitelesítést a program konfigurálható modulokra bízhatja. A `LoginContext` a `LoginModule` modulokat két fázisban hívja meg (`login`, majd `commit` vagy `abort`). Siker esetén a `Subject` tartalmazza az azonosított személyhez tartozó azonosítókat.

---

## Források

- [Hivatalos tételsor](../../README.md#specalk), `spec-alk-2022-hu-221024020330.pdf`, SPECALK-2022-10. Összevetéshez `SPECALK_10.pdf`, 1–5. o.
- `11_jaas.pdf`, 3., 7–18. és 22. dia (szerepkörök, JAAS, jelszavak, aláírás), `10_db.pdf`, 16. o. (SQL injection), `03_oracle_adatbazis_3_ora.pdf`, 10–15. o. (jogok és szerepek), `03_spring_secu.pdf`, 2–3. és 10–13. o. (Spring Security).
- [Spring Security – HTTP-szabályok](https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html), [metódusvédelem](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html), [JWT ellenőrzése és jogosultságok](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html).
- [OWASP – paraméterezés és engedélyezett oszlopok](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html), [jelszótárolás](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html).
- [RFC 9110, 15.5.2 és 15.5.4 – HTTP](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.2), [RFC 8446, 2. és 4. fejezet – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html#section-2), [JDK 17 – keytool](https://docs.oracle.com/en/java/javase/17/docs/specs/man/keytool.html).
