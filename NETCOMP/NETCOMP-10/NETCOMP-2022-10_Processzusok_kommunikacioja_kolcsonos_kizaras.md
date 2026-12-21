# NETCOMP-2022-10 – Processzusok kommunikációja, kölcsönös kizárás és szinkronizáció

> Ismertesse a processzusok kommunikációjára használható módszereket. Ismertesse a problémákat, pl. kölcsönös kizárás és megoldásokat.

**A felelet váza:**

1. az IPC három feladata;
2. a kommunikáció két modellje (osztott memória, üzenetküldés) és a konkrét eszközök;
3. **versenyhelyzet**, kritikus szakasz, a jó megoldás négy feltétele;
4. kölcsönös kizárás **tevékeny várakozással**:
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

Az együttműködő processzusoknak (és szálaknak) gyakran **adatot kell cserélniük**. Például a `ls | sort | head` parancssorban az egyik kimenete a következő bemenete. Az IPC (*Inter-Process Communication*) három feladata:

| Feladat | Kérdés | Példa |
|---|---|---|
| **1. Információcsere** | Hogyan juttat el egy processzus adatot egy másiknak? | csővezeték, üzenet, osztott memória |
| **2. Kölcsönös kizárás** | Hogyan érjük el, hogy ne keresztezzék egymás útját egy közös erőforrásnál? | két processzus ne foglalja le egyszerre az utolsó 1 MB memóriát |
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
| Működés | Az OS egyszer **leképez** egy közös memóriaterületet mindkét processzus címterébe. Utána közönséges memóriaműveletekkel írnak és olvasnak. | Minden adatcsere **rendszerhívás**: `send(cél, üzenet)` és `receive(forrás, &üzenet)`. Az üzenetet a kernel (vagy a hálózat) viszi át. |
| Sebesség | **Gyors**: a beállítás után nincs kernelhívás és nincs másolás. | Lassabb: minden üzenet kernelhívás és általában másolás. |
| Szinkronizáció | **A programozó dolga.** Külön kell kölcsönös kizárás (szemafor, mutex), különben versenyhelyzet lesz. | A csatorna maga szinkronizál: a fogadó megvárja az üzenetet. Nincs közös változó, ezért **nincs versenyhelyzet**. |
| Hatókör | csak **egy gépen** (közös fizikai memória) | **gépek között** is (hálózat, elosztott rendszer, MPI) |
| Mikor jó? | nagy adatmennyiség, nagy sebesség (videó, adatbázis-puffer) | kisebb üzenetek, laza csatolás, elosztott rendszer, mikroszolgáltatás |

### 2.2 Az üzenetküldés tervezési kérdései

**Címzés:**

- **Direkt:**
  - `send(P, üzenet)` és `receive(Q, &üzenet)`, a feladót és a címzettet néven (PID-del) kell ismerni,
  - a kapcsolat automatikusan és **pontosan két** processzus között jön létre.
- **Indirekt, postaládán át:**
  - `send(M, üzenet)` és `receive(M, &üzenet)`,
  - az **M postaláda** (*mailbox*, üzenetsor) önálló objektum, és több üzenetet is képes tárolni,
  - **több** processzus is használhatja, és nem kell ismerniük egymás azonosítóját.

**Blokkolás** (szinkron vagy aszinkron):

| Küldés | Fogadás | Neve, jellemzője |
|---|---|---|
| blokkoló | blokkoló | **Randevú:** mindkettő vár, amíg az üzenet át nem ment. Erős szinkronizáció, nem kell puffer. |
| nem blokkoló | blokkoló | A **leggyakoribb**: a küldő megy tovább, a fogadó megvárja az üzenetet. |
| nem blokkoló | nem blokkoló | Senki nem vár. A fogadó üzenetet vagy „nincs semmi” választ kap. |

**Pufferelés:** nulla kapacitás (randevú), korlátos kapacitás (tele postaládánál a küldő felfüggesztődik) vagy elvben korlátlan kapacitás.

**Megbízhatóság hálózaton:**

- az üzenet elveszhet, ezért **nyugta** és **újraküldés** kell,
- ha csak a nyugta veszett el, az üzenet kétszer jön meg. Ezt **sorszámmal** lehet kiszűrni,
- kell **hitelesítés** is: valóban a fájlszerverrel beszélünk-e?

### 2.3 Konkrét IPC-eszközök

