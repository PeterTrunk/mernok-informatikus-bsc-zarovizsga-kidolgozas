# SPECALK-2022-4 – Réteges alkalmazásfejlesztés

**Hivatalos követelmény**

> Ismertesse a réteges alkalmazás fejlesztés lényegét, sorolja fel annak előnyét, milyen rétegeket tud megkülönböztetni, melyiknek mi a feladata?  
> Prezentálja egy példa alkalmazás felépítését.

**A felelet váza:**

1. réteg és telepítési szint: definíciók, az architektúrák fejlődése (1, 2, 3, n szint), ábrán;
2. a három alapréteg és feladataik, a további rétegek és a keresztmetszeti szempontok;
3. a rétegek közti adatátadás (DTO, entitás) és a függőségek iránya;
4. előnyök, költségek;
5. MVC és rokonai (MVP, MVVM), a Java EE Model 2 és a Spring MVC;
6. példa: a könyvmentés a Prog5 Vaadin-alkalmazásban, majd ugyanez Spring Boot REST-tel, sorrendi ábrával és rétegenkénti tesztekkel.

## 1. Mit jelent a réteges felépítés?

**A réteg az alkalmazás azonos jellegű felelősségeket ellátó részeinek logikai csoportja.** Réteges tervezéskor megkülönböztetjük például a felhasználóval való kapcsolattartást, az üzleti döntéseket és az adatok tárolását. Megadjuk, melyik réteg milyen műveleteket kínál, és melyik másik réteg veheti igénybe azokat. Így a könyvek mentését végző felület ismerheti a mentési műveletet anélkül, hogy ismerné az adatok tárolási formáját.

Egy réteg **interfésze** a kívülről igénybe vehető műveleteket és az azokhoz tartozó szerződést jelenti. Például mit kell megadni egy könyv kereséséhez, és milyen eredményt kap a hívó, ha az azonosítóhoz nem tartozik könyv? A **megvalósítás** dönti el, hogyan állítja elő ezt az eredményt. A szerződés önálló Java-interfésszel is kifejezhető. A réteghatár értelmét az elkülönített felelősség és a hívási szabály adja.

**Logikai réteg és telepítési szint.** A logikai réteg (*layer*) azt mondja meg, melyik kódrész miért felel. A telepítési szint (*tier*) azt, melyik futtatási egységben vagy gépen működik az alkalmazás adott része. Egyetlen asztali programban is lehet felületi, üzleti és adatelérési réteg. Webalkalmazásnál a böngésző, az alkalmazásszerver és az adatbázis-szerver három telepítési szintet alkothat, miközben az alkalmazásszerveren több logikai réteg fut együtt. A rétegek közötti hívás ilyenkor lehet egyszerű metódushívás.

**Az architektúrák fejlődése** (a telepítési szintek szerint):

| Felépítés | Hol mi fut? | Jellemző |
|---|---|---|
| **Egyszintű** (*1-tier*) | minden egy gépen: felület, logika, adat (például egy asztali alkalmazás helyi fájllal) | egyszerűen telepíthető, közös használatnál nehezebb az adatmegosztás, mentés hiányában a géphiba adatvesztést okozhat |
| **Kétszintű** (*2-tier*, kliens–szerver) | **vastag kliens** (felület + üzleti logika) és adatbázis-szerver; vagy terminál és központi gép | Vastag kliensnél minden kliensre telepíteni kell a logikát, a változás nehezen terjed. Az adatbázis közvetlenül a kliensnek nyitott. |
| **Háromszintű** (*3-tier*) | **vékony kliens** (böngésző) – alkalmazásszerver (üzleti logika) – adatbázis-szerver | a ma tipikus webes felépítés: a logika központi, a kliens nem éri el közvetlenül az adatbázist |
| **N-szintű** | további szintek: terheléselosztó, webszerver, alkalmazásszerver, gyorsítótár, üzenetsor, külső szolgáltatások | skálázható, de bonyolultabb üzemeltetés |
| **Mikroszolgáltatások** | Sok, önállóan telepíthető szolgáltatás, mindegyik saját rétegekkel és saját adattárral, hálózaton (REST, üzenetek) kommunikálnak. | független fejlesztés és skálázás, cserébe elosztott rendszer minden nehézségével |

```mermaid
flowchart LR
    subgraph T1["1. szint: kliens"]
        BR["Böngésző<br/>(HTML, JS)"]
    end
    subgraph T2["2. szint: alkalmazásszerver"]
        direction TB
        P["Megjelenítési réteg<br/>Controller / nézet"] --> B["Üzleti réteg<br/>Service"]
        B --> D["Adatelérési réteg<br/>Repository"]
    end
    subgraph T3["3. szint: adatbázis-szerver"]
        DB[("Adatbázis")]
    end
    BR -- "HTTP" --> P
    D -- "JDBC / SQL" --> DB
```

*A keretek a telepítési szintek (tier), bennük a logikai rétegek (layer). A középső szinten a három réteg ugyanabban a folyamatban fut, a hívás közöttük egyszerű metódushívás. A böngésző HTTP-n kommunikál. A szerveren a JDBC egy Java API, az illesztőprogram beszéli az adatbázis hálózati protokollját.*

