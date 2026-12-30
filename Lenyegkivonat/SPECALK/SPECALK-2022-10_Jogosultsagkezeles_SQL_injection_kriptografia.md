# SPECALK-2022-10 – Jogosultságkezelés, SQL injection, kriptográfia (lényegkivonat)

> Ismertesse a jogosultságkezelési biztonsági elveket rétegenként szoftverfejlesztés kapcsán!
> - Ismertesse a SQL injection lényegét, milyen módszereket ismer ennek elkerülésére?
> - Ismertesse a hálózati adatbiztonság kihívásait és megoldásukat az alkalmazás fejlesztés viszonylatában. Mutassa be az AES, RSA, DH algoritmusok felhasználását, példákon keresztül, pl. webes szolgáltatáshoz tanúsítvány kérés, jelszó titkosítás, stb.
> - Mutassa be egy választott szerver oldali rendszerrel a jogosultság kezelést.

## 1. Jogosultságkezelési elvek rétegenként

**Alapfogalmak:** **hitelesítés** (authentication – ki vagy? jelszó, tanúsítvány, MFA) és **jogosultság-ellenőrzés** (authorization – mit tehetsz?). Védendő tulajdonságok (CIA): bizalmasság, sértetlenség, rendelkezésre állás.

**Biztonsági elvek:**

- **Legkisebb jogosultság:** mindenki csak a feladatához szükséges jogot kapja.
- **Mélységi védelem:** több, egymástól független védelmi réteg.
- **Alapból tiltás:** ami nincs engedve, tilos.
- **Teljes ellenőrzés:** minden hozzáférést a szerver ellenőriz, nem csak a felület.
- **Ne bízz a kliensben:** minden bemenet a szerveren is ellenőrizendő.
- **Feladatok szétválasztása** (négy szem elve), **nyílt tervezés** (szabványos algoritmusok).

**Szerepköralapú modell (RBAC, FUSZEMAT):** felhasználó → szerepkör → engedély → funkció. Jogot szerepkörön át adunk, nem közvetlenül a felhasználónak.

```mermaid
flowchart LR
    K["Kliens<br/>csak kényelem"] --> H["Hálózat<br/>TLS, tűzfal, WAF"] --> W["Web / API<br/>hitelesítés, URL-szabályok"] --> S["Üzleti logika<br/>metódus- és objektumszint"] --> D["Adatelérés<br/>paraméterezett SQL"] --> DB["Adatbázis<br/>GRANT, ROLE, audit"]
```

| Réteg | Feladat, eszköz |
|---|---|
| **Kliens** | Nem megbízható: a gomb elrejtése csak kényelem; XSS elleni kimeneti kódolás, biztonságos sütik, CSRF-token. |
| **Hálózat** | TLS (HTTPS), tűzfal, DMZ, WAF, rate limiting. |
| **Web / API** | Hitelesítés (session, JWT, OAuth 2.0 / OIDC), URL- és HTTP-metódus-szintű szabályok, alapból tiltás. |
| **Üzleti logika** | Metódusszintű jog (`@PreAuthorize`) és **objektumszintű** ellenőrzés (csak a saját rekord – IDOR ellen). |
| **Adatelérés** | Paraméterezett lekérdezés, saját legkisebb jogú DB-fiók, a kapcsolódási adat nincs a kódban. |
| **Adatbázis** | `GRANT`/`REVOKE`, `CREATE ROLE`, nézetek, sorszintű védelem (Oracle VPD), titkosítás, audit. |
| **Átszövő** | Naplózás (jelszó, token nélkül), frissítések, titkok tárolása (vault). |

## 2. SQL injection és elkerülése

**Lényeg:** az alkalmazás a felhasználói bemenetet **szövegként összefűzi** az SQL-utasítással, így a bemenet **kódként** értelmeződik, és megváltoztatja a lekérdezés jelentését. Következmény: belépés jelszó nélkül, adatlopás, módosítás, törlés.

```text
"SELECT * FROM konyv WHERE cim = '" + cim + "'"
bemenet:  x' OR '1'='1
eredmény: SELECT * FROM konyv WHERE cim = 'x' OR '1'='1'   → minden sor
bemenet:  ALEX CARR'); DROP TABLE BACKERS;   → hozzáfűzött második utasítás
          (ha a meghajtó több utasítást is végrehajt)
```

**Védekezés:**

| Módszer | Lényeg |
|---|---|
| **Paraméterezett lekérdezés** (prepared statement) | **Elsődleges védelem:** rögzített SQL-szerkezet, a `?` helyére csak adat kerül. |
| **ORM / JPA paraméterekkel, Criteria API** | Csak ha a JPQL-t sem fűzzük össze (`:cim` paraméter). |
| **Fehérlistás validáció, típusellenőrzés** | Ahol nem lehet paraméter (oszlopnév, ASC/DESC), csak engedélyezett érték. |
| **Tárolt eljárás** | Csak ha belül sem fűz össze dinamikus SQL-t (`EXECUTE IMMEDIATE … USING`). |
| **Legkisebb jogú DB-fiók** | Korlátozza a kárt (nincs DDL, más séma). |
| **Escape, WAF, tesztelés** | Kiegészítő: DB saját escape-függvénye, WAF, kódáttekintés, `sqlmap`, penetrációs teszt. |

