# NETCOMP-2022-10 – Processzusok kommunikációja, kölcsönös kizárás és szinkronizáció

> Ismertesse a processzusok kommunikációjára használható módszereket. Ismertesse a problémákat, pl. kölcsönös kizárás és megoldásokat.

**Első olvasásra (20 perc)** kövesd végig a nyomtatási sor példáját az 1–3. részben, majd az 5–8. részben figyeld meg, mitől vár a fogyasztó és mi védi a közös tárolót. A 12. rész táblázatából próbálj fejből eszközt választani. Az algoritmusok részleteit a második körben vezesd le.

**A felelet váza**

1. az IPC három feladata;
2. a kommunikáció két modellje (osztott memória, üzenetküldés) és a konkrét eszközök;
3. **versenyhelyzet**, kritikus szakasz, a jó megoldás négy feltétele;
4. a kölcsönös kizárás kísérletei és a **tevékeny várakozás** költsége
   - megszakítások tiltása,
   - zárolásváltozó,
   - szigorú váltogatás,
   - Peterson,
   - TSL/CAS;
5. **alvás–ébresztés**, az elveszett ébresztés;
6. **szemafor**, **mutex**, **monitor**, **üzenetküldés**;
7. prioritásinverzió;
8. klasszikus problémák: gyártó–fogyasztó, étkező filozófusok, olvasók–írók, alvó borbély;
9. összehasonlítás.

## 1. Mire kell a processzusok közötti kommunikáció?

Az együttműködő processzusoknak gyakran **adatot kell cserélniük**. Az `ls | sort | head` parancssorban például az egyik program kimenete a következő bemenete. Egy nyomtatási sorban az alkalmazás átad egy feladatot, a beküldőknek ütközés nélkül kell helyet foglalniuk, a nyomtató pedig csak kész feladatot vehet át. Ez az IPC (*Inter-Process Communication*) három feladata.

| Feladat | Kérdés | Példa |
|---|---|---|
| **1. Információcsere** | Hogyan juttat el egy processzus adatot egy másiknak? | csővezeték, üzenet, osztott memória |
| **2. Erőforrás-megosztás** | Hogyan kerüljük el az ütköző hozzáférést? | kölcsönös kizárással védjük a következő szabad rekesz lefoglalását |
| **3. Szinkronizáció** (sorrend) | Hogyan várja meg az egyik a másikat? | ha A adatot állít elő és B kinyomtatja, B-nek meg kell várnia A-t |

**Szálaknál** az 1. feladat egyszerű, mert közös a címtér. A 2. és a 3. viszont **ugyanúgy** érvényes, sőt a közös memória miatt még élesebb.

## 2. A kommunikáció módszerei

### 2.1 Két alapmodell

```mermaid
flowchart TB
    subgraph SM["Osztott memória"]
        direction TB
        A2["Processzus A"] -- "ír" --> S2["Közös memóriaterület<br/>(mindkét címtérbe leképezve)"]
        S2 -- "olvas" --> B2["Processzus B"]
    end
    subgraph MP["Üzenetküldés"]
        direction TB
        A1["Processzus A"] -- "send(m)" --> K1["Kernel:<br/>üzenetsor / csatorna"]
        K1 -- "receive(m)" --> B1["Processzus B"]
    end
```

| | **Osztott memória** | **Üzenetküldés** |
|---|---|---|
| Működés | Az operációs rendszer közös területet képez le a folyamatok címterébe. Utána memóriaműveletekkel érhetik el. | A küldő és a fogadó egy csatorna műveleteit használja. Az ábra egy kernel által kezelt sort mutat. |
| Költség | A közös terület eléréséhez általában nem kell adatonként rendszerhívás vagy másolat. A szinkronizációnak van költsége. | A sorba állítás, másolás és rendszerhívás költsége a megvalósítástól függ. |
| Szinkronizáció | Az ütköző hozzáféréseket össze kell hangolni, például közös zárral. | A blokkoló fogadás megvárja az adatot. Több küldőnél a beérkezési sorrend továbbra is okozhat versenyhelyzetet. |
| Hatókör | tipikusan egy gép közös memóriája | helyben vagy gépek között is |
| Mikor jó? | nagy adatmennyiség, nagy sebesség (videó, adatbázis-puffer) | kisebb üzenetek, laza csatolás, elosztott rendszer, mikroszolgáltatás |

### 2.2 Az üzenetküldés tervezési kérdései

**Címzés:**

- **Direkt:**
  - szimmetrikus címzésnél A a `send(B, üzenet)`, B a `receive(A, &üzenet)` műveletet hívja. Aszimmetrikus változatban a fogadó bármely feladótól átvehet üzenetet,
  - a közvetlen kapcsolat két folyamatot köt össze.
- **Indirekt, postaládán át:**
  - `send(M, üzenet)` és `receive(M, &üzenet)`,
  - az **M postaláda** (*mailbox*) önállóan címezhető. Tárolókapacitását a megvalósítás szabja meg.
  - **több** processzus is használhatja, és nem kell ismerniük egymás azonosítóját.

**Blokkolás.** Külön kérdés, mire vár a küldő és mire a fogadó. A blokkoló küldés befejezési feltételét a használt csatorna szabja meg.

| Küldés | Fogadás | Neve, jellemzője |
|---|---|---|
| blokkoló | blokkoló | Az előadás modelljében mindkettő vár, amíg az üzenet teljesen át nem ért. Ezt **randevúnak** hívják, puffer nem kell hozzá. Valós, pufferelt sornál a blokkoló küldés már a sorba helyezéssel befejeződhet, ott nincs randevú. |
| nem blokkoló | blokkoló | A küldő azonnal visszakapja a vezérlést, a fogadó megvárja az üzenetet. |
| blokkoló | nem blokkoló | A küldő tele sornál várhat helyre, a fogadó üres sornál azonnal visszatér. |
| nem blokkoló | nem blokkoló | Senki nem vár. A fogadó üzenetet vagy „nincs semmi” választ kap. |