A Programozás 4 összefoglaló ábrája ugyanezt négy elemmel rajzolja:

- **kliens,**
- **megjelenítési réteg,**
- **alkalmazáslogika réteg,**
- **erőforrás-kezelő réteg:** adatbázis, üzenetsor, külső rendszer.

Az utolsó három együtt alkotja az **információs rendszert**.

## 2. A három alapvető réteg és feladataik

| Réteg | Milyen kérdésért felel? | Tipikus feladat és példa |
|---|---|---|
| **Megjelenítési vagy prezentációs réteg** | Hogyan ad meg adatot a felhasználó, és hogyan kap választ? | Űrlap, lista, felületi esemény vagy HTTP-kérés fogadása, formai ellenőrzés, eredmény vagy hiba megjelenítése. A könyvűrlap jelzi, ha hiányzik a cím. |
| **Üzleti logikai réteg** | Mit jelent az adott művelet, ki végezheti el, és milyen feltételekkel? | Összehangolja a felhasználási eset lépéseit és érvényesíti a szabályokat. Például a könyv módosításához kezelői jogosultság kell. |
| **Adatelérési réteg** | Hogyan kapjuk vissza vagy mentjük el az adatot? | Keresés azonosító alapján, listázás, mentés és törlés. Egy repository az adatok elérését egységes műveletek mögé rejti. Tartós tároláskor itt kaphat helyet az SQL vagy az objektum–relációs leképezés. |

Az **adatbázis** a tartós tárolást végző rendszer. Az **adatelérési réteg** az alkalmazás kódja, amely a tárolóval kapcsolatot tart. Ha egy ábrán a repository után külön adatbázishengert rajzolsz, mondd el ezt a különbséget. Memóriában tárolt adatokhoz is lehet repositoryt írni.

Nagyobb alkalmazásban az üzleti réteg tovább bontható. Az **alkalmazási szolgáltatás** vezényli le a felhasználási esetet, például betölti a példányt, kezdeményezi a kölcsönzést és elmenti az eredményt. A **domainmodell** hordozhatja magát az üzleti döntést, például hogy egy már kikölcsönzött példány újabb kölcsönzése elutasítandó. A háromrétegű alapmodellben ez a két szerep együtt is tárgyalható.

**Mit jelent a réteghatár a gyakorlatban?** Szigorú rétegezésnél a felső réteg a közvetlenül alatta lévő szolgáltatásait hívja. A felület a szolgáltatástól kér mentést, a szolgáltatás a repositorytól. Az eredmény vagy a hiba visszajut a hívóhoz. A felület így a mentéshez rendelt közös ellenőrzéseken keresztül jut el az adathoz. A megengedett hívási irányokat a csomagszerkezet, a láthatóság, a modulhatárok és a tesztek segíthetnek betartani.

### További rétegek és keresztmetszeti szempontok

**További rétegek:**

- **Integrációs vagy szolgáltatási réteg:**
  - más rendszerek felé (REST- vagy SOAP-végpont, üzenetsor) ad hozzáférést az üzleti logikához,
  - vagy fordítva: külső rendszereket hív.
  - A `SPECALK_4.pdf` 3. oldala és a `05_session.pdf` 7. oldala ezt **middleware**-nek nevezi: a frontend és más backendek is hívhatják.
- **Domainréteg:** az entitások és az üzleti szabályok, a szolgáltatásoktól külön (lásd fent az alkalmazási szolgáltatás és a domainmodell szétválasztását).
- **Infrastruktúra:** e-mail-küldés, fájltárolás, külső API-kliensek.

**Keresztmetszeti szempontok** (*cross-cutting concerns*):

- A naplózás, a jogosultságkezelés és a hibakezelés több réteget érinthet. Egy üzleti művelethez viszont érdemes egyértelmű tranzakcióhatárt választani.
- Springben egy proxy a célobjektum hívása elé és mögé további műveleteket illeszthet.
  - A `@Transactional` a tranzakció kezelését írja elő.
  - A `@PreAuthorize` az engedélyezett metódusvédelem mellett a belépés előtt ellenőrzi a jogosultságot.
- A `@ControllerAdvice` másként működik. A Spring MVC a regisztrált `@ExceptionHandler` metódusok között keres a kivételhez illő hibakezelőt.
- **Miért a szolgáltatásnál induljon a tranzakció?** Ha a könyv és a hozzá tartozó naplóbejegyzés mentése összetartozik, ugyanabban az adatbázis-tranzakcióban kell sikerülniük. Két külön véglegesített repository-hívásnál a második hibája után az első változtatás megmaradna. Alapértelmezett `REQUIRED` esetén a szolgáltatás csatlakozik a már futó tranzakcióhoz, vagy újat nyit. Proxyalapú működéskor a saját objektumon belüli `this.ment()` hívás elkerüli a proxyt, így a belső metódus annotációja önmagában nem indít új tranzakciót.
- **A webes munkamenet és az adatbázis-kapcsolat.** Ugyanannak a bejelentkezett felhasználónak két kérése különböző adatbázis-kapcsolatot kaphat. A kapcsolatkészlet (*connection pool*) egy visszaadott fizikai kapcsolatot később másik kéréshez is kioszthat. Oracle-ben a még nem véglegesített módosítást az azt végző tranzakció már látja, a többi tranzakció még nem (`10_db.pdf`, 6. o.).

