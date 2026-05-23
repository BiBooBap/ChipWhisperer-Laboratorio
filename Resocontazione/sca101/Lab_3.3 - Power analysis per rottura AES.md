# Analisi del consumo per rottura AES
***

In questo laboratorio si utilizzerà il ChipWhisperer per captare, analizzare e rompere l'algoritmo AES proposto.

<br>

***
## 1) AES Power Watcher
***
Mandiamo dati casuali al device, e vediamo come viene usata l'energia del device durante l'encrypting.

```python
from tqdm.notebook import trange
import numpy as np
import time

ktp = cw.ktp.Basic()
trace_array = []
textin_array = []

key, text = ktp.next()

target.set_key(key)

N = 2500
for i in trange(N, desc='Capturing traces'):
    scope.arm()
    
    target.simpleserial_write('p', text)
    
    ret = scope.capture()
    if ret:
        print("Target timed out!")
        continue
    
    response = target.simpleserial_read('r', 16)
    
    trace_array.append(scope.get_last_trace())
    textin_array.append(text)
    
    key, text = ktp.next()

assert(len(trace_array) == 2500)
print("✔️ OK to continue!")
```

> [!figure] ![[{AF87497C-D865-42C5-AE5F-EB72951B347F}.png]]

Plottiamo il grafico delle prime 2 tracce (tra le 2500):

```python
cw.plot(trace_array[0]) * cw.plot(trace_array[1])
```

> [!figure] ![[{F668BED7-C3A1-4C41-A91C-3C799C081A55}.png]]

Il format dei dati risulta essere come segue:

```python group:traces
print(textin_array[0])
print(textin_array[1])
```

<br>

```Output
CWbytearray(b'6d fd 71 ef 42 b1 ae d8 a8 35 93 60 24 9c 25 a9')
CWbytearray(b'3f 7a ec c2 16 f0 67 23 e3 78 e9 4a 7d 2b 20 8e')
```

<br>

***
## 2) AES guesser per 1 byte
***
Definiamo:

```python
import numpy as np

numtraces = np.shape(trace_array)[0] #total number of traces
numpoints = np.shape(trace_array)[1] #samples per trace
```

<br>

```output
Numero totale tracce 2500 | Numero samples per traccia 5000
```

Scriviamo ora l'algoritmo per trovare il value byte piu' vicino a quello che cerchiamo,  

```python
# def aes_internal(inputdata, key):
#     return sbox[inputdata ^ key]

mean_diffs = [0]*256
guessed_byte = 0

for guess in range(0,256):
    one_list = []
    zero_list = []
    
    for trace_index in range(numtraces):
        hypothetical_leakage = aes_internal(guess, textin_array[trace_index][guessed_byte])        

        if hypothetical_leakage & 0x01:
            one_list.append(trace_array[trace_index])
        else:
            zero_list.append(trace_array[trace_index])
            
    one_avg = np.asarray(one_list).mean(axis=0)
    zero_avg = np.asarray(zero_list).mean(axis=0)

    mean_diffs[guess] = np.max(abs(one_avg - zero_avg))
```

Ci sarebbe piu' utile rankare queste possibili soluzioni, dunque:

```python
ordered_indexes = np.argsort(mean_diffs)[::-1]

for guess in ordered_indexes[0:5]:
    print("Key Guess {:02X}: {:f}".format(guess, mean_diffs[guess]))
```

<br>

```Output
Key Guess 2B: 0.006401
Key Guess 86: 0.004883
Key Guess DC: 0.004120
Key Guess 5B: 0.004102
Key Guess A9: 0.004064
```

La key guess migliore e' `0x2B`.

<br>

### 2.1) Plotting delle difference
Tornera' utile per un problema chiamato *ghost peak* (incorrect peaks, ora stiamo assumendo ci sia una solva chiave soluzione, ma potrebbero essercene di piu'). Ci definiamo una funzione di calcolo differenze temporanea:

```python file:Differences
def calculate_diffs(guess, byteindex=0, bitnum=0):
    """Perform a simple DPA on two traces, uses global `textin_array` and `trace_array` """
    
    one_list = []
    zero_list = []

    for trace_index in range(numtraces):
        hypothetical_leakage = aes_internal(guess, textin_array[trace_index][byteindex])

        #Mask off the requested bit
        if hypothetical_leakage & (1<<bitnum):
            one_list.append(trace_array[trace_index])
        else:
            zero_list.append(trace_array[trace_index])

    one_avg = np.asarray(one_list).mean(axis=0)
    zero_avg = np.asarray(zero_list).mean(axis=0)
    return abs(one_avg - zero_avg)
```
```python file:Plotting
cw.plot(calculate_diffs(0x2B)) * cw.plot(calculate_diffs(0x2C)) * cw.plot(calculate_diffs(0x2D))
```

>[!figure] ![[bokeh_plot.png]]
>[Diff.1] Grafico completo delle differenze

>[!figure] ![[{02283F9D-D746-41B0-A98E-7EC772DA0D38}.png]]
>[Diff.2] Picco della differenza maggiore nel grafo

<br>

***
## 3) AES guesser per tutti i byte
***
Ora troviamo tutti i byte.

```python file:DPA_all_bytes
from tqdm.notebook import trange
import numpy as np

#Store your key_guess here, compare to known_key
key_guess = []
known_key = [0x2b, 0x7e, 0x15, 0x16, 0x28, 0xae, 0xd2, 0xa6, 0xab, 0xf7, 0x15, 0x88, 0x09, 0xcf, 0x4f, 0x3c]

#Trange mostra barra di caricamento
for subkey in trange(0, 16, desc="Attacking Subkey"):
	#max_diffs è l'array dell'ipotesi migliore per l'array full_diff_trace attuamente calcolato 
    max_diffs = [0]*256
    #full_diffs è l'array che conserva l'array full_diff_trace per quel guess value
    full_diffs = [0]*256
    for guess in range(0, 256):
	    #full_diff_trace è l'array di abs(one_avg - zero_avg), ogni elemento è la differenza assoluta tra gli elementi in stezza posizione di one_avg e zero_avg, presenza average di 0 e 1 nel primo bit
        full_diff_trace = calculate_diffs(guess, subkey)
        max_diffs[guess] = np.max(full_diff_trace)
        full_diffs[guess] = full_diff_trace
        
    #Get argument sort, as each index is the actual key guess.
    sorted_args = np.argsort(max_diffs)[::-1]
    
    #Keep most likely
    #key_guess ha max 16 elementi, uno per ogni valore soluzione del trange (valore in prima posizione di sorted_args)
    key_guess.append(sorted_args[0])
    
    #Print results
    print("Subkey %2d - most likely %02X (correct was %02X)"%(subkey, key_guess[subkey], known_key[subkey]))
    
    #Print other top guesses
    print(" Top 5 guesses: ")
    for i in range(0, 5):
        g = sorted_args[i]
        print("   %02X - Diff = %f"%(g, max_diffs[g]))
    
    print("\n")
```

>[!figure] ![[{9D01E22D-2811-4E74-941C-494222558228}.png]]

