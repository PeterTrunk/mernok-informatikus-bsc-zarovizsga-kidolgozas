# SPECALK-2022-3 – Verziókezelés, Git Flow, tesztelés és a forráskód életciklusa

> Ismertesse a verziókezelők fajtáit, nevezzen meg verziókezelő programokat!
> - Fejtse ki a különbséget az elosztott és a központi verziókezelés között.
> - Gyakorlati példákkal mutassa be az alábbi fogalmak lényegét: branch, tag, commit, merge, rebase, fetch. Mutassa be a Git Flow folyamatát.
> - Mutassa be a tesztelés lehetőségeit és life-cycle folyamatok kezelését a forrás-kódra vonatkozóan.

**A felelet váza:**

1. a verziókezelés célja, fajtái (helyi, központi, elosztott), programok, munkafolyamatok;
2. a Git modellje: munkakönyvtár, index, tároló; commit, tree és blob;
3. a hat fogalom egy fejlesztésen át: branch, commit, fetch, merge és rebase, tag; konfliktus; további parancsok;
4. Git Flow ágtípusai egy ábrán, a kiadás és a hotfix útja, alternatívák;
5. tesztelés: szintek, fekete és fehér doboz, tesztesettervezés, TDD, tesztpiramis, JUnit;
6. a forráskód életciklusa: Maven (POM, függőségek, életciklus), CI/CD.

## Rövid szóbeli indítás

A verziókezelő megőrzi a projekt változásait, és segít összehangolni a fejlesztők munkáját. Az RCS helyi, az SVN központi, a Git elosztott rendszer. SVN-ben a közös szerverre rögzítek, Gitben hálózat nélkül is tudok helyi commitot készíteni.
Ha új funkciót készítek, külön ágat (**branch**) nyitok, és az előkészített állapotokat **commitokban** rögzítem. A többiek munkáját a **fetch** tölti le. A **merge** egyesíti a történeteket, a **rebase** a saját változtatásaimat új alapra helyezi. A kiadási állapotot címkével (**tag**) jelölöm.
A Git Flow-ban a funkció a fejlesztési ágról kiadási ágon át jut a főágra. A tesztek azt ellenőrzik, hogy működik-e a változás önmagában és a rendszer többi részével együtt. A Maven lefordítja, teszteli és csomagolja a projektet. A CI minden integrációnál visszajelzést ad, a kiadási folyamat pedig az ellenőrzött csomagot viszi tovább a telepítésig.

## 1\. Mire való a verziókezelés?

A **verziókezelő** a fájlok egymást követő állapotait és a változások történetét tartja nyilván. Kideríthető, ki, mikor, milyen módosítást rögzített, összehasonlítható két állapot, visszakereshető egy hibát bevezető változtatás. Több fejlesztő párhuzamos munkáját is segíti.

A **repository** (tároló) a verziózott tartalmat és a történetét őrzi. A **munkapéldány** az a fájlkészlet, amelyet éppen szerkesztünk. Egy SVN-munkapéldány mellett a teljes előzmény rendszerint a központi szerveren van. Egy teljes Git-klónban helyben is elérhető a letöltött ágak története, így hálózat nélkül is összehasonlíthatunk két korábbi verziót.

|Szempont|Helyi|Központosított (CVCS)|Elosztott (DVCS)|
|-|-|-|-|
|Példa|RCS|CVS, Subversion (SVN)|Git, Mercurial|
|Hol van a történet?|A helyi gépen|A központi szerveren|Teljes klónozáskor minden klónban|
|Hol rögzül az új verzió?|Helyben|A szerver tárolójában|Először a saját tárolóban|
|Mi történik hálózat nélkül?|A helyi munka folytatható|Szerkeszthetünk, a közös tárolóba nem tudunk commitolni|Helyben commitolhatunk, ágazhatunk és vizsgálhatjuk az előzményeket|

**Programok:**

- **Helyi:** RCS, SCCS.
- **Központi:**
  - CVS, Subversion (SVN),
  - Perforce (Helix Core): nagy bináris állományokhoz, játékfejlesztésben,
  - a Microsoft TFVC.
- **Elosztott:**
  - **Git** (2005, Linus Torvalds, a Linux-kernelhez),
  - Mercurial, Bazaar, Fossil.

A Git köré épülő platform például a GitHub, a GitLab, a Bitbucket és az Azure DevOps.

**Két együttműködési modell:**

- **Zárolás – módosítás – feloldás.** Egy fájl változtatásának közzétételéhez előbb zárolást kérünk. Ez különösen hasznos nehezen egyesíthető bináris állományoknál. A zárolás érvényesítése a szerver és a kliens beállításaitól függ.
- **Lemásolás – módosítás – összefésülés:** mindenki párhuzamosan dolgozik, az ütközést a beküldéskor vagy az egyesítéskor kell feloldani. Ezt követi az SVN és a Git is.

**Munkafolyamatok elosztott rendszerben** (`SPECALK_3.pdf`, 1–2. o. és a Pro Git alapján):

- **Központosított:** mindenki ugyanabba a közös tárolóba küld (push).
- **Integrációs menedzser:**
  - mindenki a saját nyilvános tárolójába küld,
  - egyetlen felelős húzza át a változásokat a hivatalos tárolóba,
  - a GitHubon a fork és a pull request is ezt a mintát követi.
- **Diktátor és hadnagyok:** többszintű integráció nagy projekteknél, például a Linux-kernelnél.

**Mit teszünk verziókezelésbe?** A Programozás 4 előadás a forráskódot helyezi előtérbe. A cél, hogy a csapat a tárolóból elő tudja állítani és ellenőrizni tudja a programot. Ezért a forrás mellett a teszteket, a build leírását (`pom.xml`) és a dokumentációt is követjük.

- A példaprojektben általában kihagyjuk
  - a build kimenetét (`target/`, `*.class`, a létrehozott JAR),
  - az újra előállítható generált kódot,
  - a fejlesztőkörnyezet felhasználóspecifikus fájljait.
