# Simulazione secondo compitino - 11/12

Soluzioni commentate della **simulazione del secondo compitino** svolta su Moodle: **conoscenze di base**, **Modulo A** e **Modulo B**.

- **Conoscenze di base:** 9 domande a risposta multipla, 10 minuti (+1 esatta, −1 errata, 0 in bianco; si passa con 5/9)
- **Modulo A:** 3 esercizi da completare, 30 minuti (30 punti)
- **Modulo B:** 3 domande a 2 menu a tendina, 20 minuti (30 punti)

## Conoscenze di base: come è andata

9 domande sugli argomenti della seconda metà del Modulo A (ricorsione, scope, array, matrici, array associativi, stringhe, oggetti).

- risultati sul miglior tentativo di **52** studenti (62 consegne totali)
- punteggio medio: **2.9** su 9 (mediana **3**)
- hanno raggiunto la sufficienza (5/9): **18** su 52 (**35%**)

| Domanda | Argomento | Corrette | Errate | In bianco |
| ------- | --------- | -------: | -----: | --------: |
| [1](#domanda-1) | Ricorsione: caso base mancante | 73% | 25% | 2% |
| [2](#domanda-2) | Variabili e scope: shadowing | 40% | 52% | 8% |
| [3](#domanda-3) | Array: indice oltre la lunghezza | 87% | 10% | 4% |
| [4](#domanda-4) | Array: passaggio per riferimento | 40% | 54% | 6% |
| [5](#domanda-5) | Matrici: numero di colonne | 67% | 13% | 19% |
| [6](#domanda-6) | Array associativi: ciclo `for ... in` | 63% | 29% | 8% |
| [7](#domanda-7) | Stringhe: `split()` senza separatore | 21% | 58% | 21% |
| [8](#domanda-8) | Oggetti: riferimento a metodo vs invocazione | 85% | 6% | 10% |
| [9](#domanda-9) | Array: `new Array(3)` | 79% | 15% | 6% |

Per ogni domanda: **soluzione**, **spiegazione** ed **errori più comuni**.

## Domanda 1

**Ricorsione: caso base mancante.** Che cosa succede se si definisce una funzione ricorsiva **senza un caso base** (oppure con un caso base che non viene mai raggiunto)?

<div class="affiancati">

| Opzione | Risposte |
| ------- | -------: |
| La funzione richiama se stessa all'infinito fino a esaurire la memoria (errore di stack overflow) {corretta} | 73% (38) |
| La funzione si ferma automaticamente dopo la prima chiamata restituendo `undefined` | 23% (12) |
| JavaScript converte automaticamente la funzione in un ciclo `while` finito | 0% (0) |
| *Nessuna delle risposte è corretta* | 2% (1) |
| *in bianco* | 2% (1) |

|||

**Soluzione:** La funzione richiama se stessa all'infinito fino a esaurire la memoria (errore di stack overflow)

Senza un caso base raggiungibile, ogni chiamata ricorsiva ne genera un'altra all'infinito: lo stack delle chiamate si riempie e il programma termina con un errore (*stack overflow*).

**Errori comuni.** JavaScript non interrompe automaticamente la ricorsione restituendo `undefined`, né la trasforma in un ciclo finito: garantire la terminazione (caso base + passo ricorsivo che si avvicina al caso base) è responsabilità di chi scrive la funzione.

</div>

## Domanda 2

**Variabili e scope: shadowing.** Che cosa stampa il seguente codice?

```js
let x = 10;
function cambia(x) {
    x = 20;
}
cambia(x);
console.log(x);
```

<div class="affiancati">

| Opzione | Risposte |
| ------- | -------: |
| `10` {corretta} | 40% (21) |
| `20` | 46% (24) |
| `undefined` | 6% (3) |
| *Nessuna delle risposte è corretta* | 0% (0) |
| *in bianco* | 8% (4) |

|||

**Soluzione:** `10`

Il parametro formale `x` della funzione `cambia(x)` è una **variabile locale** che nasconde (fa *shadowing* su) la variabile globale `x`. Inoltre i numeri sono passati **per valore**: l'assegnazione `x = 20` modifica solo il parametro locale e non ha alcun effetto sulla variabile globale `x`, che resta `10`.

**Errori comuni.** `20` si ottiene se si confonde il parametro locale `x` con la variabile globale omonima; `undefined` si avrebbe solo se si stampasse il valore restituito da `cambia(x)` (che non ha `return`).

</div>

## Domanda 3

**Array: indice oltre la lunghezza.** Dato l'array `let a = [10, 20, 30];`, che cosa accade in JavaScript se si legge `a[3]`?

<div class="affiancati">

| Opzione | Risposte |
| ------- | -------: |
| Leggere `a[3]` restituisce `undefined` {corretta} | 87% (45) |
| Genera un errore bloccante perché l'indice supera la lunghezza iniziale | 6% (3) |
| Leggere `a[3]` restituisce `0` | 4% (2) |
| *Nessuna delle risposte è corretta* | 0% (0) |
| *in bianco* | 4% (2) |

|||

**Soluzione:** Leggere `a[3]` restituisce `undefined`

Con 3 elementi gli indici validi sono `0`, `1` e `2` (l'ultimo indice è `a.length - 1`). In JavaScript leggere oltre la fine di un array non genera un errore e non restituisce `0`, ma restituisce `undefined`.

**Errori comuni.** In altri linguaggi leggere oltre la fine di un array genera un errore bloccante, ma in JavaScript no; allo stesso modo non viene restituito `0` come valore predefinito.

</div>

## Domanda 4

**Array: passaggio per riferimento.** Che cosa stampa il seguente codice?

```js
let a = [1, 2, 3];
let b = a;
b[0] = 9;
console.log(a[0], b[0]);
```

<div class="affiancati">

| Opzione | Risposte |
| ------- | -------: |
| `9 9` {corretta} | 40% (21) |
| `1 9` | 44% (23) |
| `1 1` | 4% (2) |
| *Nessuna delle risposte è corretta* | 6% (3) |
| *in bianco* | 6% (3) |

|||

**Soluzione:** `9 9`

Gli array sono gestiti **per riferimento**: `let b = a` non crea una copia indipendente dell'array, ma copia il riferimento allo **stesso** array in memoria. Modificare `b[0] = 9` cambia quindi anche `a[0]`, per cui entrambi valgono `9`.

**Errori comuni.** `1 9` si otterrebbe se l'assegnazione `let b = a` creasse una copia indipendente come avviene per i tipi primitivi (numeri, stringhe, booleani); `1 1` ignora invece la modifica `b[0] = 9`.

</div>

## Domanda 5

**Matrici: numero di colonne.** In JavaScript una matrice `m` è rappresentata come un array di array (in cui ogni elemento `m[i]` è una riga). Quale espressione indica il numero di **colonne** della prima riga?

<div class="affiancati">

| Opzione | Risposte |
| ------- | -------: |
| `m[0].length` {corretta} | 67% (35) |
| `m.length` | 10% (5) |
| `m.columns` | 4% (2) |
| *Nessuna delle risposte è corretta* | 0% (0) |
| *in bianco* | 19% (10) |

|||

**Soluzione:** `m[0].length`

In un array di array:
- `m.length` è il numero di **righe** (quanti sotto-array contiene `m`);
- `m[0]` è la prima riga (un array), quindi `m[0].length` è il numero di elementi della prima riga, cioè il numero di **colonne**.

**Errori comuni.** `m.length` indica il numero di righe (non di colonne); `m.columns` non è una proprietà esistente sugli array JavaScript (restituisce `undefined`).

</div>

## Domanda 6

**Array associativi: ciclo `for ... in`.** In un ciclo `for (let k in voti)` applicato all'array associativo `let voti = { Anna: 28, Luca: 24 };`, che cosa contiene la variabile `k`?

<div class="affiancati">

| Opzione | Risposte |
| ------- | -------: |
| `k` contiene una chiave (prima `"Anna"`, poi `"Luca"`) {corretta} | 63% (33) |
| `k` contiene un valore (`28`, poi `24`) | 17% (9) |
| `k` contiene una chiave (prima `28`, poi `24`) | 6% (3) |
| `k` contiene un valore (`"Anna"`, poi `"Luca"`) | 6% (3) |
| *in bianco* | 8% (4) |

|||

**Soluzione:** `k` contiene una chiave (prima `"Anna"`, poi `"Luca"`)

Il ciclo `for ... in` assegna alla variabile `k` le **chiavi** (nomi delle proprietà, cioè stringhe) dell'oggetto/array associativo, non i valori. Per leggere il voto associato alla chiave `k` si usa poi `voti[k]` (con le parentesi quadre, non `voti.k`).

**Errori comuni.** `28` e `24` sono i **valori** associati alle proprietà, non ciò che viene assegnato a `k` dal ciclo `for ... in`; `"Anna"` e `"Luca"` sono invece le **chiavi**, non i valori.

</div>

## Domanda 7

**Stringhe: `split()` senza separatore.** Che cosa stampa il seguente codice?

```js
let nome = "Anna";
let parti = nome.split("-");
console.log(parti);
```

<div class="affiancati">

| Opzione | Risposte |
| ------- | -------: |
| `["Anna"]` {corretta} | 21% (11) |
| `["A", "n", "n", "a"]` | 33% (17) |
| Genera un errore | 10% (5) |
| *Nessuna delle risposte è corretta* | 15% (8) |
| *in bianco* | 21% (11) |

|||

**Soluzione:** `["Anna"]`

`nome.split("-")` divide la stringa a ogni occorrenza del separatore `"-"`. Poiché `"-"` **non compare** in `"Anna"`, la stringa non viene spezzata e `split` restituisce un array di **un solo elemento** contenente la stringa intera: `["Anna"]`.

**Errori comuni.** `["A", "n", "n", "a"]` si ottiene solo passando la stringa vuota `nome.split("")`. Quando il separatore non è presente, `split` non genera un errore: lascia la stringa intera come unico elemento dell'array.

</div>

## Domanda 8

**Oggetti: riferimento a metodo vs invocazione.** Dato un oggetto `persona` che possiede un metodo `saluta`, qual è la differenza tra scrivere `persona.saluta` e `persona.saluta()`?

<div class="affiancati">

| Opzione | Risposte |
| ------- | -------: |
| `persona.saluta` fa riferimento alla funzione stessa senza eseguirla, mentre `persona.saluta()` la invoca (esegue il metodo) {corretta} | 85% (44) |
| Non c'è alcuna differenza: le parentesi tonde sono facoltative quando il metodo non ha parametri | 2% (1) |
| `persona.saluta` esegue il metodo, mentre `persona.saluta()` genera un errore di sintassi | 4% (2) |
| *Nessuna delle risposte è corretta* | 0% (0) |
| *in bianco* | 10% (5) |

|||

**Soluzione:** `persona.saluta` fa riferimento alla funzione stessa senza eseguirla, mentre `persona.saluta()` la invoca (esegue il metodo)

Le parentesi tonde `()` sono indispensabili per **eseguire** un metodo (anche quando non accetta parametri). Ometterle accede alla proprietà e restituisce la funzione stessa, senza eseguirne il corpo.

**Errori comuni.** Le parentesi tonde non sono facoltative nemmeno quando il metodo non ha parametri: senza `()` la funzione non viene eseguita, mentre con `()` viene invocata normalmente (senza generare errori di sintassi).

</div>

## Domanda 9

**Array: `new Array(3)`.** Dopo l'istruzione `let a = new Array(3);`, che cosa contiene l'array `a`?

<div class="affiancati">

| Opzione | Risposte |
| ------- | -------: |
| Tre posizioni vuote: leggendo `a[0]`, `a[1]` o `a[2]` si ottiene `undefined` {corretta} | 79% (41) |
| Un solo elemento, il numero `3` | 8% (4) |
| I tre numeri `0`, `1` e `2` | 6% (3) |
| *Nessuna delle risposte è corretta* | 2% (1) |
| *in bianco* | 6% (3) |

|||

**Soluzione:** Tre posizioni vuote: leggendo `a[0]`, `a[1]` o `a[2]` si ottiene `undefined`

Con un solo argomento numerico, `new Array(3)` crea un array di lunghezza `3` (`a.length === 3`) le cui posizioni non contengono ancora alcun valore: leggendo `a[0]`, `a[1]` o `a[2]` si ottiene `undefined`.

**Errori comuni.** `[3]` (con le parentesi quadre) crea un array di un solo elemento contenente il numero `3`, mentre `new Array(3)` usa `3` come lunghezza; le posizioni inoltre restano vuote e non vengono riempite automaticamente con gli indici `0, 1, 2`.

</div>

## Modulo A: la prova

Seconda parte della simulazione: **programmi JavaScript da completare** scegliendo, per ogni menu a tendina, il frammento di codice corretto.

- 3 esercizi da 10 punti (**matrici**, **ricorsione**, **oggetti**), 30 minuti
- 4 menu a tendina per esercizio, da 2.5 punti ciascuno
- risposta errata −0.75, lasciata in bianco 0
- nella prova vera ci saranno 5 domande da 6 punti (30 punti in 45 minuti)

| Esercizio | Argomento | Menu | Punti per menu |
| --------- | --------- | ---: | -------------: |
| [1](#modulo-a---esercizio-1-matrici) | Matrici: simmetria e diagonale secondaria | 4 | 2.5 |
| [2](#modulo-a---esercizio-2-ricorsione) | Ricorsione: potenze in un array | 4 | 2.5 |
| [3](#modulo-a---esercizio-3-oggetti) | Oggetti: metodi e `this` | 4 | 2.5 |

## Modulo A: come è andata

- **48** studenti hanno completato la prova (miglior tentativo per studente; 51 consegne totali)
- punteggio medio: **17.9** su 30; mediana **20.25**
- punteggio ≥ 18/30: **26** su 48 (**54%**)

| Esercizio | Argomento | Risposte corrette (media sui 4 menu) |
| --------- | --------- | -----------------------------------: |
| [1](#modulo-a---esercizio-1-soluzione) | Matrici | 71% |
| [2](#modulo-a---esercizio-2-soluzione) | Ricorsione | 61% |
| [3](#modulo-a---esercizio-3-soluzione) | Oggetti | 71% |

Vediamo gli esercizi e i singoli menu uno per uno.

## Modulo A - Esercizio 1: matrici

Scrivere un programma in JavaScript che definisca una funzione `eSimmetrica(M)` che, data una matrice quadrata `M` (array di array di numeri), restituisce `true` se la matrice è simmetrica rispetto alla diagonale principale (`M[i][j] === M[j][i]` per ogni coppia di indici `i, j`) e `false` altrimenti.

![Due matrici 3 per 3 con la diagonale principale tratteggiata. A sinistra una matrice simmetrica, con righe (1, 7, 3), (7, 4, 9), (3, 9, 8): gli elementi in posizione speculare rispetto alla diagonale sono uguali. A destra una matrice non simmetrica, con righe (1, 7, 3), (2, 4, 9), (3, 9, 8): l'elemento in riga 0 colonna 1 vale 7 ma quello in riga 1 colonna 0 vale 2.](immagini/matrici.svg)

Nel programma principale, data una matrice quadrata 3×3:

- calcolare e stampare la somma degli elementi sulla diagonale secondaria (dall'angolo in alto a destra a quello in basso a sinistra)
- chiamare `eSimmetrica(M)` e stampare se la matrice è simmetrica oppure no

Esempio (`M = [[2, 5, 1], [5, 3, 4], [1, 4, 6]]`):

```
Somma diagonale secondaria: 5
La matrice è simmetrica
```

## Modulo A - Esercizio 1: soluzione

```js
function eSimmetrica(M) {
  for (let i = 0; i < M.length; i++) {
    for (let j = i + 1; j < M[i].length; j++) {
      if (M[i][j] !== M[j][i]) {
        return false;
      }
    }
  }
  return true;
}

let M = [
  [2, 5, 1],
  [5, 3, 4],
  [1, 4, 6]
];

let somma = 0;
for (let i = 0; i < M.length; i++) {
  somma += M[i][M.length - 1 - i];
}
console.log("Somma diagonale secondaria: " + somma);
let esito = eSimmetrica(M) ? "La matrice è simmetrica" : "La matrice non è simmetrica";
console.log(esito);
```

<div class="affiancati">

| Menu 1 | Risposte |
| ------ | -------: |
| `M[i].length` {corretta} | 69% (33) |
| `M[i].length - 1` | 25% (12) |
| `i` | 4% (2) |
| `0` | 0% (0) |
| *in bianco* | 2% (1) |

|||

Il ciclo interno scorre le colonne a destra della diagonale, da `i + 1` fino all'ultima colonna della riga `i` (indice `M[i].length - 1`), quindi la condizione è `j < M[i].length`.
- `M[i].length - 1` salterebbe sempre l'ultima colonna
- con `j < i` o `j < 0` il ciclo non entrerebbe mai (poiché `j` parte da `i + 1`)

</div>

<div class="affiancati">

| Menu 2 | Risposte |
| ------ | -------: |
| `M[i][j] !== M[j][i]` {corretta} | 79% (38) |
| `M[i][j] === M[j][i]` | 8% (4) |
| `M[i][i] !== M[j][j]` | 2% (1) |
| `M[i][j] !== M[i][j + 1]` | 8% (4) |
| *in bianco* | 2% (1) |

|||

Una matrice è simmetrica se ogni elemento sopra la diagonale coincide con il suo simmetrico sotto la diagonale: appena si trova una coppia **diversa** (`!==`), si può restituire subito `false`.
- `===` restituirebbe `false` alla prima coppia uguale
- `M[i][i] !== M[j][j]` confronta gli elementi sulla diagonale principale tra loro
- `M[i][j] !== M[i][j + 1]` confronta due elementi adiacenti sulla stessa riga

</div>

<div class="affiancati">

| Menu 3 | Risposte |
| ------ | -------: |
| `true` {corretta} | 96% (46) |
| `false` | 0% (0) |
| `M` | 2% (1) |
| `0` | 0% (0) |
| *in bianco* | 2% (1) |

|||

Se entrambi i cicli terminano senza aver mai incontrato una coppia asimmetrica, tutte le coppie sono uguali e la funzione restituisce `true`.

</div>

<div class="affiancati">

| Menu 4 | Risposte |
| ------ | -------: |
| `M[i][M.length - 1 - i]` {corretta} | 42% (20) |
| `M[i][i]` | 8% (4) |
| `M[i][M.length - i]` | 29% (14) |
| `M[M.length - 1][i]` | 2% (1) |
| *in bianco* | 19% (9) |

|||

Sulla **diagonale secondaria**, alla riga `i` corrisponde la colonna `M.length - 1 - i`: per una 3×3 sono `M[0][2]`, `M[1][1]`, `M[2][0]`.
- `M[i][M.length - i]` sfora di 1 (per `i = 0` legge `M[0][3]`, cioè `undefined`)
- `M[i][i]` è la diagonale **principale**
- `M[M.length - 1][i]` somma l'ultima riga

**Verifica** con `M = [[2, 5, 1], [5, 3, 4], [1, 4, 6]]`: diagonale secondaria `1 + 3 + 1 = 5`; le coppie simmetriche `(5, 5)`, `(1, 1)` e `(4, 4)` coincidono, quindi `eSimmetrica(M)` restituisce `true`.

</div>

## Modulo A - Esercizio 2: ricorsione

Scrivere un programma in JavaScript che definisca una funzione **ricorsiva** `potenza(base, esp)` che calcola `base` elevato a `esp` (dove `esp` è un intero `>= 0`), senza usare cicli né l'operatore `**`.

Nel programma principale:

- leggere da tastiera una base `b` e un esponente massimo `n` (`>= 0`)
- costruire un array `potenze` contenente le potenze di `b` da esponente `0` a `n` usando la funzione `potenza`
- stamparle separate da virgola

Esempio (`b = 2`, `n = 4`):

```
Potenze di 2: 1, 2, 4, 8, 16
```

## Modulo A - Esercizio 2: soluzione

```js
function potenza(base, esp) {
  if (esp === 0) {
    return 1;
  }
  return base * potenza(base, esp - 1);
}

let b = Number(prompt("Base:"));
let n = Number(prompt("Esponente massimo (>= 0):"));
let potenze = [];
for (let i = 0; i <= n; i++) {
  potenze[i] = potenza(b, i);
}
console.log("Potenze di " + b + ": " + potenze.join(", "));
```

<div class="affiancati">

| Menu 1 | Risposte |
| ------ | -------: |
| `esp === 0` {corretta} | 65% (31) |
| `base === 0` | 6% (3) |
| `esp === 1` | 6% (3) |
| `esp < 0` | 23% (11) |
| *in bianco* | 0% (0) |

|||

È la condizione del **caso base**: la ricorsione diminuisce `esp` di 1 a ogni chiamata fino a `0`.
- `esp < 0` non verrebbe mai raggiunta partendo da `esp >= 0` (ricorsione infinita)
- `esp === 1` fallirebbe subito alla prima chiamata del ciclo (`potenza(b, 0)`), causando ricorsione infinita
- `base === 0` controlla la base invece dell'esponente

</div>

<div class="affiancati">

| Menu 2 | Risposte |
| ------ | -------: |
| `1` {corretta} | 60% (29) |
| `0` | 25% (12) |
| `base` | 6% (3) |
| `esp` | 8% (4) |
| *in bianco* | 0% (0) |

|||

Qualunque numero elevato a `0` vale `1`, ed `1` è l'elemento neutro della moltiplicazione.
- restituire `0` azzererebbe tutto il prodotto finale
- restituire `base` moltiplicherebbe per `base` una volta di troppo

</div>

<div class="affiancati">

| Menu 3 | Risposte |
| ------ | -------: |
| `base * potenza(base, esp - 1)` {corretta} | 77% (37) |
| `base + potenza(base, esp - 1)` | 0% (0) |
| `esp * potenza(base, esp - 1)` | 6% (3) |
| `base * potenza(base - 1, esp)` | 6% (3) |
| *in bianco* | 10% (5) |

|||

È la traduzione diretta di `base^esp = base * base^(esp - 1)`: si moltiplica `base` per la potenza con esponente ridotto di `1`.
- `+` somma invece di moltiplicare
- `esp * ...` moltiplica per l'esponente invece che per la base
- `potenza(base - 1, esp)` riduce la base invece dell'esponente (non raggiunge mai `esp === 0`)

</div>

<div class="affiancati">

| Menu 4 | Risposte |
| ------ | -------: |
| `potenza(b, i)` {corretta} | 44% (21) |
| `potenza(i, b)` | 2% (1) |
| `potenza(b, n)` | 46% (22) |
| `b * i` | 2% (1) |
| *in bianco* | 6% (3) |

|||

A ogni giro del ciclo `for`, `i` rappresenta l'esponente corrente (da `0` a `n`), quindi si calcola `b^i` chiamando `potenza(b, i)`.
- `potenza(b, n)` inserisce sempre lo stesso valore (`b^n`) in tutte le celle
- `potenza(i, b)` scambia base ed esponente (`i^b`)

**Verifica** con `b = 2, n = 4`: `potenza(2, 0) = 1`, `potenza(2, 1) = 2`, `potenza(2, 2) = 4`, `potenza(2, 3) = 8`, `potenza(2, 4) = 16`.

</div>

## Modulo A - Esercizio 3: oggetti

Scrivere un programma in JavaScript che definisca un oggetto `studente` con le proprietà `nome` (stringa) e `voti` (array di voti numerici) e due **metodi**:

- `aggiungiVoto(v)`, che aggiunge il voto `v` in fondo all'array `voti` dell'oggetto solo se `v` è compreso tra 18 e 30 (estremi inclusi)
- `media()`, che calcola e restituisce la media aritmetica dei voti memorizzati nell'oggetto

Nel programma principale, chiamare `aggiungiVoto` prima con `26` e poi con `15`, quindi stampare il nome dello studente, l'elenco dei voti registrati e la loro media.

Esempio (`nome = "Anna"`, `voti = [24, 28, 30]`):

```
Studente: Anna
Voti registrati: 24, 28, 30, 26
Media: 27
```

## Modulo A - Esercizio 3: soluzione

```js
let studente = {
  nome: "Anna",
  voti: [24, 28, 30],
  aggiungiVoto: function(v) {
    if (v >= 18 && v <= 30) {
      this.voti[this.voti.length] = v;
    }
  },
  media: function() {
    let somma = 0;
    for (let i = 0; i < this.voti.length; i++) {
      somma += this.voti[i];
    }
    return somma / this.voti.length;
  }
};

studente.aggiungiVoto(26);
studente.aggiungiVoto(15);
console.log("Studente: " + studente.nome);
console.log("Voti registrati: " + studente.voti.join(", "));
console.log("Media: " + studente.media());
```

<div class="affiancati">

| Menu 1 | Risposte |
| ------ | -------: |
| `this.voti[this.voti.length] = v` {corretta} | 71% (34) |
| `voti[voti.length] = v` | 21% (10) |
| `this.voti = v` | 2% (1) |
| `this.voti[0] = v` | 0% (0) |
| *in bianco* | 6% (3) |

|||

All'interno di un metodo si accede alle proprietà dell'oggetto tramite `this`. Per aggiungere un elemento in fondo all'array `this.voti`, lo si scrive nella prima posizione libera `this.voti.length`.
- `voti[voti.length] = v` senza `this` cerca una variabile inesistente `voti` (errore)
- `this.voti = v` sovrascrive l'intero array con un singolo numero
- `this.voti[0] = v` sostituisce il primo voto invece di aggiungerne uno in fondo

</div>

<div class="affiancati">

| Menu 2 | Risposte |
| ------ | -------: |
| `this.voti.length` {corretta} | 75% (36) |
| `voti.length` | 19% (9) |
| `this.length` | 2% (1) |
| `this.voti` | 0% (0) |
| *in bianco* | 4% (2) |

|||

Il ciclo scorre tutti gli elementi dell'array `voti` appartenente all'oggetto corrente, quindi serve `this.voti.length`.
- `voti.length` manca di `this`
- `this.length` è `undefined` perché `studente` è un oggetto, non un array

</div>

<div class="affiancati">

| Menu 3 | Risposte |
| ------ | -------: |
| `this.voti[i]` {corretta} | 79% (38) |
| `this.voti` | 0% (0) |
| `voti[i]` | 15% (7) |
| `this[i]` | 2% (1) |
| *in bianco* | 4% (2) |

|||

Si somma all'accumulatore l'`i`-esimo voto memorizzato nell'array `this.voti`.
- `voti[i]` manca di `this`
- `this[i]` cerca una proprietà numerica sull'oggetto `studente` (`undefined`)
- `this.voti` è l'intero array, non il singolo elemento

</div>

<div class="affiancati">

| Menu 4 | Risposte |
| ------ | -------: |
| `studente.media()` {corretta} | 58% (28) |
| `studente.media` | 19% (9) |
| `media(studente)` | 17% (8) |
| `this.media()` | 4% (2) |
| *in bianco* | 2% (1) |

|||

Nel programma principale si invoca il metodo sull'oggetto `studente` usando la dot notation e le parentesi tonde `()`.
- `studente.media` senza parentesi stampa il codice della funzione anziché eseguirla (vedi domanda 8 di conoscenze di base)
- `media(studente)` cerca una funzione globale inesistente
- `this.media()` fuori dall'oggetto non si riferisce a `studente`

**Verifica:** `26` è compreso tra 18 e 30 e viene aggiunto (`[24, 28, 30, 26]`), mentre `15` viene scartato. La media è `(24 + 28 + 30 + 26) / 4 = 108 / 4 = 27`.

</div>

## Modulo B: la prova

Terza parte della simulazione: **domande con due menu a tendina** sulla seconda metà del Modulo B.

- 3 domande da 10 punti (**grafi**, **alberi**, **automi**), 20 minuti
- 2 menu a tendina per domanda, da 5 punti ciascuno
- risposta errata −1.5, lasciata in bianco 0
- nella prova vera ci saranno 5 domande da 6 punti (30 punti in 30 minuti)

| Domanda | Argomento | Menu | Punti per menu |
| ------- | --------- | ---: | -------------: |
| [1](#modulo-b---domanda-1-grafi) | Grafi orientati: cicli, connessione forte e distanza | 2 | 5 |
| [2](#modulo-b---domanda-2-alberi) | Alberi binari: visita simmetrica e posticipata | 2 | 5 |
| [3](#modulo-b---domanda-3-automi) | Automi a stati finiti: linguaggio e accettazione | 2 | 5 |

## Modulo B: come è andata

- **46** studenti hanno completato la prova
- punteggio medio: **14.5** su 30; mediana **15.25**
- punteggio ≥ 18/30: **16** su 46 (**35%**)

| Domanda | Argomento | Risposte corrette (media sui 2 menu) |
| ------- | --------- | -----------------------------------: |
| [1](#modulo-b---domanda-1-soluzione) | Grafi | 73% |
| [2](#modulo-b---domanda-2-soluzione) | Alberi | 49% |
| [3](#modulo-b---domanda-3-soluzione) | Automi | 51% |

## Modulo B - Domanda 1: grafi

Si consideri il grafo orientato G = (V, E) mostrato in figura, con insieme dei vertici V = {A, B, C, D, E} e insieme degli archi orientati E = {(A, B), (A, D), (B, C), (C, A), (C, E), (D, B), (D, E)}.

![Grafo orientato G con vertici A, B, C, D, E e archi orientati: da A verso B e D; da B verso C; da C verso A ed E; da D verso B ed E; da E non esce nessun arco.](immagini/grafo.svg)

- Il grafo G: `contiene almeno un ciclo ma non è fortemente connesso`, `è aciclico e non è fortemente connesso`, `contiene almeno un ciclo ed è fortemente connesso`, `è aciclico ed è fortemente connesso`
- La distanza dal vertice **D** al vertice **A** è: `3`, `2`, `4`, `infinita (non esiste un cammino)`

## Modulo B - Domanda 1: soluzione

<div class="affiancati">

| Menu 1 | Risposte |
| ------ | -------: |
| `contiene almeno un ciclo ma non è fortemente connesso` {corretta} | 72% (33) |
| `è aciclico e non è fortemente connesso` | 15% (7) |
| `contiene almeno un ciclo ed è fortemente connesso` | 11% (5) |
| `è aciclico ed è fortemente connesso` | 2% (1) |
| *in bianco* | 0% (0) |

|||

Si controllano le due proprietà una alla volta:

- **Cicli:** il grafo **non** è aciclico, perché contiene ad esempio il ciclo diretto `A → B → C → A` (lunghezza 3) e anche `A → D → B → C → A` (lunghezza 4).
- **Connessione forte:** un grafo orientato è fortemente connesso se per **ogni** coppia ordinata di vertici `(u, v)` esiste un cammino diretto da `u` a `v`. Qui dal vertice **E** non esce alcun arco (grado di uscita 0), quindi da E non è possibile raggiungere nessun altro vertice: il grafo è debolmente connesso, ma **non fortemente connesso**.

</div>

<div class="affiancati">

| Menu 2 | Risposte |
| ------ | -------: |
| `3` {corretta} | 74% (34) |
| `2` | 4% (2) |
| `4` | 7% (3) |
| `infinita (non esiste un cammino)` | 15% (7) |
| *in bianco* | 0% (0) |

|||

La **distanza** tra due vertici è la lunghezza — cioè il numero di **archi** — del cammino diretto più breve che li collega.

Da **D** escono due archi:
- `D → E` porta in un vicolo cieco (da E non escono archi)
- `D → B → C → A` raggiunge A attraversando **3** archi: `(D, B)`, `(B, C)` e `(C, A)`

**Errori comuni.**
- `infinita` ignora che da `D` si può raggiungere `A` passando per `B` e `C` (`D → B → C → A`)
- `4` è il numero di *vertici* del cammino, non la lunghezza (che conta gli *archi*)
- `2` (o `1`) si ottiene percorrendo archi contromano: esiste `(A, D)`, non `(D, A)`

</div>

## Modulo B - Domanda 2: alberi

Si consideri l'albero binario mostrato in figura, dove il nodo **A** è la radice.

![Albero binario con radice A: A ha figlio sinistro B e figlio destro C; B ha figlio sinistro D e figlio destro E; E ha solo il figlio sinistro G; C ha solo il figlio destro F; le foglie sono D, G ed F.](immagini/albero.svg)

- La sequenza dei nodi ottenuta con la **visita simmetrica (inorder)** è: `D B G E A C F`, `D B E G A C F`, `D G E B A C F`, `D B G E A F C`
- La sequenza ottenuta con la **visita posticipata (postorder)** è: `D G E B F C A`, `D E G B F C A`, `G D E B F C A`, `D G E B C F A`

## Modulo B - Domanda 2: soluzione

<div class="affiancati">

| Menu 1 | Risposte |
| ------ | -------: |
| `D B G E A C F` {corretta} | 39% (18) |
| `D B E G A C F` | 15% (7) |
| `D G E B A C F` | 15% (7) |
| `D B G E A F C` | 28% (13) |
| *in bianco* | 2% (1) |

|||

Nella **visita simmetrica (inorder)** l'ordine è: **sottoalbero sinistro → radice → sottoalbero destro**.

1. **Sottoalbero sinistro di A (radice B):**
   - sinistra di B: `D`
   - radice: `B`
   - destra di B (radice E): sinistra di E è `G`, poi radice `E`, destra vuota → `G E`
   - risultato: `D B G E`
2. **Radice:** `A`
3. **Sottoalbero destro di A (radice C):**
   - sinistra di C vuota, radice `C`, destra di C è `F` → `C F`

Unendo tutto: **`D B G E A C F`**.

**Errori comuni.** Scambiare il verso dei figli unici: `G` è figlio **sinistro** di `E` (quindi precede `E`), mentre `F` è figlio **destro** di `C` (quindi segue `C`).

</div>

<div class="affiancati">

| Menu 2 | Risposte |
| ------ | -------: |
| `D G E B F C A` {corretta} | 59% (27) |
| `D E G B F C A` | 11% (5) |
| `G D E B F C A` | 15% (7) |
| `D G E B C F A` | 7% (3) |
| *in bianco* | 9% (4) |

|||

Nella **visita posticipata (postorder)** l'ordine è: **sottoalbero sinistro → sottoalbero destro → radice**.

1. **Sottoalbero sinistro di A (radice B):**
   - sinistra di B: `D`
   - destra di B (radice E): sinistra `G`, destra vuota, radice `E` → `G E`
   - radice `B` → `D G E B`
2. **Sottoalbero destro di A (radice C):**
   - sinistra vuota, destra `F`, radice `C` → `F C`
3. **Radice:** `A`

Unendo tutto: **`D G E B F C A`**. La radice `A` compare sempre per **ultima** (e ogni nodo compare dopo tutti i suoi figli).

**Errori comuni.**
- `G D E B F C A` visita la foglia più profonda `G` prima di `D`, ma `D` è il sottoalbero sinistro di `B` e viene visitato interamente prima del sottoalbero destro (`E` e `G`)
- `D E G B F C A` mette `E` prima del proprio figlio `G`
- `D G E B C F A` mette `C` prima del proprio figlio `F`

</div>

## Modulo B - Domanda 3: automi

Si consideri l'automa a stati finiti mostrato in figura, definito sull'alfabeto Σ = {0, 1}, con insieme degli stati Q = {q₀, q₁, q₂}, stato iniziale **q₀** e insieme degli stati finali F = {q₂}.

![Automa a stati finiti con stati q0 (iniziale), q1 e q2 (finale, doppio cerchio) sull'alfabeto {0, 1}: da q0 con 0 si resta in q0 e con 1 si va in q1; da q1 con 0 si va in q2 e con 1 si va in q0; da q2 con 0 si resta in q2 e con 1 si va in q0.](immagini/automa.svg)

- L'automa è: `deterministico e riconosce le stringhe con un numero dispari di 1 che terminano con 0`, `deterministico e riconosce le stringhe che contengono la sottostringa 10`, `non deterministico e riconosce le stringhe con un numero dispari di 1 che terminano con 0`, `deterministico e riconosce le stringhe con un numero pari di 1 che terminano con 0`
- Tra le seguenti, la stringa **accettata** dall'automa è: `010110`, `1010`, `1011`, `000`

## Modulo B - Domanda 3: soluzione

<div class="affiancati">

| Menu 1 | Risposte |
| ------ | -------: |
| `deterministico e riconosce le stringhe con un numero dispari di 1 che terminano con 0` {corretta} | 43% (20) |
| `deterministico e riconosce le stringhe che contengono la sottostringa 10` | 13% (6) |
| `non deterministico e riconosce le stringhe con un numero dispari di 1 che terminano con 0` | 15% (7) |
| `deterministico e riconosce le stringhe con un numero pari di 1 che terminano con 0` | 0% (0) |
| *in bianco* | 28% (13) |

|||

- **Determinismo:** da ogni stato esce **esattamente una** transizione per `0` e una per `1` (mai più di una per lo stesso simbolo), quindi è **deterministico (ASFD)**.
- **Significato degli stati:** ogni `1` letto alterna tra numero **pari** di `1` (`q₀`) e numero **dispari** di `1` (`q₁`); leggere `0` non cambia la parità degli `1` (da `q₀` si resta in `q₀`, da `q₁` o `q₂` si va/resta in `q₂`).

| Stato | Significato |
| ----- | ----------- |
| `q₀` (iniziale) | numero **pari** di `1` letti finora |
| `q₁` | numero **dispari** di `1` e ultimo simbolo `1` |
| `q₂` (finale) | numero **dispari** di `1` e ultimo simbolo **`0`** |

**Errori comuni.**
- Pensare che sia **non deterministico** perché più archi con lo stesso simbolo *entrano* nello stesso stato (`q₀` o `q₂`): il determinismo guarda solo gli archi in **uscita** da ciascuno stato.
- Pensare che riconosca «le stringhe che contengono `10`» guardando solo `q₀ —1→ q₁ —0→ q₂`, dimenticando che un successivo `1` riporta da `q₂` in `q₀`.

</div>

<div class="affiancati">

| Menu 2 | Risposte |
| ------ | -------: |
| `010110` {corretta} | 59% (27) |
| `1010` | 7% (3) |
| `1011` | 7% (3) |
| `000` | 0% (0) |
| *in bianco* | 28% (13) |

|||

Tracciamo le quattro stringhe a partire dallo stato iniziale `q₀`:

| Stringa | Percorso | Stato finale | Esito |
| ------- | -------- | :----------: | :---: |
| `010110` {corretta} | `q₀ → q₀ → q₁ → q₂ → q₀ → q₁ → q₂` | `q₂ ∈ F` | accettata |
| `1010` | `q₀ → q₁ → q₂ → q₀ → q₀` | `q₀ ∉ F` | rifiutata |
| `1011` | `q₀ → q₁ → q₂ → q₀ → q₁` | `q₁ ∉ F` | rifiutata |
| `000` | `q₀ → q₀ → q₀ → q₀` | `q₀ ∉ F` | rifiutata |

Solo `010110` termina nello stato finale `q₂` (ha tre `1`, numero dispari, e finisce con `0`).

</div>
