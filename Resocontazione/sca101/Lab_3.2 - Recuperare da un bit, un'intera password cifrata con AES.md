# Recupero di una password, usando un singolo bit 
***

In questo laboratorio si utilizzerà il ChipWhisperer per ricavare una password in chiaro, a partire da una password cifrata con algoritmo AES, partendo da un unico semplice bit.

<br>

***
## 0) L'algoritmo AES
***
> [!figure] ![[{64170A3A-8B24-4434-A278-87325E4896DC}.png]]
> Rappresentazione grafica esecuzione AES

L'AES funziona come segue:
1. Vengono dati dei parametri in input:
	- Viene dato in input un parametro chiave
	- Viene dato in input un parametro contenente i dati da cryptare
2. Entrambi vengono dati in pasto ad una funzione XOR
3. Il risultato della funzione XOR viene fatto passare per un array S-Box, che fa il lookup del parametro XOR tra i valori dell'array e produce a sua volta un output, che e' fatto tipo
   `"0x" + x + y`
   
	```python
sbox = [
    # 0    1    2    3    4    5    6    7    8    9    a    b    c    d    e    f 
    0x63,0x7c,0x77,0x7b,0xf2,0x6b,0x6f,0xc5,0x30,0x01,0x67,0x2b,0xfe,0xd7,0xab,0x76, # 0
    0xca,0x82,0xc9,0x7d,0xfa,0x59,0x47,0xf0,0xad,0xd4,0xa2,0xaf,0x9c,0xa4,0x72,0xc0, # 1
    0xb7,0xfd,0x93,0x26,0x36,0x3f,0xf7,0xcc,0x34,0xa5,0xe5,0xf1,0x71,0xd8,0x31,0x15, # 2
    0x04,0xc7,0x23,0xc3,0x18,0x96,0x05,0x9a,0x07,0x12,0x80,0xe2,0xeb,0x27,0xb2,0x75, # 3
    0x09,0x83,0x2c,0x1a,0x1b,0x6e,0x5a,0xa0,0x52,0x3b,0xd6,0xb3,0x29,0xe3,0x2f,0x84, # 4
    0x53,0xd1,0x00,0xed,0x20,0xfc,0xb1,0x5b,0x6a,0xcb,0xbe,0x39,0x4a,0x4c,0x58,0xcf, # 5
    0xd0,0xef,0xaa,0xfb,0x43,0x4d,0x33,0x85,0x45,0xf9,0x02,0x7f,0x50,0x3c,0x9f,0xa8, # 6
    0x51,0xa3,0x40,0x8f,0x92,0x9d,0x38,0xf5,0xbc,0xb6,0xda,0x21,0x10,0xff,0xf3,0xd2, # 7
    0xcd,0x0c,0x13,0xec,0x5f,0x97,0x44,0x17,0xc4,0xa7,0x7e,0x3d,0x64,0x5d,0x19,0x73, # 8
    0x60,0x81,0x4f,0xdc,0x22,0x2a,0x90,0x88,0x46,0xee,0xb8,0x14,0xde,0x5e,0x0b,0xdb, # 9
    0xe0,0x32,0x3a,0x0a,0x49,0x06,0x24,0x5c,0xc2,0xd3,0xac,0x62,0x91,0x95,0xe4,0x79, # a
    0xe7,0xc8,0x37,0x6d,0x8d,0xd5,0x4e,0xa9,0x6c,0x56,0xf4,0xea,0x65,0x7a,0xae,0x08, # b
    0xba,0x78,0x25,0x2e,0x1c,0xa6,0xb4,0xc6,0xe8,0xdd,0x74,0x1f,0x4b,0xbd,0x8b,0x8a, # c
    0x70,0x3e,0xb5,0x66,0x48,0x03,0xf6,0x0e,0x61,0x35,0x57,0xb9,0x86,0xc1,0x1d,0x9e, # d
    0xe1,0xf8,0x98,0x11,0x69,0xd9,0x8e,0x94,0x9b,0x1e,0x87,0xe9,0xce,0x55,0x28,0xdf, # e
    0x8c,0xa1,0x89,0x0d,0xbf,0xe6,0x42,0x68,0x41,0x99,0x2d,0x0f,0xb0,0x54,0xbb,0x16  # f
]
	```
   
1. Viene chiamato poi l'AES per cryptare inputdata, con chiave custom
   
	```python
def aes_internal(inputdata, key):
    return sbox[inputdata ^ key]
	```