- **A `.gitignore` a még nem követett fájloknál segít.** Ha például már követjük a `local.properties` fájlt, a szabály későbbi felvétele után is látni fogjuk a módosításait. A jelszavakat eleve a tárolón kívül kezeljük.
- A projekthez szükséges, újra elő nem állítható képek és más erőforrások is lehetnek verziózottak. Az előadás (`03_mavengit2.pdf`, 3. dia) kivételként a Maven- vagy Gradle-wrappert is említi.

**SVN-példa.** A fejlesztő munkapéldányt kér le (`checkout`), módosít, frissít (`update`), szükség esetén feloldja az ütközést, majd a szerverre rögzít (`commit`). Előnye az egy helyen kezelhető közös állapot és jogosultság. Hátránya a szerverfüggőség.

**Git-példa.** A fejlesztő klónozza a tárolót (`clone`), útközben három helyi commitot készít, majd hálózatra kapcsolódva közzéteszi őket (`push`). A többiek változásait külön le tudja kérni (`fetch`). A helyi önállóság ára, hogy a szétvált történeteket időnként össze kell hangolni.

**Miért elosztott a Git, ha mindenki ugyanarra a GitHub-tárolóra dolgozik?** A közös szervert a csapat jelöli ki egyeztetési pontnak. A helyi klón továbbra is önálló tároló. A Git a verziókezelő program, a GitHub és a GitLab többek között tárolókat, kódellenőrzést és automatizálást kínáló platformok.

## 2\. A hat Git-fogalom egy fejlesztésen keresztül

Egy nyelvtanuló alkalmazásban a napi cél 1 és 100 közötti egész szám lehet. A feladat a beállítás és az ellenőrzés megvalósítása. A példában létezik egy naprakész helyi `develop` ág, a közös tároló neve `origin`. A Git-parancsok a projekt gyökeréből indulnak. A példában egyelőre a két Java-fájl is itt van, az 5. részben már a Maven könyvtárszerkezetét használjuk.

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

**A Git belső modellje.** A történetet pillanatképek sorozataként kezeljük. A háttérben a Git a tárhely csökkentésére az objektumok közötti különbségeket is tárolhatja. Az objektumokat a tartalmukból számított azonosítóval érjük el.

- **blob:** egy fájl tartalma,
- **tree:** egy könyvtár, benne fájlnevek és blob- vagy tree-hivatkozások,
- **commit:** egy gyökér-tree, a szülő(k), a szerző, az időpont és az üzenet,
- **tagobjektum:** például az annotált kiadási címke adatai, köztük a célobjektum azonosítója és a címke üzenete.

Egy ág csúcsa egy commitra mutat. A könnyű címke közvetlenül a megjelölt objektumra, az annotált címke hivatkozása előbb egy tagobjektumra mutat. **Az alábbi egyszerűsített példában** a `main` ágat látjuk a kiadás beolvasztása után, a címke és az ág ugyanazt a commitot jelöli. A Git Flow tényleges beolvasztásait a 3. rész ábrája mutatja.

```mermaid
flowchart LR
    BR["main<br/>(ág)"] --> C2["kiadási commit"]
    HEAD["HEAD"] --> BR
    C2 -- "első szülő" --> C1["main korábbi csúcsa"]
    C2 -- "második szülő" --> R["release ág csúcsa"]
    C2 --> T["tree (gyökér)"]
    T --> B1["blob<br/>DailyGoal.java"]
    T --> B2["blob<br/>DailyGoalTest.java"]
    TAG["refs/tags/v1.2.0"] --> OBJ["tagobjektum<br/>üzenet, készítő"]
    OBJ -- "cél" --> C2
```

**Miért változhat az azonosító?** A commit objektum a szülőket is tartalmazza. Ha azonos fájlokat más szülővel rögzítünk, másik commit jön létre. A régi objektum változatlan marad. A commit a szüleire hivatkozik, a későbbi gyerekeit a történet bejárásával találjuk meg.

### Fetch – mi változott a többieknél?

```bash
git fetch origin
git log --oneline HEAD..origin/develop
```

A **fetch** letölti a hiányzó Git-objektumokat, és a szokásos beállítások mellett frissíti a távoli ágakat helyben követő hivatkozásokat. Az `origin/develop` a közös fejlesztési ág utoljára ismert állapotát jelzi. A helyi `develop`, az aktuális feature ág, az index és a szerkesztett fájlok ettől még nem változnak. A második parancs azokat a commitokat listázza, amelyek az `origin/develop` felől elérhetők, a jelenlegi commitból viszont nem.

A **pull** először lekéri a változásokat, majd a beállítások szerint megpróbálja beépíteni őket. A `git pull --ff-only` szétvált történeteknél megáll. A `git pull --rebase` új alapra helyezheti a helyi commitokat, a `git pull --no-rebase` egyesítést kér. A **push** a távoli hivatkozás frissítését kezdeményezi a helyi állapotból.

### Merge és rebase – ugyanaz a kiindulás, két lehetséges megoldás

A közös kiindulópont B. A csapattárs időközben elkészítette C-t, mi a saját águnkon D-t és E-t. Az alábbi megoldások **alternatívák**. Mindkét esetben a feature ágon állunk.

```text
A──B──C       origin/develop
   ╲
    D──E      feature/napi-cel
```

**Merge – a történetek egyesítése.** A `git merge origin/develop` az aktuális feature ágba hozza be a közös fejlesztés változásait. Git a közös őst (B) és a két végpontot (C, E) használja az összeolvasztáshoz. A két történet szétvált, ezért sikeres egyesítéskor M két szülője E és C lesz.

```text
A──B──C─────╮   origin/develop továbbra is C
   ╲        │
    D──E────M   feature/napi-cel
```

