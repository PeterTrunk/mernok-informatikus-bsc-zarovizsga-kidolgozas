# SPECALK-2022-3 – Verziókezelés, Git Flow, tesztelés és a forráskód életciklusa

## A hivatalos tétel kérdései

1. Milyen verziókezelő rendszerek léteznek? Nevezz meg programokat, és hasonlítsd össze a központi és az elosztott működést!
2. Mutasd be gyakorlati példán a **branch, tag, commit, merge, rebase, fetch** fogalmát és a **Git Flow** folyamatát!
3. Hogyan tesztelhető a program, és hogyan kezeljük a forráskód életciklusát?

## 1\. Mire való a verziókezelés?

A **verziókezelő** a fájlok egymást követő állapotait és a változások történetét tartja nyilván. Kideríthető, ki, mikor, milyen módosítást rögzített, összehasonlítható két állapot, visszakereshető egy hibát bevezető változtatás. Több fejlesztő párhuzamos munkáját is segíti.

A **repository** (tároló) a verziózott tartalmat és annak történetét őrzi. A **munkapéldány** az a fájlkészlet, amelyet éppen szerkesztünk. A kettő különbsége magyarázza, hogyan lehet egy fejlesztő gépén az összes aktuális forrásfájl úgy, hogy a teljes előzmény csak a szerveren áll rendelkezésre.

|Szempont|Helyi|Központosított (CVCS)|Elosztott (DVCS)|
|-|-|-|-|
|Példa|RCS|CVS, Subversion (SVN)|Git, Mercurial|
|Hol van a történet?|A helyi gépen|A központi szerveren|Teljes klónozáskor minden klónban|
|Hol rögzül az új verzió?|Helyben|A szerver tárolójában|Először a saját tárolóban|
|Mi történik hálózat nélkül?|A helyi munka folytatható|Szerkeszthetünk, a közös tárolóba nem tudunk commitolni|Helyben commitolhatunk, ágazhatunk és vizsgálhatjuk az előzményeket|

**SVN-példa.** A fejlesztő munkapéldányt kér le (`checkout`), módosít, frissít (`update`), szükség esetén feloldja az ütközést, majd a szerverre rögzít (`commit`). Előnye az egy helyen kezelhető közös állapot és jogosultság. Hátránya a szerverfüggőség.

**Git-példa.** A fejlesztő klónozza a tárolót (`clone`), útközben három helyi commitot készít, majd hálózatra kapcsolódva közzéteszi őket (`push`). A többiek változásait külön le tudja kérni (`fetch`). A helyi önállóság ára, hogy a szétvált történeteket időnként össze kell hangolni.

**Miért elosztott a Git, ha mindenki ugyanarra a GitHub-tárolóra dolgozik?** A közös szervert a csapat jelöli ki egyeztetési pontnak. A helyi klón továbbra is önálló tároló. A Git a verziókezelő program, a GitHub és a GitLab többek között tárolókat, kódellenőrzést és automatizálást kínáló platformok.

## 2\. A hat Git-fogalom egy fejlesztésen keresztül

Egy nyelvtanuló alkalmazásban a napi cél 1 és 100 közötti egész szám lehet. A feladat a beállítás és az ellenőrzés megvalósítása. A példában létezik egy naprakész helyi `develop` ág, a közös tároló neve `origin`.

### Branch – külön fejlesztési ág

Az **ág** egy névvel ellátott, mozgó hivatkozás egy commitra. Az új ág kezdetben ugyanarra a commitra mutat, mint a kiinduló ág. Új commit készítésekor az aktuális ág mutatója előrelép. A **HEAD** normál esetben az aktuális ágra hivatkozik.

```bash
git switch develop
git switch -c feature/napi-cel
```

A második parancs létrehozza az ágat és át is vált rá. A napi cél félkész megoldása így külön fejleszthető. A `develop` mutatója közben helyben marad.

### Commit – mit mentünk el pontosan?

A **commit** a projekt egy rögzített állapotát képviseli. Tartalmazza a fájlfára való hivatkozást, a szülőcommitok azonosítóit, a szerző és a rögzítő adatait, időadatokat és üzenetet. Tartalmából számított azonosítója van. A kezdő commitnak nincs szülője, a szokásos commitnak egy, egy kétágú egyesítő commitnak kettő van.

```text
munkakönyvtár  ── git add ──►  index  ── git commit ──►  helyi történet
                                                            │
                                                         git push
                                                            ▼
                                                       közös tároló
```