```java
try (PreparedStatement ps = conn.prepareStatement("SELECT cim FROM konyv WHERE cim = ?")) {
    ps.setString(1, cim);              // adat, nem kód
    ResultSet rs = ps.executeQuery();
}
```

## 3. Hálózati adatbiztonság: kihívások és megoldások

| Kihívás | Megoldás | Algoritmus |
|---|---|---|
| Lehallgatás | Titkosítás | **AES** (GCM) |
| Módosítás útközben | MAC, AEAD, aláírás | HMAC, AES-GCM tag |
| Megszemélyesítés, közbeékelődés (MITM) | Tanúsítvány, digitális aláírás | **RSA**, ECDSA, X.509 PKI |
| Kulcselosztás | Kulcscsere | **Diffie–Hellman** (ECDHE) |
| Visszajátszás | Sorszám, nonce, lejárat | – |
| Letagadás | Digitális aláírás | RSA |
| Ellopott jelszóadatbázis | Sózott, lassú hash | bcrypt, Argon2id, PBKDF2 |

Fejlesztőként: mindenhol HTTPS, kész szabványos kriptokönyvtár (JCA/JCE, Spring Security Crypto), a kulcsok keystore-ban / vaultban, nem a kódban.

### AES – szimmetrikus titkosítás

- Egy **közös titkos kulcs** titkosít és fejt vissza; gyors, nagy adatmennyiséghez.
- Blokktitkosító: 128 bites blokk, 128/192/256 bites kulcs (10/12/14 kör: SubBytes, ShiftRows, MixColumns, AddRoundKey).
- Üzemmód kell: **GCM** (titkosítás + sértetlenség, egyedi nonce); ECB soha.
- **Felhasználás:** a TLS-forgalom titkosítása, adatbázis- és lemeztitkosítás (Oracle TDE, BitLocker), érzékeny mezők titkosítása, WPA2/3.

### RSA – aszimmetrikus titkosítás és aláírás

- **Kulcspár:** nyilvános és titkos kulcs (Rivest, Shamir, Adleman, 1977); a biztonság a nagy számok prímtényezős felbontásának nehézségén alapul.
- Kulcsgenerálás: $n = p \cdot q$, $\varphi(n) = (p-1)(q-1)$, $\gcd(e, \varphi(n)) = 1$, $d = e^{-1} \bmod \varphi(n)$; nyilvános $(e, n)$, titkos $(d, n)$.
- Titkosítás a címzett nyilvános kulcsával: $c = m^e \bmod n$, visszafejtés: $m = c^d \bmod n$.
- Aláírás a küldő titkos kulcsával: $s = h(m)^d \bmod n$, ellenőrzés: $s^e \bmod n = h(m)$.
- Példa: $p = 61$, $q = 53$ → $n = 3233$, $e = 17$, $d = 2753$; $m = 65$ → $c = 2790$ → vissza 65.
- A gyakorlatban paddinggal (OAEP, PSS), legalább 2048 bites kulccsal.
- **Felhasználás:** tanúsítványok aláírása (CA), TLS-kézfogás hitelesítése, JWT (`RS256`), kódaláírás, AES-kulcs „csomagolása”.

### Diffie–Hellman – kulcscsere

- Két fél **nyilvános csatornán közös titkot** hoz létre anélkül, hogy azt átküldenék (1976). Nem titkosít, és önmagában nem hitelesít (ezért kell mellé aláírás/tanúsítvány).
- Nyilvános: $p$ prím és $g$ generátor. Alice: $A = g^x \bmod p$, Bob: $B = g^y \bmod p$, közös kulcs: $K = B^x = A^y = g^{xy} \bmod p$.
- Példa: $p = 47$, $g = 3$, $x = 8$, $y = 10$ → $A = 28$, $B = 17$, $K = 4$.
- Efemer változat (ECDHE) → **előre titkosság**: a szerverkulcs későbbi ellopása sem fejti vissza a régi forgalmat.
- **Felhasználás:** TLS 1.3 kulcscsere, SSH, IPsec, VPN (WireGuard).

### Példa: HTTPS-tanúsítvány kérése és a TLS

1. A szerver **kulcspárt** generál (RSA-2048 vagy EC); a titkos kulcs a szerveren marad.
2. **CSR**-t (tanúsítványkérést) készít: nyilvános kulcs + domainnév, saját titkos kulccsal aláírva.
3. A **CA** ellenőrzi a domaint, majd kiadja az **X.509 tanúsítványt**, a saját titkos kulcsával aláírva (RSA).
4. A böngésző a láncot a megbízható gyökér-CA-ig ellenőrzi.

```bash
keytool -genkeypair -alias web -keyalg RSA -keysize 2048 -dname "CN=konyvtar.example.hu" -keystore web.p12 -storetype PKCS12
keytool -certreq -alias web -keystore web.p12 -file web.csr
```