**Mikor nincs szükség egyesítő commitra?** Ha az aktuális csúcs a másik ág csúcsának őse, a mutatót előreléptethetjük. A példában a B-n álló helyi `develop` így utolérheti a C-n álló `origin/develop` ágat. Ez a **fast-forward**. A `--no-ff` kapcsoló ilyen előreléptetés helyett is külön egyesítő commitot kér.

**Rebase – a saját változtatások új alapra helyezése.** Az eredeti helyzetből a `git rebase origin/develop` a D és E által bevezetett változtatásokat sorban újrajátssza C után. A feature ág végül E′-re mutat.

```text
A──B──C──D′──E′   feature/napi-cel
      ↑
 origin/develop
```

D′ szülője már C, ezért más az azonosítója. E′ is új szülőt kap. Az eredmény ezen az ágon könnyen olvasható, lineáris történet. A rebase nem teszi automatikusan lineárissá a teljes projektet. **Saját, még meg nem osztott munkánál** kényelmes. Ha más már D-re épített, az átírás után eltérő előzményekből fogtok dolgozni. Közösen használt ágon ezért egyeztetés nélkül kerüld a történet átírását.

**Konfliktus.** Ha mindketten más felső határt írtunk ugyanabba a sorba, a Git nem tudja eldönteni, melyik a helyes. A követelmény alapján kijavítjuk a fájlt, eltávolítjuk a konfliktusjelöléseket, majd `git add DailyGoal.java` után az eredeti művelettől függően `git merge --continue` vagy `git rebase --continue` következik. Végül újrafuttatjuk a teszteket. Hibás üzleti logika szöveges konfliktus nélkül is kialakulhat. A kézi javítás helyett a `git mergetool` egy beállított háromutas összefésülő eszközt indít (`03_mavengit2.pdf`, 15. dia).

### További hasznos parancsok

| Parancs | Mire való? |
|---|---|
| `git log --oneline --graph --all` | az ágak és az egyesítések szöveges rajza |
| `git stash push` / `git stash pop` | A követett fájlok helyi módosításait félreteszi, illetve visszaalkalmazza. Új, még nem követett fájlokhoz `git stash push -u` kell. Ütközéskor a `pop` megtartja a mentést. |
| `git cherry-pick <commit>` | Egy kiválasztott commit változását alkalmazza az aktuális ágon, rendszerint új commitként. |
| `git revert <commit>` | Új commitban fordítja vissza a módosítást. A régi commit elérhető marad, az ellenkező változtatás közben keletkezhet konfliktus. |
| `git reset <commit>` | A megadott commitra állítja az aktuális ágat. A `--soft` meghagyja az indexet és a munkafájlokat, az alapértelmezett `--mixed` az indexet is a célhoz igazítja. A `--hard` a követett munkafájlokat is felülírhatja, így helyi munka veszhet el. |
| `git blame <fájl>` | soronként megmutatja, melyik commit és ki módosította utoljára |
| `git bisect` | Bináris kereséssel megtalálja a hibát bevezető commitot egy jó és egy rossz állapot között. |
| `git restore --staged <fájl>` | Visszavonja a fájl előkészítését, a munkapéldányban megmarad a szerkesztés. |

**Mit figyelj meg a példában?**

- A lekérés után az `origin/develop` C-re mutat, a helyi `develop` továbbra is B-re.
- A merge-commit két szülője E és C. Ebben a konfliktusmentes példában a merge és a rebase végén ugyanaz a fájltartalom is előállhat, miközben más a történet.
- A rebase után D és E új azonosítót kapott, D′ szülője C lett.
- A `merge --no-ff` két szülős commitot hozott létre.
- A `commit -am` a követetlen fájlt kihagyta.
- Az előkészítés utáni szerkesztés a sima commit után a munkakönyvtárban maradt.
- A kiadási címke helyben maradt, miközben az ág továbblépett.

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

**A Git Flow egy ábrán.** Az ábrán az elágazások és a beolvasztások sorrendje a fenti lépéseket követi:

```mermaid
---
config:
  gitGraph:
    rotateCommitLabel: false
  themeVariables:
    commitLabelFontSize: '13px'
    tagLabelFontSize: '13px'
---
gitGraph
    commit id: "kezdet"
    branch develop
    checkout develop
    commit id: "D1"
    branch feature/napi-cel
    checkout feature/napi-cel
    commit id: "F1"
    commit id: "F2"
    checkout develop
    merge feature/napi-cel id: "M1"
    branch release/1.2.0
    checkout release/1.2.0
    commit id: "R1"
    checkout main
    merge release/1.2.0 id: "M2" tag: "v1.2.0"
    checkout develop
    merge release/1.2.0 id: "M3"
    commit id: "D2"
    checkout main
    branch hotfix/1.2.1
    checkout hotfix/1.2.1
    commit id: "H1"
    checkout main
    merge hotfix/1.2.1 id: "M4" tag: "v1.2.1"
    checkout develop
    merge hotfix/1.2.1 id: "M5"
```

| Jel | Ág | Mi történik? | Lépés |
|---|---|---|---|
| D1 | develop | korábbi, már elkészült funkciók | – |
| F1, F2 | feature/napi-cel | a napi cél kódja és tesztje, majd javítás a kódellenőrzés után | 1. |
| M1 | develop | a funkció beolvasztása (pull request után) | 2. |
| R1 | release/1.2.0 | verziószám, dokumentáció, a teszteléskor talált hibák javítása | 3. |
| M2 · `v1.2.0` | main | a kiadás beolvasztása és címkézése | 4. |
| M3 | develop | a release visszavezetése a fejlesztési ágba | 4. |
| D2 | develop | közben indul a következő funkció | – |
| H1 | hotfix/1.2.1 | a mainből indul: a 0 tiltása a szerveren, reprodukáló teszttel | 5. |
| M4 · `v1.2.1` | main | a javítás kiadása és címkézése | 5. |
| M5 | develop | a javítás visszavezetése, hogy a következő kiadásban se legyen benne a hiba | 5. |