Az **index** (staging area) a következő commit előkészített tartalma. Tegyük fel, hogy megírtuk a szabályt és a tesztjét.

```bash
git status
git add DailyGoal.java DailyGoalTest.java
git diff --staged
git commit -m "A napi cél csak 1 és 100 között menthető"
```

A `git diff --staged` megmutatja, mi kerülne be az előző állapothoz képest. Ha az előkészítés után újra szerkesztem a fájlt, a sima commit az előkészített változatot rögzíti. A későbbi szerkesztés a munkakönyvtárban marad. Külön `add` parancs nem mindig kell, a `git commit -am "Javítás"` a már követett fájlok módosítását és törlését is előkészíti. Új, követetlen fájlt így nem vesz fel.

### Fetch – mi változott a többieknél?

```bash
git fetch origin
git log --oneline HEAD..origin/develop
```

A **fetch** letölti a hiányzó Git-objektumokat, és a szokásos beállítások mellett frissíti a távoli ágakat helyben követő hivatkozásokat. Az `origin/develop` a közös ág utoljára lekért állapotát jelzi. A helyi `develop`, az aktuális feature ág, az index és a szerkesztett fájlok ettől még nem változnak. A második parancs azokat a commitokat listázza, amelyek az `origin/develop` felől elérhetők, a jelenlegi commitból viszont nem.

A **pull** lekérés után megkísérli az integrálást is, a választott beállítástól függően például merge vagy rebase útján. A **push** a másik irányban kezdeményezi a távoli hivatkozások frissítését.

### Merge és rebase – ugyanaz a kiindulás, két lehetséges megoldás

A közös kiindulópont B. A csapattárs időközben elkészítette C-t, mi a saját águnkon D-t és E-t. Az alábbi megoldások **alternatívák**. Mindkét esetben a feature ágon állunk.

```text
A──B──C       origin/develop
    ╲
     D──E     feature/napi-cel
```

**Merge – a történetek egyesítése.** A `git merge origin/develop` az aktuális feature ágba hozza be a közös fejlesztés változásait. Git a közös őst (B) és a két végpontot (C, E) használja az összeolvasztáshoz. A két történet szétvált, ezért sikeres egyesítéskor M két szülője E és C lesz.

```text
A──B──C─────╮   origin/develop továbbra is C
    ╲       │
     D──E───M   feature/napi-cel
```

**Mikor nincs szükség egyesítő commitra?** Ha az aktuális ág B-n áll, a másik pedig közvetlenül B-ből jutott C-be, az aktuális mutató egyszerűen előreléptethető C-re. Ez a **fast-forward**. A `--no-ff` kapcsoló ilyen előreléptetés helyett is külön egyesítő commitot kér.

**Rebase – a saját változtatások új alapra helyezése.** Az eredeti helyzetből a `git rebase origin/develop` a D és E által bevezetett változtatásokat sorban újrajátssza C után. A feature ág végül E′-re mutat.

```text
A──B──C──D′──E′   feature/napi-cel
      ↑
 origin/develop
```

D′ szülője már C, ezért más az azonosítója. E′ is új szülőt kap. Az eredmény ezen az ágon könnyen olvasható, lineáris történet. A rebase nem teszi automatikusan lineárissá a teljes projektet. **Saját, még meg nem osztott munkánál** kényelmes. Ha más már D-re épített, az átírás után eltérő előzményekből fogtok dolgozni. Közösen használt ágon ezért egyeztetés nélkül kerüld a történet átírását.

**Konfliktus.** Ha mindketten más felső határt írtunk ugyanabba a sorba, a Git nem tudja eldönteni, melyik a helyes. A követelmény alapján kijavítjuk a fájlt, eltávolítjuk a konfliktusjelöléseket, majd `git add DailyGoal.java` után az eredeti művelettől függően `git merge --continue` vagy `git rebase --continue` következik. Végül újrafuttatjuk a teszteket. Hibás üzleti logika szöveges konfliktus nélkül is kialakulhat.

### Tag – hogyan találjuk meg később a kiadást?

A **tag** egy kiválasztott állapot tartós megjelölése. Az ággal ellentétben új commit hatására nem lép tovább. A könnyű címke egyszerű hivatkozás, az annotált címkéhez külön üzenet, készítő és időpont is tartozik.

```bash
git tag -a v1.2.0 -m "Napi cél beállítása"
git show v1.2.0
git push origin v1.2.0
```