**Pufferelés.** Nulla kapacitásnál nincs tárolóhely. Korlátos sor megtelésekor a blokkoló küldő vár, a nem blokkoló művelet sikertelenséget jelezhet. Elvben korlátlan sornál a helyhiány nem akadály. Az átvétel és a feldolgozás befejezése két külön esemény.

**Megbízhatóság hálózaton:**

- ha a szolgáltatás megbízható kézbesítést igényel, az elveszett üzenet kezelésére nyugtázás és újraküldés használható,
- ha a nyugta vész el, az újraküldés másodpéldányt okozhat. Azonosítóval és a már feldolgozott kérések nyilvántartásával elkerülhető a kétszeri végrehajtás,
- kell **hitelesítés** is: valóban a fájlszerverrel beszélünk-e?

### 2.3 Konkrét IPC-eszközök

| Eszköz | Modell | Jellemző | Példa |
|---|---|---|---|
| **Névtelen csővezeték** (*pipe*) | bájtfolyam | Linuxon egyirányú, kernelpufferrel. A két véghez fájlleíró kell, amelyet tipikusan örökölnek, de át is adhatnak. | `ls \| sort`, `pipe()` |
| **Nevesített cső** (*FIFO*) | üzenet (bájtfolyam) | mint a pipe, de a fájlrendszerben van neve, így **független** processzusok is elérik | `mkfifo` |
| **Jelzés** (*signal*) | értesítés | A címzett az alapértelmezett műveletet követheti, kezelőt futtathat vagy bizonyos jelzéseket figyelmen kívül hagyhat. A `sigqueue` értéket is küldhet. | SIGTERM, SIGCHLD, SIGINT |
| **Üzenetsor** (*message queue*) | üzenet | üzenethatárokat megőrző, típusozott vagy prioritásos postaláda | System V `msgsnd`, POSIX `mq_send` |
| **Osztott memória** | osztott memória | nagy adatmennyiségnél előnyös lehet, az ütköző hozzáféréseket rendezni kell | `shmget`/`shmat`, `shm_open` + `mmap` |
| **Memóriába leképezett fájl** | osztott memória | egy fájl tartalma több processzus címterében | `mmap(MAP_SHARED)` |
| **Socket** | csatorna | TCP-n bájtfolyam, UDP-n külön datagramok. Helyben UNIX-domain socket is használható. | kliens–szerver, adatbázis-kapcsolat |
| **Távoli eljáráshívás** (RPC) | üzenet | a hálózati üzenetküldést függvényhívásnak álcázza | gRPC, D-Bus |
| **Fájl** | osztott tároló | tartós adatcsere, a párhuzamos módosítást például zárolással lehet védeni | nyomtatási sor (spool-könyvtár) |
| **Szemafor, mutex** | szinkronizáció | hozzáférést vagy sorrendet szabályoz, a hasznos adat külön jut el a címzetthez | lásd 6–7. fejezet |

**Melyiket választanám?** A csövön elküldött két név akár egyetlen olvasásban érkezik meg. A vevő például sorvégek alapján választja szét őket. Üzenetsorban egy név egy üzenet lehet. Nagy képfájlnál a folyamatok megoszthatják a képet, és csak a kész állapotot jelzik szemaforral.

## 3. A fő probléma: versenyhelyzet

**Versenyhelyzet** (*race condition*) akkor áll fenn, ha a program helyessége a párhuzamos események véletlenszerű sorrendjétől vagy időzítésétől függ. Gyakori esete a közös adaton végzett összehangolatlan olvasás és írás.

- Ez a hiba **időzítésfüggő**. A tesztek többsége hibátlan, csak néha jön elő, ezért nagyon nehéz megtalálni.
- Az IPC-előadás 48. PDF-oldalának hibajelzős példája közös változóval működik. Mai Linuxon az `errno` szálanként külön tárolódik, ezért egy másik szál rendszerhívása nem írja felül. Saját közös `utolsoHiba` mezőnél viszont előállhat a dián látható hiba.

**Példa két szállal.** A `count++` műveletet az alábbi modellben három lépésre bontjuk. A szál beolvassa a közös értéket, a saját másolatát növeli, majd visszaírja. Kezdetben `count = 5`.

```mermaid
sequenceDiagram
    participant T1 as 1. szál
    participant M as count (memória)
    participant T2 as 2. szál
    T1->>M: betölt: r1 = 5
    Note over T1: lejár az időszelete
    T2->>M: betölt: r2 = 5
    T2->>M: visszaír: count = 6
    Note over T1: újra fut
    T1->>M: visszaír: count = 6
    Note over M: 7 helyett 6: egy növelés elveszett
```

Ebben az egyszerű, sorrendtartó modellben az eredmény **6 vagy 7**. Ha mindkét szál 5-öt olvas, mindkettő 6-ot ír. Ha a második már a 6-ot olvassa, 7-et ír. Ez szemléltető modell, C-ben egy nem atomi változón fennálló adatverseny viselkedése nem definiált.

**Példa a nyomtatási sorral**

- A nyomtatandó fájlok neveit egy közös könyvtár rekeszeibe írják. Az `in` változó a következő szabad rekeszt mutatja.
- A kiolvassa, hogy in = 7, de mielőtt beírná a fájlnevet, elveszik tőle a CPU-t.
- B is 7-et olvas, beírja a fájlnevét a 7. rekeszbe, és in-t 8-ra állítja.
- A folytatja, és **felülírja** a 7. rekeszt. **B fájlja soha nem nyomtatódik ki.**

### 3.1 Kritikus szakasz és kölcsönös kizárás

- A **kritikus szakasz** az összetartozó műveletek azon sora, amelyet az ugyanazt az erőforrást érintő, ütköző műveletekkel szemben védeni kell.
- A **kölcsönös kizárás** (*mutual exclusion*) egyszerre legfeljebb egy résztvevőt enged az azonos zárral védett szakaszba. A nyomtatási sorban a szabad index olvasásától az új index közzétételéig együtt kell védeni a lépéseket. Csak az utolsó értékadás zárolása már késő.