**Milyen objektumok mennek át a réteghatárokon?** A Programozás 4 adatbázis-előadás ábrája szerint:

- a megjelenítés és az üzleti réteg között **üzleti objektumok** (*business objects*) közlekednek,
- az üzleti réteg és az adatelérés között **perzisztens objektumok** (*persistent objects*, entitások).

A gyakorlatban:

| Objektum | Hol él? | Miért külön? |
|---|---|---|
| **Entitás** (`@Entity Book`) | adatelérés és üzleti réteg | Perzisztens állapotot képez le. A JPA az általa kezelt példányok módosításait követi. |
| **DTO** (*Data Transfer Object*, például `BookDto`) | megjelenítés és API | Csak azt a mezőt adja ki, amit a kliensnek látnia kell (például jelszó-hash nélkül), és validációs annotációkat hordoz. Az API-szerződés változatlan maradhat, ha a tábla igen. |
| **Nézetmodell, űrlap-objektum** | felület | A képernyőhöz igazított adat, például egy legördülő lista elemei. |

A DTO és az entitás közötti átalakítás (*mapping*) kézzel vagy eszközzel (MapStruct) történik, jellemzően a szolgáltatásban vagy a controllerben.

**A függőségek iránya:**

- **Szigorú (zárt) rétegezés:** minden réteg csak a közvetlenül alatta lévőt hívhatja.
- **Laza (nyitott) rétegezés:** egy réteg átugorhatja a köztes réteget. Ez gyorsabb fejlesztést ad, de gyengébb elszigetelést.
- **Függőséginverzió:** a felső réteg nem a konkrét `JpaBookRepository` osztálytól, hanem a `BookRepository` **interfésztől** függ. A konkrét megvalósítást a keretrendszer (DI-konténer) köti be. Ezért cserélhető a példában a memóriabeli és az adatbázisos tároló.
- Ezt a gondolatot viszi tovább a **hexagonális** (*ports and adapters*) és a **clean architecture**:
  - a domain áll középen, és semmitől nem függ,
  - a web, az adatbázis és a külső rendszerek **adapterek**, amelyek a domain által definiált interfészeket (portokat) valósítják meg.

```mermaid
flowchart TB
    C["BookController<br/>(megjelenítés)"] --> S["BookService<br/>(interfész)"]
    SI["BookServiceImpl<br/>(üzleti réteg)"] -. "megvalósítja" .-> S
    SI --> R["BookRepository<br/>(interfész)"]
    M["InMemoryBookRepository"] -. "megvalósítja" .-> R
    J["JPA / DB-s BookRepository"] -. "megvalósítja" .-> R
    classDef iface fill:#e3f2fd,stroke:#1565c0,color:#000
    class S,R iface
```

*A felső réteg mindig az interfészre hivatkozik. Melyik megvalósítás fut, azt a konfiguráció (Spring-bean, profil) dönti el.*

## 3. Előnyök és feltételeik

| Előny | Miért következik a felépítésből? |
|---|---|
| **Karbantarthatóság** | Az új mezőelrendezés a felületet érinti. A jogosultsági szabály a szolgáltatásnál kereshető. Egy változtatás hatása könnyebben behatárolható. |
| **Újrafelhasználás és következetesség** | A webes űrlap és egy másik kliens ugyanazt a mentési szolgáltatást hívhatja. A közös szabály egy helyen módosítható. |
| **Tesztelhetőség** | A szolgáltatás memóriabeli repositoryval is kipróbálható. Külön integrációs teszt ellenőrizheti a valódi adatbázissal végzett mentést és visszaolvasást. |
| **Cserélhetőség** | A változatlan szerződést betartó másik tárolási megoldás a szolgáltatás átalakítása nélkül beköthető. Adatbáziscserénél ettől még szükség lehet adatmozgatásra, lekérdezések átírására és tesztelésre. |
| **Skálázhatóság** | Ha az üzleti réteg állapotmentes, terheléselosztó mögött több azonos szerverpéldány futhat. Egy példány kiesésekor a kliens másikhoz csatlakozhat (`SPECALK_4.pdf`, 2. o.). |
| **Adatbiztonság** | A bizalmas adat és az adatbázis-kapcsolat a szerveroldalon marad. A kliens csak az ellenőrzött szolgáltatási műveleteken át fér hozzá (`SPECALK_4.pdf`, 2. o.). |
| **Párhuzamos fejlesztés** | A mentés bemenetéről, eredményéről és hibáiról előre megállapodó fejlesztők külön dolgozhatnak az űrlapon és az adattároláson. |

