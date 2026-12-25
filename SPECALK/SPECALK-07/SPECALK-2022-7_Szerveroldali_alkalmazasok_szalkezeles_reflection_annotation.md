# SPECALK-2022-7 – Szerveroldali alkalmazások: felépítés, szálkezelés, Reflection és Annotation

> Ismertesse a szerver oldali alkalmazások működését és felépítését! (Választhat az Enterprise Java, Spring, NodeJS vagy ASP.NET technológiák közül.)
> - Ismertesse a szálkezelést, a kritikus pontjait és azok megoldási lehetőségét, Reflection és Annotation lényegét!
> - Ismertesse a fentiek felhasználási területeit.
> - Milyen keretrendszerek milyen módon épülnek a fenti apparátusokra.

**Első olvasásra (15 perc)** kövesd a 2.2. pontban a könyvlekérdezést. A 4.1. pontnál döntsd el, melyik adatot oszthatják meg a kérések. Az 5–7. részből azt tudd elmondani, ki olvassa ki az annotációt, ki hívja meg a metódust, és mikor lép közbe a proxy. A hosszabb programokat a részletes körben futtasd.

**A felelet váza**

1. mi a szerveroldali alkalmazás; a választott technológia: **Java, Jakarta EE és Spring**, röviden összevetve a Node.js-sel és az ASP.NET-tel;
2. felépítés: alkalmazásszerver, servlet-konténer, servlet életciklusa, egy kérés útja (szekvenciaábra), Spring Boot;
3. szálkezelés: szál, életciklus, szálkészlet, „szál kérésenként” modell, és miért veszélyes az állapot a singletonban;
4. kritikus pontok és megoldásaik:
   - versenyhelyzet, láthatóság, holtpont, éheztetés,
   - futtatható Java-példa az elveszett növelésre és a holtpontra,
5. Reflection: lényege, lehetőségei, ára, dinamikus proxy;
6. Annotation: lényege, meta-annotációk, feldolgozás fordításkor és futáskor;
7. **hogyan épül rájuk egy keretrendszer**: egy saját mini keretrendszer, futtatva; utána a Spring, a Jakarta EE, a Hibernate, a Jackson, a JUnit és a Lombok;
8. felhasználási területek, gyakori tévedések.

A **Spring MVC** példáján három kérdés kapcsolódik össze.

- Hogyan szolgál ki a szerver egyszerre több kérést, és melyik állapot közös a **szálak** között?
- Milyen **annotáció** jelöli, hogy egy metódus egy adott kéréshez tartozik?
- Hogyan találja meg a keretrendszer a kezelőt, és hogyan használ **reflexiót** a meghívásához?

## 1. A szerveroldali alkalmazás

A **szerveroldali alkalmazás** a kiszolgáló környezetében hajtja végre a hozzá érkező kéréseket. Webalkalmazásnál tipikusan HTTP-kérést fogad, ellenőrzi a bemenetet és a jogosultságot, üzleti műveletet végez, majd például HTML-t, JSON-t vagy fájlt küld vissza.

**Mitől más, mint egy asztali program?**

- **Sok egyidejű felhasználó.** Egy kérés várakozása közben a szerver más kérésekkel is foglalkozhat. Ez több szállal vagy eseményvezérelt feldolgozással is elérhető.
- **Hosszú futás:** napokig, hónapokig fut. A memóriaszivárgás vagy egy elakadt szál felhalmozódik.
- **Állapotkezelés:** a HTTP állapotmentes, ezért a felhasználói állapot munkamenetben (*session*, sütiben tárolt azonosító), tokenben vagy adatbázisban él.
- **Infrastruktúra-szolgáltatások:** tranzakció, biztonság, kapcsolatkészlet, naplózás. Ezeket a futtatókörnyezet vagy a keretrendszer adja.

| Technológia | Futtatókörnyezet | Párhuzamossági modell | Konfiguráció, metaadat |
|---|---|---|---|
| **Jakarta EE** (korábban Java EE) | Például WildFly vagy GlassFish. A Tomcat önmagában servlet-konténer. | A konténer kezeli a szálakat. | annotációk (`@WebServlet`, `@Stateless`, `@Inject`, `@Entity`) és XML (`web.xml`) |
| **Spring / Spring Boot** | Beágyazott Tomcat egy futtatható JAR-ban, vagy WAR egy servlet-konténerben | Szálkészlet (Spring MVC). Reaktív eseményhurok (WebFlux). Java 21-től virtuális szálak. | annotációk (`@Component`, `@Autowired`, `@GetMapping`), Java-konfiguráció, `application.properties` |
| **Node.js** (Express, NestJS) | Node.js, benne V8 és libuv | A JavaScript-visszahívások jellemzően egy eseményhurkon futnak. A futtatókörnyezet munkaszálakat is használ. CPU-igényes feladatokhoz `worker_threads`. | middleware-függvények, a NestJS-ben TypeScript-dekorátorok (`@Controller`, `@Get`) |
| **ASP.NET Core** | Kestrel webszerver, .NET CLR | Szálkészlet, `async`/`await` feladatok | attribútumok (`[HttpGet]`, `[Authorize]`), beépített DI-konténer |

A továbbiakban a **Java (Jakarta EE és Spring)** a kiválasztott technológia, mert a Programozás 4 (JSP, Java EE) és a Programozás 5 (Spring Boot) is erre épül.

## 2. Felépítés és működés Javában

### 2.1. Alkalmazásszerver és servlet-konténer

**Az alkalmazásszerver** a Programozás 4 összefoglaló előadása szerint:

- **Indulás után** elindul a fő szál (*main thread*), és felépíti a **konténereket**. Elindítja a telepített alkalmazásokat, figyeli a hálózati portokat, és kiszolgálja a kéréseket.
- **Telepítés** (*deploy*):
  - a webalkalmazások tipikusan külön osztálybetöltőt kapnak, így saját osztályaik elkülöníthetők. A szülő betöltőből származó típusok lehetnek közösek,
  - mindegyik saját **kontextus-URL-t** kap: `http(s)://<szerver>:<port>/<contextURL>/…`.