<br>

***
## 1) Generazione dati e leaking
***
Generiamo i dati che ci servono

```python
import random

input_data = [random.randint(0,255) for _ in range(0,1000)]
```

E poi giochiamo per trovare se in questi dati, di cui conosciamo solo il singolo bit di valore piu' basso, abbiamo valori che possiamo riconoscere.
Il seguente `leaked_data` array ha come contenuto 1 e 0 in base al bit di valore piu' basso.

```python
leaked_data = [(aes_secret(a) & 0x01) for a in input_data]
```

<br>

```output
[1, 0, 0, 1, 1, 1, 1, 1, 1, 0, 1, 1, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 1, 0, 1, 
0, 0, 0, 1, 0, 1, 0, 1, 1, 1, 1, 0, 0, 1, 1, 1, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 
0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 1, 1, 0, 1, 0, 1, 1, 1, 1, 1, 1, 0, 1, 0, 0, 1, 0, 0, 
1, 0, 0, 0, 0, 1, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 1, 0, 0, 0, 1, 1, 0, 1, 1, 1, 
0, 0, 1, 0, 1, 0, 0, 1, 1, 0, 0, 0, 1, 0, 1, 1, 1, 1, 0, 0, 0, 1, 0, 1, 1, 0, 0, 0, 1, 
1, 1, 0, 1, 1, 0, 1, 1, 1, 0, 1, 1, 0, 1, 0, 1, 0, 0, 1, 0, 1, 1, 0, 1, 0, 0, 0, 0, 1, 
0, 1, 1, 0, 1, 1, 1, 1, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 1, 0, 1, 0, 0, 0, 0, 1, 0, 0, 
0, 1, 0, 0, 1, 0, 0, 0, 0, 0, 1, 1, 0, 1, 1, 0, 1, 1, 0, 0, 0, 0, 0, 0, 1, 0, 1, 0, 0, 
1, 1, 1, 0, 0, 1, 1, 1, 1, 1, 0, 0, 1, 1, 1, 1, 1, 0, 1, 0, 0, 0, 1, 0, 1, 0, 1, 1, 1, 
0, 1, 1, 1, 1, 1, 0, 0, 0, 0, 0, 1, 1, 0, 0, 0, 0, 1, 1, 1, 1, 0, 0, 1, 0, 1, 1, 0, 1, 
0, 1, 1, 1, 0, 0, 1, 0, 0, 1, 1, 1, 1, 0, 1, 1, 1, 0, 0, 1, 0, 0, 1, 0, 0, 0, 0, 0, 1, 
0, 1, 0, 0, 1, 1, 0, 1, 0, 0, 1, 1, 0, 0, 0, 0, 1, 0, 1, 0, 1, 1, 0, 1, 0, 1, 1, 0, 1, 
0, 0, 0, 0, 1, 1, 0, 1, 0, 1, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 1, 0, 1, 0, 0, 0, 
0, 0, 0, 1, 0, 0, 1, 0, 0, 0, 1, 0, 0, 1, 1, 1, 0, 0, 0, 0, 0, 1, 0, 1, 1, 1, 0, 0, 1, 
0, 1, 1, 0, 0, 1, 1, 1, 1, 0, 0, 0, 1, 0, 1, 0, 1, 1, 1, 0, 1, 1, 0, 0, 0, 1, 1, 0, 0, 
1, 1, 0, 0, 0, 0, 1, 0, 0, 0, 1, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 1, 0, 1, 0, 0, 1, 0, 
1, 1, 0, 0, 0, 0, 0, 1, 1, 0, 0, 1, 0, 0, 0, 1, 1, 1, 0, 1, 0, 1, 1, 1, 1, 1, 1, 1, 0, 
0, 0, 1, 1, 0, 0, 1, 0, 0, 0, 1, 1, 1, 0, 0, 0, 0, 0, 1, 0, 0, 1, 1, 1, 1, 0, 1, 0, 1, 
0, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 1, 1, 0, 0, 1, 
1, 0, 0, 0, 1, 1, 0, 1, 0, 0, 0, 0, 0, 0, 1, 1, 1, 0, 0, 1, 1, 0, 0, 0, 0, 1, 0, 1, 1, 
0, 0, 0, 0, 1, 1, 1, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 1, 1, 1, 0, 1, 0, 0, 0, 1, 0, 
1, 1, 0, 0, 1, 1, 0, 1, 0, 1, 0, 1, 0, 0, 0, 0, 1, 1, 0, 1, 1, 1, 0, 1, 1, 0, 0, 0, 0, 
0, 0, 1, 1, 1, 1, 1, 1, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 1, 1, 1, 1, 0, 0, 1, 1, 1, 0, 0, 
0, 0, 0, 0, 1, 1, 1, 1, 0, 0, 0, 1, 0, 1, 1, 1, 1, 0, 1, 1, 0, 1, 1, 0, 1, 1, 0, 0, 0, 
0, 0, 1, 0, 1, 1, 0, 0, 0, 1, 1, 0, 1, 1, 1, 0, 1, 1, 1, 1, 0, 0, 1, 1, 0, 1, 1, 1, 0, 
1, 1, 1, 1, 0, 1, 0, 0, 1, 1, 1, 0, 0, 1, 1, 0, 0, 0, 0, 1, 1, 0, 1, 1, 1, 1, 1, 1, 1, 
1, 0, 0, 0, 0, 0, 0, 1, 1, 1, 0, 0, 0, 1, 1, 0, 0, 1, 1, 1, 0, 1, 1, 0, 0, 1, 0, 0, 0, 
0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 1, 1, 1, 1, 0, 1, 0, 1, 1, 1, 0, 0, 0, 0, 1, 1, 0, 
1, 1, 0, 1, 1, 0, 0, 0, 0, 1, 0, 1, 1, 1, 0, 1, 1, 0, 0, 0, 1, 0, 1, 0, 1, 0, 1, 1, 1, 
0, 1, 0, 1, 0, 1, 0, 0, 0, 0, 0, 1, 1, 0, 1, 1, 1, 1, 0, 0, 1, 1, 0, 1, 1, 1, 0, 0, 1, 
0, 1, 1, 0, 1, 0, 0, 1, 0, 0, 0, 0, 0, 0, 1, 0, 0, 1, 1, 1, 1, 0, 0, 1, 1, 0, 0, 1, 1, 
0, 0, 1, 1, 1, 0, 0, 0, 1, 1, 1, 0, 0, 0, 1, 1, 0, 1, 0, 1, 1, 0, 1, 0, 1, 1, 1, 1, 1, 
1, 1, 0, 0, 1, 1, 0, 1, 1, 0, 1, 0, 0, 0, 1, 0, 0, 0, 0, 1, 1, 1, 1, 0, 0, 0, 1, 0, 1, 
0, 1, 1, 1, 0, 1, 1, 1, 1, 1, 0, 0, 1, 0, 0, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0, 1, 0, 1, 0, 
1, 1, 0, 1, 1, 0, 1, 1, 1, 1, 1, 1, 0, 1] 

```