| Eszköz | Modell | Jellemző | Példa |
|---|---|---|---|
| **Névtelen csővezeték** (*pipe*) | üzenet (bájtfolyam) | egyirányú, csak **rokon** (közös őstől származó) processzusok között, a kernel puffereli | `ls \| sort`, `pipe()` |
| **Nevesített cső** (*FIFO*) | üzenet (bájtfolyam) | mint a pipe, de a fájlrendszerben van neve, így **független** processzusok is elérik | `mkfifo` |
| **Jelzés** (*signal*) | értesítés | csak egy **jelzésszám**, adat nincs. Aszinkron: a címzett jelzéskezelője fut le. | `kill -TERM`, SIGCHLD, SIGINT (Ctrl+C) |
| **Üzenetsor** (*message queue*) | üzenet | üzenethatárokat megőrző, típusozott vagy prioritásos postaláda | System V `msgsnd`, POSIX `mq_send` |
| **Osztott memória** | osztott memória | a leggyorsabb, de külön szinkronizáció kell | `shmget`/`shmat`, `shm_open` + `mmap` |
| **Memóriába leképezett fájl** | osztott memória | egy fájl tartalma több processzus címterében | `mmap(MAP_SHARED)` |
| **Socket** | üzenet | **gépek között** is (TCP/UDP), helyben UNIX-domain socket | kliens–szerver, adatbázis-kapcsolat |
| **Távoli eljáráshívás** (RPC) | üzenet | a hálózati üzenetküldést függvényhívásnak álcázza | gRPC, D-Bus |
| **Fájl** | osztott tároló | egyszerű, de lassú, és zárolás kell hozzá | nyomtatási sor (spool-könyvtár) |
| **Szemafor, mutex** | szinkronizáció | **nem adatot** visz át, hanem sorrendet és kizárást biztosít | lásd 5–7. fejezet |

## 3. A fő probléma: versenyhelyzet

**Versenyhelyzet** (*race condition*) akkor van, ha két vagy több processzus **közös adatot olvas és ír**, és a **végeredmény attól függ, ki pontosan mikor fut**.

- Ez a hiba **időzítésfüggő**. A tesztek többsége hibátlan, csak néha jön elő, ezért nagyon nehéz megtalálni.
- Probléma lehet osztott memóriánál, közös fájloknál és közös globális változónál is. Az `errno` például többszálú programban felülíródhat egy másik szál hívásától.

**Egyszerű példa: két szál ugyanazt a számlálót növeli.** A `count++` gépi szinten **három lépés**: betöltés regiszterbe, növelés, visszaírás. Kezdetben count = 5.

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

Az összes lehetséges átlapolást végignézve a végeredmény **6 vagy 7** lehet. Mindkettő előfordul, attól függően, ki mikor fut.

**Tanenbaum példája: nyomtatási sor.**

- A nyomtatandó fájlok neveit egy közös könyvtár rekeszeibe írják. Az `in` változó a következő szabad rekeszt mutatja.
- A kiolvassa, hogy in = 7, de mielőtt beírná a fájlnevet, elveszik tőle a CPU-t.
- B is 7-et olvas, beírja a fájlnevét a 7. rekeszbe, és in-t 8-ra állítja.
- A folytatja, és **felülírja** a 7. rekeszt. **B fájlja soha nem nyomtatódik ki.**

### 3.1 Kritikus szakasz és kölcsönös kizárás

- A program azon része, amely **közös adatot** ér el, a **kritikus szakasz** (kritikus szekció, kritikus terület).
- A **kölcsönös kizárás** (*mutual exclusion*) biztosítja, hogy egyszerre **legfeljebb egy** processzus legyen a (közös adatra vonatkozó) kritikus szakaszában. Akkor nincs versenyhelyzet.

**Egy jó megoldás négy feltétele (Tanenbaum):**

1. **Kölcsönös kizárás:** két processzus soha nem lehet egyszerre a kritikus szakaszában.
2. **Nincs feltevés** a processzusok **sebességéről** vagy a **CPU-k számáról**.
3. **Haladás:** a kritikus szakaszán **kívül** lévő processzus nem akadályozhat másokat a belépésben.
4. **Korlátos várakozás:** egyetlen processzusnak sem kell **örökké** várnia a belépésre (nincs éheztetés).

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

## 4. Kölcsönös kizárás tevékeny várakozással

