# SPECALK-2022-4 – Réteges alkalmazásfejlesztés

**Hivatalos követelmény**

> Ismertesse a réteges alkalmazás fejlesztés lényegét, sorolja fel annak előnyét, milyen rétegeket tud megkülönböztetni, melyiknek mi a feladata?  
> Prezentálja egy példa alkalmazás felépítését.

## 1. Mit jelent a réteges felépítés?

**A réteg az alkalmazás azonos jellegű felelősségeket ellátó részeinek logikai csoportja.** Réteges tervezéskor megkülönböztetjük például a felhasználóval való kapcsolattartást, az üzleti döntéseket és az adatok tárolását. Megadjuk, melyik réteg milyen műveleteket kínál, és melyik másik réteg veheti igénybe azokat. Így a könyvek mentését végző felület ismerheti a mentési műveletet anélkül, hogy ismerné az adatok tárolási formáját.

Egy réteg **interfésze** a kívülről igénybe vehető műveleteket és az azokhoz tartozó szerződést jelenti. Például mit kell megadni egy könyv kereséséhez, és milyen eredményt kap a hívó, ha az azonosítóhoz nem tartozik könyv? A **megvalósítás** dönti el, hogyan állítja elő ezt az eredményt. A szerződés önálló Java-interfésszel is kifejezhető. A réteghatár értelmét az elkülönített felelősség és a hívási szabály adja.

**Logikai réteg és telepítési szint.** A logikai réteg (*layer*) azt mondja meg, melyik kódrész miért felel. A telepítési szint (*tier*) azt, melyik futtatási egységben vagy gépen működik az alkalmazás adott része. Egyetlen asztali programban is lehet felületi, üzleti és adatelérési réteg. Webalkalmazásnál a böngésző, az alkalmazásszerver és az adatbázis-szerver három telepítési szintet alkothat, miközben az alkalmazásszerveren több logikai réteg fut együtt. A rétegek közötti hívás ilyenkor lehet egyszerű metódushívás.

## 2. A három alapvető réteg és feladataik

| Réteg | Milyen kérdésért felel? | Tipikus feladat és példa |
|---|---|---|
| **Megjelenítési vagy prezentációs réteg** | Hogyan ad meg adatot a felhasználó, és hogyan kap választ? | Űrlap, lista, felületi esemény vagy HTTP-kérés fogadása, formai ellenőrzés, eredmény vagy hiba megjelenítése. A könyvűrlap jelzi, ha hiányzik a cím. |
| **Üzleti logikai réteg** | Mit jelent az adott művelet, ki végezheti el, és milyen feltételekkel? | Összehangolja a felhasználási eset lépéseit és érvényesíti a szabályokat. Például a könyv módosításához kezelői jogosultság kell. |
| **Adatelérési réteg** | Hogyan kapjuk vissza vagy mentjük el az adatot? | Keresés azonosító alapján, listázás, mentés és törlés. Egy repository az adatok elérését egységes műveletek mögé rejti. Tartós tároláskor itt kaphat helyet az SQL vagy az objektum–relációs leképezés. |

Az **adatbázis** a tartós tárolást végző rendszer. Az **adatelérési réteg** az alkalmazás kódja, amely a tárolóval kapcsolatot tart. Ha egy ábrán a repository után külön adatbázishengert rajzolsz, mondd el ezt a különbséget. Memóriában tárolt adatokhoz is lehet repositoryt írni.

Nagyobb alkalmazásban az üzleti réteg tovább bontható. Az **alkalmazási szolgáltatás** vezényli le a felhasználási esetet, például betölti a példányt, kezdeményezi a kölcsönzést és elmenti az eredményt. A **domainmodell** hordozhatja magát az üzleti döntést, például hogy egy már kikölcsönzött példány újabb kölcsönzése elutasítandó. A háromrétegű alapmodellben ez a két szerep együtt is tárgyalható.

**Mit jelent a réteghatár a gyakorlatban?** Szigorú rétegezésnél a felső réteg a közvetlenül alatta lévő szolgáltatásait hívja. A felület a szolgáltatástól kér mentést, a szolgáltatás a repositorytól. Az eredmény vagy a hiba visszajut a hívóhoz. A felület így a mentéshez rendelt közös ellenőrzéseken keresztül jut el az adathoz. A megengedett hívási irányokat a csomagszerkezet, a láthatóság, a modulhatárok és a tesztek segíthetnek betartani.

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

## 6. Feleletvázlat és önellenőrzés

**A felelet sorrendje:** definiáld a logikai réteget, nevezd meg a három alapréteg felelősségét, majd két előnyt indokolj is meg. Ezután rajzold fel a könyvmentés útját. A rajzon mutass rá a hibás bemenet, a jogosulatlan művelet és a sikeres tárolás helyére. Zárásként magyarázd el, mi változna adatbázis bevezetésekor.

| Ellenőrző kérdés | Rövid válasz |
|---|---|
| Ha a három réteg egyetlen folyamatban fut, mitől réteges az alkalmazás? | A felelősségek elkülönítésétől és a közöttük meghatározott hívási szabályoktól. |
| Miért problémás, ha a nézet közvetlenül a repository mentését hívja? | Megkerülheti a szolgáltatáshoz kötött jogosultságvizsgálatot és üzleti szabályokat. |
| Mi történik, ha új megjelenítési mód készül? | Az új felület saját bemenetkezelést és megjelenítést kap, de újrahasználhatja a meglévő szolgáltatást. |
| Hova kerülne az a szabály, hogy egy kikölcsönzött példányt nem lehet törölni? | Az üzleti rétegbe. A szolgáltatás vagy az általa használt domainmodell dönt, a repository az engedélyezett törlést hajtja végre. |
| Mi bizonyítja a példában, hogy az adatelérés külön feladat? | A szolgáltatás a BookRepository műveleteit ismeri. A tároláshoz használt gyűjteményt és az azonosító kiosztását a konkrét repository kezeli. |

## Források

- A tétel szövege és az eredeti áttekintés. A kapott PDF 1–3. oldala az előnyöket és a rétegeket, 3–5. oldala az MVC-t és az architektúraábrákat tárgyalja. [Hivatalos tételsor](../../README.md#specalk) · Kapott SPECALK 4 (helyi forrás)
- A mentési útvonal a saját Prog5 gyakorlatban. A nézetben a save metódust, a szolgáltatásban a jogosultsági feltételt és a repository kiválasztását keresd. BookFormView (helyi forrás) · BookServiceImpl (helyi forrás)
- Az adattárolás szerződése és megvalósításai. BookRepository (helyi forrás) · InMemoryBookRepository (helyi forrás) · DbBookRepository (helyi forrás)