<br>

***
## 2) Guessing della chiave dell'AES
***
Sappiamo l'implementazione dell'algoritmo, non la chiave.
La troviamo semplicemente vedendo se l'array simulato corrisponde a quello originale, sapremo dunque che la chiave di partenza e' la stessa.

Definiamo una funzione di eguaglianza per i valori:

```python
def num_same(a, b):
    
    if len(a) != len(b):
        raise ValueError("Arrays must be same length!")

    if max(a) != max(b):
        raise ValueError("Arrays max() should be the same!")

    same = 0
    
    #Count how many list items match up
    for i in range(0, len(a)):
        if a[i] == b[i]:
            same+=1
    
    return same
```

E cerchiamo l'array che matcha tutti quelli dell'array di input originale.

```python
best_guess = None
best_count = -1

for guess in range(0, 256):
    #Get a hypothetical leakage list - use aes_internal(guess, input_byte) and mask off to only get value of lowest bit
    # COMPORTAMENTO - aes_internal prende un valore di input_data e il valore di guess corrente, il risultato dell'operazione va maskato per il bit piu' piccolo. Questa operazione va a riempire l'array hypothetical_leakage con i valori dell'operazione, eseguita in loop tante volte quanti sono i valori in input_data.
    hypothetical_leakage = [(aes_internal(input_data[i], guess) & 0x01) for i in range(len(input_data))]
    
    #Use our function
    # COMPORTAMENTO - comparazione tra i due array per vedere quanti elementi sono uguali usando lo stesso indice.
    same_count = num_same(hypothetical_leakage, leaked_data)
    
    #Print for debug
    # {:02X} stampa in formato byte hexadecimal invece che decimale, omettendo "0x"
    print("Guess {:02X}: {:4d} bits same".format(guess, same_count))
```

