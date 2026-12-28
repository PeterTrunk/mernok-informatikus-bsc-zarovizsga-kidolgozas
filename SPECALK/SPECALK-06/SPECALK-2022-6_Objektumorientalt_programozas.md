# SPECALK-2022-6 – Objektumorientált programozás

## A hivatalos követelmény

Ismertesse az objektumorientált programozás fogalmát, elveit, eszközeit!

* Osztály, objektum, interfész.
* Osztályok, objektumok közötti kapcsolatok típusai.
* SOLID elvek és megvalósításuk eszközei.

**A felelet váza:**

1. az OOP fogalma, a paradigmák összevetése, osztály- és prototípus-alapú nyelvek;
2. osztály, objektum (identitás és egyenlőség), interfész, absztrakt osztály;
3. az alapelvek és nyelvi eszközeik: absztrakció, egységbezárás, öröklés, polimorfizmus (statikus és dinamikus kötés, futtatott példával), kompozíció öröklés helyett;
4. kapcsolatok: függőség, asszociáció, aggregáció, kompozíció, általánosítás, realizáció, UML-ábrával;
5. a SOLID öt elve, az LSP megsértése a téglalap–négyzet példán, kapcsolat a tervezési mintákkal és a Spring DI-vel;
6. összefüggő példa osztálydiagrammal.

A példák Java 17-re készültek. Az összefüggő program a 6. fejezetben található. A rövid részletek közül az utasításokat egy `main` metódusban, az osztályokat külön típusdeklarációként lehet kipróbálni.

## 1\. Az objektumorientált programozás fogalma

**Az objektumorientált programozás, röviden OOP, olyan programozási paradigma, amely a programot állapottal és viselkedéssel rendelkező, egymással együttműködő objektumokból építi fel.** Az objektumok a hozzájuk tartozó adatokat és műveleteket összefogják, szolgáltatásaikat meghatározott felületen keresztül teszik elérhetővé.

A program tervezésekor meghatározzuk, milyen felelősségek vannak a rendszerben, melyik objektum milyen feladatot végez, és hogyan működnek együtt. Az objektum modellezhet kézzelfogható dolgot, például könyvpéldányt, de absztrakt fogalmat vagy szolgáltatást is, például kölcsönzést, jogosultsági szabályt vagy értesítőt.

Az objektumok együttműködése általában metódushívásokkal valósul meg. Egy szolgáltatás meghívja egy másik objektum műveletét, szükség esetén paramétereket ad át, majd felhasználja a visszatérési értéket. A rendszer működése ezekből az együttműködésekből áll össze.

Az OOP céljai közé tartozik a rendszer áttekinthető felbontása, az adatok és a hozzájuk tartozó szabályok összetartása, a megvalósítás részleteinek elrejtése és a komponensek újrafelhasználása. A jó objektumorientált tervezés elősegíti, hogy egy változtatás hatása kevés, jól meghatározott komponensre terjedjen ki.

### 1.1. Paradigmák és nyelvek

| Paradigma | A program felépítése | Példa |
|---|---|---|
| **Procedurális** | Adatszerkezetek és rajtuk dolgozó eljárások külön. A hozzáférést például modulhatárok korlátozhatják. | C, Pascal |
| **Objektumorientált** | Az adat és a rajta értelmezett műveletek egy objektumban vannak. Az objektumok üzenetekkel (metódushívással) működnek együtt. | Java, C#, C++, Python, Smalltalk |
| **Funkcionális** | Mellékhatás nélküli függvények, megváltoztathatatlan adatok, függvénykompozíció | Haskell, és Javában a lambdák meg a Stream API |

A legtöbb mai nyelv **többparadigmás**. A Java objektumorientált, de a 8-as verzió óta funkcionális elemeket is tartalmaz.

**Története röviden:**

- **Simula 67** (Dahl és Nygaard): az első nyelv osztállyal, objektummal és örökléssel,
- **Smalltalk** (Alan Kay, 1970-es évek): minden objektum, és üzenetküldéssel kommunikál, innen ered az „objektumorientált” kifejezés,
- **C++** (1985), **Java** (1995), **C#** (2000).

**Osztályalapú és prototípus-alapú OOP:**