**A jó megoldás négy feltétele az előadás alapján**

1. **Kölcsönös kizárás:** két processzus soha nem lehet egyszerre a kritikus szakaszában.
2. **Nincs feltevés** a processzusok **sebességéről** vagy a **CPU-k számáról**.
3. **Haladás.** Ha a szakasz szabad és van jelentkező, a belépésről szóló döntés nem halasztható vég nélkül. Aki nem akar belépni, nem tarthatja fel a kérőket.
4. **Éhezésmentesség.** Egy kérő se várjon örökké. Az erősebb **korlátos várakozás** azt is megszabja, hányszor előzhetik meg, miután jelezte a belépési szándékát. Feltesszük, hogy a résztvevők kapnak futási időt és a bent lévő kilép.

```mermaid
sequenceDiagram
    participant A as Processzus A
    participant CS as Kritikus szakasz
    participant B as Processzus B
    A->>CS: belép (T1)
    B->>CS: belépne (T2)
    Note over B: blokkolódik vagy vár
    A->>CS: kilép (T3)
    CS-->>B: B beléphet
    B->>CS: belép (T3)
    B->>CS: kilép (T4)
```

## 4. Kölcsönös kizárás és tevékeny várakozás

A **tevékeny várakozás** (*busy waiting*) során a kérő ciklusban ellenőrzi, beléphet-e. Ez CPU-időt foglal. A megszakítások tiltása ettől eltérő, korlátozott hatókörű megoldás.

A következő C-szerű részletek **pszeudokódok**. Az egyes megosztott olvasásokat és írásokat oszthatatlannak, sorrendjüket szekvenciálisan konzisztensnek vesszük. A kétoszlopos példák bal és jobb oldalát külön résztvevő hajtja végre.

### 4.1 Megszakítások tiltása

- A kernel rövid, nem blokkoló szakaszban letilthatja a helyi maszkolható megszakításokat, majd visszaállítja a korábbi állapotot.
- Egy magon az így kizárt megszakításkezelő nem léphet be közben. Más végrehajtási utakat, például az önkéntes ütemezést is figyelembe kell venni.
- **Problémák:**
  - **felhasználói processzus kezébe** nem adható: ha nem engedélyezi vissza, a rendszer megáll,
  - **több CPU-n nem működik**, mert a tiltás csak a saját magra vonatkozik, a többi mag tovább fut.
- **A kernelben** rövid szakaszokra egy CPU-n használják.

### 4.2 Zárolásváltozó (hibás)

```c
while (lock == 1) ;   /* vár, amíg foglalt */
lock = 1;             /* lefoglalja */
critical();
lock = 0;
```

**Hibás:** a vizsgálat és a beállítás **két külön lépés**.

1. A látja, hogy lock = 0, de mielőtt 1-re állítaná, elveszik tőle a CPU-t.
2. B is 0-t lát, beállítja 1-re, és belép.
3. A folytatja, és ő is belép: **mindkettő a kritikus szakaszban**.

Az sem segít, ha beállítás előtt még egyszer ellenőrizzük. A váltás bármikor bekövetkezhet. A hiba itt csak **áttevődik** a zárolásváltozóra, amely maga is közös adat.

### 4.3 Szigorú váltogatás

```c
/* 0. processzus */                    /* 1. processzus */
while (TRUE) {                         while (TRUE) {
    while (turn != 0) ;                    while (turn != 1) ;
    critical();                            critical();
    turn = 1;                              turn = 0;
    noncritical();                         noncritical();
}                                      }
```

- A kölcsönös kizárás **teljesül**.
- A **3. feltételt sérti:** a két processzus csak **szigorúan felváltva** léphet be.
  - Ha a 0. gyors, és újra be akarna lépni, miközben az 1. a hosszú nem kritikus részében van, a 0. várni kényszerül.
  - Tehát egy kritikus szakaszon **kívül** lévő processzus blokkol egy másikat.
- Tevékeny várakozás, így CPU-t pazarol.

### 4.4 Peterson megoldása (1981)

Két résztvevőre, a fenti memóriamodellben. Kezdetben mindkét `interested` hamis. A `turn` itt annak a sorszáma, aki egyidejű igény esetén **vállalja a várakozást**.

```c
#define N 2
int turn;                 /* ki engedett utoljára */
int interested[N];        /* ki akar belépni */

void enter_region(int process) {
    int other = 1 - process;
    interested[process] = TRUE;     /* 1. jelzem, hogy belépnék */
    turn = process;                 /* 2. udvariasan átengedem a másikat */
    while (turn == process && interested[other] == TRUE) ;   /* várok */
}

void leave_region(int process) {
    interested[process] = FALSE;
}
```

**Miért működik?**

- Ha csak az egyik akar belépni, a másik `interested` értéke hamis, ezért azonnal belép.
- Ha mindkét jelző igaz, a `turn` utolsó írója vár. Ha előbb 0, majd 1 írta a saját számát, akkor `turn == 1`. A 0. beléphet, az 1. a 0. jelzőjének törléséig vár.
- A **sorrend lényeges:** előbb az `interested`, aztán a `turn`.

| Algoritmus (2 processzus) | Kölcsönös kizárás | Haladás | Megjegyzés |
|---|---|---|---|
| Zárolásváltozó | **sérül** | – | az ellenőrzés és a beállítás között váltás jöhet |
| Szigorú váltogatás | teljesül | **sérül** | csak szigorúan felváltva léphetnek be |
| Peterson | teljesül | teljesül | tevékeny várakozás, csak két processzusra |
| Peterson, felcserélt sorrenddel (előbb `turn`, aztán `interested`) | **sérül** | – | a két sor sorrendje nem mindegy |
| TSL-alapú zár | teljesül | teljesül | tevékeny várakozás, hardver kell |

