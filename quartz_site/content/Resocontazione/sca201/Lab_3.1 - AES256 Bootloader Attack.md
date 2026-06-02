# Attacco ad un bootloader protetto da AES a 256bit
***
## 0) Bootloaders
***

Il bootloader è un firmware speciale che permette agli utenti di caricare nuovi programmi nella memoria dei nostri microcontrollori.
Molto utile quando vanno applicate delle patch o degli update su programmi complessi.
Il bootloader riceve informazioni da un mezzo di comunicazione e le conserva in memoria.

Molte compagnie, per motivi di sicurezza, non permettono liberamente questo upload di programmi da parte degli utenti.
Per farlo, le compagnie aggiungono una firma segreta al codice del firmware e poi criptano il tutto con una chiave.
Il bootloader al caricamento di un nuovo firmware lo decripta e ne verifica la firma. Solo nel caso coincida allora viene scritto in memoria.

In questo laboratorio verrà fatto qualcosa del genere, con l'aggiunta di una misura di sicurezza nel bootloader, il cipher-block chaining (CBC mode).

> [!definition] $\textbf{Modalità operativa a cifratura a blocchi}$
> $$\text{In crittografia, la "modalità operativa a cifratura a blocchi" è un algoritmo che usa la }$$
> $$\text{cifratura a blocchi per garantire autenticità.} $$
> 
> $$\text{La cifratura a blocchi garantisce solo la sicurezza (cripta e decripta) di un blocco a }$$
> $$\text{lunghezza fissa di bit (chiamata "blocco").}$$
> 
> $$\text{Una modalità operativa descrive come ripetere una singola operazione di cifratura a }$$
> $$\text{blocco per trasformare in modo sicuro una quantità di dati più grande di un solo blocco.}$$
> 
> $$\text{Molte modalità operative richiedono una sequenza binaria univoca, spesso chiamata }$$
> $$\text{"vettore di inizializzazione", per ogni operazione di criptazione.}$$
> $$\text{Esso deve essere non-ripetente, e per alcune modalità deve essere anche randomico.}$$
> 
> $$\text{Viene usato per far si che per un plaintext ci sia un ciphertext risultante differente per }$$
> $$\text{ogni iterazione di cifratura, sulla stessa chiave.}$$
> 
> $$\text{La cifratura a blocchi nella trasformazione operano SEMPRE con una grandezza fissa.}$$

==**Il nostro obiettivo è trovare la chiave segreta usata per criptare e il vettore di inizializzazione CBC, così da mascherare il nostro firmware.**==

<br>

### 0.1) Protocollo di Comunicazione del Bootloader
Il protocollo di comunicazione opera sulla porta seriale a un baud rate di 38400.

Nell'esempio qui presente il bootloader aspetta continuamente nuovi dati, mentre realisticamente la migliore idea sarebbe quella di forzare il bootloader attraverso una sequenza di comandi.

I comandi mandati al bootloader sono come di seguito:

```
		      |<-------- Encrypted block (16 bytes) ---------->|
		      |                                                |
+------+------+------+------+------+------+------+ .... +------+------+------+
|     0x00    |    Signature (4 Bytes)    |  Data (12 Bytes)   |   CRC-16    |
+------+------+------+------+------+------+------+ .... +------+------+------+
```

Composto da 4 parti:
- `0x00`: 1 byte di header fisso.
- `Firma`: una costante segreta di 4 byte, verrà controllata dopo aver decriptato il messaggio contenente il firmware.
- `Data`: 12 byte del firmware in arrivo, il sistema ci forza questa quantità in ogni messaggio, per bootloader più completi poi possono essere inseriti invece frame a lunghezza variabile.
- `CRC-16`: un checksum di 16 bit che usa il polinomiale CRC-CCITT (`0x1021`); il LSB (Least Significat Bit) del CRC viene inviato prima, seguito poi dal MSB (Most Significant Bit); il bootloader risponde sulla porta seriale, descrivendo se il CRC è valido o meno.

Come descritto nel diagramma il blocco a 16 byte non è mandato come testo in chiaro, ma criptato con AES256 in modalità CBC.

> *DA CONTINUARE*