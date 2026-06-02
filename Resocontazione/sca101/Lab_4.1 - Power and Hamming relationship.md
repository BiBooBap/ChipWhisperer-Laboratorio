# Correlazione tra consumo energetico e pesi di Hamming
***

In questa lezione si osserverà il legame proporzionale che il consumo energetico ha con i pesi di Hamming, e come esso sia visibile nei calcoli e nei grafici.

<br>

***
## 0) Hamming Weight (pesi di Hamming)
***
Come abbiamo visto c'è una relazione tra il consumo energetico del micro controllore e il tipo o il numero di operazioni che esso esegue.
C'è sicuramente, dunque, una relazione consistente tra il numero di bit settati ad `1` (***Hamming weight***) e l'energia che il dispositivo usa per settarli.

Bella l'idea, sembra semplice, ma non è così facile da calcolare, [come mostrato qui]( [https://en.wikipedia.org/wiki/Hamming_weight#Efficient_implementation](https://en.wikipedia.org/wiki/Hamming_weight#Efficient_implementation)).

<br>

***
## 1) Calcolo Hamming Weight
***
Per qualcosa del genere possiamo realizzare una funzione Python, ma è molto più facile convertire il valore in una stringa di bit e poi contare gli `1`.

```python
def calc_hamming_weight(n):
    return bin(n).count("1")
```

Ancora meglio se creiamo una `lookup table` (calcola tutti i valori da 0 a 255 e poi metti in array):

```python 
HW = [calc_hamming_weight(i) for i in range(0, 256)]
```

<br>

***
## 2) Trovare la SBOX usando gli Hamming Weights
***
Prima problematica: non sappiamo dove l'SBox sta facendo le operazioni (sulla linea temporale delle tracce captate).
Teoricamente vicino all'inizio, magari nei primi 2000 sample.
Quindi proviamo a gruppare le tracce in base alla loro Hamming Weight ed assegnare un colore diverso ad ognuna.

```python
from bokeh.plotting import figure, show
from bokeh.io import output_notebook
from bokeh.palettes import brewer

output_notebook()
p = figure()

plot_start = 0
plot_end = 2000
xrange = list(range(len(trace_array[0]))[plot_start:plot_end])
bnum = 0
color_mapper = brewer['PRGn'][9]

for tnum in range(len(trace_array)):
    hw_of_byte = HW[aes_internal(textin_array[tnum][bnum], key[bnum])]
    p.line(xrange, trace_array[tnum][plot_start:plot_end], line_color=color_mapper[hw_of_byte])

show(p)
```

> [!figure] ![[grafico_101_4_1_1.png]]

Non ci dice niente, è impossibile capire quale sia l'esecuzione della SBOX.
Possiamo provare a **eliminare la forma della traccia e far rimanere solo il segnale dell'output della SBOX.**
Un modo sarebbe quello di avere una distribuzione equilibrata del weighting tra tutti i gruppi di hamming weight, essendo che gli estremi (0 e 8) sono meno comuni rispetto ai valori in mezzo.
Il processo é meglio analizzabile e più veloce eseguendo un plot sulla media di tutti gli hamming weight groups, così da rimuovere gli outliers.

```python
output_notebook()
p = figure()

hw_groups = [[], [], [], [], [], [], [], [], []]
for tnum in range(len(trace_array)):
    hw_of_byte = HW[aes_internal(textin_array[tnum][bnum], key[bnum])]
    hw_groups[hw_of_byte].append(trace_array[tnum])
hw_averages = np.array([np.average(hw_groups[hw], axis=0) for hw in range(9)])
avg_trace = np.average(hw_averages, axis=0)

xrange = list(range(len(trace_array[0]))[plot_start:plot_end])
color_mapper = brewer['PRGn'][9]
for hw in range(9):  
    p.line(xrange, (hw_averages[hw]-avg_trace)[plot_start:plot_end], line_color=color_mapper[hw])
    
show(p)
```

> [!figure] ![[grafico_101_4_1_2.png]]

Vediamo nel punto in cui il grafo ha i valori più alti che la SBOX sta producendo output. Il seguente serve a prenderne i valori.

```python
sbox_loc = np.argmax(abs(hw_averages[0]-avg_trace))
```

Ora che sappiamo dove la SBOX sta venendo utilizzata, plottiamo gli hamming weight averages usando il loro hamming weight in `sbox_loc`:

```python
import numpy as np
hw_avg_array = np.array(hw_averages)

output_notebook()
p = figure(title="HW vs Voltage Measurement")
p.line(list(range(0, 9)), hw_avg_array[:,sbox_loc], line_color="red")
p.xaxis.axis_label = "Hamming Weight of Intermediate Value"
p.yaxis.axis_label = "Average Value of Measurement"
show(p)
```

> [!figure] ![[grafico_101_4_1_3.png]]

> Si noti che la relazione è per lo più lineare, il che probabilmente potrebbe non sorprendere. È logico che impostare 8 bit di dati richieda all'incirca 8 volte la potenza necessaria per impostarne uno solo.
> Si noterebbe anche che la pendenza della curva è negativa. Ciò avviene per una buona ragione. Se si richiama come avviene la misurazione della corrente in ingresso al dispositivo, ci si rendera' conto che la tensione DIMINUISCE all'aumentare della corrente. Cio' e' osservabile nella figura seguente:

> ```
>        Rshunt
> (Vin)----v^v^v^----------||------(To ChipWhisperer)
>                 |
>                 |
>        (To microcontroller)
> ```

> La misurazione viene eseguita per la caduta di tensione sul resistore shunt. Un aumento della corrente provoca un aumento della tensione sul resistore. Quando non scorre corrente, non si registra alcuna caduta di tensione sul resistore. Tuttavia, poiché viene misurata solo un'estremità del resistore, viene osservata una tensione più elevata proprio quando non scorre corrente.
> La correzione piu' semplice per la pendenza e' semplicemente invertire il senso di misurazione (aggiungendo un segno - davanti al valore misurato).