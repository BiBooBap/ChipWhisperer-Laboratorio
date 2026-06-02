# Estensione dell'AES da 128 a 256
***
## 1) AES 128 vs 256
***

Trattiamo la versione `AES-256` perchè anche esso puo' essere attaccato allo stesso modo.

In `AES-128` il processo è il seguente:
1. Usa una chiave Master a `16 Byte` per generare un [`Key Schedule`](https://it.wikipedia.org/wiki/Gestore_della_chiave), ovvero una sotto-procedura che genera le altre chiavi utili al funzionamento dell'AES, lungo `176 Byte`, 11 parole, 16 byte per round.
2. Inserisce i `16 Byte` di plaintext in una `State Matrix` 4x4.
3. Combinare la prima `Round Key` con la `State Matrix`.
4. Applicare 10 rounds di trasformazioni allo `State`, coinvolgendo lo `Key Schedule`.
5. Recuperare `16 Byte` di `CipherText` dalla `State Matrix`.

<br>

> [!figure] ![[figura_201_3_1_1.png]]
> Diagramma funzionale dell'AES-128 

<br>

AES-256 è più o meno lo stesso, solo che cambiano le cose in **grassetto**:
1. **Usa una chiave Master a `32 Byte` per generare un [`Key Schedule`](https://it.wikipedia.org/wiki/Gestore_della_chiave), ovvero una sotto-procedura che genera le altre chiavi utili al funzionamento dell'AES, lungo `240 Byte`, 15 parole, 16 byte per round.**
2. Inserisce i `16 Byte` di plaintext in una `State Matrix` 4x4.
3. Combinare la prima `Round Key` con la `State Matrix`.
4. **Applicare 14 rounds di trasformazioni allo `State`, coinvolgendo lo `Key Schedule`.**
5. Recuperare `16 Byte` di `CipherText` dalla `State Matrix`.

<br>

Essendo tale e quale possiamo ripetere lo stesso attacco per entrambi per avere la **prima metà della chiave.**

### 1.1) Seconda metà della chiave
Facile: usiamo la nostra prima round key appena trovata per calcolare la `State Matrix` all'output della prima operazione <u>***`MixColumns`***</u> eseguita.
Da qui, siamo ritornati come prima: abbiamo un'operazione `AddRoundKey` con una chiave sconosciuta e un `SubBytes` lookup.
Ripetiamo l'attacco usando la `State Matrix` calcolata invece del `PlainText` (e dobbiamo essere sicuri che i prossimi `AddAroundKey`/`SubBytes` sono presenti nelle tracce).
Da questo recuperiamo la seconda chiave.

<br>

***
## 2) AES-256 Decryption
***

La sequenza di decrittazione è come segue:
1. `SubBytes`
2. `ShiftRows`
3. `AddAroundKey`

Che è l'inversa della crittazione:
1. `AddAroundKey`
2. `InvShiftRows`
3. `InvSubBytes`

Ignoriamo `InvShiftRows` (serve solo a cambiare quale byte del `CipherText` viene usato con quale byte della chiave), e abbiamo praticamente lo stesso processo della crittazione: `AddRoundKey` seguito da un `InvSubBytes` lookup. Rimpiazza il `PlainText` with the `CipherText` e la `SBOX` con `InvSBOX` nel calcolo dell'hamming weight e recuperiamo i primi 16 byte della chiave di decrittazione.

### 2.1) Seconda metà della chiave
Non è semplice come la crittazione, ma si puo' fare. Dopo `InvSubBytes`:
1. `AddRoundKey`
2. `InvMixColumns`
3. `InvShiftRows`
4. `InvSBOX`

`InvMixColumns` combina 4 byte dello `state` assieme.
Cosi non attacchiamo un singolo byte alla volta (256 valori), ma 4 (4 294 967 296 valori).
Per risolvere, scriviamo l'ultimo step come equazione:

> [!latex] <span class="hide-default-title"></span>
> $$X_{13}= \text{SubBytes}^{-1}\left(\text {MixColumns }^{-1}\left(\text {ShiftRows }^{-1}\left(X_{14} \oplus K_{13}\right)\right)\right)$$

Dove $X_{14}$ è l'output del round 14, $K_{13}$ è la `Round Key` a 16 byte per il round 13 (il nostro punto di attacco).
`MixColumns` è una funzione lineare.

> [!latex] <span class="hide-default-title"></span>
> $$\text{MixColumns(A+B)} = \text{MixColumns(A)} + \text{MixColumns(B)}$$

Usando questa proprietà possiamo scrivere la chiave IPOTETICA del round 13:

> [!latex] <span class="hide-default-title"></span>
> $$K_{13}' = \text{MixColumns}^{-1}(\text{ShiftRows}^{-1}(K_{13}))$$

E possiamo usare questa chiave ipotetica per calcolare l'output:

> [!latex] <span class="hide-default-title"></span>
> $$\left.X_{13}=\text { SubBytes }^{-1}(\text {MixColumns }^{-1}\left(\text {ShiftRows }^{-1}\left(X_{14}\right)\right) \oplus K_{13}^{\prime}\right)$$

Sappiamo tutto $X_{14}$ e possiamo quindi eseguire `InvMixColumns` e `InvShiftRows`, quindi siamo di nuovo ad un `AddRoundKey` seguito da un `InvSubBytes`.
Possiamo poi recuperare la vera round key calcolando:

> [!latex] <span class="hide-default-title"></span>
> $$K_{13} = \text{MixColumns}(\text{ShiftRows}(K_{13}'))$$

Ora che abbiamo le chiavi per i round 13 e 14 possiamo calcolarci il resto del `Key Schedule`, includendo le chiavi per round 1 e 2.

<br>

***
## 3) Alternative decryption
***

Nel diagramma dell'AES c'è un ambiguità: le operazioni `InvMixColumns` e `AddRoundKey` sono invertite di posto.
Essendo che `MixColumns` è lineare, possiamo applicarlo alla `Round Key` e invertire di posto le operazioni.
Alcune volte la decrittazione AES è fatto in questo modo per farlo assomigliare di più al processo di crittazione.