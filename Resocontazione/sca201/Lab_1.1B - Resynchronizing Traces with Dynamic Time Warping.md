# Allineamento di tracce in offset usando il DTW
***
## 0) Introduzione
***

Questo laboratorio ci porta a fare il sync delle tracce non usando il SAD come 1.1A, ma il *Dynamic Time Warping*.

> [!latex]
> $\text{Nell'analisi delle serie temporali, il } \textbf{Dynamic Time Warping}$
> $\text{è un algoritmo usato per misurare la somiglianza tra due sequenze temporali}$
> $\text{che potrebbero essere differenti nella velocità.}$
> 
> $\text{Per esempio:}$
> $\text{le somiglianze nella camminata di due individui puo' essere dedotta con il DTW,}$
> $\text{anche se una tra le due cammina più velocemente dell'altra,}$
> $\text{oppure anche se ci sono accelerazioni o decelerazioni nel corso dell'osservazione.}$

<br>

***
## 1) Catturiamo le tracce
***

Plottiamo cio' che abbiamo catturato:

```python
plt = cw.plot([])
for i in range(10):
    plt *= cw.plot(proj.waves[i])
plt
```

> [!figure] ![[Pasted image 20251209122543.png]]

Da lontano non sembra troppo male, ma comunque non sono sincronizzate.

<br>

***
## 2) Analisi e test attacchi
***

Proviamo ad usare l'attacco CPA, rendendo le cose più veloci usando LASCAR, una libreria velocissima utilizzata nell'analisi side-channel.

```python
import chipwhisperer.common.api.lascar as cw_lascar
from lascar import *
cw_container = cw_lascar.CWContainer(proj, proj.textins, start=None, end=None) #optional start and end args set start and end points for analysis
guess_range = range(256)
leakage = cw_lascar.sbox_HW_gen
cpa_engines = [CpaEngine("cpa_%02d" % i, leakage(i), guess_range) for i in range(16)]
session = Session(cw_container, engines=cpa_engines).run(batch_size=50)

plt = cw.plot([])
key_guess = []
for i in range(16):
    results = cpa_engines[i].finalize()
    xrange = range(len(results[0xD0]))
    guess = abs(results).max(1).argmax()
    print("Best Guess is {:02X} ({:02X}) (Corr = {})".format(guess, proj.keys[0][i], abs(results).max()))
    plt *= cw.plot(results[guess]).opts(color="red")
    key_guess.append(guess)
    
plt
```

<br>

```output
2025-12-04 15:03:31,900 - lascar.session - INFO - Session Session: 1000 traces, 18 engines, batch_size=50, leakage_shape=(5000,)
INFO:lascar.session:Session Session: 1000 traces, 18 engines, batch_size=50, leakage_shape=(5000,)
Session |100%||1000 trc/1000 | (18 engines, batch_size=50, leakage_shape=(5000,)) |Time:  0:00:091

Best Guess is 30 (2B) (Corr = 0.2591898104698514)
Best Guess is B5 (7E) (Corr = 0.21423782183864643)
Best Guess is 6D (15) (Corr = 0.2249118273725194)
Best Guess is A4 (16) (Corr = 0.24419808849079566)
Best Guess is 9C (28) (Corr = 0.21662783435841632)
Best Guess is DA (AE) (Corr = 0.22466224227257978)
Best Guess is 22 (D2) (Corr = 0.23861233909671403)
Best Guess is 4B (A6) (Corr = 0.23447060776706158)
Best Guess is 59 (AB) (Corr = 0.2106208827503382)
Best Guess is BC (F7) (Corr = 0.21059655792572154)
Best Guess is F2 (15) (Corr = 0.21089579981506548)
Best Guess is 3A (88) (Corr = 0.21908352549409096)
Best Guess is 9D (09) (Corr = 0.21487837078109595)
Best Guess is 0F (CF) (Corr = 0.20806801984933704)
Best Guess is BB (4F) (Corr = 0.19261753846776164)
Best Guess is F0 (3C) (Corr = 0.23673595260390173)
```

> [!figure] ![[Pasted image 20251209123627.png]]

Come vediamo c'è troppo Jitter.

L'ultima volta siamo riusciti ad ovviare usando il matching SAD, proviamolo:

```python
import chipwhisperer.analyzer as cwa
resync_traces = cwa.preprocessing.ResyncSAD(proj)
resync_traces.ref_trace = 0
resync_traces.target_window = (300, 800)
resync_traces.max_shift = 200
resync_analyzer = resync_traces.preprocess()
plt = cw.plot([])
for i in range(10):
    plt *= cw.plot(resync_analyzer.waves[i])
plt
```

<br>

```output
100%|█████████████████████████████████████████████████████████████████████████████| 1000/1000 [00:06<00:00, 155.92it/s]
```

> [!figure] ![[Pasted image 20251209123825.png]]

Meglio, ma c'è ancora Jitter.

Proviamo il CPA di nuovo:

```python
import chipwhisperer.common.api.lascar as cw_lascar
from lascar import *
cw_container = cw_lascar.CWContainer(resync_analyzer, proj.textins, start=None, end=None) #optional start and end args set start and end points for analysis
guess_range = range(256)
leakage = cw_lascar.sbox_HW_gen
cpa_engines = [CpaEngine("cpa_%02d" % i, leakage(i), guess_range) for i in range(16)]
session = Session(cw_container, engines=cpa_engines).run(batch_size=50)

plt = cw.plot([])
key_guess = []
for i in range(16):
    results = cpa_engines[i].finalize()
    xrange = range(len(results[0xD0]))
    guess = abs(results).max(1).argmax()
    print("Best Guess is {:02X} ({:02X}) (Corr = {})".format(guess, proj.keys[0][i], abs(results).max()))
    plt *= cw.plot(results[guess]).opts(color="red")
    key_guess.append(guess)
    
plt
```

<br>

```output
2025-12-04 15:08:24,538 - lascar.session - INFO - Session Session: 1000 traces, 18 engines, batch_size=50, leakage_shape=(5000,)
INFO:lascar.session:Session Session: 1000 traces, 18 engines, batch_size=50, leakage_shape=(5000,)
Session |100%||1000 trc/1000 | (18 engines, batch_size=50, leakage_shape=(5000,)) |Time:  0:00:080

Best Guess is 30 (2B) (Corr = 0.2591898104698514)
Best Guess is B5 (7E) (Corr = 0.21423782183864643)
Best Guess is 6D (15) (Corr = 0.2249118273725194)
Best Guess is A4 (16) (Corr = 0.24419808849079566)
Best Guess is 9C (28) (Corr = 0.21662783435841632)
Best Guess is DA (AE) (Corr = 0.22466224227257978)
Best Guess is 22 (D2) (Corr = 0.23861233909671403)
Best Guess is 4B (A6) (Corr = 0.23447060776706158)
Best Guess is 59 (AB) (Corr = 0.2106208827503382)
Best Guess is BC (F7) (Corr = 0.21059655792572154)
Best Guess is F2 (15) (Corr = 0.21089579981506548)
Best Guess is 3A (88) (Corr = 0.21908352549409096)
```

> [!figure] ![[Pasted image 20251209123954.png]]

Niente.

Lo scarso risultato è dovuto al fatto che il target ha delay multipli durante la fase di crittazione, e quindi shiftare per un solo offset non è la soluzione.

<br>

***
## 3) DTW Analysis
***

In genere il DTW è un algoritmo molto lento [$O(n^2)$].
ChipWhisperer usa un'approssimazione più veloce, mettiamola in prova usando `radius = 1` (più veloce, meno affidabile):

```python
%%time
import chipwhisperer.analyzer as cwa
resync_traces = cwa.preprocessing.ResyncDTW(proj)
resync_traces.ref_trace = 0
resync_traces.radius = 1
resync_analyzer = resync_traces.preprocess()

plt = cw.plot([])
for i in range(10):
    plt *= cw.plot(resync_analyzer.waves[i])
plt
```

<br>

```output
100%|██████████████████████████████████████████████████████████████████████████████| 1000/1000 [11:08<00:00,  1.50it/s]
CPU times: total: 11min 2s
Wall time: 11min 9s
```

> [!figure] ![[Pasted image 20251209130309.png]]

Vediamo che il risultato è accettabile, ma per il tempo passato a processare diventerà poi inefficiente.
Proviamo una implementazione alternativa data dalla libreria `fastdtw`, che propone una soluzione più veloce in $O(n)$:

```python
%%time
import numpy as np
from fastdtw import fastdtw
import chipwhisperer as cw
from tqdm.notebook import trange

# 1. Impostazioni Iniziali
traces_to_process = 20
# Convertiamo in float e appiattiamo per sicurezza (evita problemi di shape (N,1))
ref_trace = proj.waves[0].astype(float).flatten() 
resynced_waves = []

# Definiamo la funzione distanza manualmente: molto più veloce di scipy usato nella documentazione di fastdtw
# Questa è matematicamente equivalente alla Euclidea per singoli scalari
dist_func = lambda x, y: abs(x - y)

# 2. Loop di Resynchronization
for i in trange(traces_to_process, desc="Resyncing with FastDTW"):
    # Convertiamo e appiattiamo anche la target trace
    target_trace = proj.waves[i].astype(float).flatten()
    distance, path = fastdtw(ref_trace, target_trace, dist=dist_func, radius=1)
    
    # 3. Ricostruzione della traccia (Warping)
    warped_trace = np.zeros(len(ref_trace))
    counts = np.zeros(len(ref_trace))
    
    for (idx_ref, idx_target) in path:
        if idx_ref < len(ref_trace):
            warped_trace[idx_ref] += target_trace[idx_target]
            counts[idx_ref] += 1
            
    # Gestiamo la media ed evitiamo divisione per zero
    counts[counts == 0] = 1 # Sicurezza
    warped_trace = warped_trace / counts
    
    resynced_waves.append(warped_trace)

# 4. Plotting
print("Plotting results...")
plt = cw.plot([])
for wave in resynced_waves:
    plt *= cw.plot(wave)
    
plt
```

<br>

```output
Resyncing with FastDTW: 100% --------- 20/20 [00:07<00:00,  2.64it/s]
Plotting results...

CPU times: total: 8.34 s
Wall time: 8.31 s
```

> [!figure] ![[Pasted image 20251209130842.png]]

Come possiamo vedere è più affidabile, e impiega meno tempo.
Il valore che va scelto è `traces_to_process` che ora è a 20.

Ora proviamo a rieseguire l'attacco CPA sulle tracce sincronizzate:

```python
import chipwhisperer.common.api.lascar as cw_lascar
from lascar import *
cw_container = cw_lascar.CWContainer(resync_analyzer, proj.textins, start=None, end=None) #optional start and end args set start and end points for analysis
guess_range = range(256)
leakage = cw_lascar.sbox_HW_gen
cpa_engines = [CpaEngine("cpa_%02d" % i, leakage(i), guess_range) for i in range(16)]
session = Session(cw_container, engines=cpa_engines).run(batch_size=50)

plt = cw.plot([])
key_guess = []
for i in range(16):
    results = cpa_engines[i].finalize()
    xrange = range(len(results[0xD0]))
    guess = abs(results).max(1).argmax()
    print("Best Guess is {:02X} ({:02X}) (Corr = {})".format(guess, proj.keys[0][i], abs(results).max()))
    plt *= cw.plot(results[guess]).opts(color="red")
    key_guess.append(guess)
    
plt
```

<br>

```output
2025-12-09 13:12:06,238 - lascar.session - INFO - Session Session: 1000 traces, 18 engines, batch_size=50, leakage_shape=(5000,)
INFO:lascar.session:Session Session: 1000 traces, 18 engines, batch_size=50, leakage_shape=(5000,)
Session |100%||1000 trc/1000 | (18 engines, batch_size=50, leakage_shape=(5000,)) |Time:  0:00:050

Best Guess is 2B (2B) (Corr = 0.3663227614350766)
Best Guess is 71 (7E) (Corr = 0.20474194215107097)
Best Guess is E5 (15) (Corr = 0.22444081369235644)
Best Guess is 59 (16) (Corr = 0.21687566362753202)
Best Guess is 28 (28) (Corr = 0.29438868427189335)
Best Guess is 48 (AE) (Corr = 0.2044599375180434)
Best Guess is 22 (D2) (Corr = 0.23802074331160067)
Best Guess is 4B (A6) (Corr = 0.23447060776706158)
Best Guess is 59 (AB) (Corr = 0.2106208827503382)
Best Guess is BC (F7) (Corr = 0.21059655792572154)
Best Guess is F2 (15) (Corr = 0.21089579981506548)
Best Guess is 3A (88) (Corr = 0.21908352549409096)
Best Guess is 9D (09) (Corr = 0.21487837078109595)
Best Guess is 0F (CF) (Corr = 0.21075819159358572)
Best Guess is BB (4F) (Corr = 0.19261753846776164)
Best Guess is F0 (3C) (Corr = 0.23673595260390173)
```

> [!figure] ![[Pasted image 20251209131332.png]]

Possiamo ben vedere che i risultati sono corretti e dal grafico subito sopra notiamo che abbiamo trovato il punto dove la SBOX esegue le operazioni nelle varie tracce sincronizzate.