*A beolvasztásokat az M jelöléseknél keresd. Az M4 a kiadott hibajavítás, az M5 ugyanennek a beemelése a fejlesztési ágba.*

**A verziószám és az ág neve két külön döntés.** A szemantikus verziózás (*SemVer*) a nyilvános API változásához köti a `FŐ.MELLÉK.JAVÍTÓ` számokat. Az 1.0.0 utáni stabil API-nál az alábbi szabályok érvényesek.

- `1.2.0 → 1.2.1` – kizárólag visszafelé kompatibilis hibajavítás. A példában ez a hotfix.
- `1.2.1 → 1.3.0` – új, visszafelé kompatibilis funkció. A nyilvános API egy elemének elavulttá jelölése is legalább mellékverzió-emelést igényel.
- `1.3.0 → 2.0.0` – a nyilvános API korábbi használatát megtörő változás. A kiadási ág bármelyik fajta verziót előkészítheti.

**Alternatív elágazási modellek:**

| Modell | Lényege | Mikor jó? |
|---|---|---|
| **Git Flow** | main + develop + feature/release/hotfix ágak | ütemezett, verziózott kiadások, több támogatott verzió (például dobozos szoftver, mobilalkalmazás) |
| **GitHub Flow** | Rövid életű ág, pull request, ellenőrzés és beolvasztás egy kiadható főágba. Az élesítés időzítését a csapat határozza meg. | gyakori változtatások, egyszerű kiadási folyamat |
| **Trunk-based development** | Mindenki naponta (akár többször) a fő ágba integrál, nagyon rövid életű ágakkal. A félkész funkciókat kapcsolók (*feature flags*) rejtik el. | erős CI/CD, gyakori kiadás |

A Git Flow szerzője, Driessen 2020-as kiegészítésében maga is a GitHub Flow-szerű, egyszerűbb modellt ajánlja folyamatosan élesített webalkalmazásokhoz.

## 4\. A tesztelés lehetőségei

A **tesztelés** célja hibák feltárása és annak ellenőrzése, hogy a rendszer megfelel-e az elvárásoknak. A sikeres futás a vizsgált esetekről ad bizonyítékot. Más bemeneteknél vagy más környezetben továbbra is lehet hiba.

* **Statikus ellenőrzéskor** a vizsgált program futtatása nélkül keresünk hibákat. Ilyen a kód átolvasása (code review), a lintelés és a statikus kódelemzés.
* **Dinamikus teszteléskor** futtatjuk a programot vagy egy részét, majd összevetjük a tényleges és az elvárt eredményt. Történhet kézzel vagy automatizálva.

**Verifikáció és validáció.** A verifikáció kérdése, hogy a program a specifikáció szerint működik-e. Például valóban csak 1 és 100 közötti célt enged-e menteni? A validáció azt vizsgálja, hogy a megoldás megfelel-e a felhasználói igénynek. Ha a tanulók pihenőnapot is szeretnének beállítani, lehet, hogy a pontosan megvalósított szabály mellől hiányzik egy külön szüneteltetési lehetőség.

**Tesztszintek.** Az egyetemi előadás négy csoportja alapján az alábbi példákat érdemes megjegyezni.

|Tesztszint|Mi a vizsgálat tárgya?|Példa|
|-|-|-|
|Egységteszt (unit)|Egy kis egység viselkedése elkülönítve|Az ellenőrző függvény elfogadja az 1-et és elutasítja a 0-t.|
|Integrációs teszt|Több komponens együttműködése|A szolgáltatás elmenti a 20-at, majd az adatbázisból ugyanazt olvassuk vissza.|
|Rendszerteszt|A teljes összeépített alkalmazás|A felhasználó böngészőben beállítja a célt, újra belép, és a helyes értéket látja.|
|Átvételi (elfogadási, UAT) teszt|Az üzleti igény teljesülése|A megrendelő elfogadási feltétele alapján a diák maga módosíthatja a célját, és hibás értéknél érthető visszajelzést kap.|

Az ISTQB CTFL 4.0.1 az integrációt két szintre bontja. A **komponensintegráció** példája a szolgáltatás és az adatelérési komponens együttműködése. A **rendszerintegráció** példája a nyelvtanuló alkalmazás és egy külön működő értesítési szolgáltatás adatcseréje. Így jön ki az öt szint.

A **funkcionális teszt** az elvárt működést, a **nem funkcionális teszt** például a válaszidőt vagy terhelhetőséget vizsgálja. A javítás után a hibát előidéző 0-s kérést megismételjük (**megerősítő teszt**). A korábban működő 1 és 100 mentését is ellenőrizzük, hogy észrevegyük a javítás mellékhatásait (**regressziós teszt**).

**Egyéb teszttípusok** (`Szoftvertechnológiák 8.óra.pptx`, 24. és 26. dia):

- **smoke teszt:** egy új build gyors, alapfunkciókat érintő próbája, például elindul-e az alkalmazás, és betölthető-e a beállítási oldal,
- **exploratív teszt:** előre megírt forgatókönyv nélküli, tapasztalaton alapuló hibakeresés,
- **alfa- és bétateszt:** a kiadás előtti változatot a cégen belül (alfa), majd szűk felhasználói kör (béta) próbálja ki valós körülmények között,
- **manuális és automatizált teszt:** az automatizált teszt gyors és ismételhető, de karbantartást igényel. A véletlenszerűen bukó (*flaky*) teszt rontja a visszajelzés megbízhatóságát.

### Hogyan lesz a követelményből teszteset?

A **tesztterv** rögzíti a célokat, a vizsgált területet, a módszereket, a környezetet és a felelősöket. A **teszteset** megadja az előfeltételt, a bemenetet, a végrehajtandó lépéseket és az elvárt eredményt. Az összetartozó esetek tesztkészletet (test suite) alkotnak. A tesztjelentésben a tényleges eredményt és az eltéréseket is rögzítjük. A talált hibáról **hibajegy** (*bug report*) készül: leírás, reprodukálási lépések, súlyosság, környezet és állapot (nyitott, folyamatban, javítva). A hibajegy a javítás és az újratesztelés után zárható le (`Szoftvertechnológiák 8.óra.pptx`, 13. és 37. dia).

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