*Ellenpélda a felcserélt sorrendre.* A 0. beírja a 0-t a `turn` változóba, majd megáll a jelző beállítása előtt. Az 1. beírja az 1-et, beállítja saját jelzőjét, és a másik hamis jelzője miatt belép. Most a 0. is beállítja a jelzőjét. Mivel `turn` már 1, a 0. is beléphet.

A fordító és a processzor által megengedett átrendezések miatt valódi kódban a sima közös `int` változók nem elegendők. A modell követéséhez például C11-ben szekvenciálisan konzisztens atomi változók használhatók. Alkalmazásban általában kész szinkronizációs eszközt választunk.

### 4.5 Hardveres atomi utasítások

- **TSL** (*Test and Set Lock*): `TSL RX, LOCK`.
  - **Egyetlen, oszthatatlan** lépésben beolvassa a LOCK tartalmát az RX regiszterbe, és nem nulla értéket ír a LOCK-ba.
  - Másik résztvevő nem ékelhet be módosítást ugyanazon a záron az olvasás és az írás közé. Az egész memóriasín zárolása nem követelmény.

```text
enter_region:
    TSL  REGISTER, LOCK     | a régi érték a regiszterbe, LOCK := 1 (atomi)
    CMP  REGISTER, #0       | 0 volt?
    JNE  enter_region       | nem: valaki bent van, újrapróbálja
    RET                     | igen: beléphet
leave_region:
    MOVE LOCK, #0           | LOCK := 0
    RET
```

- x86-on a memóriát érintő **XCHG** utasítás atomi cserét végez.
- **CAS** (*Compare-and-Swap*, x86-on megosztott memóriához például `LOCK CMPXCHG`) a várt értékkel hasonlítja össze a régit, és csak egyezéskor írja be az újat. Zármentes adatszerkezetekhez is használható.
- Az ismételt atomi foglalási kísérletből **spinlock** építhető. A zár megszerzésének és elengedésének a védett adat láthatóságát is biztosítania kell. Az egyszerű TSL-zár önmagában nem korlátozza az előzések számát.

### 4.6 A tevékeny várakozás hátrányai

- **CPU-pazarlás:** a várakozó processzus semmi hasznosat nem csinál, csak pörög.
- **Fordított prioritás** (*priority inversion*), egy CPU-n, prioritásos ütemezéssel:
  1. L (alacsony prioritású) bent van a kritikus szakaszban,
  2. ekkor H (magas prioritású) futásra kész lesz, és **tevékenyen várakozik** a belépésre,
  3. az ütemező mindig H-t futtatja, mert magasabb a prioritása,
  4. így L soha nem kap CPU-t, nem tud kilépni, és **H örökké pörög**.
- A spinlock ezért csak **nagyon rövid** kritikus szakaszokhoz és **több CPU** esetén jó: például a kernelben, ahol a zár néhány utasításig foglalt. Hosszabb várakozásnál jobb **elaltatni** a processzust.

## 5. Alvás és ébresztés (sleep–wakeup)

A tevékeny várakozás helyett a processzus **blokkolódik**. A következő modellben a két hívás elvi művelet. A `sleep()` itt ébresztésre vár, nem időzített szünetet jelent.

- a `sleep()` hívással elalszik, nem kap CPU-t,
- egy másik processzus a `wakeup(p)` hívással **futásra késszé** teszi.

**Gyártó–fogyasztó** (korlátos tároló) probléma:

- a **gyártó** elemeket tesz egy *N* méretű tárolóba, a **fogyasztó** kiveszi őket,
- a gyártó elalszik, ha a tároló **tele** van, a fogyasztó, ha **üres**,
- egymást a `count` változó alapján ébresztik.

```c
#define N 100
int count = 0;

void producer(void) {                       void consumer(void) {
    while (TRUE) {                              while (TRUE) {
        item = produce_item();                      if (count == 0) sleep();
        if (count == N) sleep();                    item = remove_item();
        insert_item(item);                          count = count - 1;
        count = count + 1;                          if (count == N - 1) wakeup(producer);
        if (count == 1) wakeup(consumer);           consume_item(item);
    }                                           }
}                                           }
```

**Hibás.** Az üresség vizsgálata és a várakozás megkezdése között rés van. Az ébresztés ebben a résben **elveszhet** (*lost wakeup*), még akkor is, ha a számláló minden egyes művelete atomi. A védetlen számlálófrissítés külön hibaforrás.

```mermaid
sequenceDiagram
    participant C as Fogyasztó
    participant B as count
    participant P as Gyártó
    C->>B: kiolvassa: count == 0
    Note over C: elveszik tőle a CPU-t,<br/>MIELŐTT elaludna
    P->>B: betesz egy elemet, count = 1
    P->>C: wakeup(fogyasztó): ELVÉSZ,<br/>mert C még nem alszik
    Note over C: folytatja: sleep(), elalszik
    Note over P: feltölti a tárolót, count == N,<br/>sleep(): ő is elalszik
    Note over C,P: mindketten örökké alszanak
```

A megoldás egyik módja a jelzés megőrzése szemaforral. Másik lehetőség a feltétel vizsgálata zárral, majd a zár elengedése és a várakozás megkezdése egyetlen összehangolt műveletben.

## 6. Szemafor (Dijkstra, 1965)

A **szemafor** engedélyeket számláló szinkronizációs eszköz. Az előadás megfogalmazásában egész változó, amely az **elmentett ébresztések** számát tárolja, így az ébresztés nem vész el. Az előadás blokkoló modelljében a számláló a még felhasználható engedélyek számát tárolja. A két alapművelet az engedélyek foglalását és kiadását oszthatatlanul kezeli.

- **down** (Dijkstra jelölésével **P**; *wait*):
  - ha az érték > 0, csökkenti, és a processzus megy tovább,
  - ha az érték 0, a processzus **elalszik** a szemaforon (a down még nem fejeződik be).
- **up** (**V**; *signal*):
  - ha nincs várakozó, egy új engedélyt ad a számlálóhoz,
  - a rajz közvetlen átadásos modelljében várakozó esetén egy résztvevő kapja az engedélyt, ezért a szabad engedélyek száma nulla marad.
  - Az `up` nem vár szabad engedélyre.