A **tevékeny várakozás** (*busy waiting*) azt jelenti, hogy a processzus egy ciklusban **folyamatosan figyeli**, beléphet-e. Közben a CPU-t pazarolja.

### 4.1 Megszakítások tiltása

- A belépéskor a processzus **letiltja a megszakításokat**, kilépéskor visszaengedélyezi.
- Így nincs időzítő-megszakítás és nincs processzusváltás: senki nem szakíthatja félbe.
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

Két processzusra, **csak szoftverrel**, helyesen:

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
- Ha **majdnem egyszerre** lépnek be, mindketten beírják a `turn`-t. **Az nyer, aki előbb írta**, mert a később író saját magát állította be várakozónak.
- A **sorrend lényeges:** előbb az `interested`, aztán a `turn`.

| Algoritmus (2 processzus) | Kölcsönös kizárás | Haladás | Megjegyzés |
|---|---|---|---|
| Zárolásváltozó | **sérül** | – | az ellenőrzés és a beállítás között váltás jöhet |
| Szigorú váltogatás | teljesül | **sérül** | csak szigorúan felváltva léphetnek be |
| Peterson | teljesül | teljesül | tevékeny várakozás, csak két processzusra |
| Peterson, felcserélt sorrenddel (előbb `turn`, aztán `interested`) | **sérül** | – | a két sor sorrendje nem mindegy |
| TSL-alapú zár | teljesül | teljesül | tevékeny várakozás, hardver kell |

*A táblázat kölcsönös kizárás oszlopát egy kis modellellenőrzővel ellenőriztem: az összes lehetséges átlapolást bejárta.*

A mai CPU-k átrendezhetik a memóriaműveleteket (*memory reordering*). Ezért a Peterson-algoritmus **memóriakorlát** (*memory barrier*) nélkül a gyakorlatban nem megbízható. Valódi programokban hardveres atomi utasításokra épülő zárakat használunk.

### 4.5 Hardveres atomi utasítások

- **TSL** (*Test and Set Lock*): `TSL RX, LOCK`.
  - **Egyetlen, oszthatatlan** lépésben beolvassa a LOCK tartalmát az RX regiszterbe, és nem nulla értéket ír a LOCK-ba.
  - A CPU közben **zárolja a memóriasínt**, így a többi CPU sem férhet hozzá.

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

- Az x86-on ugyanezt az **XCHG** (atomi csere) adja.
- **CAS** (*Compare-and-Swap*, x86-on `CMPXCHG`): „ha a memória értéke még a várt érték, cseréld újra, különben jelezd a kudarcot”. Erre épülnek a zármentes (*lock-free*) adatszerkezetek is.
- Ezek **több CPU-n is működnek**. Az így épített zár a **spinlock**.

### 4.6 A tevékeny várakozás hátrányai

- **CPU-pazarlás:** a várakozó processzus semmi hasznosat nem csinál, csak pörög.
- **Fordított prioritás** (*priority inversion*), egy CPU-n, prioritásos ütemezéssel:
  1. L (alacsony prioritású) bent van a kritikus szakaszban,
  2. ekkor H (magas prioritású) futásra kész lesz, és **tevékenyen várakozik** a belépésre,
  3. az ütemező mindig H-t futtatja, mert magasabb a prioritása,
  4. így L soha nem kap CPU-t, nem tud kilépni, és **H örökké pörög**.
- A spinlock ezért csak **nagyon rövid** kritikus szakaszokhoz és **több CPU** esetén jó: például a kernelben, ahol a zár néhány utasításig foglalt. Hosszabb várakozásnál jobb **elaltatni** a processzust.

## 5. Alvás és ébresztés (sleep–wakeup)

A tevékeny várakozás helyett a processzus **blokkolódik**:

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

**Hibás: az ébresztés elveszhet** (*lost wakeup*), mert a `count` elérése nincs védve.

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

Az ébresztést **meg kellene jegyezni**. Ebből született a szemafor.

## 6. Szemafor (Dijkstra, 1965)

A **szemafor** egy egész értékű változó, amely az **elmentett ébresztéseket számolja**. Csak két **atomi** (oszthatatlan) művelettel kezelhető, az inicializálás után más úton nem érhető el.