### Tesztelési technikák

**Fekete és fehér doboz:**

- **Fekete doboz** (*black-box*, specifikáció alapú): a belső felépítést nem nézzük, a teszteseteket a követelményekből vezetjük le.
  - **Ekvivalenciaosztályok:** a bemeneteket olyan osztályokra bontjuk, amelyeken a program várhatóan egyformán viselkedik, és osztályonként egy képviselőt tesztelünk. A példában ez három osztály: < 1, 1–100, > 100.
  - **Határérték-elemzés:** a fenti táblázat.
  - **Döntési tábla:** a feltételek kombinációi.
  - **Állapotátmenet-tesztelés.**
- **Fehér doboz** (*white-box*, struktúra alapú): a kód szerkezetéből indulunk, és a **lefedettséget** mérjük:
  - **utasításlefedettség:** minden utasítás lefutott-e,
  - **áglefedettség:** a vezérlés lehetséges ágai közül mennyit jártunk be. Egy `if` esetén az igaz és a hamis kimenet is számít. Egy `switch` kettőnél több ágat is adhat.
  - A 100% utasításlefedettség sem jelenti, hogy minden ágat kipróbáltunk. Például egy `if` igaz ága lefut, de a hamis ágát sosem próbáltuk. Ezért erősebb mérőszám az áglefedettség.
  - Java-eszköz például a JaCoCo.
- **Szürke doboz:** a kettő keveréke, például az API-teszt, amely ismeri az adatbázis szerkezetét.

**A tesztek elkülönítése:**

- Egy egységtesztben a vizsgált kód függőségeit szükség esetén **tesztduplával** helyettesítjük.
  - **stub:** előre megadott választ ad,
  - **mock:** rögzíti a hívásokat, így a teszt ellenőrizheti az együttműködést,
  - **fake:** egyszerűsített működő változat, például memóriabeli adatbázis.
- A **Mockito** segítségével a példában ellenőrizzük, kapott-e mentési hívást az adattár. Spring Bootban a `@WebMvcTest` a webes rétegre, a `@DataJpaTest` a JPA-adatelérésre szűkíti a vizsgálatot. A `@SpringBootTest` a teljes alkalmazáskontextust is betöltheti. A teszt szintjét az dönti el, mely valódi komponensek működnek együtt.

```java
@Test
void ervenytelenCelNemKerulAdatbazisba() {
    GoalRepository repo = mock(GoalRepository.class);      // Mockito
    GoalService service = new GoalService(repo);
    assertThrows(IllegalArgumentException.class, () -> service.setDailyGoal(42L, 0));
    verify(repo, never()).save(any());                     // a mentés nem történt meg
}
```

**Mit bizonyít?** A 0-ra a szolgáltatásnak kivételt kell dobnia, és nem hívhatja meg a `save` metódust. A valódi HTTP-végpontot és az adatbázist ez a teszt nem érinti. A szerveroldali ellenőrzés teljes útját a fenti mentési és visszaolvasási próbával vizsgáljuk.

**JUnit 5 életciklus:**

- A `@BeforeAll` és az `@AfterAll` osztályonként egyszer fut. Az alapértelmezett példányosítás mellett Javában ezek `static` metódusok. A `@TestInstance(PER_CLASS)` beállítással példánymetódusok is lehetnek.
- A `@BeforeEach` és az `@AfterEach` minden tesztfutást külön vesz körül, a paraméterezett teszt minden bemeneti sorát is.
- A `@Test` egy tesztmetódust jelöl. A `@ParameterizedTest` itt a `@CsvSource` négy sorából négy önálló futást hoz létre.

```java
@ParameterizedTest
@CsvSource({"0,false", "1,true", "100,true", "101,false"})
void hatarertekek(int ertek, boolean ervenyes) {
    assertEquals(ervenyes, DailyGoal.isValid(ertek));
}
```

**Tesztvezérelt fejlesztés** (TDD) – előbb a teszt, aztán a kód. Kent Beck dolgozta ki az 1990-es évek végén, az Extreme Programming részeként (`Szoftvertechnológiák 8.óra.pptx`, 31. dia):

```mermaid
flowchart LR
    R["PIROS<br/>Megírjuk a tesztet,<br/>amely még elbukik"] --> G["ZÖLD<br/>A legegyszerűbb kód,<br/>amitől átmegy"]
    G --> RF["REFAKTOR<br/>Egyszerűsítjük a szerkezetet,<br/>a viselkedés változatlan"]
    RF --> R
    classDef red fill:#f8d7da,stroke:#c0392b,color:#000
    classDef green fill:#d4edda,stroke:#1e8449,color:#000
    classDef blue fill:#e3f2fd,stroke:#1565c0,color:#000
    class R red
    class G green
    class RF blue
```

**A tesztpiramis** (Mike Cohn):

- **sok** gyors, olcsó **egységteszt** alul,
- **kevesebb** integrációs teszt középen,
- **kevés** lassú, törékeny végponttól végpontig tartó (UI, E2E) teszt felül.

Ha a piramis megfordul (sok kézi és UI-teszt, kevés egységteszt), a visszajelzés lassú és drága.

**A V-modell** a fejlesztési szinteket párosítja a tesztszintekkel:

| Fejlesztési szint | Tesztszint |
|---|---|
| követelmények | átvételi teszt |
| rendszerterv | rendszerteszt |
| architektúra | integrációs teszt |
| modulterv | egységteszt |

**A tesztelés hét alapelve (ISTQB), röviden:**