A TLS-kapcsolatban a három algoritmus együtt dolgozik (hibrid megoldás): **ECDHE** a közös kulcsért, **RSA**-aláírás a szerver hitelességéért, **AES-GCM** a forgalom titkosításáért (pl. `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`).

### Példa: jelszó tárolása

A jelszót **nem titkosítjuk** (az visszafejthető lenne), hanem **egyirányú, sózott, lassú hash**-sel tároljuk: bcrypt, Argon2id, PBKDF2. A só felhasználónként véletlen (rainbow tábla ellen), a munkafaktor lassítja a nyers erős próbálgatást. Belépéskor a beírt jelszót újra lenyomatoljuk és összevetjük. Springben: `PasswordEncoderFactories.createDelegatingPasswordEncoder()` → `{bcrypt}$2a$10$…`.

## 4. Jogosultságkezelés egy szerveroldali rendszerben: Spring Security

**Hitelesítés:** a kérés a **szűrőláncon** halad át a kontroller előtt. Bejelentkezéskor: `AuthenticationManager` → `AuthenticationProvider` → `UserDetailsService` (felhasználó betöltése) + `PasswordEncoder` (hash-összevetés) → a hitelesített `Authentication` a `SecurityContext`-be kerül. A provider cserélhető (adatbázis, LDAP, OAuth2/OIDC, SAML).

**Jogosultság három szinten:**

```java
@Configuration @EnableWebSecurity @EnableMethodSecurity
class BiztonsagiKonfig {
    @Bean
    SecurityFilterChain szuroLanc(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(auth -> auth                       // 1. URL-szint
                .requestMatchers("/login", "/css/**").permitAll()
                .requestMatchers(HttpMethod.GET, "/books/**").hasAnyAuthority("Read_book", "Edit_book")
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().denyAll())                              // alapból tiltás
            .formLogin(Customizer.withDefaults());
        return http.build();
    }
    @Bean PasswordEncoder jelszoKodolo() { return PasswordEncoderFactories.createDelegatingPasswordEncoder(); }
}

@Service
class KeziratSzolgaltatas {
    @PreAuthorize("hasAuthority('Edit_book') and @hozzaferes.szerkesztheti(authentication, #p0)")  // 2–3. metódus- és objektumszint
    public void szerkeszt(Long id, String szoveg) { … }
}
```

| Szint | Mit véd? |
|---|---|
| **URL** (`authorizeHttpRequests`) | Útvonal és HTTP-metódus. |
| **Metódus** (`@PreAuthorize`, `@Secured`, `@RolesAllowed`) | Az üzleti műveletet, bármelyik belépési pontról. |
| **Objektum** (tulajdonos-ellenőrzés, ACL, `@PostAuthorize`) | A konkrét rekordot (IDOR ellen). |

Beépített védelmek: CSRF-token, session fixation elleni védelem, biztonsági fejlécek. Állapotmentes API-nál JWT erőforrás-szerver (`oauth2ResourceServer`). Hibakódok: 401 – nincs érvényes hitelesítés, 403 – nincs jog.

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SPECALK-2022-10 – Jogosultságkezelés rétegenként, SQL injection, AES/RSA/DH, szerveroldali jogosultságkezelés](../../SPECALK/SPECALK-10/SPECALK-2022-10_Jogosultsagkezeles_SQL_injection_kriptografia.md)

- Azonosítás–hitelesítés–jogosultság–elszámoltathatóság (AAA), 401 vs. 403, MFA; Saltzer–Schroeder elvek teljes táblázata (zéró bizalom, biztonságos alapbeállítás).
- Jogosultsági modellek (DAC, MAC, RBAC, ABAC, ACL); FUSZEMAT ábrával.
- Rétegenkénti táblázat részletesen, OWASP Top 10; Oracle-réteg: rendszer- és objektumjog, szerepkörök, `WITH GRANT/ADMIN OPTION`, nézet, VPD, definer's rights.
- SQL injection: az előadás példái (`1 OR 1=1`, `DROP TABLE`), in-band / blind / out-of-band / second-order típusok, futtatott SQLite-példa fehérlistás rendezéssel, kódpéldák (JdbcTemplate, JPA, Criteria, Spring Data).
- Szimmetrikus vs. aszimmetrikus összevetés; AES üzemmódok (ECB, CBC, CTR, GCM); a tankönyvi RSA gyengeségei; DH szekvenciadiagram, részcsoport-megjegyzés, ECDH/X25519.
- Tanúsítványkérés szekvenciadiagramja (ACME), keytool importálás és Spring Boot HTTPS-beállítás; TLS 1.3 kézfogás lépésenként és algoritmus-táblázata.
- Jelszótárolás követelményei, bors, fiókzárolás; futtatott JCA/JCE demó (RSA, DH, X25519, AES-GCM manipulációval, RSA-OAEP, aláírás, PBKDF2).
- Spring Security hitelesítési szekvenciadiagram, `@PostAuthorize`, JWT-ellenőrzés részletei; JAAS (LoginContext, LoginModule, Subject), `web.xml` security-constraint, `@RolesAllowed`; Spring Security / Jakarta EE / Oracle összevetés; SSO és OTP.
- Gyakori tévedések, szóbeli próba.
