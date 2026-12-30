# SYSTEM-2022-6 – Stabilitásvizsgálat, Nyquist, Bode, tartalékok (lényegkivonat)

> Rendszerek stabilitásvizsgálata: általános stabilitási definíciók és kritériumok. Szabályozási körök stabilitásvizsgálata Nyquist- és Bode-diagramokkal. Erősítési- és fázistartalék.

## 1. Általános stabilitási definíciók

- **Ljapunov-stabilitás:** elég kicsi kezdeti eltérésből indítva a rendszer végig az egyensúly előírt közelében marad.
- **Aszimptotikus stabilitás:** emellett idővel vissza is tér az egyensúlyba (a szabályozásban ezt várjuk el). Határeset: csillapítatlan rezgés.
- **Instabilitás:** tetszőlegesen kis eltérésből is eltávolodhat.
- **BIBO (gerjesztés–válasz) stabilitás:** nyugalomból minden korlátos bemenetre korlátos a kimenet. LTI rendszerre szükséges és elégséges:

$$
\int_0^\infty |h(t)|\,dt < \infty
$$

Pl. az ideális integrátor nem BIBO-stabil (egységugrásra $y=t$). LTI rendszernél az aszimptotikus stabilitásból következik a BIBO-stabilitás.

## 2. Stabilitási kritériumok

**Pólusfeltétel:** egy $p=\sigma+j\omega$ pólushoz $e^{\sigma t}$ burkolójú összetevő tartozik.

| Gyökhely | Viselkedés |
|---|---|
| Minden gyök a nyílt bal félsíkon | aszimptotikusan stabil |
| Legalább egy gyök a jobb félsíkon | instabil |
| Egyszeres gyök a képzetes tengelyen | határeset (nem aszimptotikusan stabil) |
| Többszörös gyök a képzetes tengelyen | instabil |

**Zárt kör:** egységnyi negatív visszacsatolásnál, $G_0 = B/A$ hurokátvitellel:

$$
T(s)=\frac{G_0}{1+G_0}=\frac{B(s)}{A(s)+B(s)},\qquad D(s)=A(s)+B(s)\ \text{(karakterisztikus polinom)}
$$

**Algebrai kritériumok:**

- Szükséges: minden együttható pozitív (harmadfoktól nem elégséges).
- **Hurwitz-kritérium:** a Hurwitz-mátrix minden bal felső főminora pozitív. Harmadfokon $D=a_3s^3+a_2s^2+a_1s+a_0$: $a_2 > 0$, $a_2a_1 - a_3a_0 > 0$, $a_0 > 0$.
- **Routh-tábla:** az első oszlop előjelváltásainak száma = jobb félsíkbeli gyökök száma.
- **Gyökhelygörbe:** a zárt köri pólusok útja az erősítés függvényében.

**Példa:** $G_0=K/(s+1)^3$ → $D(s)=s^3+3s^2+3s+(1+K)$ → $3\cdot 3 - (1+K) > 0$ → **stabil, ha $K < 8$**. $K = 8$-nál $D=(s+3)(s^2+3)$, rezgés $\sqrt3$ rad/s-mal.

## 3. Stabilitásvizsgálat Nyquist-diagrammal

A zárt kör nevezője $1+G_0$; ha valamely frekvencián $G_0(j\omega)=-1$, a kör önfenntartó rezgésbe jön → a **$(-1, 0)$ kritikus pont**.

- **Egyszerűsített kritérium** (a felnyitott kör stabil): a zárt kör stabil, ha a $G_0(j\omega)$ görbe **nem kerüli meg** és nem érinti a $-1$ pontot. **Balkéz-szabály:** a negatív valós tengely metszésekor a $-1$ pont a menetirány szerint balra maradjon (a metszés $-1$ és 0 között).
- **Általános kritérium:** $Z_+ = P_+ - N$, ahol $P_+$ a felnyitott kör jobb félsíkbeli pólusainak száma, $N$ a $-1$ körüli nettó (pozitív irányú) körülfordulások száma; stabil, ha $Z_+ = 0$, azaz $N = P_+$.

Példa: $K/(1+j\omega)^3$ a negatív valós tengelyt $\omega=\sqrt3$-nál, $-K/8$-ban metszi: $K = 4$ stabil, $K = 8$ határeset, $K = 12$ instabil.

## 4. Stabilitásvizsgálat Bode-diagrammal

A Nyquist-feltétel megfelelője: egységkör ↔ 0 dB, negatív valós tengely ↔ −180°. Egyszerű (monoton, felnyitva stabil) esetben a zárt kör stabil, ha az amplitúdó előbb csökken 0 dB alá, mint ahogy a fázis eléri a −180°-ot, vagyis **mindkét tartalék pozitív**.

## 5. Erősítési és fázistartalék

**Fázistartalék** (a 0 dB-es metszésnél, $\omega_{gc}$):

$$
\Phi_M=180^\circ+\varphi(\omega_{gc})
$$

Ennyi további fáziskésés vinné a kört a stabilitás határára. A tétel segédlete $\Phi_M > 30^\circ$ értéket ajánl.

**Erősítési tartalék** (a −180°-os metszésnél, $\omega_{pc}$):

$$
G_M=\frac{1}{|G_0(j\omega_{pc})|},\qquad G_{M,\mathrm{dB}}=-20\log_{10}|G_0(j\omega_{pc})|
$$

Ennyiszeresére növelhető az erősítés a határig.

**Példa:** $K = 2\sqrt2$, $G_0=K/(s+1)^3$:

| $\omega$ [rad/s] | Szint | Fázis |
|---|---|---|
| 1 | 0 dB | −135° → $\Phi_M = 45°$ |
| $\sqrt3$ | −9,03 dB | −180° → $G_M ≈ 2{,}83$ (9,03 dB) |

Ellenőrzés: $K \cdot G_M = 8$ = a kritikus erősítés.

```mermaid
flowchart LR
    A["Bode felső görbe:<br/>0 dB-es metszés (ω_gc)"] --> B["lent leolvasott fázis:<br/>Φ_M = 180° + φ"]
    C["Bode alsó görbe:<br/>−180°-os metszés (ω_pc)"] --> D["fent leolvasott szint:<br/>G_M = −(dB-érték)"]
```

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SYSTEM-2022-6 – Szabályozási körök stabilitása](../../SYSTEM/SYSTEM-06/SYSTEM-2022-6_Stabilitasvizsgalat_Nyquist_Bode_es_tartalekok.md)

- Fűtési bevezető példa; a stabilitási fogalmak részletesen, nulla bemeneti stabilitás, BIBO-feltétel indoklása, rejtett instabil módus.
- Jordan-blokk, pólus–zérus kiesés; a zárt kör levezetése lépésenként.
- Hurwitz-mátrix felírása, Routh-tábla a példára, határeset szorzattá alakítása, a gyökhelygörbe pontos számítása.
- Nyquist: miért a −1, rajzolási lépések, a példa táblázata ($K$ = 4, 8, 12).
- Bode: leolvasási lépések mindkét tartalékra, emlékeztető szabály; a teljes leolvasás és visszaellenőrzés, Bode-vázlat kilenc mintaponttal.
- Általános Nyquist-kritérium (kontúr, argumentumelv, $3/(s-1)$ példa), kivételek (integrátor, több metszés, hiányzó metszés).
- Szóbeli próba, rajzpróba, visszakérdezések, holtidő-tartalék ($\tau_{krit} = \Phi_M/\omega_{gc}$).