- A megvalósításnak a várakozó sorba vételét is össze kell hangolnia az ébresztéssel. Ehhez például atomi műveleteket és operációs rendszerbeli várakozási sort használhat.

```mermaid
flowchart TB
    subgraph UP["up(S)"]
        direction TB
        U1{"Alszik valaki<br/>S-en?"} -- igen --> U2["egyet felébreszt:<br/>az ő downja befejeződik"]
        U1 -- nem --> U3["S = S + 1"]
    end
    subgraph DOWN["down(S)"]
        direction TB
        D1{"S > 0?"} -- igen --> D2["S = S − 1,<br/>tovább"]
        D1 -- nem --> D3["a processzus a szemafor<br/>várakozási sorába kerül,<br/>elalszik"]
    end
```

**A szemafor háromféle használata:**

| Használat | Kezdőérték | Minta |
|---|---|---|
| **Kölcsönös kizárás** bináris szemaforral | 1 | `down(mutex); kritikus szakasz; up(mutex);` |
| **Sorrend kikényszerítése** (A után B) | 0 | Pi: `A; up(s);` · Pj: `down(s); B;` |
| **Erőforrás-számlálás** (*n* példány) | *n* | `down(s)` foglal, `up(s)` felszabadít |

### 6.1 Gyártó–fogyasztó szemaforral

Három szemaforral dolgozunk. Az `empty` és a `full` a még **le nem foglalt** helyekre, illetve átvehető elemekre ad engedélyt. A `mutex` nevű szemafort itt zárként használjuk.

- `empty` = N: az üres rekeszek száma,
- `full` = 0: a teli rekeszek száma,
- `mutex` = 1: a tárolóhoz egyszerre csak egy fér hozzá.

```c
semaphore mutex = 1, empty = N, full = 0;

void producer(void) {                       void consumer(void) {
    while (TRUE) {                              while (TRUE) {
        item = produce_item();                      down(&full);    /* van-e teli rekesz */
        down(&empty);   /* van-e üres rekesz */     down(&mutex);
        down(&mutex);   /* belépés */               item = remove_item();
        insert_item(item);                          up(&mutex);
        up(&mutex);     /* kilépés */               up(&empty);     /* eggyel több üres */
        up(&full);      /* eggyel több teli */      consume_item(item);
    }                                           }
}                                           }
```

- Az `empty` és a `full` **szinkronizál**: a gyártó tele tárolónál, a fogyasztó üresnél vár. A `mutex` **kölcsönösen kizár**.
- **Miért előbb a helyet foglaljuk?** Legyen egyetlen rekesz, benne egy elem. Ha a gyártó előbb a `mutex`-et fogja meg, majd `empty`-re vár, a fogyasztó lefoglalhatja ugyan a `full` engedélyt, de a tárolóhoz már nem fér hozzá. A gyártó csak akkor jutna helyhez, ha a fogyasztó kivehetné az elemet. Ez **holtpont**.
- Szemaforokkal sokféle probléma megoldható, de **könnyű hibázni**: az up–down párokat és azok sorrendjét a programozónak kell eltalálnia.

## 7. Mutex és társai

- **Mutex** (*mutual exclusion*): **kétállapotú** (zárolt/szabad) zár, a számlálásra nincs szükség.
  - Műveletei: `lock` és `unlock`.
  - A blokkoló `lock` foglalt zárnál vár. Az `unlock` után más megszerezheti a zárat. A sorrend a megvalósítástól függ.
  - A szemafortól eltérően **tulajdonosa van**: aki lezárta, annak kell feloldania.
  - A Linux **futex** a zárak egyik építőeleme. Versengés nélkül felhasználói térbeli atomi művelet is elég lehet. A kernel segíthet a várakoztatásban és az ébresztésben.
- **Spinlock:** tevékeny várakozással működő mutex (lásd 4.5) rövid kritikus szakaszokra, több magon.
- **Olvasó–író zár** (*read–write lock*):
  - egyszerre **tetszőleges számú olvasó** vagy **egyetlen író** birtokolhatja,
  - műveletei: `read_lock`, `write_lock`, `unlock`, egyes megvalósításokban `upgrade`.
- **Feltételváltozó** (*condition variable*). A várakozó a mutex birtokában ellenőrzi a feltételt. A `wait(c, mutex)` összehangoltan engedi el a zárat és kezdi meg a várakozást. Visszatérés előtt ismét megszerzi a zárat. A `signal` egy, a `broadcast` minden várakozó ébresztésére szolgál. Ha senki sem vár, a jelzés nem halmozódik fel. Az állapotot például a `count` őrzi.
- **Gát** (*barrier*):
  - *n* szálat **bevár**, és csak akkor engedi tovább őket, ha **mind** odaért,
  - **fázisokra bontott** párhuzamos számításokhoz kell (például mátrixiterációknál).

## 8. Monitor és feltételváltozók (Hoare, 1974)

A szemafor túl alacsony szintű és hibalehetőségekkel teli. A **monitor** egy **nyelvi szintű** szinkronizációs eszköz:

- Eljárások, változók és adatszerkezetek **együttese egy modulban**.
- A belső adatok **csak** a monitor eljárásain keresztül érhetők el.
- **Egyszerre legfeljebb egy** résztvevő lehet aktív ugyanabban a monitorban. A nyelv vagy a futtatókörnyezet gondoskodik a megfelelően kijelölt műveletek kizárásáról.
- **Várakozás a monitoron belül** feltételváltozókkal:
  - `wait(c)`: a hívó elalszik, és **elhagyja** a monitort, így más beléphet,
  - `signal(c)`: felébreszt egy `c`-n várót.
  - Hoare-szemantika: a felébresztett azonnal fut. **Mesa**-szemantika (Java, pthreads): a jelző fut tovább, a felébresztettnek **újra ellenőriznie** kell a feltételt, ezért `while`-ciklusban várnak.

