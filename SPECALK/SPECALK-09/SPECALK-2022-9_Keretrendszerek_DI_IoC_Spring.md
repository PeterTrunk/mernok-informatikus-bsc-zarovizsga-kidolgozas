# SPECALK-2022-9 – Keretrendszerek: Dependency Injection, IoC-konténer és a Spring

> **Követelmény.** Ismertesse a keretrendszerek használatához kapcsolódó tervezési és implementációs fogalmakat.
> - Ismertesse a Dependency Injection programtervezési mintát, milyen scope-okat ismer?
> - Mi az az IOC container, mi a működési elve?
> - Mutassa be a Spring keretrendszert! Milyen modulokat ismer?

## A felelet váza

1. **Keretrendszer vagy könyvtár?** A keretrendszer hívja a mi kódunkat: ez a vezérlés megfordítása (IoC, „Hollywood-elv”). Ehhez kapcsolódnak a tervezési fogalmak (laza csatolás, DIP, átszövő feladatok, konvenció a konfiguráció helyett) és az implementációs fogalmak (konténer, bean, metaadat, reflexió, proxy).
2. **Dependency Injection.** Az objektum nem maga hozza létre a függőségeit, hanem kívülről kapja meg őket. Háromféle injektálás létezik: konstruktoron, setteren és mezőn át. A DI-t össze lehet vetni a Factory és a Service Locator mintával.
3. **Scope-ok.** Spring alatt: singleton, prototype, request, session, application, websocket. Csapda, ha egy szűkebb scope-ú bean egy tágabb scope-úba kerül.
4. **IoC-konténer.** A konfigurációs metaadatból bean-definíciókat épít, feloldja a függőségi gráfot, létrehozza és összeköti a beaneket, majd életciklus-callbackeket hív. Típusai: BeanFactory és ApplicationContext. A működést egy saját, futtatott mini konténer mutatja.
5. **Spring.** Története és céljai, a Framework moduljai (Core Container, AOP, adatelérés, web, üzenetkezelés, teszt), a ráépülő projektek (Boot, Data, Security, Cloud…), a háromféle konfiguráció, valamint az AOP és az MVC röviden.

---

## 1. Keretrendszerek: tervezési és implementációs fogalmak

### 1.1. Könyvtár és keretrendszer

A **szoftverkeretrendszer** (*framework*) újrafelhasználható, félkész alkalmazásváz. Megadja az alkalmazás szerkezetét és vezérlési folyamatát, a fejlesztő pedig a kijelölt **bővítési pontokon** illeszti be a saját kódját. A Programozás 4 előadás az alkalmazásszervert is keretrendszerként mutatja be: infrastruktúrát és programozási modellt ad (például perzisztenciához), és futtatókörnyezetet biztosít a rá telepített alkalmazásoknak.

| | **Könyvtár** (*library*) | **Keretrendszer** (*framework*) |
|---|---|---|
| Ki irányít? | A saját kódunk hívja a könyvtárat. | A keretrendszer hívja a saját kódunkat (**IoC**). |
| Szerkezet | Nem szab szerkezetet. | Architektúrát, életciklust és konvenciókat ír elő. |
| Csere | Viszonylag könnyű. | Nehéz (*vendor lock-in*): a kód a keret fogalmaira épül. |
| Példa | Jackson, Apache Commons, Guava | Spring, Jakarta EE, Hibernate, Angular, JUnit |

```mermaid
flowchart TB
    subgraph F["Keretrendszer: ő hív minket"]
        direction TB
        FA["Keretrendszer<br/>(vezérlés, életciklus)"] -- "visszahív" --> FB["Saját kód<br/>@Controller, @Service"]
    end
    subgraph L["Könyvtár: mi hívjuk"]
        direction TB
        LA["Saját kód<br/>(main, vezérlés)"] -- "hív" --> LB["Könyvtár<br/>pl. Jackson"]
    end
```

A **Hollywood-elv** így szól: *„Don't call us, we'll call you”*. Ne mi hívjuk a keretrendszert, majd ő hív minket. Például nem mi írjuk meg a HTTP-kérést fogadó ciklust. A Spring `DispatcherServlet`-je hívja meg a `@GetMapping` metódusunkat, a JUnit pedig a `@Test` metódusainkat.

### 1.2. Tervezési fogalmak

| Fogalom | Lényege | Megjelenése a Springben |
|---|---|---|
| **Inversion of Control (IoC)** | Az objektumok létrehozását, összekapcsolását és a program vezérlését a keretrendszer végzi. Formái: DI, sablonmetódus, visszahívás (*callback*), eseménykezelő, Service Locator. | IoC-konténer, `JdbcTemplate` (sablonmetódus + callback), `@EventListener` |
| **Dependency Injection (DI)** | Az IoC egyik formája: a függőséget kívülről kapja az objektum (2. fejezet). | konstruktor-injektálás, `@Autowired` |
| **Laza csatolás** (*loose coupling*) | Az osztályok interfészen keresztül ismerik egymást, a konkrét megvalósítás cserélhető. | Interfész típusú függőség, `@Primary`, `@Qualifier`, `@Profile` |
| **Dependency Inversion Principle** (SOLID „D”) | A magas szintű modul absztrakciótól függ, nem a konkrét alacsony szintű modultól (SPECALK-06). | Az üzleti szolgáltatás `KonyvTar` interfészt kér, nem `JdbcKonyvTar`-t. |
| **Felelősségek szétválasztása** | Minden komponensnek egy feladata van. A rétegek szétválnak (SPECALK-04). | `@Controller` / `@Service` / `@Repository` sztereotípiák |
| **Átszövő feladatok** (*cross-cutting concerns*) | A naplózás, tranzakció és jogosultság sok osztályt érint. AOP-vel egy helyre gyűjthetők. | Spring AOP, `@Transactional`, `@PreAuthorize` |
| **Konvenció a konfiguráció helyett** | Ésszerű alapértelmezések, csak az eltérést kell megadni. | Spring Boot auto-konfiguráció, `application.properties` |
| **Deklaratív programozás** | Azt írjuk le, *mit* akarunk, nem azt, hogyan. | `@Transactional`, `@Cacheable`, `@Scheduled` |
| **Nem invazív, POJO-alapú** | Az üzleti osztálynak nem kell a keret osztályából örökölnie (szemben az EJB 2-vel). | Egyszerű Java-osztályok annotációval |
| **Tesztelhetőség** | Az injektált függőség helyettesíthető (mock, stub). | Egységteszt konténer nélkül, `@SpringBootTest`, `@MockitoBean` |

### 1.3. Implementációs fogalmak

