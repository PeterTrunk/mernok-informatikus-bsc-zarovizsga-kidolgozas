# SPECALK-2022-1 – Relációs adatbázis tervezése (lényegkivonat)

> Relációs adatbázis tervezés módszerei.
> - Melyek a relációs adatmodellek fő jellemzői, komponensei? Milyen szabályok alkalmazásával képezhetünk le szemantikai modellt relációs modellbe?
> - Definiálja a funkcionális függőséget! Ismertesse az Armstrong axiómákat! Kulcs, szuperkulcs fogalma. Milyen normálformákat ismer? Normalizálás lépései.
> - primary key, foreign key, unique key, index fogalma
> - index kezelés, bfa felépítése

## 1. A relációs modell jellemzői és komponensei

**Fő jellemzők** (Codd, 1970):

- matematikai alap: a reláció halmaz, a műveletek a relációs algebrából jönnek;
- egyenrangú táblák, nincs rögzített hozzáférési út vagy hierarchia;
- a kapcsolatok adatértékeken (kulcs – idegen kulcs) keresztül valósulnak meg, mutatók nélkül;
- halmazorientált műveletek;
- adatfüggetlenség: a logikai séma nem függ a fizikai tárolástól;
- deklaratív nyelv (SQL): azt mondjuk meg, *mit* kérünk, nem azt, *hogyan*.

**Három komponens:**

| Komponens | Tartalom |
|---|---|
| Adatszerkezet | Reláció (tábla) = azonos szerkezetű sorok halmaza. Séma: R(A₁, …, Aₙ). Az attribútumnak értéktartománya (domain) van, a cellában atomi érték áll. |
| Műveletek | Relációs algebra: szelekció (σ), projekció (π), Descartes-szorzat, unió, különbség, átnevezés; ezekből join, metszet, osztás. |
| Integritási feltételek | Értéktartomány, egyediség, egyedintegritás (a kulcs nem NULL), hivatkozási integritás (az idegen kulcs létező sorra mutat). |

## 2. Szemantikai (ER) modell leképezése relációkra

| ER-elem | Leképezés |
|---|---|
| Egyedtípus | Saját tábla; a tulajdonságok oszlopok, az azonosító az elsődleges kulcs. |
| Összetett attribútum | Részeire bontjuk (pl. cím → irányítószám, város, utca). |
| Többértékű attribútum | Külön tábla a tulajdonos kulcsával (pl. VevőTelefon(vevőID, szám)). |
| Származtatott attribútum | Általában nem tároljuk, számítjuk. |
| 1:N kapcsolat | Az „egy” oldal kulcsa idegen kulcsként a „sok” oldalra kerül. |
| 1:1 kapcsolat | Idegen kulcs UNIQUE megszorítással, lehetőleg a kötelező részvételű oldalon. |
| N:M kapcsolat | Kapcsolótábla a két idegen kulccsal és a kapcsolat saját attribútumaival. |
| Gyenge egyed | Kulcsa a tulajdonos kulcsa + saját részazonosító. |
| Rekurzív kapcsolat | A tábla idegen kulccsal önmagára hivatkozik (pl. Dolgozó.vezetőID). |

Példa: Vevő 1:N Rendelés, Rendelés N:M Termék → Vevő, Rendelés(…, vevőID FK), Termék, RendeltTétel(rendelésID, termékID, darab, ár).

## 3. Funkcionális függőség, Armstrong-axiómák, kulcsok

**Funkcionális függőség:** X → Y, ha a reláció minden megengedett állapotában bármely két sor, amely X-en megegyezik, Y-on is megegyezik. A szabályt a szakterület jelentése adja, nem egy pillanatnyi adatminta.

**Armstrong-axiómák** (helyesek és teljesek):

| Axióma | Szabály |
|---|---|
| Reflexivitás | Ha Y ⊆ X, akkor X → Y. |
| Bővítés | Ha X → Y, akkor XZ → YZ. |
| Tranzitivitás | Ha X → Y és Y → Z, akkor X → Z. |

**Szuperkulcs:** attribútumhalmaz, amely a reláció összes attribútumát meghatározza.
**Kulcs (kulcsjelölt):** minimális szuperkulcs; egyetlen attribútuma sem hagyható el. Ezek közül egyet választunk elsődleges kulcsnak.

## 4. Normálformák és a normalizálás lépései

| Normálforma | Feltétel |
|---|---|
| 1NF | Minden mező atomi, nincs ismétlődő csoport. |
| 2NF | 1NF, és minden nem prím attribútum teljesen függ minden kulcstól (nincs részleges függés). |
| 3NF | Minden nem triviális X → A esetén X szuperkulcs vagy A prím (nincs tranzitív függés nem prím attribútumra). |
| BCNF | Minden nem triviális X → A esetén X szuperkulcs. |
| 4NF | BCNF, és minden nem triviális többértékű függés bal oldala szuperkulcs. |
| 5NF | Minden összekapcsolási függés a kulcsokból következik. |

**A normalizálás lépései** (cél: a módosítási, beszúrási, törlési anomáliák megszüntetése):

