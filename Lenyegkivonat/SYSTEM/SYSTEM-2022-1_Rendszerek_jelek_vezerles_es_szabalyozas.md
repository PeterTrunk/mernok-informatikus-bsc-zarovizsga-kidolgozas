# SYSTEM-2022-1 – Rendszerek, jelek, vezérlés és szabályozás (lényegkivonat)

> Rendszerek jellemzése, leírási módjaik. Jelek osztályozása. Vezérlés és szabályozás. A szabályozási kör felépítése. A szabályozással szemben támasztott követelmények.

## 1. Rendszerek jellemzése

A **rendszer** a vizsgálathoz körülhatárolt, egymással kölcsönhatásban álló elemek együttese; azt vizsgáljuk, milyen **választ** (kimenet) ad egy **gerjesztésre** (bemenet). Az **állapot** a múlt hatását összefoglaló információ; a **paraméter** a modellt jellemző mennyiség (pl. hőkapacitás).

| Szempont | Fogalmak |
|---|---|
| Be- és kimenetek száma | SISO, SIMO, MISO, MIMO |
| Idő | folytonos idejű / diszkrét idejű |
| Memória | **statikus** (a kimenethez elég a pillanatnyi bemenet) / **dinamikus** (van memóriája) |
| Okság | **kauzális** (csak jelen és múlt) / akauzális |
| Linearitás | **lineáris:** érvényes a szuperpozíció ($a u_1 + b u_2 \to a y_1 + b y_2$) / nemlineáris |
| Időeltolás | **időinvariáns** (később indítva ugyanaz az eltolt válasz) / idővariáns |
| Meghatározottság | determinisztikus / sztochasztikus |
| Térbeli eloszlás | koncentrált / elosztott paraméterű |
| Stabilitás | **BIBO-stabil:** korlátos bemenetre korlátos kimenet |

## 2. Leírási módok

- **Fizikai modell**, **matematikai modell**, **hatásvázlat** (blokkok és jelutak).
- **Statikus jelleggörbe:** állandósult kimenet adott állandó bemenethez.
- **Bemenet–kimenet egyenlet:** differenciálegyenlet (folytonos), differenciaegyenlet (diszkrét).
- **Állapottérmodell:** állapotegyenlet + kimeneti egyenlet.
- **Válaszfüggvények:** átmeneti függvény (egységugrás-válasz), súlyfüggvény (impulzusválasz).
- **Átviteli függvény:** $G(s) = Y(s)/U(s)$ zérus kezdeti feltételekkel; **frekvenciafüggvény** $G(j\omega)$.

Példa – fűtött szoba: $C \, \dot T = P - H (T - T_k)$; egyensúlyban (H = 100 W/K, $T_k$ = 10 °C, P = 1200 W) T = 22 °C; átviteli függvény $1/(Cs + H)$.

## 3. Jelek osztályozása

A **jel** információt hordozó mennyiség, időfüggvény.

| Idő | Értékkészlet | Példa |
|---|---|---|
| folytonos | folytonos | analóg hőmérséklet |
| diszkrét | folytonos | mintavételezett, kvantálatlan minták |
| folytonos | diszkrét | be/ki kapcsolt fűtés |
| diszkrét | diszkrét | digitális mérési sorozat |

Műveletek: **mintavételezés** (idő), **kvantálás** (érték), **kódolás**. További szempontok: determinisztikus / sztochasztikus, periodikus / aperiodikus, páros / páratlan, korlátos / korlátlan, belépő jel, abszolút / négyzetesen integrálható.

## 4. Vezérlés és szabályozás

| | Vezérlés | Szabályozás |
|---|---|---|
| Hatáslánc | **nyílt**: a beavatkozást program vagy külső mérés határozza meg, nincs visszacsatolás | **zárt**: a mért kimenetet visszavezetjük, összehasonlítjuk az alapjellel, és az eltérés alapján avatkozunk be (**negatív visszacsatolás**) |
| Példa | időkapcsolós fűtés | szobatermosztát |
| Zavarás (ablaknyitás) | nem kompenzálja | csökkenti a hatását |

Értéktartó (állandó cél, zavarelhárítás) és követő (változó cél) szabályozás.

## 5. A szabályozási kör felépítése

```mermaid
flowchart LR
    R["alapjel r"] --> K(("különbségképző"))
    K -- "e = r − yₘ" --> SZ["szabályozó"]
    SZ --> VB["végrehajtó és<br/>beavatkozó szerv"]
    VB --> SZA["szabályozott szakasz"]
    D["zavarás d"] --> SZA
    SZA --> Y["szabályozott jellemző y"]
    SZA --> E["érzékelő"]
    E -- "ellenőrző jel yₘ (−)" --> K
```

| Elem / jel | Feladat |
|---|---|
| Alapjelképző, **alapjel** r | A kívánt értéket összehasonlítható jellé alakítja. |
| **Érzékelő**, ellenőrző jel yₘ | Méri a szabályozott jellemzőt. |
| **Különbségképző**, rendelkező (hiba)jel e | $e = r - y_m$ |
| **Szabályozó**, végrehajtó jel | A hibajelből a szabályozási törvény szerint parancsot képez. |
| **Végrehajtó és beavatkozó szerv**, módosított jellemző | A parancsot fizikai beavatkozássá alakítja. |
| **Szabályozott szakasz**, szabályozott jellemző y | Az irányított folyamat és kimenete. |
| **Zavaró jellemző** | Külső hatás a folyamatra (és mérési zaj). |

## 6. A szabályozással szemben támasztott követelmények

- **Stabilitás:** a kör a zavarás megszűnése után visszatér az egyensúlyba (aszimptotikus stabilitás); korlátos bemenetre korlátos kimenet (BIBO).
- **Statikus pontosság:** kicsi (vagy nulla) maradó szabályozási eltérés, $e_\infty = r - y_\infty$; jó alapjelkövetés és zavarelhárítás.
- **Dinamikus minőség** (ugrásválaszon): **felfutási idő** (pl. 10–90%), **csúcsidő**, **maximális túllendülés**, **beállási idő** (tartósan a tűréssávban), csillapítás.
- **Robusztusság:** paraméterváltozás és modellbizonytalanság mellett is stabil és megfelelő minőségű.
- Fizikai korlátok: a beavatkozó teljesítménye.

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SYSTEM-2022-1 – Rendszerek, jelek, vezérlés és szabályozás](../../SYSTEM/SYSTEM-01/SYSTEM-2022-1_Rendszerek_jelek_vezerles_es_szabalyozas.md)

- A fűtött szoba példája végig a tételen; bemenet, állapot, kimenet, paraméter táblázata, miért kell kezdőállapot.
- Az osztályozás példái (invertálhatóság, LTI, gyenge stacionaritás); a szobamodell állapottérben.
- Mintavételezés, kvantálás, kódolás; jeltulajdonságok definíciói példákkal.
- Kültéri érzékelős vezérlés; az elemek táblázata a fűtés példájával; miért negatív a visszacsatolás.
- Aszimptotikus és BIBO-stabilitás különbsége; alapjelkövetés és zavarelhárítás kísérlete; ugrásválasz kiértékelése számpéldával (8 perc, 20%, 23 perc); robusztusság és teljesítménykorlát példája.
- Szóbeli feleletvázlat, ellenőrző kérdések.