| Fogalom | Jelentés |
|---|---|
| **Konténer** | Futásidejű környezet, amely komponensek életciklusát kezeli. Fajtái: IoC-konténer (Spring), servlet-konténer (Tomcat), EJB- és CDI-konténer (Jakarta EE). |
| **Komponens, bean** | A konténer által létrehozott és kezelt objektum. |
| **Konfigurációs metaadat** | Leírja, milyen beanek legyenek és hogyan kapcsolódjanak. Formája XML, annotáció vagy Java-konfiguráció. A konténer ebből **bean-definíciót** (*BeanDefinition*) épít: osztály, név, scope, függőségek, init- és destroy-metódus. |
| **Komponensszkennelés** | A konténer a megadott csomagokban megkeresi az annotált osztályokat (`@ComponentScan`). |
| **Autowiring** | Automatikus függőségfeloldás típus, majd név vagy minősítő szerint. |
| **Scope** | A bean élettartama és láthatósága (3. fejezet). |
| **Életciklus-callback** | A konténer hívja meg a létrehozás után és a leállítás előtt (`@PostConstruct`, `@PreDestroy`). |
| **Reflexió** | Futásidőben vizsgálja és hívja az osztályokat: konstruktort, mezőt, metódust, annotációt (SPECALK-07, 5. fejezet). |
| **Annotáció** | Metaadat a kódban, ezt a keretrendszer futásidőben (reflexióval) vagy fordításkor (annotációfeldolgozóval) értelmezi. |
| **Proxy** | Helyettesítő objektum, amely a valódi bean elé kerül, és extra viselkedést ad hozzá: tranzakciót, biztonságot, lusta betöltést, scope-váltást. A Spring AOP használhat JDK dinamikus proxyt interfészhez, illetve CGLIB-alosztályt. Az utóbbi interfész mellett is kérhető, `final` metódust viszont nem tud felüldefiniálni. |
| **Bővítési pont** | Ilyen a sablonmetódus, a visszahívás, a `BeanPostProcessor`, a Boot starter és az auto-konfiguráció. |
| **Profil, környezet** | Környezetfüggő beállítás és bean-készlet (`@Profile("dev")`, `application-prod.properties`). |

A keretrendszerek **ára**:
- tanulási görbe,
- „mágia”: a háttérben zajló proxyzás és auto-konfiguráció nehezíti a hibakeresést,
- lassabb indulás a reflexió miatt (erre válasz az AOT és a GraalVM natív image),
- a keretrendszerhez kötöttség.

---

## 2. A Dependency Injection programtervezési minta

### 2.1. A probléma és a megoldás

A kifejezést Martin Fowler vezette be 2004-ben, az *Inversion of Control Containers and the Dependency Injection pattern* című cikkében. Abból indult ki, hogy az „IoC” túl általános név arra, amit a konténerek csinálnak.

```java
// ROSSZ: az osztály maga hozza létre a függőségeit → szoros csatolás
class RendelesSzolgaltatas {
    private final KonyvTar tar = new JdbcKonyvTar("jdbc:oracle:thin:@db:1521/XE");
    private final Ertesito ertesito = new EmailErtesito();
    // tesztben nem cserélhető, a konfiguráció a kódba égett, a kapcsolatkezelés a konkrét tárolótól függ
}

// JÓ: a függőségeket kívülről kapja (konstruktor-injektálás)
class RendelesSzolgaltatas {
    private final KonyvTar tar;
    private final Ertesito ertesito;
    RendelesSzolgaltatas(KonyvTar tar, Ertesito ertesito) {   // interfészeket kér
        this.tar = tar;
        this.ertesito = ertesito;
    }
}
```

A minta **szereplői**:
- **kliens**: aki a függőséget használja (`RendelesSzolgaltatas`),
- **szolgáltatás**: amit használ, lehetőleg interfész mögött (`Ertesito`),
- **injektor** (összeállító): létrehozza a konkrét szolgáltatást és beadja a kliensnek. Ez lehet egy IoC-konténer, vagy keretrendszer nélkül a `main` (*composition root*, „tiszta DI”).

```mermaid
classDiagram
    direction LR
    class RendelesSzolgaltatas {
        -KonyvTar tar
        -Ertesito ertesito
        +rendel(isbn) String
    }
    class Ertesito {
        <<interface>>
        +kuld(uzenet) String
    }
    class EmailErtesito
    class SmsErtesito
    class Injektor {
        <<IoC-konténer>>
    }
    RendelesSzolgaltatas --> Ertesito : használja
    EmailErtesito ..|> Ertesito
    SmsErtesito ..|> Ertesito
    Injektor ..> EmailErtesito : létrehozza
    Injektor ..> RendelesSzolgaltatas : létrehozza, beadja a függőséget
```

**Előnyök:**
- laza csatolás, cserélhető megvalósítás,
- egységtesztben mock vagy stub adható be,
- a konfiguráció egy helyen van,
- a függőségek láthatók a konstruktorban,
- az életciklust (például a közös singletont) a konténer kezeli.

**Hátrányok:**
- közvetettebb kód, nehezebb követni, „ki hozta létre”,
- futásidejű hibák (hiányzó vagy kétértelmű bean) induláskor,
- a sok függőséget kérő konstruktor tervezési hibára utalhat (SRP-sértés).

### 2.2. Az injektálás módjai

| Mód | Spring-példa | Mikor? | Előny | Hátrány |
|---|---|---|---|---|
| **Konstruktor** | `RendelesSzolgaltatas(KonyvTar tar)` (egyetlen konstruktornál a Spring 4.3 óta `@Autowired` sem kell) | **kötelező** függőség, ez az ajánlott | `final` mező, megváltoztathatatlan objektum; a hiány már induláskor kiderül; konténer nélkül is tesztelhető | sok függőségnél hosszú konstruktor; körfüggőséget nem tud feloldani |
| **Setter (metódus)** | `@Autowired(required = false) void setNaplo(Naplo n)` | **opcionális** vagy utólag cserélhető függőség | hiányzó jelöltnél a hívás elmaradhat, ezért kell működő alapállapot | az objektum egy ideig hiányosan létezik; nem lehet `final` |
| **Mező** | `@Autowired private Naplo naplo;` | régi kód, tesztosztályok | tömör | csak reflexióval tölthető ki; kézi egységtesztben nehezebb behelyettesíteni; elrejti a függőségeket |

A régi irodalomban szerepel egy negyedik forma is, az **interfész-injektálás**. Ebben a kliens egy `setX` metódust előíró interfészt valósít meg. A Springben ennek a rokona az `ApplicationContextAware`-féle *Aware* interfész.

### 2.3. Kétértelműség feloldása: melyik beant kapom?

A Spring egyetlen kötelező függőségnél **típus szerint** választ. A gyakori esetek a következők.
- A `@Qualifier` a típusnak megfelelő jelöltek körét szűkíti. Akkor is számít, ha csak egy ilyen típusú bean van. A minősítő lehet például `sms`, és a bean neve is megfelelhet ennek.
- Egy megfelelő jelölt esetén azt kapjuk. Többnél egyetlen `@Primary` előnyben részesülhet. Más döntő feltétel híján a mező vagy paraméter neve segíthet. Java-paraméternél a Spring 6.1 óta ehhez `-parameters` fordítás kell.
- Ha nincs megfelelő bean, vagy több között nem lehet dönteni, a függő objektum létrehozása hibát jelez (`NoSuchBeanDefinitionException`, illetve `NoUniqueBeanDefinitionException`, gyakran egy `UnsatisfiedDependencyException` okaként). Mohó létrehozásnál ez induláskor, lustánál akár az első használatkor derül ki.

Egyéb lehetőségek:
- `List<Ertesito>` vagy `Map<String, Ertesito>`: az összes megvalósítás.
- `Optional<Ertesito>` vagy `@Autowired(required = false)`: opcionális függőség.
- `ObjectProvider<Ertesito>`: lusta lekérés, minden hívásra újra a konténertől.

```java
@Service("email") @Primary class EmailErtesito implements Ertesito { … }
@Service("sms")            class SmsErtesito   implements Ertesito { … }

@Service
class RendelesSzolgaltatas {
    RendelesSzolgaltatas(Ertesito alap,                          // @Primary → EmailErtesito
                         @Qualifier("sms") Ertesito sms,         // minősítő alapján → SmsErtesito
                         List<Ertesito> mind) { … }               // mindkettő
}
```

### 2.4. DI, Factory és Service Locator