- A hagyományos szinkron kiszolgálásban egy aktív kéréshez egy végrehajtó szál tartozik. A készlet egy szála egymás után sok különböző felhasználó kérését kiszolgálhatja.
- A Prog4 5. előadásának „saját szál indítása tilos” szabályát a menedzselt komponensekre kell érteni. A konténer így kezeli az erőforrásokat és az életciklust. Önálló Spring Boot-alkalmazásban sincs szükség minden kéréshez kézzel indított szálra. Háttérmunkára használható
  - Jakarta EE-ben a `ManagedExecutorService`,
  - Springben a `TaskExecutor` vagy az arra épülő `@Async`.

**A servlet-konténer** (Tomcat, Jetty) a kérés–válasz alapszolgáltatást adja.

- **Servlet** a konténer által kezelt Java-komponens. A HTTP-t kezelő `HttpServlet` a `service()` hívást többek között `doGet` és `doPost` metódusokra irányítja. A régi diasor `javax.servlet` csomagjának mai Jakarta megfelelője `jakarta.servlet`.
- A **JSP** is servletté fordul.
- **Filterek** például naplózáshoz és hitelesítéshez. A filter továbbadhatja vagy megállíthatja a kérést, és visszafelé a választ is feldolgozhatja.
- **Listenerek:** az alkalmazás, a munkamenet és a kérés eseményeire (létrehozás, megszűnés, attribútumváltozás) reagálnak.
- **Csomagolás.** A WAR webmodul (`WEB-INF/classes`, `WEB-INF/lib`, opcionális `WEB-INF/web.xml`). Az EAR több modult is összefoghat Jakarta EE alkalmazásszerveren.

**A servlet életciklusa** (Prog4, 4. előadás, 18. dia):

```mermaid
flowchart LR
    L["Betöltés és példányosítás"] --> I["init()<br/>példányonként egyszer"]
    I --> S["service() → doGet() / doPost()<br/>kérésenként, akár egyidejűleg"]
    S --> S
    S --> D["destroy()<br/>egyszer, leállításkor<br/>vagy újratelepítéskor"]
```

A szokásos modellben **servlet-deklarációnként és JVM-enként egy példány** kezeli a kéréseket. A `service()` több szálon egyszerre is futhat. Ha az aktuális felhasználó nevét példánymezőbe tesszük, a következő kérés felülírhatja, mielőtt az előző válasz elkészül. Tartsuk a nevet a kérésben vagy lokális változóban.

### 2.2. Egy kérés útja Spring Boot alkalmazásban

A példa szinkron Spring MVC-végpontot mutat Spring Securityvel, tranzakciós szolgáltatással és JSON-válasszal. A **vezérlő** a HTTP-határt kezeli, a **szolgáltatás** az üzleti szabályokat érvényesíti, a **repository** az adatokat éri el. A DTO a válaszhoz szükséges adatokat hordozza.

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
    DS->>DS: HandlerMapping – melyik kezelő?<br/>HandlerAdapter – argumentumok előkészítése
    C->>S: findBook(42)
    Note over S: @Transactional:<br/>tranzakció a szálhoz kötve
    S->>R: findById(42)
    R-->>S: Book
    S-->>C: BookDto
    C-->>DS: BookDto
    DS->>DS: visszatérési érték kezelése<br/>üzenetkonverterrel JSON készül
    DS-->>F: válasz
    F-->>T: válasz a filterláncon át
    T-->>B: 200 OK + JSON
    Note over T: a szál visszakerül a készletbe
```

**Spring Boot:**

- a `spring-boot-starter-web` a beágyazott Tomcatet is behozza, így a futtatható JAR maga indítja a servlet-konténert (Prog5 02. tétel),
- a **DispatcherServlet** központi kéréselosztó (*front controller*). A `HandlerMapping` megkeresi a kezelőt, a megfelelő `HandlerAdapter` szervezi a meghívást,
- a programozó a kezelőket annotációkkal jelöli (`@RestController`, `@GetMapping`),
- induláskor a keretrendszer leképezéseket regisztrál. A komponenskeresés osztályfájlok metaadatait is olvashatja. Kéréskor a `42` útvonalrészből például `@PathVariable long id` lesz. A vezérlő Java-objektumot ad vissza, ezt egy megfelelő `HttpMessageConverter` írja a válaszba, például Jacksonnal. Ha nincs ilyen könyv, az alkalmazás ezt 404-es válaszra képezheti.

**Szóbeli példa.** A kliens azonosítót küld. A vezérlő az azonosítót átadja a szolgáltatásnak, amely ellenőrzi a hozzáférést és a repositorytól lekéri a könyvet. A DTO-ból a webes réteg készíti a választ. Ha egyszerre két kérés fut, a szolgáltatás példánya lehet közös, de az azonosítót mindkét hívás saját paraméterként kapja.

## 3. Szálkezelés

### 3.1. Szál és folyamat

- A **folyamat** (*process*) saját memóriatérrel futó program, például egy JVM.
- A **szál** a folyamaton belüli végrehajtási egység, saját veremmel és utasításszámlálóval. A kupac közös, de csak a több szálból elérhető objektumok megosztottak. Két külön lokális változó is mutathat ugyanarra a módosítható objektumra.
- **Konkurens** feladatok végrehajtása időben átfed. Egyetlen magon felváltva is haladhatnak. **Párhuzamos** végrehajtáskor ténylegesen egyszerre dolgoznak.
- Az OS-szintű ütemezést lásd NETCOMP-08, a kölcsönös kizárást és a holtpontot NETCOMP-09 és NETCOMP-10.

**Szál és feladat létrehozása önálló Java-programban.** A részlet `java.util.concurrent.*` importtal, `throws Exception` deklarációjú `main` metódusban próbálható ki.

```java
Thread t1 = new Thread(() -> System.out.println("Runnable lambdával"));   // Runnable
t1.start();                       // új szálon fut le a run(); a sima t1.run() a hívó szálon futna!