**Költség és korlát.** Minden új réteghatárhoz műveleteket és adatátadást kell tervezni. Egy egyszerű alkalmazásban a sok, pusztán továbbító osztály megnehezítheti a kód követését. Ha a részek külön szerveren futnak, a hálózati késést és a részleges hibákat is kezelni kell. Egyetlen központi szerver kiesése minden kliens munkáját megállítja, ezért ilyenkor redundáns példány kell (`SPECALK_4.pdf`, 1. o.). A külön telepíthető szolgáltatás több példánya segítheti a skálázást. A párhuzamos módosítások helyességéhez továbbra is célzott megoldás, például tranzakció és verzióellenőrzés kell.

## 4. Hogyan kapcsolódik ide az MVC?

Az **MVC** három együttműködő szerepet különít el az interaktív alkalmazásban. A **Model** az alkalmazás számára releváns állapotot és műveleteket képviseli. A **View** megjeleníti az adatokat. A **Controller** értelmezi a felhasználói műveletet vagy kérést, kezdeményezi a megfelelő műveletet és irányítja a válaszadást. Például egy webes controller az űrlap elküldésekor meghívhatja az üzleti szolgáltatást, majd siker esetén a listanézetre irányíthat.

Az MVC és a háromrétegű architektúra együtt használható. A View és a Controller gyakran egyaránt a prezentációs réteghez tartozik. A háttérben az üzleti szolgáltatás és a repository külön felelősséget lát el. Az alábbi Vaadin-példában az eseménykezelő a nézet osztályában található, így az ábrához külön controllerosztályt sem kell feltételezni.

### MVC és rokonai

Az MVC architekturális minta. Trygve Reenskaug írta le 1979-ben a Smalltalk-80 grafikus felületeihez.

- Fő újítása, hogy **egy modellhez több nézet** tartozhat.
- A klasszikus interaktív MVC-ben a modell értesítheti a nézeteket a **megfigyelő** (*Observer*) mintával. Webes MVC-ben elegendő lehet egy kérésre egyszer előállítani a nézetet.

| Minta | Ki beszél a nézettel? | Jellemző hely |
|---|---|---|
| **MVC** | A controller fogadja a bemenetet, és frissíti a modellt. A nézet a modellből olvas. | Webes keretrendszerek (Spring MVC, ASP.NET MVC), ahol egy kérés–válasz ciklus egy controller-metódus. |
| **MVP** (Model–View–Presenter) | A **presenter** közvetít: a nézet passzív, csak a presenternek jelez, és tőle kap formázott adatot. A modell nem ismeri a nézetet. | Asztali és Android-felületek, jól tesztelhető presenterrel |
| **MVVM** (Model–View–ViewModel) | A nézet **adatkötéssel** (*data binding*) kapcsolódik a nézetmodell tulajdonságaihoz. A nézetmodell nem ismeri a konkrét nézetet. | WPF, Angular, Vue, Android Jetpack. A Vaadin Binder is hasonló kétirányú kötést ad. |

**Java EE „Model 2”** (Programozás 4):

- a **servlet** a controller: fogadja a HTTP-kérést, hívja az üzleti réteget (EJB vagy egyszerű szolgáltatás), és az eredményt kérésattribútumként továbbadja,
- a **JSP** a nézet: a kapott adatból HTML-t állít elő,
- a **JavaBean** vagy az entitás a modell,
- az üzleti réteget EJB, az adatelérést JPA vagy JDBC adja.

A **Spring MVC** ugyanezt egységesíti:

- a **DispatcherServlet** a hozzá irányított kérések központi belépési pontja (*front controller*),
- a `@Controller` metódusok kezelik a kéréseket,
- a `Model` hordozza az adatot,
- a **ViewResolver** választ nézetet (JSP, Thymeleaf).
- `@RestController` esetén általában nincs sablonfeldolgozás. A visszaadott objektumból egy üzenetkonverter állítja elő a választestet, például JSON-t.

## 5. Vizsgán bemutatható példa – könyv mentése a Prog5 könyvtári alkalmazásában

Az alkalmazásban könyvek listázhatók és szerkeszthetők. A példaművelet egy új könyv felvétele. Három dolgot követünk végig: hol keletkezik a mentési kérés, hol dől el, hogy végrehajtható-e, és melyik objektum tárolja az adatot.

```text
Kezelő → BookFormView → BookService.save → BookRepository.save
              ↑          BookServiceImpl     InMemoryBookRepository
              │          MANAGE jogosultság   azonosító → könyv másolata
              └── sikeres mentés után megnyílik a könyvlista
```