Ezeket a lépéseket majd a kiadott állapoton, a `main` ágon végezzük. A címke alapján később pontosan azonosítható a hibás verzió forrása. A címke létrehozása önmagában nem telepíti az alkalmazást.

## 3\. Git Flow – hogyan jut el a funkció a kiadásig?

A **Git Flow** egy elágazási és kiadási munkamódszer. Megadja, melyik feladathoz honnan hozzunk létre ágat, és hová vezessük vissza az eredményt. Különösen akkor hasznos, ha verziózott kiadásokat készítünk, miközben a következő verzión is dolgozunk. Az eredeti modell a kiadási főágat `master` néven jelöli, itt `main` a neve.

|Ág|Honnan indul?|Mire való, hová kerül?|
|-|-|-|
|**main**|Tartós főág|A kiadott állapotokat tartalmazza, itt jelöljük a verziókat címkékkel.|
|**develop**|Tartós fejlesztési ág|A következő kiadásra szánt elkészült funkciókat gyűjti.|
|**feature/**|develop|Egy funkció elkészülte után visszakerül a develop ágba.|
|**release/**|develop|A kiadás véglegesítése után a main és a develop is megkapja a változásokat.|
|**hotfix/**|main, az érintett éles verzió|Sürgős javítás a mainre, majd a fejlesztési vonalra is.|

### A napi cél kiadása és javítása

1. **Fejlesztés.** A `develop` ágból indul a `feature/napi-cel`. A fejlesztő commitolja a kódot és a teszteket, majd a `git push -u origin feature/napi-cel` paranccsal megosztja az ágat.
2. **Beolvasztás.** A fejlesztő pull requestet (más platformon merge requestet) nyit a `develop` felé. Ez ellenőrzésre és egyesítésre vonatkozó kérés. A csapat átnézi a kódot, az automatizált tesztek lefutnak. Jóváhagyás után a funkció bekerül a `develop` ágba.
3. **Kiadás előkészítése.** A `develop` aktuális állapotából létrejön a `release/1.2.0`. Itt már a verziószám, a dokumentáció és a teszteléskor talált hibák javítása a feladat. Közben a `develop` ágon indulhat a következő funkció.
4. **Kiadás.** A release ágat beolvasztjuk a `main` ágba, ott létrehozzuk a `v1.2.0` címkét. A release ágat a `develop` ágba is visszavezetjük, különben az utolsó javítások kimaradhatnának a következő verzióból.
5. **Sürgős javítás.** Kiderül, hogy a böngésző ugyan tiltja a 0-t, de közvetlen API-hívással még elmenthető. A kiadott `main` állapotából indul a `hotfix/1.2.1`. A szerveroldali javítás és a hibát reprodukáló teszt után a változás a `main` ágra kerül, címkéje `v1.2.1`. Visszavezetjük a `develop` ágra is. Az eredeti modellben, ha éppen nyitott release ág van, a javítás a develop helyett arra kerül, és a kiadás lezárásával jut vissza a developra.

**Miért a mainből indul a hotfix?** A fejlesztési ágon már lehetnek kiadásra még alkalmatlan változások. A felhasználóknak az éles verzió javítását akarjuk gyorsan kiadni. A release és a hotfix közti legfontosabb különbség tehát a kiinduló állapot és a cél.

**Az egyesítés iránya parancsokkal.** Az alábbi példa a 2. lépés helyi megfelelője. A fogadó ágra váltunk, és az átveendő ágat nevezzük meg.

```bash
git switch develop
git merge --no-ff feature/napi-cel -m "Napi cél beolvasztása"
```

## 4\. A tesztelés lehetőségei

A **tesztelés** célja hibák feltárása és annak ellenőrzése, hogy a rendszer megfelel-e az elvárásoknak. A sikeres futás a vizsgált esetekről ad bizonyítékot. Más bemeneteknél vagy más környezetben továbbra is lehet hiba.

* **Statikus ellenőrzéskor** a vizsgált program futtatása nélkül keresünk hibákat. Ilyen a kód átolvasása (code review), a lintelés és a statikus kódelemzés.
* **Dinamikus teszteléskor** futtatjuk a programot vagy egy részét, majd összevetjük a tényleges és az elvárt eredményt. Történhet kézzel vagy automatizálva.

|Tesztszint|Mi a vizsgálat tárgya?|Példa|
|-|-|-|
|Egységteszt (unit)|Egy kis egység viselkedése elkülönítve|Az ellenőrző függvény elfogadja az 1-et és elutasítja a 0-t.|
|Integrációs teszt|Több komponens együttműködése|A szolgáltatás elmenti a 20-at, majd az adatbázisból ugyanazt olvassuk vissza.|
|Rendszerteszt|A teljes összeépített alkalmazás|A felhasználó böngészőben beállítja a célt, újra belép, és a helyes értéket látja.|
|Átvételi teszt|Az üzleti igény teljesülése|A megrendelő elfogadási feltétele alapján a diák maga módosíthatja a célját, és hibás értéknél érthető visszajelzést kap.|

A **funkcionális teszt** a szolgáltatás viselkedését, a **nem funkcionális teszt** például a válaszidőt vagy terhelhetőséget vizsgálja. A **regressziós tesztelés** célja, hogy változtatás után észrevegyük a korábban működő funkciók elromlását. Ez több tesztszinten is végezhető.

### Hogyan lesz a követelményből teszteset?

A **tesztterv** rögzíti a célokat, a vizsgált területet, a módszereket, a környezetet és a felelősöket. A **teszteset** megadja az előfeltételt, a bemenetet, a végrehajtandó lépéseket és az elvárt eredményt. Az összetartozó esetek tesztkészletet (test suite) alkotnak. A tesztjelentésben a tényleges eredményt és az eltéréseket is rögzítjük.

**Határérték-vizsgálat.** Minden eset előtt 20 a mentett cél. Közvetlenül a szervernek küldjük az új értéket, majd visszaolvassuk a beállítást.

|Bemenet|Várt válasz és állapot|
|-|-|
|0|Elutasítás, a mentett érték 20 marad.|
|1|Siker, az új érték 1.|
|100|Siker, az új érték 100.|
|101|Elutasítás, a mentett érték 20 marad.|

A határon és közvetlenül mellette könnyű észrevenni például a `<` és a `<=` felcserélését. A felület ellenőrzését megkerülő teszt azt is feltárja, ha a szerver vakon elfogadja a bemenetet.

**Automatizált egységteszt JUnit 5-ben** egy feltételezett `DailyGoal.isValid(int)` metódushoz, statikusan importált ellenőrző függvényekkel.

```java
@Test
void napiCelHatarai() {
    assertFalse(DailyGoal.isValid(0));
    assertTrue(DailyGoal.isValid(1));
    assertTrue(DailyGoal.isValid(100));
    assertFalse(DailyGoal.isValid(101));
}
```

Az **assert** egy elvárt feltételt ellenőriz. Ez a teszt sikeres lehet akkor is, ha az API elfelejti meghívni a függvényt. Ezért kell a szerver végpontját külön is tesztelni, hibás kérés után pedig az adatbázis állapotát ellenőrizni.

## 5\. A forráskód életciklusa és automatizálása

A **forráskód életciklusa** a változtatási igénytől a fejlesztésen és ellenőrzésen át a kiadásig, üzemeltetésig és karbantartásig tart. A hibajelzésekből új feladatok születnek. A verziókezelő megőrzi az állapotokat, a buildeszköz előállítja a futtatható csomagot, az automatizált folyamat pedig meghatározza, mikor milyen ellenőrzést és telepítést végzünk.

### Maven – hogyan készül a forrásból ellenőrzött csomag?

A **build** a forrásból és a szükséges függőségekből előállítja a kiadható terméket (például JAR-fájlt). A Maven projektleírója a `pom.xml`, ebben adjuk meg többek között a függőségeket, a verziót és a bővítmények beállításait.

A Maven három beépített **életciklusa** a `clean` (korábbi buildtermékek takarítása), a `default` (összeállítás és közzététel) és a `site` (projektwebhely, dokumentáció). Az életciklus rendezett **fázisokból** áll. A konkrét munkát a fázisokhoz rendelt bővítménycélok (plugin goals) végzik.

|A default fontosabb fázisai sorrendben|Feladat|
|-|-|
|validate|A projekt alapadatainak ellenőrzése.|
|compile|Az alkalmazás forrásának lefordítása.|
|test-compile, test|A tesztkód fordítása, majd tipikusan az egységtesztek futtatása.|
|package|Csomag, például JAR vagy WAR előállítása.|
|integration-test, verify|A beállított integrációs tesztek futtatása és az előírt ellenőrzések kiértékelése.|
|install|A csomag elhelyezése a helyi Maven-tárolóban más projektek számára.|
|deploy|A csomag közzététele egy távoli Maven-tárolóban.|

A `mvn clean verify` először takarít, majd a default életciklust a verify fázisig végrehajtja. Így a package is sorra kerül, az install és a deploy már nem. Az integrációs tesztekhez megfelelő beállítás szükséges, például a Maven Failsafe bővítménnyel. A Maven `deploy` után a csomag mások számára elérhető lehet, az éles szerveren ettől még a régi alkalmazás futhat.

### CI/CD – mikor történjen mindez?

* **Continuous Integration (CI), folyamatos integráció.** A fejlesztők gyakran egyesítik a változásaikat. A közös állapotot automatizált fordítás és tesztek ellenőrzik. Így hamar kiderül, ha két külön működő módosítás együtt hibázik.
* **Continuous Delivery, folyamatos szállítás.** A sikeresen ellenőrzött változat kiadásra kész. Az élesítésről ember dönthet, a telepítés lépései automatizáltak.
* **Continuous Deployment, folyamatos élesítés.** A feltételeket teljesítő változat külön kézi jóváhagyás nélkül automatikusan élesbe kerül.

**Példa egy folyamatra (pipeline).** Pull request nyitásakor a GitHub Actions tiszta környezetben letölti a kódot, statikus elemzést és `mvn clean verify` parancsot futtat. Ha a 0-s teszt elbukik, a csapat szabályai szerint a beolvasztás megáll. A fejlesztő javít, új commitot küld, az ellenőrzés újraindul.

Kiadáskor a címkézett forrásból előállított, verziózott csomagot tesztkörnyezetbe telepítjük, majd röviden ellenőrizzük a fő funkciókat (smoke test). Jóváhagyás után ugyanazt a csomagot telepítjük élesbe. Ez **continuous delivery**. Figyeljük a hibákat és a válaszidőt. Hiba esetén, ha az adatbázis változásai is megengedik, visszaállhatunk az előző működő csomagra (rollback), majd javító kiadást készíthetünk.

## 6\. Szóbeli feleletvázlat és önellenőrzés

1. **Verziókezelés.** Hol van a történet, és hová kerül a commit SVN-ben és Gitben?
2. **Git.** Rajzold fel a munkakönyvtár, az index és a tároló kapcsolatát. Mutasd meg, melyik mutató változik commit és fetch hatására.
3. **Integráció.** Rajzolj két szétvált ágat. Merge esetén nevezd meg a két szülőt, rebase esetén mutasd meg, mely commitok kapnak új azonosítót.
4. **Git Flow.** Mondd végig a napi cél útját a feature ágtól a kiadási címkéig, majd indíts hibajavítást. Indokold meg a visszavezetést is.
5. **Tesztelés és életciklus.** Magyarázd el, miért maradhat hibás az API jó egységteszt mellett. Vezesd végig a javítást a buildtől az élesítésig.

|Gyakori visszakérdezés|Rövid válasz|
|-|-|
|A fetch után miért a régi kódot látom?|A távoli ágat követő hivatkozás frissült, a változásokat még nem integráltam.|
|Minden merge új commitot készít?|Fast-forward esetén elég az ágmutatót előreléptetni.|
|Miért kell tag, ha van main?|A main a következő kiadáskor továbblép, a címke megőrzi a korábbi verzió helyét.|
|Miért kell a hotfix a fejlesztési ágba is?|Különben a következő kiadás újra tartalmazhatja ugyanazt a hibát.|
|Mi a különbség a Git Flow és a CI/CD között?|Az első az ágak és kiadások rendjét írja le, a második az integráció, ellenőrzés és szállítás gyakorlatát.|
|Mit bizonyít egy sikeres build?|A beállított lépések sikerültek. A kimaradt tesztekről és az összes lehetséges bemenetről nem ad garanciát.|

## Források és további olvasás

* [Hivatalos tételsor, SPECALK-2022-3](../../README.md#specalk) és kapott kidolgozás, 1–6. oldal (helyi forrás).
* Pro Git – [verziókezelési modellek](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control), [távoli tárolók](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes), [ágak egyesítése](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging), [rebase](https://git-scm.com/book/en/v2/Git-Branching-Rebasing). A commit pontos működéséhez lásd a [Git kézikönyvét](https://git-scm.com/docs/git-commit).
* Vincent Driessen – [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/). Az eredeti Git Flow ábra és a kiadási szabályok.
* Apache Maven – [Introduction to the Build Lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html). A fázisok sorrendje és a bővítmények szerepe.
* Red Hat – [What is CI/CD?](https://www.redhat.com/en/topics/devops/what-is-ci-cd). A kétféle CD összehasonlítása.