ExecutorService pool = Executors.newFixedThreadPool(8);
try {
    Future<Integer> eredmeny = pool.submit(() -> 6 * 7);
    System.out.println(eredmeny.get()); // 42, ha kész, különben megvárja
} finally {
    pool.shutdown();
}
```

**A három fő eszköz:**

- `Thread` leszármazott vagy `Runnable` (érték nélkül): a kapott jegyzet ezt a két módot említi,
- `Callable<V>` értékkel térhet vissza és kivételt dobhat,
- az `ExecutorService` feladatok beküldésére és a végrehajtó életciklusának kezelésére szolgál. A fenti fix készlet újrahasználja a szálakat, de a várakozási sora korlátlan. Túlterhelés ellen szerveren érdemes korlátos sort és visszautasítási szabályt választani.

**Egy szál csak egyszer indítható.** Leállítani **kooperatívan**, az `interrupt()` jelzéssel lehet: a szálnak magának kell ellenőriznie és kilépnie. A `Thread.stop()` elavult és veszélyes.

**A szál életciklusa** (`Thread.State`):

```mermaid
flowchart LR
    N(["NEW<br/>létrehozva"]) -- "start()" --> R(["RUNNABLE<br/>futásra kész vagy fut"])
    R -- "synchronized blokkra<br/>vár (foglalt zár)" --> B(["BLOCKED"])
    B -- "megkapta a zárat" --> R
    R -- "wait(), join(),<br/>park()" --> W(["WAITING"])
    W -- "join vége vagy unpark" --> R
    W -- "wait után újra kell a monitor" --> B
    R -- "sleep(ms), wait(ms),<br/>join(ms)" --> TW(["TIMED_WAITING"])
    TW -- "sleep vagy időzített join vége" --> R
    TW -- "időzített wait után zárra vár" --> B
    R -- "run vége vagy kezeletlen kivétel" --> T
```

A `sleep` nem engedi el a birtokolt monitorokat. Az `obj.wait()` hívásához birtokolni kell `obj` monitorát, amelyet a szál várakozás közben elenged. A `notify()` után a jelző még tarthatja a zárat. A felébresztett szál csak a monitor újbóli megszerzése után folytathatja a kódot, és a feltételt `while` ciklusban újra ellenőrzi.

### 3.2. A szerver párhuzamossági modelljei

| Modell | Működés | Előny | Hátrány |
|---|---|---|---|
| **Szál kérésenként, szálkészletből** (szinkron Tomcat, Spring MVC) | Az aktív kérés szála blokkoló adatbázis- vagy HTTP-hívás alatt is foglalt. | Egyszerű, szekvenciális kód. | A készlet kimerülhet, az új kérések sorba állhatnak. |
| **Eseményhurok, nem blokkoló I/O** (Node.js, Spring WebFlux, Netty) | Kevés szál, az I/O-ra nem várnak, visszahívás vagy reaktív folyam kezeli az eredményt. | Nagyon sok egyidejű kapcsolat, kevés memória. | Bonyolultabb kód. Egy CPU-igényes vagy blokkoló hívás megakasztja az egész hurkot. |
| **Virtuális szálak** (Java 21+) | A JVM sok virtuális szálat ütemez kevesebb hordozószálra. Sok blokkoló I/O-művelet idejére felszabadul a hordozó. | I/O-intenzív munkánál egyszerű maradhat a kód. Boot 3.2+ és Java 21+ esetén `spring.threads.virtual.enabled=true`. | JDK 21-ben monitoron belüli blokkolás lefoglalhatja a hordozót. JDK 24-től ezt a korlátot a szokásos `synchronized` esetekben megszüntették. A DB-kapcsolatok száma továbbra is korlátozott. |
| **async/await** (ASP.NET Core, C#) | Be nem fejezett aszinkron I/O esetén a metódus felfüggeszthető, a szál más feladatot végezhet. Ha az eredmény már kész, a végrehajtás folytatódik. | Olvasható aszinkron kód. | Az `await` önmagában nem teszi aszinkronná a blokkoló műveletet. |

**Szálhoz kötött kontextus.** Hagyományos Spring MVC-ben a `SecurityContextHolder` alapból `ThreadLocal`-t használ. A szokásos imperatív tranzakció is a végrehajtó szálhoz kötődik. Ha a munkát másik szálra adjuk át, az eredeti tranzakció nem megy át automatikusan. Saját `ThreadLocal` értéket a kérés végén `finally` ágban töröljünk a `remove()` hívással, különben a szál következő feladata régi adatot láthat.

## 4. A szálkezelés kritikus pontjai és megoldásaik

A 4.1. és a 4.3. pont programját egy-egy fájlban mentsd el a publikus osztály nevével. A `javac -encoding UTF-8 Szamlalok.java ZarSorrend.java` mindkét példát lefordítja JDK 17-tel. A számlálókat a `java Szamlalok` paranccsal indíthatod.

### 4.1. Versenyhelyzet (*race condition*) – futtatott példa

**Versenyhelyzet** esetén az eredmény helyessége függ a végrehajtási sorrendtől. **Láthatósági hiba** esetén az egyik szál módosítását a másik nem feltétlenül észleli időben. **Atomicitás** esetén a művelet más résztvevők felől oszthatatlannak látszik.

- A `szamlalo++` **nem atomi**: olvas, növel, visszaír.
- Két szál ugyanazt az értéket olvashatja, és az egyik növelés **elveszik**.
- A vizsgálat és a rá épülő művelet (*check-then-act*) is széteshet. Két kérés egyaránt szabadnak látja az utolsó helyet, mielőtt bármelyik lefoglalná. Ilyenkor a döntést és a foglalást együtt kell védeni.

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public class Szamlalok {
    static int nemVedett, szinkronizalt;
    static final Object zar = new Object();
    static final AtomicInteger atomi = new AtomicInteger();

    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(8);
        List<Future<?>> feladatok = new ArrayList<>();
        try {
            for (int i = 0; i < 8; i++) {
                feladatok.add(pool.submit(() -> {
                    for (int j = 0; j < 100_000; j++) {
                        nemVedett++; // szándékosan hibás
                        synchronized (zar) { szinkronizalt++; }
                        atomi.incrementAndGet();
                    }
                }));
            }
            for (Future<?> f : feladatok) f.get();
            System.out.println(nemVedett + " " + szinkronizalt + " " + atomi.get());
        } finally {
            pool.shutdown();
        }
    }
}
```