| | `new` a kliensben | **Factory** | **Service Locator** | **Dependency Injection** |
|---|---|---|---|---|
| Ki hozza létre a függőséget? | a kliens | a gyár | a lokátor (registry) | az injektor vagy konténer |
| Ki kéri? | – | a kliens hívja a gyárat (*pull*) | a kliens kéri: `locator.get(Ertesito.class)` (*pull*) | senki: a kliens **megkapja** (*push*) |
| A kliens függ a … | konkrét osztálytól | gyártól | lokátortól (rejtett függőség!) | csak az interfésztől |
| Tesztelhetőség | rossz | közepes | közepes: a lokátort is be kell állítani | jó |

A Spring konténere mindkét szerepet tudja. A `ctx.getBean(...)` kifejezetten Service Locator-szerű használat, ezért alkalmazáskódban kerülendő. Az injektálás a DI-oldal.

### 2.5. DI más környezetekben

| Környezet | Eszköz | Megjegyzés |
|---|---|---|
| **Jakarta EE – CDI** | `@Inject`, `@Named`, `@Produces` | az `@Inject` és a `@Named` a Jakarta Inject, az `@Produces` a CDI része. A Spring is érti az `@Inject` annotációt. |
| **Google Guice** | `@Inject`, `Module.configure()` | futásidejű, könnyűsúlyú |
| **Dagger, Micronaut, Quarkus** | `@Inject` | az összeállítás egy részét fordítási vagy buildidőben végzik, eltérő mértékben |
| **.NET** | `AddSingleton` / `AddScoped` / `AddTransient` | beépített konténer. A „scoped” egy létrehozott hatókörre vonatkozik, weben ez jellemzően egy kérés. |
| **Angular** | `@Injectable({providedIn: 'root'})` | hierarchikus injektorok (Prog5 10) |

---

## 3. Scope-ok: meddig él egy bean?

### 3.1. A Spring scope-jai

A **scope** megmondja, hogy a konténer mikor ad **új példányt** egy bean-definícióból, és meddig tartja életben.

| Scope | Új példány … | Megadás | Tipikus használat |
|---|---|---|---|
| **singleton** (alapértelmezett) | konténerenként és bean-definíciónként **egy**. Az ApplicationContext alapból induláskor hozza létre, kivéve például a lusta beaneket. | – vagy `@Scope("singleton")` | állapotmentes szolgáltatások, repository-k, kontrollerek |
| **prototype** | minden **kikéréskor** (`getBean`) és minden **injektálási ponton** | `@Scope("prototype")` | állapotot hordozó munkapéldány, builder |
| **request** | HTTP-kérésenként | `@RequestScope` | a kéréshez tartozó azonosító, auditadat |
| **session** | HTTP-munkamenetenként | `@SessionScope` | felhasználói kosár, beállítások |
| **application** | `ServletContext`-enként (webalkalmazásonként) | `@ApplicationScope` | alkalmazásszintű közös adat |
| **websocket** | WebSocket-munkamenetenként | `@Scope("websocket")` | STOMP-kapcsolathoz kötött állapot |

- Az utolsó négy csak **webes** (`WebApplicationContext`) környezetben érhető el. Az óra négyet tanított (singleton, prototype, request, session), a hivatalos dokumentáció hatot sorol fel.
- **Saját scope** is regisztrálható: a `Scope` interfészt kell megvalósítani, és `CustomScopeConfigurer`-rel bejegyezni. Ilyen a beépített, de alapból be nem jegyzett `SimpleThreadScope` (szálanként egy példány).
- Összevetésül a **CDI** (Jakarta EE) scope-jai: `@ApplicationScoped`, `@SessionScoped`, `@RequestScoped`, `@ConversationScoped`, valamint az alapértelmezett `@Dependent`. Az utóbbi példánya a befogadó beanhez kötődhet, így megszüntetése eltér a Spring prototype kezelésétől.

```mermaid
flowchart LR
    subgraph APP["Alkalmazás = IoC-konténer: singleton és application scope"]
        S1["RendelesSzolgaltatas (singleton):<br/>1 példány mindenkinek"]
        subgraph SB["Session: Béla"]
            KB["Kosar<br/>(session)"]
            QB1["3. kérés:<br/>KeresKontextus"]
            KB ~~~ QB1
        end
        subgraph SA["Session: Anna"]
            KA["Kosar<br/>(session)"]
            QA1["1. kérés:<br/>KeresKontextus"]
            QA2["2. kérés:<br/>KeresKontextus"]
            KA ~~~ QA1 ~~~ QA2
        end
        S1 ~~~ SA
        S1 ~~~ SB
    end
```

> **A singleton scope nem a GoF Singleton minta.** A GoF Singleton osztályszinten, statikus mezővel garantál egyetlen példányt a JVM-ben (pontosabban a classloaderben). A Spring singleton **konténerenként és bean-definíciónként** egy példány. Ugyanabból az osztályból két különböző nevű bean két példány, és két konténerben is két példány lesz. Az osztály ettől még közönséges, `new`-val is példányosítható, és tesztben cserélhető.

### 3.2. Két tipikus csapda

**1. Állapot a singletonban.** Több kérés párhuzamosan használhatja ugyanazt a példányt. Ha egy `aktualisKosar` mezőben tároljuk a felhasználó adatát, a felhasználók egymás adatait látják, és versenyhelyzet alakul ki (SPECALK-07, 4.1). Megoldás: állapotmentes singleton, a kéréshez kötött adat metódusparaméterként vagy request- és session-scope-ú beanben.

**2. Szűkebb scope-ú bean egy tágabb scope-úban.** A singleton **egyszer** jön létre, így a függőségeit is egyszer kapja meg:
- **prototype a singletonban:** a singleton végig ugyanazt az egy prototype példányt tartja (a lenti futtatott példában a `#1` kosár). Ha minden használatkor új példány kell, a konténertől újra kell kérni: `ObjectProvider<Kosar>.getObject()`, `@Lookup` metódus vagy `Provider<Kosar>`.
- **request vagy session a singletonban:** egy induláskor létrehozott singleton esetében még nincs aktív kérés. Proxy nélkül ezért a kontextus el sem indul („Scope 'request' is not active for the current thread”). A megoldás a **scoped proxy**: a singleton egy proxyt kap, amely minden hívásnál az aktuális kérés vagy munkamenet példányához továbbít. A `@RequestScope` és a `@SessionScope` ezt alapból bekapcsolja (`proxyMode = TARGET_CLASS`). Sima `@Scope("request")` esetén kézzel kell kérni: `@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)`.

```mermaid
sequenceDiagram
    participant S as NaploSzolgaltatas<br/>(singleton)
    participant P as KeresKontextus-proxy<br/>(ezt kapta induláskor)
    participant R1 as KeresKontextus<br/>1. kérés
    participant R2 as KeresKontextus<br/>2. kérés
    Note over S,R2: 1. kérést kiszolgáló szál
    S->>P: azonosito()
    P->>R1: az aktuális kérés példánya
    R1-->>S: "a7f3…"
    Note over S,R2: 2. kérést kiszolgáló szál
    S->>P: azonosito()
    P->>R2: az aktuális kérés példánya
    R2-->>S: "c19e…"
```
**Miért metódust hívunk?** A proxy az `azonosito()` hívást továbbítja az aktuális kérés objektumához. A közvetlen mezőolvasást nem tudja átirányítani. Az alábbi osztályok önálló példát alkotnak.