1. **Felhasználói szándék.** A kezelő kitölti a könyvűrlapot, majd a Mentés gombra kattint. A BookFormView eseménykezelője elindítja a mentést. A Binder ellenőrzi a mezőkhöz megadott feltételeket, és érvényes űrlapnál a Book objektumba írja az értékeket. Sikertelen ellenőrzésnél a nézet nem hívja meg a szolgáltatást.
2. **Szolgáltatáshívás.** A nézet átadja a könyvet a BookService.save műveletnek. A `SecurityConfig` bekapcsolja a metódusvédelmet (`@EnableMethodSecurity`). A `BookServiceImpl.save` előtti `@PreAuthorize("hasRole('MANAGE')")` a proxyn át érkező hívást ellenőrzi. Ennek azért van jelentősége, mert egy felületi gomb elrejtése csak azt szabályozza, mit lát a felhasználó. A mentés engedélyezésének minden, a szolgáltatáson keresztül érkező hívásra érvényesülnie kell.
3. **Tárolás.** Engedélyezett mentéskor a szolgáltatás meghívja a BookRepository.save műveletet. A gyakorlatban a bekötött InMemoryBookRepository másolatot készít, új könyvnél azonosítót oszt ki, majd az azonosítóhoz rendeli a könyvet egy memóriabeli gyűjteményben.
4. **Visszajelzés.** A sikeres szolgáltatáshívás után az űrlap a BookListView nézetre navigál. A felület dönt a következő képernyőről, a repository feladata a tárolással véget ért.

**Mit mutat meg ez a példa az architektúráról?** A forráskódban a szolgáltatás a BookRepository interfészt kapja meg, és a kiválasztott implementáció a konstruktor `@Qualifier("mock")` jelölése alapján a memóriabeli tároló. Ezért a mentett adatok az alkalmazás újraindításával elvesznek. Az űrlap megnyitásakor is másolatot kapunk. Ha átírjuk a címet és mentés nélkül visszalépünk, a tárolt cím változatlan marad. A `DbBookRepository.save` jelenleg `UnsupportedOperationException` kivételt dob. Tartós tárolásra áttéréskor ezeket kellene megírni, tesztelni és ezt a megvalósítást bekötni. Az űrlap továbbra is ugyanazt a BookService.save műveletet hívhatná. Így konkrétan megmondható, hol jelentkezik a rétegezés előnye és mennyi munka marad a cserénél.

### Ugyanez Spring Boot REST-tel, adatbázissal

A következő változat **külön tervezési példa** új könyv felvételére. A fenti gyakorlatban nincs ISBN-mező vagy ilyen REST-végpont. Itt egy ISBN-hez egy könyvleírás tartozik, a fizikai példányokat külön kezelnénk. A kódrészletekből az importok, a konfiguráció és a hibakezelők kimaradtak. Feltételezzük, hogy a metódusvédelem és a kérésellenőrzés aktív, az adatbázisban pedig ténylegesen létezik az ISBN egyediségi megszorítása.

```text
hu.pte.konyvtar
├── web          BookController, BookDto, GlobalExceptionHandler   ← megjelenítés / API
├── service      BookService (interfész), BookServiceImpl          ← üzleti réteg
├── repository   BookRepository                                    ← adatelérés
└── domain       Book (@Entity)                                    ← domainmodell
```

```java
@Entity
public class Book {
    @Id @GeneratedValue private Long id;
    @Column(nullable = false) private String title;
    @Column(nullable = false, unique = true) private String isbn;
    protected Book() {} // JPA
    public Book(String title, String isbn) { this.title = title; this.isbn = isbn; }
    public Long getId() { return id; }
    public String getTitle() { return title; }
    public String getIsbn() { return isbn; }
}

public record CreateBook(@NotBlank String title, @NotBlank String isbn) {}
public record BookDto(Long id, String title, String isbn) {}
public interface BookService { BookDto save(CreateBook dto); }
public class DuplicateIsbnException extends RuntimeException {
    public DuplicateIsbnException(String isbn) { super(isbn); }
}

public interface BookRepository extends JpaRepository<Book, Long> {   // Spring Data JPA
    boolean existsByIsbn(String isbn);                                // a metódusnévből lesz a lekérdezés
}

@Service
public class BookServiceImpl implements BookService {
    private final BookRepository repo;
    public BookServiceImpl(BookRepository repo) { this.repo = repo; }  // konstruktor-injektálás

    @Override
    @Transactional                                   // a tranzakcióhatár a szolgáltatáson
    @PreAuthorize("hasRole('MANAGE')")               // a jogosultság a szolgáltatáshatáron
    public BookDto save(CreateBook dto) {
        if (repo.existsByIsbn(dto.isbn()))           // üzleti szabály
            throw new DuplicateIsbnException(dto.isbn());
        Book saved = repo.save(new Book(dto.title(), dto.isbn()));
        return new BookDto(saved.getId(), saved.getTitle(), saved.getIsbn());
    }
}

@RestController
@RequestMapping("/api/books")
public class BookController {
    private final BookService service;
    public BookController(BookService service) { this.service = service; }

    @PostMapping
    public ResponseEntity<BookDto> create(@Valid @RequestBody CreateBook dto) {   // formai ellenőrzés
        BookDto saved = service.save(dto);
        return ResponseEntity.created(URI.create("/api/books/" + saved.id())).body(saved);
    }
}
```

