# SPECALK-2022-6 – Objektumorientált programozás (lényegkivonat)

> Ismertesse az objektumorientált programozás fogalmát, elveit, eszközeit:
> - Osztály, objektum, interfész
> - Osztályok, objektumok közötti kapcsolatok típusai
> - SOLID elvek és megvalósításuk eszközei

## 1. Az OOP fogalma, elvei és eszközei

**OOP:** programozási paradigma, amely a programot állapottal és viselkedéssel rendelkező, egymással (metódushívással) együttműködő **objektumokból** építi fel. Az adat és a rajta értelmezett műveletek egy egységben vannak. Nyelvek: Java, C#, C++, Python, Smalltalk.

| Elv | Lényeg | Nyelvi eszköz (Java) |
|---|---|---|
| **Absztrakció** | A feladat szempontjából lényeges jellemzők kiemelése, a részletek elhagyása. | osztály, interfész, `abstract` osztály |
| **Egységbezárás és adatrejtés** | Az összetartozó adat és művelet egy egységben; a belső állapot elrejtése, csak ellenőrzött műveleteken át változhat (invariáns megőrzése). | `private`, `protected`, `public`, csomagszint; konstruktor-ellenőrzés; getter/üzleti metódus |
| **Öröklés** | A leszármazott az ős tagjait átveszi, bővíti vagy specializálja („egy fajtája” viszony). | `extends`, `super`, felülírás; Javában osztályból egyszeres öröklés |
| **Polimorfizmus** | Közös típuson (ős, interfész) keresztül különböző objektumok használhatók; a futó metódust a tényleges típus dönti el (**dinamikus kötés**). | felülírás (`@Override`), interfész-megvalósítás; túlterhelés (fordítási idejű) |

```java
Ertesites e = new HataridoEmlekezteto();
e.leiras();   // a HataridoEmlekezteto felülírt metódusa fut (dinamikus kötés)
```

## 2. Osztály, objektum, interfész

- **Osztály:** típus, amely leírja a példányok szerkezetét (mezők) és viselkedését (metódusok); konstruktorral hozunk létre belőle példányt.
- **Objektum:** az osztály konkrét, futásidejű példánya. Három jellemzője: **identitás** (megkülönböztethető, akkor is, ha az adatai egyeznek), **állapot** (mezőértékek), **viselkedés** (műveletek). Létrehozás: `new Konyvpeldany("L-001")`; egy objektumra több referencia is mutathat.
- **Interfész:** a komponens használati felülete és szerződése (mit lehet hívni, milyen eredménnyel), a megvalósítás nélkül. Javában `interface`, megvalósítás `implements`-szel; egy osztály több interfészt is megvalósíthat; nem példányosítható (Java 8-tól `default` és statikus metódus is lehet benne).

| | Absztrakt osztály | Interfész |
|---|---|---|
| Szerep | Közös alap egy típuscsaládnak | Közösen vállalható képesség, szerződés |
| Állapot, konstruktor | Lehet | Nincs példányállapot, konstruktor |
| Hányból örökölhet egy osztály? | Egyből | Többet megvalósíthat |

```java
interface Ertesito { void kuld(String cimzett, String uzenet); }

final class EmailErtesito implements Ertesito {
    public void kuld(String cimzett, String uzenet) { /* e-mail küldése */ }
}
```

## 3. Osztályok, objektumok közötti kapcsolatok

| Kapcsolat | Lényeg | Példa | UML-jelölés |
|---|---|---|---|
| **Függőség** | Átmeneti használat (paraméter, lokális változó); a használt elem változása hathat a használóra. | `BizonylatNyomtato.nyomtat(Bizonylat b)` | szaggatott nyíl |
| **Asszociáció** | Tartós, strukturális kapcsolat a példányok között (mező, gyűjtemény); szerepnév, multiplicitás (`1`, `0..1`, `0..*`, `1..*`), navigálhatóság. | Olvasó 1 – 0..* Kölcsönzés | folytonos vonal |
| **Aggregáció** | Egész–rész viszony, a rész önállóan is létezhet, megosztható. | Olvasókör – olvasók | üres rombusz az egésznél |
| **Kompozíció** | Erős egész–rész viszony: a rész egyszerre egy egészhez tartozik, az egész felel az életciklusáért. | Bizonylat – bizonylattételek | teli rombusz az egésznél |
| **Általánosítás (öröklés)** | Általános és speciális típus viszonya. | Értesítés ← Határidő-emlékeztető | folytonos vonal, üres háromszög az ősnél |
| **Realizáció** | Osztály megvalósítja az interfész szerződését. | Ertesito ← EmailErtesito | szaggatott vonal, üres háromszög |

