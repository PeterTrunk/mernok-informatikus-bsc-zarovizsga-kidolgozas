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
| **Egyszintű** (*1-tier*) | minden egy gépen: felület, logika, adat (például egy asztali alkalmazás helyi fájllal) | egyszerű, de nem többfelhasználós, és a munkaállomás meghibásodása adatvesztést okoz |
| **Kétszintű** (*2-tier*, kliens–szerver) | **vastag kliens** (felület + üzleti logika) és adatbázis-szerver; vagy terminál és központi gép | Minden kliensre telepíteni kell a logikát, a változás nehezen terjed. Az adatbázis közvetlenül a kliensnek nyitott. |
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

*A keretek a telepítési szintek (tier), bennük a logikai rétegek (layer). A középső szinten a három réteg ugyanabban a folyamatban fut, a hívás közöttük egyszerű metódushívás. A szintek között hálózati protokoll (HTTP, JDBC) van.*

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
  - A kapott jegyzet ezt **middleware**-nek nevezi: a frontend és más backendek is hívhatják.
- **Domainréteg:** az entitások és az üzleti szabályok, a szolgáltatásoktól külön (lásd fent az alkalmazási szolgáltatás és a domainmodell szétválasztását).
- **Infrastruktúra:** e-mail-küldés, fájltárolás, külső API-kliensek.

**Keresztmetszeti szempontok** (*cross-cutting concerns*):

- mindegyik rétegben szükség van rájuk: **naplózás, jogosultságkezelés, tranzakciókezelés, gyorsítótár, hibakezelés**,
- ezeket nem érdemes minden metódusba kézzel beírni.
- A Spring ezeket **AOP-vel** (proxykkal) a rétegek köré teszi:
  - `@Transactional` a szolgáltatáson,
  - `@PreAuthorize` vagy `@Secured` a metóduson,
  - `@ControllerAdvice` a webes hibakezeléshez.
- Lásd Prog5 00. és 07. tétel: **a tranzakcióhatár a service rétegen** húzódik. Így minden belépési pont (web, REST, Vaadin, ütemezett job) ugyanazt az atomi műveletet kapja.

**Milyen objektumok mennek át a réteghatárokon?** A Programozás 4 adatbázis-előadás ábrája szerint:

- a megjelenítés és az üzleti réteg között **üzleti objektumok** (*business objects*) közlekednek,
- az üzleti réteg és az adatelérés között **perzisztens objektumok** (*persistent objects*, entitások).

A gyakorlatban:

| Objektum | Hol él? | Miért külön? |
|---|---|---|
| **Entitás** (`@Entity Book`) | adatelérés és üzleti réteg | A táblaszerkezetet tükrözi, a JPA kezeli (lusta betöltés, változáskövetés). |
| **DTO** (*Data Transfer Object*, például `BookDto`) | megjelenítés és API | Csak azt a mezőt adja ki, amit a kliensnek látnia kell (például jelszó-hash nélkül), és validációs annotációkat hordoz. Az API-szerződés nem változik, ha a tábla igen. |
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
| **Párhuzamos fejlesztés** | A mentés bemenetéről, eredményéről és hibáiról előre megállapodó fejlesztők külön dolgozhatnak az űrlapon és az adattároláson. |

**Költség és korlát.** Minden új réteghatárhoz műveleteket és adatátadást kell tervezni. Egy egyszerű alkalmazásban a sok, pusztán továbbító osztály megnehezítheti a kód követését. Ha a részek külön szerveren futnak, a hálózati késést és a részleges hibákat is kezelni kell. A külön telepíthető szolgáltatás több példánya segítheti a skálázást. A párhuzamos módosítások helyességéhez továbbra is célzott megoldás, például tranzakció és verzióellenőrzés kell.

## 4. Hogyan kapcsolódik ide az MVC?

Az **MVC** három együttműködő szerepet különít el az interaktív alkalmazásban. A **Model** az alkalmazás számára releváns állapotot és műveleteket képviseli. A **View** megjeleníti az adatokat. A **Controller** értelmezi a felhasználói műveletet vagy kérést, kezdeményezi a megfelelő műveletet és irányítja a válaszadást. Például egy webes controller az űrlap elküldésekor meghívhatja az üzleti szolgáltatást, majd siker esetén a listanézetre irányíthat.

Az MVC és a háromrétegű architektúra együtt használható. A View és a Controller gyakran egyaránt a prezentációs réteghez tartozik. A háttérben az üzleti szolgáltatás és a repository külön felelősséget lát el. Az alábbi Vaadin-példában az eseménykezelő a nézet osztályában található, így az ábrához külön controllerosztályt sem kell feltételezni.

### MVC és rokonai