```mermaid
sequenceDiagram
    participant K as Kliens (Angular / Postman)
    participant SEC as Security szűrőlánc
    participant C as BookController
    participant S as BookServiceImpl
    participant R as BookRepository
    participant DB as Adatbázis
    K->>SEC: POST /api/books + JSON
    SEC->>C: hitelesített kérés
    Note over C: A sikeres ágon a bemenet érvényes
    C->>S: save(dto)
    Note over S: A proxy engedélyezi a hívást,<br/>ebben a példában új tranzakció indul
    S->>R: existsByIsbn / save(book)
    R->>DB: SELECT ISBN ellenőrzéshez
    DB-->>R: Nincs ütközés
    R-->>S: Mentett Book azonosítóval
    Note over S,DB: INSERT legkésőbb a flush során,<br/>sikeres COMMIT a válasz előtt
    S-->>C: BookDto
    C-->>K: 201 Created + Location
```

A `save` új entitásnál általában `persist`, meglévőnél `merge` művelethez vezet. A visszaadott példányt használjuk, mert `merge` esetén eltérhet az átadott objektumtól. A mentési hívás visszatérése még nem jelenti a tranzakció véglegesítését.

**Mi történik két egyidejű kéréssel?** Mindkettő kaphat `false` választ az `existsByIsbn` hívásra. A `UNIQUE` megszorítás zárja ki a két azonos ISBN-t. Az ütközés az SQL végrehajtásakor, akár csak a tranzakció végén derül ki. Az alkalmazásnak ezt az egyedi ütközést kell felismernie, más adatbázishibákat külön kezelve.

**Melyik hiba hol keletkezik?** A táblázat a tervezett HTTP-válaszokat mutatja.

| Hiba | Réteg | Válasz |
|---|---|---|
| hiányzik a cím | megjelenítés (`@Valid`) | 400 Bad Request |
| hitelesített felhasználó MANAGE szerepkör nélkül | üzleti réteg határa (`@PreAuthorize`) | 403 Forbidden |
| már létező ISBN | előzetes ellenőrzés vagy adatbázis-megszorítás | mindkét hibához külön beállított hibakezelés ad 409 Conflict választ |
| váratlan adatbázishiba | adatelérés | a hibát naplózzuk, a kliens általános 500-as választ kap |

Alapértelmezésben a tranzakciós metódusból kilépő `RuntimeException` (így a fenti üzleti kivétel) vagy `Error` visszagörgetést vált ki. Ellenőrzött kivételre szükség esetén külön szabályt adunk meg, például `rollbackFor` segítségével.

**Rétegenkénti tesztelés** (Spring Boot):

- **egységteszt** a szolgáltatásra, mockolt repositoryval (Mockito): az ISBN-ütközés szabálya adatbázis nélkül ellenőrizhető,
- **`@WebMvcTest(BookController.class)`:** csak a webréteg töltődik be, a szolgáltatás `@MockitoBean` helyettesítő. Itt a JSON, a 400-as válasz és a státuszkódok ellenőrizhetők,
- **`@DataJpaTest`:** csak a JPA-réteg, beágyazott vagy Testcontainers-adatbázissal. A lekérdezésszármaztatás és a megszorítások ellenőrizhetők. A halasztott SQL miatt az ütközés próbájában kérjünk `flush()`-t,
- **`@SpringBootTest`:** a teljes alkalmazás, integrációs teszt.

A webes tesztben a szolgáltatást helyettesítjük, ezért ebből nem derül ki, hogy a valódi szolgáltatás visszautasítja-e a jogosulatlan mentést. Ezt a Spring által létrehozott proxyn át, megfelelő szerepkörrel és nélküle is tesztelni kell.

### A Programozás 4 előadás nagyvállalati szemszöge

Az „Architektúra, többrétegű rendszerek és a Java” előadás a rétegezést **nagyvállalati** környezetben mutatja be.

**A rétegek elválasztásának öt szabálya** (az előadás 20. diája):

| Szabály | Mit jelent a könyvtári példában? |
|---|---|
| **Üzleti logika a megjelenítési rétegen tilos.** | A „kölcsönzött példány nem törölhető” szabály a szolgáltatásba kerülne, nem a Vaadin-nézetben vagy a JavaScriptben. |
| **Az adatellenőrzés csak a megjelenítési rétegen tilos.** | A böngésző jelezheti a hiányzó címet (kényelem), de a szerver **újra ellenőriz**. |
| **Az erőforrásréteg közvetlen kiajánlása tilos.** | A kliens nem kap adatbázis-kapcsolatot vagy táblát. Minden a szolgáltatáson (webszolgáltatáson) keresztül megy, lásd SPECALK-05. |
| **A központi és az erőforrásréteg skálázható legyen.** | Az alkalmazásszerverből több példány futhat terheléselosztó mögött, az adatbázis fürtözhető vagy replikálható. |
| **A megjelenítési réteg replikálható legyen.** | Az állapotmentes webréteg tetszőleges számú példányban futhat. Ezért nem szabad a munkamenet-állapotot egyetlen szerver memóriájába zárni. |

**Front-end, back-end, middleware** (az előadás 7. diája, ezt a `SPECALK_4.pdf` 3. oldala is idézi):

