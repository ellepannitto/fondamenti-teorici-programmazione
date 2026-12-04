# Esercitazione 11 - 09/12

Argomenti: **ripasso** della seconda parte del corso.

- **cicli annidati**
- **funzioni ricorsive**
- **array**: ricerca, costruzione, ordinamento
- **array associativi**

## Indice degli esercizi

| Esercizio | Argomento |
| --------- | --------- |
| [Esercizio 1](#esercizio-1) | Cicli annidati: lettere in comune e sottostringhe |
| [Esercizio 2](#esercizio-2) | Funzioni ricorsive sugli array |
| [Esercizio 3](#esercizio-3) | Ordinare un array |
| [Esercizio 4](#esercizio-4) | Array associativi: le parole di un testo |
| [Esercizio 5](#esercizio-5) | Tutto insieme: un registro di studenti |

## Esercizio 1

*Ripasso:* [Esercitazione 5](../esercitazione-5/esercitazione-5-senza-soluzioni.html) (cicli annidati) e [Esercitazione 9, Recap 2 · Le stringhe](../esercitazione-9/esercitazione-9-senza-soluzioni.html#recap-2-le-stringhe).

In questo esercizio **non si usano i metodi** delle stringhe: solo `length`, `s[i]` e i cicli.

**A.** Scrivere una funzione `comuni(s, t)` che restituisce una stringa con i caratteri di `s` che compaiono anche in `t`, nell'ordine in cui stanno in `s`, ciascuno **una volta sola**. Ad esempio `comuni("mamma", "dramma")` restituisce `"ma"`.

**B.** Scrivere una funzione `cercaSottostringa(s, t)` che restituisce l'indice di `s` da cui inizia la prima occorrenza di `t`, oppure `-1` se `t` non compare. Ad esempio `cercaSottostringa("oggi studio tanto", "studio")` restituisce `5`.

<details>
<summary>Soluzione</summary>

**A.** La ricerca di un carattere in una stringa serve due volte (in `t` e nel risultato), quindi conviene scriverla come funzione. Il ciclo di `contiene`, chiamato dentro il ciclo di `comuni`, è un ciclo annidato.

```js
function contiene(s, c) {
  for (let j = 0; j < s.length; j++) {
    if (s[j] == c) {
      return true;
    }
  }
  return false;
}

function comuni(s, t) {
  let risultato = "";
  for (let i = 0; i < s.length; i++) {
    if (contiene(t, s[i]) && !contiene(risultato, s[i])) {
      risultato = risultato + s[i];
    }
  }
  return risultato;
}

console.log(comuni("mamma", "dramma"));         // ma
console.log(comuni("ciao", "a tutti"));         // ia
```

**B.** Il ciclo esterno sceglie la posizione di partenza `i`, quello interno confronta i caratteri di `t` uno per uno:

```js
function cercaSottostringa(s, t) {
  for (let i = 0; i <= s.length - t.length; i++) {
    let uguali = true;                          // si riparte da true a ogni posizione
    for (let j = 0; j < t.length; j++) {
      if (s[i + j] != t[j]) {
        uguali = false;
      }
    }
    if (uguali) {
      return i;
    }
  }
  return -1;
}

console.log(cercaSottostringa("oggi studio tanto", "studio"));   // 5
console.log(cercaSottostringa("oggi studio tanto", "gioco"));    // -1
console.log(cercaSottostringa("ciao", "ao"));                    // 2
```

Il `return -1` va **dopo** il ciclo esterno: solo allora tutte le posizioni sono state provate.

</details>

## Esercizio 2

*Ripasso:* [Esercitazione 5](../esercitazione-5/esercitazione-5-senza-soluzioni.html) (funzioni ricorsive).

Scrivere le funzioni seguenti **in modo ricorsivo, senza cicli**. Il parametro `i` è la posizione da cui si comincia a guardare l'array.

**A.** Dire cosa stampa `console.log(mistero([3, 8, 1], 0));`, scrivendo la sequenza delle chiamate. Che cosa calcola la funzione?

```js
function mistero(v, i) {
  if (i == v.length) {
    return 0;
  }
  return v[i] + mistero(v, i + 1);
}
```

**B.** Scrivere `conta(v, x, i)` che restituisce quante volte `x` compare in `v` dalla posizione `i` in poi.

**C.** Scrivere `massimo(v, i)` che restituisce il più grande elemento di `v` dalla posizione `i` in poi (l'array non è vuoto e `i < v.length`).

**D.** Una stringa è **palindroma** se si legge uguale da sinistra a destra e da destra a sinistra, come `"anna"` o `"radar"`. Scrivere una funzione **ricorsiva** `palindroma(s, i)`, senza cicli, che confronta il carattere in posizione `i` con quello simmetrico, in posizione `s.length - 1 - i`, e poi richiama se stessa sulla coppia successiva. Restituisce `true` se tutte le coppie da `i` verso il centro sono uguali, `false` altrimenti. La prima chiamata è `palindroma(s, 0)`.

| Chiamata | Risultato atteso |
| -------- | ---------------- |
| `palindroma("anna", 0)` | `true` |
| `palindroma("radar", 0)` | `true` |
| `palindroma("roma", 0)` | `false` |
| `palindroma("a", 0)` | `true` |

<details>
<summary>Soluzione</summary>

**A.** Stampa `12`: la funzione calcola la **somma** degli elementi.

```
mistero(v, 0) = 3 + mistero(v, 1)
mistero(v, 1) = 8 + mistero(v, 2)
mistero(v, 2) = 1 + mistero(v, 3)
mistero(v, 3) = 0                      caso base
```

```js
// B.
function conta(v, x, i) {
  if (i == v.length) {
    return 0;
  }
  if (v[i] == x) {
    return 1 + conta(v, x, i + 1);
  }
  return conta(v, x, i + 1);
}
console.log(conta([2, 5, 2, 2], 2, 0));         // 3

// C.
function massimo(v, i) {
  if (i == v.length - 1) {
    return v[i];                                // un solo elemento rimasto
  }
  let altri = massimo(v, i + 1);
  if (v[i] > altri) {
    return v[i];
  }
  return altri;
}
console.log(massimo([3, 8, 1], 0));             // 8

// D.
function palindroma(s, i) {
  let j = s.length - 1 - i;                     // posizione simmetrica a i
  if (i >= j) {
    return true;                                // non restano coppie da controllare
  }
  if (s[i] != s[j]) {
    return false;
  }
  return palindroma(s, i + 1);
}
console.log(palindroma("anna", 0));             // true
console.log(palindroma("radar", 0));            // true
console.log(palindroma("roma", 0));             // false
```

In ogni funzione la chiamata ricorsiva usa `i + 1`: ci si avvicina al caso base a ogni passo.

</details>

## Esercizio 3

*Ripasso:* l'Esercitazione 9 (modificare un array ricevuto da una funzione).

**A.** Eseguite a mano il selection sort su `[29, 10, 14, 37, 13]`, scrivendo l'array dopo ogni passo.

**B.** Scrivere una funzione `indiceMinimo(v, da)` che restituisce l'**indice** del più piccolo elemento di `v` dalla posizione `da` fino alla fine.

**C.** Scrivere una funzione `ordinato(v)` che restituisce un **nuovo array** con gli elementi di `v` in ordine crescente, **senza modificare** `v`. Usare `indiceMinimo`.

**D.** Usando `ordinato`, scrivere `terzoPiuPiccolo(v)` che restituisce il terzo elemento più piccolo di un array con almeno 3 elementi. Ad esempio con `[4, 2, 5, 1, 7, 9, 12]` restituisce `4`.

<details>
<summary>Soluzione</summary>

**A.**

| Passo | Dalla posizione | Minimo | Array dopo lo scambio |
| ----- | --------------- | ------ | --------------------- |
| 1 | `0` | `10` | `[10, 29, 14, 37, 13]` |
| 2 | `1` | `13` | `[10, 13, 14, 37, 29]` |
| 3 | `2` | `14` | `[10, 13, 14, 37, 29]` |
| 4 | `3` | `29` | `[10, 13, 14, 29, 37]` |

Dopo 4 passi anche l'ultimo elemento è al suo posto: con `n` elementi bastano `n - 1` passi.

**B.** È la ricerca del minimo, ma si ricorda **dove** si trova, e si parte dalla posizione `da`:

```js
function indiceMinimo(v, da) {
  let minimo = da;
  for (let i = da + 1; i < v.length; i++) {
    if (v[i] < v[minimo]) {
      minimo = i;
    }
  }
  return minimo;
}

console.log(indiceMinimo([29, 10, 14, 37, 13], 0));   // 1
console.log(indiceMinimo([29, 10, 14, 37, 13], 2));   // 4
```

**C.** Per non modificare `v` si fa prima una **copia** (Esercitazione 8), e si ordina quella:

```js
function copia(v) {
  let risultato = [];
  for (let i = 0; i < v.length; i++) {
    risultato[i] = v[i];
  }
  return risultato;
}

function ordinato(v) {
  let w = copia(v);
  for (let i = 0; i < w.length - 1; i++) {
    let m = indiceMinimo(w, i);
    let temp = w[i];                            // scambio, come nell'inversione sul posto
    w[i] = w[m];
    w[m] = temp;
  }
  return w;
}

let a = [29, 10, 14, 37, 13];
console.log(ordinato(a));                       // [ 10, 13, 14, 29, 37 ]
console.log(a);                                 // [ 29, 10, 14, 37, 13 ]: non è cambiato
```

Scrivere `let w = v;` **non** basterebbe: `w` e `v` sarebbero lo stesso array, e ordinando `w` si modificherebbe anche quello di chi chiama.

Nelle slide del corso la funzione di ordinamento modifica direttamente l'array che riceve. L'algoritmo è lo stesso: cambia solo la copia iniziale.

**D.** In un array ordinato il terzo più piccolo sta in posizione `2`:

```js
function terzoPiuPiccolo(v) {
  return ordinato(v)[2];
}

console.log(terzoPiuPiccolo([4, 2, 5, 1, 7, 9, 12]));    // 4
```

Se ci sono valori ripetuti, ognuno conta: per `[1, 1, 1, 5]` il risultato è `1`. Esiste il metodo predefinito `sort`, ma attenzione: modifica l'array e, senza altre indicazioni, confronta gli elementi come **stringhe**, quindi mette `10` prima di `9`.

</details>

## Esercizio 4

*Ripasso:* [Esercitazione 10, Recap 1 · Gli array associativi](../esercitazione-10/esercitazione-10-senza-soluzioni.html#recap-1-gli-array-associativi).

**A.** Scrivere una funzione `frequenze(testo)` che riceve un testo in minuscolo, con le parole separate da uno spazio, e restituisce un array associativo che a ogni parola associa **quante volte compare**. Si può usare `split`. Ad esempio `frequenze("il cane e il gatto")` restituisce `{ il: 2, cane: 1, e: 1, gatto: 1 }`.

**B.** Scrivere `piuFrequente(f)` che, dato il risultato di `frequenze`, restituisce la parola che compare più volte (se sono più d'una, la prima inserita).

**C.** Scrivere `raggruppa(testo)` che restituisce un array associativo che a ogni **lettera iniziale** associa l'array delle parole del testo che iniziano con quella lettera, **senza ripetizioni**.

<details>
<summary>Soluzione</summary>

```js
// A.
function frequenze(testo) {
  let parole = testo.split(" ");
  let f = {};
  for (let i = 0; i < parole.length; i++) {
    if (parole[i] in f) {
      f[parole[i]]++;
    } else {
      f[parole[i]] = 1;
    }
  }
  return f;
}
console.log(frequenze("il cane e il gatto"));   // { il: 2, cane: 1, e: 1, gatto: 1 }

// B.
function piuFrequente(f) {
  let migliore = "";
  let volte = 0;
  for (let parola in f) {
    if (f[parola] > volte) {
      migliore = parola;
      volte = f[parola];
    }
  }
  return migliore;
}
console.log(piuFrequente(frequenze("il cane e il gatto")));      // il

// C.
function raggruppa(testo) {
  let f = frequenze(testo);                     // le chiavi sono le parole, senza ripetizioni
  let gruppi = {};
  for (let parola in f) {
    let iniziale = parola[0];
    if (!(iniziale in gruppi)) {
      gruppi[iniziale] = [];
    }
    gruppi[iniziale][gruppi[iniziale].length] = parola;
  }
  return gruppi;
}
console.log(raggruppa("il cane corre e il gatto"));
// { i: [ 'il' ], c: [ 'cane', 'corre' ], e: [ 'e' ], g: [ 'gatto' ] }
```

Le chiavi di un array associativo non si ripetono: in C basta scorrere le chiavi di `frequenze` per non avere doppioni.

</details>

## Esercizio 5

*Ripasso:* [Esercitazione 10, Recap 1 · Gli array associativi](../esercitazione-10/esercitazione-10-senza-soluzioni.html#recap-1-gli-array-associativi) (dot notation) ed [Esercitazione 7](../esercitazione-7/esercitazione-7-senza-soluzioni.html) (ricerca del massimo).

Ogni studente è un array associativo con le chiavi `nome` e un array `voti`:

```js
let studenti = [
  { nome: "Anna", voti: [28, 30, 27] },
  { nome: "Luca", voti: [24, 26] },
  { nome: "Sara", voti: [30, 29, 30, 28] }
];
```

**A.** Scrivere `media(s)` che restituisce la media dei voti dello studente `s`.

**B.** Scrivere `migliore(studenti)` che restituisce **il nome** dello studente con la media più alta.

**C.** Scrivere `conVoto(studenti, v)` che restituisce un **array con i nomi** degli studenti che hanno preso almeno una volta il voto `v`.

**D.** Scrivere `registro(studenti)` che restituisce un array associativo che a ogni **nome** associa la **media** dei voti.

<details>
<summary>Soluzione</summary>

**A.** Somma e divisione per il numero di voti:

```js
function media(s) {
  let somma = 0;
  for (let i = 0; i < s.voti.length; i++) {
    somma = somma + s.voti[i];
  }
  return somma / s.voti.length;
}

console.log(media(studenti[0]));                // 28.333333333333332
```

**B.** Ricerca del massimo: si tiene l'**indice** (o lo studente) migliore trovato finora, e si confrontano le medie:

```js
function migliore(studenti) {
  let m = studenti[0];
  for (let i = 1; i < studenti.length; i++) {
    if (media(studenti[i]) > media(m)) {
      m = studenti[i];
    }
  }
  return m.nome;
}

console.log(migliore(studenti));                // Sara
```

**C.** Due cicli annidati, uno sugli studenti e uno sui loro voti; appena si trova il voto, si aggiunge il nome e si passa allo studente successivo:

```js
function conVoto(studenti, v) {
  let risultato = [];
  for (let i = 0; i < studenti.length; i++) {
    let trovato = false;
    for (let j = 0; j < studenti[i].voti.length; j++) {
      if (studenti[i].voti[j] == v) {
        trovato = true;
      }
    }
    if (trovato) {
      risultato[risultato.length] = studenti[i].nome;
    }
  }
  return risultato;
}

console.log(conVoto(studenti, 30));             // [ 'Anna', 'Sara' ]
```

Il nome si aggiunge **una volta sola**, fuori dal ciclo interno: Sara ha preso `30` due volte e non deve comparire due volte.

**D.** Il nome dello studente diventa la **chiave**:

```js
function registro(studenti) {
  let r = {};
  for (let i = 0; i < studenti.length; i++) {
    r[studenti[i].nome] = media(studenti[i]);
  }
  return r;
}

console.log(registro(studenti));
// { Anna: 28.333333333333332, Luca: 25, Sara: 29.25 }
```

</details>