Az MVC architekturális minta. Trygve Reenskaug írta le 1979-ben a Smalltalk-80 grafikus felületeihez.

- Fő újítása, hogy **egy modellhez több nézet** tartozhat.
- A modell változásáról a nézetek a **megfigyelő** (*Observer*) minta szerint értesülnek.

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

- a **DispatcherServlet** az egyetlen front controller,
- a `@Controller` metódusok kezelik a kéréseket,
- a `Model` hordozza az adatot,
- a **ViewResolver** választ nézetet (JSP, Thymeleaf).
- REST esetén nincs nézet: a `@RestController` a választestbe JSON-t ír (Prog5 01. és 09. tétel).

## 5. Vizsgán bemutatható példa – könyv mentése a Prog5 könyvtári alkalmazásában

Az alkalmazásban könyvek listázhatók és szerkeszthetők. A példaművelet egy új könyv felvétele. Három dolgot követünk végig: hol keletkezik a mentési kérés, hol dől el, hogy végrehajtható-e, és melyik objektum tárolja az adatot.

```text
Kezelő → BookFormView → BookService.save → BookRepository.save
              ↑          BookServiceImpl     InMemoryBookRepository
              │          MANAGE jogosultság   azonosító → könyv másolata
              └── sikeres mentés után megnyílik a könyvlista
```

1. **Felhasználói szándék.** A kezelő kitölti a könyvűrlapot, majd a Mentés gombra kattint. A BookFormView eseménykezelője elindítja a mentést. A Binder ellenőrzi a mezőkhöz megadott feltételeket, és érvényes űrlapnál a Book objektumba írja az értékeket. Sikertelen ellenőrzésnél a nézet nem hívja meg a szolgáltatást.
2. **Szolgáltatáshívás.** A nézet átadja a könyvet a BookService.save műveletnek. A BookServiceImpl mentési metódusán előírt MANAGE szerepkört a szolgáltatáshatáron ellenőrzik. Ennek azért van jelentősége, mert egy felületi gomb elrejtése csak azt szabályozza, mit lát a felhasználó. A mentés engedélyezésének minden, a szolgáltatáson keresztül érkező hívásra érvényesülnie kell.
3. **Tárolás.** Engedélyezett mentéskor a szolgáltatás meghívja a BookRepository.save műveletet. A gyakorlatban a bekötött InMemoryBookRepository másolatot készít, új könyvnél azonosítót oszt ki, majd az azonosítóhoz rendeli a könyvet egy memóriabeli gyűjteményben.
4. **Visszajelzés.** A sikeres szolgáltatáshívás után az űrlap a BookListView nézetre navigál. A felület dönt a következő képernyőről, a repository feladata a tárolással véget ért.

**Mit mutat meg ez a példa az architektúráról?** A forráskódban a szolgáltatás a BookRepository interfészt kapja meg, és a kiválasztott implementáció a „mock” nevű memóriabeli tároló. Ezért a mentett adatok az alkalmazás újraindításával elvesznek. A projektben a DbBookRepository műveletei még megvalósításra várnak. Tartós tárolásra áttéréskor ezeket kellene megírni, tesztelni és ezt a megvalósítást bekötni. Az űrlap továbbra is ugyanazt a BookService.save műveletet hívhatná. Így konkrétan megmondható, hol jelentkezik a rétegezés előnye és mennyi munka marad a cserénél.

### Ugyanez Spring Boot REST-tel, adatbázissal

A Prog5 REST- és JPA-tételek mintájára a könyvmentés háromrétegű Spring Boot változata:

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
    // konstruktor, getterek ...
}