- **Front-end:** a felhasználói felület. Ideális esetben kevés üzleti logika van benne, ergonomikus elrendezés, „3 kattintás” szabály: minden funkció legfeljebb három kattintással elérhető.
- **Back-end:** a perzisztens tár (többnyire relációs adatbázis) és az üzleti logika. Ez lehet Java (EJB, Spring-szolgáltatás) vagy **adatbázisban tárolt eljárás** (PL/SQL, lásd SPECALK-02).
- **Middleware** a különböző komponensek együttműködését támogató szoftver, például üzenetközvetítő vagy távoli hívást megvalósító keretrendszer.

**Rendszerkapcsolati elemek egy Java alkalmazásszerverben:**

- **DataSource és kapcsolatkészlet** (*connection pool*): az alkalmazásszerver előre megnyitott, paraméterezett számú adatbázis-kapcsolatot ad kölcsön az adatelérési rétegnek. Spring Bootban gyakori megvalósítás a HikariCP.
- **JNDI:** névszolgáltatás, amelyen az alkalmazás név szerint kéri el például a DataSource-t.
- **JAAS** a Java hitelesítési és jogosultságkezelési keretrendszere.
- **Webszolgáltatás:** a JAX-WS XML-alapú (SOAP), a JAX-RS jellemzően JSON-t használó REST-szolgáltatást ad, utóbbi gyakori mobilalkalmazások felé (`05_session.pdf`, 9. o.).
- A **Tomcat** szervletkonténer, például WAR formátumú webalkalmazást futtat. Teljes vállalati alkalmazásszerver, például a WildFly, EAR csomagot is kezel. A szinkron kérések gyakran szálkészletből kapnak kiszolgáló szálat. Az előadás (`05_session.pdf`, 11. o.) szerint az alkalmazásszerverben saját szálat indítani tilos. Háttérfeladathoz a környezet által kezelt végrehajtót célszerű használni.

**Környezetek** – ugyanaz a rétegzett alkalmazás több példányban fut, egyre szigorúbb ellenőrzéssel:

```mermaid
flowchart LR
    DEV["DEV<br/>fejlesztői<br/>„játszótér”"] --> TST["TST 1…x<br/>csak az új<br/>funkciók tesztje"]
    TST --> INTEG["INTEG<br/>integrációs teszt<br/>más rendszerekkel"]
    INTEG --> UAT["UAT<br/>az élesítendő egységek<br/>teljes funkcionális<br/>átvételi tesztje"]
    UAT --> PROD["PROD<br/>éles<br/>környezet"]
    classDef prod fill:#f8d7da,stroke:#c0392b,color:#000
    class PROD prod
```

**További szempontok az előadásból:**

- **Kötegelt** (*batch*) feldolgozás: éjszakai zárás, tükörrendszerek, indítás utáni bedolgozás, szinkron és aszinkron folyamatok. Ugyanazokat az üzleti szabályokat érdemes itt is érvényesíteni.
- **Adatbázis-verziókezelés:** a sémát létrehozó és módosító szkriptek kerülnek a verziókezelőbe (az adatok nem, kivéve a paraméter- és konfigurációs táblákat). Eszköz például a Flyway és a Liquibase.
- **Architektúratervezéskor** a kérdések:
  - milyen adatokra épül az alkalmazás, és milyen saját adatai lesznek,
  - mely folyamatokhoz és meglévő rendszerekhez kapcsolódik,
  - milyen felületen kommunikál a felhasználóval.
  - Új funkciónál: mely alkalmazásokat és képernyőket érint, és kell-e új rendszerkapcsolat.

## 6. Feleletvázlat és önellenőrzés

**A felelet sorrendje:** definiáld a logikai réteget, nevezd meg a három alapréteg felelősségét, majd két előnyt indokolj is meg. Ezután rajzold fel a könyvmentés útját. A rajzon mutass rá a hibás bemenet, a jogosulatlan művelet és a sikeres tárolás helyére. Zárásként magyarázd el, mi változna adatbázis bevezetésekor.

| Ellenőrző kérdés | Rövid válasz |
|---|---|
| Ha a három réteg egyetlen folyamatban fut, mitől réteges az alkalmazás? | A felelősségek elkülönítésétől és a közöttük meghatározott hívási szabályoktól. |
| Miért problémás, ha a nézet közvetlenül a repository mentését hívja? | Megkerülheti a szolgáltatáshoz kötött jogosultságvizsgálatot és üzleti szabályokat. |
| Mi történik, ha új megjelenítési mód készül? | Az új felület saját bemenetkezelést és megjelenítést kap, de újrahasználhatja a meglévő szolgáltatást. |
| Hova kerülne az a szabály, hogy egy kikölcsönzött példányt nem lehet törölni? | Az üzleti rétegbe. A szolgáltatás vagy az általa használt domainmodell dönt, a repository az engedélyezett törlést hajtja végre. |
| Mi bizonyítja a példában, hogy az adatelérés külön feladat? | A szolgáltatás a BookRepository műveleteit ismeri. A tároláshoz használt gyűjteményt és az azonosító kiosztását a konkrét repository kezeli. |
| Mi a különbség a layer és a tier között? | A layer logikai felelősségi egység, a tier telepítési (futtatási) egység. Egy tieren több layer is futhat. |
| Miért nem az entitást adjuk vissza az API-n? | A DTO elrejti a belső mezőket, rögzíti az API-szerződést, és elkerüli a lusta betöltés okozta hibákat. |
| Hol lehet a tranzakcióhatár? | A teljes üzleti műveletet szervező szolgáltatásnál. Meglévő külső tranzakcióhoz csatlakozva a véglegesítés a külső határon történik. |
| Mi a különbség az MVC és az MVVM között? | Az MVVM-ben a nézet adatkötéssel kapcsolódik a nézetmodellhez, és nincs controller, amely a nézetet frissítené. |
| Hogyan teszteled csak a webréteget? | `@WebMvcTest` mockolt szolgáltatással: a JSON, a validáció és a státuszkódok ellenőrizhetők adatbázis nélkül. |