```text
monitor TaroloMonitor
    condition vanHely, vanElem;
    integer count := 0;

    procedure insert(item)
        while count = N do wait(vanHely);
        insert_item(item); count := count + 1;
        signal(vanElem);
    end;

    procedure remove(): item
        while count = 0 do wait(vanElem);
        item := remove_item(); count := count - 1;
        signal(vanHely);
        return item;
    end;
end monitor;
```

- A hívó az `insert` és `remove` műveleteket használja. A monitor belső zárolása miatt külön külső mutexre nincs szüksége.
- Java-párhuzam a `synchronized` és az objektum `wait()` / `notifyAll()` művelete. Egy objektumnak egy várakozási halmaza van. A fenti két külön feltétel például egy `ReentrantLock` két `Condition` objektumával képezhető le.
- Az előadás összegzése szerint a szemafor és a monitor is feltételezi, hogy a résztvevők elérik a közös memóriát. Több gépen, közös memória nélkül ezért **üzenetküldésre** van szükség, ezt mutatja a 9. rész.
- Külön folyamatok között ténylegesen közös szinkronizációs objektum kell. Linuxon például folyamatok közötti használatra inicializált, osztott memóriába helyezett vagy névvel elérhető szemafor használható.

## 9. Üzenetküldés mint szinkronizáció

- A blokkoló `receive` az adat megérkezéséhez köti a folytatást. **Sorrendhiba közös memória nélkül is lehet.** Ha külön küldő adja fel a nyomtatási és a törlési kérést, a törlés előbb is célba érhet. A szerver feladatazonosító alapján tárolhatja a törlést, vagy a kliens megvárhatja a felvétel nyugtáját.
- **Gyártó–fogyasztó üzenetekkel**
  - a modellben a csatornák puffereltek, az induló *N* üres üzenet elfér. A fogyasztó ezeket elküldi a gyártónak,
  - a gyártó minden elemhez **egy üres üzenetet** vesz el, és teli üzenetként küldi vissza,
  - a fogyasztó a teli üzenet átvétele és feldolgozása után **visszaküldi az üres üzenetet**. Összesen *N* üzenet kering, beleértve a feleknél lévőket is. Ha elfogy az üres üzenet, a gyártó vár.
- Elosztott rendszerekben ez az alap: **MPI**, **PVM**, socketek.

## 10. Prioritásinverzió blokkoló zárral is

A 4.6 pontban leírt inverzió **blokkoló** mutexszel is előfordul, ha három szint van.

1. **L** (alacsony prioritású) lefoglal egy zárat.
2. **H** (magas) jön, és a zárra vár, blokkolódik.
3. Közben egy **M** (közepes, a zárat nem is használó) folyamat **kiszorítja L-t**.

Így **H közvetve M miatt vár**. Ha M folyamatosan futásra kész, az adott szigorú prioritásos ütemezés mellett L korlátlan ideig várhat a futásra.

```mermaid
---
config:
  gantt:
    displayMode: compact
---
gantt
    title Prioritásinverzió (az idő vízszintesen)
    dateFormat ss
    axisFormat %S
    section H (magas)
    fut                  :h1, 02, 03
    zárra vár (blokkolt) :crit, h2, 03, 10
    fut                  :h3, 10, 12
    section M (közepes)
    kiszorítja L-t, fut  :m1, 04, 09
    section L (alacsony)
    fut, lefoglalja a zárat :l1, 00, 02
    fut (zár nála)       :l2, 03, 04
    befejezi, elengedi   :l3, 09, 10
```

**Megoldások:**

- **Prioritásöröklés** (*priority inheritance*). Amíg H vár a zárra, L átmenetileg megkapja H prioritását, így M nem szoríthatja ki. A zár feloldásakor az öröklés ebből a függőségből megszűnik.
- **Azonnali prioritásplafon** (*priority ceiling*). A záron előre beállított prioritás a zároláskor már hat, akkor is, ha még senki sem vár. A birtokos legalább ezen a prioritáson futhat.

## 11. Klasszikus szinkronizációs problémák

### 11.1 Étkező filozófusok (Dijkstra, 1965)

- Öt filozófus ül egy kerek asztalnál, közöttük öt villa, és enni csak **két villával** lehet.
- Egyszerre egy villát vehetnek fel. Felváltva gondolkodnak és esznek.
- A modell **korlátozott számú erőforrásért versengő** processzusokat ír le.

| Próbálkozás | Mi a baj? |
|---|---|
| Mindenki **előbb a bal**, aztán a jobb villát veszi fel. | Ha **egyszerre** veszik fel a balt, mindenkinél egy villa van, és mind a jobbra vár: **holtpont**. |
| Ha a jobb foglalt, leteszi a balt és újrapróbálja. | Azonos ütemű ismétléskor mindenki dolgozik, de senki nem eszik. Ez **livelock**. Véletlen várakozás csökkentheti az esélyét. |
| Az egész evést egy **mutex** védi. | Helyes, de **nem hatékony**: egyszerre csak egy eszik, pedig kettő is ehetne. |
| **Állapottömb**, közös mutex és filozófusonként egy szemafor. | Az éhes filozófus mindkét szomszédját ellenőrzi a zár alatt. Ha egyik sem eszik, lefoglalja mindkét villát az `EATING` állapottal. Különben saját szemaforján vár. Evés után a két szomszédot vizsgálja meg. |

Kezdetben mindenki `THINKING`, a `mutex` értéke 1, az öt saját szemaforé 0. `LEFT` és `RIGHT` az aktuális `i` két szomszédja, körben számolva. A sikeres `test` által adott engedély akkor is megmarad, ha a `down` csak később következik. Két nem szomszédos filozófus egyszerre ehet. Nincs körkörös várakozás egy-egy már felvett villával, de méltányos sorba állítás nélkül egy filozófus éhezhet.