A `Szamlalok.java` program egy mért futása JDK 17-en. Nyolc feladat fejenként százezerszer növel. A `Future.get()` minden feladat befejezését megvárja, mielőtt a főszál kiírja az eredményt.

| Számláló | Elvárt | Kapott |
|---|---|---|
| nem védett `int` | 800 000 | **798 297** egy futásban. Lehet akár 800 000 is, ez önmagában nem bizonyítja a helyességet. |
| `synchronized` | 800 000 | 800 000 |
| `AtomicInteger` | 800 000 | 800 000 |

**Miért működik a két javítás?** Azonos monitorral a teljes növelést egyszerre csak egy szál végzi. Az `incrementAndGet()` egyetlen atomi növelést kínál. A `volatile` önmagában nem kapcsolja össze az olvasást és a visszaírást.

**Szerveroldali megfelelője.** A Spring singleton hatóköre egy bean-definíció egy konténerben. Ugyanazt a példányt több kérés használhatja.

- A vezérlők és szolgáltatások lehetőleg ne tároljanak kérésenként változó adatot. A `final` referencia a hivatkozás újraértékadását tiltja, a hivatkozott objektum módosítását nem.
- A kérés adatának helye lehet metódusparaméter, lokális változó vagy request scope. Session scope-ban ugyanannak a felhasználónak két párhuzamos kérése már osztozhat az állapoton.

### 4.2. A megoldások eszköztára

| Eszköz | Mit ad? | Mikor? |
|---|---|---|
| **`synchronized`** metódus vagy blokk | Kölcsönös kizárás egy objektum monitorán, és **láthatóság**: a zár elengedése előtti írásokat a következő zárolók látják. | rövid kritikus szakaszok |
| **`ReentrantLock`, `ReentrantReadWriteLock`** | Időkorlátos `tryLock`, megszakítható várakozás, választható méltányosság. Az olvasó–író zár több olvasót **vagy** egy kizárólagos írót enged. | Időkorlátos foglalás, gyakori olvasás. A sikeresen megszerzett zárat `finally` ágban oldjuk fel. |
| **`volatile`** | Az írás látható a változó későbbi olvasásakor, de az összetett `x++` ettől még nem atomi. | Leállítási jelző, amelyet a feladat rendszeresen ellenőriz. |
| **`AtomicInteger`, `AtomicReference`, `LongAdder`** | Az első kettő egy változóra ad atomi műveleteket. A `LongAdder.sum()` párhuzamos írások közben nem atomi pillanatkép. | Atomi növelésre `AtomicInteger`, nagy forgalmú statisztikához `LongAdder`. |
| **Szálbiztos gyűjtemények** | A külön biztonságos műveletek együtt még nem feltétlenül atomiak. A `ConcurrentHashMap.putIfAbsent` egy lépésben ellenőrzi a hiányt és illeszti be az értéket. | Gyorsítótár, `BlockingQueue` esetén termelő–fogyasztó. |
| **Megváltoztathatatlan objektumok** | A teljes elérhető állapotot védeni kell a módosítástól. A `record` és a `List.of` is tartalmazhat módosítható objektumot. | DTO-k, értékobjektumok, szükség esetén védelmi másolattal. |
| **Szálra korlátozott állapot** | Kizárólag egy szál fér hozzá. Egy lokális referencia ezt önmagában nem garantálja. | Kérés közben felépített, másnak át nem adott munkapuffer. |
| **Magasabb szintű eszközök:** `ExecutorService`, `CompletableFuture`, `CountDownLatch`, `Semaphore` | feladatok, aszinkron láncok, bevárás, erőforrás-korlát | párhuzamos lekérdezések, kapcsolatszám korlátozása |
| **Adatbázis-szint:** tranzakció, sorzár, **optimista zárolás** (JPA `@Version`) | Több szerverpéldány között is működik. | Lásd SPECALK-02. A JVM-en belüli zár **nem** véd több szerverpéldány között! |

### 4.3. Holtpont – futtatott példa

**Holtpont** esetén a résztvevők egymásra várnak, és egyikük sem tudja megteremteni a továbblépés feltételét. Két zárnál T1 tartja A-t és B-re vár, T2 tartja B-t és A-ra vár. A `ZarSorrend.java` példában a számláló csak a hibás ágban biztosítja, hogy mindkét szál megszerezze az első zárat a második kérés előtt.

```java
import java.lang.management.ManagementFactory;
import java.util.concurrent.CountDownLatch;

public class ZarSorrend {
    static final Object a = new Object(), b = new Object();
    static final CountDownLatch kesz = new CountDownLatch(2);

    static Thread indit(Object elso, Object masodik, boolean var) {
        Thread t = new Thread(() -> {
            synchronized (elso) {
                if (var) {
                    kesz.countDown();
                    try { kesz.await(); }
                    catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                        return;
                    }
                }
                synchronized (masodik) { System.out.println("Kész"); }
            }
        });
        t.setDaemon(true); // a szemléltető folyamat kiléphessen
        t.start();
        return t;
    }

    public static void main(String[] args) throws InterruptedException {
        boolean rossz = args.length > 0 && args[0].equals("forditott");
        Thread t1 = indit(a, b, rossz);
        Thread t2 = rossz ? indit(b, a, true) : indit(a, b, false);
        t1.join(1000);
        t2.join(1000);
        long[] ids = ManagementFactory.getThreadMXBean().findDeadlockedThreads();
        System.out.println("Holtpontban: " + (ids == null ? 0 : ids.length));
        if (ids == null && (t1.isAlive() || t2.isAlive()))
            System.out.println("A próba még nem ért véget.");
    }
}
```

**Próba külön JVM-ekben.** A `join(1000)` csak a főszál várakozását korlátozza. A két démon szál azért kell, hogy a hibás próba után a JVM kiléphessen. Ez szemléltetés, a holtpontot nem oldja fel.

- `java ZarSorrend forditott` esetén a `findDeadlockedThreads()` két szálat jelzett.
- `java ZarSorrend` esetén mindkét szál A után kérte B-t. Két „Kész” üzenet jelent meg, a holtpontban lévő szálak száma nulla volt.

**Megoldások:**

