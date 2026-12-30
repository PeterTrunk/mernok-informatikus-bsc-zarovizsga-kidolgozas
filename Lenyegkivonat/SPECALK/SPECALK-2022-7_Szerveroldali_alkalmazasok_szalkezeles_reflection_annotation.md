# SPECALK-2022-7 – Szerveroldali alkalmazások, szálkezelés, Reflection, Annotation (lényegkivonat)

> Ismertesse a szerver oldali alkalmazások működését és felépítését! (Választhat az Enterprise Java, Spring, NodeJS vagy ASP.NET technológiák közül.)
> - Ismertesse a szálkezelést, a kritikus pontjait és azok megoldási lehetőségét, Reflection és Annotation lényegét!
> - Ismertesse a fentiek felhasználási területeit.
> - Milyen keretrendszerek milyen módon épülnek a fenti apparátusokra.

Választott technológia: **Java (Jakarta EE / Spring Boot)**.

## 1. A szerveroldali alkalmazás működése és felépítése

A **szerveroldali alkalmazás** a szerveren fut, hálózati (tipikusan HTTP) kéréseket fogad, ellenőrzi a bemenetet és a jogosultságot, üzleti műveletet végez, és választ (HTML, JSON) küld. Jellemzői: sok egyidejű felhasználó, hosszú futás, állapotkezelés (a HTTP állapotmentes → session, token, adatbázis), infrastruktúra-szolgáltatások (tranzakció, biztonság, kapcsolatkészlet).

**Felépítés Javában:**

- **Alkalmazásszerver / servlet-konténer** (Tomcat, WildFly): figyeli a portot, kérésenként szálat ad a szálkészletből, kezeli a telepített alkalmazásokat (WAR, EAR), mindegyik saját kontextus-URL-t kap.
- **Servlet:** a konténer által kezelt komponens. Életciklus: betöltés → `init()` (egyszer) → `service()` → `doGet()` / `doPost()` (kérésenként, akár egyszerre több szálon) → `destroy()`. Egy servletből egy példány van, ezért nem tárolhat kérésenként változó adatot mezőben.
- **Filterek** (pl. hitelesítés, naplózás) és **listenerek** (életciklus-események).
- **Spring Boot:** beágyazott Tomcat egy futtatható JAR-ban; a **DispatcherServlet** (front controller) a kérést a megfelelő `@RestController` metódushoz irányítja; rétegek: controller → service → repository.

```mermaid
sequenceDiagram
    participant K as Kliens
    participant T as Tomcat (szálkészlet)
    participant DS as DispatcherServlet
    participant C as @RestController
    participant S as @Service
    participant R as Repository
    K->>T: GET /api/books/42
    T->>DS: szabad szál a készletből
    DS->>C: a kezelő hívása (42)
    C->>S: findBook(42)
    S->>R: findById(42)
    R-->>S: Book
    S-->>C: BookDto
    C-->>K: 200 OK + JSON
```

## 2. Szálkezelés

- **Folyamat:** saját memóriaterű futó program (pl. egy JVM). **Szál:** a folyamaton belüli végrehajtási egység saját veremmel; a kupacot (objektumokat) megosztják.
- **Létrehozás:** `Thread` leszármazott vagy `Runnable` (lambda), `t.start()` (a `run()` közvetlen hívása nem indít új szálat); értékkel visszatérő feladat: `Callable` + `Future`; szálkészlet: `ExecutorService`.
- **Állapotok** (`Thread.State`): NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED.
- Leállítás kooperatívan: `interrupt()`.
- **Szerveren:** „szál kérésenként” modell szálkészletből; alternatívák: eseményhurok (Node.js, WebFlux), virtuális szálak (Java 21).

```java
ExecutorService pool = Executors.newFixedThreadPool(8);
Future<Integer> f = pool.submit(() -> 6 * 7);
System.out.println(f.get());   // 42
pool.shutdown();
```

