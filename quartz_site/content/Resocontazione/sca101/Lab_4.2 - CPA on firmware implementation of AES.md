# Analisi della correlazione del consumo su implementazione AES firmware

***
## 0) Setup
***

Array di tracce iniziale:

> [!figure] ![[figura_101_4_2_1.png]]

```python
sbox = [
    # 0    1    2    3    4    5    6    7    8    9    a    b    c    d    e    f 
    0x63,0x7c,0x77,0x7b,0xf2,0x6b,0x6f,0xc5,0x30,0x01,0x67,0x2b,0xfe,0xd7,0xab,0x76, # 0
    0xca,0x82,0xc9,0x7d,0xfa,0x59,0x47,0xf0,0xad,0xd4,0xa2,0xaf,0x9c,0xa4,0x72,0xc0, # 1
    0xb7,0xfd,0x93,0x26,0x36,0x3f,0xf7,0xcc,0x34,0xa5,0xe5,0xf1,0x71,0xd8,0x31,0x15, # 2
    0x04,0xc7,0x23,0xc3,0x18,0x96,0x05,0x9a,0x07,0x12,0x80,0xe2,0xeb,0x27,0xb2,0x75, # 3
    0x09,0x83,0x2c,0x1a,0x1b,0x6e,0x5a,0xa0,0x52,0x3b,0xd6,0xb3,0x29,0xe3,0x2f,0x84, # 4
    0x53,0xd1,0x00,0xed,0x20,0xfc,0xb1,0x5b,0x6a,0xcb,0xbe,0x39,0x4a,0x4c,0x58,0xcf, # 5
    0xd0,0xef,0xaa,0xfb,0x43,0x4d,0x33,0x85,0x45,0xf9,0x02,0x7f,0x50,0x3c,0x9f,0xa8, # 6
    0x51,0xa3,0x40,0x8f,0x92,0x9d,0x38,0xf5,0xbc,0xb6,0xda,0x21,0x10,0xff,0xf3,0xd2, # 7
    0xcd,0x0c,0x13,0xec,0x5f,0x97,0x44,0x17,0xc4,0xa7,0x7e,0x3d,0x64,0x5d,0x19,0x73, # 8
    0x60,0x81,0x4f,0xdc,0x22,0x2a,0x90,0x88,0x46,0xee,0xb8,0x14,0xde,0x5e,0x0b,0xdb, # 9
    0xe0,0x32,0x3a,0x0a,0x49,0x06,0x24,0x5c,0xc2,0xd3,0xac,0x62,0x91,0x95,0xe4,0x79, # a
    0xe7,0xc8,0x37,0x6d,0x8d,0xd5,0x4e,0xa9,0x6c,0x56,0xf4,0xea,0x65,0x7a,0xae,0x08, # b
    0xba,0x78,0x25,0x2e,0x1c,0xa6,0xb4,0xc6,0xe8,0xdd,0x74,0x1f,0x4b,0xbd,0x8b,0x8a, # c
    0x70,0x3e,0xb5,0x66,0x48,0x03,0xf6,0x0e,0x61,0x35,0x57,0xb9,0x86,0xc1,0x1d,0x9e, # d
    0xe1,0xf8,0x98,0x11,0x69,0xd9,0x8e,0x94,0x9b,0x1e,0x87,0xe9,0xce,0x55,0x28,0xdf, # e
    0x8c,0xa1,0x89,0x0d,0xbf,0xe6,0x42,0x68,0x41,0x99,0x2d,0x0f,0xb0,0x54,0xbb,0x16  # f
]

def aes_internal(inputdata, key):
    return sbox[inputdata ^ key]

def calc_hamming_weight(n):
    return bin(n).count("1")

HW = [calc_hamming_weight(i) for i in range(0, 256)]
```

Se vogliamo analizzare come funziona prima di partire:

```python
def inspect_calculation(val1, val2):
    print(f"--- Analisi per Input: {hex(val1)} e Key: {hex(val2)} ---")
    
    # 1. Operazione XOR
    xor_result = val1 ^ val2
    print(f"1. XOR ({hex(val1)} ^ {hex(val2)}):     {hex(xor_result)}")
    
    # 2. Lookup nella S-Box
    sbox_result = sbox[xor_result]
    print(f"2. Output S-Box (sbox[{hex(xor_result)}]): {hex(sbox_result)}")
    
    # 3. Rappresentazione Binaria
    # (Rimuove '0b' e riempie con zeri fino a 8 bit)
    binary_string = format(sbox_result, '08b')
    print(f"3. In binario:                {binary_string}")
    
    # 4. Calcolo Peso di Hamming
    hw_val = HW[sbox_result]
    print(f"4. Hamming Weight (conta '1'): {hw_val}")
    print("")

# Eseguiamo l'ispezione sui valori usati nelle assert dell'immagine
inspect_calculation(0xA1, 0x79)
inspect_calculation(0x22, 0xB1)
```