- **rögzített zárolási sorrend:** például mindig a kisebb számlaazonosító először,
- **időkorlátos `tryLock`** esetén sikertelen második foglaláskor a program engedje el az első zárat. Azonos ütemű újrapróbálkozásnál livelock lehet,
- **kevesebb és rövidebb zár:** zár alatt ne legyen hálózati vagy adatbázis-hívás,
- **adatbázisban** a zárolást az adatbázis-kezelő végzi. Holtpont észlelésekor a megszakított műveletet vagy tranzakciót az adott rendszer szabályai szerint kell kezelni. A JVM helyi monitorai ezt nem helyettesítik.

**Éheztetés és livelock:**

- **Éheztetés.** Egy szál tartósan kimarad, miközben mások előrehaladnak. Méltányos zár és sorba állítás segíthet, de a zár nem irányítja az operációs rendszer ütemezőjét.
- **Livelock:** a szálak dolgoznak, de egymásra reagálva nem haladnak.

### 4.4. Aszinkron feldolgozás szerveren

```java
@Service
class ErtesitoSzolgaltatas {
    @Async // a konfigurált végrehajtóra bízza a munkát
    public CompletableFuture<Void> emailKuld(String cim) { /* lassú SMTP-hívás */ return CompletableFuture.completedFuture(null); }
}
```

- `@EnableAsync` mellett az alapértelmezett proxymódban egy másik bean a proxyn keresztül hívja meg a metódust. A proxy a végrehajtónak adja át a feladatot. Aszinkron végrehajtóval a hívó hamar visszakapja a `CompletableFuture`-t. Az azonnali `get()` vagy `join()` ismét megvárná az eredményt. A végrehajtó konfigurációja dönti el, van-e szálkészlet.
- Az `@Scheduled` ütemezett feladatokhoz való, például `@EnableScheduling` bekapcsolásával.
- Ugyanaz a **self-invocation** csapda érvényes, mint a `@Transactional`-nél: osztályon belüli hívásnál nem megy át a proxyn (Prog5 00. tétel).

## 5. Reflection (önelemzés)

A **reflexió** azt jelenti, hogy a program **futás közben** lekérdezheti és használhatja a saját szerkezetét. Megtudhatja egy objektum osztályát, annak mezőit, metódusait, konstruktorait és annotációit. Ezeket név szerint, a fordításkor még ismeretlen típusokon is **meghívhatja vagy beállíthatja**.

**A belépési pont a `java.lang.Class` objektum.** A típust az osztály neve és a definiáló osztálybetöltő együtt azonosítja. Két külön betöltő azonos nevű osztályai eltérő típusok lehetnek.

- `obj.getClass()`,
- `Konyv.class`,
- `Class.forName("hu.pte.Konyv")`.

Az osztályokat a `ClassLoader` tölti be. A következő részlethez kell egy `hu.pte.konyvtar.Book` osztály elérhető üres konstruktorral, publikus `setTitle(String)` metódussal és saját `long id` mezővel. A reflexiós típusok a `java.lang.reflect` csomagból jönnek. A hívások kivételeit kezelni vagy továbbadni kell.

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

A `getMethod` a publikus örökölt metódusok között is keres. A `getDeclaredField` csak az adott osztályban deklarált mezőt keresi, de az lehet privát is. A megtalálás és az olvasási vagy írási jogosultság külön kérdés.

**Felhasználási területek**

- **DI-konténer** (Spring, CDI): osztályok felderítése, konstruktorok hívása, mezők beállítása,
- **ORM** (Hibernate, JPA): entitásmezők olvasása és írása, példányosítás paraméter nélküli konstruktorral,
- **szerializálás** (Jackson JSON, JAXB XML): mezők és getterek bejárása,
- **tesztkeretrendszerek** (a JUnit megkeresi a `@Test` metódusokat, a Mockito mockokat gyárt),
- **bővítmények betöltése** név alapján,
- **IDE és hibakereső** eszközök.

A `Class.forName("oracle.jdbc.driver.OracleDriver")` a régebbi kézi JDBC-driverbetöltés példája. JDBC 4 óta egy megfelelően csomagolt, látható szolgáltatót a `DriverManager` a szolgáltatói mechanizmuson át is fel tud fedezni.

**Ára és veszélyei:**

- A névvel megadott tag létezését a fordító nem tudja ellenőrizni. Elírt metódusnévnél `NoSuchMethodException` lehet az eredmény. A típus- és jogosultságvizsgálatok futáskor is számítanak.
- Az ismételt keresés és dinamikus meghívás többletköltséget okozhat. A felderített metódusok gyorsítótárazhatók.
- A `setAccessible(true)` a konkrét reflexiós objektumnál kér felmentést az elérési ellenőrzés alól. Másik névvel ellátott modul privát mezőjéhez általában a csomag megnyitása (`opens`) kell. Ha ez hiányzik, `InaccessibleObjectException` keletkezhet. A `trySetAccessible()` sikertelenséget is jelezhet `false` értékkel.

## 6. Annotation (annotáció)

Az **annotáció** a kód egy eleméhez (osztály, interfész, metódus, mező, paraméter, csomag, típushasználat) „ragasztott” **strukturált metaadat**: `@Nev` vagy `@Nev(ertek)`.

- Önmagában **nem változtatja meg a program működését**.
- A hatást egy **feldolgozó** fejti ki, amely **elolvassa** és ennek megfelelően cselekszik. Ez lehet a fordító, egy annotációfeldolgozó vagy egy keretrendszer futás közben.

| Csoport | Példák | Ki dolgozza fel? |
|---|---|---|
| **A fordítónak** | `@Override` (hiba, ha valójában nem írunk felül), `@Deprecated` (elavult, figyelmeztet), `@SuppressWarnings("unchecked")` (**elnyomja** a figyelmeztetést), `@FunctionalInterface` | `javac` |
| **Fordítási idejű feldolgozás** | Lombok (`@Getter`, `@Data`), MapStruct, JPA metamodellek | A feldolgozó fordításkor alakítja ki a kódot. Például a generált getter közvetlenül hívható. |
| **Futásidejű** | Spring (`@Component`, `@Autowired`, `@Transactional`, `@GetMapping`), JPA (`@Entity`, `@Id`), JUnit (`@Test`), Jackson (`@JsonProperty`) | A keretrendszer például reflexióval kiolvassa az annotációt, majd elvégzi a hozzá rendelt műveletet. |

