---
title: "ChipWhisperer-Laboratorio"
---
# ChipWhisperer: uno studio approfondito sugli attacchi Side-Channel

Questa repository raccoglie la resocontazione prodotta sul materiale fornito dal framework [ChipWhisperer](https://github.com/newaetech/chipwhisperer), principalmente con i laboratori formalizzati in formato Jupyter Notebooks, reperibili anche a [questa repository](https://github.com/newaetech/chipwhisperer-jupyter/tree/main).

Si precisa che nella seguente repository sono riuniti solo i materiali riguardanti la resocontazione dei laboratori Side Channel, NON é inclusa la resocontazione dei laboratori riguardanti il Glitching.

Per i laboratori, é stato utilizzato il kit hardware della *NewAE Technology Inc.* denominato `SCAPACK-L2` (il datasheet é reperibile a [questo link](https://media.newae.com/datasheets/NAE-SCAPACK-L2_datasheet.pdf)).

L'hardware per intraprendere il percorso formativo appena descritto é stato concesso dal laboratorio di ricerca ["HABES LAB"](https://habes.cs.unisa.it/). Si ringrazia il suddetto per il supporto e per i materiali forniti.

## Contenuto della repository

La repository è organizzata in poche directory principali:
- `/Resocontazione`: resoconti dei laboratori e delle attività svolte, suddivisi per percorso `sca101` (prima parte Side Schannel) e `sca201` (seconda parte Side Channel).
- `/Code Paste`: frammenti di codice, configurazioni e script di supporto usati durante i laboratori.
- `/Firmware`: sorgenti firmware per i target usati nei test, inclusi gli esempi `simpleserial` e `simpleserial-aes`.
- `/Images`: immagini, schermate, grafici e file multimediali inseriti nei report e nella documentazione.
- `/Extra`: materiali aggiuntivi di supporto, come tabelle o contenuti esportati.
- `/Exported`: preview finale del materiale, organizzata come anteprima di presentazione di ciò che si intendeva mostrare nella tesi.

## Temi

I contenuti presenti nella repository ruotano attorno a:

- analisi di consumo e power analysis;
- introduzione ai principi di side-channel attack;
- esperimenti con ChipWhisperer e relativo ambiente di laboratorio;
- attacchi CPA e DPA su implementazioni AES;
- sincronizzazione delle tracce e analisi dei risultati;
- preparazione e programmazione del firmware di test sul target.

## Struttura
I resoconti presenti in `/Resocontazione` coprono sia la parte introduttiva sia gli esercizi più avanzati. In particolare includono argomenti come:

- setup iniziale e hardware;
- differenze di potenza tra istruzioni;
- password bypass tramite analisi di potenza;
- relazione tra potenza e Hamming weight;
- attacchi CPA su AES;
- sincronizzazione delle tracce;
- estensioni e attacchi su AES-256.

## Provenienza e attribuzione

Questa repository contiene materiale didattico ispirato e in parte derivato dai laboratori ChipWhisperer di NewAE Technology Inc.
I notebook, gli snippet di codice e parte del firmware presenti qui includono contenuti originali ChipWhisperer, adattati per il percorso formativo.
I contenuti originali rimangono attribuiti ai rispettivi autori e sono soggetti alle condizioni della licenza GPL indicata dal progetto ChipWhisperer.
Le analisi, la riorganizzazione del materiale, i resoconti e la documentazione presenti in questa repository sono stati prodotti nell’ambito del progetto di formazione.