```Output
--- Analisi per Input: 0xa1 e Key: 0x79 ---
1. XOR (0xa1 ^ 0x79):     0xd8
2. Output S-Box (sbox[0xd8]): 0x61
3. In binario:                01100001
4. Hamming Weight (conta '1'): 3

--- Analisi per Input: 0x22 e Key: 0xb1 ---
1. XOR (0x22 ^ 0xb1):     0x93
2. Output S-Box (sbox[0x93]): 0xdc
3. In binario:                11011100
4. Hamming Weight (conta '1'): 5
```

<br>

***
## 1) Sviluppiamo il nostro algoritmo di correlazione
***
Con l'algoritmo testiamo quanto è buono il nostro guess usando il Coefficiente di Correlazione di Pearson, che misura la correlazione lineare tra due dataset.

> [!latex] <span class="hide-default-title"></span>
> ### Algoritmo di Pearson:
> Per dei dataset $X$ e $Y$ di lunghezza $N$, con le medie di $\text{X}$ e $\bar{Y}$ rispettivamente:
> 
> $$r = \frac{cov(X, Y)}{\sigma_X \sigma_Y}$$
> 
> $cov(X, Y)$ è la covarianza di $X$ and $Y$ calcolata cosi:
> 
> $$cov(X, Y) = \sum_{n=1}^{N}[(Y_n - \bar{Y})(X_n - \bar{X})]$$
> 
> $\sigma_X$ and $\sigma_Y$ sono la deviazione standard dei due dataset.
> 
> $$\sigma_X = \sqrt{\sum_{n=1}^{N}(X_n - \bar{X})^2}$$
> 
> ***<u>In breve:</u>***
> 
> $$r = \frac{\text{Si muovono insieme? (Covarianza)}}{\text{Quanto sono ampie le variazioni? (StdDev X} \cdot \text{StdDev Y)}}$$

Possiamo implementare tutto con delle funzioni, pezzo per pezzo:

```python file:Pearson
import numpy as np

def mean(X):
    return np.mean(X, axis=0)

def std_dev(X, X_bar):
    return np.sqrt(np.sum((X - X_bar)**2, axis=0))

def cov(X, X_bar, Y, Y_bar):
    return np.sum(((Y - Y_bar)*(X - X_bar)), axis=0)
```

<br>

***
## 2) Correlazione dei dati
***
La correlazione tra i dati utilizza la formula tra $X$ e $Y$ dataset:

> [!latex] <span class="hide-default-title"></span>
> $$r = \frac{cov(X, Y)}{\sigma_X \sigma_Y}$$

Correliamo ora su una misurazione (`trace_array`) e Hamming Weight del valore "key guess".

```output file:traces
trace_array printed out:

[[-0.01660156 -0.12304688  0.06542969 ... -0.16894531  0.03125 0.05664062]
 [-0.01953125 -0.12402344  0.06347656 ... -0.16210938  0.03613281 0.04980469]
 [-0.0234375  -0.12402344  0.06054688 ... -0.15917969  0.03320312 0.04492188]
...
 [-0.01660156 -0.12109375  0.05859375 ... -0.16503906  0.03613281 0.05761719]
 [-0.02050781 -0.13183594  0.0625 ... -0.16308594 0.03320312 0.04980469]
 [-0.02246094 -0.125 0.05957031 ... -0.15625     0.02832031 0.04003906]]
```

Letto così:

```python
[
	# point in traces 0, 1, 2, ...
    [point_0, point_1, point_2, ...], # trace 0
    [point_0, point_1, point_2, ...], # trace 1
    [point_0, point_1, point_2, ...], # trace 2
    ...
]
```

Dove le righe (es: `[point_0, point_1, point_2, ...]`) sono le tracce recuperate, e le colonne i punti in queste tracce.

Le colonne saranno uno dei due dataset per l'equazione di correlazione, mentre il secondo dataset sarà composto dagli `hamming weights` dell'output della SBOX per un valore "key guess" `key` prelevato dal byte che stiamo osservando:

```python
[
      [HW[aes_internal(plaintext0[0], key[0])], # trace 0
      [HW[aes_internal(plaintext1[0], key[0])], # trace 1
      [HW[aes_internal(plaintext2[0], key[0])], # trace 2
      ...
]
```

In breve:

```python
[
      [hw], # trace 1
      [hw], # trace 2
      [hw], # trace 3
      ...
]
```

Come il DPA, non sappiamo il lasso temporale e grafico dove il chip sta processando la criptazione, dunque **dobbiamo ripetere il calcolo di correlazione per ogni colonna di `trace_array`**, ovviamente il valore più alto è il nostro best guess per dove la criptazione (output della SBOX) sta avvenendo.

Inoltre non sappiamo la `key`, quindi dobbiamo ripetere il calcolo della migliore correlazione per ogni valore possibile di `key[0]` (da 0 a 255). La chiave con valore più alto sarà il best guess per il valore in byte della `key`.

<br>

***
## 3) Implementazione dell'attacco tramite correlazione
***
<br>

### 3.1) Consigli