**Saját annotáció:** az `@interface` kulcsszóval deklaráljuk. **Meta-annotációk** írják le:

- **`@Retention`**: meddig maradjon meg,
  - `SOURCE`: csak a forrásban (például `@Override`),
  - `CLASS` az alapértelmezés. A metaadat benne van az osztályfájlban, szabványos futásidejű Java-reflexióval nem kérdezhető le,
  - `RUNTIME` esetén futáskor reflexióval is kiolvasható. A 7. rész példája ezt igényli.
- **`@Target`**: mire tehető (TYPE, METHOD, FIELD, PARAMETER…),
- `@Inherited` esetén az osztályon lévő annotáció keresése az ősosztályokra is kiterjedhet. Ez nem vonatkozik a megvalósított interfészre vagy a felüldefiniált metódusra. A `@Documented` a dokumentálást, a `@Repeatable` az ismételhetőséget jelzi.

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
- a fordító ellenőrzi az annotáció elemeinek típusát, de például az útvonal szövegének helyességét ettől még nem,
- kevesebb a szöveges fájl.

Az XML-nek az az előnye, hogy **újrafordítás nélkül** módosítható, és **külső (nem saját) osztályokat** is be lehet vele kötni. Erre ma a Java-konfiguráció (`@Configuration` + `@Bean` metódusok) is jó.

## 7. Hogyan épül rájuk egy keretrendszer? Egy saját mini keretrendszer

A `MiniKeret.java` önálló JDK 17-es példa. A 6. rész `Utvonal` annotációját itt egyszerűbb formában újra deklaráljuk, ezért külön mappában futtasd. A `javac -encoding UTF-8 MiniKeret.java` után a `java MiniKeret` paranccsal indítható. A `main` egy kérést szimulál, hálózati szervert nem indít.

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
        Set<Class<?>> komponensek = new LinkedHashSet<>();
        for (Class<?> c : jeloltek) if (c.isAnnotationPresent(Komponens.class)) komponensek.add(c);
        // b) példányosítás, a konstruktorparaméterek típus szerinti feloldásával
        while (beanek.size() < komponensek.size()) {
            int elotte = beanek.size();
            for (Class<?> c : komponensek) {
                if (beanek.containsKey(c)) continue;
                Constructor<?>[] konstruktorok = c.getDeclaredConstructors();
                if (konstruktorok.length != 1)
                    throw new IllegalArgumentException("Egy konstruktor kell: " + c);
                Constructor<?> k = konstruktorok[0];
                Object[] param = new Object[k.getParameterCount()];
                boolean megvan = true;
                for (int i = 0; i < param.length; i++) {
                    Class<?> tipus = k.getParameterTypes()[i];
                    if (komponensek.stream().filter(tipus::isAssignableFrom).count() != 1)
                        throw new IllegalArgumentException("Hiányzó vagy több jelölt: " + tipus);
                    param[i] = keres(tipus);
                    if (param[i] == null) megvan = false;
                }
                if (!megvan) continue;                         // a függőség még nincs kész
                k.setAccessible(true);
                beanek.put(c, proxyHaKell(k.newInstance(param)));
            }
            if (beanek.size() == elotte)
                throw new IllegalStateException("Körkörös vagy feloldhatatlan függőség");
        }
        // c) útvonalak felderítése a metódusannotációkból
        for (Object bean : beanek.values())
            for (Method m : bean.getClass().getMethods())
                if (m.isAnnotationPresent(Utvonal.class)) {
                    String ut = m.getAnnotation(Utvonal.class).value();
                    if (utvonalak.putIfAbsent(ut, new Object[]{bean, m}) != null)
                        throw new IllegalArgumentException("Dupla útvonal: " + ut);
                }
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
        if (cel == null) throw new IllegalArgumentException("Ismeretlen útvonal: " + utvonal);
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

**Egy futás kimenete**

```text
beanek: [KonyvVezerlo, MemoriaKonyvTar]
útvonalak: [/konyv]
  [napló] keres[963]
GET /konyv?isbn=963 → Egri csillagok (963)
a beinjektált 'tar' típusa: $Proxy3
```

```mermaid
flowchart TB
    A["Annotált osztályok<br/>@Komponens, @Utvonal, @Naplozott"] --> SC["1. Szkennelés<br/>isAnnotationPresent()"]
    SC --> DI["2. Függőség feloldása<br/>és példányosítás"]
    DI --> AOP["3. Proxy, ha kell<br/>a kész példány regisztrálása"]
    AOP -- "van még függő komponens" --> DI
    AOP -- "minden példány kész" --> MAP["4. Útvonaltábla<br/>a publikus metódusokból"]
    MAP --> REQ["5. Kéréskezelés<br/>Method.invoke(bean, param)"]
    classDef ann fill:#fff3cd,stroke:#b7950b,color:#000
    classDef refl fill:#e3f2fd,stroke:#1565c0,color:#000
    class A ann
    class SC,DI,AOP,MAP,REQ refl
```

**A hívás útja.** Először a `MemoriaKonyvTar` készül el. A `@Naplozott` miatt a keret a `KonyvTar` interfészt megvalósító proxyt regisztrálja. A következő körben ezt injektálja a `KonyvVezerlo` konstruktorába. A `/konyv` hívás a vezérlőhöz jut, majd a proxy naplóz és továbbhív a valódi tárolóra. A `$Proxy3` név futásfüggő.

**A példa határai.** Csak a felsorolt osztályokat vizsgálja, típusonként egy megfelelő jelöltet vár. A naplózáshoz közvetlenül megvalósított interfész kell. A vezérlő itt proxy nélküli, az útvonalkezelő publikus és egy `String` paramétert kap. Egy proxyn lévő implementációs annotációt ez az egyszerű keresés elveszíthet. Nincs valódi HTTP, szálkezelés vagy tranzakció. A Springben a proxyval biztosított többletműködéshez a hívásnak át kell haladnia a proxyn. A `this.masikMetodus()` belső hívás nem indít új tranzakciót pusztán a célmetódus `@Transactional` jelölése miatt. Egy már futó tranzakció ettől még megmaradhat.

