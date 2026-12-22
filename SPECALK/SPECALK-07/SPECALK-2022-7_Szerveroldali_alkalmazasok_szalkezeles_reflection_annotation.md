# SPECALK-2022-7 – Szerveroldali alkalmazások: felépítés, szálkezelés, Reflection és Annotation

> Ismertesse a szerver oldali alkalmazások működését és felépítését! (Választhat az Enterprise Java, Spring, NodeJS vagy ASP.NET technológiák közül.)
> - Ismertesse a szálkezelést, a kritikus pontjait és azok megoldási lehetőségét, Reflection és Annotation lényegét!
> - Ismertesse a fentiek felhasználási területeit.
> - Milyen keretrendszerek milyen módon épülnek a fenti apparátusokra.

**A felelet váza:**

1. mi a szerveroldali alkalmazás; a választott technológia: **Java, Jakarta EE és Spring**, röviden összevetve a Node.js-sel és az ASP.NET-tel;
2. felépítés: alkalmazásszerver, servlet-konténer, servlet életciklusa, egy kérés útja (szekvenciaábra), Spring Boot;
3. szálkezelés: szál, életciklus, szálkészlet, „szál kérésenként” modell, és miért veszélyes az állapot a singletonban;
4. kritikus pontok és megoldásaik:
   - versenyhelyzet, láthatóság, holtpont, éheztetés,
   - mindegyikhez **futtatott** Java-példa;
5. Reflection: lényege, lehetőségei, ára, dinamikus proxy;
6. Annotation: lényege, meta-annotációk, feldolgozás fordításkor és futáskor;
7. **hogyan épül rájuk egy keretrendszer**: egy saját mini keretrendszer, futtatva; utána a Spring, a Jakarta EE, a Hibernate, a Jackson, a JUnit és a Lombok;
8. felhasználási területek, gyakori tévedések.

A tétel a három technológiát (szál, reflexió, annotáció) egyetlen kérdéssé fűzi össze. A szerveroldali keretrendszerek **mindhármat** használják:

- a kéréseket **párhuzamos szálakon** szolgálják ki,
- a programozó osztályait **annotációk** írják le,
- a keretrendszer ezeket **reflexióval** olvassa ki, és ennek alapján hozza létre, köti össze és hívja meg az objektumokat.

## 1. A szerveroldali alkalmazás

A **szerveroldali alkalmazás** egy szerveren folyamatosan futó program. Hálózati kéréseket fogad (jellemzően HTTP), üzleti logikát futtat, adatbázist és más rendszereket ér el, és választ küld: HTML-oldalt, JSON-t vagy fájlt.

**Mitől más, mint egy asztali program?**

- **Sok egyidejű felhasználó:** a kéréseket párhuzamosan kell kiszolgálni, ezért kell a szálkezelés.
- **Hosszú futás:** napokig, hónapokig fut. A memóriaszivárgás vagy egy elakadt szál felhalmozódik.
- **Állapotkezelés:** a HTTP állapotmentes, ezért a felhasználói állapot munkamenetben (*session*, sütiben tárolt azonosító), tokenben vagy adatbázisban él.
- **Infrastruktúra-szolgáltatások:** tranzakció, biztonság, kapcsolatkészlet, naplózás. Ezeket a futtatókörnyezet vagy a keretrendszer adja.

| Technológia | Futtatókörnyezet | Párhuzamossági modell | Konfiguráció, metaadat |
|---|---|---|---|
| **Jakarta EE** (korábban Java EE, Enterprise Java) | Alkalmazásszerver: WildFly, GlassFish, WebLogic, WebSphere. Csak web: Tomcat, Jetty. | Szálkészlet, kérésenként egy szál. A konténer kezeli a szálakat. | annotációk (`@WebServlet`, `@Stateless`, `@Inject`, `@Entity`) és XML (`web.xml`) |
| **Spring / Spring Boot** | Beágyazott Tomcat egy futtatható JAR-ban, vagy WAR egy servlet-konténerben | Szálkészlet (Spring MVC). Reaktív eseményhurok (WebFlux). Java 21-től virtuális szálak. | annotációk (`@Component`, `@Autowired`, `@GetMapping`), Java-konfiguráció, `application.properties` |
| **Node.js** (Express, NestJS) | V8 JavaScript-motor | **Egyszálú eseményhurok**, nem blokkoló I/O. CPU-igényes munkára `worker_threads`. | middleware-függvények, a NestJS-ben TypeScript-dekorátorok (`@Controller`, `@Get`) |
| **ASP.NET Core** | Kestrel webszerver, .NET CLR | Szálkészlet, `async`/`await` feladatok | attribútumok (`[HttpGet]`, `[Authorize]`), beépített DI-konténer |

A továbbiakban a **Java (Jakarta EE és Spring)** a kiválasztott technológia, mert a Programozás 4 (JSP, Java EE) és a Programozás 5 (Spring Boot) is erre épül.

## 2. Felépítés és működés Javában

### 2.1. Alkalmazásszerver és servlet-konténer

**Az alkalmazásszerver** a Programozás 4 összefoglaló előadása szerint:

- **Indulás után** elindul a fő szál (*main thread*), és felépíti a **konténereket**. Elindítja a telepített alkalmazásokat, figyeli a hálózati portokat, és kiszolgálja a kéréseket.
- **Telepítés** (*deploy*):
  - **minden alkalmazás saját ClassLoadert** kap, ezért az alkalmazások osztályai el vannak szigetelve egymástól,
  - mindegyik saját **kontextus-URL-t** kap: `http(s)://<szerver>:<port>/<contextURL>/…`.