- a tesztelés a hibák **jelenlétét** mutatja ki, a hiányukat nem,
- a kimerítő tesztelés a legegyszerűbb eseteket leszámítva nem megvalósítható,
- korai tesztelés,
- a hibák csoportosulnak,
- ugyanazok a tesztek idővel kevesebb új hibát tárnak fel, de regressziós ellenőrzésre továbbra is hasznosak,
- a tesztelés környezetfüggő,
- a hibamentesség téveszméje: egy hibátlan, de rossz igényt kielégítő rendszer sem jó.

**Tévedés, hiba és hibás működés egyetlen példán**

- **Tévedés** (*error*) történik, ha a fejlesztő félreérti az alsó határt, és a nullát is érvényesnek hiszi.
- **Hiba** (*defect, bug*) kerül a kódba, amikor az elutasítás feltételében `value < 1` helyett `value < 0` áll.
- **Hibás működés** (*failure*) figyelhető meg, amikor a rendszer elmenti a 0-t. Ha csak 20-szal próbáljuk, a hiba rejtve marad.

A tesztesetek és a követelmények kapcsolatát a **követhetőségi mátrix** (*traceability matrix*) rögzíti.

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

### A POM és a függőségkezelés

**Mi van egy `pom.xml`-ben?**

- a projekt **koordinátái**: `groupId`, `artifactId`, `version`. Ezek azonosítják a csomagot a Maven-tárolóban,
- a csomagolás módja (`jar`, `war`, `pom`),
- a függőségek, a bővítmények és az esetleges szülő-POM. Spring Boot esetén az egyik lehetőség a `spring-boot-starter-parent` használata.

A `-SNAPSHOT` végű verzió (például `1.2.0-SNAPSHOT`) fejlesztés alatt álló, változó állapotot jelöl. A hozzá tartozó kiadás verziója `1.2.0` lehet.

**Kiegészítés a gyakorláshoz.** A következő POM-mal a 4. rész mindhárom tesztmetódusa futtatható. A JUnit mellett a Mockito is tesztfüggőség. A példában Java 17-et és Maven 3.9-et használunk.

```xml
<project>
  <modelVersion>4.0.0</modelVersion>
  <groupId>hu.pte.mik</groupId>
  <artifactId>napi-cel</artifactId>
  <version>1.2.0-SNAPSHOT</version>
  <packaging>jar</packaging>
  <properties>
    <maven.compiler.release>17</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>
  <dependencies>
    <dependency>
      <groupId>org.junit.jupiter</groupId>
      <artifactId>junit-jupiter</artifactId>
      <version>5.12.2</version>
      <scope>test</scope>
    </dependency>
    <dependency>
      <groupId>org.mockito</groupId>
      <artifactId>mockito-core</artifactId>
      <version>5.20.0</version>
      <scope>test</scope>
    </dependency>
  </dependencies>
  <build>
    <plugins>
      <plugin>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.14.1</version>
      </plugin>
      <plugin>
        <artifactId>maven-surefire-plugin</artifactId>
        <version>3.5.4</version>
      </plugin>
    </plugins>
  </build>
</project>
```

<details>
<summary>A kipróbáláshoz szükséges két Java-fájl és a várt eredmény</summary>

A projekt gyökerébe kerüljön a fenti `pom.xml`. A `src/main/java/DailyGoal.java` tartalma a következő.

```java
final class DailyGoal {
    static boolean isValid(int value) {
        return value >= 1 && value <= 100;
    }
}

interface GoalRepository {
    void save(DailyGoalEntry entry);
}

record DailyGoalEntry(long userId, int value) {}

final class GoalService {
    private final GoalRepository repo;
    GoalService(GoalRepository repo) { this.repo = repo; }

    void setDailyGoal(long userId, int value) {
        if (!DailyGoal.isValid(value)) throw new IllegalArgumentException();
        repo.save(new DailyGoalEntry(userId, value));
    }
}
```

A `src/test/java/DailyGoalTest.java` fájlban az alábbi osztály törzsébe másold a 4. rész három tesztmetódusát az annotációikkal együtt.

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

