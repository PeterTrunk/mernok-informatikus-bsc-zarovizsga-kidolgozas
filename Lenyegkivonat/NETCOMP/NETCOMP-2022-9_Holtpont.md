# NETCOMP-2022-9 – A holtpont (lényegkivonat)

> Ismertesse mi az a holtpont, milyen feltételei vannak a kialakulásának, milyen problémákat eredményez. Ismertesse a probléma megoldásának különböző megoldásait!

## 1. Mi a holtpont?

**Definíció:** folyamatok egy *H* halmaza holtpontban van, ha *H* minden folyamata olyan **eseményre vár** (többnyire erőforrás elengedésére), amelyet **csak egy másik *H*-beli folyamat** tudna előidézni. Külső beavatkozás nélkül egyik sem halad tovább.

Erőforrás-használat: **kérés → használat → elengedés**. Erőforrás lehet elvehető (CPU, memória) vagy nem elvehető (nyomtató, zár), egy- vagy többpéldányos.

**Példa:** P1 lefoglalja A-t, majd B-t kér; P2 lefoglalja B-t, majd A-t kér. Ha a két első lépés átlapolódik, mindkettő a másikra vár.

```mermaid
sequenceDiagram
    participant P1
    participant A as A zár
    participant B as B zár
    participant P2
    P1->>A: lefoglal(A)
    P2->>B: lefoglal(B)
    P1->>B: lefoglal(B) – vár
    P2->>A: lefoglal(A) – vár
    Note over P1,P2: HOLTPONT
```

## 2. A kialakulás feltételei (Coffman, 1971)

Mind a négynek **egyszerre** teljesülnie kell (szükséges feltételek):

| # | Feltétel | Jelentés |
|---|---|---|
| 1 | **Kölcsönös kizárás** | Az erőforrást egyszerre csak egy folyamat használhatja. |
| 2 | **Foglalva várakozás** | Egy folyamat erőforrást tart, miközben másikra vár. |
| 3 | **Megszakíthatatlanság** | Az erőforrást nem lehet elvenni, csak a birtokos engedheti el. |
| 4 | **Körkörös várakozás** | Zárt lánc, amelyben mindenki a következő által tartott erőforrásra vár. |

**Erőforrás-foglalási gráf:** folyamat (kör) és erőforrás (négyzet) csúcsok; erőforrás → folyamat: birtokolja; folyamat → erőforrás: kéri. **Egypéldányos** erőforrásoknál a kör szükséges és elégséges a holtponthoz; **többpéldányosnál** csak szükséges.

```mermaid
flowchart LR
    P1((P1)) -. "kéri" .-> R2["R2"]
    R2 -- "birtokolja" --> P2((P2))
    P2 -. "kéri" .-> R1["R1"]
    R1 -- "birtokolja" --> P1
```

## 3. Milyen problémákat okoz?

- Az érintett folyamatok **soha nem fejeződnek be**, a szolgáltatásuk kiesik.
- A lefoglalt erőforrások **használatlanul** állnak, mások elől elzárva.
- **Továbbterjed:** aki ezekre vár, szintén elakad; súlyos esetben teljes leállás.
- **Külső beavatkozás** kell (leállítás, erőforrás-elvétel, újraindítás) → munka- és adatvesztés.
- Ütemezésfüggő, ezért **nehéz reprodukálni**.

Rokon jelenségek: **livelock** (aktívak, de nem haladnak), **éheztetés** (mások haladnak, egy folyamat tartósan nem jut sorra).

## 4. Megoldások

| Stratégia | Lényeg |
|---|---|
| **Strucc algoritmus** | Figyelmen kívül hagyjuk; ha ritka és a kezelés drága, ez olcsóbb (általános célú OS-ek). |
| **Észlelés és helyreállítás** | Hagyjuk kialakulni, időnként felismerjük, majd feloldjuk. |
| **Megelőzés** | Tervezéskor egy Coffman-feltételt kiiktatunk → strukturálisan lehetetlen. |
| **Elkerülés** | Minden kérésnél ellenőrizzük, hogy biztonságos állapotban maradunk-e (bankár algoritmus). |

