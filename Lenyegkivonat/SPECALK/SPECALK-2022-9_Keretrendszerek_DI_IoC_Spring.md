# SPECALK-2022-9 – Keretrendszerek: DI, IoC-konténer, Spring (lényegkivonat)

> Ismertesse a keretrendszerek használatához kapcsolódó tervezési és implementációs fogalmakat.
> - Ismertesse a Dependency Injection programtervezési mintát, milyen scope-okat ismer?
> - Mi az az IOC container, mi a működési elve?
> - Mutassa be a Spring keretrendszert! Milyen modulokat ismer?

## 1. Tervezési és implementációs fogalmak

**Keretrendszer:** újrafelhasználható, félkész alkalmazásváz, amely megadja a szerkezetet és a vezérlést; a saját kódot a bővítési pontokon illesztjük be. **Könyvtár** esetén mi hívjuk a kódot, **keretrendszer** esetén **ő hív minket** (Hollywood-elv: „Don't call us, we'll call you”).

**Tervezési fogalmak:**

| Fogalom | Lényeg |
|---|---|
| **Inversion of Control (IoC)** | Az objektumok létrehozását, összekötését és a vezérlést a keretrendszer végzi (formái: DI, sablonmetódus, callback, eseménykezelő). |
| **Dependency Injection (DI)** | Az IoC egy formája: a függőséget kívülről kapja az objektum. |
| **Laza csatolás, DIP** | Interfésztől függünk, a megvalósítás cserélhető. |
| **Felelősségek szétválasztása** | Rétegek, sztereotípiák (`@Controller`, `@Service`, `@Repository`). |
| **Átszövő feladatok, AOP** | Naplózás, tranzakció, jogosultság egy helyen (aspektus). |
| **Konvenció a konfiguráció helyett** | Ésszerű alapértelmezések, csak az eltérést adjuk meg (Spring Boot). |
| **Deklaratív programozás, POJO** | Annotációval írjuk le, mit akarunk; az osztálynak nem kell a keretből örökölnie. |

**Implementációs fogalmak:** konténer, **bean** (a konténer által kezelt objektum), konfigurációs metaadat (XML, annotáció, Java-konfiguráció) → bean-definíció, komponensszkennelés, autowiring, scope, életciklus-callback (`@PostConstruct`, `@PreDestroy`), reflexió, annotáció, **proxy**, profil.

## 2. A Dependency Injection minta

Az objektum **nem maga hozza létre** a függőségeit (`new`), hanem **kívülről kapja** meg őket egy injektortól (IoC-konténer vagy a `main`). Szereplők: kliens, szolgáltatás (interfész mögött), injektor.

```java
// rossz: szoros csatolás
class RendelesSzolgaltatas { private final Ertesito e = new EmailErtesito(); }

// jó: konstruktor-injektálás, interfésztől függ
class RendelesSzolgaltatas {
    private final Ertesito ertesito;
    RendelesSzolgaltatas(Ertesito ertesito) { this.ertesito = ertesito; }
}
```

**Injektálási módok:**

| Mód | Mikor? | Jellemző |
|---|---|---|
| **Konstruktor** (ajánlott) | Kötelező függőség | `final` mező, a hiány induláskor kiderül, konténer nélkül tesztelhető |
| **Setter** | Opcionális, cserélhető függőség | Az objektum egy ideig hiányos lehet |
| **Mező** (`@Autowired` mezőn) | Régi kód, tesztek | Tömör, de rejtett függőség, csak reflexióval tölthető |

**Előnyök:** laza csatolás, cserélhető megvalósítás, könnyű tesztelés (mock beadása), központi konfiguráció. **Hátrány:** közvetettebb kód, futásidejű (induláskori) hibák. Több jelölt esetén: `@Primary`, `@Qualifier`.

## 3. Scope-ok (Spring)

| Scope | Új példány … | Használat |
|---|---|---|
| **singleton** (alapértelmezett) | Konténerenként és bean-definíciónként egy | Állapotmentes szolgáltatások, repository-k |
| **prototype** | Minden kikéréskor / injektálási ponton | Állapotot hordozó munkapéldány |
| **request** | HTTP-kérésenként | Kéréshez kötött adat |
| **session** | HTTP-munkamenetenként | Kosár, felhasználói beállítás |
| **application** | Webalkalmazásonként (`ServletContext`) | Alkalmazásszintű közös adat |
| **websocket** | WebSocket-munkamenetenként | Kapcsolathoz kötött állapot |

Az utolsó négy csak webes környezetben van; saját scope is definiálható. Figyelem: a singletonban ne legyen kérésenként változó állapot; prototype singletonba injektálva csak egyszer jön létre (megoldás `ObjectProvider`), request/session bean singletonba scoped proxyval kerülhet.

## 4. Az IoC-konténer és működési elve

Az **IoC-konténer** a konfigurációs metaadat alapján **létrehozza** a beaneket, **feloldja és beinjektálja** a függőségeiket, kezeli az **életciklusukat**, és szükség esetén **proxyt** tesz köréjük. Képlet: üzleti objektumok (POJO) + konfiguráció → konténer → használatra kész rendszer.