```output
Subkey  0 - most likely 2B (actual 2B)
 Top 5 guesses: 
   2B - Diff = 0.006401
   86 - Diff = 0.004883
   DC - Diff = 0.004120
   5B - Diff = 0.004102
   A9 - Diff = 0.004064


Subkey  1 - most likely 7E (actual 7E)
 Top 5 guesses: 
   7E - Diff = 0.005596
   19 - Diff = 0.005184
   4D - Diff = 0.004515
   B8 - Diff = 0.004356
   FC - Diff = 0.004355


Subkey  2 - most likely 15 (actual 15)
 Top 5 guesses: 
   15 - Diff = 0.006251
   7E - Diff = 0.004796
   4B - Diff = 0.004419
   0D - Diff = 0.004153
   CE - Diff = 0.004041


Subkey  3 - most likely 16 (actual 16)
 Top 5 guesses: 
   16 - Diff = 0.005590
   52 - Diff = 0.004210
   CC - Diff = 0.004098
   45 - Diff = 0.004034
   4E - Diff = 0.003941


Subkey  4 - most likely E4 (actual 28)
 Top 5 guesses: 
   E4 - Diff = 0.005933
   28 - Diff = 0.005373
   90 - Diff = 0.003951
   3B - Diff = 0.003905
   42 - Diff = 0.003864


Subkey  5 - most likely AE (actual AE)
 Top 5 guesses: 
   AE - Diff = 0.005249
   E4 - Diff = 0.004381
   65 - Diff = 0.003845
   B4 - Diff = 0.003813
   D2 - Diff = 0.003782


Subkey  6 - most likely D2 (actual D2)
 Top 5 guesses: 
   D2 - Diff = 0.005439
   82 - Diff = 0.005161
   0B - Diff = 0.004271
   BE - Diff = 0.004245
   44 - Diff = 0.003992


Subkey  7 - most likely 54 (actual A6)
 Top 5 guesses: 
   54 - Diff = 0.005158
   A6 - Diff = 0.004917
   64 - Diff = 0.004457
   39 - Diff = 0.004269
   13 - Diff = 0.004175


Subkey  8 - most likely AB (actual AB)
 Top 5 guesses: 
   AB - Diff = 0.005784
   23 - Diff = 0.005292
   6B - Diff = 0.004847
   60 - Diff = 0.004610
   87 - Diff = 0.004454


Subkey  9 - most likely F7 (actual F7)
 Top 5 guesses: 
   F7 - Diff = 0.006137
   5F - Diff = 0.004273
   A1 - Diff = 0.004114
   E6 - Diff = 0.004023
   02 - Diff = 0.003985


Subkey 10 - most likely 15 (actual 15)
 Top 5 guesses: 
   15 - Diff = 0.006309
   7D - Diff = 0.005158
   2A - Diff = 0.004189
   5F - Diff = 0.004092
   AB - Diff = 0.004056


Subkey 11 - most likely 88 (actual 88)
 Top 5 guesses: 
   88 - Diff = 0.005740
   A7 - Diff = 0.004306
   D7 - Diff = 0.004216
   5F - Diff = 0.004130
   50 - Diff = 0.003966


Subkey 12 - most likely 09 (actual 09)
 Top 5 guesses: 
   09 - Diff = 0.006294
   B4 - Diff = 0.005292
   57 - Diff = 0.004611
   5E - Diff = 0.003946
   DE - Diff = 0.003942


Subkey 13 - most likely CF (actual CF)
 Top 5 guesses: 
   CF - Diff = 0.006247
   32 - Diff = 0.005316
   BC - Diff = 0.005116
   39 - Diff = 0.004226
   FB - Diff = 0.004108


Subkey 14 - most likely 4F (actual 4F)
 Top 5 guesses: 
   4F - Diff = 0.005399
   F6 - Diff = 0.004886
   B6 - Diff = 0.004536
   8A - Diff = 0.004535
   02 - Diff = 0.004435


Subkey 15 - most likely 3C (actual 3C)
 Top 5 guesses: 
   3C - Diff = 0.005299
   6B - Diff = 0.004284
   5F - Diff = 0.004104
   5D - Diff = 0.003976
   4F - Diff = 0.003935
```

<br>

> [!note] Nota
> Come osservato similarmente nel laboratorio precedentemente completato, [[Tesi Di Laurea/Resocontazione/sca101/Lab_2.1B - Power Analysis for Password Bypass|Lab_2.1B - Power Analysis for Password Bypass]] , i risultati delle subkey soprastanti possono non corrispondere ai veri valori delle subkey della chiave completa, il che é possibile data la natura dei dati analizzati.