- Az alkalmazásszerver **kérésenként új szálat** (a gyakorlatban a szálkészletből egy szabad szálat) ad.
- Az 5. előadás szerint **saját szálat indítani tilos**: a szálakat a konténer kezeli. Ha párhuzamos munka kell, a konténer által menedzselt végrehajtót kell kérni:
  - Jakarta EE-ben a `ManagedExecutorService`,
  - Springben a `TaskExecutor` vagy az `@Async`.

**A servlet-konténer** (Tomcat, Jetty) a kérés–válasz alapszolgáltatást adja.

- **Servlet:** Java-osztály (`HttpServlet`), amely HTTP-kérésekre válaszol: `doGet`, `doPost`.
- A **JSP** is servletté fordul.
- **Filterek** (például naplózás, hitelesítés, karakterkódolás): a kérés a servlet előtt átmegy rajtuk.
- **Listenerek:** az alkalmazás, a munkamenet és a kérés eseményeire (létrehozás, megszűnés, attribútumváltozás) reagálnak.
- **Csomagolás:** WAR (`WEB-INF/web.xml`, `WEB-INF/classes`, `WEB-INF/lib`), illetve EAR (több modul, EJB), lásd SPECALK-03 és SPECALK-04.

**A servlet életciklusa** (Prog4, 4. előadás, 18. dia):

```mermaid
flowchart LR
    L["A konténer betölti<br/>és példányosítja<br/>(egyszer)"] --> I["init()<br/>egyszer, az első kérés<br/>előtt vagy induláskor"]
    I --> S["service() → doGet() / doPost()<br/>MINDEN kérésre,<br/>a kérés saját szálán"]
    S --> S
    S --> D["destroy()<br/>egyszer, leállításkor<br/>vagy újratelepítéskor"]
```

A servletből **egyetlen példány** van, ezt használja **minden** kérés, mindegyik a **saját szálán**. Ezért **egy servlet példánymezője közös állapot**, és ebből versenyhelyzet lesz (lásd 4. fejezet).

### 2.2. Egy kérés útja Spring Boot alkalmazásban

```mermaid
sequenceDiagram
    participant B as Böngésző / kliens
    participant T as Tomcat<br/>(connector + szálkészlet)
    participant F as Filterlánc<br/>(Spring Security)
    participant DS as DispatcherServlet
    participant C as @RestController
    participant S as @Service (proxy)
    participant R as Repository
    B->>T: HTTP GET /api/books/42
    Note over T: szabad szál a<br/>készletből (http-nio-…)
    T->>F: ugyanazon a szálon
    F->>DS: hitelesítve (SecurityContext a ThreadLocalban)
    DS->>C: @GetMapping alapján kiválasztott metódus
    C->>S: findBook(42)
    Note over S: @Transactional:<br/>tranzakció a szálhoz kötve
    S->>R: findById(42)
    R-->>S: Book
    S-->>C: BookDto
    C-->>DS: objektum → JSON (Jackson)
    DS-->>B: 200 OK + JSON
    Note over T: a szál visszakerül a készletbe
```

**Spring Boot:**

- a `spring-boot-starter-web` a beágyazott Tomcatet is behozza, így a futtatható JAR maga indítja a servlet-konténert (Prog5 02. tétel),
- a **DispatcherServlet** az egyetlen „front controller” servlet,
- a programozó a kezelőket annotációkkal jelöli (`@RestController`, `@GetMapping`),
- a keretrendszer ezeket induláskor **reflexióval** felderíti (7. fejezet).

## 3. Szálkezelés

### 3.1. Szál és folyamat

- A **folyamat** (*process*) saját memóriatérrel futó program, például egy JVM.
- A **szál** (*thread*) a folyamaton belüli végrehajtási egység, **saját veremmel** és utasításszámlálóval. Viszont **közös kupacon** (*heap*) osztozik a többi szállal, vagyis közösek az objektumok, ezért gyors a kommunikáció, és ezért kell a szinkronizáció.
- Több szál **párhuzamosan** (több magon egyszerre) vagy **konkurensen** (időosztással felváltva) futhat.
- Az OS-szintű ütemezést lásd NETCOMP-08, a kölcsönös kizárást és a holtpontot NETCOMP-09 és NETCOMP-10.

**Szál létrehozása Javában:**

```java
Thread t1 = new Thread(() -> System.out.println("Runnable lambdával"));   // Runnable
t1.start();                       // új szálon fut le a run(); a sima t1.run() a hívó szálon futna!

ExecutorService pool = Executors.newFixedThreadPool(8);                   // ajánlott: szálkészlet
Future<Integer> eredmeny = pool.submit(() -> 6 * 7);                      // Callable: értéket ad
System.out.println(eredmeny.get());                                       // 42 (blokkol, amíg kész)
pool.shutdown();
```

**A három fő eszköz:**

- `Thread` leszármazott vagy `Runnable` (érték nélkül): a kapott jegyzet ezt a két módot említi,
- `Callable<V>` (értéket és kivételt ad vissza),
- **`ExecutorService`**: a szálak újrafelhasználása, a feladatok sorba állítása.

**Egy szál csak egyszer indítható.** Leállítani **kooperatívan**, az `interrupt()` jelzéssel lehet: a szálnak magának kell ellenőriznie és kilépnie. A `Thread.stop()` elavult és veszélyes.

**A szál életciklusa** (`Thread.State`):

```mermaid
flowchart LR
    N(["NEW<br/>létrehozva"]) -- "start()" --> R(["RUNNABLE<br/>futásra kész vagy fut"])
    R -- "synchronized blokkra<br/>vár (foglalt zár)" --> B(["BLOCKED"])
    B -- "megkapta a zárat" --> R
    R -- "wait(), join(),<br/>park()" --> W(["WAITING"])
    W -- "notify(), a másik<br/>szál végzett" --> R
    R -- "sleep(ms), wait(ms),<br/>join(ms)" --> TW(["TIMED_WAITING"])
    TW -- "lejárt / jelzést kapott" --> R
    R -- "run() véget ért<br/>vagy kivétel" --> T(["TERMINATED"])
```