class DailyGoalTest {
    // napiCelHatarai, ervenytelenCelNemKerulAdatbazisba és hatarertekek
}
```

A projekt gyökerében futtasd a `mvn verify` parancsot. A két egyszerű teszt és a négy paraméterezett eset összesen **hat futást** ad. Az első teszt négy ellenőrzése egyetlen futás.

**Ellenpróba.** Ha csak a szolgáltatásban az elutasítás feltételét `value < 0 || value > 100` kifejezésre cseréljük, az ellenőrző függvény továbbra is helyes. Az azt vizsgáló öt futás sikerül. Az `ervenytelenCelNemKerulAdatbazisba` tesztben az `assertThrows` jelzi, hogy a 0-ra elmaradt a kivétel. Ilyenkor a végrehajtás már nem ér el a `verify` sorig. Így látszik, miért számít, hol ellenőrizzük a követelményt.

</details>

**Függőségek**

- A Maven a helyi tárolót használja, és a hiányzó elemeket a beállított távoli tárolókból kérheti le. Ilyen például a Maven Central. A függőségek saját függőségeit tranzitív függőségeknek nevezzük.
- A **hatókör** (*scope*) az elérhetőséget és a tranzitivitást befolyásolja. A táblázat azt mutatja, mikor kerül egy közvetlen függőség a Maven által összeállított osztályútra (*classpath*).

| Scope | Alkalmazáskód fordítása | Teszt fordítása és futtatása | Alkalmazás futási osztályútja | Példa |
|---|---|---|---|---|
| `compile` (alapértelmezett) | ✓ | ✓ | ✓ | Spring, Jackson |
| `provided` | ✓ | ✓ | ✗ (a futtatókörnyezet adja) | Servlet API Tomcatben |
| `runtime` | ✗ | ✓ | ✓ | JDBC-meghajtó |
| `test` | ✗ | ✓ | ✗ | JUnit, Mockito |

Az előadás (`03_mavengit2.pdf`, 24. dia) a `system` hatókört is felsorolja. Ilyenkor a függőséget nem tároló adja, hanem helyi fájlútvonalon a felhasználó. A Maven dokumentációja ezt elavultnak jelöli, új projektben kerülendő.

**Külön kérdés, mi kerül a JAR-ba.** A szokásos Maven JAR a projekt saját osztályait és erőforrásait tartalmazza. A `runtime` függőségre futáskor szükség van, de az önálló terjesztéshez külön mellé kell tenni, vagy olyan csomagolást kell választani, amely a függőségeket is beépíti. A fenti tesztprojektben nincs `main` belépési pont, így a létrejött JAR nem önállóan indítható alkalmazás.

**Szabványos könyvtárszerkezet:**

- `src/main/java`, `src/main/resources`,
- `src/test/java`, `src/test/resources`,
- `src/main/webapp` (WAR esetén),
- a kimenet a `target/` könyvtárba kerül.

A **konvenció a konfiguráció helyett** elv miatt ezt nem kell beállítani, de az eltérő szerkezetű régi projekteket nehéz Mavenre átállítani.

**Tesztek a buildben:**

- A **Surefire** a `test` fázisban futtatja a teszteket. Az egyik alapértelmezett névminta a `*Test.java`.
- A külön beállított **Failsafe** az `integration-test` fázisban futtatja az integrációs teszteket (például `*IT.java`), majd a `verify` fázisban értékeli ki az eredményt. A kettő között lezárható a tesztkörnyezet. A fenti POM nem állít be Failsafe-et, ezért a hat futás mind a Surefire-hez tartozik.

**Csomagtípusok** (Programozás 4):

- **JAR** – Java-osztályok és erőforrások archívuma. A Maven-példában `META-INF/MANIFEST.MF` is készül.
- **WAR** – webalkalmazás, amelyet például Tomcatbe telepítünk. Jellemző helyek a `WEB-INF/classes` és a `WEB-INF/lib`. A `WEB-INF/web.xml` telepítési leíró is itt lehet.
- **EAR:** több modult (WAR, EJB-JAR) összefogó vállalati archívum, Java EE alkalmazásszerverre (például WildFly).

Egy Spring Boot webalkalmazás például beágyazott Tomcattel és a függőségeket is tartalmazó futtatható JAR-ként terjeszthető.

### CI/CD – mikor történjen mindez?

* **Continuous Integration (CI), folyamatos integráció.** A fejlesztők gyakran egyesítik a változásaikat. A közös állapotot automatizált fordítás és tesztek ellenőrzik. Így hamar kiderül, ha két külön működő módosítás együtt hibázik.
* **Continuous Delivery, folyamatos szállítás.** A sikeresen ellenőrzött változat kiadásra kész. Az élesítésről ember dönthet, a telepítés lépései automatizáltak.
* **Continuous Deployment, folyamatos élesítés.** A feltételeket teljesítő változat külön kézi jóváhagyás nélkül automatikusan élesbe kerül.

**Példa egy folyamatra (pipeline).** Pull request nyitásakor a GitHub Actions tiszta környezetben letölti a kódot, statikus elemzést és `mvn clean verify` parancsot futtat. Ha a 0-s teszt elbukik, a csapat szabályai szerint a beolvasztás megáll. A fejlesztő javít, új commitot küld, az ellenőrzés újraindul.

Kiadáskor a címkézett forrásból előállított, verziózott csomagot tesztkörnyezetbe telepítjük, majd röviden ellenőrizzük a fő funkciókat (smoke test). Jóváhagyás után ugyanazt a csomagot telepítjük élesbe. Ez **continuous delivery**. Figyeljük a hibákat és a válaszidőt. Hiba esetén, ha az adatbázis változásai is megengedik, visszaállhatunk az előző működő csomagra (rollback), majd javító kiadást készíthetünk.

## Gyakori tévedések

Ezek az örökölt jegyzetekben és az előadásanyagban is előfordulnak.

- **„A commit parancs futtatása csakis az add parancs kiadása után lehetséges.”** (`SPECALK_3.pdf`, 3. o.) Nem így van:
  - a `git commit -a` a követett fájlokat maga készíti elő,
  - a `git commit <fájl>` egy már ismert fájl munkapéldányának tartalmát rögzítheti a többi előkészített módosítás kihagyásával,
  - a `--allow-empty` üres commitot is enged.
  - egy új, követetlen fájlt a szokásos munkamenetben előbb a `git add` paranccsal veszünk fel.
- **„A commitnak van parent és child azonosítója.”** A commit csak a **szülei** azonosítóját tárolja. A gyerekeit nem ismeri, hiszen azok később jönnek létre, és a commit tartalma (így az azonosítója) nem változhat.
- **„A rebase után a projekt története teljesen lineáris, nincsenek elágazások.”** A rebase csak az **adott ág** commitjait helyezi új alapra. A projekt többi ága, és a később szükséges merge-ök attól még elágazó történetet adnak.
- **„Maven projekt életciklusai: validate, …, deploy, assembly.”** (`SPECALK_3.pdf`, 5–6. o. és `03_mavengit2.pdf`, 21. dia) Ezek a **default életciklus fázisai**, nem életciklusok. Három életciklus van: clean, default, site. Az „assembly” nem fázis, hanem egy bővítmény (maven-assembly-plugin). A listából a verify és az integration-test is hiányzik.
- **„A CI/CD a folyamatos integráció és a folyamatos szállítás egyesítése.”** A CD jelenthet **folyamatos szállítást** (kézi élesítési döntéssel) és **folyamatos élesítést** (automatikus élesítéssel) is. A kettőt meg kell különböztetni.
- **„A fetch rögtön átírja az aktuális ágat.”** A példában a `git fetch origin` az `origin/develop` helyi követő hivatkozást frissíti. A saját águnkra csak külön integráláskor kerül át a változás.
- **„Elosztott rendszerben nincs központi tároló.”** Technikailag nincs kitüntetett tároló, de a csapat **megállapodás szerint** kijelöl egyet (GitHub, GitLab). Ez a különbség az eszköz és a munkafolyamat között.
- **„A revert és a reset ugyanaz.”** A `revert` alaphelyzetben új commitban von vissza egy változást. A `reset <commit>` ágcsúcsot mozgathat. A `git reset -- fájl` csak az index megfelelő bejegyzését állítja vissza, és nem mozgatja az ágat.
- **„Refaktoráláskor általánosítjuk a megoldást, hogy ne csak 2 + 2-re adjon jó eredményt.”** (`Szoftvertechnológiák 8.óra.pptx`, 33. dia) A dia a konstans 4-et visszaadó zöld megoldást a refaktor lépésben teszi általánossá, ez viszont már viselkedésváltozás. Ugyanez az előadás a 32. dián helyesen mondja, hogy refaktoráláskor a funkció változatlan marad. Az általánosítást egy új, bukó teszt kényszeríti ki (például add(3, 5) = 8), ez a következő piros lépés.
- **„A sikeres tesztelés bizonyítja, hogy a program hibátlan.”** A tesztelés csak a hibák **jelenlétét** mutathatja ki, a hiányukat nem (Dijkstra, ISTQB 1. alapelv).
- **„A 100%-os kódlefedettség teljes tesztelést jelent.”** A lefedettség azt méri, mi **futott le**, nem azt, hogy az eredményt ellenőriztük-e. Egy assert nélküli teszt is növeli.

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
|Mi a különbség a revert és a reset között?|A `revert` alapesetben új, ellentétes commitot készít. A `reset <commit>` az ágat mozdítja, a fájlra korlátozott `reset` csak az indexet módosítja.|
|Miért nem módosítható egy commit?|Az azonosítója a tartalomból és a szülőkből számolódik. A „módosítás” új commitot jelent.|
|Mi a különbség a stub és a mock között?|A stub előre megadott választ ad. A mock azt is ellenőrzi, hogyan hívták meg.|
|Miért nem jelent hibátlanságot a 100%-os lefedettség?|Csak azt méri, mi futott le, azt nem, hogy az eredményt ellenőriztük-e.|
|Mit jelent a provided scope?|Fordításhoz és teszthez elérhető. Futáskor a környezet biztosítja, például a Servlet API-t a Tomcat.|
|Mikor jobb a GitHub Flow a Git Flow-nál?|Ha folyamatosan élesítünk, és nem kell több kiadott verziót párhuzamosan támogatni.|

## Források és további olvasás

* [Hivatalos tételsor](../../README.md#specalk) – `spec-alk-2022-hu-221024020330.pdf`, 1. o., SPECALK-2022-3. Az összevetés alapja a `SPECALK_3.pdf`, 1–3. o. (verziókezelés), 4–6. o. (tesztelés, Maven és CI/CD).
* Pro Git – [verziókezelési modellek](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control), [távoli tárolók](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes), [ágak egyesítése](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging), [rebase](https://git-scm.com/book/en/v2/Git-Branching-Rebasing). A commit pontos működéséhez lásd a [Git kézikönyvét](https://git-scm.com/docs/git-commit).
* Vincent Driessen – [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/). Az eredeti Git Flow ábra és a kiadási szabályok.
* Apache Maven – [Introduction to the Build Lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html). A fázisok sorrendje és a bővítmények szerepe.
* Red Hat – [What is CI/CD?](https://www.redhat.com/en/topics/devops/what-is-ci-cd). A kétféle CD összehasonlítása.
* `03_mavengit2.pdf` – 2–3. dia (modellek és a követett fájlok), 6–18. dia (Git és ágműveletek), 20–25. dia (Maven, POM, hatókörök), 31–34. dia (csomagolás).
* `Szoftvertechnológiák 8.óra.pptx` – 5–10. és 12–14. dia (alapelvek, verifikáció, validáció, V-modell és szintek), 22–26. és 31–37. dia (technikák, piramis, TDD, CI/CD és lefedettség).
* `hu_11_object_relation_frameworks_unittests.pptx` – 26–35. dia (Maven és projektszerkezet), 37–49. dia (JUnit, lefedettség, Mockito).
* Pro Git – [elosztott munkafolyamatok](https://git-scm.com/book/en/v2/Distributed-Git-Distributed-Workflows), [Git-objektumok](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects).
* Apache Maven – [Introduction to the Dependency Mechanism](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html) (scope-ok).
* [ISTQB CTFL 4.0.1](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf) – 1.2–1.3. fejezet (hibák és alapelvek), 2.2. fejezet (szintek, megerősítő és regressziós teszt), 4.2–4.3. fejezet (technikák és lefedettség).
* [JUnit 5.12.2 – tesztpéldányok és paraméterezés](https://docs.junit.org/5.12.2/user-guide/index.html), [Mockito – a hívások ellenőrzése](https://site.mockito.org/javadoc/current/org/mockito/Mockito.html), [Spring Boot – tesztelhető alkalmazásrészek](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html).
* [SemVer 2.0.0, 6–8. pont](https://semver.org/), [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow).
* Git kézikönyv – [pull](https://git-scm.com/docs/git-pull), [stash](https://git-scm.com/docs/git-stash), [reset](https://git-scm.com/docs/git-reset), [gitignore](https://git-scm.com/docs/gitignore), [címkék](https://git-scm.com/book/en/v2/Git-Basics-Tagging), [objektumok tömörítése](https://git-scm.com/book/en/v2/Git-Internals-Packfiles).
* Apache Maven – [Surefire](https://maven.apache.org/plugins/maven-surefire-plugin/examples/inclusion-exclusion.html), [Failsafe](https://maven.apache.org/surefire/maven-failsafe-plugin/), [függőségeket tartalmazó JAR](https://maven.apache.org/plugins/maven-assembly-plugin/descriptor-refs.html#jar-with-dependencies).
