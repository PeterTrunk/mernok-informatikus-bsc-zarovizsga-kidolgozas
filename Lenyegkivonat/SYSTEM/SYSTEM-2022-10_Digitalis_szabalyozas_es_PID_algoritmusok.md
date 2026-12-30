# SYSTEM-2022-10 – Digitális szabályozás, PID-algoritmusok (lényegkivonat)

> Digitális szabályozások: a digitális PID-algoritmus származtatása. A folytonos és diszkrét idejű PID-algoritmus összehasonlítása. A pozíció- és sebességalgoritmus jellemzői. A diszkrét idejű szabályozót tartalmazó szabályozási kör hatásvázlata, a tartószerv fogalma, működésének értelmezése.

## 1. A digitális PID-algoritmus származtatása

Kiindulás a folytonos PID ($u_b$ alapbeállítás, $T_s$ mintaköz, $e[k] = e(kT_s)$):

$$
u(t)=u_b+K_P\left(e(t)+\frac{1}{T_I}\int_0^t e(\xi)\,d\xi+T_D\frac{de(t)}{dt}\right)
$$

- **P:** $P[k] = K_P e[k]$.
- **I:** az integrál **téglalapösszeggel** közelítve (bal végpont): $I[k]=I[k-1]+K_P\frac{T_s}{T_I}e[k-1]$.
- **D:** a derivált **differenciahányadossal**: $D[k]=K_P\frac{T_D}{T_s}\bigl(e[k]-e[k-1]\bigr)$.

Jelölés: $a = T_s/T_I$, $b = T_D/T_s$.

## 2. Pozíció- és sebességalgoritmus

**Pozíció- (helyzet-) algoritmus** – a beavatkozójel **teljes értéke**:

$$
u[k]=u_b+K_P\left(e[k]+a\sum_{i=0}^{k-1}e[i]+b\bigl(e[k]-e[k-1]\bigr)\right)
$$

**Sebesség- (növekményes) algoritmus** – két egymást követő pozícióegyenlet különbsége, a **változás**:

$$
\Delta u[k]=u[k]-u[k-1]=q_0e[k]+q_1e[k-1]+q_2e[k-2]
$$

$$
q_0=K_P(1+b),\qquad q_1=K_P(-1+a-2b),\qquad q_2=K_Pb
$$

| Szempont | Pozícióalgoritmus | Sebességalgoritmus |
|---|---|---|
| Kimenet | teljes kívánt állás $u[k]$ | előjeles változás $\Delta u[k]$ |
| Ki összegez? | a program (az I-rész állapot) | a beavatkozó (pl. léptetőmotor) |
| Tárolás | I-összeg + előző hiba | három utolsó hibaminta |
| Végállás, korlátozás | programmal korlátozható | visszamérés nélkül felütközhet |
| Számítógép-kiesés | a beavatkozó végállásba kerülhet | megmarad az utolsó állás |

Impulzusátviteli függvény:

$$
C(z)=\frac{U(z)}{E(z)}=\frac{q_0+q_1z^{-1}+q_2z^{-2}}{1-z^{-1}}
$$

Példa: $K_P = 2$, $T_s = 1$ s, $T_I = 4$ s, $T_D = 0{,}5$ s ($q_0 = 3$, $q_1 = -3{,}5$, $q_2 = 1$); $e = 2, 2, 1$ → $u = 46\%, 45\%, 43\%$ (40%-ról), $\Delta u = +6, -1, -2$.

## 3. A folytonos és diszkrét PID összehasonlítása

| Szempont | Folytonos PID | Digitális PID |
|---|---|---|
| Idő | minden időpillanatban | csak a $kT_s$ időpontokban számol |
| P | $K_Pe(t)$ | $K_Pe[k]$ |
| I | időintegrál | téglalapösszeg (tárolt állapot) |
| D | pillanatnyi derivált | két minta különbsége / $T_s$ |
| Kimenet | folytonos | ütemenként új érték, tartóval |
| Modell | differenciálegyenlet, $C(s)$ | differenciaegyenlet, $C(z)$ |
| Korlátok | zaj, telítés | + kvantálás, számítási és időzítési késés |

A mintaköz hatása: túl nagy $T_s$ késést és tartalékcsökkenést okoz; kis $T_s$ esetén a folytonos hangolási módszerek (Ziegler–Nichols) is használhatók, de a D-ág zajérzékenyebb. Telítéskor windup-védelem kell.

## 4. A diszkrét szabályozót tartalmazó kör hatásvázlata

```mermaid
flowchart LR
    R["r[k]"] --> S(("Σ"))
    S -- "e[k]" --> PID["digitális PID"]
    PID -- "u[k]" --> DA["D/A + tartó"]
    DA -- "u_h(t)" --> B["beavatkozó"]
    B --> P["szakasz"]
    P -- "y(t)" --> M["mérés"]
    M --> AD["A/D (mintavétel T_s)"]
    AD -- "y_m[k] (−)" --> S
```

Mérés → A/D (mintavétel, kvantálás) → összehasonlítás $e[k] = r[k] - y_m[k]$ → PID-számítás → D/A + tartó → beavatkozó → szakasz → visszacsatolás.

## 5. A tartószerv

A **tartószerv** a diszkrét mintákból a következő frissítésig érvényes, időben folytonos jelet állít elő. A **nulladrendű tartó (ZOH)** az utolsó mintát változatlanul tartja (lépcsős jel):

$$
u_h(t)=u[k],\qquad kT_s\le t<(k+1)T_s
$$

Egy egységnyi minta $T_s$ széles téglalapot ad ($\varepsilon(t)-\varepsilon(t-T_s)$), ezért:

$$
G_{\mathrm{ZOH}}(s)=\frac{1-e^{-sT_s}}{s}
$$

---

## A teljes kidolgozásban ezen felül

A teljes kidolgozás: [SYSTEM-2022-10 – Digitális szabályozás és PID-algoritmusok](../../SYSTEM/SYSTEM-10/SYSTEM-2022-10_Digitalis_szabalyozas_es_PID_algoritmusok.md)

- Fűtési bevezetés, DDC, a hatásvázlat lépései részletesen, a jelölések (kerek és szögletes zárójel).
- ZOH számpéldája, a tényleges szelepállás és a parancs különbsége, az átviteli függvény levezetése, kapcsolat a SYSTEM 9 impulzusmodelljével.
- A P, I, D közelítések indoklása (szorzás és osztás $T_s$-sel), kezdeti feltételek, pszeudokód és a frissítési sorrend.
- A sebességalgoritmus levezetése ágonként (második különbség), ki összegez, ellenőrzés állandó hibával.
- Hatütemes számpélda táblázattal, a 4. ütem magyarázata.
- Impulzusátviteli függvény levezetése, bal és jobb végpontos integrálközelítés összevetése ($q$-k: 3,5; −4; 1).
- Összehasonlítás bővebben, mintaközhatás, zaj és alapjelugrás, telítés, elveszett parancs; szóbeli felelet, önellenőrzés.
