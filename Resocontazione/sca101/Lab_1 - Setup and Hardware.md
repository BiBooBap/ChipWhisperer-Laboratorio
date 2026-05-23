# Hardware e setup 
***

Per il progetto verra' usata la scheda di cattura (capture board) ChipWhisperer-Lite ("Capture + Ufo"), che verra' collegata alla scheda bersaglio (target board) CW308_STM32F3.

> [!figure] ![[Pasted image 20260515165135.png]]

Nel framework questo setup verra' usato immettendo il parametro PLATFORM='CW308_STM32F3'

<br>

***
## 1) Impostazioni della target board
***
I settaggi di default sono i seguenti:

- J1 - 3.3V (CW3.3V)
- J3 - HS2/OUT
- J14 - FILT/FILT_LP/FILT_HP
- J16 - No connection
- S1 - ON
- 3.3V SRC - J1/CW
- VADJ SRC - 3.3V
- 1.2V, 1.8V, 2.5V, 3.3V, LDO SRC - J1/CW
- 5V SRC - J1/CW

> [!figure] ![[Pasted image 20260515165808.png]]

<br>

***
## 2) Connessione
***
Per connetterci alla capture board, dobbiamo eseguire:

```python
import chipwhisperer as cw
scope = cw.scope()
```

Dove `scope` si riferisce al dispositivo che vogliamo usare, in questo caso lasciamo riconoscere automaticamente al framework il dispositivo da usare, avendone uno solo connesso (in questo caso il CWLite).

Per connetterci invece alla target board, dobbiamo eseguire:

```python
target = cw.target(scope, cw.targets.SimpleSerial)
```

Per lo scopo del progetto ci concentreremo sui target SimpleSerial, che potranno essere omessi e saranno default.

I settaggi di default per la target board sono impostati con:

```python
scope.default_setup()
```

E sono i seguenti:

- Imposta il guadagno dell'oscilloscopio a $45$ dB
- Imposta l'oscilloscopio per l'acquisizione di $5000$ campioni
- Imposta l'offset dell'oscilloscopio a $0$ (ovvero, l'acquisizione inizierà non appena verrà attivato il trigger)
- Imposta il trigger dell'oscilloscopio sul fronte di salita
- Invia un clock a $7,37$ MHz al target su `HS2`
- Sincronizza l'ADC dell'oscilloscopio a $4\cdot7,37$ MHz (si noti che questo è sincrono con il clock del target su `HS2`)
- Assegna GPIO1 come `RX` seriale
- Assegna GPIO2 come `TX` seriale

<br>

***
## 3) Firmware
***
Per procedere agli attacchi, dobbiamo buildare e caricare il firmware della target board, usando il build system di ChipWhisperer.

I comandi per buildare i firmware sono:

```bash
%%bash
cd ../firmware/mcu/simpleserial-base/
make PLATFORM=CW308_STM32F3 CRYPTO_TARGET=NONE
```

Per caricarlo invece usiamo:

```python
cw.program_target(scope, cw.programmers.STM32FProgrammer, "path/to/firmware.hex")
```

<br>

***
## 4) Comunicazione con il Target
***
La comunicazione con i target, che avviene attraverso l'oggetto `SimpleSerial target` che abbiamo ottenuto prima, si divide in due categorie:

1. Seriale raw tramite `target.read()`, `target.write()`, `target.flush()`, ecc.
2. Comandi SimpleSerial tramite `target.simpleserial_read()`, `target.simpleserial_write()`, `target.simpleserial_wait_ack()`, ecc.

Il firmware base (`simpleserial-base.c`) ha un comando `'p'` che rimanda indietro (echo) il comando inviato. Proviamolo:

```python
msg = bytearray([0]*16) # simpleserial usa bytearray
target.simpleserial_write('p', msg)
print(target.simpleserial_read('r', 16))
```

È disponibile anche il comando `'k'` che restituisce un ack e un errore in caso di fallimento:

```python
print(target.simpleserial_wait_ack()) # dovrebbe restituire 0
```

I messaggi Simpleserial generalmente hanno il formato:

```python
command_character + ascii_encoded_bytes + '\n'
```

Possiamo fare la stessa cosa usando i comandi seriali raw:

```python
target.write('p' + "00"*16 + '\n')
recv_msg = ""
recv_msg += target.read()
print(recv_msg)
```

<br>

***
## 5) SimpleSerial 2
***
A partire da ChipWhisperer 5.4, è disponibile il nuovo protocollo SimpleSerial 2. Questo protocollo presenta numerosi vantaggi rispetto al vecchio SimpleSerial:

1. I dati sono in formato binario non codificato (ad eccezione del byte stuffing) anziché codificato ASCII, permettendo l'invio di più dati per pacchetto (quasi il doppio).
2. Dispone di campi comando e sottocomando che vengono passati alle funzioni di callback del target. Questo consente, ad esempio, di impostare plaintext, chiave e/o maschera con un singolo pacchetto nel firmware `simpleserial-aes`.
3. Ha un campo per la lunghezza, quindi gli stessi comandi del target possono accettare pacchetti di lunghezza diversa a seconda della situazione.
4. Ha un CRC a 8 bit (0xA6) per l'integrità dei dati.
5. I frame usano Consistent Overhead Byte Stuffing (COBS), facilitando il reset della comunicazione (semplicemente inviando due byte 0x00) e aiutando a individuare byte di lunghezza malformati.

Si può utilizzare compilando il firmware con `SS_VER=SS_VER_2_0` e usando `cw.targets.SimpleSerial2`.

<br>

***
## 6) Catturare le tracce
***
Ora che il target è programmato e sappiamo come comunicare, possiamo registrare alcune tracce di potenza! Per catturare una traccia:

1. Armare il ChipWhisperer con `scope.arm()`. Inizierà l'acquisizione non appena verrà attivato (che nel nostro caso è un fronte di salita su `gpio4`).
2. `scope.capture()` bloccherà l'esecuzione finché il ChipWhisperer non avrà terminato la registrazione, o finché lo scope non andrà in timeout.
3. È possibile rileggere la traccia di potenza catturata con `scope.get_last_trace()`.

Il firmware `simpleserial_base` invierà il trigger al ChipWhisperer quando inviamo il comando `'p'`:

```python
scope.arm()
target.simpleserial_write('p', msg)
ret = scope.capture()
trace = scope.get_last_trace()
```

ChipWhisperer possiede anche la funzione comoda `capture_trace()` che:
1. Invia opzionalmente il comando `'k'`
2. Arma l'oscilloscopio
3. Invia il comando `'p'`
4. Cattura la traccia
5. Legge il messaggio di ritorno `'r'`
6. Restituisce una classe `Trace` che raggruppa i dati della traccia, il messaggio `'p'`, il messaggio `'r'` e il messaggio `'k'`.

Per concludere e disconnettersi dall'hardware:

```python
scope.dis()
target.dis()
```