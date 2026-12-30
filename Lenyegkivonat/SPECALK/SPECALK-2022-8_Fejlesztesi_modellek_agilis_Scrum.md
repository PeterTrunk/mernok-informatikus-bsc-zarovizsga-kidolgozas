# SPECALK-2022-8 – Fejlesztési modellek, agilis módszertanok, Scrum (lényegkivonat)

> Ismertesse a nagy szoftverrendszerek fejlesztési modelljeit! (Vízesés, evolúciós, iteratív, spirál modell, RUP)
> - Mi jellemzi az agilis módszertanokat? Milyen alapelveket vallanak az agilis módszerek? Mi a Scrum lényege?

## 1. Fejlesztési modellek

A fejlesztési modell megadja, hogy az alaptevékenységeket (specifikáció, tervezés, implementáció, validáció, evolúció) **milyen sorrendben, hányszor és mekkora darabokban** végezzük.

### Vízesés

```mermaid
flowchart LR
    K["Követelmény-<br/>elemzés"] --> T["Tervezés"] --> I["Implementáció"] --> V["Tesztelés,<br/>integráció"] --> U["Üzembe helyezés,<br/>karbantartás"]
```

- A fázisok **szigorúan egymás után** jönnek, mindegyik dokumentált termékkel zárul.
- **Előny:** átlátható, jól tervezhető, auditálható.
- **Hátrány:** előre ismert, stabil követelményeket feltételez; működő rendszer csak a végén, a hibás specifikáció javítása drága.
- **Mikor jó:** stabil követelmények, szabályozott, biztonságkritikus, fix árú projekt.
- Változata a **V-modell**: minden fejlesztési szinthez tesztszint tartozik.

### Evolúciós fejlesztés

- Vázlatos specifikációból **korán kipróbálható változat (prototípus)** készül, a megrendelő visszajelzése alakítja tovább; a specifikáció, fejlesztés, validáció átlapolódik.
- **Feltáró** fejlesztés: a prototípus fejlődik végleges rendszerré. **Eldobható prototípus:** csak a követelmények tisztázására.
- **Előny:** gyors visszajelzés, tisztázza a homályos igényeket. **Hátrány:** nehezen átlátható folyamat, romló szerkezet.
- **Mikor jó:** kisebb interaktív rendszerek, felhasználói felület.

### Iteratív (és inkrementális) fejlesztés

- **Iteratív:** a munkafázisok **ciklusokban ismétlődnek**, minden kör végén értékelünk, és ugyanazt finomítjuk.
- **Inkrementális:** a rendszer **működő részekkel bővül** prioritási sorrendben, korán használható funkció.
- A kettő gyakran együtt jár (Scrum, RUP). Előny: korai visszajelzés, kisebb kockázat; hátrány: nehezebb előre jó részekre bontani, nehezebb a költségbecslés.

### Spirálmodell (Boehm, 1988)

**Kockázatvezérelt** iteratív modell. Egy menet négy negyede:

1. célok, alternatívák, korlátok meghatározása;
2. **kockázatelemzés és -csökkentés** (prototípus, szimuláció);
3. fejlesztés és validáció (a menet terméke);
4. értékelés és a következő menet tervezése.

```mermaid
flowchart LR
    C["1. Célok"] --> R["2. Kockázatelemzés"]
    R --> D["3. Fejlesztés, validáció"]
    D --> P["4. Következő menet tervezése"]
    P -- "új menet" --> C
```

A sugár a költséget, a szög az előrehaladást jelzi. **Előny:** korán kezeli a kockázatot, a többi modellt keretbe foglalja. **Hátrány:** költséges, szakértelmet igényel.

### RUP – Rational Unified Process

**Iteratív és inkrementális**, **használatieset-vezérelt**, **architektúra-központú**, testre szabható folyamat-keretrendszer. Két dimenzió: időben **fázisok** (iterációkkal, mérföldkövekkel), tartalomban **diszciplínák** (üzleti modellezés, követelmények, elemzés és tervezés, implementáció, teszt, telepítés + támogató diszciplínák).

| Fázis | Cél |
|---|---|
| **Előkészítés** (Inception) | Mit csinál a rendszer, megéri-e: üzleti eset, fő használati esetek, kockázatbecslés. |
| **Kidolgozás** (Elaboration) | Használati esetek részletezése, futtatható architektúra, fő kockázatok kezelése. |
| **Megvalósítás** (Construction) | A funkciók iteratív kifejlesztése és tesztelése, béta-változat. |
| **Átadás** (Transition) | Üzembe helyezés, képzés, javítás. |

## 2. Az agilis módszertanok jellemzői

- **Rövid ciklusokban** szállított, **működő szoftver**; az érték korai és folyamatos szállítása.
- **Változásra való gyors reagálás**, a követelmények változhatnak.
- **Folyamatos együttműködés** a megrendelővel (vagy képviselőjével).
- **Önszerveződő, keresztfunkcionális** csapat, szemtől szembeni kommunikáció.
- „Éppen elég” dokumentáció, rendszeres önvizsgálat és javítás.
- Módszerek: **Scrum**, **XP** (páros programozás, TDD, folyamatos integráció, refaktorálás), **Kanban** (munkaáramlás, WIP-korlát), Lean.

## 3. Agilis alapelvek

**Az Agilis kiáltvány (2001) négy értéke** – többre értékeljük:

| … ezt | … mint ezt |
|---|---|
| az egyéneket és a köztük lévő interakciót | a folyamatokat és az eszközöket |
| a működő szoftvert | az átfogó dokumentációt |
| a megrendelővel való együttműködést | a szerződéses tárgyalásokat |
| a változásra való reagálást | a terv követését |

A jobb oldalnak is van értéke, de a bal oldalt többre tartjuk.

**A tizenkét alapelv:**

1. Az ügyfél elégedettsége az értékes szoftver korai és folyamatos szállításával.
2. Üdvözöljük a változó követelményeket, akár későn is.
3. Gyakori szállítás (néhány hét, hónap), a rövidebbet előnyben részesítve.
4. Az üzleti szakértők és a fejlesztők naponta együtt dolgoznak.
5. Motivált egyének köré építünk, bizalommal és támogatással.
6. A leghatékonyabb kommunikáció a szemtől szembeni beszélgetés.
7. Az előrehaladás fő mércéje a működő szoftver.
8. Fenntartható fejlesztés, állandó ütem.
9. Technikai kiválóság és jó tervezés.
10. Egyszerűség: az el nem végzendő munka maximalizálása.
11. A legjobb architektúrák és tervek önszerveződő csapatoktól származnak.
12. A csapat rendszeresen reflektál és javít a működésén.

## 4. A Scrum lényege

**Könnyűsúlyú, empirikus keretrendszer** komplex termékek fejlesztésére: rövid, időkeretes **sprintekben** (≤ 1 hónap) iteratívan és inkrementálisan, használható **inkrementumot** készítünk, és a tapasztalatok alapján alkalmazkodunk. Három pillér: **átláthatóság, vizsgálat, alkalmazkodás**. Öt érték: elkötelezettség, fókusz, nyitottság, tisztelet, bátorság.

**Felelősségi körök** (a csapat legfeljebb kb. 10 fő, keresztfunkcionális, önmenedzselő):

| Kör | Feladat |
|---|---|
| **Termékgazda** (Product Owner) | A termék értékének maximalizálása, a Product Backlog kezelése és sorba rendezése, termékcél. Egyedül ő szakíthatja meg a sprintet. |
| **Fejlesztők** | A Sprint Backlog és az inkrementum elkészítése a „kész” definíciója szerint. |
| **Scrum Master** | A Scrum alkalmazásának segítése, akadályok elhárítása, szolgáló vezetés (nem oszt ki feladatot). |

**Események** (időkeretesek, egy hónapos sprintre):

| Esemény | Cél |
|---|---|
| **Sprint** (≤ 1 hónap) | Keret; közben a sprintcél nem változik. |
| **Sprinttervezés** (≤ 8 óra) | Miért (sprintcél), mit (kiválasztott tételek), hogyan (feladatokra bontás) → Sprint Backlog. |
| **Napi Scrum** (15 perc) | A fejlesztők ellenőrzik a haladást a sprintcél felé, igazítják a napi tervet. |
| **Sprint-áttekintés** (≤ 4 óra) | Az eredmény bemutatása az érintetteknek, visszajelzés, a backlog módosítása. |
| **Sprint-visszatekintés** (≤ 3 óra) | A csapat a saját működését vizsgálja és javítja. |

**Munkaanyagok és vállalásaik:**

| Munkaanyag | Vállalás |
|---|---|
| **Product Backlog** – a termék összes munkájának sorba rendezett listája | Termékcél |
| **Sprint Backlog** – a sprint tételei és a megvalósítás terve | Sprintcél |
| **Inkrementum** – ellenőrzött, használható lépés a termékcél felé | „Kész” definíciója (Definition of Done) |

```mermaid
flowchart LR
    PB["Product Backlog"] --> SP["Sprint Planning"] --> SB["Sprint Backlog"]
    SB --> W["Fejlesztés + Daily Scrum"] --> INC["Inkrementum"]
    INC --> REV["Sprint Review"] --> RET["Retrospective"] --> SP
    REV -. "visszajelzés" .-> PB
```

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SPECALK-2022-8 – Szoftverfejlesztési modellek, agilis módszertanok és a Scrum](../../SPECALK/SPECALK-08/SPECALK-2022-8_Fejlesztesi_modellek_agilis_Scrum.md)

- Szoftverkrízis, a szoftvertechnológia definíciói (NATO 1968, Boehm), a fejlesztés alaptevékenységei, verifikáció és validáció.
- Vízesés visszacsatolással, V-modell táblázata; evolúciós modell részletei; inkrementális szállítás előnyei, hátrányai; iteratív vs. inkrementális ábrával és példával.
- Spirálmodell kidolgozott példával; RUP mérföldkövei (LCO, LCA, IOC, PR) ábrával és hat bevált gyakorlata.
- Nyolc modellt összevető táblázat (követelmények, első eredmény, kockázat, erősség, gyengeség, alkalmazás).
- Agilis történeti háttér; XP, Kanban, Lean, skálázott agilis (SAFe, LeSS, Nexus) táblázata.
- Scrum: empirizmus, részletes felelősségek, teljes sprintábra, finomítás, kiadhatóság, sprintpélda; user story és INVEST, sztoripont, tervezési póker, velocity, burndown-diagram és előrejelzés.
- Hagyományos vs. agilis összevetés, a RUP helye.
- Gyakori tévedések (2017 vs. 2020-as Scrum Guide, Royce, „szemben”), szóbeli próbakérdések.