## Gyakori tévedések

Ezek az örökölt jegyzetben (`SPECALK_4.pdf`, 1–3. o.) is előfordulnak.

- **„Mivel a rétegek jól elkülönült folyamatokban futnak, nincs lehetőség a közbenső rétegek átlépésére.”** A logikai rétegek legtöbbször **ugyanabban a folyamatban** futnak, metódushívással. Az átlépést nem a folyamathatár, hanem a **tervezés** akadályozza meg: láthatóság, modulhatár, a felület számára nem elérhető repository, architektúratesztek (például ArchUnit). Külön folyamat vagy gép a telepítési szint (*tier*), nem a réteg.
- **„A webes technológiáknál (ASP, Tomcat) általában csak két réteg van: kliens és szerver.”** Ez két **telepítési szint**. Egy Tomcaten futó alkalmazás belül lehet teljesen háromrétegű.
- **„Az adatbázisréteg egy mozdulattal cserélhető, Oracle-ről MS-SQL-re.”** A cserét a rétegezés **lokalizálja**, de nem teszi ingyenessé. Kell adatmigráció, a rendszerfüggő SQL és típusok átírása (Oracle-ben az üres sztring NULL, a SEQUENCE), és újratesztelés.
- **„MVC: a modell része az adatbázis is.”** A modell az alkalmazás állapota és logikája (objektumok). Az adatbázis a tartós tár, amelyet az adatelérési réteg ér el. Az MVC a **megjelenítési** réteg mintája, nem a teljes architektúráé.
- **„Az MVC talán az első tervezési minta.”** Az MVC **architekturális** minta (1979, Smalltalk). A „tervezési minta” kifejezés a GoF-könyvhöz (1994) kötődik, amely az MVC-t több mintából (Observer, Strategy, Composite) felépülőként elemzi.
- **„Middleware = web service.”** A middleware tágabb fogalom: alkalmazásszerver, üzenetsor (JMS, Kafka, RabbitMQ), RPC-keretrendszer, API-átjáró. A webszolgáltatás csak egy formája.
- **„A rétegezés megoldja az egyidejű szerkesztést.”** Külön megoldás kell. Optimista zárolásnál például a JPA `@Version` segítségével felismerheti az elavult módosítást. Az alkalmazás feladata jelezni az ütközést a kliensnek.
- **„Minél több réteg, annál jobb.”** A pusztán továbbító rétegek („anemikus” szolgáltatások, felesleges absztrakciók) a kód követését nehezítik. Kis CRUD-alkalmazásnál a laza rétegezés is elég lehet.

## Források

- [Hivatalos tételsor](../../README.md#specalk) – `spec-alk-2022-hu-221024020330.pdf`, SPECALK-2022-4. Összevetéshez `SPECALK_4.pdf`, 1–5. o.
- `05_session.pdf` – Prog4, 2–11., 13–15. és 18–20. o. (nagyvállalati rendszerek, környezetek, rendszerkapcsolati elemek, architektúratervezés, réteghatárok).
- `10_db.pdf` – Prog4, 6. és 18. o. (tranzakció és adatelérés).
- `13_összefoglaló.pdf` – Prog4, 9. o. (logikai rétegek).
- `00_spring.pdf` – Prog5, 9–18. o. (IoC, AOP).
- `01_spring.pdf` – Prog5, 7. o. (MVC).
- `08_sping_jpa.pdf` – Prog5, 2–7. o. (JPA és repository).
- [Spring – tranzakciós proxy](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html), [Visszagörgetés](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html), [Spring Data JPA – save](https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html), [Fowler – rétegek](https://martinfowler.com/bliki/PresentationDomainDataLayering.html).
- Prog5, könyvtárgyakorlat – `BookFormView.java` (85–90. sor), `SecurityConfig.java` (`@EnableMethodSecurity`), `BookServiceImpl.java` (konstruktor és `save`), `BookRepository.java`, `InMemoryBookRepository.java` (19–35. sor), `DbBookRepository.java` (`save`), `Book.java` (mezők és másoló konstruktor).
- [Spring Security – metódusvédelem](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html), [Spring MVC – hibakezelés](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-advice.html).
- [Oracle JDBC – fizikai és logikai kapcsolatok a kapcsolatkészletben](https://docs.oracle.com/javase/tutorial/jdbc/basics/sqldatasources.html).