<br>

```Output
Guess 00:  540 bits same
Guess 01:  494 bits same
Guess 02:  544 bits same
Guess 03:  464 bits same
Guess 04:  494 bits same
Guess 05:  558 bits same
Guess 06:  512 bits same
Guess 07:  480 bits same
Guess 08:  502 bits same
Guess 09:  518 bits same
Guess 0A:  506 bits same
Guess 0B:  474 bits same
Guess 0C:  474 bits same
Guess 0D:  428 bits same
Guess 0E:  481 bits same
Guess 0F:  505 bits same
Guess 10:  508 bits same
Guess 11:  541 bits same
Guess 12:  477 bits same
Guess 13:  488 bits same
Guess 14:  538 bits same
Guess 15:  501 bits same
Guess 16:  499 bits same
Guess 17:  508 bits same
Guess 18:  522 bits same
Guess 19:  493 bits same
Guess 1A:  457 bits same
Guess 1B:  454 bits same
Guess 1C:  484 bits same
Guess 1D:  456 bits same
Guess 1E:  466 bits same
Guess 1F:  479 bits same
Guess 20:  526 bits same
Guess 21:  536 bits same
Guess 22:  559 bits same
Guess 23:  478 bits same
Guess 24:  461 bits same
Guess 25:  481 bits same
Guess 26:  550 bits same
Guess 27:  479 bits same
Guess 28:  566 bits same
Guess 29:  539 bits same
Guess 2A:  457 bits same
Guess 2B:  490 bits same
Guess 2C:  489 bits same
Guess 2D:  512 bits same
Guess 2E:  530 bits same
Guess 2F:  539 bits same
Guess 30:  549 bits same
Guess 31:  470 bits same
Guess 32:  473 bits same
Guess 33:  469 bits same
Guess 34:  474 bits same
Guess 35:  460 bits same
Guess 36:  495 bits same
Guess 37:  531 bits same
Guess 38:  445 bits same
Guess 39:  506 bits same
Guess 3A:  452 bits same
Guess 3B:  477 bits same
Guess 3C:  444 bits same
Guess 3D:  452 bits same
Guess 3E:  548 bits same
Guess 3F:  434 bits same
Guess 40:  457 bits same
Guess 41:  473 bits same
Guess 42:  460 bits same
Guess 43:  519 bits same
Guess 44:  483 bits same
Guess 45:  458 bits same
Guess 46:  525 bits same
Guess 47:  510 bits same
Guess 48:  556 bits same
Guess 49:  535 bits same
Guess 4A:  539 bits same
Guess 4B:  537 bits same
Guess 4C:  489 bits same
Guess 4D:  510 bits same
Guess 4E:  509 bits same
Guess 4F:  500 bits same
Guess 50:  519 bits same
Guess 51:  515 bits same
Guess 52:  490 bits same
Guess 53:  538 bits same
Guess 54:  486 bits same
Guess 55:  529 bits same
Guess 56:  451 bits same
Guess 57:  520 bits same
Guess 58:  519 bits same
Guess 59:  455 bits same
Guess 5A:  439 bits same
Guess 5B:  475 bits same
Guess 5C:  491 bits same
Guess 5D:  493 bits same
Guess 5E:  473 bits same
Guess 5F:  514 bits same
Guess 60:  539 bits same
Guess 61:  456 bits same
Guess 62:  563 bits same
Guess 63:  461 bits same
Guess 64:  463 bits same
Guess 65:  544 bits same
Guess 66:  447 bits same
Guess 67:  498 bits same
Guess 68:  423 bits same
Guess 69:  514 bits same
Guess 6A:  495 bits same
Guess 6B:  522 bits same
Guess 6C:  489 bits same
Guess 6D:  469 bits same
Guess 6E:  520 bits same
Guess 6F:  483 bits same
Guess 70:  526 bits same
Guess 71:  440 bits same
Guess 72:  475 bits same
Guess 73:  554 bits same
Guess 74:  518 bits same
Guess 75:  540 bits same
Guess 76:  462 bits same
Guess 77:  532 bits same
Guess 78:  492 bits same
Guess 79:  562 bits same
Guess 7A:  487 bits same
Guess 7B:  497 bits same
Guess 7C:  508 bits same
Guess 7D:  488 bits same
Guess 7E:  467 bits same
Guess 7F:  511 bits same
Guess 80:  497 bits same
Guess 81:  538 bits same
Guess 82:  516 bits same
Guess 83:  538 bits same
Guess 84:  445 bits same
Guess 85:  465 bits same
Guess 86:  491 bits same
Guess 87:  472 bits same
Guess 88:  509 bits same
Guess 89:  519 bits same
Guess 8A:  491 bits same
Guess 8B:  545 bits same
Guess 8C:  484 bits same
Guess 8D:  562 bits same
Guess 8E:  418 bits same
Guess 8F:  531 bits same
Guess 90:  458 bits same
Guess 91:  532 bits same
Guess 92:  466 bits same
Guess 93:  568 bits same
Guess 94:  473 bits same
Guess 95:  507 bits same
Guess 96:  519 bits same
Guess 97:  452 bits same
Guess 98:  472 bits same
Guess 99:  530 bits same
Guess 9A:  524 bits same
Guess 9B:  530 bits same
Guess 9C:  508 bits same
Guess 9D:  537 bits same
Guess 9E:  513 bits same
Guess 9F:  447 bits same
Guess A0:  496 bits same
Guess A1:  441 bits same
Guess A2:  481 bits same
Guess A3:  485 bits same
Guess A4:  452 bits same
Guess A5:  535 bits same
Guess A6:  490 bits same
Guess A7:  475 bits same
Guess A8:  515 bits same
Guess A9:  527 bits same
Guess AA:  460 bits same
Guess AB: 1000 bits same
Guess AC:  540 bits same
Guess AD:  475 bits same
Guess AE:  587 bits same
Guess AF:  476 bits same
Guess B0:  535 bits same
Guess B1:  466 bits same
Guess B2:  483 bits same
Guess B3:  541 bits same
Guess B4:  461 bits same
Guess B5:  518 bits same
Guess B6:  460 bits same
Guess B7:  471 bits same
Guess B8:  501 bits same
Guess B9:  436 bits same
Guess BA:  491 bits same
Guess BB:  569 bits same
Guess BC:  446 bits same
Guess BD:  557 bits same
Guess BE:  470 bits same
Guess BF:  455 bits same
Guess C0:  569 bits same
Guess C1:  507 bits same
Guess C2:  456 bits same
Guess C3:  512 bits same
Guess C4:  509 bits same
Guess C5:  535 bits same
Guess C6:  545 bits same
Guess C7:  427 bits same
Guess C8:  443 bits same
Guess C9:  509 bits same
Guess CA:  500 bits same
Guess CB:  540 bits same
Guess CC:  496 bits same
Guess CD:  539 bits same
Guess CE:  546 bits same
Guess CF:  492 bits same
Guess D0:  502 bits same
Guess D1:  506 bits same
Guess D2:  482 bits same
Guess D3:  446 bits same
Guess D4:  495 bits same
Guess D5:  550 bits same
Guess D6:  538 bits same
Guess D7:  525 bits same
Guess D8:  477 bits same
Guess D9:  465 bits same
Guess DA:  537 bits same
Guess DB:  479 bits same
Guess DC:  472 bits same
Guess DD:  556 bits same
Guess DE:  508 bits same
Guess DF:  420 bits same
Guess E0:  530 bits same
Guess E1:  443 bits same
Guess E2:  546 bits same
Guess E3:  461 bits same
Guess E4:  495 bits same
Guess E5:  458 bits same
Guess E6:  485 bits same
Guess E7:  551 bits same
Guess E8:  478 bits same
Guess E9:  498 bits same
Guess EA:  465 bits same
Guess EB:  457 bits same
Guess EC:  523 bits same
Guess ED:  496 bits same
Guess EE:  424 bits same
Guess EF:  537 bits same
Guess F0:  509 bits same
Guess F1:  492 bits same
Guess F2:  485 bits same
Guess F3:  509 bits same
Guess F4:  526 bits same
Guess F5:  471 bits same
Guess F6:  517 bits same
Guess F7:  563 bits same
Guess F8:  446 bits same
Guess F9:  525 bits same
Guess FA:  462 bits same
Guess FB:  482 bits same
Guess FC:  571 bits same
Guess FD:  510 bits same
Guess FE:  549 bits same
Guess FF:  473 bits same
```