```c
void take_forks(int i) {               void put_forks(int i) {
    down(&mutex);                          down(&mutex);
    state[i] = HUNGRY;                     state[i] = THINKING;
    test(i);          /* ehet-e? */        test(LEFT);       /* a szomszédok ehetnek-e most? */
    up(&mutex);                            test(RIGHT);
    down(&s[i]);      /* ha nem, alszik */ up(&mutex);
}                                      }

void test(int i) {
    if (state[i] == HUNGRY && state[LEFT] != EATING && state[RIGHT] != EATING) {
        state[i] = EATING;
        up(&s[i]);
    }
}
```

Más helyes megoldások: villák **sorszámozása**, amikor mindenki előbb a kisebb sorszámút veszi fel (megelőzés, lásd NETCOMP-09), vagy **legfeljebb négy** filozófus ülhet egyszerre az asztalhoz (egy 4-es szemafor).

### 11.2 Olvasók és írók

- Ez az **adatbázis-hozzáférés** modellje, például helyfoglalás.
- **Több olvasó egyszerre** olvashat, de az **író kizárólagos** hozzáférést kap.

```c
semaphore mutex = 1, db = 1;   int rc = 0;   /* rc: bent lévő olvasók száma */

void reader(void) {
    down(&mutex);
    rc++;
    if (rc == 1) down(&db);     /* az első olvasó lezárja az adatbázist */
    up(&mutex);
    read_data_base();
    down(&mutex);
    rc--;
    if (rc == 0) up(&db);       /* az utolsó olvasó elengedi */
    up(&mutex);
}

void writer(void) {
    down(&db);                  /* kizárólagos hozzáférés */
    write_data_base();
    up(&db);
}
```

- **Olvasópárti** változat (fent). Ha az olvasók csoportja sosem ürül ki, az író éhezhet. Figyeld meg, hogy a `db` szemafort az első olvasó foglalja és az utolsó engedi el. Két különböző szál is lehet, ezért tulajdonoshoz kötött mutexre nem cserélhető közvetlenül.
- **Írópárti** változatban a váró író elé nem léphetnek be új olvasók. Tartós íróforgalomban viszont az olvasók szorulhatnak háttérbe. Mindkét oldal várakozását méltányos sorba állítással lehet szabályozni.

### 11.3 Alvó borbély

- Egy borbély, egy borbélyszék és *n* várakozószék.
- Ha nincs vendég, a borbély **alszik**. Az érkező vendég **felébreszti**.
- Ha a borbély dolgozik, a vendég leül egy szabad székre. Ha nincs szabad szék, **elmegy**.
- Ez a **sorban állás** és a kiszolgálás modellje, például egy ügyfélszolgálat vagy egy szerver szálkészlete.

A megoldás eszközei:

- `customers` szemafor: a várakozó vendégek száma,
- `barbers` szemafor: a borbély jelzi, hogy egy vendéget fogad,
- `mutex`: a várakozók számát tároló `waiting` változót védi.

```c
semaphore customers = 0, barbers = 0, mutex = 1;   int waiting = 0;

void barber(void) {
    while (TRUE) {
        down(&customers);       /* alszik, ha nincs vendég */
        down(&mutex);
        waiting--;
        up(&barbers);           /* kész a vágásra */
        up(&mutex);
        cut_hair();
    }
}

void customer(void) {
    down(&mutex);
    if (waiting < CHAIRS) {
        waiting++;
        up(&customers);         /* felébreszti a borbélyt, ha kell */
        up(&mutex);
        down(&barbers);         /* vár, amíg a borbély szabad */
        get_haircut();
    } else {
        up(&mutex);             /* tele: elmegy */
    }
}
```

A példa a bejutást szabályozza. A `cut_hair()` és a `get_haircut()` ugyanannak a kiszolgálásnak a két oldalát jelöli. Ha a vendég csak a hajvágás végén távozhat, külön befejezésjelzés is kell. Az olvasók–írók és az alvó borbély példájában a hangsúly a hozzáférések összehangolásán van.

## 12. Összehasonlítás

| Eszköz | Várakozás módja | Mire jó? | Előny | Hátrány |
|---|---|---|---|---|
| Megszakítások tiltása | – | kernel, egy CPU, nagyon rövid szakasz | egyszerű | felhasználónak veszélyes, több CPU-n nem véd |
| Zárolásváltozó | tevékeny | – | – | **hibás** (nem atomi) |
| Szigorú váltogatás | tevékeny | – | kizár | sérti a haladást |
| Peterson | tevékeny | elméleti, 2 résztvevő | csak szoftver | megfelelő memóriasorrendet igényel |
| TSL/CAS spinlock | tevékeny | rövid kernelszakasz, több mag | gyors, ha rövid a várakozás | pazarol, prioritásinverzió |
| Szemafor | itt blokkoló | kizárás, sorrend, számlálás | engedélyeket tárol | könnyű elrontani a sorrendet |
| Mutex és feltételváltozó | blokkoló várakozás | kizárás, feltételre várás | a mutexnek van tulajdonosa | a feltételt újra kell ellenőrizni |
| Monitor | feltételre blokkolhat | közös állapot védelme | egységbe foglalja a műveleteket és a zárolást | megfelelő hatókör és jelzés kell |
| Üzenetküldés | blokkoló vagy nem | elosztott rendszer, laza csatolás | külön címtérben is használható | sorrend, másolatok, kézbesítési hibák |

## 13. Gyakori tévedések