### Észlelés és helyreállítás

- Egypéldányos erőforrásoknál: kör keresése a **várakozási gráfban**.
- Többpéldányosnál: **detektáló algoritmus** (`Szabad`, `Foglal`, `Kér` mátrixok): keress olyan folyamatot, amelynek a pillanatnyi kérése kielégíthető a szabad készletből; tegyük fel, hogy lefut, és adja vissza a foglalását a készletbe; ismételd. Akit nem sikerül „lefuttatni”, holtpontban van.
- **Helyreállítás:** erőforrás elvétele, visszagörgetés mentési pontra, folyamatok leállítása (mind vagy egyenként, áldozatválasztással). Pl. adatbázis-kezelők.

### Megelőzés

| Kiiktatott feltétel | Módszer | Ár |
|---|---|---|
| Kölcsönös kizárás | Megosztható erőforrás, spooling (nyomtatódémon) | Nem mindig lehetséges |
| Foglalva várakozás | Induláskor egyszerre kér mindent, vagy új kérés előtt mindent elenged | Előre kell tudni; rossz kihasználtság |
| Megszakíthatatlanság | Ha nem kapja meg, amit kér, elveszik tőle a meglévőt | Csak menthető állapotú erőforrásnál |
| Körkörös várakozás | **Globális sorszámozás:** csak növekvő sorrendben lehet kérni | Nehéz mindenkinek jó sorrendet találni |

### Elkerülés – bankár algoritmus (Dijkstra)

Ismerni kell minden folyamat **maximális igényét**. Egy állapot **biztonságos**, ha van olyan sorrend, amelyben mindenki megkaphatja a maximumáig hiányzó erőforrást, lefuthat és visszaadhat mindent. A rendszer egy kérést csak akkor teljesít, ha utána is biztonságos állapotban marad; különben a kérő vár. **Nem biztonságos állapot ≠ holtpont**, csak a garancia hiánya.

Példa (10 egység): A 1/6, B 1/5, C 2/4, D 4/7, szabad 2 → biztonságos (C, D, A, B). Ha B még 1-et kérne, a szabad 1 lenne, és senki maradék igénye nem fér bele → nem biztonságos, B vár.

Korlátok: a maximumot ritkán ismerjük, a folyamatok és erőforrások száma változik, minden kérésnél számolni kell, óvatos.

| Stratégia | Előzetes információ | Kihasználtság | Hol? |
|---|---|---|---|
| Strucc | nem | jó | általános OS |
| Észlelés | nem | jó | adatbázisok, kötegelt rendszerek |
| Megelőzés | sorszámozás | gyakran rossz | kernelzárak, beágyazott |
| Elkerülés | maximális igény | közepes | speciális rendszerek |

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [NETCOMP-2022-9 – A holtpont: feltételei, következményei és kezelése](../../NETCOMP/NETCOMP-09/NETCOMP-2022-9_Holtpont.md)

- Erőforrás-fajták táblázata; az előadás memória–nyomtató példája és értelmezése.
- A Coffman-feltételek alkalmazása a példára, kommunikációs holtpont; többpéldányos gráf kör mellett holtpont nélkül; Tanenbaum A–B–C ütemezési példája.
- Rokon jelenségek táblázata; a strucc algoritmus mérlegelése, Linux lockdep.
- Mikor futtassuk az észlelést; detektáló algoritmus pszeudokóddal, komplexitással és Silberschatz-számpéldával; áldozatválasztási szempontok, PostgreSQL.
- A sorszámozás helyességének bizonyítása, az előadás sorszámozási példája.
- Bankár algoritmus folyamatábrája, a biztonsági vizsgálat lépései, észlelés és elkerülés különbsége, többerőforrású példa (P1, P4, P0 kérései); erőforrás-pályagörbék.
- Összehasonlító táblázat részletesen; étkező filozófusok, termelő–fogyasztó, alvó borbély; gyakori tévedések; szóbeli próba a négy stratégiával.