Per trovare proprio la chiave giusta senza dover cercare a mano, creiamo un loop apposito.

```python
import numpy as np

# Crea una lista composta da 256 zeri.
guess_list = [0] * 256

for guess in range(0, 256):  
	# Stessa cosa dello snippet precedente.
    hypothetical_leakage = [(aes_internal(input_data[i], guess) & 0x01) for i in range(len(input_data))]

    # idem qui.
    same_count = num_same(hypothetical_leakage, leaked_data)  

    #Track the number of correct bits
    # COMPORTAMENTO - l'elemento guess_list[range da 0 a 256] prende come valore il numero di match in same_count
    guess_list[guess] = same_count

#Use np.argsort to generate a list of indicies from low to high, then [::-1] to reverse the list to get high to low.
sorted_list = np.argsort(guess_list)[::-1]

#Print top 5 only
for guess in sorted_list[0:5]:
        print("Key Guess {:02X} = {:04d} matches".format(guess, guess_list[guess]))
```

<br>

```Output
Key Guess AB = 1000 matches
Key Guess AE = 0587 matches
Key Guess FC = 0571 matches
Key Guess C0 = 0569 matches
Key Guess BB = 0569 matches
```

Ovviamente pero' questi test sono fatti sapendo che il bit 0 e' il leakage.
Se non sappiamo quale, creiamo una funzione per farlo.

