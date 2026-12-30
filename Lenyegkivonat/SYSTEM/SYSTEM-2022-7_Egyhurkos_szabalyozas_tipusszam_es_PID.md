# SYSTEM-2022-7 – Egyhurkos szabályozás, típusszám, P, I, D tagok (lényegkivonat)

> Folytonos idejű rendszerek szabályozása: az egyhurkos szabályozási kör elemei, eredő átviteli függvényeinek meghatározása. Szabályozások típusszám szerinti csoportosítása. Az arányos, integráló és deriváló tag szerepe a szabályozóban.

## 1. Az egyhurkos szabályozási kör elemei

```mermaid
flowchart LR
    R["alapjel r"] --> K(("Σ"))
    K -- "e = r − yₘ" --> C["szabályozó C"]
    C -- "u" --> P["végrehajtó, beavatkozó<br/>+ szakasz P"]
    P --> S2(("Σ"))
    D["zavar d"] --> S2
    S2 --> Y["kimenet y"]
    S2 --> M(("Σ"))
    N["mérési zaj n"] --> M
    M -- "yₘ (−)" --> K
```

| Elem / jel | Szerep |
|---|---|
| Alapjel $r$ | előírt érték |
| Összehasonlító | hibajel $e = r - y_m$ |
| Szabályozó $C$ | a hibából végrehajtójelet $u$ képez |
| Végrehajtó és beavatkozó szerv | fizikai beavatkozás |
| Szabályozott szakasz $P$ | kimenete a szabályozott jellemző $y$ |
| Érzékelő (visszacsatolás) | ellenőrzőjel $y_m = y + n$ |
| Zavar $d$, mérési zaj $n$ | külső hatások |

## 2. Eredő átviteli függvények

Egységnyi negatív visszacsatolás, **hurokátvitel** $G_0 = CP$. Az egyenletekből ($E = R - Y - N_m$, $Y = CPE + D$):

$$
(1+G_0)Y=G_0R+D-G_0N_m
$$

| Bemenet → kimenet | Eredő átvitel |
|---|---|
| Alapjel → kimenet | $T = \dfrac{G_0}{1+G_0}$ (komplementer érzékenység) |
| Kimeneti zavar → kimenet | $S = \dfrac{1}{1+G_0}$ (érzékenységi függvény) |
| Mérési zaj → kimenet | $-T$ |
| Alapjel → hibajel | $S$ |
| Bemeneti zavar → kimenet | $PS = \dfrac{P}{1+CP}$ |

$S + T = 1$. Nagy hurokerősítésnél $S$ kicsi: a visszacsatolás csökkenti a zavar és a paraméterváltozás hatását. Visszacsatoló ágban $H$ taggal: $Y/R = CP/(1+CPH)$. Polinomokkal ($G_0 = B/A$): $T = B/(A+B)$, $S = A/(A+B)$.

## 3. Típusszám szerinti csoportosítás

A **típusszám** ($N$) a hurokátvitel **origóbeli pólusainak** (integrátorainak) száma:

$$
G_0(s)=\frac{k_0}{s^N}L(s),\qquad L(0)=1,\qquad k_0=\lim_{s\to0}s^N G_0(s)
$$

Stabil zárt kör maradó hibája a végértéktételből:

$$
e_\infty=\lim_{s\to0}\frac{sR(s)}{1+G_0(s)}
$$

| Típusszám | Ugrás ($1/s$) | Rámpa ($1/s^2$) | Parabola ($1/s^3$) |
|---|---|---|---|
| $N = 0$ | $1/(1+k_0)$ | $\infty$ | $\infty$ |
| $N = 1$ | 0 | $1/k_0$ | $\infty$ |
| $N = 2$ | 0 | 0 | $1/k_0$ |

Szabály: ha a típusszám nagyobb az alapjel fokszámánál, a hiba nulla; egyenlőnél véges; kisebbnél korlátlanul nő. Tipikus párosítás: PTn szakasz + P → 0; PTn + PI/PID → 1; ITn + P → 1; ITn + PI → 2.

## 4. Az arányos, integráló és deriváló tag szerepe

$$
u(t)=K_P e(t)+K_I\int_0^t e(\tau)\,d\tau+K_D\frac{de(t)}{dt},\qquad
C(s)=K_P+\frac{K_I}{s}+K_Ds=K_P\left(1+\frac{1}{T_I s}+T_D s\right)
$$

| Tag | Mire reagál? | Hatása |
|---|---|---|
| **P (arányos)** | a pillanatnyi hibára | Azonnali korrekció; nagyobb $K_P$ → kisebb maradó hiba, gyorsabb, de ronthatja a stabilitást; nulla hibánál nincs beavatkozás → **maradó hiba** (0-s típusnál). |
| **I (integráló)** | a hiba időbeli összegére (területére) | Növeli a típusszámot → **megszünteti a maradó hibát**; nulla hibánál is megtartja a szükséges beavatkozást; lassít, növelheti a túllendülést; telítésnél **windup** (ellenszer: feltételes integrálás). |
| **D (deriváló)** | a hiba változási sebességére | Előre fékez → **csökkenti a túllendülést**, javítja a csillapítást; állandó hibára nem hat, a típusszámot nem emeli; **zajérzékeny** → szűrt alak $K_Ds/(1+T_f s)$, deriválás csak a mért jelből. |

**Példa:** $P(s) = 1/(s+1)$, egységugrás.

- P-szabályozó ($C = 3$): $T = 3/(s+4)$, $e_\infty = 1/4$, $y_\infty = 0{,}75$.
- PI-szabályozó ($C = 3 + 4/s$): $T = (3s+4)/(s+2)^2$, $e_\infty = 0$ (rámpára 1/4).

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SYSTEM-2022-7 – Egyhurkos szabályozás, típusszám és a PID tagjai](../../SYSTEM/SYSTEM-07/SYSTEM-2022-7_Egyhurkos_szabalyozas_tipusszam_es_PID.md)

- Fűtési bevezető kérdés („mi tartja a fűtést 22 °C-on?”), szöveges hatásvázlat, elemek táblázata a fűtés példájával.
- Az eredő átvitelek levezetése lépésenként, az érzékenység értelmezése ($dT/T = S\, dP/P$), $E/R$ és $U/R$, ellenőrzési határesetek.
- Típusszám-példák ($k_0$ kiemelése), tipikus párosítások táblázata, miért az origó számít, a végértéktétel feltételei.
- A maradó hibák levezetése egy sorra (N = 1), pozíciószabályozási szemléltetés, felidézési szabály.
- P, I, D részletes magyarázata (drónpélda, integrátor memóriája, D előfékezése), gyors próba, átváltás $T_I$, $T_D$ és $K_I$, $K_D$ között, szabályozótípusok táblázata, telítés és windup, D-szűrés.
- P és PI számpélda időfüggvényekkel és táblázattal; zavar a szakasz bemenetén (ellenpélda $P = 1/s$), mérőtag a visszacsatolásban, polinomos alak.
- Szóbeli feleletvázlat, önellenőrző kérdések.