## 3. A szálkezelés kritikus pontjai és megoldásaik

| Probléma | Lényeg | Megoldás |
|---|---|---|
| **Versenyhelyzet** (race condition) | Az eredmény a végrehajtási sorrendtől függ; a `szamlalo++` nem atomi (olvas–növel–ír), növelések elveszhetnek. | `synchronized` blokk/metódus, `ReentrantLock`, `AtomicInteger.incrementAndGet()`, szálbiztos gyűjtemény (`ConcurrentHashMap`) |
| **Láthatóság** | Egy szál írását a másik nem feltétlenül látja. | `volatile`, `synchronized`, atomi típusok |
| **Holtpont** (deadlock) | Két szál egymás zárjára vár körkörösen. | Rögzített zárolási sorrend, `tryLock(timeout)`, kevesebb és rövidebb zár |
| **Éheztetés, livelock** | Egy szál tartósan nem jut erőforráshoz; vagy a szálak dolgoznak, de nem haladnak. | Méltányos zár, sorba állítás, véletlen várakozás |
| **Megosztott állapot a singletonban** | A Spring bean / servlet egy példányát sok kérés használja egyszerre. | Állapotmentes bean; kérésadat paraméterben, lokális változóban; megváltoztathatatlan objektumok |
| **Több szerverpéldány** | A JVM-zár nem véd több példány között. | Adatbázis-tranzakció, sorzár, optimista zárolás (`@Version`) |

```java
synchronized (zar) { szamlalo++; }          // kölcsönös kizárás
atomi.incrementAndGet();                    // atomi növelés
```

## 4. Reflection

A **reflexió** a program képessége, hogy **futás közben** lekérdezze és használja a saját szerkezetét: egy osztály mezőit, metódusait, konstruktorait, annotációit, és ezeket név alapján, fordításkor ismeretlen típusokon is meghívja vagy beállítsa. Belépési pont a `Class` objektum (`obj.getClass()`, `Konyv.class`, `Class.forName("…")`).

```java
Class<?> c = Class.forName("hu.pte.konyvtar.Book");
Object konyv = c.getDeclaredConstructor().newInstance();
c.getMethod("setTitle", String.class).invoke(konyv, "Egri csillagok");
```

Lehetőségek: osztálybetöltés név alapján, szerkezet felderítése, példányosítás, mező írása/olvasása (akár privát: `setAccessible(true)`), metódushívás, annotációk kiolvasása, **dinamikus proxy** (`java.lang.reflect.Proxy`). Ára: nincs fordítási idejű ellenőrzés, lassabb, megkerüli az egységbezárást.

## 5. Annotation

Az **annotáció** a kódelemhez (osztály, metódus, mező, paraméter) csatolt **strukturált metaadat** (`@Nev(ertek)`). Önmagában nem változtatja meg a működést: egy **feldolgozó** olvassa ki és cselekszik.

- **Fordítónak:** `@Override`, `@Deprecated`, `@SuppressWarnings`.
- **Fordítási idejű feldolgozás** (kódgenerálás): Lombok `@Data`, MapStruct.
- **Futásidejű** (reflexióval kiolvasva): Spring `@Component`, `@Autowired`, `@Transactional`, `@GetMapping`; JPA `@Entity`; JUnit `@Test`.

Saját annotáció `@interface`-szel; meta-annotációk: `@Retention` (SOURCE / CLASS / RUNTIME – meddig marad meg), `@Target` (mire tehető).

```java
@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.METHOD)
public @interface Utvonal { String value(); }
```

## 6. Felhasználási területek