```java
@Component @RequestScope                       // proxyMode = TARGET_CLASS alapból
class KeresKontextus {
    private final String id = UUID.randomUUID().toString();
    public String azonosito() { return id; }
}

@Component @Scope("prototype")
class Kosar { final List<String> tetelek = new ArrayList<>(); }

@Service
class NaploSzolgaltatas {
    private static final System.Logger log = System.getLogger(NaploSzolgaltatas.class.getName());
    private final KeresKontextus kontextus;    // valójában proxy
    private final ObjectProvider<Kosar> kosarak;
    NaploSzolgaltatas(KeresKontextus kontextus, ObjectProvider<Kosar> kosarak) {
        this.kontextus = kontextus;
        this.kosarak = kosarak;
    }
    void naplo(String uzenet) {
        log.log(System.Logger.Level.INFO, "[{0}] {1}", kontextus.azonosito(), uzenet);
    }
    Kosar ujKosar()           { return kosarak.getObject(); }                        // mindig új példány
}
```

---

## 4. Az IoC-konténer és működési elve

### 4.1. Mi az IoC-konténer?

Az **IoC-konténer** a keretrendszer azon része, amely a konfigurációs metaadat alapján
- **létrehozza** az alkalmazás objektumait (beanjeit),
- **feloldja és beinjektálja** a köztük lévő függőségeket,
- kezeli az **életciklusukat** (inicializálás, scope, megszüntetés),
- és köréjük **proxyt** tehet: tranzakció, biztonság, aszinkron hívás.

A 10. Prog5-dia képlete szerint: *üzleti objektumok (POJO) + konfigurációs utasítások → konténer → teljesen konfigurált, használatra kész rendszer.*

```mermaid
flowchart LR
    POJO["Üzleti osztályok<br/>(POJO-k)"] --> K["Spring IoC-konténer<br/>(ApplicationContext)"]
    CFG["Konfigurációs metaadat<br/>annotáció / Java-konfig / XML"] --> K
    K -- "létrehoz, összeköt" --> R["Teljesen konfigurált<br/>rendszer"]
```

A Spring két konténer-interfésze:

| | `BeanFactory` | `ApplicationContext` |
|---|---|---|
| Szerepe | az alap IoC-konténer: `getBean`, függőség-injektálás | a `BeanFactory` kiterjesztése, a **gyakorlatban ezt használjuk** |
| Singletonok | külön előpéldányosítás nélkül az első kéréskor jönnek létre | a nem lusta singletonok a `refresh()` során **mohón**, induláskor jönnek létre, így a konfigurációs hiba azonnal kiderül |
| Többlet | – | események (`ApplicationEvent`), i18n (`MessageSource`), erőforrás-betöltés, `Environment` és profilok, automatikus `BeanPostProcessor`-regisztráció (AOP, `@Transactional`) |
| Megvalósítások | `DefaultListableBeanFactory` | `AnnotationConfigApplicationContext`, `ClassPathXmlApplicationContext`; webes Boot-alkalmazásban `AnnotationConfigServletWebServerApplicationContext` |

### 4.2. A működés lépései

```mermaid
flowchart TD
    A["1. Metaadat beolvasása<br/>@ComponentScan, @Configuration + @Bean, XML"] --> B["2. BeanDefinition-ök<br/>osztály, név, scope, függőségek, init/destroy"]
    B --> C["3. BeanFactoryPostProcessor<br/>pl. ${...} helyőrzők, auto-konfiguráció feltételei"]
    C --> D["4. Függőségi gráf bejárása,<br/>singletonok létrehozása és injektálása"]
    D --> E["5. Kész kontextus<br/>injektált beanek, események"]
    E --> F["6. close(): destroy-callbackek"]
```

1. **A metaadat beolvasása.** Forrásai:
   - komponensszkennelés: `@Component`, `@Service`, `@Repository`, `@Controller`,
   - `@Configuration` osztályok `@Bean` metódusai,
   - XML `<bean>` elemek,
   - Boot alatt az auto-konfigurációs osztályok.
2. **Bean-definíciók.** Még **nem objektumok**, hanem receptek: melyik osztály, milyen scope, milyen függőségek, lusta-e, melyik az init- és a destroy-metódus.
3. **BeanFactoryPostProcessor.** Az objektumok létrehozása előtt módosíthatja a definíciókat, például feloldja a `${spring.datasource.url}` helyőrzőket.
4. **Példányosítás a függőségi gráf szerint.** A konstruktor meghívásához előbb annak paramétereit oldja fel. Mezőt és settert a példányosítás után tölt ki. A singletonokat gyorsítótárban tartja, a prototype-okat nem jegyzi meg.
   - **Körfüggőség** konstruktor-injektálással nem oldható fel: `BeanCurrentlyInCreationException`.
   - Setter- vagy mezőinjektálásnál a Spring „félkész” korai referenciával fel tudná oldani. A Spring Boot 2.6 óta azonban ez is alapból tiltott (`spring.main.allow-circular-references=false`). A körfüggőség tervezési hiba.
5. **Használat.** A beanek injektálva, készen állnak. A kontextus eseményeket is közvetít (`ContextRefreshedEvent`, saját események).
6. **Leállítás.** A `close()` hatására a konténer meghívja a singletonok destroy-callbackjeit.

### 4.3. Egy bean életciklusa

```mermaid
flowchart TD
    I["1. Példányosítás<br/>konstruktor + konstruktor-injektálás"] --> P["2. Tulajdonságok beállítása<br/>setter- és mezőinjektálás"]
    P --> AW["3. Aware-callbackek<br/>BeanNameAware, ApplicationContextAware"]
    AW --> B1["4. BeanPostProcessor – before<br/>itt fut le a @PostConstruct"]
    B1 --> IN["5. afterPropertiesSet(),<br/>majd az init-method"]
    IN --> B2["6. BeanPostProcessor – after<br/>itt készül el az AOP-proxy"]
    B2 --> R(["7. Használatra kész"])
    R --> D["8. Leállításkor: @PreDestroy,<br/>destroy(), destroy-method<br/>prototype-nál NEM hívódik"]
```

- A **`BeanPostProcessor`** a konténer legfontosabb bővítési pontja. Ezen keresztül működik az `@Autowired` és a `@PostConstruct` feldolgozása, és itt cseréli le a konténer a beant **proxyra** `@Transactional`, `@Async` vagy `@Cacheable` esetén. Ezért a kontextusban (és így az injektált referenciában is) a proxy van, nem az eredeti objektum.
- A **prototype** bean életciklusát a konténer csak a kiadásig kezeli: az init-callback lefut, a destroy-callback nem, a felszabadítás a kérő dolga (Prog5 00).
- Teljes `@Configuration` módban (`proxyBeanMethods = true`) egy másik `@Bean` metódus közvetlen hívása a konténeren át, a cél scope-ja szerint történik. `proxyBeanMethods = false` esetén ez közönséges Java-hívás. A függőség metódusparaméterként való átadása mindkét módban működik.

### 4.4. Futtatott példa: egy mini IoC-konténer 100 sorban

A konténer működési elve úgy mutatható be a legjobban, ha megírjuk a magját.
- Az alábbi program saját annotációkat használ, a Spring-beli megfelelőjük a megjegyzésekben áll.
- **Reflexióval** olvassa a metaadatot, és bean-definíciókat épít.
- Mohón létrehozza a singletonokat, a függőségeket típus, minősítő és elsődlegesség szerint oldja fel.
- Konstruktor- és mezőinjektálást végez, init-callbacket hív, és felismeri a körfüggőséget.
- JDK 17-tel lefordítva és lefuttatva (a kimenet lent látható).

A mini konténer csak a példához szükséges részhalmazt kezeli. Egyszálú, osztályonként egy konstruktort és egyedi beannevet vár, a minősítő itt pontosan a névvel egyezik. A Spring ennél többféle feloldási szabályt ismer.

