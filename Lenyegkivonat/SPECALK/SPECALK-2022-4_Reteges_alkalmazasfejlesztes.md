# SPECALK-2022-4 – Réteges alkalmazásfejlesztés (lényegkivonat)

> Ismertesse a réteges alkalmazás fejlesztés lényegét, sorolja fel annak előnyét, milyen rétegeket tud megkülönböztetni, melyiknek mi a feladata?
> - Prezentálja egy példa alkalmazás felépítését.

## 1. A réteges fejlesztés lényege

Az alkalmazást **azonos jellegű felelősségek szerinti logikai csoportokra (rétegekre)** bontjuk. Minden réteg meghatározott műveleteket (interfészt) kínál a felette lévőnek, és csak az alatta lévőt hívja. Így egy réteg belső megvalósítása a többi érintése nélkül változtatható.

**Réteg (layer) ≠ telepítési szint (tier).** A réteg logikai felelősségi egység, a tier futtatási egység (gép, folyamat). Egy alkalmazásszerveren több réteg is futhat egy folyamatban, egyszerű metódushívással.

Tipikus felépítés: kliens (böngésző) – alkalmazásszerver (rétegek) – adatbázis-szerver.

```mermaid
flowchart LR
    subgraph T1["Kliens"]
        BR["Böngésző"]
    end
    subgraph T2["Alkalmazásszerver"]
        direction TB
        P["Megjelenítési réteg<br/>Controller / nézet"] --> B["Üzleti réteg<br/>Service"]
        B --> D["Adatelérési réteg<br/>Repository"]
    end
    subgraph T3["Adatbázis-szerver"]
        DB[("Adatbázis")]
    end
    BR -- "HTTP" --> P
    D -- "JDBC / SQL" --> DB
```

## 2. Rétegek és feladataik

| Réteg | Feladat |
|---|---|
| **Megjelenítési (prezentációs)** | Kapcsolat a felhasználóval: űrlap, lista, HTTP-kérés fogadása, formai ellenőrzés, eredmény vagy hiba megjelenítése. |
| **Üzleti logikai** | A műveletek jelentése és szabályai: felhasználási esetek levezénylése, üzleti szabályok és jogosultság érvényesítése, tranzakcióhatár. |
| **Adatelérési (perzisztencia)** | Adatok keresése, mentése, törlése; az SQL / ORM elrejtése egységes műveletek (repository, DAO) mögé. |

További, gyakran megkülönböztetett rétegek:

- **integrációs / szolgáltatási réteg (middleware):** REST- vagy SOAP-végpont, üzenetsor más rendszerek felé, vagy külső rendszerek hívása;
- **domainréteg:** entitások és üzleti szabályok a szolgáltatásoktól külön;
- **erőforrás- / infrastruktúra-réteg:** adatbázis, fájltár, e-mail, külső API.

Alapszabályok: üzleti logika nem kerül a megjelenítésbe; a kliensoldali ellenőrzés csak kényelem, a szerver újra ellenőriz; az adatbázist nem ajánljuk ki közvetlenül a kliensnek.

## 3. Előnyök

| Előny | Miért? |
|---|---|
| Karbantarthatóság | Egy változás hatása egy rétegre korlátozódik, könnyen megtalálható. |
| Újrafelhasználhatóság | Ugyanazt a szolgáltatást több felület (web, mobil, másik rendszer) is hívhatja. |
| Tesztelhetőség | A rétegek külön tesztelhetők, az alsó réteg helyettesíthető (mock, memóriabeli tároló). |
| Cserélhetőség | Az interfész mögötti megvalósítás (pl. tárolási technológia) cserélhető a felső rétegek módosítása nélkül. |
| Skálázhatóság | Az állapotmentes rétegek több példányban futhatnak terheléselosztó mögött. |
| Biztonság | Az adatbázis és a bizalmas adat a szerveren marad, a kliens csak ellenőrzött műveleteken át ér hozzá. |
| Párhuzamos fejlesztés | Az interfészben megállapodva a rétegek külön csapattal készülhetnek. |

