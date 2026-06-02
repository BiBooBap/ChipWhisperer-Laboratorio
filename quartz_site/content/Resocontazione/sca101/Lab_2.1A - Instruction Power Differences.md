# Differenze di consumo di potenza tra istruzioni
***

In questo laboratorio si utilizza la piattaforma ChipWhisperer per apprendere come il consumo di potenza di un microcontrollore vari in base alle operazioni che sta eseguendo e alle istruzioni processate.

<br>

***
## 1) Cattura di una traccia vuota ("Empty" Trace)
***
Nel firmware `simpleserial-base` solitamente il target rimanda indietro ciò che inviamo. Se apriamo `simpleserial-base.c` nella cartella `simpleserial-base-lab2`, navighiamo nella funzione `get_pt()` e rimuoviamo la chiamata `simpleserial_put()`, ci concentreremo solo sulle istruzioni semplici invece che sulla comunicazione seriale.

Dopo aver compilato e caricato il firmware sul target, possiamo catturare una traccia di potenza vuota:

```python
def capture_trace(_ignored=None):
    ktp = cw.ktp.Basic()
    key, text = ktp.next()
    return cw.capture_trace(scope, target, text).wave

wave = capture_trace()
cw.plot(wave)
```

> [!figure] ![[figura_101_2_1_1.png]] 

Il risultato della cattura e' un grafo che mostra attivita' quasi nulla.

<br>

***
## 2) Istruzioni semplici
***
Possiamo inserire alcune semplici istruzioni per vedere se sono visibili nella traccia di potenza. Cerchiamo un'istruzione che venga eseguita in un solo ciclo di clock.
Per un dispositivo ARM, l'esecuzione di 20 moltiplicazioni è adatta (è importante dichiarare `A` come `volatile` per impedire al compilatore di ottimizzare e rimuovere queste istruzioni):

```C
	volatile long int A = 0x2BAA;
	A *= 2;
	A *= 2;
	A *= 2;
	A *= 2;
	A *= 2;

	A *= 2;
	A *= 2;
	A *= 2;
	A *= 2;
	A *= 2;

	A *= 2;
	A *= 2;
	A *= 2;
	A *= 2;
	A *= 2;

	A *= 2;
	A *= 2;
	A *= 2;
	A *= 2;
	A *= 2;
```

Dopo aver compilato, possiamo catturare e tracciare le differenze:

```python
wave2 = capture_trace()
cw.plot(wave2)
```

> [!figure] ![[figura_101_2_1_2.png]]

Possiamo poi confrontare entrambi i grafici, prima e dopo l'esecuzione delle istruzioni sopra descritte:

> [!figure] ![[figura_101_2_1_3.png]]

<br>

### 2.1) Loop di istruzioni semplici
Possiamo sostituire queste istruzioni con un ciclo. **Assicurandoci di rendere anche la variabile di ciclo volatile.**

```C
i=0;
start:
    if (i > 20) {
        goto end;
    }
    A *= 2;
    i += 1;
    goto start;
end:
    trigger_low();
    //...
```

> [!figure] ![[figura_101_2_1_4.png]]

Il microcontrollore deve fare molto più che ripetere semplicemente la nostra istruzione (branch, condizioni, incrementi). Pertanto, un compilatore spesso eseguirà il "loop unrolling" per ottimizzare il codice. Poiché nel nostro caso la variabile `i` era `volatile`, il compilatore ha evitato questa ottimizzazione.

<br>

***
## 3) Istruzioni "costose"
***
Fino ad ora, tutte le istruzioni utilizzate sono state eseguite in un singolo ciclo di clock. Proviamo un'istruzione che richiede più cicli, ad esempio una divisione per un dispositivo ARM (o una moltiplicazione per AVR/XMEGA). Si noterà un consumo di potenza maggiore nelle misurazioni.

**NOTA: ChipWhisperer misura la caduta di tensione su un resistore di shunt. Questo significa che la traccia di potenza è invertita (le ampie variazioni negative sono aree di maggiore consumo di potenza).**

Modifichiamo il codice dello step precedente rimpiazzando la moltiplicazione con una divisione, e altre piccole modifiche, il risultato confrontando le due esecuzioni sara' quanto segue:

```python
wave4 = capture_trace()
cw.plot(wave4) * cw.plot(wave3)
```

> [!figure] ![[figura_101_2_1_5.png]]

<br>

***
## 4) Conclusioni
***
È possibile ottenere una certa comprensione di ciò che un microcontrollore sta facendo osservando il suo consumo di potenza. Ad esempio, le implementazioni dell'algoritmo AES hanno spesso una forma molto distinta. Nel prossimo step useremo questa conoscenza per forzare un controllo base di password.