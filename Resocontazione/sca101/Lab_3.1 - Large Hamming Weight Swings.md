# Ampie variazioni del peso di Hamming (Hamming Weight)
***
Nei laboratori precedenti abbiamo visto come il consumo di potenza di un microcontrollore cambi in base a ciò che sta eseguendo (istruzioni diverse comportano consumi diversi). In questo laboratorio assumeremo che **anche i dati manipolati nel microcontrollore influenzano il consumo di potenza**.

<br>

***
## 1) Raccolta delle tracce
***
L'obiettivo è misurare la differenza nel consumo di potenza quando un dispositivo manipola dati con un peso di Hamming molto alto (`0xFF`) o molto basso (`0x00`).
Per farlo, il target eseguirà AES per cifrare il testo in chiaro che gli invieremo.

Il codice seguente acquisisce 100 tracce, alternando il primo byte del plaintext (`text[0]`) tra `0xFF` e `0x00`:

```python
from tqdm.notebook import trange
import numpy as np
import time

ktp = cw.ktp.Basic()
trace_array = []
textin_array = []

key, text = ktp.next()
target.set_key(key)

N = 100
for i in trange(N, desc='Capturing traces'):
    scope.arm()
    if text[0] & 0x01:
        text[0] = 0xFF
    else:
        text[0] = 0x00
    target.simpleserial_write('p', text)
    
    ret = scope.capture()
    if ret:
        print("Target timed out!")
        continue
    
    response = target.simpleserial_read('r', 16)
    
    trace_array.append(scope.get_last_trace())
    textin_array.append(text)
    
    key, text = ktp.next() 
```

<br>

***
## 2) Raggruppamento delle tracce
***
Le tracce catturate sono mischiate casualmente. Dobbiamo separarle in due gruppi: `one_list` (per quando abbiamo inviato `0xFF`) e `zero_list` (per quando abbiamo inviato `0x00`):

```python
one_list = []
zero_list = []

for i in range(len(trace_array)):
    if textin_array[i][0] == 0x00:
        zero_list.append(trace_array[i])
    else:
        one_list.append(trace_array[i])
```

<br>

```output
This should be added to 1 list
This should be added to 0 list
This should be added to 1 list
This should be added to 0 list
This should be added to 1 list
This should be added to 1 list
This should be added to 0 list
This should be added to 1 list
This should be added to 1 list
This should be added to 0 list
This should be added to 1 list
This should be added to 1 list
This should be added to 0 list
This should be added to 1 list
This should be added to 0 list
This should be added to 1 list
This should be added to 0 list
This should be added to 0 list
This should be added to 0 list
This should be added to 0 list
This should be added to 1 list
This should be added to 1 list
This should be added to 1 list
This should be added to 0 list
This should be added to 0 list
This should be added to 1 list
This should be added to 0 list
This should be added to 0 list
This should be added to 0 list
This should be added to 1 list
This should be added to 1 list
This should be added to 1 list
This should be added to 1 list
This should be added to 0 list
This should be added to 0 list
This should be added to 0 list
This should be added to 1 list
This should be added to 0 list
This should be added to 1 list
This should be added to 1 list
This should be added to 0 list
This should be added to 0 list
This should be added to 0 list
This should be added to 1 list
This should be added to 1 list
This should be added to 0 list
This should be added to 1 list
This should be added to 1 list
This should be added to 1 list
This should be added to 1 list
This should be added to 1 list
This should be added to 0 list
This should be added to 0 list
This should be added to 1 list
This should be added to 1 list
This should be added to 0 list
This should be added to 0 list
This should be added to 0 list
This should be added to 1 list
This should be added to 0 list
This should be added to 1 list
This should be added to 1 list
This should be added to 1 list
This should be added to 0 list
This should be added to 1 list
This should be added to 1 list
This should be added to 0 list
This should be added to 0 list
This should be added to 1 list
This should be added to 0 list
This should be added to 1 list
This should be added to 1 list
This should be added to 0 list
This should be added to 0 list
This should be added to 1 list
This should be added to 0 list
This should be added to 1 list
This should be added to 1 list
This should be added to 0 list
This should be added to 1 list
This should be added to 0 list
This should be added to 1 list
This should be added to 0 list
This should be added to 1 list
This should be added to 1 list
This should be added to 1 list
This should be added to 1 list
This should be added to 1 list
This should be added to 0 list
This should be added to 1 list
This should be added to 1 list
This should be added to 0 list
This should be added to 0 list
This should be added to 1 list
This should be added to 0 list
This should be added to 1 list
This should be added to 1 list
This should be added to 1 list
This should be added to 1 list
This should be added to 1 list
```

<br>

***
## 3) Calcolo delle medie e differenze
***
Poiché il numero di tracce per ciascun gruppo può variare (l'assegnazione era casuale), e per attenuare i valori anomali, calcoliamo la media per ciascun punto temporale del gruppo usando `np.mean(..., axis=0)`:

```python
one_avg = np.mean(one_list, axis=0)
zero_avg = np.mean(zero_list, axis=0)
```

```output
Traces had original sample length of 5000
```

Infine, sottraiamo le due medie e plottiamo il risultato per evidenziare la differenza:

```python
import matplotlib.pylab as plt

plt.figure()
plt.plot(one_avg - zero_avg)
plt.show()
```

> [!figure] ![[Pasted image 20260519180417.png]]

<br>

***
## 4) Analisi dei risultati
***
Dal grafico risultante, si dovrebbe vedere un picco (trace) molto distinto vicino all'inizio, a dimostrazione che **i dati manipolati nel dispositivo bersaglio sono visibili nella sua traccia di potenza**. 

**Nota importante**: poiché la misurazione della tensione in input a ChipWhisperer avviene tramite un resistore di shunt, una tensione più bassa significa in realtà un consumo di potenza maggiore. Per questo motivo, i picchi potrebbero risultare "invertiti" rispetto alla direzione che ci aspetteremmo per un `1` che consuma più di uno `0`.