- **Osztályalapú** nyelvben (Java, C#) a példány egy osztály alapján jön létre.
- **Prototípus-alapú** nyelvben (JavaScript) az objektum egy másik **objektumtól** örököl a prototípusláncon keresztül. A JavaScript `class` kulcsszava (ES2015 óta) is erre épülő nyelvi „cukor”.
- A `SPECALK_6.pdf` 4. oldalának C#–JS összevetéséhez lásd a 7. fejezet pontosításait.

## 2\. Osztály, objektum és interfész

### 2.1. Az osztály

**Az osztály az objektumok szerkezetét és viselkedését meghatározó típus, amelynek alapján példányok hozhatók létre.** Leírja, hogy a példányok milyen adatokat tárolhatnak, milyen műveleteket végezhetnek, és milyen szabályok szerint használhatók.

Az osztály legfontosabb elemei a következők.

|Elem|Feladata|
|-|-|
|Attribútum, adattag vagy mező|Egy tulajdonságot, állapotadatot vagy másik objektumra mutató hivatkozást tárol.|
|Metódus|Az osztályhoz vagy annak példányához tartozó műveletet írja le. Lekérdezheti vagy megváltoztathatja az állapotot.|
|Konstruktor|A példány létrehozásakor beállítja a kezdeti állapotot, és ellenőrizheti annak érvényességét. Neve az osztály neve, visszatérési típusa nincs. Javában destruktor nincs, a már nem elérhető objektumokat a szemétgyűjtő szabadítja fel (`hu_03_OOP_encapsulation.pptx`, 29–30. dia).|
|Hozzáférési szabályok|Meghatározzák, mely tagokat honnan lehet használni.|

Javában a **példánymező** minden objektum saját állapotához tartozik. A **statikus mező** az osztályhoz kapcsolódik, és az adott osztály példányai közösen érhetik el. A példánymetódus egy konkrét objektumon működik, a statikus metódus meghívásához nem kell példányt megadni.

Például a `Konyvpeldany` osztályban a `leltariSzam` példánymező lehet, mert minden könyvpéldánynak saját azonosítója van. Egy közös állandó vagy segédművelet lehet statikus.

### 2.2. Az objektum

**Az objektum egy konkrét futásidejű entitás, osztályalapú OOP esetén valamely osztály példánya. Három alapvető jellemzője az azonosság, az állapot és a viselkedés.**

* **Azonosság vagy identitás.** Az objektum megkülönböztethető más objektumoktól akkor is, ha az adatértékeik megegyeznek.
* **Állapot.** Az objektum jellemzőinek egy adott időpontbeli értékei. Ilyen például egy könyvpéldány leltári száma és kölcsönzési állapota.
* **Viselkedés.** Az objektum által kínált műveletek és az ezekre adott válaszok. Ilyen lehet a kikölcsönzés vagy a visszavétel.

**A példányosítás az a művelet, amelynek során az osztály alapján új objektum jön létre.** Javában erre általában a `new` operátort és a konstruktort használjuk.

```java
Konyvpeldany elso = new Konyvpeldany("L-001");
Konyvpeldany masodik = new Konyvpeldany("L-002");
Konyvpeldany ugyanaz = elso;
```

Az első két sor két objektumot hoz létre. A harmadik sorban egy új változó ugyanarra az objektumra kap hivatkozást, amelyre az `elso` is mutat. Az objektum és az arra hivatkozó változó külön fogalom. Ugyanahhoz az objektumhoz több referencia tartozhat.

Két könyvpéldány címe és szerzője lehet azonos, miközben két külön példányról beszélünk. Az egyik kikölcsönzése a másik állapotát nem változtatja meg.

**Identitás és egyenlőség.** A Java `==` operátora referenciáknál azt vizsgálja, hogy **ugyanaz-e az objektum** (identitás). Az `equals` azt, hogy **egyenlő-e az értékük**, ha az osztály így definiálja.

- Az `Object.equals` alapból identitást vizsgál. Saját értékegyenlőség esetén gondoskodni kell a megfelelő `hashCode`-ról is. Két egyenlő objektum hash-kódja egyezik, a fordított következtetés viszont hibás. Különböző kulcsoknak is lehet azonos hash-kódjuk.
- A `record` (Java 16-tól) érték szerinti `equals`-t és `hashCode`-ot generál.

```java
record Isbn(String ertek) {}                       // equals/hashCode érték szerint, automatikusan

Isbn a = new Isbn("978-963-0"), b = new Isbn("978-963-0");
System.out.println(a == b);                        // false: két külön objektum (identitás)
System.out.println(a.equals(b));                   // true: azonos érték (egyenlőség)
System.out.println(new java.util.HashSet<>(java.util.List.of(a, b)).size()); // 1, mert a.equals(b)
```

*Lefordítva és futtatva a kimenet: `false`, `true`, `1`.*

Az entitások (például egy könyvpéldány) jellemzően **identitás** szerint, az értékobjektumok (ISBN, pénzösszeg, dátum) **érték** szerint egyenlők.

### 2.3. Az interfész és a szerződés

**Az interfész egy komponens használatához biztosított felület, amely meghatározza az elérhető műveleteket.** A hívó ezen a felületen keresztül használja a komponenst, a megvalósítás belső részleteinek ismerete nélkül.

Az interfész szónak két gyakori értelmezése van.

* **Általános értelemben** egy osztály használható felülete, például a publikus metódusainak együttese.
* **Nyelvi elemként** önállóan deklarálható típus, például Javában az `interface` kulcsszóval megadott interfész. Egy osztály vállalhatja ennek megvalósítását.

**A szerződés a művelet használatára és viselkedésére vonatkozó elvárások együttese.** A Java-metódus deklarációja a visszatérési típust is megadja, de az nem része a szignatúrának. Egyszerű, nem generikus esetben a név és a paramétertípusok sorrendje számít. Két `keres(int)` pusztán eltérő visszatérési típussal fordítási hiba. A szerződéshez ezenfelül az érvényes bemenetek, az elvárt eredmény és a hibajelzés szabályai is hozzátartoznak. Ezek egy része dokumentációban vagy tesztekben jelenik meg.

```java
interface Ertesito {
    void kuld(String cimzett, String uzenet);
}
```

Az interfész alapján a kliens tudja, hogyan kezdeményezhet küldést. Az e-mailes és az alkalmazáson belüli megvalósítás ezt a közös felületet kínálhatja. A konkrét kézbesítés módját a megvalósító osztály határozza meg.

Javában egy osztály több interfészt is megvalósíthat az `implements` kulcsszóval. Interfész más interfészeket is kiterjeszthet. Egy interfész közvetlenül nem példányosítható. Tartalmazhat absztrakt metódust, valamint Java 8-tól `default` és statikus, Java 9-től privát segédmetódust is. A `default` metódus alapértelmezett megvalósítást biztosít. Az interfész mezői implicit `public static final` mezők. Egy ilyen referencia nem állítható át, de a hivatkozott objektum ettől még lehet módosítható. [Oracle, default metódusok](https://docs.oracle.com/javase/tutorial/java/IandI/defaultmethods.html)

### 2.4. Absztrakt osztály és interfész összehasonlítása

**Az absztrakt osztály olyan osztály, amelyből közvetlenül nem hozható létre példány.** Közös állapotot és megvalósított műveleteket adhat a leszármazottaknak, valamint absztrakt metódusokkal előírhatja a még megvalósítandó viselkedést. Javában absztrakt osztály absztrakt metódus nélkül is deklarálható.

|Szempont|Absztrakt osztály|Interfész Javában|
|-|-|-|
|Elsődleges szerep|Közös alap egy összetartozó típuscsalád számára.|Közösen vállalható felület és viselkedési szerződés.|
|Példányállapot|Saját mezőket tartalmazhat.|A megvalósító objektum példányállapotát nem tárolja.|
|Konstruktor|Van, a leszármazott inicializálásában részt vesz.|Saját példánykonstruktor nincs.|
|Metódusok|Absztrakt és megvalósított metódusok.|Absztrakt metódusok, továbbá default, statikus és privát segédmetódusok is lehetségesek.|
|Kapcsolat|Egy osztály egy közvetlen osztályból származhat.|Egy osztály több interfészt megvalósíthat.|

Absztrakt osztályt használhatunk közös állapottal rendelkező dokumentumtípusokhoz. Interfészt használhatunk különböző osztályok közös képességére, például nyomtathatóságra vagy értesítésküldésre.

## 3\. Az OOP alapelvei és nyelvi eszközei

### 3.1. Absztrakció

**Az absztrakció a vizsgált feladat szempontjából lényeges jellemzők kiemelése, a részletektől való elvonatkoztatás.** Segít meghatározni, milyen objektumokra, állapotokra és műveletekre van szükség a modellben.

Egy kölcsönzési rendszerben a könyvpéldány azonosítója és elérhetősége lényeges. A papír kémiai összetétele ebben a modellben elhagyható. Egy értesítő használatához a küldési művelet és annak szerződése szükséges, a hálózati kapcsolat felépítésének részleteit az értesítő belseje kezelheti.

**Eszközei** az osztályok, a célzott metódusok, az interfészek és az absztrakt osztályok. Az absztrakció a tervezés egészét érinti, az `abstract` kulcsszó egy konkrét nyelvi eszköze.

### 3.2. Egységbezárás és adatrejtés

**Az egységbezárás a logikailag összetartozó adatok és az azokon dolgozó műveletek egy egységbe szervezése.** Az objektum szabályozott felületet nyújt az állapotának használatához.

**Az adatrejtés a belső állapot és megvalósítás hozzáférésének korlátozása.** Lehetővé teszi, hogy az objektum ellenőrizze az állapotváltozásokat és fenntartsa az érvényességi feltételeit.

**Az invariáns olyan feltétel, amelynek az objektum megengedett állapotaiban teljesülnie kell.** Például a könyvpéldány leltári száma mindig kitöltött, és egy kikölcsönzött példány ismételt kikölcsönzését el kell utasítani.

```java
final class Konyvpeldany {
    private final String leltariSzam;
    private boolean kolcsonozve;

    Konyvpeldany(String leltariSzam) {
        if (leltariSzam == null || leltariSzam.isBlank()) {
            throw new IllegalArgumentException("Hiányzó leltári szám");
        }
        this.leltariSzam = leltariSzam;
    }

    void kikolcsonoz() {
        if (kolcsonozve) {
            throw new IllegalStateException("A példány már ki van kölcsönözve");
        }
        kolcsonozve = true;
    }
}
```

A konstruktor érvényes kezdőállapotot hoz létre. A mező külső módosítását a `private` láthatóság korlátozza, az állapotátmenetet a `kikolcsonoz` művelet ellenőrzi. A korlátozás nélküli setter helyett a feladatot kifejező művelet teszi követhetővé a szabályt.

**Eszközei** a hozzáférési módosítók, a konstruktorbeli ellenőrzések, a felügyelt metódusok és szükség esetén a megváltoztathatatlan objektumok. Javában a `public` széles hozzáférést, a `private` szűk hozzáférést ad, a módosító nélküli tag csomagszintű. A `protected` a csomagon belüli és az örökléshez kötődő hozzáférést teszi lehetővé a nyelv részletes szabályai szerint.

### 3.3. Öröklés

**Az öröklés olyan kapcsolat, amelyben egy leszármazott osztály egy általánosabb ősosztály alapján jön létre, örökli annak megfelelő tagjait, és új tagokkal vagy specializált működéssel egészítheti ki.** A kapcsolat általános és speciális típus viszonyát fejezi ki.

Javában egy `HataridoEmlekezteto` származhat egy általánosabb `Ertesites` osztályból. Az ős például tárolhatja a címzettet, a leszármazott pedig hozzáadhatja a lejárat dátumát. A leszármazott objektum az ős típusán keresztül is használható.

**Eszközei** Javában az `extends`, az őskonstruktor vagy ősművelet elérésére szolgáló `super`, valamint a megfelelő példánymetódusok felülírása. Az ős privát mezőit a leszármazott nem érheti el közvetlenül, azokat az ős saját műveletei kezelik. A konstruktorok nem öröklődnek. A `final` osztály továbböröklése, illetve a `final` metódus felülírása tiltott.

Az öröklés kódot használhat újra, és típusok közötti helyettesíthetőséget is létrehoz. A tervezéskor azt is ellenőrizni kell, hogy a leszármazott betartja-e az ős viselkedési szerződését. Ezt fogalmazza meg az LSP.

### 3.4. Polimorfizmus

**A polimorfizmus, vagy többalakúság azt teszi lehetővé, hogy egy közös típuson keresztül különböző konkrét típusú objektumokat használjunk.** A hívó a közös felületet ismeri, a futó művelet a tényleges objektum megfelelő megvalósítása.

Altípusos polimorfizmusnál egy ősosztály vagy interfész típusú változó különböző leszármazottakra, illetve megvalósításokra hivatkozhat. Az `Ertesito` változó mögött e-mailes vagy alkalmazáson belüli küldő állhat. A `kuld` hívás mindkét esetben ugyanúgy néz ki, a konkrét működés eltérhet.

**A dinamikus kötés** azt jelenti, hogy a megfelelő felülírt példánymetódus kiválasztása futás közben, az objektum tényleges típusa alapján történik. A változó deklarált típusa meghatározza, milyen műveleteket hívhatunk meg rajta.

|Fogalom|Jelentés|Kiválasztás Javában|
|-|-|-|
|Felülírás, override|Egy örökölt példánymetódus megfelelő új megvalósítása a leszármazottban.|Dinamikusan, a tényleges objektum alapján.|
|Túlterhelés, overload|Azonos nevű metódusok különböző paraméterlistával.|Fordításkor, az elérhető aláírások és a deklarált típusok alapján.|

A típusparaméterezés, például a `List<T>`, a paraméteres polimorfizmus eszköze. A tételben az örökléshez és interfészekhez kötődő többalakúságot kell különösen biztosan elmagyarázni.

### 3.5. Statikus és dinamikus kötés egy futtatott példán

```java
class Ertesites {
    String leiras() { return "általános értesítés"; }
}
class HataridoEmlekezteto extends Ertesites {
    @Override String leiras() { return "határidő-emlékeztető"; }
}
class Naplo {
    static String rogzit(Ertesites e)          { return "rogzit(Ertesites)"; }
    static String rogzit(HataridoEmlekezteto h) { return "rogzit(HataridoEmlekezteto)"; }
}

class KotesProba {
    public static void main(String[] args) {
        Ertesites e = new HataridoEmlekezteto();
        System.out.println(e.leiras());       // határidő-emlékeztető
        System.out.println(Naplo.rogzit(e));  // rogzit(Ertesites)
        System.out.println(Naplo.rogzit((HataridoEmlekezteto) e)); // rogzit(HataridoEmlekezteto)
    }
}
```

*Lefordítva és futtatva pontosan ezt írja ki.*

- A **felülírt** metódust a JVM a **tényleges** objektumtípus alapján választja ki (dinamikus kötés).
- A **túlterhelt** változatot a fordító a **deklarált** típus alapján választja ki (statikus kötés).
- A harmadik hívásnál a típusátalakítás megváltoztatja az argumentum fordításkor ismert típusát. Ugyanazt az objektumot adjuk át, mégis a másik túlterhelést választja a fordító. A kaszt itt biztonságos, mert látjuk, milyen objektum jött létre.
- A `static` metódust egy leszármazott elrejtheti. A `private` metódust nem örökli, a `final` példánymetódust örökölheti, de nem írhatja felül. Ezekben az esetekben nincs több felülírt változat, amelyek közül futáskor kellene választani.

### 3.6. Kompozíció öröklés helyett

A GoF-könyv egyik alapelve: **„részesítsd előnyben az objektumkompozíciót az osztályörökléssel szemben”**.

- **Az öröklés** szoros, fordítási idejű kötés („fehér dobozos” újrahasznosítás): a leszármazott függ az ős belső működésétől. Az ős módosítása váratlanul elronthatja (*törékeny ősosztály* probléma).
- **Objektumkompozíciókor** a feladat egy részét egy együttműködő objektumra bízzuk. A 6. fejezetben a küldőt a konstruktor hívásakor választjuk ki. A `final` mező miatt egy adott szolgáltatáspéldányban később már nem cserélhetjük le. A küldő ettől még megosztható, ezért az UML-ábrán ez egyszerű asszociáció. A 4.5. pont szerinti teli rombuszhoz kizárólagos tulajdonlás is kell.
- Ökölszabály:
  - öröklés csak valódi **„egy fajtája”** (*is-a*) viszonynál, ahol az LSP is teljesül,
  - **„van egy”** (*has-a*) vagy **„használ egy”** viszonynál kompozíció.

**Többszörös öröklés.**

- A Java és a C# osztályból csak **egyszeres** öröklést enged, a C++ többszöröst is.
- A többszörös öröklés gondja a **„gyémántprobléma”**: két ős ugyanazt a metódust adja.
- Javában egy osztály több interfészt valósíthat meg. Ha két interfész ugyanolyan `default` metódust ad, a fordító kötelezően felülíratja az osztályban, és ott `Interfesz.super.metodus()` hívással lehet választani.

## 4\. Osztályok és objektumok közötti kapcsolatok

### 4.1. Típusszint és példányszint

**Az osztálydiagram típusokat és a közöttük lehetséges kapcsolatokat írja le. Az objektumdiagram konkrét példányokat és azok egy adott pillanatbeli kapcsolatait mutatja.** Egy osztályok közötti asszociáció példányszintű megvalósulása az objektumok közötti kapcsolat, más néven link.

Például az `Olvaso` és a `Kolcsonzes` között olyan kapcsolat állhat fenn, hogy egy olvasóhoz több kölcsönzés tartozik. Egy konkrét pillanatban az `eva` olvasói objektumhoz a `kolcsonzes1` és a `kolcsonzes2` objektum kapcsolódik.

### 4.2. Függőség

**Függőség akkor áll fenn, ha egy komponens működése vagy meghatározása egy másik komponensre támaszkodik, ezért a használt komponens változása hatással lehet a használójára.** Gyakori esete egy másik típus paraméterként vagy lokális változóként történő használata, illetve egy másik osztály műveletének meghívása.

Például a `BizonylatNyomtato` a `nyomtat(Bizonylat bizonylat)` metódus paraméterét használja. A bizonylat felületének megváltoztatása érintheti a nyomtató kódját.

**Jelölése** szaggatott nyíl a függő, használó elem felől a használt elem felé. Az átmeneti használat jó felismerési támpont, a függőség fogalma általánosan a változás lehetséges hatását fejezi ki.

### 4.3. Asszociáció

**Az asszociáció osztályok közötti strukturális kapcsolat, amely meghatározza, hogy a példányaik milyen módon kapcsolódhatnak egymáshoz.** Kódban gyakran más objektumra mutató mező vagy objektumgyűjtemény fejezi ki.

Egy `Kolcsonzes` ismeri a hozzá tartozó `Olvaso` objektumot. A kapcsolatot az olvasó oldaláról is bejárhatóvá tehetjük, ha az olvasó tárolja a kölcsönzéseit. A bejárhatóságot a modell és a megvalósítás igénye határozza meg.

Az asszociációhoz megadható név, szerepnév, multiplicitás, navigálhatóság és aritás.

* **Szerepnév** a kapcsolat egyik végének feladatát nevezi meg, például `kolcsonzo` vagy `kolcsonzesek`.
* **Multiplicitás vagy számosság** megadja, hány példány kapcsolódhat a másik vég egy példányához. Az `1` pontosan egyet, a `0..1` legfeljebb egyet, a `0..*` tetszőleges számút, az `1..*` legalább egyet jelent.
* **Navigálhatóság** azt jelöli, melyik irányból érhetők el a kapcsolat másik végén álló objektumok. A nyíl a támogatott, az `x` a nem támogatott irányt jelzi, a jelöletlen vég navigálhatósága nincs meghatározva (`SPECALK_6.pdf`, 3. o.).
* **Aritás** a kapcsolatban részt vevő végek száma. A két osztályt összekötő kapcsolat bináris, de több résztvevős kapcsolat is modellezhető.

**Jelölése** folytonos vonal. A végpontokhoz számosság és szerepnév írható, a navigálhatóság megfelelő végponti nyíllal jelölhető.

### 4.4. Aggregáció

**Az aggregáció egész–rész jellegű asszociáció, amelyben a részek önállóan is létezhetnek, életciklusuk független az egésztől.** Megosztott aggregációnál egy rész több egészhez is kapcsolódhat, ha ezt a modell megengedi.

A `SPECALK_6.pdf` 3. oldalán használt egész–rész modellben a „része” viszony aszimmetrikus, tranzitív és irreflexív. Ha A része B-nek, B pedig C-nek, akkor A közvetve C-nek is része. Kör nem alakulhat ki, mert akkor A önmagának is része lenne. Az UML-ben az **üres rombusz** önmagában nem írja elő mindezeket a szabályokat. A megosztott aggregáció pontos jelentését az adott modellben kell rögzíteni.

Például egy olvasókör olvasókból áll. A kör megszűnése után az olvasók továbbra is léteznek, és más körök tagjai is lehetnek. Az egyes életciklus-szabályokat a konkrét modellben rögzíteni kell, mert az üres rombusz jelentése kevésbé szigorú, mint a kompozícióé.

**Jelölése** folytonos vonal üres rombusszal az egész oldalán.

### 4.5. Kompozíció

**A kompozíció erős egész–rész kapcsolat, amelyben az egész felel a részek életciklusáért. Egy rész egy adott időpontban legfeljebb egy kompozíciós egészhez tartozhat.** Az egész törlése a benne maradó részek törlését is maga után vonja a modellben.

Például egy bizonylat a saját bizonylattételeiből áll. Ugyanaz a tétel egyszerre egy bizonylathoz tartozik, és a bizonylat megszüntetésével annak tételei is megszűnnek. A tételben hivatkozott könyv ettől továbbra is létezhet, mert a könyv és a bizonylattétel között más kapcsolat áll fenn.

Az egész létezhet nulla résszel is, ha a számosság ezt megengedi. Például egy új bizonylat kezdetben üres lehet. A kompozíció önmagában nem írja elő, hogy az egésznek minden pillanatban legyen része. Egy rész az egész megszüntetése előtt leválasztható, ha ezt a konkrét modell megengedi. Java-kódban a kapcsolat életciklusát a tervezés és a program szabályai adják, a hivatkozást tároló mező önmagában kevés ennek eldöntéséhez.

A `SPECALK_6.pdf` 4. oldala a kompozíció egyre szigorúbb értelmezéseit is felsorolja a részre nézve: van tartalmazója; a tartalmazója nem változik; az élettartama azonos a tartalmazóéval. A modellben rögzíteni kell, melyiket követjük.

**Jelölése** folytonos vonal teli rombusszal az egész oldalán.

### 4.6. Általánosítás és realizáció

**Az általánosítás egy általánosabb és egy speciálisabb típus közötti kapcsolat.** Osztályok között az öröklés jeleníti meg. UML-ben folytonos vonal és az általánosabb típus felé mutató üres háromszög jelöli.

**A realizáció olyan kapcsolat, amelyben egy elem megvalósítja egy másik elem által előírt szerződést.** Tipikus esete az interfész és az azt megvalósító osztály kapcsolata. UML-ben szaggatott vonal és az interfész felé mutató üres háromszög jelöli.

Az UML osztálydiagramján az absztrakt osztály neve dőlt betűs, az interfészt téglalapos ábrázolásnál a `«interface»` kulcsszó jelöli. Az objektumdiagramon a példány és az osztálya aláhúzott `név : Osztály` felirattal szerepel (`Eloadas_05b_UML.pptx`, 3. dia).

A példányosítás az osztály és a belőle létrejövő objektum viszonyát adja. Az objektum az osztály példánya, az öröklés és az interfészmegvalósítás pedig típusok kapcsolatát fejezi ki.

### 4.7. A kapcsolatok összefoglalása

|Kapcsolat|Tanulható kulcsgondolat|Jelölés|
|-|-|-|
|Függőség|Használat, a változás hatással lehet a használóra.|Szaggatott nyíl a használttípus felé.|
|Asszociáció|Strukturális kapcsolat a típusok példányai között.|Folytonos vonal, számosságokkal.|
|Aggregáció|Egész–rész viszony, önálló életciklusú részekkel.|Üres rombusz az egésznél.|
|Kompozíció|Egész–rész viszony kizárólagos kompozíciós tulajdonlással és életciklus-felelősséggel.|Teli rombusz az egésznél.|
|Általánosítás|A speciális típus az általánosabb típust specializálja.|Folytonos vonal, üres háromszög az ősnél.|
|Realizáció|Az osztály megvalósítja az interfész szerződését.|Szaggatott vonal, üres háromszög az interfésznél.|

```mermaid
classDiagram
    Olvaso "1" -- "0..*" Kolcsonzes
    Olvasokor "0..*" o-- "0..*" Olvaso
    Bizonylat "1" *-- "0..*" Bizonylattetel
    BizonylatNyomtato ..> Bizonylat
    Ertesites <|-- HataridoEmlekezteto
    Ertesito <|.. EmailErtesito
```

Az olvasó és kölcsönzés kapcsolatán az `1` azt jelenti, hogy egy kölcsönzéshez pontosan egy olvasó tartozik. A `0..*` az olvasóhoz tartozó kölcsönzések megengedett számát adja. A két rombusz mindkét esetben az egészhez kerül.

## 5\. SOLID tervezési elvek

**A SOLID öt objektumorientált tervezési elv összefoglaló neve.** Az elvek a felelősségek felosztását, a komponensek közötti függőségeket és a bővíthetőséget segítik. Alkalmazásuk célja a jól módosítható, tesztelhető és áttekinthető program.

Két kapcsolódó fogalom segíti a megértést. **A kohézió** azt fejezi ki, mennyire tartoznak össze egy komponens feladatai. Magas kohéziónál az osztály tagjai egy jól körülírható felelősséget szolgálnak. **A csatoltság** a komponensek közötti függés mértéke. A jól körülhatárolt felületek segítik, hogy egy változás kevés másik modult érintsen.

### 5.1. S – Single Responsibility Principle

**Az egyetlen felelősség elve szerint egy osztálynak vagy modulnak egy összetartozó felelőssége, és ezzel egy fő változási oka legyen.** A felelősség a rendszerben vállalt feladatot jelenti.

Ha egy osztály kölcsönzési szabályt ellenőriz, e-mailt küld és kimutatást formáz, akkor különböző igények miatt változhat. Változhat a könyvtári szabályzat, a levelezőszolgáltató vagy a kimutatás formátuma. Ezek szétválaszthatók egy kölcsönzési szolgáltatásba, egy értesítőbe és egy riportkészítőbe.

**Megvalósítási eszközei** a felelősségek szétválasztása, a magas kohéziójú osztályok, a kapcsolódó műveletek egy helyre szervezése és az eltérő szolgáltatások delegálása. Egy osztály sok metódussal is követheti az elvet, ha azok ugyanahhoz a felelősséghez tartoznak.

**Feleletmondat.** Az SRP alapján azt vizsgálom, milyen egymástól független igények miatt kellene módosítanom az osztályt. [Robert C. Martin, az SRP értelmezése](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

### 5.2. O – Open/Closed Principle

**A nyitott–zárt elv szerint a szoftverelemek legyenek nyitottak a bővítésre és zártak a módosításra.** Úgy alakítsuk ki a változási pontokat, hogy egy új változat bevezetése a már működő kliens kódjának megőrzésével történhessen.

Ha az értesítési szolgáltatás minden küldésnél elágazással vizsgálja az értesítési csatornát, egy új csatorna miatt újabb ágat kell felvenni. Ha egy közös `Ertesito` interfészt hív, akkor az új csatorna új implementációként vezethető be. Az összeállító kód vagy konfiguráció kiválasztja a megfelelő megvalósítást.

**Megvalósítási eszközei** az interfészek, absztrakt osztályok, polimorfizmus, delegálás és a cserélhető viselkedésekhez használható stratégiaminta. A védett változási irányt a feladat alapján választjuk meg. Hibajavítás vagy új követelmény indokolhatja a meglévő kód módosítását is.

**Feleletmondat.** Az OCP megvalósításakor egy várható bővítést közös absztrakció mögé helyezek, így új megvalósítást tudok hozzáadni a kliens átírása nélkül.

### 5.3. L – Liskov Substitution Principle

**A Liskov-féle helyettesítési elv szerint az altípus objektumai az alaptípus objektumainak helyén használhatók úgy, hogy az alaptípus szerződésére támaszkodó program helyes működése megmaradjon.**

Formálisan: ha q(x) bizonyítható tulajdonsága a T típus minden x objektumának, akkor q(y)-nak is teljesülnie kell a T altípusát képező S minden y objektumára (Liskov és Wing; `hu_08_abstract_interface (1).pptx`, 3. dia).

A helyettesíthetőség viselkedésbeli követelmény. A leszármazott működése eltérhet, miközben az alaptípus által vállalt tulajdonságokat megőrzi. A szerződés vizsgálatakor három fogalom fontos.

* **Előfeltétel** az, aminek a hívás előtt teljesülnie kell. Az altípus nem szigoríthatja az előfeltételt.
* **Utófeltétel** az, amit a művelet a sikeres végrehajtás után garantál. Az altípus nem gyengítheti az ígért eredményt.
* **Invariáns** az objektum megengedett állapotaira érvényes szabály. Az altípusnak ezt meg kell őriznie.

Például egy `Ertesito` szerződése minden érvényes regisztrált címzettre engedélyezheti a küldést. Egy olyan megvalósítás, amely ezek közül csak a prémium címzetteket fogadja el, erősebb előfeltételt támasztana. Így a kliens az eredeti szerződés szerint érvényes hívással is hibát kapna. Az e-mailes és az alkalmazáson belüli küldő közötti technikai eltérés önmagában megengedhető, ha a közös szerződést betartják.

**Megvalósítási eszközei** a helyes altípuskapcsolatok választása, az elő- és utófeltételek dokumentálása, az invariánsok megőrzése és ugyanazon szerződést ellenőrző tesztek futtatása minden megvalósításon. A közös metódusaláírás ellenőrzése mellett a működési elvárásokat is vizsgálni kell.

**Feleletmondat.** Az LSP alapján az altípus megőrzi mindazt, amire a kliens az alaptípus szerződése szerint számíthat. [Liskov és Wing, viselkedési altípusosság](https://www.cs.cmu.edu/~wing/publications/LiskovWing94.pdf)

### 5.4. I – Interface Segregation Principle

**Az interfészek szétválasztásának elve szerint a kliensnek csak azoktól a műveletektől kelljen függenie, amelyeket használ.** A felületeket a kliensek összetartozó igényei szerint célszerű kialakítani.

Egy közös dokumentumkezelő interfész tartalmazhat nyomtatást, szkennelést és faxolást. Egy egyszerű nyomtató csak a nyomtatást tudja teljesíteni. A képességeket külön `Nyomtathato`, `Szkennelheto` és `Faxolhato` interfészekkel lehet kifejezni. A többfunkciós eszköz több interfészt is megvalósíthat, a nyomtatási kliensnek pedig elég a nyomtatási felületet ismernie.

**Megvalósítási eszközei** a szerepkörök és képességek szerinti felületfelosztás, a több interfész megvalósítása és a kliensek szűk típusokhoz kötése. Az összetartozó műveleteket továbbra is egy koherens interfészben tartjuk.

**Feleletmondat.** Az ISP csökkenti, hogy a kliensre olyan műveletek változása is hatással legyen, amelyekhez nincs köze.

### 5.5. D – Dependency Inversion Principle

**A függőségmegfordítás elve szerint a magas szintű modulok és az alacsony szintű modulok absztrakcióktól függjenek. Az absztrakciók legyenek függetlenek a megvalósítás részleteitől, és a részletek igazodjanak az absztrakciókhoz.**

A magas szintű modul az üzleti szabályt fogalmazza meg, például mikor kell értesíteni az olvasót. Az alacsony szintű modul a technikai részletet valósítja meg, például hogyan kell a levelezőszolgáltatóhoz kapcsolódni.

Közvetlen függésnél az emlékeztető konkrét e-mailes küldőt hoz létre és használ. DIP alkalmazásakor az üzleti igényhez kialakított `Ertesito` interfészt használja, az e-mailes küldő pedig ezt az interfészt valósítja meg. A forráskódbeli függőségek a közös absztrakció felé mutatnak.

**Megvalósítási eszközei** az interfészek és absztrakt osztályok, a konkrét implementáció külső kiválasztása, valamint a függőséginjektálás. Teszteléskor a valódi küldő helyére ellenőrizhető tesztmegvalósítás adható.

**A függőséginjektálás, DI, a szükséges együttműködő objektum kívülről történő átadása.** Konstruktoros injektáláskor a példány a létrehozásakor megkapja a függőségeit. A DIP tervezési elv, a DI a függőségek átadásának technikája. Konkrét osztály is átadható kívülről, ezért a DIP teljesülését az átadott típus és a modulok szerkezete alapján kell értékelni.

**Feleletmondat.** A DIP megőrzi az üzleti logika függetlenségét a cserélhető technikai megvalósítástól.

### 5.6. A SOLID-elvek közötti különbségek

|Elv|A vizsgált kérdés|Tipikus eszköz|
|-|-|-|
|SRP|Milyen okok miatt változna az osztály?|Felelősségek szétválasztása.|
|OCP|Hogyan bővíthető a működés egy várható irányban?|Polimorfizmus, cserélhető implementáció.|
|LSP|Betartja-e az altípus a közös szerződést?|Helyes altípusmodell, szerződésalapú ellenőrzés.|
|ISP|Milyen felületre van szüksége az adott kliensnek?|Szerepkörönként kialakított interfészek.|
|DIP|Melyik modul melyik típustól függ?|Absztrakciókhoz kötött üzleti logika.|

### 5.7. Az LSP megsértése: téglalap és négyzet

A klasszikus példa: matematikailag minden négyzet téglalap, mégis hibás, ha a `Negyzet` a módosítható `Teglalap` leszármazottja.

```java
class Teglalap {
    protected int szel, mag;
    void setSzelesseg(int s) { szel = s; }
    void setMagassag(int m)  { mag = m; }
    int terulet() { return szel * mag; }
}
class Negyzet extends Teglalap {
    @Override void setSzelesseg(int s) { szel = mag = s; }   // az oldalakat együtt kell tartani
    @Override void setMagassag(int m)  { szel = mag = m; }
}

class AlakzatProba {
    static int kliens(Teglalap t) {
        t.setSzelesseg(5);
        t.setMagassag(4);
        return t.terulet();
    }
    public static void main(String[] args) {
        System.out.println(kliens(new Teglalap())); // 20
        System.out.println(kliens(new Negyzet()));  // 16
    }
}
```

*Lefordítva és futtatva valóban 20 és 16 az eredmény.*

- A `Negyzet` második hívása, a `setMagassag(4)` az előzőleg 5-re beállított szélességet is 4-re írja. Ezzel sérül a szerződés, amely szerint a két méret egymástól függetlenül módosítható.
- A kliens hibásan működik, pedig fordítási hiba nincs.
- **Megoldás:**
  - közös `Alakzat` interfész kizárólag `terulet()` művelettel, vagy
  - megváltoztathatatlan (`final` mezős, `record`) téglalap és négyzet. Ezeknél nincs „független oldalbeállítás” ígéret, amit meg lehetne szegni.

### 5.8. SOLID, tervezési minták és a Spring

A **tervezési minták** (GoF, 1994: 23 minta) a SOLID elvek bevált megvalósításai. Három csoportjuk:

- **létrehozási:** Factory Method, Builder, Singleton,
- **szerkezeti:** Adapter, Decorator, Composite, Proxy,
- **viselkedési:** Strategy, Observer, Template Method, Command.

| Elv | Gyakran ezt a mintát használjuk hozzá |
|---|---|
| OCP | **Strategy** (cserélhető algoritmus egy interfész mögött, mint az `Ertesito`), **Decorator** (viselkedés hozzáadása módosítás nélkül), Template Method |
| DIP | Az üzleti kód felületet kér. A példányt például gyár állíthatja elő, és konstruktorinjektálással kaphatja meg a kliens. A DI önmagában még konkrét osztályhoz is köthet. |
| ISP | **Adapter** (egy szélesebb felületből szűk, klienshez illő interfész) |
| SRP | **Facade** és Command (a felelősségek szétszedése, egységes belépési pont) |

**Springben** a konténer elvégezheti az összekötést. A függések irányáról a programozó dönt (lásd még SPECALK-09).

- az **IoC-konténer** hozza létre és köti össze az objektumokat (beaneket),
- a szolgáltatás konstruktora a példában az `Ertesito` interfészt kérheti, de a Spring konkrét típust is tud injektálni,
- a konkrét megvalósítást a konténer választja ki (`@Primary`, `@Qualifier`, profil).
- Tranzakciókezelésnél a Spring alapértelmezésben proxyn keresztül fogja el a hívást. A `@Transactional` a kívánt tranzakciós viselkedést jelöli.

## 6\. Összefüggő gyakorlati példa

A könyvtári alkalmazás értesíti az olvasót, ha közeledik a határidő. Az alábbi rövid Java-példában egy szolgáltatás megkapja a használni kívánt értesítőt. Az e-mailt ténylegesen küldő hálózati kód helyét itt konzolos kiírás szemlélteti.

```java
interface Ertesito {
    void kuld(String cimzett, String uzenet);
}

final class EmailErtesito implements Ertesito {
    @Override
    public void kuld(String cimzett, String uzenet) {
        System.out.println("E-mail küldése: " + cimzett + " – " + uzenet);
    }
}

final class AlkalmazasonBeluliErtesito implements Ertesito {
    @Override
    public void kuld(String cimzett, String uzenet) {
        System.out.println("Belső értesítés: " + cimzett + " – " + uzenet);
    }
}

final class LejaratiEmlekezteto {
    private final Ertesito ertesito;

    public LejaratiEmlekezteto(Ertesito ertesito) {
        this.ertesito = java.util.Objects.requireNonNull(ertesito);
    }

    public void emlekeztet(String cimzett) {
        ertesito.kuld(cimzett, "Holnap lejár a kölcsönzésed.");
    }
}

class Pelda {
    public static void main(String[] args) {
        Ertesito kuldo = new EmailErtesito();
        LejaratiEmlekezteto szolgaltatas = new LejaratiEmlekezteto(kuldo);
        szolgaltatas.emlekeztet("olvaso-42");
    }
}
```

A példa osztálydiagramja:

```mermaid
classDiagram
    class Ertesito {
        <<interface>>
        +kuld(cimzett, uzenet) void
    }
    class EmailErtesito {
        +kuld(cimzett, uzenet) void
    }
    class AlkalmazasonBeluliErtesito {
        +kuld(cimzett, uzenet) void
    }
    class LejaratiEmlekezteto {
        -Ertesito ertesito
        +LejaratiEmlekezteto(Ertesito)
        +emlekeztet(cimzett) void
    }
    class Pelda {
        +main(args) void$
    }
    Ertesito <|.. EmailErtesito : realizáció
    Ertesito <|.. AlkalmazasonBeluliErtesito : realizáció
    LejaratiEmlekezteto --> "1" Ertesito : asszociáció
    Pelda ..> LejaratiEmlekezteto : függőség
    Pelda ..> EmailErtesito : létrehozza
```

*A `LejaratiEmlekezteto` csak az interfészt ismeri (DIP). A konkrét `EmailErtesito`-t a `Pelda` hozza létre és adja át (DI). A `$` a statikus tagot, a `-` a privát, a `+` a publikus tagot jelöli.*

*A teljes példát lefordítottam és lefuttattam: az „E-mail küldése: olvaso-42 – Holnap lejár a kölcsönzésed.” sort írja ki.*

A példa az alábbi fogalmakat kapcsolja össze.

* **Osztály és objektum.** Az `EmailErtesito` egy osztály. A `new EmailErtesito()` egy konkrét objektumot hoz létre.
* **Interfész és realizáció.** Az `Ertesito` a közös felület, az `implements` fejezi ki a megvalósítás vállalását.
* **Egységbezárás.** A szolgáltatás a privát mezőjén keresztül kezeli az együttműködő objektumot.
* **Asszociáció.** A szolgáltatás tartós hivatkozást őriz az értesítőre. Az értesítőt kívül hozzuk létre, és más szolgáltatásnak is átadhatjuk.
* **Polimorfizmus.** Az `ertesito.kuld` a ténylegesen átadott objektum metódusát futtatja.
* **SRP.** A szolgáltatás szervezi az emlékeztetést, a küldő a csatorna szerinti továbbítást kezeli.
* **OCP.** Új értesítő implementáció hozzáadható a szolgáltatás átírása nélkül.
* **LSP.** Az új küldőnek az `Ertesito` közös működési szerződését is teljesítenie kell.
* **ISP.** A szolgáltatásnak csak a küldési műveletre van szüksége, az adminisztráció külön felületet kaphat.
* **DIP és DI.** A szolgáltatás az interfészt ismeri, a konkrét küldőt pedig konstruktoron kapja meg.

A kódrészlet az együttműködés szerkezetét mutatja. A konkrét üzleti rendszerben a lejárat megállapítását, a hibajelzést és a kézbesítésre vonatkozó szerződést is ki kell dolgozni.

## 7\. A meglévő anyagok fontos pontosításai

Az alábbi pontok segítenek, ha a `SPECALK_6.pdf`-et vagy az előadásokat ezzel a kidolgozással párhuzamosan olvasod.

|Korábbi megfogalmazás vagy hiány|A feleletben használandó pontosítás|
|-|-|
|Az osztály, objektum és interfész a `SPECALK_6.pdf`-ben főként a kiírásban szerepel.|A 2. fejezet mindegyiket külön definiálja, az interfész szerződését és az absztrakt osztályhoz való viszonyát is tárgyalja.|
|A kompozíciónál a `SPECALK_6.pdf` (4. o.) szerint a tartalmazó objektum nem létezhet rész nélkül.|Az egészhez megengedett részek számát a multiplicitás írja elő. Nulla rész is megengedett lehet. A kompozíció a kizárólagos kompozíciós tulajdonlást és az életciklus-felelősséget fejezi ki.|
|Az interfész csak absztrakt metódusokat tartalmazhat, implementációt nem (`hu_08_abstract_interface (1).pptx`, 22. dia).|Javában default, statikus és privát metódusok is használhatók. A default metódusnak lehet megvalósítása.|
|A DIP szerint általában tilos konkrét osztályból származtatni vagy metódust felülírni (`SPECALK_6.pdf`, 2. o.).|Az absztrakciótól függés a cserélhető részletek leválasztását segíti. A konkrét osztályból való öröklés és a felülírás megfelelő szerződés mellett használható nyelvi eszköz.|
|Az SRP egy metódust jelent osztályonként, illetve metódusonként is egy felelősséget (`SPECALK_6.pdf`, 2. o.).|Egy összetartozó felelősség több metódust is igényelhet. A változási okokat vizsgáljuk.|
|Az LSP minden működést teljesen azonossá tesz.|Az altípus megőrzi az alaptípus által vállalt tulajdonságokat, miközben a konkrét megvalósítás és a további képességek eltérhetnek.|
|`SPECALK_6.pdf`, 2. o.: „Egyetlen változó se hivatkozzon konkrét osztályra, egyetlen osztály se származzon konkrét osztályból.”|Ezek Robert C. Martin heurisztikái, nem szigorú szabályok. A stabil, ritkán változó konkrét osztályokra (`String`, `LocalDate`) nyugodtan hivatkozhatunk. Az elv a **változékony** részletek leválasztásáról szól.|
|`SPECALK_6.pdf`, 1. o.: „Az objektum belseje sérthetetlen.”|A láthatóság fordítási idejű védelem. Reflexióval vagy egy kiadott, módosítható belső referencián (például egy visszaadott `List` mezőn) át az állapot mégis megsérülhet. Ezért kell védekező másolat vagy megváltoztathatatlan gyűjtemény (`List.copyOf`).|
|`SPECALK_6.pdf`, 4. o.: „A JavaScript fő paradigmája a procedurális programozás.”|A JavaScript többparadigmás: prototípus-alapú objektumorientált, funkcionális (első osztályú függvények) és procedurális is. Osztályszintaxisa ES2015 óta van.|
|`SPECALK_6.pdf`, 4. o.: „A JavaScriptnek nincs integer típusa, nem támogatja a generikusokat, kevesebb erőforrást használ.”|A `Number` 64 bites lebegőpontos, de ES2020 óta van `BigInt`. A JavaScriptben nincs a Java típusparamétereihez hasonló statikus generikus deklaráció. A TypeScript típusellenőrzéséhez használhatunk generikusokat. Az erőforrásigény a futtatókörnyezettől és a programtól függ, nem a nyelvtől.|
|A polimorfizmus fajtái: override és overload (`SPECALK_6.pdf`, 1. o.).|A felülírás **altípusos** (futás idejű) polimorfizmus. A túlterhelés **ad hoc**, fordítási idejű polimorfizmus. A generikusok **paraméteres** polimorfizmust adnak. A vizsgán a dinamikus kötés a lényeg, lásd a 3.5 példáját.|
|`SPECALK_6.pdf`, 4. o.: „A JavaScript elhalhat szintaktikai hiba miatt futásidőben.”|A hibás szkript már az elemzéskor elakad. Futás közben létrehozott kód elemzésekor is kaphatunk `SyntaxError` hibát, például a `new Function("var =")` hívásnál. Más eset a hiányzó tulajdonság. Ha `const o = {}`, akkor `o.hianyzik` értéke `undefined`, és csak a függvényként meghívása, az `o.hianyzik()` okoz `TypeError` hibát.|
|`Eloadas_05b_UML.pptx`, 8. dia: a realizáció az osztály és a belőle példányosított objektum kapcsolatát is megjeleníti.|Az UML-ben a realizáció egy szerződés és megvalósítója kapcsolata, tipikusan interfész–osztály. Az objektum és osztálya viszonyát a példányjelölés (`név : Osztály`) fejezi ki az objektumdiagramon.|

## 8\. Rövid ismétlési vázlat

1. **OOP.** Együttműködő, állapottal és viselkedéssel rendelkező objektumokból felépülő programozási paradigma.
2. **Osztály.** Típus, amely meghatározza a példányok szerkezetét és műveleteit.
3. **Objektum.** Konkrét példány azonossággal, állapottal és viselkedéssel.
4. **Interfész.** Közös használati felület és szerződés, amelynek több megvalósítása lehet.
5. **Absztrakció és egységbezárás.** Lényegkiemelés, az összetartozó adatok és műveletek összefogása, felügyelt állapotváltozás.
6. **Öröklés és polimorfizmus.** Specializált típusok kialakítása és használata közös típuson keresztül.
7. **Kapcsolatok.** Függőség, asszociáció, aggregáció, kompozíció, általánosítás, realizáció, a számosság és az UML-jelölések értelmezése.
8. **SOLID.** SRP – felelősség, OCP – bővíthetőség, LSP – szerződés szerinti helyettesíthetőség, ISP – klienshez illő felület, DIP – absztrakcióktól függés.
9. **Megvalósítás.** Láthatóságok, konstruktorok, interfészek, öröklés, felülírás, delegálás, függőséginjektálás.
10. **Példa.** Egy emlékeztető szolgáltatás cserélhető értesítőt kap, és a közös interfészen keresztül hívja.

## 9\. Szóbeli ellenőrző kérdések

|Kérdés|A válaszban szereplő lényeg|
|-|-|
|Mi az objektum három jellemzője?|Azonosság, állapot és viselkedés, mindegyikhez példa.|
|Két változó ugyanarra a példányra mutat. Hány objektum van?|Egy objektum, két referencia.|
|Mit ad hozzá az adatrejtés az egységbezáráshoz?|Korlátozott hozzáférést a belső állapothoz, a megengedett állapotátmenetek ellenőrzését.|
|Mi az invariáns?|Az objektum megengedett állapotaiban teljesülő feltétel.|
|Mikor használnál interfészt, és mikor absztrakt osztályt?|Közös szerep vagy szerződés, illetve közös példányállapot és részleges megvalósítás.|
|Hogyan választódik ki a felülírt metódus?|Futás közben a tényleges objektumtípus alapján.|
|Mi a különbség a felülírás és a túlterhelés között?|Örökölt viselkedés specializálása, illetve különböző paraméterlistájú azonos nevű metódusok.|
|Mit jelent az asszociáció végén a 0..*?|A másik vég egy példányához nulla vagy több példány kapcsolódhat ezen a végen.|
|Hogyan különbözteted meg az aggregációt és a kompozíciót?|Tulajdonlás, megoszthatóság és életciklus alapján, példával.|
|Hol van az üres és a teli rombusz?|Az egész oldalán.|
|Mi a realizáció?|Egy szerződés megvalósítása, tipikusan interfész implementálása.|
|Hogyan ismered fel az SRP megsértését?|Az osztály több, egymástól független változási okot gyűjt össze.|
|Milyen eszközzel teljesíted az OCP-t?|A várható változási pont mögé közös interfészt és cserélhető implementációkat helyezek.|
|Mit sért az altípus szigorúbb előfeltétele?|Az LSP-t, mert a korábban érvényes klienshívás elutasíthatóvá válik.|
|Miért jó a kisebb, szerepkörhöz illő interfész?|A kliens függőségeit az általa használt műveletekre korlátozza.|
|Mi a DIP és a DI viszonya?|A DIP a függések tervezési elve, a DI az együttműködő objektum átadásának technikája.|
|Mi a különbség a `==` és az `equals` között?|Referenciáknál a `==` azonosságot vizsgál. Az `equals` működését az osztály határozza meg, alapból az is azonosságot vizsgál. Egyenlő objektumok hash-kódja azonos.|
|Melyik metódus fut: `Ertesites e = new HataridoEmlekezteto(); e.leiras()`?|A leszármazotté (dinamikus kötés). Egy túlterhelt `rogzit(e)` hívásnál viszont a deklarált típus dönt.|
|Miért sérti a négyzet a téglalap LSP-jét?|Megszegi a „két oldal függetlenül állítható” utófeltételt: 5 × 4 helyett 16 lesz a terület.|
|Mikor használsz öröklést, és mikor kompozíciót?|Öröklést valódi „egy fajtája” viszonynál, ha az LSP teljesül. Egyébként kompozíciót és delegálást.|
|Melyik tervezési minta valósítja meg az OCP-t az értesítő példában?|A Strategy: a cserélhető küldési mód egy közös interfész mögött van.|

## Források

- [Hivatalos tételsor](../../README.md#specalk) – `spec-alk-2022-hu-221024020330.pdf`, SPECALK-2022-6. Összevetéshez `SPECALK_6.pdf`, 1–4. o.
- `hu_03_OOP_encapsulation.pptx` – 13–17., 23–32. dia (objektum és egységbezárás).
- `hu_05_OOP_static_array_commonClasses.pptx` – 3–5. dia (osztály és példány).
- `hu_06_OOP_methods_inheritance_polymorphism.pptx` – 14–33. dia (öröklés, LSP, polimorfizmus).
- `hu_08_abstract_interface (1).pptx` – 2–3., 10–11., 16–23. dia (SOLID és interfészek).
- `hu_08b_UML_alapok (1).pptx` – 3–10. dia (kapcsolatok).
- `Eloadas_05b_UML.pptx` – 3–10. dia (UML-jelölések).
- `00_spring.pdf` – 9–14. o. (IoC és AOP).
- [JLS 9 – interfészek](https://docs.oracle.com/javase/specs/jls/se17/html/jls-9.html), [JLS 8.4 – metódusok](https://docs.oracle.com/javase/specs/jls/se17/html/jls-8.html), [JLS 15.12 – hívás](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html), [Object – equals és hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html).
- [OMG UML 2.5.1](https://www.omg.org/spec/UML/2.5.1/PDF) – 9. fejezet, Property, AggregationKind, InstanceSpecification.
- MDN – [függvényként nem hívható érték](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Errors/Not_a_function), [a Function konstruktor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/Function).