```java
import java.lang.annotation.*;
import java.lang.reflect.*;
import java.util.*;

// ---- 1. Saját annotációk (a Spring-beli megfelelő a megjegyzésben)
@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.TYPE)      @interface Komponens { String value() default ""; } // @Component
@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.TYPE)      @interface Hatokor { String value(); }              // @Scope
@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.TYPE)      @interface Elsodleges {}                            // @Primary
@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.PARAMETER) @interface Minosito { String value(); }             // @Qualifier
@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.FIELD)     @interface Injektal {}                              // @Autowired (mezőn)
@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.METHOD)    @interface Inicializalo {}                          // @PostConstruct

// ---- 2. A konténer
final class MiniKontener {
    private record Definicio(String nev, Class<?> osztaly, boolean prototype, boolean elsodleges) {}

    private final List<Definicio> definiciok = new ArrayList<>();     // „BeanDefinition”-ök
    private final Map<String, Object> singletonok = new HashMap<>();  // singleton-gyorsítótár
    private final Set<String> keszulo = new LinkedHashSet<>();        // körfüggőség felismeréséhez

    MiniKontener(Class<?>... osztalyok) {
        for (Class<?> c : osztalyok) {                                 // (a) metaadat beolvasása
            Komponens k = c.getAnnotation(Komponens.class);
            if (k == null) continue;
            String nev = k.value().isEmpty() ? kisbetus(c.getSimpleName()) : k.value();
            Hatokor h = c.getAnnotation(Hatokor.class);
            if (definiciok.stream().anyMatch(d -> d.nev().equals(nev)))
                throw new IllegalStateException("ismétlődő beannév: " + nev);
            definiciok.add(new Definicio(nev, c, h != null && h.value().equals("prototype"),
                                         c.isAnnotationPresent(Elsodleges.class)));
        }
        for (Definicio d : definiciok)                                 // (b) singletonok mohó létrehozása
            if (!d.prototype()) peldany(d);
    }

    <T> T getBean(Class<T> tipus) { return tipus.cast(peldany(valaszt(tipus, null))); }

    private Definicio valaszt(Class<?> tipus, String minosito) {       // (c) feloldás típus szerint
        List<Definicio> jeloltek = definiciok.stream()
                .filter(d -> tipus.isAssignableFrom(d.osztaly()))
                .filter(d -> minosito == null || d.nev().equals(minosito)).toList();
        if (jeloltek.isEmpty())
            throw new IllegalStateException("nincs " + tipus.getSimpleName() + " típusú bean");
        if (jeloltek.size() == 1) return jeloltek.get(0);
        List<Definicio> elsok = jeloltek.stream().filter(Definicio::elsodleges).toList();
        if (elsok.size() == 1) return elsok.get(0);
        throw new IllegalStateException("nem egyértelmű: " + tipus.getSimpleName() + " → "
                + jeloltek.stream().map(Definicio::nev).toList());
    }

    private Object peldany(Definicio d) {
        if (!d.prototype() && singletonok.containsKey(d.nev())) return singletonok.get(d.nev());
        if (!keszulo.add(d.nev()))
            throw new IllegalStateException("körkörös függőség: " + String.join(" → ", keszulo) + " → " + d.nev());
        try {
            Constructor<?>[] konstruktorok = d.osztaly().getDeclaredConstructors();
            if (konstruktorok.length != 1)
                throw new IllegalStateException("egy konstruktor szükséges: " + d.nev());
            Constructor<?> k = konstruktorok[0];
            Parameter[] ps = k.getParameters();
            Object[] args = new Object[ps.length];
            for (int i = 0; i < ps.length; i++) {                      // (d) konstruktor-injektálás
                Minosito m = ps[i].getAnnotation(Minosito.class);
                args[i] = peldany(valaszt(ps[i].getType(), m == null ? null : m.value()));
            }
            k.setAccessible(true);
            Object o = k.newInstance(args);
            for (Field f : d.osztaly().getDeclaredFields())            // (e) mezőinjektálás
                if (f.isAnnotationPresent(Injektal.class)) {
                    f.setAccessible(true);
                    f.set(o, peldany(valaszt(f.getType(), null)));
                }
            for (Method m : d.osztaly().getDeclaredMethods())          // (f) inicializáló callback
                if (m.isAnnotationPresent(Inicializalo.class)) {
                    m.setAccessible(true);
                    m.invoke(o);
                }
            if (!d.prototype()) singletonok.put(d.nev(), o);           // (g) csak a singletont jegyzi meg
            return o;
        } catch (ReflectiveOperationException e) {
            throw new IllegalStateException(e);
        } finally {
            keszulo.remove(d.nev());
        }
    }

    private static String kisbetus(String s) { return Character.toLowerCase(s.charAt(0)) + s.substring(1); }
}

// ---- 3. Az „alkalmazás”: csak annotál, a konténert nem ismeri
interface Ertesito { String kuld(String uzenet); }

@Komponens("email") @Elsodleges
class EmailErtesito implements Ertesito { public String kuld(String u) { return "e-mail: " + u; } }

@Komponens("sms")
class SmsErtesito implements Ertesito { public String kuld(String u) { return "SMS: " + u; } }

@Komponens("push")
class PushErtesito implements Ertesito { public String kuld(String u) { return "push: " + u; } }

@Komponens @Hatokor("prototype")
class Kosar {
    private static int letrehozva;
    final int sorszam = ++letrehozva;
}

interface KonyvTar { String keres(String isbn); }

@Komponens
class MemoriaKonyvTar implements KonyvTar {
    private final Map<String, String> adat = new HashMap<>();
    @Inicializalo void betolt() {
        adat.put("963", "Egri csillagok");
        System.out.println("  [init] MemoriaKonyvTar feltöltve");
    }
    public String keres(String isbn) { return adat.getOrDefault(isbn, "nincs ilyen"); }
}

@Komponens
class RendelesSzolgaltatas {
    final KonyvTar tar; final Ertesito ertesito; final Ertesito sms; final Kosar kosar;
    RendelesSzolgaltatas(KonyvTar tar, Ertesito ertesito, @Minosito("sms") Ertesito sms, Kosar kosar) {
        this.tar = tar; this.ertesito = ertesito; this.sms = sms; this.kosar = kosar;
    }
    String rendel(String isbn) { return ertesito.kuld("megrendelve: " + tar.keres(isbn)); }
}

@Komponens
class Leltar {
    @Injektal KonyvTar tar;                                            // mezőinjektálás
    String egyet() { return "leltár: " + tar.keres("963"); }
}

@Komponens class A { A(B b) {} }
@Komponens class B { B(A a) {} }

public class DiDemo {
    public static void main(String[] args) {
        var ctx = new MiniKontener(EmailErtesito.class, SmsErtesito.class, Kosar.class,
                MemoriaKonyvTar.class, RendelesSzolgaltatas.class, Leltar.class);

        var r1 = ctx.getBean(RendelesSzolgaltatas.class);
        var r2 = ctx.getBean(RendelesSzolgaltatas.class);
        System.out.println("singleton: r1 == r2 → " + (r1 == r2));
        System.out.println(r1.rendel("963") + "   (@Elsodleges)");
        System.out.println(r1.sms.kuld("a csomag úton van") + "   (@Minosito(\"sms\"))");

        Kosar k1 = ctx.getBean(Kosar.class), k2 = ctx.getBean(Kosar.class);
        System.out.println("prototype: k1 #" + k1.sorszam + ", k2 #" + k2.sorszam + ", k1 == k2 → " + (k1 == k2));
        System.out.println("a singletonba injektált kosár: #" + r1.kosar.sorszam + " (r2-ben is #" + r2.kosar.sorszam + ")");

        System.out.println(ctx.getBean(Leltar.class).egyet());
        try { new Leltar().egyet(); }
        catch (NullPointerException e) { System.out.println("new Leltar(): NullPointerException (nem bean, nincs injektálás)"); }

        try { new MiniKontener(A.class, B.class); }
        catch (IllegalStateException e) { System.out.println(e.getMessage()); }
        try { new MiniKontener(SmsErtesito.class, PushErtesito.class).getBean(Ertesito.class); }
        catch (IllegalStateException e) { System.out.println(e.getMessage()); }
    }
}
```