1. Ismétlődő csoportok sorokra bontása → **1NF**.
2. A funkcionális függőségek és a kulcs(ok) meghatározása.
3. A kulcs egy részétől függő attribútumok külön táblába → **2NF**.
4. A tranzitív függések külön táblába → **3NF**.
5. Ha szükséges, BCNF-ig folytatjuk.
6. Ellenőrzés: a felbontás legyen **veszteségmentes** és lehetőleg **függőségmegőrző**.

Példa: T(rendelésID, termékID, vevőID, vevőNév, termékNév, darab, ár), kulcs (rendelésID, termékID) → 2NF: Rendelés(rendelésID, vevőID, vevőNév), Termék(termékID, termékNév), RendeltTétel(rendelésID, termékID, darab, ár) → 3NF: a vevőID → vevőNév miatt Vevő(vevőID, vevőNév) külön.

A gyakorlatban 3NF-ig vagy BCNF-ig normalizálunk.

## 5. PRIMARY KEY, FOREIGN KEY, UNIQUE, INDEX

| Fogalom | Lényeg |
|---|---|
| PRIMARY KEY | A sort egyértelműen azonosító kulcs; egyedi és NOT NULL. Táblánként egy (lehet több oszlopos). |
| FOREIGN KEY | Másik (vagy ugyanazon) tábla kulcsára hivatkozik; csak létező értéket vagy NULL-t vehet fel. Ez a hivatkozási integritás. |
| UNIQUE | Egyediséget ír elő; több is lehet egy táblán. NOT NULL-lal együtt alternatív kulcs. |
| INDEX | Fizikai segéd-adatszerkezet a gyors kereséshez; nem logikai szabály, a lekérdezés eredményét nem változtatja meg. |

A PK, FK, UNIQUE **megszorítás** (logikai szabály), az index **hozzáférési út** (fizikai). Az egyediséget a DBMS jellemzően egyedi indexszel érvényesíti.

## 6. Indexkezelés és a B-fa felépítése

**Indexkezelés:** az index gyorsítja a keresést, rendezést, összekapcsolást, de tárhelyet foglal, és minden beszúrásnál, törlésnél, indexelt oszlop módosításánál karban kell tartani. Ezért a gyakori, szelektív lekérdezések oszlopaira érdemes létrehozni (`CREATE INDEX … ON tábla(oszlop, …)`), az optimalizáló dönti el, használja-e.

**B-fa:** kiegyensúlyozott, többágú keresőfa (d = minimális kulcsszám):

- egy csomópontban legfeljebb 2d kulcs, a gyökér kivételével legalább d;
- k kulcsú belső csomópontnak k + 1 gyereke van, a kulcsok elválasztják a gyerekek tartományait;
- minden levél azonos mélységben van, a magasság O(log n).

**Műveletek:**

- **Keresés:** a gyökértől lefelé, csomópontonként a megfelelő tartományba lépve.
- **Beszúrás:** a levélbe kerül; túlcsorduláskor a csomópont kettéválik, a középső kulcs felmegy a szülőbe. Ez a gyökérig terjedhet, ekkor a fa eggyel magasabb lesz.
- **Törlés:** alulcsorduláskor kulcsot kölcsönöz a testvértől vagy összevonás történik.

Példa (legfeljebb 2 kulcs/csomópont): a 17, 14, 19, 23, 67, 76, 54, 12, 50, 72, 9 beszúrása után:

```mermaid
flowchart TB
    R["23"] --> A["12 | 17"]
    R --> B["67"]
    A --> L1["9"]
    A --> L2["14"]
    A --> L3["19"]
    B --> L4["50 | 54"]
    B --> L5["72 | 76"]
```

Az adatbázisok indexe tipikusan **B+ fa**: az adatbejegyzések (kulcs + sorcím, Oracle-ben ROWID) a levelekben vannak, a levelek láncolva vannak, így a tartománykeresés gyors.

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SPECALK-2022-1 – Relációs adatbázis tervezése](../../SPECALK/SPECALK-01/SPECALK-2022-1_Relacios_adatbazis_tervezese.md)

- Alapfogalmak: adatbázis, DBMS, adatbázisrendszer, adatmodell, absztrakciós szintek.
- A relációs algebra műveleteinek SQL-megfelelői; a sorrend és az ismétlődés kérdése.
- Az 1:1 kapcsolat leképezése részvétel szerint; az általános „beolvasztási” szabály; rekurzív N:M.
- Függőségfajták (triviális, teljes, részleges, tranzitív), kulcsfajták (alternatív, helyettesítő, természetes).
- Levezetett szabályok (egyesítés, felbontás), attribútumlezárt kiszámítása lépésenként, F⁺, minimális fedés.
- Heath-tétel; 3NF-ben lévő, de BCNF-et sértő ellenpélda; denormalizálás.
- Teljes Oracle DDL a példára (CHECK, ON DELETE CASCADE), Oracle-specifikus kulcs- és indexviselkedés (KEEP INDEX, FK-hoz nincs automatikus index, NULL a UNIQUE-ban).
- A B-fa beszúrás lépésenkénti táblázata, kapacitásbecslés; B+ és B\*-fa különbsége; az Oracle-index blokkszerkezete, IOT.
- Indextípusok (bitmap, függvényalapú, reverse key), hozzáférési módok (UNIQUE/RANGE/FULL/FAST FULL SCAN), mikor nem gyorsít az index, oszlopsorrend.
- Gyakori tévedések az előadásanyagban, szóbeli próbakérdések.
