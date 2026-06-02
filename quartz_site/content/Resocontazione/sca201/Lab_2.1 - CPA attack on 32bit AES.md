# Attacco CPA su AES a 32 bit
***
## 1) Ottimizzazione AES
***

Una macchina a 32 bit puo' lavorare su parole a 32 bit, quindi sorpassiamo le parole a 8 bit.
Partiamo dalle operazioni sulla SBOX:

> [!latex] <span class="hide-default-title"></span>
> $$b = SBOX(state) = SBOX\left(\begin{bmatrix} S_0 & S_4 & S_8 & S_{12} \\ S_1 & S_5 & S_9 & S_{13} \\ S_2 & S_6 & S_{10} & S_{14} \\ S_3 & S_7 & S_{11} & S_{15} \end{bmatrix}\right) = \begin{bmatrix} S_0 & S_4 & S_8 & S_{12} \\ S_5 & S_9 & S_{13} & S_1 \\ S_{10} & S_{14} & S_2 & S_6 \\ S_{15} & S_3 & S_7 & S_{11} \end{bmatrix}$$

Consideriamo ogni riga come un numero a 32 bit e eseguiamo 3 rotazioni bitwise invece di andare nella memoria e muovere a destra e manca.
Volendo, possiamo anche velocizzare l'AES generando delle lookup tables a 32 bit, chiamate 
`T-Tables`.

Per avere il miglior vantaggio dall'algoritmo, osserviamo un'esecuzione tipica di un round AES.
Eccetto l'ultimo round, un tipico round AES è fatto come segue:

> [!latex] <span class="hide-default-title"></span>
> $\text{a = Round Input}$
> 
> $\text{b = SubBytes(a)}$
> 
> $\text{c = ShiftRows(b)}$
> 
> $\text{d = MixColumns(c)}$
> 
> $\text{a' = AddRoundKey(d) = Round Output}$

E lasciamo `AddRoundKey` com'è.
Le altre operazioni sono:

> [!latex] <span class="hide-default-title"></span>
> $b_{i,j} = \text{sbox}[a_{i,j}]$
> 
> $\left[ \begin{array} { c } { c _ { 0 , j } } \\ { c _ { 1 , j } } \\ { c _ { 2 , j } } \\ { c _ { 3 , j } } \end{array} \right] = \left[ \begin{array} { l } { b _ { 0 , j + 0 } } \\ { b _ { 1 , j + 1 } } \\ { b _ { 2 , j + 2 } } \\ { b _ { 3 , j + 3 } } \end{array} \right]$
> 
> $\left[ \begin{array} { l } { d _ { 0 , j } } \\ { d _ { 1 , j } } \\ { d _ { 2 , j } } \\ { d _ { 3 , j } } \end{array} \right] = \left[ \begin{array} { l l l l } { 02 } & { 03 } & { 01 } & { 01 } \\ { 01 } & { 02 } & { 03 } & { 01 } \\ { 01 } & { 01 } & { 02 } & { 03 } \\ { 03 } & { 01 } & { 01 } & { 02 } \end{array} \right] \times \left[ \begin{array} { c } { c _ { 0 , j } } \\ { c _ { 1 , j } } \\ { c _ { 2 , j } } \\ { c _ { 3 , j } } \end{array} \right]$

Nota che la `ShiftRows` operation $b_{i, j+c}$ è uno shift ciclico e la moltiplicazione tra matrici in `MixColumns` denota l'operazione xtime in GF($2^8$).

E' possibile combinare tutte e tre le operazioni in una linea singola.
Possiamo scrivere 4 byte di $d$ come la combinazione di 4 diversi vettori di byte:

> [!latex] <span class="hide-default-title"></span>
> $\left[ \begin{array} { l } { d _ { 0 , j } } \\ { d _ { 1 , j } } \\ { d _ { 2 , j } } \\ { d _ { 3 , j } } \end{array} \right] = \left[ \begin{array} { l } { 02 } \\ { 01 } \\ { 01 } \\ { 03 } \end{array} \right] \operatorname { sbox } \left[ a _ { 0 , j + 0 } \right] \oplus \left[ \begin{array} { l } { 03 } \\ { 02 } \\ { 01 } \\ { 01 } \end{array} \right] \operatorname { sbox } \left[ a _ { 1 , j + 1 } \right] \oplus \left[ \begin{array} { c } { 01 } \\ { 03 } \\ { 02 } \\ { 01 } \end{array} \right] \operatorname { sbox } \left[ a _ { 2 , j + 2 } \right] \oplus \left[ \begin{array} { c } { 01 } \\ { 01 } \\ { 03 } \\ { 02 } \end{array} \right] \operatorname { sbox } \left[ a _ { 3 , j + 3 } \right]$

Ora, per ognuna di queste 4 componenti, possiamo tabulare gli output per ogni possibile input 8 bit:

> [!latex] <span class="hide-default-title"></span>
> $T _ { 0 } [ a ] = \left[ \begin{array} { l l } { 02 \times \operatorname { sbox } [ a ] } \\ { 01 \times \operatorname { sbox } [ a ] } \\ { 01 \times \operatorname { sbox } [ a ] } \\ { 03 \times \operatorname { sbox } [ a ] } \end{array} \right]$
> 
> $T _ { 1 } [ a ] = \left[ \begin{array} { l } { 03 \times \operatorname { sbox } [ a ] } \\ { 02 \times \operatorname { sbox } [ a ] } \\ { 01 \times \operatorname { sbox } [ a ] } \\ { 01 \times \operatorname { sbox } [ a ] } \end{array} \right]$
> 
> $T _ { 2 } [ a ] = \left[ \begin{array} { l l } { 01 \times \operatorname { sbox } [ a ] } \\ { 03 \times \operatorname { sbox } [ a ] } \\ { 02 \times \operatorname { sbox } [ a ] } \\ { 01 \times \operatorname { sbox } [ a ] } \end{array} \right]$
> 
> $T _ { 3 } [ a ] = \left[ \begin{array} { l l } { 01 \times \operatorname { sbox } [ a ] } \\ { 01 \times \operatorname { sbox } [ a ] } \\ { 03 \times \operatorname { sbox } [ a ] } \\ { 02 \times \operatorname { sbox } [ a ] } \end{array} \right]$

Queste tables hanno $2^8$ differenti input 32 bit, quindi le tables assieme occupano 4kb.
Possiamo computare ora un round di AES calcolando:

> [!latex] <span class="hide-default-title"></span>
> $\left[ \begin{array} { l } { d _ { 0 , j } } \\ { d _ { 1 , j } } \\ { d _ { 2 , j } } \\ { d _ { 3 , j } } \end{array} \right] = T _ { 0 } \left[ a _ { 0 } , j + 0 \right] \oplus T _ { 1 } \left[ a _ { 1 } , j + 1 \right] \oplus T _ { 2 } \left[ a _ { 2 } , j + 2 \right] \oplus T _ { 3 } \left[ a _ { 3 } , j + 3 \right]$

Un intero round, incluso `AddRoundKey` alla fine, impiega 16 table lookups e 16 operazioni XOR a 32 bit.
L'implementazione attuale è molto più efficiente rispetto alla implementazione 8 bit tradizionale.
Altri cambiamenti possono essere fatti: per esempio, le tables si distinguono tra loro solo per uno shift di 8 bit, quindi è ulteriormente possibile immagazzinare solo 1kb di lookup tables al costo di qualche operazione di rotazione in più.

<br>

***
## 2) MBEDTLS
***
La libreria usata fin'ora `TINYAES128C` non include quest'ottimizzazione, quindi useremo una libreria alternativa che invece ne fa uso, chiamata `MBEDTLS`.
Proviamo ad eseguire una cattura usando il suddetto.

Il setup delle variabili passate al compilatore `arm` cambia leggermente, mentre il resto rimane simile:

```code
SCOPETYPE = 'OPENADC'
PLATFORM = 'CWLITEARM'
CRYPTO_TARGET = 'MBEDTLS'
SS_VER = 'SS_VER_1_1'

%run "../../Setup_Scripts/Setup_Generic.ipynb"

%%bash -s "$PLATFORM" "$CRYPTO_TARGET" "$SS_VER"
cd ../../../firmware/mcu/simpleserial-aes
make PLATFORM=$1 CRYPTO_TARGET=$2 SS_VER=$3

fw_path = '../../../firmware/mcu/simpleserial-aes/simpleserial-aes-{}.hex'.format(PLATFORM)
cw.program_target(scope, prog, fw_path)
```

Ora eseguiamo la cattura:

```python
from tqdm.notebook import trange, trange
import numpy as np
import time
import chipwhisperer as cw

ktp = cw.ktp.Basic()

traces = []
N = 100  # Number of traces
project = cw.create_project("traces/32bit_AES.cwp", overwrite=True)

for i in trange(N, desc='Capturing traces'):
    key, text = ktp.next()  # manual creation of a key, text pair can be substituted here

    trace = cw.capture_trace(scope, target, text, key)
    if trace is None:
        continue
    project.traces.append(trace)

try:
    print(scope.adc.trig_count) # print if this exists
except:
    pass
project.save()

# Plot
cw.plot(project.waves[0])
```

> [!figure] ![[figura_201_2_1_1.png]]
> Tracce catturate durante l'esecuzione dell'algoritmo ottimizzato

Anche analizzando scrupolosamente il grafico, non riusciremo più a trovare quando vengono eseguiti i `round` dell'algoritmo AES, in aggiunta la sua esecuzione é stata molto più veloce rispetto a prima (`TINYAES128C` ci permetteva solo di arrivare al secondo round del processo di criptazione, mentre con `MBED` possiamo finire il processo in meno di $5000$ samples).

Nonostante ciò, possiamo rompere l'algoritmo e possiamo farlo usando lo stesso modello di leakage di prima: SBOX.
Infatti, due delle `T-Tables` sono semplicemente SBOX[key^plaintext].
Analizziamo quanto sottolineato, per verifica:

```python
import chipwhisperer.analyzer as cwa
leak_model = cwa.leakage_models.sbox_output
attack = cwa.cpa(project, leak_model)
results = attack.run(cwa.get_jupyter_callback(attack))
```

> [!figure] ![[figura_201_2_1_2.png]]

### 2.1) Miglioramento del modello
Il modello funziona bene con la nuova libreria, ma non é il migliore.
Usandone uno più efficiente possiamo attaccare tutte le `T-Tables`.
Ritornando a quest'ultime:

> [!latex] <span class="hide-default-title"></span>
> $T _ { 0 } [ a ] = \left[ \begin{array} { l l } { 02 \times \operatorname { sbox } [ a ] } \\ { 01 \times \operatorname { sbox } [ a ] } \\ { 01 \times \operatorname { sbox } [ a ] } \\ { 03 \times \operatorname { sbox } [ a ] } \end{array} \right]$
> 
> $T _ { 1 } [ a ] = \left[ \begin{array} { l } { 03 \times \operatorname { sbox } [ a ] } \\ { 02 \times \operatorname { sbox } [ a ] } \\ { 01 \times \operatorname { sbox } [ a ] } \\ { 01 \times \operatorname { sbox } [ a ] } \end{array} \right]$
> 
> $T _ { 2 } [ a ] = \left[ \begin{array} { l l } { 01 \times \operatorname { sbox } [ a ] } \\ { 03 \times \operatorname { sbox } [ a ] } \\ { 02 \times \operatorname { sbox } [ a ] } \\ { 01 \times \operatorname { sbox } [ a ] } \end{array} \right]$
> 
> $T _ { 3 } [ a ] = \left[ \begin{array} { l l } { 01 \times \operatorname { sbox } [ a ] } \\ { 01 \times \operatorname { sbox } [ a ] } \\ { 03 \times \operatorname { sbox } [ a ] } \\ { 02 \times \operatorname { sbox } [ a ] } \end{array} \right]$


Per ogni richiamo di una `T-Table`, viene eseguito l'accesso al seguente:

> [!latex] <span class="hide-default-title"></span>
> $\operatorname {sbox}[a]$, $\operatorname {sbox}[a]$, $2 \times \operatorname {sbox}[a]$, $3 \times \operatorname {sbox}[a]$

Quindi al posto di prendere l'Hamming Weight della SBOX, possiamo prendere l'HW di tutto l'accesso citato:

> [!latex] <span class="hide-default-title"></span>
> $h = \operatorname {hw}[\operatorname {sbox}[a]] + \operatorname {hw}[\operatorname {sbox}[a]] + \operatorname {hw}[2 \times \operatorname {sbox}[a]] + \operatorname {hw}[3 \times \operatorname {sbox}[a]]$

ChipWhisperer offre già questo modello nel framework, accessibile con `cwa.leakage_models.t_table`.

Ora rieseguiamo l'attacco CPA usando il nuovo modello:

```python
import chipwhisperer.analyzer as cwa
leak_model = cwa.leakage_models.t_table
attack = cwa.cpa(project, leak_model)
results = attack.run(cwa.get_jupyter_callback(attack))
```

> [!figure] ![[figura_201_2_1_3.png]]

Decisamente meglio!

<br>

***
## 3) T-Tables per decriptazione
***
L'ultimo round dell'AES é diverso rispetto agli altri.
Nel processo normalmente vengono applicate le funzioni `subbytes`, `shiftrows`, `mixcolumns`, e `addroundkey`, ma nell'ultimo viene lasciata fuori `mixcolumns`.

Teoricamente, seguendo questa logica, non si dovrebbe poter usare una reverse T-Table per la decriptazione, ma invece si può, essendo `mixcolumns` una somma lineare fatta come segue:

> [!latex] <span class="hide-default-title"></span>
> $mixcolumns(key+state) = mixcolumns(key) + mixcolumns(state)$

`MBEDTLS` usa questo esatto approccio.