- **down** (Dijkstra jelölésével **P**; *wait*):
  - ha az érték > 0, csökkenti, és a processzus megy tovább,
  - ha az érték 0, a processzus **elalszik** a szemaforon (a down még nem fejeződik be).
- **up** (**V**; *signal*):
  - növeli az értéket,
  - ha valaki alszik a szemaforon, **egyet felébreszt**, és annak a downja befejeződik. Ilyenkor az érték 0 marad, csak eggyel kevesebb processzus alszik.
  - Az **up soha nem blokkol**.
- Az **atomicitást** egy CPU-n a megszakítások rövid tiltása, több CPU-n TSL vagy CAS adja. Ez csak néhány utasításnyi tevékeny várakozás.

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
| **Kölcsönös kizárás** (bináris szemafor = mutex) | 1 | `down(mutex); kritikus szakasz; up(mutex);` |
| **Sorrend kikényszerítése** (A után B) | 0 | Pi: `A; up(s);` · Pj: `down(s); B;` |
| **Erőforrás-számlálás** (*n* példány) | *n* | `down(s)` foglal, `up(s)` felszabadít |

### 6.1 Gyártó–fogyasztó szemaforral

Három szemafor:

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
- **A down-ok sorrendje kritikus!** Ha a gyártó **előbb** `down(&mutex)`, **aztán** `down(&empty)` hívást tenne, tele tárolónál a mutexszel a kezében aludna el. A fogyasztó nem tudna belépni, hogy helyet csináljon, és **holtpont** alakulna ki. A modellellenőrző ezt az állapotot meg is találja.
- Szemaforokkal sokféle probléma megoldható, de **könnyű hibázni**: az up–down párokat és azok sorrendjét a programozónak kell eltalálnia.

## 7. Mutex és társai

- **Mutex** (*mutual exclusion*): **kétállapotú** (zárolt/szabad) zár, a számlálásra nincs szükség.
  - Műveletei: `lock` és `unlock`.
  - Ha foglalt, a hívó blokkolódik. Az `unlock` egy várakozót enged tovább.
  - A szemafortól eltérően **tulajdonosa van**: aki lezárta, annak kell feloldania.
  - Gyors megvalósítás a Linux **futex**: ha a zár szabad, egyetlen atomi utasítás a felhasználói térben. Csak versengéskor kell rendszerhívás az elalváshoz.
- **Spinlock:** tevékeny várakozással működő mutex (lásd 4.5) rövid kritikus szakaszokra, több magon.
- **Olvasó–író zár** (*read–write lock*):
  - egyszerre **tetszőleges számú olvasó** vagy **egyetlen író** birtokolhatja,
  - műveletei: `read_lock`, `write_lock`, `unlock`, egyes megvalósításokban `upgrade`.
- **Feltételváltozó** (*condition variable*): `wait(c)` elengedi a hozzá tartozó mutexet, és atomian elalszik. `signal(c)` vagy `broadcast(c)` felébreszt egy vagy minden várakozót. Mindig egy mutexszel együtt használják. Lásd a monitort.
- **Gát** (*barrier*):
  - *n* szálat **bevár**, és csak akkor engedi tovább őket, ha **mind** odaért,
  - **fázisokra bontott** párhuzamos számításokhoz kell (például mátrixiterációknál).

## 8. Monitor (Hoare 1974, Brinch Hansen 1975)

A szemafor túl alacsony szintű és hibalehetőségekkel teli. A **monitor** egy **nyelvi szintű** szinkronizációs eszköz:

- Eljárások, változók és adatszerkezetek **együttese egy modulban**.
- A belső adatok **csak** a monitor eljárásain keresztül érhetők el.
- **Egyszerre legfeljebb egy** processzus lehet aktív a monitoron belül. A **kölcsönös kizárást a fordító** biztosítja, a programozó nem felejtheti el.
- **Várakozás a monitoron belül** feltételváltozókkal:
  - `wait(c)`: a hívó elalszik, és **elhagyja** a monitort, így más beléphet,
  - `signal(c)`: felébreszt egy `c`-n várót.
  - Hoare-szemantika: a felébresztett azonnal fut. **Mesa**-szemantika (Java, pthreads): a jelző fut tovább, a felébresztettnek **újra ellenőriznie** kell a feltételt, ezért `while`-ciklusban várnak.