- **„Peterson nem pörög.”** A várakozó ciklusban ellenőrzi a feltételt. Két résztvevővel a megadott modellben a kizárás és a haladás mellett a várakozás is korlátos. A belépési jelzés és az átengedés után a másik legfeljebb egyszer előzheti meg.
- **„A versenyhelyzet elkerülése: egyszerre csak egy olvashassa.”** Az **egyidejű olvasás** nem okoz versenyhelyzetet. A baj akkor van, ha **legalább egy ír**. Ezért engedhet az olvasó–író zár több olvasót egyszerre.
- **„A `down` egyszerű vizsgálat, majd csökkentés.”** Ha a kettő közé beékelődhet egy másik foglalás, ugyanazt az engedélyt ketten is elvihetik. A foglalásnak atomian kell történnie.
- **„A barrier a szemafor ellentéte.”** A gát nem „fordított szemafor”, hanem egy másik szinkronizációs minta. *n* szálat **bevár**, hogy egy számítási fázis után együtt induljanak tovább.
- **„Ha nincs haladás, az mindig éheztetés.”** Holtpontnál a résztvevők egymásra várnak. Livelock esetén aktívan reagálnak egymásra, mégsem jutnak előre. Éhezésnél egy kérő marad tartósan ki, miközben mások haladhatnak.
- **„A megszakítások tiltásával kölcsönös kizárás érhető el.”** Csak **egy CPU-n**. Több magon a többi CPU tovább fut és hozzáfér az adathoz. Felhasználói processzusnak pedig nem adható ilyen jog.
- **„Mutex: ha több processzus blokkolódik, véletlenül választódik ki a következő.”** Ez a megvalósítástól függ. Sok rendszer FIFO-szerűen vagy prioritás szerint választ. A lényeg az, hogy a programozó **ne építsen** a sorrendre.
- **„Elég még egyszer ellenőrizni a zárat.”** Az utolsó ellenőrzés és a beállítás között továbbra is közbeléphet más. A kettőt például atomi TSL-lel lehet összekötni.
- **„Az osztott memóriánál az OS gondoskodik a kölcsönös kizárásról.”** Az OS csak **leképezi** a közös területet. Utána nem szól bele, a szinkronizációt a programnak kell megoldania (szemaforral, mutexszel).
- **„Mindegy a két `down` sorrendje.”** Tele puffer mellett a helyre váró gyártó a zár birtokában megakadályozhatja a fogyasztást.

## Szóbeli próba

1. Mi az IPC három feladata? Mit könnyít meg a szálaknál a közös címtér?
2. Hasonlítsd össze az osztott memóriát és az üzenetküldést. Sorolj fel konkrét IPC-eszközöket (pipe, FIFO, signal, üzenetsor, socket).
3. Mi a direkt és az indirekt címzés? Milyen blokkolási kombinációk vannak, és mi a randevú?
4. Mi a versenyhelyzet? Mutasd meg a `count++` példán, hogyan veszhet el egy növelés.
5. Mi a kritikus szakasz? Mi a jó kölcsönös kizárás négy feltétele?
6. Miért hibás a zárolásváltozó? Melyik feltételt sérti a szigorú váltogatás?
7. Írd fel a Peterson-algoritmust, és magyarázd el, miért működik egyszerre érkező belépéskor is.
8. Mit biztosít a TSL utasítás? Miért kevés több magon a helyi megszakítások tiltása?
9. Mi a baj a tevékeny várakozással? Mi a prioritásinverzió, és hogyan oldja meg a prioritásöröklés?
10. Mi az elveszett ébresztés a sleep–wakeup gyártó–fogyasztóban?
11. Hogyan működik a szemafor down és up művelete? Írd fel a gyártó–fogyasztót három szemaforral. Mi történik, ha felcseréled a két down-t?
12. Mi a különbség a szemafor, a mutex és a monitor között? Mire való a feltételváltozó?
13. Mutasd be az étkező filozófusok problémáját. Mi a baj a naiv megoldásokkal, és mi a helyes?
14. Hogyan működik az olvasók–írók megoldás? Ki éhezhet benne?
15. Mi történik, ha a nyomtatási feladat törlése megelőzi a feladat beérkezését? Mivel védenéd ki?

## Források

- [Hivatalos NETCOMP-tételsor](../../README.md#netcomp), `netcomp-2022-hu-221024020330.pdf`, NETCOMP-2022-10.
- `OS_2016_17_tavasz_EA03_szalak_IPC.pdf`, a PDF-néző szerinti 45–54. oldal (IPC és kritikus szakasz), 56–71. (kizárás), 72–87. (gyártó–fogyasztó és monitor), 88–93. (üzenetek), 98–114. (klasszikus problémák). A szemafor definíciója és Dijkstra a 77., Hoare a 85., az üzenetküldés indoklása a 87., a randevú a 89., a filozófusok a 100. oldalon.
- Összevetéshez `10_2022.docx`, a processzusok kommunikációjáról és a klasszikus problémákról szóló részek, valamint `10_NETCOMP-2022-10.pdf`, 1–4. o.
- [UIC – folyamatok és IPC](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/3_Processes.html), [szinkronizáció és Peterson](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/5_Synchronization.html).
- Linux kézikönyv – [errno](https://man7.org/linux/man-pages/man3/errno.3.html), [pipe](https://man7.org/linux/man-pages/man7/pipe.7.html), [fájlleíró átadása](https://man7.org/linux/man-pages/man7/unix.7.html), [jelzés értékkel](https://man7.org/linux/man-pages/man3/sigqueue.3.html), [üzenetsor](https://man7.org/linux/man-pages/man3/mq_send.3.html).
- [Szemaforok](https://man7.org/linux/man-pages/man7/sem_overview.7.html), [mutex](https://man7.org/linux/man-pages/man3/pthread_mutex_lock.3p.html), [feltételváltozó](https://man7.org/linux/man-pages/man3/pthread_cond_wait.3p.html), [prioritási protokollok](https://man7.org/linux/man-pages/man3/pthread_mutexattr_getprotocol.3p.html), [futex](https://man7.org/linux/man-pages/man2/futex.2.html).
- x86 utasításleírások – [LOCK](https://www.felixcloutier.com/x86/lock) és [XCHG](https://www.felixcloutier.com/x86/xchg).
- Arpaci-Dusseau és Arpaci-Dusseau, *Operating Systems: Three Easy Pieces* – [Locks](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-locks.pdf), [Condition Variables](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-cv.pdf), [Semaphores](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-sema.pdf).
- [C11 szabványtervezet, 5.1.2.4](https://mil.ufl.edu/4744/docs/C_standard_C99_2007_n1570.pdf#page=38) és [atomi műveletek memóriasorrendje](https://en.cppreference.com/w/c/atomic/memory_order).
