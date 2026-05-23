# Allineamento di tracce in offset usando la SAD
***
## 0) Introduzione
***

Useremo il firmware `simpleserial-aes.c`, ma nel definire i parametri per il flashing aggiungiamo `EXTRA_OPTS = 'ADD_JITTER'`.
Nel firmware, è definito come segue:

```c
#ifdef ADD_JITTER
for (volatile uint8_t k = 0; k < (*pt & 0x0F); k++);
#endif
```

Un loop eseguito 15 volte che crea rumore basandosi sul primo byte del `PlainText`, che è essa stessa una vulnerabilità. 

### 0.1) Snippet Flash & Cattura
```python
SCOPETYPE = 'OPENADC'
PLATFORM = 'CWLITEARM'
CRYPTO_TARGET = 'TINYAES128C'
VERSION = 'HARDWARE'
SS_VER = 'SS_VER_1_1'
EXTRA_OPTS= 'ADD_JITTER'

if VERSION == 'HARDWARE':
    %run "Lab 1_1A - Resynchronizing Traces with Sum of Absolute Difference (HARDWARE).ipynb"
elif VERSION == 'SIMULATED':
    %run "Lab 1_1A - Resychronizing Traces with Sum of Absolute Difference (SIMULATED).ipynb"
```

<br>

***
## 1) CPA contro il Jitter
***

Plottiamo le tracce catturate:

```python
plt = cw.plot([])
for i in range(10):
    plt *= cw.plot(proj.waves[i])
plt
```

> [!figure] ![[bokeh_plot8.png]]

Non si capisce cosa e come attaccare!
Proviamo comunque ad eseguire un attacco CPA:

```python
import chipwhisperer.analyzer as cwa
leak_model = cwa.leakage_models.sbox_output
attack = cwa.cpa(proj, leak_model)
cb = cwa.get_jupyter_callback(attack)
results = attack.run(cb)
```

> [!figure] ![[Pasted image 20260523222520.png]]

Ed effettivamente faila l'esecuzione, essendo che le correlazioni sono basse.
Cio' è dovuto al fatto che le `SBOX` sono in un punto diverso su ogni traccia.

<br>

***
## 2) Manual SAD Resync
***

Situazione molto simile al *Password Bypass*.
La difficoltà ora sta nella presenza di **differenze di tempo** tra le tracce.
Possiamo capire quanto le tracce siano shiftate usando la stessa tecnica del laboratorio menzionato, modificando il calcolo **SAD** per far si che usa solo un subset della traccia in analisi come referenza.
Questo significa che non dobbiamo capire come avere a che fare con le tracce che escono fuori dalla capture window.
Per trovare l'offset utile al nostro fine, ==facciamo scivolare la traccia che dobbiamo resincronizzare==, calcolando il SAD ad ogni offset.
La differenza tra l'offset che abbiamo scelto come referenza e l'offset del SAD più basso sarà il nostro shift temporale.
In pratica, possiamo saltare il cercare tutti gli offset e possiamo usare direttamente il primo offset che cade sotto un threshold come nel lab menzionato.
Se avessimo catturato una traccia ancora più lunga che includeva tutti i round dell'AES, avrebbe avuto il vantaggio di non avere match nei round successivi.
Per iniziare, usiamo una funzione che calcola l'offset tra due tracce usando SAD:

```python
def calculate_trace_offset(ref_trace, orig_offset, target_trace, threshold):
    ref_len = len(ref_trace)
    for i in range(0, len(target_trace) - ref_len):
        if np.sum(abs(ref_trace-target_trace[i:i+ref_len])) < threshold:
            return i - orig_offset
```

Poi, scegliamo una traccia di riferimento.

> [!note] Da tenere in mente:
> 1. Vogliamo che sia abbastanza "unica", non vogliamo che ci siano match prima o dopo.
> 2. L'offset massimo che possiamo avere è limitato da quanto è vicino il riferimento agli estremi della traccia.
> 3. Non ci riguarda per questo lab, ma generalmente non scegliamo la più unica, in quanto se il trigger viene fatto leggermente prima ci sarà una differenza ben visibile nella transizione tra serial e AES, ma per il SAD è non optimal essendo che le parti seriali cambiano molto tra le tracce.

> [!figure] ![[Pasted image 20251202131343.png]]
> Esempio di buona scelta per il calcolo del SAD.

<br>
Ora vediamo nel nostro grafico cosa prendere, plottiamo la prima traccia:

> [!figure] ![[bokeh_plot9.png]]

Tra di esse scegliamo qualche punto "unico", personalmente vado per il range [765, 1255]:

```python
ref_trace = proj.waves[0][765:1255]
cw.plot(proj.waves[0][1700:2000])
```

> [!figure] ![[Pasted image 20251202132326.png]]