| A mini keretrendszer lépése | A Spring megfelelője |
|---|---|
| `@Komponens` + szkennelés | `@Component`, `@Service`, `@Repository`, `@Controller` + `@ComponentScan` |
| konstruktor-injektálás típus szerint | `ApplicationContext`, `@Autowired` (egy konstruktornál elhagyható), `@Qualifier`, `@Primary` |
| `Proxy.newProxyInstance` a `@Naplozott` miatt | Spring AOP használhat JDK-interfészproxyt vagy CGLIB-alosztályt. A Spring Boot 3.5 AOP automatikus konfigurációja alapból CGLIB-et választ. `@Transactional` és `@Async` esetén is számít, hogy a hívás átmegy-e a proxyn. |
| útvonaltábla `@Utvonal`-ból | A `RequestMappingHandlerMapping` a `@GetMapping` és más leképezések alapján keres kezelőt. A `DispatcherServlet` a megfelelő adapternek adja át a végrehajtást. |
| `Method.invoke(bean, param)` | A `RequestMappingHandlerAdapter` a `ServletInvocableHandlerMethod` használatával hívja a kezelőt. Az `InvocableHandlerMethod` argumentumfeloldókkal készíti elő például a `@PathVariable` értékét. A `@RequestBody` beolvasásakor üzenetkonverter is dolgozhat. |

## 8. Keretrendszerek, amelyek ezekre épülnek

| Keretrendszer | Annotációk | Reflexió és proxy | Szálkezelés |
|---|---|---|---|
| **Spring Framework / Boot** | `@Autowired`, `@Configuration`, `@Bean`, `@Transactional`, `@RequestMapping`, `@ConditionalOnClass` | Metaadatok alapján regisztrál, példányosít és injektál. Az AOP proxyval egészítheti ki a hívást. | A singleton több kérés között közös lehet. `@Async`, `TaskExecutor`, `@Scheduled`. Imperatív tranzakciónál jellemző a szálhoz kötött állapot. |
| **Jakarta EE** (CDI, EJB, Servlet, JAX-RS) | `@Inject`, `@ApplicationScoped`, `@Stateless`, `@WebServlet`, `@Path`, `@GET` | A konténer proxykkal és interceptorokkal adhat tranzakciót és biztonsági ellenőrzést. | A stateless session bean példányai készletezhetők. Singleton session beannél a zárolási szabályok számítanak. Háttérmunka például `ManagedExecutorService` segítségével. |
| **Hibernate / JPA** | `@Entity`, `@Id`, `@OneToMany`, `@Version` | Entitásleképezés mező vagy tulajdonság alapján, lusta betöltés például proxyval. | A `@Version` az ütköző adatbázis-frissítések felismerését segíti, a Java-objektumot nem teszi szálbiztossá. |
| **Jackson** (JSON) | `@JsonProperty`, `@JsonIgnore` | Getterek és mezők felderítése, példányosítás. | A Jackson 2 `ObjectMapper` megosztható, ha minden konfigurálás az első olvasás vagy írás előtt elkészült. |
| **JUnit 5, Mockito** | `@Test`, `@BeforeEach`, `@ParameterizedTest`, `@Mock` | A JUnit tesztmetódusokat keres és hív, a Mockito teszthelyettesítőket hoz létre. | A párhuzamos tesztfuttatás beállítható. |
| **Lombok, MapStruct** | `@Data`, `@Builder`, `@Mapper` | **Nincs reflexió**: fordításkor kódot generálnak (annotációfeldolgozó). | – |
| **ASP.NET Core** (összevetés) | attribútumok: `[HttpGet]`, `[Authorize]`, `[FromBody]` | .NET-reflexió, beépített DI-konténer | `async`/`await`, szálkészlet |
| **NestJS (Node.js)** (összevetés) | TypeScript-dekorátorok, például `@Controller`, `@Get`, `@Injectable` | Metaadatokra épülő útvonalkezelés és injektálás. | Az eseményhurok mellett munkaszálak is használhatók. |

## 9. Felhasználási területek összefoglalva

| Eszköz | Hol használjuk szerveroldalon? |
|---|---|
| **Szálak** | kérések párhuzamos kiszolgálása (konténer), háttérfeladatok (`@Async`: e-mail, riport), ütemezett feladatok (`@Scheduled`, éjszakai kötegelt feldolgozás), párhuzamos külső hívások (`CompletableFuture`), üzenetsor-fogyasztók |
| **Reflection** | DI-konténer, ORM, JSON/XML-szerializálás, tesztkeretrendszerek, bővítmények, proxyk (AOP), validáció |
| **Annotation** | konfiguráció (komponensek, injektálás, útvonalak), deklaratív szolgáltatások (tranzakció, biztonság, gyorsítótár, validáció), ORM-leképezés, dokumentáció (OpenAPI), kódgenerálás (Lombok), fordítói ellenőrzés (`@Override`) |

## 10. Gyakori tévedések

**Szóbeli ellenőrzéshez** minden állításnál mondd el a hiányzó feltételt is.

