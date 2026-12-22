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

A kidolgozás az általános fogalmakból indul ki, majd Java-példákon mutatja meg az alkalmazásukat. A fejezetek végén megadott tananyagok az egyes magyarázatokhoz tartozó források. A végén rövid feleletvázlat és ellenőrző kérdések segítik az ismétlést. [Hivatalos tételsor, SPECALK-2022-6](../../README.md#specalk)

## 1\. Az objektumorientált programozás fogalma

**Az objektumorientált programozás, röviden OOP, olyan programozási paradigma, amely a programot állapottal és viselkedéssel rendelkező, egymással együttműködő objektumokból építi fel.** Az objektumok a hozzájuk tartozó adatokat és műveleteket összefogják, szolgáltatásaikat meghatározott felületen keresztül teszik elérhetővé.

A program tervezésekor meghatározzuk, milyen felelősségek vannak a rendszerben, melyik objektum milyen feladatot végez, és hogyan működnek együtt. Az objektum modellezhet kézzelfogható dolgot, például könyvpéldányt, de absztrakt fogalmat vagy szolgáltatást is, például kölcsönzést, jogosultsági szabályt vagy értesítőt.

Az objektumok együttműködése általában metódushívásokkal valósul meg. Egy szolgáltatás meghívja egy másik objektum műveletét, szükség esetén paramétereket ad át, majd felhasználja a visszatérési értéket. A rendszer működése ezekből az együttműködésekből áll össze.

Az OOP céljai közé tartozik a rendszer áttekinthető felbontása, az adatok és a hozzájuk tartozó szabályok összetartása, a megvalósítás részleteinek elrejtése és a komponensek újrafelhasználása. A jó objektumorientált tervezés elősegíti, hogy egy változtatás hatása kevés, jól meghatározott komponensre terjedjen ki. Prog2, egységbezárás, 13–17. és 23–26. dia (helyi forrás)

### 1.1. Paradigmák és nyelvek

| Paradigma | A program felépítése | Példa |
|---|---|---|
| **Procedurális** | Adatszerkezetek és rajtuk dolgozó eljárások külön. Az adat bárhonnan módosítható. | C, Pascal |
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
- A kapott jegyzet C# és JS összevetéséhez lásd a 7. fejezet pontosításait.

## 2\. Osztály, objektum és interfész

### 2.1. Az osztály

**Az osztály az objektumok szerkezetét és viselkedését meghatározó típus, amelynek alapján példányok hozhatók létre.** Leírja, hogy a példányok milyen adatokat tárolhatnak, milyen műveleteket végezhetnek, és milyen szabályok szerint használhatók.

Az osztály legfontosabb elemei a következők.

|Elem|Feladata|
|-|-|
|Attribútum, adattag vagy mező|Egy tulajdonságot, állapotadatot vagy másik objektumra mutató hivatkozást tárol.|
|Metódus|Az osztályhoz vagy annak példányához tartozó műveletet írja le. Lekérdezheti vagy megváltoztathatja az állapotot.|
|Konstruktor|A példány létrehozásakor beállítja a kezdeti állapotot, és ellenőrizheti annak érvényességét.|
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

Két könyvpéldány címe és szerzője lehet azonos, miközben két külön példányról beszélünk. Az egyik kikölcsönzése a másik állapotát nem változtatja meg. Prog2, osztály és objektum, 3–5. dia (helyi forrás)

**Identitás és egyenlőség.** A Java `==` operátora referenciáknál azt vizsgálja, hogy **ugyanaz-e az objektum** (identitás). Az `equals` azt, hogy **egyenlő-e az értékük**, ha az osztály így definiálja.

- Ha az `equals`-t felülírjuk, a `hashCode`-ot is felül kell írni, különben a `HashSet` és a `HashMap` hibásan működik.
- A `record` (Java 16-tól) érték szerinti `equals`-t és `hashCode`-ot generál.

```java
record Isbn(String ertek) {}                       // equals/hashCode érték szerint, automatikusan

Isbn a = new Isbn("978-963-0"), b = new Isbn("978-963-0");
System.out.println(a == b);                        // false: két külön objektum (identitás)
System.out.println(a.equals(b));                   // true: azonos érték (egyenlőség)
System.out.println(new HashSet<>(List.of(a, b)).size());   // 1: a hashCode is egyezik
```

*Lefordítva és futtatva a kimenet: `false`, `true`, `1`.*

Az entitások (például egy könyvpéldány) jellemzően **identitás** szerint, az értékobjektumok (ISBN, pénzösszeg, dátum) **érték** szerint egyenlők.

### 2.3. Az interfész és a szerződés

**Az interfész egy komponens használatához biztosított felület, amely meghatározza az elérhető műveleteket.** A hívó ezen a felületen keresztül használja a komponenst, a megvalósítás belső részleteinek ismerete nélkül.

Az interfész szónak két gyakori értelmezése van.

* **Általános értelemben** egy osztály használható felülete, például a publikus metódusainak együttese.
* **Nyelvi elemként** önállóan deklarálható típus, például Javában az `interface` kulcsszóval megadott interfész. Egy osztály vállalhatja ennek megvalósítását.

**A szerződés a művelet használatára és viselkedésére vonatkozó elvárások együttese.** Az aláírás megadja a művelet nevét, paramétereit és visszatérési típusát. A szerződéshez ezenfelül az érvényes bemenetek, az elvárt eredmény és a hibajelzés szabályai is hozzátartoznak. Ezek egy része dokumentációban vagy tesztekben jelenik meg.

```java
interface Ertesito {
    void kuld(String cimzett, String uzenet);
}
```

Az interfész alapján a kliens tudja, hogyan kezdeményezhet küldést. Az e-mailes és az alkalmazáson belüli megvalósítás ezt a közös felületet kínálhatja. A konkrét kézbesítés módját a megvalósító osztály határozza meg.

Javában egy osztály több interfészt is megvalósíthat az `implements` kulcsszóval. Interfész más interfészeket is kiterjeszthet. Egy interfész közvetlenül nem példányosítható. Tartalmazhat absztrakt metódust, valamint megfelelő Java-verzióban `default`, statikus és privát metódust is. A `default` metódus alapértelmezett megvalósítást biztosít. Az interfész mezői állandók, a megvalósító objektum változó példányállapotát az osztály tárolja. Prog2, absztrakt osztály és interfész, 16–23. dia (helyi forrás) · [Oracle, default metódusok](https://docs.oracle.com/javase/tutorial/java/IandI/defaultmethods.html)

### 2.4. Absztrakt osztály és interfész összehasonlítása

**Az absztrakt osztály olyan osztály, amelyből közvetlenül nem hozható létre példány.** Közös állapotot és megvalósított műveleteket adhat a leszármazottaknak, valamint absztrakt metódusokkal előírhatja a még megvalósítandó viselkedést. Javában absztrakt osztály absztrakt metódus nélkül is deklarálható.

|Szempont|Absztrakt osztály|Interfész Javában|
|-|-|-|
|Elsődleges szerep|Közös alap egy összetartozó típuscsalád számára.|Közösen vállalható felület és viselkedési szerződés.|
|Példányállapot|Saját mezőket tartalmazhat.|A megvalósító objektum példányállapotát nem tárolja.|
|Konstruktor|Van, a leszármazott inicializálásában részt vesz.|Saját példánykonstruktor nincs.|
|Metódusok|Absztrakt és megvalósított metódusok.|Absztrakt metódusok, továbbá default, statikus és privát segédmetódusok is lehetségesek.|
|Kapcsolat|Egy osztály egy közvetlen osztályból származhat.|Egy osztály több interfészt megvalósíthat.|

Absztrakt osztályt használhatunk közös állapottal rendelkező dokumentumtípusokhoz. Interfészt használhatunk különböző osztályok közös képességére, például nyomtathatóságra vagy értesítésküldésre. Prog2, absztrakt osztályok, 10–11. és 22–23. dia (helyi forrás)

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

**Eszközei** a hozzáférési módosítók, a konstruktorbeli ellenőrzések, a felügyelt metódusok és szükség esetén a megváltoztathatatlan objektumok. Javában a `public` széles hozzáférést, a `private` szűk hozzáférést ad, a módosító nélküli tag csomagszintű. A `protected` a csomagon belüli és az örökléshez kötődő hozzáférést teszi lehetővé a nyelv részletes szabályai szerint. Prog2, egységbezárás, 23–32. dia (helyi forrás)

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

A típusparaméterezés, például a `List<T>`, a paraméteres polimorfizmus eszköze. A tételben az örökléshez és interfészekhez kötődő többalakúságot kell különösen biztosan elmagyarázni. Prog2, öröklés és polimorfizmus, 14–33. dia (helyi forrás)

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

Ertesites e = new HataridoEmlekezteto();   // deklarált típus: Ertesites, tényleges: HataridoEmlekezteto
System.out.println(e.leiras());            // határidő-emlékeztető      ← felülírás: futás közben dől el
System.out.println(Naplo.rogzit(e));       // rogzit(Ertesites)          ← túlterhelés: fordításkor dől el
```

*Lefordítva és futtatva pontosan ezt írja ki.*

- A **felülírt** metódust a JVM a **tényleges** objektumtípus alapján választja ki (dinamikus kötés, virtuális metódustábla).
- A **túlterhelt** változatot a fordító a **deklarált** típus alapján választja ki (statikus kötés).
- Ezért kerül az `e` a `rogzit(Ertesites)` változatba, holott valójában emlékeztető.
- A `static`, a `private` és a `final` metódusok sem kötődnek dinamikusan.

### 3.6. Kompozíció öröklés helyett

A GoF-könyv egyik alapelve: **„részesítsd előnyben az objektumkompozíciót az osztályörökléssel szemben”**.

- **Az öröklés** szoros, fordítási idejű kötés („fehér dobozos” újrahasznosítás): a leszármazott függ az ős belső működésétől. Az ős módosítása váratlanul elronthatja (*törékeny ősosztály* probléma).
- **A kompozíció** azt jelenti, hogy egy másik objektumot mezőként tartalmazunk, és annak delegálunk. Ez lazább, futás közben cserélhető kötés („fekete dobozos” újrahasznosítás). A 6. fejezet példájában a `LejaratiEmlekezteto` így használja az `Ertesito`-t.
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
* **Multiplicitás vagy számosság** megadja, hány példány kapcsolódhat a másik vég egy példányához. Az `1` pontosan egyet, a `0..1` legfeljebb egyet, a `0..\*` tetszőleges számút, az `1..\*` legalább egyet jelent.
* **Navigálhatóság** azt jelöli, melyik irányból érhetők el a kapcsolat másik végén álló objektumok.
* **Aritás** a kapcsolatban részt vevő végek száma. A két osztályt összekötő kapcsolat bináris, de több résztvevős kapcsolat is modellezhető.

**Jelölése** folytonos vonal. A végpontokhoz számosság és szerepnév írható, a navigálhatóság megfelelő végponti nyíllal jelölhető.

### 4.4. Aggregáció

**Az aggregáció egész–rész jellegű asszociáció, amelyben a részek önállóan is létezhetnek, életciklusuk független az egésztől.** Megosztott aggregációnál egy rész több egészhez is kapcsolódhat, ha ezt a modell megengedi.

Például egy olvasókör olvasókból áll. A kör megszűnése után az olvasók továbbra is léteznek, és más körök tagjai is lehetnek. Az egyes életciklus-szabályokat a konkrét modellben rögzíteni kell, mert az üres rombusz jelentése kevésbé szigorú, mint a kompozícióé.

**Jelölése** folytonos vonal üres rombusszal az egész oldalán.

### 4.5. Kompozíció

**A kompozíció erős egész–rész kapcsolat, amelyben az egész felel a részek életciklusáért. Egy rész egy adott időpontban legfeljebb egy kompozíciós egészhez tartozhat.** Az egész törlése a benne maradó részek törlését is maga után vonja a modellben.

Például egy bizonylat a saját bizonylattételeiből áll. Ugyanaz a tétel egyszerre egy bizonylathoz tartozik, és a bizonylat megszüntetésével annak tételei is megszűnnek. A tételben hivatkozott könyv ettől továbbra is létezhet, mert a könyv és a bizonylattétel között más kapcsolat áll fenn.

Az egész létezhet nulla résszel is, ha a számosság ezt megengedi. Például egy új bizonylat kezdetben üres lehet. A kompozíció önmagában nem írja elő, hogy az egésznek minden pillanatban legyen része. Egy rész az egész megszüntetése előtt leválasztható, ha ezt a konkrét modell megengedi. Java-kódban a kapcsolat életciklusát a tervezés és a program szabályai adják, a hivatkozást tároló mező önmagában kevés ennek eldöntéséhez.

**Jelölése** folytonos vonal teli rombusszal az egész oldalán.

### 4.6. Általánosítás és realizáció

**Az általánosítás egy általánosabb és egy speciálisabb típus közötti kapcsolat.** Osztályok között az öröklés jeleníti meg. UML-ben folytonos vonal és az általánosabb típus felé mutató üres háromszög jelöli.

**A realizáció olyan kapcsolat, amelyben egy elem megvalósítja egy másik elem által előírt szerződést.** Tipikus esete az interfész és az azt megvalósító osztály kapcsolata. UML-ben szaggatott vonal és az interfész felé mutató üres háromszög jelöli.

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

Az olvasó és kölcsönzés kapcsolatán az `1` azt jelenti, hogy egy kölcsönzéshez pontosan egy olvasó tartozik. A `0..\*` az olvasóhoz tartozó kölcsönzések megengedett számát adja. A két rombusz mindkét esetben az egészhez kerül. Prog2, UML-alapok, 3–10. dia (helyi forrás) · Prog3, UML-alapok, 3–10. dia (helyi forrás)

## 5\. SOLID tervezési elvek

**A SOLID öt objektumorientált tervezési elv összefoglaló neve.** Az elvek a felelősségek felosztását, a komponensek közötti függőségeket és a bővíthetőséget segítik. Alkalmazásuk célja a jól módosítható, tesztelhető és áttekinthető program.

Két kapcsolódó fogalom segíti a megértést. **A kohézió** azt fejezi ki, mennyire tartoznak össze egy komponens feladatai. Magas kohéziónál az osztály tagjai egy jól körülírható felelősséget szolgálnak. **A csatoltság** a komponensek közötti függés mértéke. A jól körülhatárolt felületek segítik, hogy egy változás kevés másik modult érintsen.

### 5.1. S – Single Responsibility Principle

**Az egyetlen felelősség elve szerint egy osztálynak vagy modulnak egy összetartozó felelőssége, és ezzel egy fő változási oka legyen.** A felelősség a rendszerben vállalt feladatot jelenti.

Ha egy osztály kölcsönzési szabályt ellenőriz, e-mailt küld és kimutatást formáz, akkor különböző igények miatt változhat. Változhat a könyvtári szabályzat, a levelezőszolgáltató vagy a kimutatás formátuma. Ezek szétválaszthatók egy kölcsönzési szolgáltatásba, egy értesítőbe és egy riportkészítőbe.

**Megvalósítási eszközei** a felelősségek szétválasztása, a magas kohéziójú osztályok, a kapcsolódó műveletek egy helyre szervezése és az eltérő szolgáltatások delegálása. Egy osztály sok metódussal is követheti az elvet, ha azok ugyanahhoz a felelősséghez tartoznak.

**Feleletmondat.** Az SRP alapján azt vizsgálom, milyen egymástól független igények miatt kellene módosítanom az osztályt. Prog2, SOLID-áttekintés, 22. dia (helyi forrás) · [Robert C. Martin, az SRP értelmezése](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

### 5.2. O – Open/Closed Principle

**A nyitott–zárt elv szerint a szoftverelemek legyenek nyitottak a bővítésre és zártak a módosításra.** Úgy alakítsuk ki a változási pontokat, hogy egy új változat bevezetése a már működő kliens kódjának megőrzésével történhessen.

Ha az értesítési szolgáltatás minden küldésnél elágazással vizsgálja az értesítési csatornát, egy új csatorna miatt újabb ágat kell felvenni. Ha egy közös `Ertesito` interfészt hív, akkor az új csatorna új implementációként vezethető be. Az összeállító kód vagy konfiguráció kiválasztja a megfelelő megvalósítást.

**Megvalósítási eszközei** az interfészek, absztrakt osztályok, polimorfizmus, delegálás és a cserélhető viselkedésekhez használható stratégiaminta. A védett változási irányt a feladat alapján választjuk meg. Hibajavítás vagy új követelmény indokolhatja a meglévő kód módosítását is.

**Feleletmondat.** Az OCP megvalósításakor egy várható bővítést közös absztrakció mögé helyezek, így új megvalósítást tudok hozzáadni a kliens átírása nélkül.

### 5.3. L – Liskov Substitution Principle

**A Liskov-féle helyettesítési elv szerint az altípus objektumai az alaptípus objektumainak helyén használhatók úgy, hogy az alaptípus szerződésére támaszkodó program helyes működése megmaradjon.**

A helyettesíthetőség viselkedésbeli követelmény. A leszármazott működése eltérhet, miközben az alaptípus által vállalt tulajdonságokat megőrzi. A szerződés vizsgálatakor három fogalom fontos.

* **Előfeltétel** az, aminek a hívás előtt teljesülnie kell. Az altípus nem szigoríthatja az előfeltételt.
* **Utófeltétel** az, amit a művelet a sikeres végrehajtás után garantál. Az altípus nem gyengítheti az ígért eredményt.
* **Invariáns** az objektum megengedett állapotaira érvényes szabály. Az altípusnak ezt meg kell őriznie.

Például egy `Ertesito` szerződése minden érvényes regisztrált címzettre engedélyezheti a küldést. Egy olyan megvalósítás, amely ezek közül csak a prémium címzetteket fogadja el, erősebb előfeltételt támasztana. Így a kliens az eredeti szerződés szerint érvényes hívással is hibát kapna. Az e-mailes és az alkalmazáson belüli küldő közötti technikai eltérés önmagában megengedhető, ha a közös szerződést betartják.

**Megvalósítási eszközei** a helyes altípuskapcsolatok választása, az elő- és utófeltételek dokumentálása, az invariánsok megőrzése és ugyanazon szerződést ellenőrző tesztek futtatása minden megvalósításon. A közös metódusaláírás ellenőrzése mellett a működési elvárásokat is vizsgálni kell.

**Feleletmondat.** Az LSP alapján az altípus megőrzi mindazt, amire a kliens az alaptípus szerződése szerint számíthat. Prog2, helyettesíthetőség, 27. dia (helyi forrás) · [Liskov és Wing, viselkedési altípusosság](https://www.cs.cmu.edu/~wing/publications/LiskovWing94.pdf)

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

**Feleletmondat.** A DIP megőrzi az üzleti logika függetlenségét a cserélhető technikai megvalósítástól. Kapott kidolgozás, SOLID, 2. oldal (helyi forrás) · Prog2, SOLID-áttekintés, 2. dia (helyi forrás)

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

static int kliens(Teglalap t) {             // a téglalap szerződésére épít:
    t.setSzelesseg(5); t.setMagassag(4);    // a két oldal egymástól függetlenül állítható
    return t.terulet();                     // elvárt: 20
}
// kliens(new Teglalap()) → 20,  kliens(new Negyzet()) → 16
```

*Lefordítva és futtatva valóban 20 és 16 az eredmény.*

- A `Negyzet` **megsérti a téglalap utófeltételét**: a szélesség beállítása után a magasság sem változhatna.
- A kliens hibásan működik, pedig fordítási hiba nincs.
- **Megoldás:**
  - közös, megváltoztathatatlan `Alakzat` interfész `terulet()` művelettel, vagy
  - megváltoztathatatlan (`final` mezős, `record`) téglalap és négyzet. Ezeknél nincs „független oldalbeállítás” ígéret, amit meg lehetne szegni.

### 5.8. SOLID, tervezési minták és a Spring

A **tervezési minták** (GoF, 1994: 23 minta) a SOLID elvek bevált megvalósításai. Három csoportjuk:

- **létrehozási:** Factory Method, Builder, Singleton,
- **szerkezeti:** Adapter, Decorator, Composite, Proxy,
- **viselkedési:** Strategy, Observer, Template Method, Command.

| Elv | Gyakran ezt a mintát használjuk hozzá |
|---|---|
| OCP | **Strategy** (cserélhető algoritmus egy interfész mögött, mint az `Ertesito`), **Decorator** (viselkedés hozzáadása módosítás nélkül), Template Method |
| DIP | **Factory**, **Dependency Injection**, Service Locator |
| ISP | **Adapter** (egy szélesebb felületből szűk, klienshez illő interfész) |
| SRP | **Facade** és Command (a felelősségek szétszedése, egységes belépési pont) |

**A Spring** a DIP és a DI ipari megvalósítása (Prog5 00. tétel, lásd SPECALK-09):

- az **IoC-konténer** hozza létre és köti össze az objektumokat (beaneket),
- a `@Component`/`@Service` osztály a konstruktorában **interfészt** kér (`Ertesito`),
- a konkrét megvalósítást a konténer választja ki (`@Primary`, `@Qualifier`, profil).
- Az AOP-proxy (például a `@Transactional`) a Proxy és a Decorator minta alkalmazása.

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

    LejaratiEmlekezteto(Ertesito ertesito) {
        this.ertesito = java.util.Objects.requireNonNull(ertesito);
    }

    void emlekeztet(String cimzett) {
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
        +main(args)$ void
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

Az alábbi pontok segítenek, ha a régi PDF-et vagy az előadásokat ezzel a kidolgozással párhuzamosan olvasod.

|Korábbi megfogalmazás vagy hiány|A feleletben használandó pontosítás|
|-|-|
|Az osztály, objektum és interfész a kapott PDF-ben főként a kiírásban szerepel.|A 2. fejezet mindegyiket külön definiálja, az interfész szerződését és az absztrakt osztályhoz való viszonyát is tárgyalja.|
|A kompozíciónál a PDF szerint a tartalmazó objektum nem létezhet rész nélkül.|Az egészhez megengedett részek számát a multiplicitás írja elő. Nulla rész is megengedett lehet. A kompozíció a kizárólagos kompozíciós tulajdonlást és az életciklus-felelősséget fejezi ki.|
|Az interfész csak absztrakt metódusokat tartalmazhat.|Javában default, statikus és privát metódusok is használhatók. A default metódusnak lehet megvalósítása.|
|A DIP szerint általában tilos konkrét osztályból származtatni vagy metódust felülírni.|Az absztrakciótól függés a cserélhető részletek leválasztását segíti. A konkrét osztályból való öröklés és a felülírás megfelelő szerződés mellett használható nyelvi eszköz.|
|Az SRP egy metódust jelent osztályonként.|Egy összetartozó felelősség több metódust is igényelhet. A változási okokat vizsgáljuk.|
|Az LSP minden működést teljesen azonossá tesz.|Az altípus megőrzi az alaptípus által vállalt tulajdonságokat, miközben a konkrét megvalósítás és a további képességek eltérhetnek.|
|Kapott PDF: „Egyetlen változó se hivatkozzon konkrét osztályra, egyetlen osztály se származzon konkrét osztályból.”|Ezek Robert C. Martin heurisztikái, nem szigorú szabályok. A stabil, ritkán változó konkrét osztályokra (`String`, `LocalDate`) nyugodtan hivatkozhatunk. Az elv a **változékony** részletek leválasztásáról szól.|
|Kapott PDF: „Az objektum belseje sérthetetlen.”|A láthatóság fordítási idejű védelem. Reflexióval vagy egy kiadott, módosítható belső referencián (például egy visszaadott `List` mezőn) át az állapot mégis megsérülhet. Ezért kell védekező másolat vagy megváltoztathatatlan gyűjtemény (`List.copyOf`).|
|Kapott PDF: „A JavaScript fő paradigmája a procedurális programozás.”|A JavaScript többparadigmás: prototípus-alapú objektumorientált, funkcionális (első osztályú függvények) és procedurális is. Osztályszintaxisa ES2015 óta van.|
|Kapott PDF: „A JavaScriptnek nincs integer típusa, nem támogatja a generikusokat, kevesebb erőforrást használ.”|A `Number` 64 bites lebegőpontos, de ES2020 óta van `BigInt`. A generikusok hiánya a dinamikus típusosság következménye (a TypeScript ad generikusokat). Az erőforrásigény a futtatókörnyezettől és a programtól függ, nem a nyelvtől.|
|A polimorfizmus fajtái: override és overload.|A felülírás **altípusos** (futás idejű) polimorfizmus. A túlterhelés **ad hoc**, fordítási idejű polimorfizmus. A generikusok **paraméteres** polimorfizmust adnak. A vizsgán a dinamikus kötés a lényeg, lásd a 3.5 példáját.|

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
|Mit jelent az asszociáció végén a 0..\*?|A másik vég egy példányához nulla vagy több példány kapcsolódhat ezen a végen.|
|Hogyan különbözteted meg az aggregációt és a kompozíciót?|Tulajdonlás, megoszthatóság és életciklus alapján, példával.|
|Hol van az üres és a teli rombusz?|Az egész oldalán.|
|Mi a realizáció?|Egy szerződés megvalósítása, tipikusan interfész implementálása.|
|Hogyan ismered fel az SRP megsértését?|Az osztály több, egymástól független változási okot gyűjt össze.|
|Milyen eszközzel teljesíted az OCP-t?|A várható változási pont mögé közös interfészt és cserélhető implementációkat helyezek.|
|Mit sért az altípus szigorúbb előfeltétele?|Az LSP-t, mert a korábban érvényes klienshívás elutasíthatóvá válik.|
|Miért jó a kisebb, szerepkörhöz illő interfész?|A kliens függőségeit az általa használt műveletekre korlátozza.|
|Mi a DIP és a DI viszonya?|A DIP a függések tervezési elve, a DI az együttműködő objektum átadásának technikája.|
|Mi a különbség a `==` és az `equals` között?|Az `==` az identitást (ugyanaz az objektum), az `equals` az értékegyenlőséget vizsgálja. Az `equals` mellett a `hashCode`-ot is felül kell írni.|
|Melyik metódus fut: `Ertesites e = new HataridoEmlekezteto(); e.leiras()`?|A leszármazotté (dinamikus kötés). Egy túlterhelt `rogzit(e)` hívásnál viszont a deklarált típus dönt.|
|Miért sérti a négyzet a téglalap LSP-jét?|Megszegi a „két oldal függetlenül állítható” utófeltételt: 5 × 4 helyett 16 lesz a terület.|
|Mikor használsz öröklést, és mikor kompozíciót?|Öröklést valódi „egy fajtája” viszonynál, ha az LSP teljesül. Egyébként kompozíciót és delegálást.|
|Melyik tervezési minta valósítja meg az OCP-t az értesítő példában?|A Strategy: a cserélhető küldési mód egy közös interfész mögött van.|

## 10\. A források használata

A fő tananyag a fenti kidolgozás. Az alábbi helyeken találhatók hozzá az egyetemi magyarázatok és további példák. A diaszámok a prezentáció elejétől értendők.

|Forrás|Ide tartozó rész|
|-|-|
|Kapott SPECALK 6 kidolgozás (helyi forrás)|1. oldal OOP-alapelvek, 2. oldal SOLID, 3–4. oldal kapcsolatok. A 7. fejezetben jelzett pontosításokkal használható.|
|Prog2, egységbezárás (helyi forrás)|13–17. dia objektum, osztály, absztrakció és OOP, 21–26. dia interfész és egységbezárás, 32. dia állapotvédelem.|
|Prog2, osztály és példány (helyi forrás)|3–5. dia osztály és objektum, további diák a statikus tagokhoz.|
|Prog2, öröklés és polimorfizmus (helyi forrás)|14–27. dia öröklés és helyettesíthetőség, 33-tól metódusfelülírás.|
|Prog2, absztrakt osztály és interfész (helyi forrás)|2–3. dia SOLID és LSP, 10–11. dia absztrakt osztály, 16–23. dia interfész és összehasonlítás.|
|Prog2, UML-alapok (helyi forrás)|3–10. dia komponensek, kapcsolatok és osztálydiagram.|
|Prog3, öröklés (helyi forrás)|C#-os kiegészítő példák, különösen a 2–10. dián.|
|Prog3, interfészek (helyi forrás)|C#-os interfészpéldák, különösen a 10–18. dián.|
|Prog3, UML (helyi forrás)|3–10. dia a kapcsolatok áttekintéséhez.|
|Saját Prog5-kidolgozás, 00 Spring (helyi forrás)|IoC-konténer, konstruktor-injektálás, sztereotípia-annotációk, AOP-proxy – a DIP és a DI a gyakorlatban.|
|E. Gamma, R. Helm, R. Johnson, J. Vlissides: *Design Patterns* (1994)|A 23 GoF-minta, „kompozíció öröklés helyett”.|
|R. C. Martin: *Agile Software Development, Principles, Patterns, and Practices* (2002)|A SOLID elvek eredeti kifejtése, a téglalap–négyzet példa.|
|J. Bloch: *Effective Java*, 3. kiadás|`equals` és `hashCode` szerződése, „Favor composition over inheritance”, megváltoztathatatlan osztályok.|



