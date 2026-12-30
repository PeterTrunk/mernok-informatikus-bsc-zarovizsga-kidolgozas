# SPECALK-2022-3 – Verziókezelés, Git Flow, tesztelés (lényegkivonat)

> Ismertesse a verziókezelők fajtáit, nevezzen meg verziókezelő programokat!
> - Fejtse ki a különbséget az elosztott és a központi verziókezelés között.
> - Gyakorlati példákkal mutassa be az alábbi fogalmak lényegét: branch, tag, commit, merge, rebase, fetch. Mutassa be a Git Flow folyamatát.
> - Mutassa be a tesztelés lehetőségeit és life-cycle folyamatok kezelését a forrás-kódra vonatkozóan.

## 1. Verziókezelők fajtái és programjai

A **verziókezelő** a fájlok egymást követő állapotait és a változások történetét (ki, mikor, mit) tartja nyilván, és támogatja a párhuzamos csapatmunkát.

| Fajta | Programok |
|---|---|
| Helyi | RCS, SCCS |
| Központi (CVCS) | CVS, Subversion (SVN), Perforce, TFVC |
| Elosztott (DVCS) | Git, Mercurial, Bazaar |

Git-alapú platformok: GitHub, GitLab, Bitbucket, Azure DevOps.

## 2. Központi és elosztott verziókezelés

| Szempont | Központi (pl. SVN) | Elosztott (pl. Git) |
|---|---|---|
| Hol a teljes történet? | A központi szerveren | Minden klónban |
| Hová kerül a commit? | Közvetlenül a szerverre | Először a helyi tárolóba, aztán `push` |
| Hálózat nélkül | Szerkeszthetünk, de commitolni nem lehet | Commit, ág, előzmények helyben is |
| Szerver kiesése | Megáll a közös munka, egyetlen hibapont | Bármely klónból helyreállítható |
| Előny | Egyszerű, egy helyen kezelt állapot és jogosultság | Gyors, rugalmas, offline, olcsó elágazás |

Az elosztott rendszerben is van általában közös tároló (pl. GitHub), de ezt a csapat **megállapodásból** jelöli ki, technikailag minden klón egyenrangú.

## 3. A Git alapfogalmai példákkal

Folyamat: munkakönyvtár → `git add` → index (staging) → `git commit` → helyi tároló → `git push` → közös tároló.

| Fogalom | Lényeg | Példa |
|---|---|---|
| **commit** | A projekt egy rögzített pillanatképe szerzővel, üzenettel, szülő(k)re hivatkozással, tartalomból számított azonosítóval. | `git add DailyGoal.java` → `git commit -m "Napi cél 1–100 között"` |
| **branch** | Névvel ellátott, mozgó mutató egy commitra; új commitnál előrelép. Párhuzamos fejlesztést tesz lehetővé. | `git switch -c feature/napi-cel` |
| **tag** | Egy állapot tartós, nem mozduló jelölése, tipikusan kiadáshoz. | `git tag -a v1.2.0 -m "Kiadás"` → `git push origin v1.2.0` |
| **fetch** | Letölti a távoli tároló új commitjait és frissíti a távoli követő ágakat (`origin/develop`), a saját águnkhoz és a munkakönyvtárhoz nem nyúl. (A `pull` = fetch + merge/rebase.) | `git fetch origin` |
| **merge** | Két szétvált történet egyesítése; egyesítő commit jön létre két szülővel. Ha az egyik ág a másik őse, csak előreléptetés (fast-forward). | `git merge origin/develop` |
| **rebase** | A saját commitokat újrajátssza egy új alap után → lineáris történet, de **új azonosítójú** commitok. Csak még meg nem osztott munkán ajánlott. | `git rebase origin/develop` |

Merge és rebase ugyanarra a helyzetre (közös ős B, a társ commitja C, a mieink D, E):

```text
Kiindulás:        Merge után:              Rebase után:
A──B──C           A──B──C─────╮            A──B──C──D′──E′
   ╲                 ╲        │
    D──E              D──E────M
```

**Konfliktus:** ha ugyanazt a sort mindkét ágon másképp módosították, kézzel kell feloldani, majd `git add` és `git merge --continue` / `git rebase --continue`.

## 4. Git Flow

Elágazási és kiadási modell verziózott kiadásokhoz.