```python
def get_bit(data, bit):
    if bit < 0:
        raise ValueError("bit index must be non-negative")
    # COMPORTAMENTO - essendo che il nostro valore hexa e' composto tipo `0xAA` = `0b10101010`, con il valore "bit" andiamo a prendere il valore nella posizione "bit", in questo caso posizione 7. Nella pratica questo operatore e' uno shifter bitwise, shifta di 7 bit a sinistra e ci fa vedere questo valore al posto del primo bit.
    return (data >> bit) & 1
```

Il seguente e' vero con il codice sopra stante.

```python
assert(get_bit(0xAA, 7) == 1)
assert(get_bit(0xAA, 0) == 0)
assert(get_bit(0x00, 7) == 0)
print("✔️ OK to continue!")
```

La leakage function puo' essere cambiata come segue.

```python
def aes_leakage_guess(keyguess, inputdata, bit):
    return get_bit(aes_internal(keyguess, inputdata), bit)
```

Che possiamo integrare nella nostra funzione looped originale:

```python
for bit_guess in range(0, 8):
    guess_list = [0] * 256
    print("Checking bit {:d}".format(bit_guess))
    for guess in range(0, 256):

        #Get a hypothetical leakage for guessed bit (ensure returns 1/0 only)
        #Use bit_guess as the bit number, guess as the key guess, and data from input_data
        hypothetical_leakage = [aes_leakage_guess(guess, input_data[i], bit_guess) for i in range(len(input_data))]

        #Use our function
        same_count = num_same(hypothetical_leakage, leaked_data)   

        #Track the number of correct bits
        guess_list[guess] = same_count

    sorted_list = np.argsort(guess_list)[::-1]

    #Print top 5 only
    for guess in sorted_list[0:5]:
            print("Key Guess {:02X} = {:04d} matches".format(guess, guess_list[guess]))
```

<br>

```Output
Checking bit 0
Key Guess AB = 1000 matches
Key Guess AE = 0587 matches
Key Guess FC = 0571 matches
Key Guess C0 = 0569 matches
Key Guess BB = 0569 matches
Checking bit 1
Key Guess 73 = 0575 matches
Key Guess 47 = 0572 matches
Key Guess D2 = 0572 matches
Key Guess CF = 0566 matches
Key Guess 0D = 0565 matches
Checking bit 2
Key Guess 23 = 0581 matches
Key Guess FD = 0578 matches
Key Guess 48 = 0573 matches
Key Guess 05 = 0571 matches
Key Guess C3 = 0569 matches
Checking bit 3
Key Guess 3E = 0581 matches
Key Guess EC = 0579 matches
Key Guess 3C = 0569 matches
Key Guess B9 = 0569 matches
Key Guess 25 = 0567 matches
Checking bit 4
Key Guess A6 = 0589 matches
Key Guess 1B = 0572 matches
Key Guess 6F = 0572 matches
Key Guess FB = 0571 matches
Key Guess A3 = 0569 matches
Checking bit 5
Key Guess 52 = 0603 matches
Key Guess 83 = 0585 matches
Key Guess A0 = 0582 matches
Key Guess DE = 0575 matches
Key Guess 97 = 0572 matches
Checking bit 6
Key Guess CD = 0593 matches
Key Guess 45 = 0575 matches
Key Guess 2D = 0574 matches
Key Guess C8 = 0572 matches
Key Guess E3 = 0572 matches
Checking bit 7
Key Guess 1E = 0593 matches
Key Guess 34 = 0581 matches
Key Guess AF = 0580 matches
Key Guess 61 = 0578 matches
Key Guess BF = 0574 matches
```

