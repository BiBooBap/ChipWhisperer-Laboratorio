# Attacco di tipo CPA nella pratica reale
***
## 0) Setup
***

```jupyter
SCOPETYPE = 'OPENADC'
PLATFORM = 'CWLITEARM'
CRYPTO_TARGET='TINYAES128C'
SS_VER='SS_VER_1_1'

%%bash -s "$PLATFORM" "$CRYPTO_TARGET" "$SS_VER"
cd ../../../firmware/mcu/simpleserial-aes
make PLATFORM=$1 CRYPTO_TARGET=$2 SS_VER=$3

%run "../../Setup_Scripts/Setup_Generic.ipynb"

fw_path = '../../../firmware/mcu/simpleserial-aes/simpleserial-aes-{}.hex'.format(PLATFORM)
cw.program_target(scope, prog, fw_path)

reset_target(scope)
```

<br>

***
## 1) Cattura
***

Il seguente apre un plot che si aggiorna automaticamente.

```Jupuyter
%run "../../Helper_Scripts/plot.ipynb"
plot = real_time_plot(plot_len=3000)
```

Ora catturiamo:

```python
from tqdm.notebook import trange
ktp = cw.ktp.Basic()

#Set your project name here
project = cw.create_project("projects/lab51_examplecpa", overwrite = True)

#Set your number of traces here
num_traces = 250

for i in trange(num_traces, desc='Capturing traces'):
    key, text = ktp.next()  # manual creation of a key, text pair can be substituted here
    trace = cw.capture_trace(scope, target, text, key)
    if trace is None:
        continue
    project.traces.append(trace)
    
    #Send every 10th trace?
    if i % 10 == 0:
        plot.send(trace)
        
project.save()
```

> [!figure] ![[Pasted image 20251127173332.png]]

```python
scope.dis()
target.dis()
```

<br>

***
## 2) Analisi dei dati
***

Facciamo l'attacco usando il Jupyter callback:

```python
import chipwhisperer.analyzer as cwa
#pick right leakage model for your attack
leak_model = cwa.leakage_models.sbox_output
attack = cwa.cpa(project, leak_model)
results = attack.run(cwa.get_jupyter_callback(attack))
```

> [!figure] ![[20251127-1635-35.6798478-ezgif.com-video-to-gif-converter.gif]]
> GIF del processo

> [!figure] ![[Pasted image 20251127173841.png]]
> Risultato finale

<br>

***
## 3) LASCAR
***

Lascar è una libreria che facilita l'analisi degli attacchi Side Channel.
Quick Setup:

```python
import chipwhisperer.common.api.lascar as cw_lascar
from lascar import *
cw_container = cw_lascar.CWContainer(project, project.textins)
cpa_engines = [CpaEngine("cpa_%02d" % i, cw_lascar.sbox_HW_gen(i), range(256)) for i in range(16)]
session = Session(cw_container, engines=cpa_engines).run(batch_size=50)
```

```output
2025-11-27 17:42:03,982 - lascar.session - INFO - Session Session: 250 traces, 18 engines, batch_size=50, leakage_shape=(5000,)
INFO:lascar.session:Session Session: 250 traces, 18 engines, batch_size=50, leakage_shape=(5000,)
Session |100%||250 trc/250 | (18 engines, batch_size=50, leakage_shape=(5000,)) |Time:  0:00:0501
```

Vediamo un po' questi dati come sono fatti:

```python
import chipwhisperer.analyzer as cwa
disp = cw_lascar.LascarDisplay(cpa_engines, list(project.keys[0]))
disp.show_pge()
```

Il risultato tabellare (una parte) è osservabile in versione completa solo da notebook o browser:

> ![[5_1_table.html]]