### 3.2. A szerver párhuzamossági modelljei

| Modell | Működés | Előny | Hátrány |
|---|---|---|---|
| **Szál kérésenként, szálkészletből** (Tomcat, Spring MVC) | Minden kérés a készlet egy szálán fut végig. Blokkoló I/O (adatbázis, HTTP) alatt a szál vár. | Egyszerű, szekvenciális kód, a hibakeresés könnyű. | Egy szálnak MB-nyi verem kell, ezért a készlet mérete (például 200) korlátozza az egyidejű kérések számát. |
| **Eseményhurok, nem blokkoló I/O** (Node.js, Spring WebFlux, Netty) | Kevés szál, az I/O-ra nem várnak, visszahívás vagy reaktív folyam kezeli az eredményt. | Nagyon sok egyidejű kapcsolat, kevés memória. | Bonyolultabb kód. Egy CPU-igényes vagy blokkoló hívás megakasztja az egész hurkot. |
| **Virtuális szálak** (Java 21, Project Loom) | A JVM kezeli az olcsó virtuális szálakat. Blokkoláskor a hordozó OS-szál felszabadul. | Szekvenciális kód és mégis nagy skálázhatóság. Spring Bootban `spring.threads.virtual.enabled=true`. | Hosszú `synchronized` blokkok és natív hívások visszafoghatják. |
| **async/await** (ASP.NET, C#) | Az `await`-nél a szál visszakerül a készletbe, a folytatás egy szabad szálon fut. | olvasható aszinkron kód | Az aszinkronitás „ragályos”: a hívási láncon végig async kell. |

**Szálhoz kötött kontextus** (`ThreadLocal`): a keretrendszerek az adott kéréshez tartozó adatot a **szálhoz** kötik. Ilyen a bejelentkezett felhasználó (Spring Security `SecurityContextHolder`), a tranzakció és az adatbázis-kapcsolat (Spring `TransactionSynchronizationManager`), és a naplózási kontextus (MDC). Ezért működik „magától”, és ezért kell vigyázni, ha a munkát egy másik szálra adjuk át.

## 4. A szálkezelés kritikus pontjai és megoldásaik

### 4.1. Versenyhelyzet (*race condition*) – futtatott példa

Ha több szál **közös, módosítható** adatot ír, és nincs összehangolás, az eredmény az ütemezéstől függ.

- A `szamlalo++` **nem atomi**: olvas, növel, visszaír.
- Két szál ugyanazt az értéket olvashatja, és az egyik növelés **elveszik**.
- Ez a „check-then-act” hibák alapmintája is (a kapott jegyzet nullával osztásos példája).

```java
static int nemVedett = 0;                          // közös, védelem nélkül
static int szinkronizalt = 0;
static final Object zar = new Object();
static final AtomicInteger atomi = new AtomicInteger();

ExecutorService pool = Executors.newFixedThreadPool(8);   // 8 „kéréskezelő” szál
for (int i = 0; i < 8; i++) {
    pool.submit(() -> {
        for (int j = 0; j < 100_000; j++) {
            nemVedett++;                                  // olvas–növel–visszaír: NEM atomi
            synchronized (zar) { szinkronizalt++; }       // kölcsönös kizárás
            atomi.incrementAndGet();                      // CAS-alapú atomi művelet
        }
    });
}
```

Lefuttatva (JDK 17, 8 szál):

| Számláló | Elvárt | Kapott |
|---|---|---|
| nem védett `int` | 800 000 | **793 567** (futásonként más, kevesebb) |
| `synchronized` | 800 000 | 800 000 |
| `AtomicInteger` | 800 000 | 800 000 |

**Szerveroldali megfelelője:** egy servlet vagy egy Spring **singleton bean** példánymezője közös minden kérés között (Prog5 02. tétel, „állapot a singletonban” vizsgacsapda). Ezért:

- a controllerek, szolgáltatások és repositoryk legyenek **állapotmentesek** (csak `final`, változatlan függőségeket tároljanak),
- a kéréshez tartozó adat **lokális változóban**, metódusparaméterben vagy kérés/session scope-ú beanben legyen.

### 4.2. A megoldások eszköztára

| Eszköz | Mit ad? | Mikor? |
|---|---|---|
| **`synchronized`** metódus vagy blokk | Kölcsönös kizárás egy objektum monitorán, és **láthatóság**: a zár elengedése előtti írásokat a következő zárolók látják. | rövid kritikus szakaszok |
| **`ReentrantLock`, `ReadWriteLock`** | `tryLock(timeout)`, megszakítható várakozás, **méltányos** (*fair*) zár, sok olvasó egy író mellett | holtpontkerülés időkorláttal, éheztetés ellen |
| **`volatile`** | Csak **láthatóság** és sorrendiség: minden szál a legfrissebb értéket látja. Atomicitást nem ad (a `volatile int x; x++` sem biztonságos). | jelzőflag, például „állj le” |
| **`AtomicInteger`, `AtomicReference`, `LongAdder`** | zár nélküli atomi műveletek hardveres compare-and-swap-pal | számlálók, egyszerű állapotok |
| **Szálbiztos gyűjtemények:** `ConcurrentHashMap`, `CopyOnWriteArrayList`, `BlockingQueue` | belső szinkronizáció, finom szemcsés zárak | gyorsítótár, termelő–fogyasztó |
| **Megváltoztathatatlan** (*immutable*) objektumok: `final` mezők, `record`, `List.of` | Nincs mit összehangolni, szabadon megoszthatók. | DTO-k, értékobjektumok, konfiguráció |
| **Szálbezárás:** lokális változó, `ThreadLocal` | Az adat csak egy szálé, nincs megosztás. | kérésenkénti kontextus |
| **Magasabb szintű eszközök:** `ExecutorService`, `CompletableFuture`, `CountDownLatch`, `Semaphore` | feladatok, aszinkron láncok, bevárás, erőforrás-korlát | párhuzamos lekérdezések, kapcsolatszám korlátozása |
| **Adatbázis-szint:** tranzakció, sorzár, **optimista zárolás** (JPA `@Version`) | Több szerverpéldány között is működik. | Lásd SPECALK-02. A JVM-en belüli zár **nem** véd több szerverpéldány között! |

### 4.3. Holtpont – futtatott példa

**Holtpont** (*deadlock*) akkor van, ha két szál egymás zárára vár: T1 tartja A-t és B-re vár, T2 tartja B-t és A-ra vár (Coffman-feltételek, NETCOMP-09).

```java
// T1: synchronized(szamlaA) { … synchronized(szamlaB) { … } }
// T2: synchronized(szamlaB) { … synchronized(szamlaA) { … } }   ← fordított sorrend
long[] ids = ManagementFactory.getThreadMXBean().findDeadlockedThreads();
```

**Lefuttatva:**

- a JVM `findDeadlockedThreads()` hívása **2 holtpontban lévő szálat** jelzett,
- ugyanez **rögzített zárolási sorrenddel** (mindkét szál előbb A-t, aztán B-t zárol) mindkét szálon lefutott.

**Megoldások:**

- **rögzített zárolási sorrend:** például mindig a kisebb számlaazonosító először,
- **`tryLock(időkorlát)`:** ha nem sikerül, a szál elenged mindent, és később újrapróbálja. Vigyázat: azonos ütemű újrapróbálkozásnál **livelock** lehet,
- **kevesebb és rövidebb zár:** zár alatt ne legyen hálózati vagy adatbázis-hívás,
- **adatbázisban** az RDBMS maga észleli a holtpontot, és az egyik utasítást visszagörgeti (Oracle ORA-00060, SPECALK-02).

**Éheztetés és livelock:**

- **Éheztetés:** egy szál soha nem jut erőforráshoz, mert mások mindig megelőzik. Ellenszere a méltányos zár (`new ReentrantLock(true)`) és a sorban állás.
- **Livelock:** a szálak dolgoznak, de egymásra reagálva nem haladnak.

### 4.4. Aszinkron feldolgozás szerveren

```java
@Service
class ErtesitoSzolgaltatas {
    @Async                                     // a Spring a saját TaskExecutor-készletén futtatja
    public CompletableFuture<Void> emailKuld(String cim) { /* lassú SMTP-hívás */ return CompletableFuture.completedFuture(null); }
}
```

- Az `@Async` (az `@EnableAsync` mellett) proxyval egy **menedzselt** szálkészletre teszi a hívást. A kérés szála így nem vár az e-mailre, és nem kell kézzel szálat indítani, ami az alkalmazásszerverben tilos.
- Az `@Scheduled` ütemezett feladatokat futtat.
- Ugyanaz a **self-invocation** csapda érvényes, mint a `@Transactional`-nél: osztályon belüli hívásnál nem megy át a proxyn (Prog5 00. tétel).

## 5. Reflection (önelemzés)

A **reflexió** azt jelenti, hogy a program **futás közben** lekérdezheti és használhatja a saját szerkezetét. Megtudhatja egy objektum osztályát, annak mezőit, metódusait, konstruktorait és annotációit. Ezeket név szerint, a fordításkor még ismeretlen típusokon is **meghívhatja vagy beállíthatja**.

**A belépési pont a `java.lang.Class` objektum.** Minden betöltött osztályhoz pontosan egy van. Elérése:

- `obj.getClass()`,
- `Konyv.class`,
- `Class.forName("hu.pte.Konyv")`.

Az osztályokat a **ClassLoader** tölti be, igény szerint. Egy alkalmazásszerverben alkalmazásonként külön ClassLoader van.

```java
Class<?> c = Class.forName("hu.pte.konyvtar.Book");             // betöltés név alapján
Object  konyv = c.getDeclaredConstructor().newInstance();         // példányosítás
for (Field f : c.getDeclaredFields())
    System.out.println(f.getName() + " : " + f.getType().getSimpleName());
Method m = c.getMethod("setTitle", String.class);
m.invoke(konyv, "Egri csillagok");                                // metódushívás név alapján
Field id = c.getDeclaredField("id");
id.setAccessible(true);                                           // a hozzáférés-ellenőrzés kikapcsolása
id.set(konyv, 42L);                                               // privát mező írása
```

| Lehetőség | API |
|---|---|
| osztály betöltése név alapján | `Class.forName`, `ClassLoader.loadClass` |
| szerkezet felderítése | `getDeclaredFields/Methods/Constructors`, `getSuperclass`, `getInterfaces`, `getModifiers` |
| példányosítás | `Constructor.newInstance`, `Array.newInstance` |
| mezők olvasása és írása, metódusok hívása | `Field.get/set`, `Method.invoke` |
| annotációk kiolvasása | `isAnnotationPresent`, `getAnnotation` (csak RUNTIME megőrzésűeknél) |
| **dinamikus proxy**: futás közben készített osztály, amely interfészeket valósít meg | `java.lang.reflect.Proxy` + `InvocationHandler` |

**Felhasználási területek:**

- **DI-konténer** (Spring, CDI): osztályok felderítése, konstruktorok hívása, mezők beállítása,
- **ORM** (Hibernate, JPA): entitásmezők olvasása és írása, példányosítás paraméter nélküli konstruktorral,
- **szerializálás** (Jackson JSON, JAXB XML): mezők és getterek bejárása,
- **tesztkeretrendszerek** (a JUnit megkeresi a `@Test` metódusokat, a Mockito mockokat gyárt),
- **bővítmények betöltése** név alapján,
- **IDE és hibakereső** eszközök.

A kapott jegyzet és a Prog4 előadás példája, a `Class.forName("oracle.jdbc.driver.OracleDriver")`, a JDBC-meghajtó betöltése. **A JDBC 4.0 (Java 6) óta erre nincs szükség**: a meghajtót a `ServiceLoader` automatikusan regisztrálja.

**Ára és veszélyei:**

- **Elvész a fordítási idejű típusbiztonság:** egy elírt metódusnév csak futáskor derül ki (`NoSuchMethodException`).
- **Lassabb** a közvetlen hívásnál. A keretrendszerek ezért induláskor egyszer elemeznek, és gyorsítótárazzák a `Method` objektumokat.
- **Megkerüli az egységbezárást** (`setAccessible(true)`). A Java 9+ modulrendszere (a Java 16-tól alapból **erős egységbezárással**) ezt korlátozza: csak a megnyitott (`opens`) csomagokba lehet így belenyúlni.
- **Natív fordításnál** (GraalVM, Spring Native) előre meg kell adni, mi lesz reflexióval elérve.

## 6. Annotation (annotáció)

Az **annotáció** a kód egy eleméhez (osztály, interfész, metódus, mező, paraméter, csomag, típushasználat) „ragasztott” **strukturált metaadat**: `@Nev` vagy `@Nev(ertek)`.

- Önmagában **nem változtatja meg a program működését**.
- A hatást egy **feldolgozó** fejti ki, amely **elolvassa** és ennek megfelelően cselekszik. Ez lehet a fordító, egy annotációfeldolgozó vagy egy keretrendszer futás közben.

| Csoport | Példák | Ki dolgozza fel? |
|---|---|---|
| **A fordítónak** | `@Override` (hiba, ha valójában nem írunk felül), `@Deprecated` (elavult, figyelmeztet), `@SuppressWarnings("unchecked")` (**elnyomja** a figyelmeztetést), `@FunctionalInterface` | `javac` |
| **Fordítási idejű kódgenerálás** | Lombok (`@Getter`, `@Data`, `@RequiredArgsConstructor`, `@Slf4j`), MapStruct, a JPA metamodell | annotációfeldolgozó (`javax.annotation.processing`). A generált kód a `.class`-ba kerül, futáskor nincs reflexió. |
| **Futásidejű** | Spring (`@Component`, `@Autowired`, `@Transactional`, `@GetMapping`), JPA (`@Entity`, `@Id`), JUnit (`@Test`), Bean Validation (`@NotNull`, `@Email`), Jackson (`@JsonProperty`) | a keretrendszer, **reflexióval** |

**Saját annotáció:** az `@interface` kulcsszóval deklaráljuk. **Meta-annotációk** írják le:

- **`@Retention`**: meddig maradjon meg,
  - `SOURCE`: csak a forrásban (például `@Override`),
  - `CLASS`: a `.class`-ban, de futáskor nem olvasható (ez az alapértelmezett),
  - `RUNTIME`: **futáskor reflexióval olvasható**. A keretrendszereknek ez kell.
- **`@Target`**: mire tehető (TYPE, METHOD, FIELD, PARAMETER…),
- `@Inherited` (öröklődik-e a leszármazott osztályra), `@Documented`, `@Repeatable`.

```java
@Retention(RetentionPolicy.RUNTIME)      // futáskor is látható legyen
@Target(ElementType.METHOD)              // csak metódusra
public @interface Utvonal {
    String value();                      // elem: @Utvonal("/konyv")
    String metodus() default "GET";      // alapértelmezett értékkel
}
```

**Miért jobb az annotáció, mint az XML-konfiguráció?** (Prog5 00. tétel)

- a metaadat ott van, ahol a kód: együtt olvasható és refaktorálható,
- típusbiztos,
- kevesebb a szöveges fájl.

Az XML-nek az az előnye, hogy **újrafordítás nélkül** módosítható, és **külső (nem saját) osztályokat** is be lehet vele kötni. Erre ma a Java-konfiguráció (`@Configuration` + `@Bean` metódusok) is jó.

## 7. Hogyan épül rájuk egy keretrendszer? Egy saját mini keretrendszer

A tétel harmadik kérdésére a legjobb válasz megmutatni, hogyan működik egy DI- és webkeretrendszer magja. Az alábbi kb. 80 soros program három **saját annotációt** használ. A „keretrendszer” részét **reflexió** és **dinamikus proxy** adja. Lefordítva és lefuttatva működik (JDK 17).

```java
import java.lang.annotation.*;
import java.lang.reflect.*;
import java.util.*;

// ---- 1. Saját annotációk: csak metaadatok
@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.TYPE)   @interface Komponens {}
@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.METHOD) @interface Utvonal { String value(); }
@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.METHOD) @interface Naplozott {}

// ---- 2. Az „alkalmazás”: csak annotál, a keretet nem hívja
interface KonyvTar { String keres(String isbn); }

@Komponens
class MemoriaKonyvTar implements KonyvTar {
    @Naplozott
    public String keres(String isbn) { return "Egri csillagok (" + isbn + ")"; }
}

@Komponens
class KonyvVezerlo {
    private final KonyvTar tar;
    KonyvVezerlo(KonyvTar tar) { this.tar = tar; }          // konstruktor-injektálás
    @Utvonal("/konyv")
    public String konyv(String isbn) { return tar.keres(isbn); }
}

// ---- 3. A „keretrendszer”: reflexióval dolgozik
public class MiniKeret {
    private final Map<Class<?>, Object> beanek = new HashMap<>();
    private final Map<String, Object[]> utvonalak = new HashMap<>();   // útvonal → {bean, metódus}

    MiniKeret(Class<?>... jeloltek) throws Exception {
        // a) komponensszkennelés: csak a @Komponens osztályok
        List<Class<?>> komponensek = new ArrayList<>();
        for (Class<?> c : jeloltek) if (c.isAnnotationPresent(Komponens.class)) komponensek.add(c);
        // b) példányosítás, a konstruktorparaméterek típus szerinti feloldásával
        while (beanek.size() < komponensek.size()) {
            for (Class<?> c : komponensek) {
                if (beanek.containsKey(c)) continue;
                Constructor<?> k = c.getDeclaredConstructors()[0];
                Object[] param = new Object[k.getParameterCount()];
                boolean megvan = true;
                for (int i = 0; i < param.length; i++) {
                    param[i] = keres(k.getParameterTypes()[i]);
                    if (param[i] == null) megvan = false;
                }
                if (!megvan) continue;                         // a függőség még nincs kész
                k.setAccessible(true);
                beanek.put(c, proxyHaKell(k.newInstance(param)));
            }
        }
        // c) útvonalak felderítése a metódusannotációkból
        for (Object bean : beanek.values())
            for (Method m : bean.getClass().getMethods())
                if (m.isAnnotationPresent(Utvonal.class))
                    utvonalak.put(m.getAnnotation(Utvonal.class).value(), new Object[]{bean, m});
        System.out.println("beanek: " + beanek.keySet().stream().map(Class::getSimpleName).sorted().toList());
        System.out.println("útvonalak: " + utvonalak.keySet());
    }

    private Object keres(Class<?> tipus) {                      // típus szerint (interfészre is)
        for (Object b : beanek.values()) if (tipus.isInstance(b)) return b;
        return null;
    }

    // d) AOP: ha egy metódus @Naplozott, dinamikus proxy kerül a valódi objektum elé
    private Object proxyHaKell(Object cel) {
        boolean kell = Arrays.stream(cel.getClass().getMethods())
                             .anyMatch(m -> m.isAnnotationPresent(Naplozott.class));
        Class<?>[] interfeszek = cel.getClass().getInterfaces();
        if (!kell || interfeszek.length == 0) return cel;
        return Proxy.newProxyInstance(cel.getClass().getClassLoader(), interfeszek, (proxy, m, args) -> {
            Method valodi = cel.getClass().getMethod(m.getName(), m.getParameterTypes());
            if (valodi.isAnnotationPresent(Naplozott.class))
                System.out.println("  [napló] " + m.getName() + Arrays.toString(args));
            return m.invoke(cel, args);
        });
    }

    // e) „DispatcherServlet”: útvonal alapján hívja a kezelőt
    Object keres(String utvonal, String param) throws Exception {
        Object[] cel = utvonalak.get(utvonal);
        return ((Method) cel[1]).invoke(cel[0], param);
    }

    public static void main(String[] args) throws Exception {
        MiniKeret keret = new MiniKeret(KonyvVezerlo.class, MemoriaKonyvTar.class, String.class);
        System.out.println("GET /konyv?isbn=963 → " + keret.keres("/konyv", "963"));
        Field f = KonyvVezerlo.class.getDeclaredField("tar");          // reflexió privát mezőre
        f.setAccessible(true);
        System.out.println("a beinjektált 'tar' típusa: "
                + f.get(keret.beanek.get(KonyvVezerlo.class)).getClass().getSimpleName());
    }
}
```

**A futás kimenete:**

```text
beanek: [KonyvVezerlo, MemoriaKonyvTar]
útvonalak: [/konyv]
  [napló] keres[963]
GET /konyv?isbn=963 → Egri csillagok (963)
a beinjektált 'tar' típusa: $Proxy3
```

```mermaid
flowchart LR
    A["Annotált osztályok<br/>@Komponens, @Utvonal, @Naplozott"] --> SC["1. Szkennelés<br/>isAnnotationPresent()"]
    SC --> DI["2. Példányosítás + injektálás<br/>getDeclaredConstructors(), newInstance()<br/>a paramétertípus szerint"]
    DI --> AOP["3. Proxy, ha kell<br/>Proxy.newProxyInstance()<br/>InvocationHandler: napló, majd a valódi hívás"]
    AOP --> MAP["4. Útvonaltábla<br/>getAnnotation(Utvonal.class).value()"]
    MAP --> REQ["5. Kéréskezelés<br/>Method.invoke(bean, param)"]
    classDef ann fill:#fff3cd,stroke:#b7950b,color:#000
    classDef refl fill:#e3f2fd,stroke:#1565c0,color:#000
    class A ann
    class SC,DI,AOP,MAP,REQ refl
```

**Az utolsó kimeneti sor a lényeg:** a vezérlő nem a `MemoriaKonyvTar`-t, hanem egy **futás közben gyártott proxyt** (`$Proxy3`) kapott. Pontosan így kap a Spring-alkalmazásban egy `@Service` a `@Transactional` miatt tranzakciós proxyt. Ezért nem működnek az annotációk **osztályon belüli hívásnál**, hiszen az nem megy át a proxyn (*self-invocation*, Prog5 00. tétel).

| A mini keretrendszer lépése | A Spring megfelelője |
|---|---|
| `@Komponens` + szkennelés | `@Component`, `@Service`, `@Repository`, `@Controller` + `@ComponentScan` |
| konstruktor-injektálás típus szerint | `ApplicationContext`, `@Autowired` (egy konstruktornál elhagyható), `@Qualifier`, `@Primary` |
| `Proxy.newProxyInstance` a `@Naplozott` miatt | Spring AOP: interfésznél JDK dinamikus proxy, egyébként **CGLIB** alosztály-generálás. `@Transactional`, `@Async`, `@Cacheable`, `@PreAuthorize`. |
| útvonaltábla `@Utvonal`-ból | `RequestMappingHandlerMapping` a `@GetMapping`/`@RequestMapping`-ből, a hívást a `DispatcherServlet` végzi |
| `Method.invoke(bean, param)` | `InvocationHandlerMethod`: a paramétereket (`@PathVariable`, `@RequestBody`) is reflexióval köti |

## 8. Keretrendszerek, amelyek ezekre épülnek

| Keretrendszer | Annotációk | Reflexió és proxy | Szálkezelés |
|---|---|---|---|
| **Spring Framework / Boot** | sztereotípiák, `@Autowired`, `@Configuration` + `@Bean`, `@Transactional`, `@RequestMapping`, `@Value`, `@ConditionalOnClass` (auto-konfiguráció) | Konténer: reflexióval példányosít és injektál. AOP: JDK-proxy vagy CGLIB. A Boot auto-konfigurációja a classpath osztályainak jelenlétét vizsgálja. | Singleton beanek közös használata. `@Async`, `TaskExecutor`, `@Scheduled`. Tranzakció és biztonsági kontextus `ThreadLocal`-ban. Virtuális szálak (Boot 3.2+). |
| **Jakarta EE** (CDI, EJB, Servlet, JAX-RS) | `@Inject`, `@ApplicationScoped`, `@Stateless`, `@WebServlet`, `@Path`, `@GET` | A CDI-konténer és az EJB-konténer proxykkal ad tranzakciót és biztonságot (interceptorok). | A konténer kezeli: az EJB-k **készletezettek**, egy példányt egyszerre egy szál használ (konténer által kezelt konkurencia). `@Asynchronous`, `ManagedExecutorService`. |
| **Hibernate / JPA** | `@Entity`, `@Id`, `@OneToMany`, `@Version` | Mezőelérés reflexióval. Lusta betöltés generált **proxy**-alosztályokkal (Byte Buddy). | `@Version` optimista zárolás a párhuzamos módosítások ellen |
| **Jackson** (JSON) | `@JsonProperty`, `@JsonIgnore` | getterek és mezők felderítése, példányosítás | szálbiztos, újrahasznosítható `ObjectMapper` |
| **JUnit 5, Mockito** | `@Test`, `@BeforeEach`, `@ParameterizedTest`, `@Mock` | Reflexióval keresi és hívja a tesztmetódusokat. A Mockito futás közben generál mockosztályt. | párhuzamos tesztfuttatás beállítható |
| **Lombok, MapStruct** | `@Data`, `@Builder`, `@Mapper` | **Nincs reflexió**: fordításkor kódot generálnak (annotációfeldolgozó). | – |
| **ASP.NET Core** (összevetés) | attribútumok: `[HttpGet]`, `[Authorize]`, `[FromBody]` | .NET-reflexió, beépített DI-konténer | `async`/`await`, szálkészlet |
| **NestJS (Node.js)** (összevetés) | TypeScript-dekorátorok: `@Controller`, `@Get`, `@Injectable` | `reflect-metadata` könyvtár | egyszálú eseményhurok |

## 9. Felhasználási területek összefoglalva

| Eszköz | Hol használjuk szerveroldalon? |
|---|---|
| **Szálak** | kérések párhuzamos kiszolgálása (konténer), háttérfeladatok (`@Async`: e-mail, riport), ütemezett feladatok (`@Scheduled`, éjszakai kötegelt feldolgozás), párhuzamos külső hívások (`CompletableFuture`), üzenetsor-fogyasztók |
| **Reflection** | DI-konténer, ORM, JSON/XML-szerializálás, tesztkeretrendszerek, bővítmények, proxyk (AOP), validáció |
| **Annotation** | konfiguráció (komponensek, injektálás, útvonalak), deklaratív szolgáltatások (tranzakció, biztonság, gyorsítótár, validáció), ORM-leképezés, dokumentáció (OpenAPI), kódgenerálás (Lombok), fordítói ellenőrzés (`@Override`) |

## 10. Gyakori tévedések

Ezek a kapott jegyzetben és az előadásanyagban is előfordulnak.

- **„A szál állapotai: New, Runnable, Waiting, Terminated.”** Javában hat állapot van: **NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED**. A RUNNABLE a futót és a futásra készet is jelenti. A BLOCKED a monitorzárra várakozás.
- **„A szál leállítása nem támogatott, csak a run végével ér véget.”** A szál **kooperatívan** leállítható: `interrupt()`, majd a szál ellenőrzi az `isInterrupted()`-et, vagy `InterruptedException`-t kap. A `stop()` elavult és veszélyes.
- **„A nagyobb prioritású szál több processzoridőt kap.”** A prioritás (1–10) csak **javaslat** az ütemezőnek. A hatása platformfüggő, Linuxon alapból gyakorlatilag nincs. Helyes működést soha nem szabad prioritásra építeni.
- **„Deadlock ellen: megszabjuk a szálaknak, mennyi ideig tarthatnak.”** Nem a szál élettartamát, hanem a **zárra várakozást** korlátozzuk (`tryLock(timeout)`). A fő megoldás a **rögzített zárolási sorrend**.
- **„Éheztetés ellen: a szálak kooperatívak, törődnek a többivel.”** A megoldás a **méltányos** (*fair*) zár és a FIFO-sorban állás (`new ReentrantLock(true)`, `Semaphore(n, true)`), nem a szálak „jóindulata”.
- **„A változót az Atomic osztályból örököltetjük.”** Nem öröklés: a mező **típusa** lesz `AtomicInteger` (vagy `AtomicLong`, `AtomicReference`), és az atomi műveleteit hívjuk (`incrementAndGet`, `compareAndSet`).
- **„A Java Core Reflection erősen típusos, biztonságos felület.”** Éppen a fordítási idejű típusbiztonság vész el: a hibák (elírt név, rossz paraméter) csak futáskor derülnek ki. A „biztonság” a `SecurityManager` (ma elavult) és a modulrendszer korlátaira utalt.
- **„Reflexióval a láthatóság private-ról public-ra állítható.”** A `setAccessible(true)` csak a **hozzáférés-ellenőrzést kapcsolja ki** az adott `Field`/`Method` objektumra. A deklarált láthatóság nem változik. A Java 16+ modulrendszer a JDK belső csomagjaira ezt is tiltja.
- **„Reflexióval új osztályok hozhatók létre.”** A core reflection API-val csak **dinamikus proxy** (`Proxy`) készíthető. Tetszőleges új osztályt bájtkód-generáló könyvtár (Byte Buddy, CGLIB, ASM) állít elő.
- **„A JDBC-driver betöltése `Class.forName`-mel a leggyakoribb.”** Régen az volt. A JDBC 4.0 óta a meghajtó a `META-INF/services` alapján **automatikusan** regisztrálódik.
- **„Az annotáció metaadatot szolgáltat a Java compilernek.”** Nem csak annak. A megőrzéstől (`@Retention`) függően a **fordító**, egy **annotációfeldolgozó** vagy **futáskor a keretrendszer** olvassa.
- **„Az annotációt a Java motor reflexióval olvassa ki.”** Csak a `RUNTIME` megőrzésűt. A Lombok-félék fordításkor, annotációfeldolgozóval dolgoznak, és futáskor nincs reflexió.
- **„@SuppressWarnings: figyelmeztetést tudunk vele írni.”** Fordítva: **elnyomja** a fordító figyelmeztetését (például `"unchecked"`, `"deprecation"`).
- **„@Bean: jelezzük a fordítónak, hogy Bean osztályról van szó.”** A `@Bean` egy `@Configuration` osztály **metódusán** áll. Azt jelzi a **Spring-konténernek** (futáskor, nem a fordítónak), hogy a metódus visszatérési értékét regisztrálja beanként. Egy saját osztályt a `@Component` és társai jelölnek.
- **„A szerveren a HTTP-kéréseket különböző szálakon indíthatjuk.”** A szerver a **beérkező** kéréseket szolgálja ki a konténer szálkészletéből. A programozó nem indít szálat kérésenként, és az alkalmazásszerverben ez kifejezetten tilos (Prog4, 5. előadás).

## Szóbeli próba

1. Mi a szerveroldali alkalmazás, és miben más, mint egy asztali program? Hasonlítsd össze a Java, a Node.js és az ASP.NET párhuzamossági modelljét!
2. Mit csinál az alkalmazásszerver indításkor és telepítéskor? Miért kap minden alkalmazás saját ClassLoadert?
3. Írd le a servlet életciklusát! Hány példány van egy servletből, és mi következik ebből?
4. Mondd végig egy Spring Boot-kérés útját a Tomcat szálától a JSON-válaszig!
5. Hogyan hozunk létre szálat Javában? Mi a különbség a `start()` és a `run()` között? Mik a szál állapotai?
6. Mi a versenyhelyzet? Mutasd meg a számlálós példán, mi a különbség a `synchronized`, a `volatile` és az `AtomicInteger` között!
7. Miért legyen állapotmentes egy Spring singleton bean?
8. Mi a holtpont, hogyan észlelhető, és hogyan előzhető meg? Mi az éheztetés és a livelock?
9. Mi a `ThreadLocal`, és mire használja a Spring?
10. Mi a reflexió? Mit lehet vele lekérdezni és megcsinálni? Mik az árai?
11. Mi az annotáció? Mit jelent a `@Retention` és a `@Target`? Ki dolgozza fel a `@Override`-ot, a `@Data`-t és a `@Transactional`-t?
12. Mutasd be, hogyan épít egy DI-keretrendszer az annotációkra és a reflexióra! Miért `$Proxy` típusú a beinjektált objektum?
13. Miért nem érvényesül a `@Transactional` osztályon belüli hívásnál?
14. Mondj legalább négy keretrendszert, és hogy melyik hogyan használja a szálakat, a reflexiót és az annotációkat!

## Források

- [Hivatalos tételsor, SPECALK-2022-7](../../README.md#specalk) · Kapott SPECALK 7 kidolgozás, 1–4. oldal (helyi forrás)
- Programozás 4 – 4. előadás: HTTP, Servlet, JSP (servlet életciklusa, filterek, listenerek, WAR/EAR); 5. előadás: Architektúra (alkalmazásszerver, „saját szál indítása tilos”); 13. összefoglaló (Reflection, Annotáció–Thread, az alkalmazásszerver működése) (helyi forrás)
- A saját Prog5-kidolgozásaid: 00 Spring (IoC, annotáció és XML, AOP-proxy, self-invocation), 01 Spring MVC (DispatcherServlet), 02 Spring Boot (beágyazott Tomcat, singleton állapot, Lombok) (helyi forrás)
- NETCOMP-08, 09, 10 (ütemezés, holtpont, kölcsönös kizárás) és SPECALK-02 (adatbázis-zárak, optimista zárolás) ebben a gyűjteményben
- B. Goetz és mtsai: *Java Concurrency in Practice* (versenyhelyzet, láthatóság, szálbiztos osztályok)
- Oracle: [The Java Tutorials – Concurrency](https://docs.oracle.com/javase/tutorial/essential/concurrency/), [Reflection API](https://docs.oracle.com/javase/tutorial/reflect/), [Annotations](https://docs.oracle.com/javase/tutorial/java/annotations/); [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
- Spring Framework Reference – *The IoC Container*, *Aspect Oriented Programming with Spring* (JDK dynamic proxy és CGLIB), *Task Execution and Scheduling*
- A futtatott példák (versenyhelyzet, holtpont, mini keretrendszer) JDK 17-tel lefordítva és lefuttatva