| Ág | Honnan indul | Hová kerül |
|---|---|---|
| **main** | tartós | A kiadott verziók, címkékkel. |
| **develop** | tartós | A következő kiadás elkészült funkciói. |
| **feature/** | develop | Vissza a develop-ba. |
| **release/** | develop | main-be (címke) és develop-ba. |
| **hotfix/** | main | main-be (címke) és develop-ba. |

**Folyamat:**

1. A funkció `feature/` ágon készül, pull request + kódellenőrzés után a `develop`-ba kerül.
2. Kiadáskor a `develop`-ból `release/1.2.0` ág indul: verziószám, dokumentáció, hibajavítás.
3. A release a `main`-be olvad, ott `v1.2.0` címkét kap, és visszakerül a `develop`-ba.
4. Éles hibánál a `main`-ből `hotfix/1.2.1` indul, javítás után a `main`-be (`v1.2.1`) és a `develop`-ba kerül.

```mermaid
gitGraph
    commit id: "kezdet"
    branch develop
    checkout develop
    commit id: "D1"
    branch feature/napi-cel
    checkout feature/napi-cel
    commit id: "F1"
    checkout develop
    merge feature/napi-cel id: "M1"
    branch release/1.2.0
    checkout release/1.2.0
    commit id: "R1"
    checkout main
    merge release/1.2.0 id: "M2" tag: "v1.2.0"
    checkout develop
    merge release/1.2.0 id: "M3"
    checkout main
    branch hotfix/1.2.1
    checkout hotfix/1.2.1
    commit id: "H1"
    checkout main
    merge hotfix/1.2.1 id: "M4" tag: "v1.2.1"
    checkout develop
    merge hotfix/1.2.1 id: "M5"
```

## 5. A tesztelés lehetőségei

**Statikus** (futtatás nélkül): code review, lintelés, statikus elemzés. **Dinamikus** (futtatással): elvárt és tényleges eredmény összevetése, kézzel vagy automatizáltan.

**Tesztszintek:**

| Szint | Tárgya |
|---|---|
| Egységteszt (unit) | Egy osztály, függvény elkülönítve (pl. JUnit). |
| Integrációs teszt | Komponensek együttműködése (pl. szolgáltatás + adatbázis). |
| Rendszerteszt | A teljes alkalmazás. |
| Átvételi teszt (UAT) | Az üzleti igény teljesül-e, a megrendelő szemével. |

**Technikák és típusok:**

- **Fekete doboz** (specifikáció alapján): ekvivalenciaosztályok, határérték-elemzés (pl. 1–100 tartománynál 0, 1, 100, 101).
- **Fehér doboz** (kódszerkezet alapján): utasítás- és áglefedettség.
- Funkcionális / nem funkcionális (teljesítmény, terhelés); regressziós teszt; smoke teszt.
- Tesztduplák (stub, mock) az egység elszigeteléséhez.
- **TDD:** piros (bukó teszt) → zöld (minimális kód) → refaktor.
- **Tesztpiramis:** sok egységteszt, kevesebb integrációs, kevés E2E teszt.

```java
@Test
void napiCelHatarai() {
    assertFalse(DailyGoal.isValid(0));
    assertTrue(DailyGoal.isValid(1));
    assertTrue(DailyGoal.isValid(100));
    assertFalse(DailyGoal.isValid(101));
}
```

## 6. A forráskód életciklusának kezelése

Életciklus: igény → fejlesztés (ág, commit) → ellenőrzés (review, teszt) → build → kiadás → üzemeltetés → karbantartás (hibajegyből új feladat).

**Build-eszköz – Maven:** a `pom.xml` írja le a projektet (koordináták: `groupId`, `artifactId`, `version`), a függőségeket és a bővítményeket. Három életciklus: `clean`, `default`, `site`. A default fontosabb fázisai sorrendben: `validate` → `compile` → `test` → `package` → `verify` → `install` → `deploy`. Egy fázis futtatása az összes előzőt is lefuttatja (pl. `mvn clean verify`).

**CI/CD:**

- **Continuous Integration:** gyakori integráció a közös ágba, minden változásra automatikus build és teszt.
- **Continuous Delivery:** az ellenőrzött változat mindig kiadásra kész, az élesítésről ember dönt.
- **Continuous Deployment:** a sikeres változat automatikusan élesbe kerül.

Példa: pull request nyitásakor a CI (pl. GitHub Actions) lefuttatja a `mvn clean verify`-t; bukó tesztnél a beolvasztás megáll.

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SPECALK-2022-3 – Verziókezelés, Git Flow, tesztelés és a forráskód életciklusa](../../SPECALK/SPECALK-03/SPECALK-2022-3_Verziokezeles_Git_Flow_es_teszteles.md)

- Repository és munkapéldány; zárolás–módosítás–feloldás vs. lemásolás–módosítás–összefésülés modell; elosztott munkafolyamatok (integrációs menedzser, diktátor és hadnagyok).
- Mit tegyünk verziókezelésbe, `.gitignore` korlátai; SVN- és Git-munkamenet példája.
- A Git belső modellje (blob, tree, commit, tagobjektum) ábrával; miért változik a commit-azonosító.
- `pull` változatai (`--ff-only`, `--rebase`), fast-forward és `--no-ff`, `mergetool`; további parancsok (stash, cherry-pick, revert, reset, blame, bisect, restore).
- Git Flow konfigurált ábra lépésenkénti magyarázattal; SemVer; GitHub Flow és trunk-based development.
- Verifikáció és validáció; ISTQB öt szintje; egyéb teszttípusok (exploratív, alfa/béta, flaky); tesztterv, teszteset, hibajegy.
- Mockito-példa, Spring Boot tesztszeletek, JUnit 5 életciklus és paraméterezett teszt; V-modell; ISTQB hét alapelve; tévedés–hiba–hibás működés.
- Maven részletesen: teljes POM, futtatható tesztprojekt, scope-ok táblázata, mi kerül a JAR-ba, könyvtárszerkezet, Surefire/Failsafe, JAR/WAR/EAR; példa pipeline és rollback.
- Gyakori tévedések (köztük a TDD-refaktor diahiba), szóbeli feleletvázlat és visszakérdezések.