Kimenet (`javac -encoding UTF-8 DiDemo.java && java DiDemo`):

```
  [init] MemoriaKonyvTar feltöltve
singleton: r1 == r2 → true
e-mail: megrendelve: Egri csillagok   (@Elsodleges)
SMS: a csomag úton van   (@Minosito("sms"))
prototype: k1 #2, k2 #3, k1 == k2 → false
a singletonba injektált kosár: #1 (r2-ben is #1)
leltár: Egri csillagok
new Leltar(): NullPointerException (nem bean, nincs injektálás)
körkörös függőség: a → b → a
nem egyértelmű: Ertesito → [sms, push]
```

**Mit mutat a kimenet?**

| Sor | Jelenség | Spring-megfelelő |
|---|---|---|
| `[init]` az első sorban | A singletonok **induláskor** jönnek létre, az init-callback az injektálás után fut. | `ApplicationContext` mohó inicializálás, `@PostConstruct` |
| `r1 == r2 → true` | Singleton: ugyanaz a példány. | alapértelmezett scope |
| `e-mail:` / `SMS:` | Két jelölt közül a `@Elsodleges`, illetve a megnevezett bean nyer. | `@Primary`, `@Qualifier` |
| `k1 #2, k2 #3` | Prototype: minden kikérésre új példány. | `@Scope("prototype")` |
| `#1 (r2-ben is #1)` | A singletonba **egyszer** injektált prototype nem cserélődik. | 3.2. pont, 2. csapda; megoldás az `ObjectProvider` |
| `new Leltar(): NullPointerException` | A `new`-val létrehozott objektum nem bean, a konténer nem tud róla, a mezője `null` marad. | ugyanígy a Springben |
| `körkörös függőség` | Konstruktor-körfüggőség nem oldható fel. | `BeanCurrentlyInCreationException` |
| `nem egyértelmű` | Két jelölt, egyik sem elsődleges. | `NoUniqueBeanDefinitionException` |

A valódi Spring-konténer ugyanezt csinálja, de jóval többet is tud:
- több metaadat-forrást kezel,
- `BeanPostProcessor`-láncot futtat,
- proxyt készít (AOP),
- gondoskodik a szálbiztos singleton-létrehozásról,
- támogatja a lusta (`@Lazy`) beaneket,
- eseményeket közvetít,
- leállításkor destroy-callbackeket hív.

---

## 5. A Spring keretrendszer

### 5.1. Mi a Spring, és miért jött létre?

A **Spring** nyílt forrású, átfogó infrastrukturális keretrendszer vállalati Java- (és Kotlin-) alkalmazásokhoz. A Prog5 előadás szerint az infrastruktúrát a Spring kezeli, így a fejlesztés az alapfeladatra összpontosíthat. Alapszolgáltatásai: **alkalmazáskonfiguráció, vállalati integráció, tesztelés és adatelérés**.

Az integráció kiterjed a kapcsolatpoolra, a tranzakciókra, a biztonságra, az üzenetkezelésre, a távoli elérésre és a gyorsítótárra.

| Év | Mérföldkő |
|---|---|
| 2002 | Rod Johnson: *Expert One-on-One J2EE Design and Development*. A könyv kódjából nőtt ki a Spring, a nehézkes EJB 2 alternatívájaként (POJO, IoC). |
| 2004 | Spring 1.0 (XML-konfiguráció) |
| 2007 | Spring 2.5: annotációs konfiguráció (`@Autowired`, `@Component`) |
| 2009 | Spring 3.0: Java-konfiguráció (`@Configuration`, `@Bean`), SpEL, REST-támogatás |
| 2014 | **Spring Boot 1.0** |
| 2017 | Spring 5: reaktív WebFlux, Kotlin-támogatás |
| 2022 | Spring 6 és Boot 3: Java 17 alapkövetelmény, a Java EE API-knál áttérés a `jakarta.*` névtérre (a Java SE `javax.sql` például marad), AOT és GraalVM natív image |
| 2025 | Spring 7 és Boot 4 |

### 5.2. A Spring Framework moduljai

A Spring Framework **modulokra** (külön JAR-okra) bomlik, csak azt kell behúzni, amire szükség van.

```mermaid
flowchart TB
    WEB["<b>Web</b><br/>spring-web<br/>spring-webmvc<br/>spring-webflux<br/>spring-websocket"]
    DATA["<b>Adatelérés, integráció</b><br/>spring-jdbc · spring-tx<br/>spring-orm · spring-r2dbc<br/>spring-oxm · spring-jms"]
    MSG["<b>Üzenetkezelés</b><br/>spring-messaging"]
    AOPM["<b>AOP, instrumentálás</b><br/>spring-aop<br/>spring-aspects<br/>spring-instrument"]
    TEST["<b>Test</b><br/>spring-test"]
    CORE["<b>Core Container</b><br/>spring-core · spring-beans<br/>spring-context<br/>spring-expression (SpEL)"]
    WEB --> CORE
    DATA --> CORE
    MSG --> CORE
    AOPM --> CORE
    TEST --> CORE
```

| Modulcsoport | Modulok | Mit ad? |
|---|---|---|
| **Core Container** | `spring-core`, `spring-beans`, `spring-context`, `spring-context-support`, `spring-expression` | Alapsegédletek, `BeanFactory`, `ApplicationContext` (események, i18n, erőforrások, `Environment`), ütemezés és gyorsítótár-integráció, **SpEL** (`@Value("#{...}")`). |
| **AOP és instrumentálás** | `spring-aop`, `spring-aspects`, `spring-instrument` | Proxyalapú AOP, AspectJ-integráció, betöltési idejű beszövés. |
| **Adatelérés és integráció** | `spring-jdbc`, `spring-tx`, `spring-orm`, `spring-r2dbc`, `spring-oxm`, `spring-jms` | `JdbcTemplate`; deklaratív tranzakciókezelés (`@Transactional`); JPA- és Hibernate-integráció; reaktív SQL; objektum–XML leképezés; JMS-üzenetküldés. |
| **Web** | `spring-web`, `spring-webmvc`, `spring-webflux`, `spring-websocket` | HTTP-alapok, `RestClient`, `WebClient`; **Spring MVC** (servlet-alapú, `DispatcherServlet`); **WebFlux** (reaktív, nem blokkoló); WebSocket. |
| **Üzenetkezelés** | `spring-messaging` | Üzenetabsztrakció, STOMP WebSocket fölött, `@MessageMapping`. |
| **Test** | `spring-test` | `TestContext`, `MockMvc`, integrációs tesztek, `@MockitoBean`. |

Az örökölt anyag a „Spring JDBC” alatt sorolja fel a Hibernate-et és a JPA-t. Pontosan: a Hibernate- és a JPA-integráció a **`spring-orm`** modul része, a `spring-jdbc` a nyers JDBC-t burkolja.