Possiamo vedere che vi è la presenza di un punto unico rispetto ai precedenti e successivi.

Dunque ora, possiamo provare a far scivolare la nostra `ref_trace` su un'altra traccia, calcolando il SAD ad ogni punto.

```python
def get_sad_plot(ref_trace, target_trace):
    ref_len = len(ref_trace)
    sads = []
    for i in range(0, len(target_trace) - ref_len):
        sads.append(np.sum(abs(ref_trace-target_trace[i:i+ref_len])))
    return sads

cw.plot(get_sad_plot(ref_trace, proj.waves[1]))
```

> [!figure] ![[Pasted image 20251202132532.png]]

Lo spike più grande è quello che cerchiamo (NON MOLTEPLICI).
Nel nostro caso ci tocca modificare il range leggermente in [765, 955].

Ora vediamo se i plot si allineano:

```python
target_offset = calculate_trace_offset(ref_trace, 765, proj.waves[1], 10)
print(target_offset)

cw.plot(proj.waves[0][:]) * cw.plot(proj.waves[1][target_offset:])
```

> [!figure] ![[Pasted image 20251202133348.png]]

Ora dobbiamo solo shiftarlo in avanti, ma abbiamo bisogno che le tracce siano tutte della stessa lunghezza e muovendole indietro non abbiamo dati alla fine, risultando in tracce più piccole del solito.
Soluzione migliore: **riempire il resto dei dati con zeri**.

```python
target_offset2 = calculate_trace_offset(ref_trace, ???, proj.waves[5], 10)
print(target_offset2)
new_trace = np.zeros(len(proj.waves[0]))
new_trace[-target_offset2:] = proj.waves[5][:target_offset2]

cw.plot(proj.waves[0]) * cw.plot(new_trace)
```

<br>

```output
Target offset = 96
```

> [!figure] ![[Pasted image 20251202133717.png]]

Ora, proviamo il resync valutando per offset in 3 casi:
- \> 0
- \< 0
- \= 0

```python
def resync_with_SAD(ref, orig_offset, target_trace, threshold):
    target_offset = calculate_trace_offset(ref, orig_offset, target_trace, threshold)
    if target_offset > 0:
        new_trace = np.zeros(len(target_trace))
        new_trace[:-target_offset] = target_trace[target_offset:]
        return new_trace
    elif target_offset < 0:
        new_trace = np.zeros(len(target_trace))
        new_trace[-target_offset:] = target_trace[:target_offset]
        return new_trace
    return target_trace
```

```python
traces = [resync_with_SAD(ref_trace, 765, proj.waves[i], 10) for i in range(10)]
plt = cw.plot([])
for i in range(10):
    plt *= cw.plot(traces[i])
plt
```

> [!figure] ![[Pasted image 20251202134149.png]]

Notiamo che tutto si allinea correttamente.

Perfetto, salviamo il progetto:

```python
resync_proj = cw.create_project("Lab 1_1_Resync", overwrite=True)
for trace in proj.traces:
    resync_wave = resync_with_SAD(ref_trace, 765, trace.wave, 10)
    new_trace = cw.Trace(resync_wave, trace.textin, trace.textout, trace.key)
    resync_proj.traces.append(new_trace)
```

E riproviamo l'attacco:

```python
import chipwhisperer.analyzer as cwa
leak_model = cwa.leakage_models.sbox_output
attack = cwa.cpa(resync_proj, leak_model)
cb = cwa.get_jupyter_callback(attack)
results = attack.run(cb)
```

> [!figure] ![[Pasted image 20251202134343.png]]

Successo!

<br>

***
## 3) SAD Resync con CWAnalyzer
***

```python
resync_traces = cwa.preprocessing.ResyncSAD(proj)
resync_traces.ref_trace = 0
resync_traces.target_window = (765, 955)
resync_traces.max_shift = 400
resync_analyzer = resync_traces.preprocess()
```

L'unico valore a noi sconosciuto è `max_shift`, che serve a far scartare a `ResyncSAD` la traccia che deve essere shiftata più di quel valore.
Utile perchè se c'è troppo jitter il punto che cerchiamo si muove fuori dal range catturato.
Meglio scartare la traccia allora, invece di includerla e peggiorare i nostri dati.

Plottiamo le tracce sincronizzate:

```python
plt = cw.plot([])
for i in range(10):
    plt *= cw.plot(resync_analyzer.waves[i])
plt
```

> [!figure] ![[Pasted image 20251204140201.png]]

Ora riproduciamo l'attacco:

```python
import chipwhisperer.analyzer as cwa
leak_model = cwa.leakage_models.sbox_output
attack = cwa.cpa(resync_analyzer, leak_model)
cb = cwa.get_jupyter_callback(attack)
results = attack.run(cb)
```

> [!figure] ![[Pasted image 20251204140309.png]]

Riuscito!