- **„A szál állapotai: New, Runnable, Waiting, Terminated.”** Javában hat állapot van: **NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED**. A RUNNABLE a futót és a futásra készet is jelenti. A BLOCKED a monitorzárra várakozás.
- **„A szál leállítása nem támogatott, csak a run végével ér véget.”** A szál **kooperatívan** leállítható: `interrupt()`, majd a szál ellenőrzi az `isInterrupted()`-et, vagy `InterruptedException`-t kap. A `stop()` elavult és veszélyes.
- **„A nagyobb prioritás több processzoridőt garantál.”** A platformszálak prioritásának hatása ütemezőfüggő. A program helyességét nem szabad erre építeni.
- **„Deadlock ellen: megszabjuk a szálaknak, mennyi ideig tarthatnak.”** Nem a szál élettartamát, hanem a **zárra várakozást** korlátozzuk (`tryLock(timeout)`). A fő megoldás a **rögzített zárolási sorrend**.
- **„Éhezés ellen elég a szálak jóindulata.”** A méltányos sorba állítás csökkentheti a háttérbe szorulást. A `ReentrantLock(true)` sem garantál CPU-időt, és az időkorlát nélküli `tryLock()` megkerülheti a várakozási sorrendet.
- **„A változót az Atomic osztályból örököltetjük.”** Nem öröklés: a mező **típusa** lesz `AtomicInteger` (vagy `AtomicLong`, `AtomicReference`), és az atomi műveleteit hívjuk (`incrementAndGet`, `compareAndSet`).
- **„Reflexióval minden típushibát fordításkor észlelünk.”** A név alapján keresett metódus létezése és az átadott argumentumok illeszkedése sokszor csak futáskor derül ki.
- **„Reflexióval private helyett public lesz a mező.”** A deklaráció változatlan. Az adott `Field` objektumnál a modulhatárok és a hozzáférési szabályok döntik el, hogy kérhető-e felmentés.
- **„Reflexióval új osztályok hozhatók létre.”** A core reflection API-val csak **dinamikus proxy** (`Proxy`) készíthető. Tetszőleges új osztályt bájtkód-generáló könyvtár (Byte Buddy, CGLIB, ASM) állít elő.
- **„JDBC-hez mindig kézzel kell betölteni a drivert.”** A szolgáltatóként regisztrált, a betöltő számára látható JDBC 4-es meghajtó automatikusan felderíthető.
- **„Az annotációt csak a fordító olvassa.”** A fordító, annotációfeldolgozó vagy futásidejű keretrendszer is feldolgozhatja. A `@Retention` a megőrzés időtartamát szabja meg.
- **„Az annotációt a Java motor reflexióval olvassa ki.”** Csak a `RUNTIME` megőrzésűt. A Lombok például fordításkor dolgozik. Az így létrehozott metódus használatához nincs szükség reflexióra.
- **„@SuppressWarnings: figyelmeztetést tudunk vele írni.”** Fordítva: **elnyomja** a fordító figyelmeztetését (például `"unchecked"`, `"deprecation"`).
- **„A `@Bean` a fordítónak jelzi a bean osztályt.”** A Spring egy gyártómetódus eredményét regisztrálja vele. Tipikusan `@Configuration` osztályban szerepel, de például egy felismert `@Component` metódusán is használható.
- **„A szerverprogramozó indít szálat minden HTTP-kéréshez.”** A kiszolgálást a webkonténer szervezi. A menedzselt Jakarta EE komponens háttérmunkájához a konténer végrehajtóját használjuk.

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
13. Mikor kerüli meg egy belső hívás a tranzakciós proxyt, és mi lesz a már futó tranzakcióval?
14. Mondj legalább négy keretrendszert, és hogy melyik hogyan használja a szálakat, a reflexiót és az annotációkat!

## Források

- [Hivatalos tételsor](../../README.md#specalk), `spec-alk-2022-hu-221024020330.pdf`, SPECALK-2022-7. Örökölt összevetési alap a `SPECALK_7.pdf`, 1–4. o.
- Programozás 4 – `04_servlet_jsp.pdf`, 11–21. és 25–28. dia, `05_session.pdf`, 5., 11. és 18–20. dia, `13_összefoglaló.pdf`, 4–5. és 10. dia.
- Programozás 5 – `00_spring.md` (tranzakciós proxy), `01_spring_mvc.md` (kérésfeldolgozás), `02_spring_boot.md` (bean-hatókörök).
- Java 17 – [memóriamodell](https://docs.oracle.com/javase/specs/jls/se17/html/jls-17.html), [szálállapotok](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Thread.State.html), [feladatok bevárása](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ExecutorService.html), [LongAdder](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html), [ReentrantLock](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html), [ThreadMXBean](https://docs.oracle.com/en/java/javase/17/docs/api/java.management/java/lang/management/ThreadMXBean.html).
- [Hozzáférés](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/reflect/AccessibleObject.html), [JDK-proxyk](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/reflect/Proxy.html), [RetentionPolicy](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/annotation/RetentionPolicy.html), [Inherited](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/annotation/Inherited.html), [DriverManager](https://docs.oracle.com/en/java/javase/17/docs/api/java.sql/java/sql/DriverManager.html), [JDK 24 – virtuális szálak](https://www.oracle.com/java/technologies/javase/24-relnote-issues.html).
- Spring MVC – [kérés útja](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/sequence.html), [InvocableHandlerMethod](https://docs.spring.io/spring-framework/docs/6.2.x/javadoc-api/org/springframework/web/method/support/InvocableHandlerMethod.html), [válasz átalakítása](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/responsebody.html). Spring – [komponenskeresés](https://docs.spring.io/spring-framework/docs/6.2.x/javadoc-api/org/springframework/context/annotation/ClassPathScanningCandidateComponentProvider.html), [hatókörök](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html), [@Bean](https://docs.spring.io/spring-framework/reference/core/beans/java/basic-concepts.html), [@Async](https://docs.spring.io/spring-framework/reference/integration/scheduling.html), [proxyk](https://docs.spring.io/spring-framework/reference/core/aop/proxying.html), [Boot 3.5 AOP](https://docs.spring.io/spring-boot/3.5/reference/features/aop.html).
- [Jakarta Servlet 6.0, 2.2–2.3](https://jakarta.ee/specifications/servlet/6.0/jakarta-servlet-spec-6.0), [Jakarta Concurrency](https://jakarta.ee/learn/docs/jakartaee-tutorial/current/supporttechs/concurrency-utilities/concurrency-utilities.html), [Enterprise Beans 4.0](https://jakarta.ee/specifications/enterprise-beans/4.0/jakarta-enterprise-beans-spec-core-4.0.pdf#page=93), [Jackson 2.17](https://www.javadoc.io/static/com.fasterxml.jackson.core/jackson-databind/2.17.2/com/fasterxml/jackson/databind/ObjectMapper.html).
- Kitekintés – [Node.js eseményhurok](https://nodejs.org/learn/asynchronous-work/dont-block-the-event-loop), [C# await](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/await).
- [Spring tranzakció és szálváltás](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/annotation/Transactional.html), [Spring Security kontextus](https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html), [Spring Boot virtuális szálak](https://docs.spring.io/spring-boot/reference/features/spring-application.html).