```mermaid
classDiagram
    Olvaso "1" -- "0..*" Kolcsonzes
    Olvasokor "0..*" o-- "0..*" Olvaso
    Bizonylat "1" *-- "0..*" Bizonylattetel
    BizonylatNyomtato ..> Bizonylat
    Ertesites <|-- HataridoEmlekezteto
    Ertesito <|.. EmailErtesito
```

Objektumszinten az asszociáció egy konkrét példánya a **link**; az objektumdiagram egy pillanat példányait és linkjeit mutatja.

## 4. SOLID elvek és megvalósításuk eszközei

| Elv | Jelentés | Eszköz, példa |
|---|---|---|
| **S** – Single Responsibility | Egy osztálynak egy felelőssége, egy fő változási oka legyen. | Felelősségek szétválasztása: kölcsönzési szolgáltatás, értesítő, riportkészítő külön osztály; delegálás. |
| **O** – Open/Closed | Nyitott a bővítésre, zárt a módosításra. | Interfész + polimorfizmus: új értesítési csatorna = új `Ertesito`-implementáció, a kliens változatlan (Strategy minta). |
| **L** – Liskov Substitution | Az altípus az őse helyén használható a program helyességének sérülése nélkül (előfeltételt nem szigoríthat, utófeltételt nem gyengíthet, invariánst megőriz). | Helyes öröklési hierarchia; ellenpélda: módosítható `Negyzet extends Teglalap`. |
| **I** – Interface Segregation | A kliens csak az általa használt műveletektől függjön. | Kis, szerepkörönkénti interfészek: `Nyomtathato`, `Szkennelheto` a nagy `Dokumentumkezelo` helyett. |
| **D** – Dependency Inversion | Magas és alacsony szintű modul is absztrakciótól függjön, ne konkrét megvalósítástól. | Interfész + **függőséginjektálás** (konstruktoron kapott `Ertesito`); Springben az IoC-konténer köti be. |

```java
final class LejaratiEmlekezteto {
    private final Ertesito ertesito;                      // interfésztől függ (DIP)
    LejaratiEmlekezteto(Ertesito ertesito) { this.ertesito = ertesito; }   // DI
    void emlekeztet(String cimzett) { ertesito.kuld(cimzett, "Holnap lejár a kölcsönzésed."); }
}
// new LejaratiEmlekezteto(new EmailErtesito()).emlekeztet("olvaso-42");
```

Egy példában az összes elv: a szolgáltatás csak emlékeztet (SRP), új csatorna új implementációval jön (OCP), minden küldő betartja az `Ertesito` szerződését (LSP), a szolgáltatás csak a küldési műveletet ismeri (ISP), és interfészt kap kívülről (DIP).

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SPECALK-2022-6 – Objektumorientált programozás](../../SPECALK/SPECALK-06/SPECALK-2022-6_Objektumorientalt_programozas.md)

- Paradigmák összevetése (procedurális, OO, funkcionális), az OOP története, osztály- és prototípus-alapú nyelvek (JavaScript).
- Osztályelemek részletesen, példány- és statikus tagok; identitás és egyenlőség (`==`, `equals`, `hashCode`, `record`) futtatott példával; szerződés és szignatúra.
- Interfész-részletek (default, statikus, privát metódus, mezők), absztrakt osztály és interfész összevetése.
- Invariáns és állapotátmenet kóddal; láthatósági szabályok; `final`, konstruktorok nem öröklődnek.
- Felülírás vs. túlterhelés, statikus és dinamikus kötés futtatott példán; paraméteres polimorfizmus.
- Kompozíció öröklés helyett (GoF), törékeny ősosztály, többszörös öröklés és gyémántprobléma.
- Kapcsolatok mélyebben: típus- és példányszint, aritás, az aggregáció szabályai, a kompozíció értelmezései, `«interface»` és példányjelölés UML-ben.
- Kohézió és csatoltság; minden SOLID elvhez feleletmondat; Liskov formális definíciója; a téglalap–négyzet LSP-sértés futtatott kóddal és megoldása.
- SOLID és GoF tervezési minták (Strategy, Decorator, Adapter, Facade), Spring IoC (`@Primary`, `@Qualifier`).
- Teljes futtatható példa osztálydiagrammal; az örökölt anyagok pontosításai (JS-állítások, DIP-heurisztikák, realizáció); ismétlési vázlat, ellenőrző kérdések.