```text
monitor TaroloMonitor
    condition full, empty;
    integer count;

    procedure insert(item)
        while count = N do wait(full);      { tele: vár }
        insert_item(item); count := count + 1;
        signal(empty);
    end;

    procedure remove(): item
        while count = 0 do wait(empty);     { üres: vár }
        item := remove_item(); count := count - 1;
        signal(full);
    end;
end monitor;
```

- A gyártó egyszerűen `TaroloMonitor.insert(x)`-et, a fogyasztó `TaroloMonitor.remove()`-ot hív, mutex nem kell hozzá.
- Megvalósítás például a Java `synchronized` metódusa a `wait()`/`notify()` hívással, vagy a C# `lock`.
- A monitor (és a szemafor) **közös memóriát** feltételez. Több gép között, közös memória nélkül, **üzenetküldés** kell.

## 9. Üzenetküldés mint szinkronizáció

- Az üzenetküldés egyszerre **adatcsere és szinkronizáció**. A blokkoló `receive` megvárja az adatot, és nincs közös változó, amelyen versenyhelyzet lehetne.
- **Gyártó–fogyasztó üzenetekkel (Tanenbaum):**
  - a fogyasztó induláskor *N* **üres üzenetet** küld a gyártónak,
  - a gyártó minden elemhez **egy üres üzenetet** vesz el, és teli üzenetként küldi vissza,
  - így a forgalomban lévő üzenetek száma állandó (*N*), és ez a tároló mérete.
- Elosztott rendszerekben ez az alap: **MPI**, **PVM**, socketek.

## 10. Prioritásinverzió blokkoló zárral is

A 4.6 pontban leírt inverzió **blokkoló** mutexszel is előfordul, ha három szint van.

1. **L** (alacsony prioritású) lefoglal egy zárat.
2. **H** (magas) jön, és a zárra vár, blokkolódik.
3. Közben egy **M** (közepes, a zárat nem is használó) folyamat **kiszorítja L-t**.

Így **H valójában M-re vár**: a magas prioritású feladatot egy közepes tartja fel, korlátlan ideig. Híres eset a Mars Pathfinder űrszonda 1997-ben: ez a hiba okozta a visszatérő újraindulásait.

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
    zárra vár (blokkolt) :crit, h2, 03, 09
    fut                  :h3, 10, 12
    section M (közepes)
    kiszorítja L-t, fut  :m1, 04, 09
    section L (alacsony)
    fut, lefoglalja a zárat :l1, 00, 02
    fut (zár nála)       :l2, 03, 04
    befejezi, elengedi   :l3, 09, 10
