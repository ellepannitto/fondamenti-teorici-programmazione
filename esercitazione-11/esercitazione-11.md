# Esercitazione 11 - 09/12

Argomenti: **ripasso** della seconda parte del corso.

- **array associativi** e **metodi**
- **matrici**
- **funzioni ricorsive** sugli array
- **numeri casuali** e array

## Indice degli esercizi

| Esercizio | Argomento |
| --------- | --------- |
| [Esercizio 1](#esercizio-1) | Array associativi e metodi: un dizionario di frequenza |
| [Esercizio 2](#esercizio-2) | Matrici: somme per riga e posizione del massimo |
| [Esercizio 3](#esercizio-3) | Ricorsione sugli array: `conta(v, x, i)` |
| [Esercizio 4](#esercizio-4) | Numeri casuali e array: dadi ed estrazioni |

## Esercizio 1

*Ripasso:* [Esercitazione 10, Recap 1 · Gli array associativi](../esercitazione-10/esercitazione-10-senza-soluzioni.html#recap-1-gli-array-associativi) e [Recap 2 · I metodi](../esercitazione-10/esercitazione-10-senza-soluzioni.html#recap-2-i-metodi).

Un **dizionario di frequenza** tiene il conto di quante volte compare ogni parola. È un oggetto con la chiave `parole`, un array associativo inizialmente vuoto; le operazioni sul dizionario sono i suoi **metodi**.

```js
let dizionario = {
  parole: {}
};
```

**A.** Aggiungere un metodo `aggiungi(parola)` che aumenta di 1 il conto di `parola` (se la parola è nuova, il conto diventa `1`).

**B.** Aggiungere un metodo `leggi(testo)` che riceve un testo in minuscolo, con le parole separate da uno spazio, e aggiunge al dizionario tutte le sue parole. Usare `split` e il metodo `aggiungi`.

**C.** Aggiungere un metodo `iniziaPer(lettera)` che restituisce un **array** con tutte le parole del dizionario che iniziano con `lettera`.

**D.** Aggiungere un metodo `piuFrequente()` che restituisce la parola che compare più volte (se sono più d'una, la prima inserita).

Ad esempio, dopo `dizionario.leggi("il cane corre e il gatto dorme");`:

| Espressione | Risultato atteso |
| ----------- | ---------------- |
| `dizionario.parole["il"]` | `2` |
| `dizionario.iniziaPer("c")` | `[ 'cane', 'corre' ]` |
| `dizionario.iniziaPer("z")` | `[]` |
| `dizionario.piuFrequente()` | `"il"` |

<details>
<summary>Soluzione</summary>

**Com'è fatto il dizionario.** Prima di scrivere i metodi conviene guardare cosa contiene l'oggetto. Ha una chiave `parole`, che è a sua volta un array associativo (parola → quante volte compare), e man mano che scriviamo i metodi si aggiungono altre chiavi, i cui valori sono **funzioni**:

```
dizionario
├── parole      →  { cane: 2, gatto: 1 }      (dati)
├── aggiungi    →  una funzione               (metodo)
├── leggi       →  una funzione               (metodo)
└── ...
```

Dentro un metodo, `this` significa «l'oggetto su cui il metodo è stato chiamato», cioè `dizionario`. Quindi `this.parole` si legge «la chiave `parole` **di me stesso**», e `this.aggiungi(...)` «il metodo `aggiungi` **di me stesso**». Il nome `parole` da solo non esiste: è una chiave del dizionario, non una variabile.

### A · `aggiungi(parola)`

Quando arriva una parola ci sono **due casi**:

- la parola **c'è già** tra le chiavi di `parole`: il suo conto aumenta di 1;
- la parola è **nuova**: si crea la chiave con conto `1`.

Per distinguere i due casi si usa `in`, che dice se una chiave esiste:

```js
// A.
dizionario.aggiungi = function (parola) {
  if (parola in this.parole) {
    this.parole[parola] = this.parole[parola] + 1;     // c'è già: +1
  } else {
    this.parole[parola] = 1;                           // è nuova: si crea con conto 1
  }
};

console.log(dizionario.parole);                 // {}
dizionario.aggiungi("cane");
dizionario.aggiungi("gatto");
dizionario.aggiungi("cane");
console.log(dizionario.parole);                 // { cane: 2, gatto: 1 }
```

Cosa succede a ogni chiamata:

| Chiamata | La parola c'è già? | `parole` dopo la chiamata |
| -------- | ------------------ | ------------------------- |
| `aggiungi("cane")` | no: si crea | `{ cane: 1 }` |
| `aggiungi("gatto")` | no: si crea | `{ cane: 1, gatto: 1 }` |
| `aggiungi("cane")` | sì: `+ 1` | `{ cane: 2, gatto: 1 }` |

Errori frequenti:

- scrivere `this.parole.parola`: dopo il punto il nome è preso **alla lettera**, quindi si cercherebbe una chiave che si chiama proprio `"parola"`. La parola è nella variabile `parola`, quindi servono le parentesi quadre: `this.parole[parola]`;
- scrivere `parole` senza `this`: errore, perché non esiste nessuna variabile `parole`;

### B · `leggi(testo)`

Il problema si divide in **due passi**: prima si passa dal testo a un array di parole, poi si aggiunge al dizionario ogni parola di quell'array. Il secondo passo non va riscritto: per una parola sola c'è già `aggiungi`.

Il primo passo lo fa `split`, che spezza una stringa ogni volta che incontra il separatore:

```js
let esempio = "il cane e il gatto".split(" ");
console.log(esempio);                           // [ 'il', 'cane', 'e', 'il', 'gatto' ]
```

Poi si scorre l'array e per ogni parola si chiama `aggiungi`:

```js
// B.
dizionario.leggi = function (testo) {
  let v = testo.split(" ");                     // passo 1: dal testo a un array di parole
  for (let i = 0; i < v.length; i++) {
    this.aggiungi(v[i]);                        // passo 2: una parola alla volta
  }
};
```

`aggiungi` non è una funzione «libera»: è una chiave del dizionario. Scrivere solo `aggiungi(v[i])` darebbe errore, perché non esiste nessuna funzione con quel nome fuori dall'oggetto. Si scrive `this.aggiungi(v[i])`: «chiama il **mio** metodo `aggiungi`».

Con `"il cane e il gatto"` `leggi` fa cinque chiamate: `aggiungi("il")`, `aggiungi("cane")`, `aggiungi("e")`, `aggiungi("il")` (la seconda volta il conto sale a `2`) e `aggiungi("gatto")`.

### C · `iniziaPer(lettera)`

Questo metodo **restituisce** un array. Si procede così:

1. si parte da un array vuoto, `risultato`;
2. si guardano tutte le parole del dizionario, una alla volta;
3. se la prima lettera della parola è `lettera`, la si aggiunge a `risultato`;
4. alla fine si restituisce `risultato`.

Le parole sono le **chiavi** di `this.parole`, che è un array associativo: non ci sono posizioni `0, 1, 2, ...`, quindi non si può usare il `for` con l'indice. Si usa `for ... in`, che a ogni giro assegna a `parola` **una chiave** (una stringa). La prima lettera di una stringa è `parola[0]`.

```js
// C.
dizionario.iniziaPer = function (lettera) {
  let risultato = [];
  for (let parola in this.parole) {             // a ogni giro, parola è una chiave
    if (parola[0] == lettera) {
      risultato[risultato.length] = parola;     // si aggiunge nella prima posizione libera
    }
  }
  return risultato;                             // fuori dal ciclo: dopo aver guardato tutte le parole
};
```

Con `parole` uguale a `{ il: 2, cane: 1, corre: 1, e: 1, gatto: 1, dorme: 1 }` e `lettera` uguale a `"c"`, il ciclo guarda `il` (no), `cane` (sì), `corre` (sì), `e` (no), `gatto` (no), `dorme` (no), e restituisce `[ 'cane', 'corre' ]`. Se nessuna parola inizia per la lettera, `risultato` resta vuoto e si restituisce `[]`.

Questo schema si chiama **filtro**: si parte da molti elementi e se ne trasportano in un array nuovo solo quelli che rispettano una condizione. È lo stesso schema che si usa sugli array, solo che qui si scorrono le chiavi.

### D · `piuFrequente()`

È la **ricerca del massimo**, ma sui **valori** (i conti) e ricordando anche **a quale chiave** appartengono. Servono due variabili: `volte`, il conto più alto trovato finora, e `migliore`, la parola a cui appartiene. A ogni parola si confronta il suo conto con `volte`: se è più alto si aggiornano **entrambe**.

```js
// D.
dizionario.piuFrequente = function () {
  let migliore = "";
  let volte = 0;                                // ogni conto è almeno 1: sarà sicuramente superato
  for (let parola in this.parole) {
    if (this.parole[parola] > volte) {
      migliore = parola;
      volte = this.parole[parola];
    }
  }
  return migliore;
};
```

Il confronto è con `>` e non con `>=`: a parità di conto la parola già trovata **non viene sostituita**, quindi vince la prima inserita, come chiede il testo.

### Provarlo

```js
dizionario.leggi("il cane corre e il gatto dorme");
console.log(dizionario.parole["il"]);           // 2
console.log(dizionario.iniziaPer("c"));         // [ 'cane', 'corre' ]
console.log(dizionario.iniziaPer("z"));         // []
console.log(dizionario.piuFrequente());         // il
```

### Cosa modificano e cosa restituiscono

`aggiungi` e `leggi` **modificano** il dizionario e non restituiscono nulla; `iniziaPer` e `piuFrequente` lo leggono soltanto e **restituiscono** un risultato. Una funzione senza `return` restituisce `undefined`: per questo `console.log(dizionario.aggiungi("cane"))` stamperebbe `undefined`. Non è un errore: `aggiungi` fa il suo lavoro, ma non ha niente da restituire.

### Con o senza parentesi

`dizionario.aggiungi`, **senza** parentesi, è soltanto il **contenuto** della chiave: la console scrive che lì c'è una funzione, ma non la esegue. `dizionario.aggiungi("cane")`, **con** le parentesi, la **esegue**. È la stessa differenza che c'è tra `pippo` e `pippo()` per una funzione normale. Per un cassetto: `dizionario.aggiungi` è aprirlo e guardare cosa c'è dentro, `dizionario.aggiungi("cane")` è tirare fuori la funzione e farle fare quello che c'è scritto. Per lo stesso motivo, se si stampa tutto il dizionario i metodi compaiono accanto a `parole`, come funzioni.

</details>

## Esercizio 2

*Ripasso:* [Esercitazione 9, Recap 3 · Le matrici](../esercitazione-9/esercitazione-9-senza-soluzioni.html#recap-3-le-matrici).

Una matrice contiene i punti fatti da alcune squadre: ogni **riga** è una squadra, ogni **colonna** una partita.

```js
let punti = [
  [3, 1, 0, 3],
  [1, 1, 3, 3],
  [0, 3, 1, 0]
];
```

**A.** Scrivere una funzione `totali(m)` che restituisce un **array** con la somma di ogni riga. Con `punti` restituisce `[ 7, 8, 4 ]`.

**B.** Usando `totali`, scrivere `vincitrice(m)` che restituisce l'**indice** della riga con la somma più alta. Con `punti` restituisce `1`.

**C.** Scrivere `posizioni(m, x)` che restituisce un array con tutte le posizioni in cui compare `x`, ciascuna scritta come array `[riga, colonna]`. Ad esempio `posizioni(punti, 0)` restituisce `[ [ 0, 2 ], [ 2, 0 ], [ 2, 3 ] ]`.

<details>
<summary>Soluzione</summary>

**Come si legge la matrice.** `punti` è un array di tre righe, e ogni riga è un array di quattro numeri. Quindi `punti.length` è `3` (le squadre), `punti[0].length` è `4` (le partite), `punti[1]` è la riga della squadra 1, cioè `[ 1, 1, 3, 3 ]`, e `punti[1][2]` è `3`: i punti della squadra 1 nella partita 2.

### A · `totali(m)`

Per ogni squadra (cioè per ogni **riga**) bisogna sommare tutti i suoi punti (cioè tutte le **colonne** di quella riga), e mettere la somma nell'array risultato. Serve quindi un ciclo **dentro** un altro:

- il ciclo esterno, su `i`, sceglie la riga;
- il ciclo interno, su `j`, scorre le colonne di quella riga e accumula la somma.

Ad esempio per la riga `0`, che è `[ 3, 1, 0, 3 ]`:

| `j` | `m[0][j]` | `somma` dopo |
| --- | --------- | ------------ |
| (inizio) | | `0` |
| `0` | `3` | `3` |
| `1` | `1` | `4` |
| `2` | `0` | `4` |
| `3` | `3` | `7` |

Finite le colonne, `7` è il totale della squadra 0 e si mette in `risultato[0]`. Poi si passa alla riga 1, e si riparte da `somma = 0`.

```js
// A.
function totali(m) {
  let risultato = [];
  for (let i = 0; i < m.length; i++) {          // per ogni riga (squadra)
    let somma = 0;                              // si riparte da 0 a ogni riga
    for (let j = 0; j < m[i].length; j++) {     // per ogni colonna di quella riga
      somma = somma + m[i][j];
    }
    risultato[i] = somma;                       // il totale della riga i va in posizione i
  }
  return risultato;
}

console.log(totali(punti));                     // [ 7, 8, 4 ]
```

Tre punti su cui si sbaglia spesso:

- `let somma = 0;` sta **dentro** il ciclo esterno, prima di quello interno. Se fosse fuori, la somma non verrebbe azzerata e i totali sarebbero cumulativi: `[ 7, 15, 19 ]`;
- il limite del ciclo interno è `m[i].length`, la lunghezza della **riga**, non `m.length`, che è il numero di righe;
- la somma va nel risultato **dopo** il ciclo interno, quando la riga è finita.

**Altri due modi di scriverla.** Il risultato è lo stesso, cambia il modo di costruirlo.

*Nella prima posizione libera.* Invece di `risultato[i]` si scrive in `risultato[risultato.length]`: all'inizio l'array è vuoto, quindi la lunghezza è `0` e si scrive in posizione `0`; poi la lunghezza è `1`, e si scrive in posizione `1`; e così via. Si scrive sempre nella prima posizione libera, e l'array cresce di uno a ogni riga.

*Scomponendo il problema.* La somma di **un** array di numeri è una funzione che si è già scritta molte volte. Ogni riga di una matrice è un array: basta chiamare quella funzione su ogni riga, e il ciclo annidato sparisce dalla funzione principale:

```js
function sommaArray(v) {
  let s = 0;
  for (let i = 0; i < v.length; i++) {
    s = s + v[i];
  }
  return s;
}

function totaliBis(m) {
  let risultato = [];
  for (let i = 0; i < m.length; i++) {
    risultato[i] = sommaArray(m[i]);            // m[i] è una riga, cioè un array
  }
  return risultato;
}

console.log(totaliBis(punti));                  // [ 7, 8, 4 ]
```

I cicli annidati ci sono ancora (uno è dentro `sommaArray`), ma ogni funzione fa una cosa sola, ed è più facile da leggere e da controllare. Quando un problema è difficile, vale la pena chiedersi se contiene un problema più piccolo che si sa già risolvere.

### B · `vincitrice(m)`

Il testo dice «usando `totali`». Una volta ottenuto l'array dei totali, `[ 7, 8, 4 ]`, il problema è diventato un altro, **già visto**: trovare la **posizione** del massimo di un array. La squadra vincitrice è quella che sta in quella posizione.

Per trovare il massimo si scorre l'array tenendo a mente due cose: il **massimo trovato finora** e **dove** si trova. Quando si incontra un valore più grande, si aggiornano entrambi. Il valore serve per confrontare con i totali successivi; la posizione serve perché non si chiede *quanti* punti ha fatto la vincitrice, ma *chi* è.

Le due variabili vanno inizializzate con un valore **fuori dall'insieme dei possibili risultati**, che di sicuro verrà superato al primo confronto: un totale di punti non può essere negativo, quindi `-1` va bene. Si usa `-1` anche per la posizione, perché non è nessuna delle posizioni valide `0, 1, 2`.

```js
// B.
function vincitrice(m) {
  let punteggi = totali(m);                     // [ 7, 8, 4 ]
  let massimo = -1;
  let posizione = -1;
  for (let i = 0; i < punteggi.length; i++) {
    if (punteggi[i] > massimo) {
      massimo = punteggi[i];                    // si ricorda il valore
      posizione = i;                            // e dove si trova
    }
  }
  return posizione;
}

console.log(vincitrice(punti));                 // 1
```

Con `punteggi` uguale a `[ 7, 8, 4 ]`:

| `i` | `punteggi[i]` | È maggiore di `massimo`? | `massimo` dopo | `posizione` dopo |
| --- | ------------- | ------------------------ | -------------- | ---------------- |
| (inizio) | | | `-1` | `-1` |
| `0` | `7` | sì | `7` | `0` |
| `1` | `8` | sì | `8` | `1` |
| `2` | `4` | no | `8` | `1` |

Si restituisce `1`: la squadra in posizione 1, che ha fatto 8 punti.

Il valore `-1` funziona **perché** i totali sono `>= 0`. Se i valori potessero essere negativi, `-1` potrebbe già essere più grande di tutti e il risultato sarebbe sbagliato. In quel caso si parte dal **primo elemento**: `massimo = punteggi[0]`, `posizione = 0`, e il ciclo comincia da `i = 1`.

### C · `posizioni(m, x)`

Bisogna guardare **tutti** gli elementi della matrice, quindi due cicli annidati (righe e colonne). Quando `m[i][j]` è uguale a `x` si memorizza la posizione, cioè la coppia `[i, j]`, che è a sua volta un array. Il risultato è quindi un **array di array**: una matrice, con una riga per ogni occorrenza trovata.

```js
// C.
function posizioni(m, x) {
  let risultato = [];
  for (let i = 0; i < m.length; i++) {
    for (let j = 0; j < m[i].length; j++) {
      if (m[i][j] == x) {
        risultato[risultato.length] = [i, j];   // si aggiunge la coppia riga-colonna
      }
    }
  }
  return risultato;
}

console.log(posizioni(punti, 0));               // [ [ 0, 2 ], [ 2, 0 ], [ 2, 3 ] ]
```

Lo `0` compare in riga 0 colonna 2, in riga 2 colonna 0 e in riga 2 colonna 3. Se `x` non compare mai, nessuna coppia viene aggiunta e si restituisce `[]`.

</details>

## Esercizio 3

*Ripasso:* [Esercitazione 5](../esercitazione-5/esercitazione-5-senza-soluzioni.html) (funzioni ricorsive).

**A.** Scrivere una funzione **ricorsiva** `conta(v, x, i)`, senza cicli, che restituisce quante volte `x` compare in `v` dalla posizione `i` in poi. La prima chiamata è `conta(v, x, 0)`.

| Chiamata | Risultato atteso |
| -------- | ---------------- |
| `conta([2, 5, 2, 2], 2, 0)` | `3` |
| `conta([2, 5, 2, 2], 2, 3)` | `1` |
| `conta([2, 5, 2, 2], 7, 0)` | `0` |

**B.** Scrivere la sequenza delle chiamate di `conta([4, 1, 4], 4, 0)`.

<details>
<summary>Soluzione</summary>

### A · `conta(v, x, i)`

**Prima, la versione con un ciclo.** È un problema che si sa già risolvere: si parte dalla posizione `i`, si scorre fino alla fine e si conta quante volte si trova `x`.

```js
function contaIterativa(v, x, i) {
  let quante = 0;
  for (let j = i; j < v.length; j++) {          // si parte dalla posizione i
    if (v[j] == x) {
      quante++;
    }
  }
  return quante;
}

let w = [0, 3, 3, 0, 3, 3, 0, 3, 3];
console.log(contaIterativa(w, 3, 4));           // 4: i tre dalla posizione 4 in poi
console.log(contaIterativa(w, 3, 0));           // 6: tutti i tre
```

**Ora la versione ricorsiva.** Il testo vieta i cicli: la ripetizione la fa la funzione che **richiama se stessa**. Per scrivere una funzione ricorsiva si risponde a tre domande.

**1. Qual è il caso più semplice, in cui si risponde subito?** È quello in cui non c'è più niente da guardare: `i` ha raggiunto `v.length`, cioè è finito l'array. Nella versione con il ciclo è il momento in cui si esce dal `for`. Quanti `x` ci sono in una parte di array vuota? `0`. Questo è il **caso base**, e il `0` è anche l'elemento neutro dell'addizione: sommato al resto non cambia niente.

**2. Cosa si fa con l'elemento in posizione `i`?** Lo si guarda: se è uguale a `x` si è trovata **un'occorrenza** (`1`), altrimenti no (`0`).

**3. Come si usa la ricorsione per il resto?** Gli elementi dalla posizione `i + 1` in poi sono lo stesso problema, ma più piccolo: `conta(v, x, i + 1)` dà già la risposta, come se qualcun altro avesse fatto il lavoro. Basta **sommarla** a quello che si è trovato nella posizione `i`.

In formula: `conta(v, x, i)` è `(1 se v[i] è x, altrimenti 0) + conta(v, x, i + 1)`. Messo insieme:

```js
function conta(v, x, i) {
  if (i == v.length) {
    return 0;                                   // caso base: non c'è più niente da guardare
  }
  if (v[i] == x) {
    return 1 + conta(v, x, i + 1);              // trovato: 1, più quanti ce ne sono dopo
  }
  return conta(v, x, i + 1);                    // non trovato: 0, più quanti ce ne sono dopo
}

console.log(conta([2, 5, 2, 2], 2, 0));         // 3
console.log(conta([2, 5, 2, 2], 2, 3));         // 1
console.log(conta([2, 5, 2, 2], 7, 0));         // 0

console.log(conta(w, 3, 4));                    // 4: come la versione con il ciclo
console.log(conta(w, 3, 0));                    // 6
```

In **tutti** e due i casi la chiamata ricorsiva usa `i + 1`: la posizione `i` è già stata controllata, e a ogni passo ci si avvicina al caso base. Errori frequenti:

- scrivere `conta(v, x, i)` invece di `i + 1`: la funzione richiama se stessa con gli stessi argomenti, all'infinito, e il programma si ferma con un errore di troppe chiamate;
- dimenticare il caso base: quando `i` supera la fine dell'array si continuerebbe a leggere `v[i]`, che è `undefined`, senza mai fermarsi;
- dimenticare il `return` davanti alla chiamata ricorsiva: la funzione calcola il risultato ma non lo restituisce, e chi la chiama riceve `undefined`.

**Cosa succede dentro.** Con `conta(w, 3, 0)` la funzione non può rispondere subito: per sapere il risultato ha bisogno del risultato della chiamata successiva, e così via, finché non si arriva al caso base. Le chiamate si **impilano**, e solo quando la pila arriva in fondo si possono fare le somme, risalendo:

```
conta(w, 3, 0) = 0 + conta(w, 3, 1)             w[0] è 0: non è 3
conta(w, 3, 1) = 1 + conta(w, 3, 2)             w[1] è 3
conta(w, 3, 2) = 1 + conta(w, 3, 3)             w[2] è 3
conta(w, 3, 3) = 0 + conta(w, 3, 4)             w[3] è 0
   ...
conta(w, 3, 9) = 0                              i == w.length: caso base
```

Il caso base risponde `0`, e a quel punto tutte le chiamate in attesa si completano una dopo l'altra: `0 + 1 + 1 + 0 + 1 + 1 + 0 + 1 + 1 + 0 = 6`.

### B · La sequenza delle chiamate di `conta([4, 1, 4], 4, 0)`

Nelle chiamate si scrive `v` per l'array `[4, 1, 4]`. Prima si **scende**, scrivendo cosa fa ogni chiamata:

```
conta(v, 4, 0)  →  v[0] è 4: è uguale   →  1 + conta(v, 4, 1)
conta(v, 4, 1)  →  v[1] è 1: è diverso  →      conta(v, 4, 2)
conta(v, 4, 2)  →  v[2] è 4: è uguale   →  1 + conta(v, 4, 3)
conta(v, 4, 3)  →  i == v.length        →  0                    caso base
```

Poi si **risale**, sostituendo i risultati dal basso verso l'alto:

```
conta(v, 4, 3) = 0
conta(v, 4, 2) = 1 + 0 = 1
conta(v, 4, 1) = 1                                   (restituisce quello di sotto, senza aggiungere)
conta(v, 4, 0) = 1 + 1 = 2
```

Il risultato è `2`: il `4` compare due volte.

</details>

## Esercizio 4

*Ripasso:* [Esercitazione 4](../esercitazione-4/esercitazione-4-senza-soluzioni.html) (numeri casuali) e [Esercizio 3](#esercizio-3) (la funzione `conta`).

**A.** Scrivere una funzione `lanci(n)` che restituisce un array con i risultati di `n` lanci di un dado a 6 facce.

**B.** Scrivere una funzione `quantiPerFaccia(v)` che riceve l'array dei lanci e restituisce un **array associativo** che a ogni faccia, da `1` a `6`, associa quante volte è uscita (anche `0`). Usare `conta`. Ad esempio `quantiPerFaccia([3, 1, 3, 6])` restituisce `{ 1: 1, 2: 0, 3: 2, 4: 0, 5: 0, 6: 1 }`.

**C.** Scrivere una funzione `estrazione(k, n)` che restituisce un array di `k` numeri casuali compresi tra `1` e `n`, **tutti diversi** tra loro (con `k <= n`), come nell'estrazione del lotto: `estrazione(5, 90)`.

<details>
<summary>Soluzione</summary>

**Un numero casuale tra 1 e 6.** `Math.random()` dà un numero decimale in `[0, 1)` (lo `0` può uscire, l'`1` no). Per ottenere un dado si procede in tre mosse:

| Espressione | Valori possibili |
| ----------- | ---------------- |
| `Math.random()` | decimale da `0` incluso a `1` escluso |
| `Math.random() * 6` | decimale da `0` incluso a `6` escluso |
| `Math.floor(Math.random() * 6)` | intero: `0, 1, 2, 3, 4, 5` |
| `Math.floor(Math.random() * 6) + 1` | intero: `1, 2, 3, 4, 5, 6` |

### A · `lanci(n)`

Si parte da un array vuoto e si ripete `n` volte la stessa cosa: si simula un lancio e lo si mette nell'array. Il numero casuale va generato **dentro** il ciclo: a ogni giro c'è un lancio nuovo. Se fosse generato prima, tutti i lanci sarebbero uguali.

```js
// A.
function lanci(n) {
  let v = [];
  for (let i = 0; i < n; i++) {
    v[i] = Math.floor(Math.random() * 6) + 1;   // un lancio nuovo a ogni giro
  }
  return v;
}
```

### B · `quantiPerFaccia(v)`

Per ogni faccia, da `1` a `6`, bisogna sapere quante volte compare in `v`: è proprio quello che fa `conta`. Dato che si vuole contare su **tutto** l'array, la posizione da cui partire è `0`: `conta(v, faccia, 0)`.

Il risultato è un array associativo: la **chiave** è la faccia, il **valore** è quante volte è uscita. Si usa un ciclo sulle facce, e a ogni giro si scrive una chiave nuova:

```js
// B.
function quantiPerFaccia(v) {
  let q = {};
  for (let faccia = 1; faccia <= 6; faccia++) {
    q[faccia] = conta(v, faccia, 0);            // la faccia è la chiave, il conteggio è il valore
  }
  return q;
}

console.log(quantiPerFaccia([3, 1, 3, 6]));     // { '1': 1, '2': 0, '3': 2, '4': 0, '5': 0, '6': 1 }
```

Con `[3, 1, 3, 6]`: la faccia `1` compare 1 volta, la `2` mai, la `3` due volte, la `4` e la `5` mai, la `6` una volta. Le facce mai uscite compaiono comunque, con il valore `0`, perché il ciclo le visita tutte e `conta` restituisce `0`. Se la faccia fosse la posizione di un array, bisognerebbe scrivere `faccia - 1` (le posizioni partono da `0`): con una chiave questo problema non c'è.

In console le chiavi appaiono tra apici, `'1'`: in un array associativo le chiavi sono sempre stringhe, anche quando si scrivono come numeri. Un controllo utile: la **somma** dei sei valori deve essere `n`, il numero di lanci.

### C · `estrazione(k, n)`

Si vogliono `k` numeri tra `1` e `n` **tutti diversi**. L'idea è come quella di un'estrazione vera:

1. si estrae un numero casuale tra `1` e `n`;
2. se **non è ancora uscito**, lo si aggiunge all'array;
3. se è **già uscito**, lo si scarta e si estrae di nuovo;
4. si va avanti finché l'array contiene `k` numeri.

Per sapere se un numero è già nell'array si usa `conta`: se `conta(v, numero, 0)` vale `0`, il numero non c'è ancora.

Non si sa in anticipo **quante estrazioni** serviranno, perché ogni tanto un numero verrà scartato. Quindi non va bene un `for` che si ripete `k` volte (con i numeri scartati, l'array finirebbe con meno di `k` elementi). Si usa un `while`, con la condizione «finché l'array non è pieno»:

```js
// C.
function estrazione(k, n) {
  let v = [];
  while (v.length < k) {                        // finché non ci sono k numeri
    let numero = Math.floor(Math.random() * n) + 1;
    if (conta(v, numero, 0) == 0) {             // non è ancora uscito
      v[v.length] = numero;                     // si aggiunge nella prima posizione libera
    }                                           // se è già uscito: non si fa niente e si riprova
  }
  return v;
}
```

Un esempio con `k = 3` e `n = 5`: esce `4` (non c'è, si aggiunge), esce `2` (si aggiunge), esce di nuovo `4` (c'è già, si scarta), esce `5` (si aggiunge). L'array ha 3 numeri, `[ 4, 2, 5 ]`, e il ciclo termina dopo quattro estrazioni.

Se `k` fosse maggiore di `n`, ad esempio 6 numeri diversi tra 1 e 5, il ciclo **non terminerebbe mai**: non esistono 6 numeri diversi in quell'intervallo. Per questo il testo chiede `k <= n`.

### Provare le funzioni

```js
let v = lanci(10);
console.log(v);                                 // cambia a ogni esecuzione
console.log(quantiPerFaccia(v));                // la somma dei 6 valori è 10
console.log(estrazione(5, 90));                 // 5 numeri diversi tra 1 e 90
```

I risultati cambiano a ogni esecuzione, perché i numeri sono casuali: eseguite il programma più volte, e controllate ogni volta che i conteggi sommino a `10` e che i numeri estratti siano tutti diversi.

</details>