```mermaid
flowchart LR
    POJO["Üzleti osztályok (POJO)"] --> K["IoC-konténer<br/>(ApplicationContext)"]
    CFG["Metaadat:<br/>annotáció / Java-konfig / XML"] --> K
    K -- "létrehoz, összeköt" --> R["Konfigurált rendszer"]
```

**Működés lépései:**

1. Metaadat beolvasása (`@ComponentScan`, `@Configuration` + `@Bean`, XML).
2. **Bean-definíciók** építése (osztály, név, scope, függőségek, init/destroy).
3. Definíciók utófeldolgozása (`BeanFactoryPostProcessor`, pl. `${…}` helyőrzők).
4. A függőségi gráf szerint a singletonok **példányosítása és injektálása** (induláskor, mohón).
5. Inicializálás (`@PostConstruct`), `BeanPostProcessor`-ok (itt készül az AOP-proxy pl. `@Transactional`-hoz).
6. Használat; leállításkor destroy-callbackek (`@PreDestroy`).

Konténer-interfészek: `BeanFactory` (alap, lusta) és `ApplicationContext` (bővebb: mohó singletonok, események, i18n, profilok – ezt használjuk).

## 5. A Spring keretrendszer és moduljai

**Spring:** nyílt forrású, POJO-alapú infrastrukturális keretrendszer vállalati Java-alkalmazásokhoz (Rod Johnson, 2002–2004, az EJB 2 alternatívájaként). Alapja az IoC-konténer és az AOP; szolgáltatásai: konfiguráció, adatelérés, tranzakció, web, biztonság, tesztelés.

**A Spring Framework moduljai:**

| Modulcsoport | Modulok | Tartalom |
|---|---|---|
| **Core Container** | `spring-core`, `spring-beans`, `spring-context`, `spring-expression` | IoC-konténer, `ApplicationContext`, SpEL |
| **AOP** | `spring-aop`, `spring-aspects` | Proxyalapú AOP, AspectJ |
| **Adatelérés, integráció** | `spring-jdbc`, `spring-tx`, `spring-orm`, `spring-jms` | `JdbcTemplate`, `@Transactional`, JPA/Hibernate-integráció, JMS |
| **Web** | `spring-web`, `spring-webmvc`, `spring-webflux`, `spring-websocket` | Spring MVC (`DispatcherServlet`), reaktív WebFlux, WebSocket |
| **Messaging** | `spring-messaging` | Üzenetabsztrakció, STOMP |
| **Test** | `spring-test` | `MockMvc`, integrációs tesztek |

**Ráépülő projektek (ökoszisztéma):** **Spring Boot** (auto-konfiguráció, starterek, beágyazott Tomcat, `application.properties`, Actuator), **Spring Data** (repository-interfészekből generált adatelérés), **Spring Security** (hitelesítés, jogosultság), **Spring Cloud** (mikroszolgáltatás-infrastruktúra), Spring Batch, Spring Integration.

Konfigurációs módok: XML, annotáció + komponensszkennelés, Java-konfiguráció (`@Configuration` + `@Bean`).

```java
@SpringBootApplication          // @Configuration + @EnableAutoConfiguration + @ComponentScan
public class KonyvtarApplication {
    public static void main(String[] args) { SpringApplication.run(KonyvtarApplication.class, args); }
}
```

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SPECALK-2022-9 – Keretrendszerek: Dependency Injection, IoC-konténer és a Spring](../../SPECALK/SPECALK-09/SPECALK-2022-9_Keretrendszerek_DI_IoC_Spring.md)

- Könyvtár vs. keretrendszer táblázat és ábra; teljes tervezési és implementációs fogalomtár (bővítési pont, profil, CGLIB/JDK proxy); a keretrendszerek ára.
- DI: Fowler 2004, osztálydiagram, interfész-injektálás, kétértelműség feloldása (`List`, `Optional`, `ObjectProvider`), kivételek; DI vs. Factory vs. Service Locator; DI más környezetekben (CDI, Guice, .NET, Angular).
- Scope-ok ábrával, CDI scope-ok, saját scope; Spring singleton vs. GoF Singleton; a két csapda (állapot a singletonban, szűkebb scope a tágabban) szekvenciadiagrammal és kóddal.
- `BeanFactory` vs. `ApplicationContext` részletesen; konténerműködés ábrával; körfüggőség; bean életciklusa 8 lépésben; `proxyBeanMethods`.
- Futtatott, saját mini IoC-konténer (singleton, prototype, `@Primary`, `@Qualifier`, mezőinjektálás, körfüggőség) és kimenetének magyarázata.
- Spring története, modulábra, Boot auto-konfiguráció feltételei; háromféle konfiguráció kóddal és összevetéssel; AOP (advice, pointcut, self-invocation) és MVC röviden; tesztelés Springgel.
- 17 gyakori tévedés, szóbeli próba.