```

**Megoldások:**

- **Prioritásöröklés** (*priority inheritance*): amíg H vár a zárra, **L megkapja H prioritását**, így M nem szoríthatja ki. Amint L elengedi a zárat, visszakapja a saját prioritását. A Pathfindert is ennek bekapcsolásával javították.
- **Prioritásplafon** (*priority ceiling*): a zárat birtokló folyamat azonnal a zárat valaha használó legmagasabb prioritást kapja.

## 11. Klasszikus szinkronizációs problémák

### 11.1 Étkező filozófusok (Dijkstra, 1965)

- Öt filozófus ül egy kerek asztalnál, közöttük öt villa, és enni csak **két villával** lehet.
- Egyszerre egy villát vehetnek fel. Felváltva gondolkodnak és esznek.
- A modell **korlátozott számú erőforrásért versengő** processzusokat ír le.

| Próbálkozás | Mi a baj? |
|---|---|
| Mindenki **előbb a bal**, aztán a jobb villát veszi fel. | Ha **egyszerre** veszik fel a balt, mindenkinél egy villa van, és mind a jobbra vár: **holtpont**. |
| Ha a jobb foglalt, **leteszi a balt**, vár, és újrapróbálja. | Ha mindenki azonos ütemben teszi, örökké tesznek-vesznek, de senki nem eszik. Ez **livelock**, Tanenbaum éheztetésnek nevezi. Véletlen ideig várva (mint az Ethernet) többnyire működik, de **nem garantáltan**. |
| Az egész evést egy **mutex** védi. | Helyes, de **nem hatékony**: egyszerre csak egy eszik, pedig kettő is ehetne. |
| **Tanenbaum megoldása:** állapottömb (GONDOLKODIK, ÉHES, ESZIK), egy mutex az állapotokra, és filozófusonként egy szemafor. | Egy filozófus akkor kezdhet enni, ha **egyik szomszédja sem eszik**. Ha nem kezdhet, a saját szemaforján alszik. Evés után a `test` eljárással a **szomszédait** próbálja elindítani. Nincs holtpont, és a lehető legtöbben ehetnek egyszerre. |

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

- **Olvasópárti** változat (fent): hatékony párhuzamos olvasás, de amíg folyamatosan jönnek olvasók, az **író éhezik**.
- **Írópárti** változat: ha egy író vár, az újonnan érkező olvasók **mögé kerülnek**. Az író csak a bent lévő olvasókat várja meg. Kevésbé párhuzamos, de az író nem éhezik.

### 11.3 Alvó borbély

- Egy borbély, egy borbélyszék és *n* várakozószék.
- Ha nincs vendég, a borbély **alszik**. Az érkező vendég **felébreszti**.
- Ha a borbély dolgozik, a vendég leül egy szabad székre. Ha nincs szabad szék, **elmegy**.
- Ez a **sorban állás** és a kiszolgálás modellje, például egy ügyfélszolgálat vagy egy szerver szálkészlete.

A megoldás eszközei:

- `customers` szemafor: a várakozó vendégek száma,
- `barbers` szemafor: a szabad borbélyok száma (0 vagy 1),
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

Az olvasók–írók és az alvó borbély problémában nincs valódi adatátvitel. A szinkronizációs feladataik miatt mégis az IPC témaköréhez tartoznak.

## 12. Összehasonlítás

| Eszköz | Várakozás módja | Mire jó? | Előny | Hátrány |
|---|---|---|---|---|
| Megszakítások tiltása | – | kernel, egy CPU, nagyon rövid szakasz | egyszerű | felhasználónak veszélyes, több CPU-n nem véd |
| Zárolásváltozó | tevékeny | – | – | **hibás** (nem atomi) |
| Szigorú váltogatás | tevékeny | – | kizár | sérti a haladást |
| Peterson | tevékeny | elméleti, 2 processzus | csak szoftver | pazarol, memóriakorlát nélkül nem megbízható |
| TSL/CAS spinlock | tevékeny | rövid kernelszakasz, több mag | gyors, ha rövid a várakozás | pazarol, prioritásinverzió |
| Szemafor | blokkoló | kizárás, sorrend, számlálás | általános, nincs pazarlás | könnyű elrontani (sorrend, elfelejtett up) |
| Mutex, feltételváltozó | blokkoló (futex: előbb pörög) | kizárás, feltételre várás | egyszerű, gyors, van tulajdonosa | holtpont rossz zárolási sorrendnél |
| Monitor | blokkoló | magas szintű nyelvekben | a kizárást a fordító adja | csak a nyelv támogatásával, közös memóriát feltételez |
| Üzenetküldés | blokkoló vagy nem | elosztott rendszer, laza csatolás | nincs közös változó, gépek között is | lassabb (másolás, kernel), elveszhet az üzenet |

## 13. Gyakori tévedések

Ezek az örökölt jegyzetekben is előfordulnak.

- **„A Peterson-megoldás kiküszöböli a tevékeny várakozás költségét.”** Nem, a Peterson-algoritmus is **tevékeny várakozással** működik (`while (…) ;`). Csak a kölcsönös kizárás és a haladás feltételét teljesíti szoftveresen.
- **„A versenyhelyzet elkerülése: egyszerre csak egy olvashassa.”** Az **egyidejű olvasás** nem okoz versenyhelyzetet. A baj akkor van, ha **legalább egy ír**. Ezért engedhet az olvasó–író zár több olvasót egyszerre.
- **„Szemafor: down: while s < 1 do ; s := s − 1.”** Ez Dijkstra eredeti, tevékenyen várakozó alakja, és így leírva **nem is atomi**. A mai szemafor a 0-nál **elaltatja** a hívót, és a vizsgálat, a csökkentés és az elaltatás együtt **oszthatatlan**.
- **„A barrier a szemafor ellentéte.”** A gát nem „fordított szemafor”, hanem egy másik szinkronizációs minta. *n* szálat **bevár**, hogy egy számítási fázis után együtt induljanak tovább.
- **„Mindig történik valami, de nincs előrehaladás: ez az éheztetés.”** A mai szóhasználatban ez a **livelock**. Az **éheztetés** az, amikor **mások haladnak**, csak az áldozat nem jut sorra. (Tanenbaum a filozófusoknál még éheztetésnek nevezi.)
- **„A megszakítások tiltásával kölcsönös kizárás érhető el.”** Csak **egy CPU-n**. Több magon a többi CPU tovább fut és hozzáfér az adathoz. Felhasználói processzusnak pedig nem adható ilyen jog.
- **„Mutex: ha több processzus blokkolódik, véletlenül választódik ki a következő.”** Ez a megvalósítástól függ. Sok rendszer FIFO-szerűen vagy prioritás szerint választ. A lényeg az, hogy a programozó **ne építsen** a sorrendre.
- **„A zárolásváltozó jó, ha beállítás előtt még egyszer ellenőrizzük.”** Nem, a két ellenőrzés közé is beékelődhet egy váltás. Atomi „vizsgál és beállít” (TSL, CAS) kell.
- **„Az osztott memóriánál az OS gondoskodik a kölcsönös kizárásról.”** Az OS csak **leképezi** a közös területet. Utána nem szól bele, a szinkronizációt a programnak kell megoldania (szemaforral, mutexszel).
- **„A gyártó–fogyasztóban mindegy a down-ok sorrendje.”** Nem mindegy: a `down(mutex)` a `down(empty)` **elé** téve holtpontot okoz.

## Szóbeli próba

1. Mi az IPC három feladata? Melyik nem probléma szálaknál, és miért?
2. Hasonlítsd össze az osztott memóriát és az üzenetküldést. Sorolj fel konkrét IPC-eszközöket (pipe, FIFO, signal, üzenetsor, socket).
3. Mi a direkt és az indirekt címzés? Milyen blokkolási kombinációk vannak, és mi a randevú?
4. Mi a versenyhelyzet? Mutasd meg a `count++` példán, hogyan veszhet el egy növelés.
5. Mi a kritikus szakasz? Mi a jó kölcsönös kizárás négy feltétele?
6. Miért hibás a zárolásváltozó? Melyik feltételt sérti a szigorú váltogatás?
7. Írd fel a Peterson-algoritmust, és magyarázd el, miért működik egyszerre érkező belépéskor is.
8. Mit csinál a TSL utasítás? Miért kell hardveres támogatás több CPU-n?
9. Mi a baj a tevékeny várakozással? Mi a prioritásinverzió, és hogyan oldja meg a prioritásöröklés?
10. Mi az elveszett ébresztés a sleep–wakeup gyártó–fogyasztóban?
11. Hogyan működik a szemafor down és up művelete? Írd fel a gyártó–fogyasztót három szemaforral. Mi történik, ha felcseréled a két down-t?
12. Mi a különbség a szemafor, a mutex és a monitor között? Mire való a feltételváltozó?
13. Mutasd be az étkező filozófusok problémáját. Mi a baj a naiv megoldásokkal, és mi a helyes?
14. Hogyan működik az olvasók–írók megoldás? Ki éhezhet benne?

## Források

- [Hivatalos NETCOMP-tételsor](../../README.md#netcomp) · Kapott Word – 2022-es kidolgozás (helyi forrás) · Kapott PDF – 1–4. oldal (helyi forrás)
- Operációs rendszerek előadás, 3. Szálak és IPC (PTE MIK, 2016/17 tavasz): IPC-feladatok, versenyhelyzet, kölcsönös kizárás megoldásai, Peterson, TSL, sleep–wakeup, szemafor, mutex, monitor, üzenetküldés, klasszikus problémák (helyi forrás)
- A. S. Tanenbaum, H. Bos: *Modern operációs rendszerek*, 2.3 (Processzusok közötti kommunikáció) és 2.5 (Klasszikus IPC-problémák)
- A. Silberschatz, P. B. Galvin, G. Gagne: *Operating System Concepts*, Synchronization Tools és Synchronization Examples fejezet
- E. W. Dijkstra: *Cooperating Sequential Processes* (EWD 123), 1965 – szemafor, étkező filozófusok
- G. L. Peterson: *Myths About the Mutual Exclusion Problem*, Information Processing Letters, 1981
- C. A. R. Hoare: *Monitors: An Operating System Structuring Concept*, Communications of the ACM, 1974
- Arpaci-Dusseau és Arpaci-Dusseau, Operating Systems: Three Easy Pieces – [Locks](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-locks.pdf), [Semaphores](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-sema.pdf)