Ára: több osztály és adatátadás (DTO ↔ entitás), elosztott szinteknél hálózati késés.

## 4. Példa alkalmazás: könyvtári rendszer (Spring Boot)

Csomagszerkezet:

```text
hu.pte.konyvtar
├── web          BookController, BookDto          ← megjelenítés / REST API
├── service      BookService, BookServiceImpl     ← üzleti réteg
├── repository   BookRepository                   ← adatelérés
└── domain       Book (@Entity)                   ← domainmodell
```

```java
@RestController @RequestMapping("/api/books")
public class BookController {
    private final BookService service;
    public BookController(BookService service) { this.service = service; }

    @PostMapping
    public ResponseEntity<BookDto> create(@Valid @RequestBody CreateBook dto) {   // formai ellenőrzés
        BookDto saved = service.save(dto);
        return ResponseEntity.created(URI.create("/api/books/" + saved.id())).body(saved);
    }
}

@Service
public class BookServiceImpl implements BookService {
    private final BookRepository repo;
    public BookServiceImpl(BookRepository repo) { this.repo = repo; }

    @Transactional @PreAuthorize("hasRole('MANAGE')")      // tranzakció és jogosultság
    public BookDto save(CreateBook dto) {
        if (repo.existsByIsbn(dto.isbn()))                  // üzleti szabály
            throw new DuplicateIsbnException(dto.isbn());
        Book saved = repo.save(new Book(dto.title(), dto.isbn()));
        return new BookDto(saved.getId(), saved.getTitle(), saved.getIsbn());
    }
}

public interface BookRepository extends JpaRepository<Book, Long> {
    boolean existsByIsbn(String isbn);
}
```

**Egy kérés útja (új könyv mentése):**

1. A kliens `POST /api/books` kérést küld JSON-nel.
2. A **controller** formailag ellenőrzi (hiányzó cím → 400), majd hívja a szolgáltatást.
3. A **szolgáltatás** ellenőrzi a jogosultságot (→ 403) és az üzleti szabályt (létező ISBN → 409), tranzakciót nyit.
4. A **repository** elvégzi a lekérdezést és az INSERT-et az adatbázisban.
5. A válasz visszafelé halad: `201 Created` + a mentett könyv DTO-ja.

A felső réteg mindig interfésztől (`BookService`, `BookRepository`) függ, a konkrét megvalósítást a Spring köti be – ezért cserélhető például egy memóriabeli tárolóra teszteléskor.

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SPECALK-2022-4 – Réteges alkalmazásfejlesztés](../../SPECALK/SPECALK-04/SPECALK-2022-4_Reteges_alkalmazasfejlesztes.md)

- Az architektúrák fejlődése (1, 2, 3, n szint, mikroszolgáltatások); a Prog4 négyelemes ábrája.
- Alkalmazási szolgáltatás és domainmodell szétválasztása; szigorú réteghatár betartatása.
- Keresztmetszeti szempontok: proxy, `@Transactional` és `REQUIRED`, self-invocation, `@ControllerAdvice`, webes munkamenet vs. connection pool.
- Entitás, DTO, nézetmodell; szigorú és laza rétegezés, függőséginverzió ábrával, hexagonális és clean architecture.
- Előnyök részletes indoklása és korlátai.
- MVC, MVP, MVVM összevetése; Java EE Model 2; Spring MVC (DispatcherServlet, ViewResolver).
- A Prog5 Vaadin-es könyvmentés lépései (Binder, `@PreAuthorize`, memóriabeli repository, `@Qualifier`).
- REST-változat sorrendi ábrával, egyidejű kérések és UNIQUE, hibák rétegenként, visszagörgetési szabályok, rétegenkénti tesztek (`@WebMvcTest`, `@DataJpaTest`, `@SpringBootTest`).
- A Prog4 nagyvállalati szemszöge: öt elválasztási szabály, front-end/back-end/middleware, DataSource, JNDI, JAAS, JAX-WS/JAX-RS, Tomcat vs. WildFly, környezetek (DEV → PROD), batch, adatbázis-verziókezelés.
- Feleletvázlat, ellenőrző kérdések, gyakori tévedések.