### 5.3. A Spring-ökoszisztéma: a Framework fölötti projektek

A szóbelin gyakran ezekre gondolnak „modulokként”. Pontosan ezek **külön projektek**, amelyek a Spring Frameworkre épülnek.

| Projekt | Mire való? | Kapcsolódó tétel |
|---|---|---|
| **Spring Boot** | Önállóan futtatható alkalmazás: auto-konfiguráció, **starterek**, beágyazott Tomcat vagy Jetty, `application.properties`/YAML, profilok, Actuator (health, metrikák) | Prog5 02 |
| **Spring Data** (JPA, JDBC, MongoDB, Redis…) | Repository-interfészekből generált adatelérés (`findByCim(...)`) | Prog5 07–08 |
| **Spring Security** | Hitelesítés és jogosultságkezelés, szűrőlánc, OAuth2 és JWT | SPECALK-10, Prog5 03 |
| **Spring Cloud** | Mikroszerviz-infrastruktúra: konfigurációs szerver, service discovery, gateway, circuit breaker | SPECALK-05 |
| **Spring Batch** | Kötegelt, nagy tömegű adatfeldolgozás | – |
| **Spring Integration, AMQP, Kafka** | Vállalati integrációs minták, üzenetsorok | SPECALK-05 |
| **Spring Session** | Munkamenet-tárolás Redisben vagy adatbázisban, fürtözött környezetben | – |
| **Spring GraphQL, Spring AI** | GraphQL-végpontok; LLM-integráció | – |

**Spring és Spring Boot – nem ugyanaz!**
- A **Spring Framework** a konténer és a modulok.
- A **Spring Boot** egy erre épülő „véleményes” (*opinionated*) indító réteg, amely a konfigurációt automatizálja. Részletek: Prog5 02.

```java
@SpringBootApplication   // = @SpringBootConfiguration (@Configuration) + @EnableAutoConfiguration + @ComponentScan
public class KonyvtarApplication {
    public static void main(String[] args) {
        SpringApplication.run(KonyvtarApplication.class, args);   // ApplicationContext létrehozása + refresh()
    }
}
```

Az auto-konfiguráció **feltételes** bean-definíciókat tartalmaz:
- `@ConditionalOnClass`: van-e adott osztály a classpathon,
- `@ConditionalOnMissingBean`: nincs-e már saját bean,
- `@ConditionalOnProperty`: be van-e kapcsolva az adott tulajdonság.

Ha a Boot egy adott bean hiányához köti az alapértelmezést, akkor a megfelelő saját bean miatt ez a feltétel nem teljesül. Ez nem általános felülírás. Két saját, azonos típusú bean például továbbra is okozhat kétértelműséget.

### 5.4. Háromféle konfiguráció ugyanarra

Három alternatíva ugyanarra a feladatra. A példákban válassz egyet, így nem regisztrálod kétszer ugyanazt a komponenst.

```xml
<!-- 1. XML (Spring 1.0 óta) -->
<bean id="konyvTar" class="hu.pte.konyvtar.MemoriaKonyvTar" init-method="betolt"/>
<bean id="rendelesSzolgaltatas" class="hu.pte.konyvtar.RendelesSzolgaltatas" scope="singleton">
    <constructor-arg ref="konyvTar"/>
</bean>
```

```java
// 2. Annotáció + komponensszkennelés (Spring 2.5 óta)
@Repository
class MemoriaKonyvTar implements KonyvTar {
    @PostConstruct void betolt() { … }
}
@Service
class RendelesSzolgaltatas {
    RendelesSzolgaltatas(KonyvTar tar) { … }
}

// 3. Java-konfiguráció (Spring 3.0 óta): külső, nem saját osztályokhoz is
@Configuration
class KonyvtarKonfig {
    @Bean(initMethod = "betolt")
    KonyvTar konyvTar() { return new MemoriaKonyvTar(); }

    @Bean
    RendelesSzolgaltatas rendelesSzolgaltatas(KonyvTar tar) { return new RendelesSzolgaltatas(tar); }
}
```

| | Annotáció | XML | Java-konfiguráció |
|---|---|---|---|
| Mire jó? | gyakran változó saját beanek | infrastruktúra, statikus beanek | infrastruktúra, külső osztályok, feltételes beanek |
| Előny | gyors fejlesztés, a konfiguráció az osztály mellett van | központi; idegen osztályra is alkalmazható; fordítás nélkül módosítható | típusbiztos, refaktorálható, IDE-támogatás, tetszőleges Java-logika |
| Hátrány | szétszóródik; csak saját kódra tehető | bőbeszédű, nem típusbiztos, sokan nem szeretik | a beállítás kódban van |

A Prog5 dia konklúziója szerint **vegyesen** érdemes használni őket. A mai Spring Boot gyakorlat: saját osztályra annotáció, infrastruktúrára `@Configuration` + `@Bean`, XML csak örökölt rendszerekben.

### 5.5. AOP és MVC röviden

**Spring AOP.** A konténer a bean köré **proxyt** tesz. A proxy a metódushívás előtt, után vagy körülötte lefuttatja az átszövő feladatot, ez az *advice*. Hogy melyik metódusokra, azt a *pointcut* választja ki. Ezen alapul az `@Transactional`, a `@PreAuthorize`, az `@Async` és a `@Cacheable`.

Vizsgacsapda a **self-invocation**: a `this.masikMetodus()` belső hívás nem megy át a proxyn, ezért a hívott metódus annotációja hatástalan. Részletesen: Prog5 00, 3. fejezet.

**Spring MVC.** Front controller minta.
- A `DispatcherServlet` fogadja a kérést, a `HandlerMapping` megkeresi a `@Controller` vagy `@RestController` metódust.
- A megfelelő `HandlerAdapter` meghívja a kezelőt. HTML-válasznál a `ViewResolver` a névhez nézetet keres, a `View` a modellből előállítja a választ. `@ResponseBody` esetén egy `HttpMessageConverter` írja a választ, például JSON-ként.
- Klasszikus webalkalmazásban a `DispatcherServlet` a `web.xml`-ben szerepel, Servlet 3.0 óta `WebApplicationInitializer`-rel is regisztrálható. Spring Bootban az auto-konfiguráció regisztrálja.
- Részletesen: SPECALK-07 (2.2) és Prog5 01.

### 5.6. Tesztelés Springgel

Az egységteszt a 4.4. rész négyparaméteres `RendelesSzolgaltatas` osztályát használja. Az integrációs vázlat külön Spring-alkalmazást feltételez, egyetlen `Ertesito` beannel.

```java
// Egységteszt: NINCS konténer, a konstruktor-injektálás miatt kézzel összerakható
@Test
void rendeles_az_atadott_ertesitovel() {
    Ertesito mock = Mockito.mock(Ertesito.class);
    when(mock.kuld(anyString())).thenReturn("ok");
    var szolg = new RendelesSzolgaltatas(isbn -> "Egri csillagok", mock, mock, new Kosar());
    assertEquals("ok", szolg.rendel("963"));
}

// Integrációs teszt: a teljes kontextus felépül, egy bean mockra cserélve
@SpringBootTest
class RendelesIT {
    @Autowired RendelesSzolgaltatas szolg;
    @MockitoBean Ertesito ertesito;                  // Spring 6.2 / Boot 3.4 óta; korábban @MockBean
    @Test void felepul() { assertNotNull(szolg); }
}
```

---

## 6. Gyakori tévedések