> [!note] Suggerimento:
> Possiamo calcolare tutte le correlazioni del `trace_array` in una sola volta con:
> ```python
> t_bar = mean(trace_array)
> ```

#### Trovare massima correlazione:
Ci serve sapere solo se la correlazione tra traces e hamming weights è lineare, quindi non dobbiamo considerare se uno dei due è negativo o positivo come valore.

```python
max(abs(correlations))
```

#### Numerazione risposte:
Diversi modi per enumerare ed estrarre i best guess, ma il migliore è mettere i guess in un array e poi dare in output il massimo valore in esso:

```python
np.argmax(maxcpa) # maxcpa = best guess
```

La correlazione del best guess invece:

```python
max(maxcpa)
```

#### Equazione finale:
> [!latex] <span class="hide-default-title"></span>
> $$cpaoutput = \frac{cov(X, Y)}{\sigma_X \sigma_Y}$$

<br>


### 3.2) Implementazione dell'attacco per singolo byte della chiave
```python
maxcpa = [0] * 256
# t non era definita
t = trace_array
# we don't need to redo the mean and std dev calculations 
# for each key guess
t_bar = mean(trace_array) 
o_t = std_dev(trace_array, t_bar)

# kguess = key guess, chiave attuale
for kguess in trange(0, 256):
    hws = np.array([[HW[aes_internal(textin[0],kguess)] for textin in textin_array]]).transpose()
    hws_bar = mean(hws)

    cpaoutput = (cov(t, t_bar, hws, hws_bar) / ((std_dev(t, t_bar)*std_dev(hws, hws_bar)) + 1e-10))
    maxcpa[kguess] = max(abs(cpaoutput))

guess = np.argmax(maxcpa)
guess_corr = max(maxcpa)

print("Key guess: ", hex(guess))
print("Correlation: ", guess_corr)
```

> [!figure] ![[figura_101_4_2_2.png]]

> [!Ricorda]
> `.traspose()` serve a non avere l'array "hws" degli hamming weights con piu' colonne e una sola riga: come abbiamo visto prima e' formata da una sola colonna e piu' righe.

<br>

### 3.3) Implementazione dell'attacco per tutti i byte della chiave
```python
t_bar = mean(trace_array) 
o_t = std_dev(trace_array, t_bar)
t = trace_array

cparefs = [0] * 16 #put your key byte guess correlations here
bestguess = [0] * 16 #put your key byte guesses here

for bnum in trange(0, 16):
    maxcpa = [0] * 256
    for kguess in range(0, 256):
        hws = np.array([[HW[aes_internal(textin[bnum],kguess)] for textin in textin_array]]).transpose()
        hws_bar = mean(hws)
    
        cpaoutput = (cov(t, t_bar, hws, hws_bar) / ((std_dev(t, t_bar)*std_dev(hws, hws_bar)) + 1e-10))
        maxcpa[kguess] = max(abs(cpaoutput))
    
    bestguess[bnum] = np.argmax(maxcpa)
    print(max(bestguess))
    cparefs[bnum] = max(maxcpa)
    print(max(maxcpa))

print("Best Key Guess: ", end="")
for b in bestguess: print("%02x " % b, end="")
print("\n", cparefs)
```

> [!figure] ![[figura_101_4_2_3.png]]
> Esecuzione dell'attacco su tutti i byte della chiave

<br>

***
## 4) Possibili miglioramenti
***

- Attualmente il loop deve analizzare tutte le tracce per calcolarsi la correlazione, e su lunghi attacchi (10k+ traces) non avremo feedback dall'attacco fino alla fine del processo. Inoltre se non abbiamo abbastanza tracce, lo scopriremo solo alla fine e dovremo ripetere tutta la cattura.

    Possiamo dunque usare la versione migliorata del calcolo di correlazione:
> [!latex] <span class="hide-default-title"></span>
>
> $$r_{i,j} = \frac{D\sum_{d=1}^{D}h_{d,i}t_{d,j}-\sum_{d=1}^{D}h_{d,i}\sum_{d=1}^{D}t_{d,j}}{\sqrt{((\sum_{d=1}^Dh_{d,i})^2-D\sum_{d=1}^Dh_{d,i}^2)-((\sum_{d=1}^Dt_{d,j})^2-D\sum_{d=1}^Dh_{d,j}^2)}}$$


> [!table] <span class="hide-default-title"></span>
> | **Equation** | **Python Variable**   | **Value**                     |
> | ------------ | --------------------- | ----------------------------- |
> | $d$          | `tnum`                | *trace number*                |
> | $i$          | `kguess`              | *subkey guess*                |
> | $j$          | `j index trace point` | *sample point in trace*       |
> | $h$          | `hypint`              | *guess for power consumption* |
> | $t$          | `traces`              | *traces*                      |

- Possiamo esplorare quanto è lontana la `key guess` dal top spot ($partial\ guessing\ entropy$ o PGE) VS quante tracce abbiamo usato per avere una migliore idea di quante ne avevamo bisogno effettivamente per recuperare la chiave. Potremmo anche plottare come cambia la correlazione per un `key guess` nel tempo.