Questo risultato e' ottenuto senza sapere leak o dati usati nelle funzioni.
Ovviamente e' possibile fare questa procedura solo se si puo' osservare il valore bit.

<br>

***
## 3) Rumore nella funzione AES e plotting success rate
***
Il leakage veniva letto tramite:

```python
leaked_data = [(aes_secret(a) & 0x01) for a in input_data]
```

Per rendere meno vulnerabile la funzione alla lettura di leakage, possiamo modificare la funzione aes_secret per produrre rumore ed errori appositamente per offuscare il processo.

```python
import random
def aes_secret(inputdata):
	secret_key = 0xEF
    correct = aes_internal(secret_key, inputdata)
    
    if random.randint(0, 100) < 10:
        return correct
    else:
        return 0
```

Il codice per l'aggiunta di rumore:

```python
import random

def aes_secret_chance(inputdata, chance_correct):
        secret_key = 0xEF
        correct = aes_internal(secret_key, inputdata)

        if random.randint(0, 100) <= chance_correct:
            return correct
        else:
            return 0

        
def num_same(a, b):
    
    if len(a) != len(b):
        raise ValueError("Arrays must be same length!")
    
    #Count how many list items match up
    same = 0
    for i, _ in enumerate(a):
        if a[i] == b[i]:
            same += 1
    
    return same
        
#This sets the percentage of correct observations
chances_to_try = range(20, 105, 5)
traces_needed = []
    
for chance_correct in chances_to_try:
    leaked_data = [(aes_secret_chance(a, chance_correct) & 0x01) for a in input_data]
        
    #Try for number of traces
    for traces in range(1, len(input_data), 1):
        
        guess_list = [0] * 256

        for guess in range(0, 256):
    
            #Get a hypothetical leakage list - use aes_internal(guess, input_byte) and mask off to only get value of lowest bit
            hypothetical_leakage = [aes_internal(guess, input_byte) & 0x01 for input_byte in input_data[0:traces]]

            #Use our function
            same_count = num_same(hypothetical_leakage, leaked_data[0:traces])

            #Track the number of correct bits
            guess_list[guess] = same_count

        #Use np.argsort to generate a list of indicies from low to high, then [::-1] to reverse the list to get high to low.
        sorted_list = np.argsort(guess_list)[::-1]
        
        if sorted_list[0] == 0xEF:
            print("Found key at %d %% correct data with %d encryptions"%(chance_correct, traces))
            traces_needed.append(traces)
            break
            
    if sorted_list[0] != 0xEF:
        raise ValueError("Failed to find answer for %d %% - need more traces"%(chance_correct))
```

<br>

```output
Found key at 20 % correct data with 32 encryptions
Found key at 25 % correct data with 47 encryptions
Found key at 30 % correct data with 41 encryptions
Found key at 35 % correct data with 17 encryptions
Found key at 40 % correct data with 13 encryptions
Found key at 45 % correct data with 20 encryptions
Found key at 50 % correct data with 11 encryptions
Found key at 55 % correct data with 16 encryptions
Found key at 60 % correct data with 13 encryptions
Found key at 65 % correct data with 7 encryptions
Found key at 70 % correct data with 17 encryptions
Found key at 75 % correct data with 13 encryptions
Found key at 80 % correct data with 13 encryptions
Found key at 85 % correct data with 7 encryptions
Found key at 90 % correct data with 7 encryptions
Found key at 95 % correct data with 7 encryptions
Found key at 100 % correct data with 7 encryptions
```

Plotting:

```python
import matplotlib.pylab as plt

plt.figure(figsize=(6,3), dpi=150)
plt.plot(chances_to_try, traces_needed)
plt.title('Guesses for Single Bit Observation')
plt.xlabel('% Chance of Correct Observation')
plt.ylabel('Encryptions To Recover Key')
```

> [!figure] ![[Pasted image 20251107173553.png]]