1. **„Az alkalmazás indulásakor a `@Bean` annotációval jelzett osztályokat létrehozza a Spring.”** (örökölt anyag) A `@Bean` **metódusra** kerül, egy `@Configuration` osztályon belül. Osztályt a `@Component` és a sztereotípiái (`@Service`, `@Repository`, `@Controller`) jelölnek.
2. **„A bean használat után visszakerül a konténerbe.”** (örökölt anyag) Nincs kölcsönzés vagy pool. A singleton egyetlen, mindenki által egyszerre használt példány. A prototype-ot a konténer kiadja és elfelejti. Poolozás csak külön eszközzel van, például adatbázis-kapcsolatpoollal.
3. **„A Bean-eknek 4 scope megadás lehetséges.”** Az óra négyet tanított. A Spring-dokumentáció hatot sorol fel (plusz `application` és `websocket`), és saját scope is definiálható.
4. **„Prototype: minden hívásra új példány.”** Nem metódushívásra, hanem minden **konténerbeli kikérésre**, illetve injektálási pontra. A singletonba egyszer injektált prototype végig ugyanaz (a futtatott példában `#1`).
5. **„Az IoC és a DI ugyanaz.”** Az IoC az általános elv, a DI annak egy formája. IoC a sablonmetódus, a callback és az eseménykezelő is.
6. **„A Spring singleton a GoF Singleton.”** A Spring singleton konténerenként és definíciónként egy példány, az osztály közönséges marad (3.1).
7. **„A mezőinjektálás a legjobb, mert a legrövidebb.”** Az ajánlott a konstruktor-injektálás: `final` mezőt enged, a hiány példányosításkor kiderülhet, és konténer nélkül is tesztelhető.
8. **„Egyetlen konstruktornál kötelező az `@Autowired`.”** A Spring 4.3 óta nem kell.
9. **„A `new` dönti el, hogy bean-e.”** Az objektumot a konténer regisztrációja és kezelése teszi beanné. Egy `@Bean` metódusban `new`-val gyártott objektum is lehet bean, a kliensben külön létrehozott példányt a Spring magától nem kezeli.
10. **„A singleton állapotot is tárolhat a felhasználónak.”** Minden szál közösen használja, ezért versenyhelyzet és adatszivárgás lesz belőle. A felhasználói adat paraméterbe vagy session-scope-ú beanbe való.
11. **„A singletonnak mindig jó a közvetlen request-függőség.”** Aktív kérés híján a feloldás hibát adhat. Használj `@RequestScope` proxyt vagy kérés közben lekért `ObjectProvider`-t.
12. **„A prototype bean `@PreDestroy` metódusát is meghívja a konténer.”** Nem hívja meg, a felszabadítás a kérő dolga.
13. **„A `BeanFactory` és az `ApplicationContext` ugyanaz.”** Az `ApplicationContext` a bővebb: mohó singleton-létrehozás, események, i18n, profilok, automatikus postprocesszorok.
14. **„A Spring és a Spring Boot ugyanaz.”** A Boot a Frameworkre épülő automatikus konfiguráció és futtatási réteg. Önmagában nem helyettesíti a Springet.
15. **„A DispatcherServlet-et a web.xml-ben kell beállítani.”** (örökölt anyag) Klasszikus WAR-alkalmazásban igen, Servlet 3.0 óta Java-kóddal is regisztrálható, Spring Bootban pedig automatikus.
16. **„A Spring Security, Data, Boot a Spring Framework moduljai.”** Ezek külön projektek. A Framework moduljai a `spring-core`, `spring-beans`, `spring-context`, `spring-aop`, `spring-jdbc`, `spring-tx`, `spring-orm`, `spring-web`, `spring-webmvc`, `spring-webflux`, `spring-test` stb.
17. **„A körfüggőséget a Spring mindig feloldja.”** Két, egymást közvetlenül konstruktorban igénylő bean nem hozható létre így. Mezőinjektálásnál a Boot 2.6 óta alapból szintén hibát ad.

---

## Szóbeli próba

- **Mi a különbség egy könyvtár és egy keretrendszer között?** A könyvtárat mi hívjuk, a keretrendszer hív minket (IoC, Hollywood-elv). A keret szerkezetet és életciklust ír elő, és bővítési pontokat ad.
- **Mit jelent a DI, és mi a három módja?** Az objektum kívülről kapja a függőségeit, nem maga hozza létre őket. Konstruktoron (kötelező függőség, ajánlott), setteren (opcionális) vagy mezőn (tömör, de rejtett és nehezen tesztelhető) át.
- **Két `Ertesito` megvalósítás van. Melyiket kapom?** A `@Qualifier` szűkíti a jelölteket. Ha több marad, az egyetlen `@Primary`, egyébként például a névegyezés dönthet. Ha az egyértékű függőség továbbra sem egyértelmű, a bean létrehozása meghiúsul (`NoUniqueBeanDefinitionException`).
- **Sorolja fel a scope-okat!** Singleton (alapértelmezett, bean-definíciónként és konténerenként egy), prototype (kikérésenként új), request, session, application, websocket. Az utóbbiak csak webes környezetben vannak.
- **Mi történik, ha prototype-ot injektálok singletonba?** Egyszer kap egy példányt, és az nem cserélődik. Új példányhoz `ObjectProvider`, `@Lookup` vagy `Provider` kell.
- **Mi az IoC-konténer, és hogyan működik?** Metaadatból bean-definíciókat épít, majd a függőségi gráf szerint létrehozza, injektálja és inicializálja a beaneket (singletont mohón). A `BeanPostProcessor`-ok proxyt tehetnek köréjük, leállításkor pedig destroy-callbacket hív.
- **Mi a különbség a `BeanFactory` és az `ApplicationContext` között?** Az utóbbi a bővebb: mohó inicializálás, események, i18n, `Environment` és profilok, automatikus AOP és tranzakció.
- **Hol jön létre a `@Transactional` proxy?** Egy `BeanPostProcessor` inicializálás utáni lépésében. A kontextusban és az injektált referenciában a proxy van.
- **Milyen Spring-modulokat ismer?** Core Container (core, beans, context, SpEL), AOP, adatelérés (jdbc, tx, orm, r2dbc, jms), web (web, webmvc, webflux, websocket), messaging, test. Ráépülő projektek: Boot, Data, Security, Cloud, Batch.
- **Mi az a `@SpringBootApplication`?** A `@Configuration`, az `@EnableAutoConfiguration` és a `@ComponentScan` összevonása.
- **Miért jobb a konstruktor-injektálás a mezőinjektálásnál?** Megváltoztathatatlan, `final` mező lehet; a hiányzó függőség már induláskor kiderül; konténer nélkül, egyszerű `new`-val tesztelhető; és látszik, ha túl sok a függőség.

---

## Források

- [Hivatalos tételsor](../../README.md#specalk), `spec-alk-2022-hu-221024020330.pdf`, SPECALK-2022-9. Összevetéshez `SPECALK_9.pdf`, 1–6. o.
- `00_spring.pdf`, 9–13., 18–23. dia (IoC, konfiguráció, MVC), `02_spring_boot.pdf`, 4–8. dia (scope, Boot).
- [Spring – hatókörök és proxyk](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html), [minősítők](https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired-qualifiers.html), [életciklus](https://docs.spring.io/spring-framework/reference/core/beans/factory-nature.html), [konfigurációs módok](https://docs.spring.io/spring-framework/reference/core/beans/java/basic-concepts.html), [proxyzás](https://docs.spring.io/spring-framework/reference/core/aop/proxying.html).
- [DispatcherServlet](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/servlet/DispatcherServlet.html), [Spring Boot – automatikus konfiguráció](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/autoconfigure/EnableAutoConfiguration.html).