public record BookDto(Long id, @NotBlank String title, @NotBlank String isbn) {}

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
    public BookDto save(BookDto dto) {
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
    public ResponseEntity<BookDto> create(@Valid @RequestBody BookDto dto) {   // formai ellenőrzés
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
    C->>C: @Valid: üres cím → 400
    C->>S: save(dto)
    Note over S: proxy: jogosultság (403),<br/>tranzakció indul
    S->>R: existsByIsbn / save(book)
    R->>DB: SELECT / INSERT
    DB-->>R: új azonosító
    R-->>S: Book
    Note over S: COMMIT
    S-->>C: BookDto
    C-->>K: 201 Created + Location
```

**Melyik hiba hol keletkezik?**

| Hiba | Réteg | Válasz |
|---|---|---|
| hiányzik a cím | megjelenítés (`@Valid`) | 400 Bad Request |
| nincs MANAGE szerepkör | üzleti réteg határa (`@PreAuthorize`) | 403 Forbidden |
| már létező ISBN | üzleti szabály a szolgáltatásban | a `@ControllerAdvice` 409 Conflict-ra fordítja |
| adatbázishiba | adatelérés | a tranzakció visszagördül, 500 |

**Rétegenkénti tesztelés** (Spring Boot):

- **egységteszt** a szolgáltatásra, mockolt repositoryval (Mockito): az ISBN-ütközés szabálya adatbázis nélkül ellenőrizhető,
- **`@WebMvcTest(BookController.class)`:** csak a webréteg töltődik be, a szolgáltatás `@MockitoBean` helyettesítő. Itt a JSON, a 400-as válasz és a státuszkódok ellenőrizhetők,
- **`@DataJpaTest`:** csak a JPA-réteg, beágyazott vagy Testcontainers-adatbázissal. A lekérdezésszármaztatás és a megszorítások ellenőrizhetők,
- **`@SpringBootTest`:** a teljes alkalmazás, integrációs teszt.

A rétegezés éppen ezt teszi lehetővé: mindegyik szelet önállóan, gyorsan tesztelhető.

### A Programozás 4 előadás nagyvállalati szemszöge

Az „Architektúra, többrétegű rendszerek és a Java” előadás a rétegezést **nagyvállalati** környezetben mutatja be.

**A rétegek elválasztásának öt szabálya** (az előadás 20. diája):

| Szabály | Mit jelent a könyvtári példában? |
|---|---|
| **Üzleti logika a megjelenítési rétegen tilos.** | A „kölcsönzött példány nem törölhető” szabály a szolgáltatásban van, nem a Vaadin-nézetben vagy a JavaScriptben. |
| **Az adatellenőrzés csak a megjelenítési rétegen tilos.** | A böngésző jelezheti a hiányzó címet (kényelem), de a szerver **újra ellenőriz**. A SPECALK-03 hotfix-példája éppen ezt mutatja: a 0-t a böngésző tiltotta, az API-n át mégis bejutott. |
| **Az erőforrásréteg közvetlen kiajánlása tilos.** | A kliens nem kap adatbázis-kapcsolatot vagy táblát. Minden a szolgáltatáson (webszolgáltatáson) keresztül megy, lásd SPECALK-05. |
| **A központi és az erőforrásréteg skálázható legyen.** | Az alkalmazásszerverből több példány futhat terheléselosztó mögött, az adatbázis fürtözhető vagy replikálható. |
| **A megjelenítési réteg replikálható legyen.** | Az állapotmentes webréteg tetszőleges számú példányban futhat. Ezért nem szabad a munkamenet-állapotot egyetlen szerver memóriájába zárni. |

**Front-end, back-end, middleware** (az előadás 7. diája, ezt a kapott jegyzet is idézi):

- **Front-end:** a felhasználói felület. Ideális esetben kevés üzleti logika van benne, ergonomikus elrendezés, „3 kattintás” szabály: minden funkció legfeljebb három kattintással elérhető.
- **Back-end:** a perzisztens tár (többnyire relációs adatbázis) és az üzleti logika. Ez lehet Java (EJB, Spring-szolgáltatás) vagy **adatbázisban tárolt eljárás** (PL/SQL, lásd SPECALK-02).
- **Middleware:** jellemzően webszolgáltatás, amely a back-endet hívja, és a front-end mellett más back-endek is használják.

**Rendszerkapcsolati elemek egy Java alkalmazásszerverben:**

- **DataSource és kapcsolatkészlet** (*connection pool*): az alkalmazásszerver előre megnyitott, paraméterezett számú adatbázis-kapcsolatot ad kölcsön az adatelérési rétegnek. Spring Bootban ez a HikariCP.
- **JNDI:** névszolgáltatás, amelyen az alkalmazás név szerint kéri el például a DataSource-t.
- **JAAS:** az alkalmazásszerverbe integrált hitelesítés és jogosultságkezelés (Prog4 11. előadás).
- **Az alkalmazásszerver** (Tomcat, WildFly, WebLogic) több WAR, JAR vagy EAR alkalmazást futtat, kérésenként külön szálon. Az előadás szerint saját szálat indítani tilos, mert a szálkezelés a konténeré.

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

- **Kötegelt** (*batch*) feldolgozás: éjszakai zárás, tükörrendszerek, indítás utáni bedolgozás, szinkron és aszinkron folyamatok. Ezek is az üzleti réteget használják, nem közvetlenül a táblákat.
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
| Hol a helye a `@Transactional`-nek és miért? | A szolgáltatáson: így minden belépési pont ugyanazt az atomi műveletet kapja, és a tranzakció nem marad nyitva a nézet előállítása alatt. |
| Mi a különbség az MVC és az MVVM között? | Az MVVM-ben a nézet adatkötéssel kapcsolódik a nézetmodellhez, és nincs controller, amely a nézetet frissítené. |
| Hogyan teszteled csak a webréteget? | `@WebMvcTest` mockolt szolgáltatással: a JSON, a validáció és a státuszkódok ellenőrizhetők adatbázis nélkül. |

## Gyakori tévedések

Ezek az örökölt jegyzetben is előfordulnak.

- **„Mivel a rétegek jól elkülönült folyamatokban futnak, nincs lehetőség a közbenső rétegek átlépésére.”** A logikai rétegek legtöbbször **ugyanabban a folyamatban** futnak, metódushívással. Az átlépést nem a folyamathatár, hanem a **tervezés** akadályozza meg: láthatóság, modulhatár, a felület számára nem elérhető repository, architektúratesztek (például ArchUnit). Külön folyamat vagy gép a telepítési szint (*tier*), nem a réteg.
- **„A webes technológiáknál (ASP, Tomcat) általában csak két réteg van: kliens és szerver.”** Ez két **telepítési szint**. Egy Tomcaten futó alkalmazás belül lehet teljesen háromrétegű.
- **„Az adatbázisréteg egy mozdulattal cserélhető, Oracle-ről MS-SQL-re.”** A cserét a rétegezés **lokalizálja**, de nem teszi ingyenessé. Kell adatmigráció, a rendszerfüggő SQL és típusok átírása (Oracle-ben az üres sztring NULL, a SEQUENCE), és újratesztelés.
- **„MVC: a modell része az adatbázis is.”** A modell az alkalmazás állapota és logikája (objektumok). Az adatbázis a tartós tár, amelyet az adatelérési réteg ér el. Az MVC a **megjelenítési** réteg mintája, nem a teljes architektúráé.
- **„Az MVC talán az első tervezési minta.”** Az MVC **architekturális** minta (1979, Smalltalk). A „tervezési minta” kifejezés a GoF-könyvhöz (1994) kötődik, amely az MVC-t több mintából (Observer, Strategy, Composite) felépülőként elemzi.
- **„Middleware = web service.”** A middleware tágabb fogalom: alkalmazásszerver, üzenetsor (JMS, Kafka, RabbitMQ), RPC-keretrendszer, API-átjáró. A webszolgáltatás csak egy formája.
- **„Konkurens műveletek: a szerver értesíti a vesztes klienst.”** Ez az **optimista zárolás** (verziómező, például JPA `@Version`) eredménye. Nem jár automatikusan a rétegezéssel, külön meg kell valósítani.
- **„Minél több réteg, annál jobb.”** A pusztán továbbító rétegek („anemikus” szolgáltatások, felesleges absztrakciók) a kód követését nehezítik. Kis CRUD-alkalmazásnál a laza rétegezés is elég lehet.


## Források

- A tétel szövege és az eredeti áttekintés. A kapott PDF 1–3. oldala az előnyöket és a rétegeket, 3–5. oldala az MVC-t és az architektúraábrákat tárgyalja. [Hivatalos tételsor](../../README.md#specalk) · Kapott SPECALK 4 (helyi forrás)
- A mentési útvonal a saját Prog5 gyakorlatban. A nézetben a save metódust, a szolgáltatásban a jogosultsági feltételt és a repository kiválasztását keresd. BookFormView (helyi forrás) · BookServiceImpl (helyi forrás)
- Az adattárolás szerződése és megvalósításai. BookRepository (helyi forrás) · InMemoryBookRepository (helyi forrás) · DbBookRepository (helyi forrás)
- Programozás 4 – 5. előadás: Architektúra, többrétegű rendszerek és a Java (környezetek, front-end/back-end/middleware, rendszerkapcsolati elemek, a rétegek elválasztásának szabályai) (helyi forrás)
- Programozás 4 – Összefoglaló („Logikai rétegek” ábra), Adatbázis-kezelés („Az adatbázis réteg elhelyezkedése”: üzleti és perzisztens objektumok), Servlet és JSP előadás (alkalmazásszerverek, JAR/WAR/EAR) (helyi forrás)
- A saját Prog5-kidolgozásaid: 00 Spring (sztereotípia-annotációk, AOP, tranzakciós proxy), 01 Spring MVC (DispatcherServlet), 07 Spring JDBC (a tranzakcióhatár a service rétegen), 08 JPA, 09 REST (DTO, ResponseEntity) (helyi forrás)
- M. Fowler: *Patterns of Enterprise Application Architecture* (Layering, Service Layer, Data Transfer Object, Repository); A. Cockburn: *Hexagonal Architecture* (2005); T. Reenskaug: *MVC* (1979)
- Spring Boot Reference – *Testing* (`@WebMvcTest`, `@DataJpaTest`, `@SpringBootTest`)