| Eszköz | Hol használjuk? |
|---|---|
| **Szálak** | Kérések párhuzamos kiszolgálása, háttérfeladatok (`@Async`: e-mail, riport), ütemezett feladatok (`@Scheduled`), párhuzamos külső hívások (`CompletableFuture`), üzenetsor-fogyasztók. |
| **Reflection** | DI-konténer, ORM, JSON/XML-szerializálás, tesztkeretrendszerek, bővítmények betöltése, AOP-proxyk. |
| **Annotation** | Konfiguráció (komponens, injektálás, útvonal), deklaratív szolgáltatások (tranzakció, biztonság, validáció), ORM-leképezés, kódgenerálás, fordítói ellenőrzés. |

## 7. Hogyan épülnek rájuk a keretrendszerek?

Közös minta: a programozó **annotál** → a keretrendszer induláskor **reflexióval felderíti** az annotált osztályokat → példányosít és **injektál** → szükség esetén **proxyt** tesz a példány elé (tranzakció, naplózás, biztonság) → kéréskor reflexióval **meghívja** a megfelelő metódust a **szálkészlet** egy szálán.

| Keretrendszer | Annotációk | Reflexió, proxy | Szálkezelés |
|---|---|---|---|
| **Spring / Spring Boot** | `@Component`, `@Autowired`, `@Transactional`, `@GetMapping` | Komponensszkennelés, injektálás, AOP-proxy | Singleton beanek több kérés között; `@Async`, `@Scheduled`; `ThreadLocal`-hoz kötött tranzakció és SecurityContext |
| **Jakarta EE** (CDI, EJB, JAX-RS) | `@Inject`, `@Stateless`, `@Path`, `@WebServlet` | Konténer-proxy, interceptor | Konténer által kezelt szálak, `ManagedExecutorService` |
| **Hibernate / JPA** | `@Entity`, `@Id`, `@OneToMany`, `@Version` | Mezők olvasása/írása, lusta betöltés proxyval | `@Version` az ütköző frissítésekhez |
| **Jackson** | `@JsonProperty`, `@JsonIgnore` | Getterek, mezők bejárása | Megosztható `ObjectMapper` |
| **JUnit, Mockito** | `@Test`, `@Mock` | Tesztmetódusok keresése és hívása, mockgyártás | Párhuzamos tesztfuttatás |
| **Lombok** | `@Data`, `@Builder` | Nincs reflexió: fordításkor generál kódot | – |
| ASP.NET Core / NestJS (összevetés) | `[HttpGet]` attribútum / TypeScript-dekorátor | .NET-reflexió / metaadat | `async`/`await` / eseményhurok |

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SPECALK-2022-7 – Szerveroldali alkalmazások: felépítés, szálkezelés, Reflection és Annotation](../../SPECALK/SPECALK-07/SPECALK-2022-7_Szerveroldali_alkalmazasok_szalkezeles_reflection_annotation.md)

- Négy technológia (Jakarta EE, Spring, Node.js, ASP.NET Core) összevetése; alkalmazásszerver indulása és telepítése, osztálybetöltők, `ManagedExecutorService`, filter és listener részletek, WAR/EAR.
- Teljes Spring Boot kérés-szekvencia (filterlánc, HandlerMapping/Adapter, üzenetkonverter).
- Szálállapot-diagram, `wait`/`notify` szabályai, korlátos sor; párhuzamossági modellek (eseményhurok, virtuális szálak, async/await); `ThreadLocal` és takarítása.
- Futtatott versenyhelyzet-példa mért eredménnyel; check-then-act; megoldási eszköztár részletesen (ReadWriteLock, LongAdder, Semaphore, CountDownLatch).
- Futtatott holtpont-példa `findDeadlockedThreads()`-szel; `@Async` és a self-invocation csapda.
- Reflection API táblázat, modulhatárok és `InaccessibleObjectException`, JDBC-driverbetöltés.
- Meta-annotációk részletei (`@Inherited`, `@Repeatable`), annotáció vs. XML-konfiguráció.
- Saját, futtatott mini keretrendszer (szkennelés, DI, dinamikus proxy, útvonaltábla) ábrával és Spring-megfeleltetéssel.
- Gyakori tévedések, szóbeli próbakérdések.
