# Attacco di correlazione tramite libreria CWAnalyzer
***
## 0) Introduzione
***

Realizzeremo lo stesso attacco sull'AES key dello scorso lab, ma usando `ChipWhisperer Analyzer` per avere info aggiuntive.

<br>

***
## 1) Catturiamo le tracce
***

```python
# we can access wave, textin, etc as a whole with proj.traces
for trace in proj.traces:
    print(trace.wave[0], trace.textin, trace.textout, trace.key)

# can also access individually with proj.waves, proj.textins, etc.
for wave in proj.waves:
    print(wave[0])
```

<br>

```output
-------------------------------------------------
					  TUTTO
-------------------------------------------------
0.078125 CWbytearray(b'b4 9f e3 86 f5 3e d8 38 ce 05 0f 19 f6 ca ca 24') CWbytearray(b'55 27 b9 6f a1 cb 89 e9 fe 9c 04 65 99 06 4d a6') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.080078125 CWbytearray(b'01 30 f3 c4 e0 60 0d 5c a5 1b 51 1f 64 1f 54 0a') CWbytearray(b'37 43 ef 6b bc b2 91 d9 51 98 59 ad 40 95 30 66') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0830078125 CWbytearray(b'af 3f 7c ab 5b 50 a5 1b b0 23 62 be 22 30 27 22') CWbytearray(b'86 08 b0 52 72 b8 b1 15 76 d7 e0 71 ae dd 2a a2') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.080078125 CWbytearray(b'70 e0 16 e3 37 bb 18 ce c2 da b1 d7 e6 37 76 e7') CWbytearray(b'ea 31 5e 44 47 68 5a 2a 45 da 81 bc e1 a8 63 6d') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.080078125 CWbytearray(b'0a 43 ec 82 ad 27 0b 61 a6 41 f2 fc b3 7d 49 23') CWbytearray(b'15 9f c5 0a 8c 83 c8 d4 25 39 17 63 60 32 94 bf') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0791015625 CWbytearray(b'3d f7 7e fc d7 da 94 6f e5 37 9b 28 f9 0a 92 d2') CWbytearray(b'ff 41 21 e3 19 ec f5 e5 b3 c3 d9 26 8c ab 4c 3c') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.08203125 CWbytearray(b'38 b9 c5 54 c4 05 eb eb 5c 1f 24 0a b0 4c 66 ea') CWbytearray(b'ab 2d 91 94 fa 60 62 d1 0c 4c 92 31 3f 0b c5 2a') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0810546875 CWbytearray(b'ef 20 c9 45 63 a1 2c 74 44 5d f1 5c 74 d7 03 fc') CWbytearray(b'60 a6 3a 71 57 0b 64 d3 46 f3 20 02 9f a0 76 d7') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0771484375 CWbytearray(b'18 3f b4 53 56 e7 24 41 65 55 0e ad dc 87 23 4c') CWbytearray(b'9a 2e 75 07 8f cd 0c 2d e8 3e 37 6e 5b b8 c5 48') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.078125 CWbytearray(b'36 f4 38 40 bf d5 93 2e 0d b9 85 29 62 b4 10 35') CWbytearray(b'c0 71 df 4b 71 12 d6 14 2f 70 98 5a 43 91 8a 47') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.078125 CWbytearray(b'3c 0a 0e d4 eb 07 9a 93 df 4a f3 39 68 2e af 4b') CWbytearray(b'87 e5 e9 44 7a 4e ff 54 94 e0 27 09 d1 f3 a2 35') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0810546875 CWbytearray(b'1f 4f 9c 67 65 bc 41 a8 ad 97 bb fd ce d2 8b 3d') CWbytearray(b'f0 25 3e ba 0f c4 77 0c 6f 2d 23 39 92 21 fb f7') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0791015625 CWbytearray(b'41 69 d2 d9 5d 45 84 df b0 f6 65 13 d6 15 92 24') CWbytearray(b'9f 2e 84 03 1e 71 9f b0 5f 82 2a 6c 35 1f 0f 4e') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0791015625 CWbytearray(b'47 7c 6b 69 a0 f6 c4 e3 84 c3 f6 1b 40 08 bc a3') CWbytearray(b'5f ed b5 e3 4a ce 61 f3 ec bd 63 22 54 43 85 6c') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.078125 CWbytearray(b'ba ed 9d 9f 3e 22 36 c2 4e 54 c4 bd e3 03 12 81') CWbytearray(b'12 0d 8a 47 11 a4 a9 95 6c 6b 55 eb 27 aa 57 a1') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0810546875 CWbytearray(b'21 fe 11 06 bd 94 1f 3a 06 04 f4 e1 4c 7a a5 23') CWbytearray(b'ad 9a 4b db 19 55 8c 13 40 3a 69 80 3c 74 13 dc') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.080078125 CWbytearray(b'b1 c4 f1 a8 f5 24 8c 76 7f 3c 7a 8e d5 51 b2 d3') CWbytearray(b'9d 3b db 42 57 c4 b6 68 36 25 f9 27 1c 0f 6d f4') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0810546875 CWbytearray(b'a4 bf 19 53 fe 6e f8 ec d4 a4 0d 93 94 e8 7b 61') CWbytearray(b'c9 a5 0a 28 25 ab d7 db 28 e9 86 ea 5a d6 ae bd') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.080078125 CWbytearray(b'35 ea 05 51 19 a7 01 49 5f 67 3c e7 f7 6b 8a 4e') CWbytearray(b'6c 55 b5 7c 7d 84 fc eb 9b 9a c4 e6 53 7b ec 49') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.083984375 CWbytearray(b'31 67 dd cf aa 40 ce 7c e2 2a 9e a3 1c d9 05 80') CWbytearray(b'2e b8 ff 2f 2c f4 2d f8 2e 20 64 56 8d 06 28 53') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0810546875 CWbytearray(b'ae 75 07 24 c9 d5 5d 47 16 77 dc bb 70 9c 42 ac') CWbytearray(b'63 79 84 d9 93 86 88 cb b1 e2 0d 19 05 48 e6 96') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0830078125 CWbytearray(b'60 e1 58 a6 8b dc fa 2f 87 7e 74 b4 43 3b b5 9b') CWbytearray(b'12 cd fd 39 fe 23 ed 51 85 c4 cc 2a aa 35 55 5b') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.078125 CWbytearray(b'c1 80 e8 50 f8 e2 c0 48 7d 44 13 4c e8 87 00 90') CWbytearray(b'80 e4 5a 15 47 6e 7c 9f 9d 63 fd 29 b7 f8 ee 14') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0791015625 CWbytearray(b'1a de f0 e0 86 a0 57 14 18 e1 65 be 9d ba c4 e1') CWbytearray(b'a0 19 c8 1e 85 72 89 cd ea 66 c1 82 91 1f 55 b3') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0810546875 CWbytearray(b'1b 12 ae 4b af 71 d4 dc d8 b0 be ab e3 41 68 ca') CWbytearray(b'80 38 5b f8 d4 75 b9 f6 3f 2a 03 0a 7b 84 f8 fe') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0791015625 CWbytearray(b'88 52 4d b3 fb 75 a1 c7 30 aa 91 3a 9b 44 46 c8') CWbytearray(b'17 3e cb dc 95 d5 61 71 4f f6 90 fd ae e3 99 84') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0810546875 CWbytearray(b'4d 3a ed b3 65 a6 73 3b f4 82 64 6e fd 08 ea 7c') CWbytearray(b'82 17 03 c7 40 a8 70 41 f3 f9 50 b6 b3 6a b1 e7') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.080078125 CWbytearray(b'73 ea 07 1c 50 f8 5e 97 15 87 b5 8c 72 b9 6e 60') CWbytearray(b'c8 99 f9 4e 58 4e 83 35 6b ef d0 c5 a5 41 3d 3e') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.08203125 CWbytearray(b'68 94 08 2e b2 c6 07 d3 d2 90 b6 13 32 28 38 5e') CWbytearray(b'ad ca 7c dc 64 6e 86 2c 1b f1 81 72 e5 f3 c5 10') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0791015625 CWbytearray(b'7f 7f 0d 9d 3a 9e ba 86 1e e9 8a a6 88 66 39 98') CWbytearray(b'd0 52 c6 2e ee ee 15 cf 8e 8f 40 cf 86 45 94 dd') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0830078125 CWbytearray(b'24 55 bd fa 5d 8e 4f 18 5e 09 13 60 b0 64 e2 16') CWbytearray(b'7d 4c 57 1c fb 12 bc 3e 7d 4a 4a 7b b6 07 b4 72') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0771484375 CWbytearray(b'8c b4 58 56 b3 2a c7 e5 ce f0 6b db 94 38 f8 80') CWbytearray(b'14 e9 6f 07 17 a3 09 51 76 34 f7 4b c5 69 3c 0a') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0830078125 CWbytearray(b'c4 3e a0 f9 00 3d 7d a8 4e f4 12 4f 2e 9a ea f1') CWbytearray(b'fd c6 e8 2e 0d 12 1e 10 33 77 39 6c 85 db 47 a1') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.076171875 CWbytearray(b'c0 31 a9 22 57 d0 89 ba b3 17 fe d7 f9 36 2a d3') CWbytearray(b'99 9f 3f de c5 2f dd d5 ed eb 0d b0 6f 32 19 4c') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0791015625 CWbytearray(b'6b c9 6d b9 45 43 d7 71 72 7f 18 86 43 50 f6 65') CWbytearray(b'e6 cd 7d 99 b2 05 1b 32 c3 97 e5 a2 a9 d0 fb c0') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0810546875 CWbytearray(b'b8 35 c0 74 04 bf 52 db e4 e1 07 d3 a6 88 c9 ab') CWbytearray(b'79 59 cb 0c b7 30 4d 0a c6 ab 1c f7 cc f9 c8 f7') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.078125 CWbytearray(b'df 4c 24 61 e1 59 36 ff 33 e6 ea 4d 67 ce 62 40') CWbytearray(b'34 16 45 d8 b7 72 1a 8e a2 46 58 93 6e 50 d5 57') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.08203125 CWbytearray(b'46 4c a5 1b 7c 49 3f 44 40 ba 1c 4b af dd f8 8f') CWbytearray(b'8f 29 4b d5 13 7c b3 b6 da 09 cb 9a 59 23 a8 68') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.078125 CWbytearray(b'58 00 1d e9 4d b6 c4 04 55 52 bf 82 8a 2a 7f 36') CWbytearray(b'f7 51 57 d3 fb 24 74 60 a5 f4 19 08 c1 25 79 2e') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0791015625 CWbytearray(b'2e 7f cc 70 cf 1a 85 a5 65 fe ac ef e4 0e 26 10') CWbytearray(b'52 3f ef f1 73 02 ce 96 00 7a b4 7d 2d 41 14 09') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0810546875 CWbytearray(b'c6 64 8e 15 03 1e db dc 7d 2a 5b 7c cc 79 ff bb') CWbytearray(b'fe c4 2c 5b 05 df 35 e2 99 22 b7 9a 1b 56 2d 1b') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0791015625 CWbytearray(b'13 11 a7 21 3b 0d 4a 31 e6 9a 98 c0 67 87 ad b6') CWbytearray(b'7b 02 d4 ae 52 a8 1b 65 78 12 02 88 42 42 44 4c') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.080078125 CWbytearray(b'03 f1 df 57 b3 67 ab e6 5e c9 79 dd 3f 5b 04 d3') CWbytearray(b'1b 33 8f 10 d1 ba cd d0 13 48 41 8d aa 13 51 be') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.078125 CWbytearray(b'f5 03 c1 41 73 60 15 a4 e1 86 90 19 75 81 20 9e') CWbytearray(b'03 10 d4 16 b7 05 79 3d 9a fa f1 27 0f 10 30 19') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.078125 CWbytearray(b'6b 74 70 05 b9 a3 fb 1f d8 7c 35 ae 30 f6 f6 5a') CWbytearray(b'0a 9a 6d 79 64 f5 dd d5 71 13 84 ae 85 be bc 31') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0810546875 CWbytearray(b'bf 42 84 e3 4b 5b 33 67 32 63 bb 38 8c 30 61 ff') CWbytearray(b'02 c9 f7 29 47 26 bd bd a4 64 a1 c8 c0 f2 23 c3') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0791015625 CWbytearray(b'f2 d6 08 9f 36 d8 d3 6e 42 89 01 04 52 f6 bb 28') CWbytearray(b'6c 90 d1 f8 da da 0b 2c 42 a6 0e 53 b4 18 f5 01') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0810546875 CWbytearray(b'e3 e2 7e e1 ef 2d d7 c9 99 31 35 52 ec 17 c7 9c') CWbytearray(b'f5 01 50 d1 23 92 9f 9e 8e d9 1e 25 d0 7b 74 88') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.08203125 CWbytearray(b'ca 5e f7 60 fe 93 5e d9 0b 49 8a 88 72 93 54 7e') CWbytearray(b'ee ef b9 f8 b9 6b 0c d6 1b c4 03 01 b2 a1 e2 24') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')
0.0771484375 CWbytearray(b'52 7d 50 27 28 f0 1b 6b 5b b7 a5 3c 1e 3f af bf') CWbytearray(b'4b 92 81 b6 be 84 19 99 21 c3 95 90 42 35 bd f6') CWbytearray(b'2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c')

-------------------------------------------------
				INDIVIDUALMENTE
-------------------------------------------------
0.078125
0.080078125
0.0830078125
0.080078125
0.080078125
0.0791015625
0.08203125
0.0810546875
0.0771484375
0.078125
0.078125
0.0810546875
0.0791015625
0.0791015625
0.078125
0.0810546875
0.080078125
0.0810546875
0.080078125
0.083984375
0.0810546875
0.0830078125
0.078125
0.0791015625
0.0810546875
0.0791015625
0.0810546875
0.080078125
0.08203125
0.0791015625
0.0830078125
0.0771484375
0.0830078125
0.076171875
0.0791015625
0.0810546875
0.078125
0.08203125
0.078125
0.0791015625
0.0810546875
0.0791015625
0.080078125
0.078125
0.078125
0.0810546875
0.0791015625
0.0810546875
0.08203125
0.0771484375
```

<br>

***
## 2) ChipWhisperer Analyzer
***

```python
import chipwhisperer.analyzer as cwa

# Modello di leak, la libreria offre tante possibilità ma ora useremo la SBOX
leak_model = cwa.leakage_models.sbox_output
# Restante setup in una linea
attack = cwa.cpa(proj, leak_model)
# "attack" avrà il settaggio per l'attacco, vediamo quale
print(attack)
```

<br>

```output
<chipwhisperer.analyzer.attacks.cpa_new.CPA object at 0x000002990C78D7C0>
project     = <chipwhisperer.common.api.ProjectFormat.Project object at 0x000002992DD55340>
leak_model  = <chipwhisperer.analyzer.attacks.models.AES128_8bit.AES128_8bit object at 0x000002992DD57EC0>
algorithm   = <chipwhisperer.analyzer.attacks.cpa_algorithms.progressive.CPAProgressive object at 0x000002992DEA1BB0>
trace_range = [0, 50]
point_range = [0, 5000]
subkey_list = range(0, 16)
```

```python
# andiamo a runnare l'attacco e stampiamo il risultato
results = attack.run()
print(results)
```

<br>

```output
Subkey KGuess Correlation
  00    0x2B    0.90736
  01    0x7E    0.85663
  02    0x15    0.87505
  03    0x16    0.88683
  04    0x28    0.89112
  05    0xAE    0.90771
  06    0xD2    0.84563
  07    0xA6    0.87228
  08    0xAB    0.82817
  09    0xF7    0.86401
  10    0x15    0.84986
  11    0x88    0.87151
  12    0x09    0.89201
  13    0xCF    0.79348
  14    0x4F    0.88360
  15    0x3C    0.90672
```

Possiamo ricevere tutte le informazioni catturate:

```python
# 1.
find_maximums() -> [subkey0_data, subkey1_data, subkey2_data, ...]
    
# 2.
subkey0_data -> [guess0, guess1, guess2, ...]
    
# 3.
guess0 -> (key_guess, location_of_max, correlation)

# Es: prelevo la correlazione della 3a best guess della 4a subkey
print(attack_results.find_maximums()[4][3][2])
```

La locazione del punto di massimo non viene calcolata normalmente, quindi il valore ritorna 0.
Usando `pandas` possiamo stampare il dataset come `dataframe` sistemato:

```python
import pandas as pd
stat_data = results.find_maximums()
df = pd.DataFrame(stat_data).transpose()
print(df.head())
```

<br>

```output
                                0                                1   \
0   [43, 1305, 0.9073640009136109]  [126, 1481, 0.8566302200083407]   
1    [13, 1587, 0.621022146905427]   [105, 656, 0.6665308688736016]   
2    [76, 3538, 0.602277120236324]    [77, 4920, 0.640808017098239]   
3  [105, 3019, 0.5950681167956496]   [46, 3973, 0.6218683406179167]   
4   [218, 368, 0.5897039445166778]   [189, 3365, 0.620851242955716]   

                                2                                3   \
0   [21, 1658, 0.8750546084178402]    [22, 1834, 0.886825532999078]   
1  [202, 4708, 0.6663604415734241]   [21, 4840, 0.6806136843114782]   
2   [10, 4324, 0.6141845602143384]  [120, 3167, 0.6257592367548838]   
3  [184, 4372, 0.6126468798970455]     [139, 2, 0.6158517443910474]   
4   [89, 3987, 0.6112111820500178]   [38, 1736, 0.6121114475024835]   

                                4                                5   \
0   [40, 1346, 0.8911182329454419]  [174, 2042, 0.9077077665087513]   
1   [91, 2392, 0.6264604330623623]  [137, 2643, 0.6268504089407452]   
2   [49, 3257, 0.6099139256487107]  [147, 4038, 0.6253893119530144]   
3  [169, 4076, 0.6040905829966237]  [162, 1435, 0.6201123193278704]   
4    [223, 468, 0.597428567290331]    [32, 1311, 0.618646812130935]   

                                6                                7   \
0  [210, 1698, 0.8456339273954899]  [166, 1873, 0.8722778663794888]   
1  [151, 3338, 0.6786909611637213]   [56, 4537, 0.6213337671467957]   
2    [92, 974, 0.6302579094570255]  [112, 2272, 0.6128744322262069]   
3   [46, 1526, 0.6000077747649059]  [165, 4871, 0.6065616860785036]   
4  [224, 3395, 0.5949993471105041]   [24, 3469, 0.5980513859876248]   

                                8                                9   \
0  [171, 1386, 0.8281696638903571]  [247, 1561, 0.8640124889580868]   
1  [232, 1547, 0.6345777818929318]   [33, 3776, 0.6347983988310574]   
2    [2, 4377, 0.6129689747322576]    [17, 150, 0.6155167124457388]   
3   [61, 2454, 0.6004979766076343]  [213, 2214, 0.6153148889999164]   
4   [161, 487, 0.5999049424398406]   [95, 4757, 0.5982154265108106]   

                                10                               11  \
0   [21, 1738, 0.8498619119357245]   [136, 1914, 0.871506620966658]   
1    [33, 4611, 0.625146254254256]  [173, 1413, 0.6423700190742514]   
2  [109, 1872, 0.6227565748031659]  [134, 2152, 0.6156890174005362]   
3  [103, 1811, 0.5951907582281747]   [252, 4285, 0.607053434479675]   
4  [209, 3390, 0.5942484954996268]   [191, 251, 0.6048204898635895]   

                               12                               13  \
0   [9, 1426, 0.8920069282360187]  [207, 1604, 0.7934790169155316]   
1  [109, 142, 0.6805991010381229]   [49, 4298, 0.6279238886471684]   
2  [58, 3092, 0.6393083135517051]  [231, 3173, 0.6248762945419124]   
3  [28, 3281, 0.6314243144304224]  [143, 3451, 0.6210933227930915]   
4  [230, 3512, 0.612938358745644]   [47, 3310, 0.6152872010563832]   

                               14                               15  
0  [79, 1778, 0.8835994224321714]   [60, 1954, 0.9067203814788657]  
1   [59, 1305, 0.633155365827812]  [208, 1421, 0.6591998522002289]  
2  [14, 1764, 0.6135686267658489]   [81, 3116, 0.6472588170629128]  
3  [41, 4382, 0.6046702280073822]   [23, 1170, 0.6322395052806715]  
4  [128, 699, 0.6003284463288286]    [91, 1152, 0.619943001493882]
```

E ora, un po' di stile:

```python
key = proj.keys[0]
def format_stat(stat):
    return str("{:02X}<br>{:.3f}".format(stat[0], stat[2]))

def color_corr_key(row):
    global key
    ret = [""] * 16
    for i,bnum in enumerate(row):
        if bnum[0] == key[i]:
            ret[i] = "color: red"
        else:
            ret[i] = ""
    return ret

df.head().style.format(format_stat).apply(color_corr_key, axis=1)
```

> [!figure] ![[Pasted image 20251127154413.png]]

Possiamo migliorarlo dandogli un po' di intervalli, cosi da vedere in tempo reale l'esecuzione:

```python
from IPython.display import clear_output
import numpy as np
        
def stats_callback():
    results = attack.results
    results.set_known_key(key)
    stat_data = results.find_maximums()
    df = pd.DataFrame(stat_data).transpose()
    clear_output(wait=True)
    display(df.head().style.format(format_stat).apply(color_corr_key,axis=1))
    
results = attack.run(stats_callback, 10)
```

> [!figure] ![[20251127-1453-16.3714373-ezgif.com-video-to-gif-converter.gif]]
> GIF del processo di esecuzione

> [!figure] ![[Pasted image 20251127161529.png]]
> 
> Risultato finale

Possiamo anche chiamare con un callback dedicato per Jupyter:

```python
import chipwhisperer as cw
cb = cwa.get_jupyter_callback(attack)
# Intervallo di 10 tracce alla volta
results = attack.run(cb, 10)
```

> [!figure] ![[20251127-1518-08.1879284-ezgif.com-video-to-gif-converter.gif]]
> GIF del processo
> 

> [!figure] ![[Pasted image 20251127162102.png]]
> Risultato finale

<br>

### 2.1) OUTPUT vs TIME
Ora plottiamo il grafico nella modalità "Output VS Time", ovvero le correlazioni dei nostri `guess`, per trovare dove i dati che stiamo provando a trovare con l'attacco effettivamente sono.

Il metodo che useremo è `get_plot_data(bnum)` che ritorna una lista `[xrange, correct_key, incorrect_key_data, incorrect_key_data]` per la posizione `bnum` passata.

Ritorna due set `incorrect_key_data` perchè uno è per le `key_guess` sotto la guess corretta, l'altro per quelle sopra.

Inoltre, il colore è diverso solo per la subkey corretta, il resto è nero.

Avendo tanti punti, decimiamo l'output finale:

```python
def byte_to_color(idx):
    return hv.Palette.colormaps['Category20'](idx/16.0)

import holoviews as hv
from holoviews.operation.datashader import datashade, shade, dynspread, rasterize
from holoviews.operation import decimate
import pandas as pd, numpy as np

a = []
b = []
hv.extension('bokeh')

# --- Caricamento dati ---
for i in range(0, 16):
    data = plot_data.output_vs_time(i)
    a.append(np.array(data[1]))
    b.append(np.array(data[2]))
    b.append(np.array(data[3]))
    
pda = pd.DataFrame(a).transpose().rename(str, axis='columns')
pdb = pd.DataFrame(b).transpose().rename(str, axis='columns')

# CAMBIAMENTO: ogni .Curve deve avere .values() quando gestisce un array
curve = hv.Curve(pdb['0'].values, "Sample").options(color='black')
						# ^

for i in range(1, 16):
    curve *= hv.Curve(pdb[str(i)].values).options(color='black')
							    # ^
for i in range(0, 16):
    curve *= hv.Curve(pda[str(i)].values).options(color=byte_to_color(i))
							    # ^

final_plot = decimate(curve.collate())

# responsive=true per aumentare la larghezza del canvas
final_plot.opts(
    hv.opts.Overlay(responsive=True, min_height=600),
    hv.opts.Curve(responsive=True, min_height=600)
)
```

> [!figure] ![[bokeh_plot5.png]]

Gli spike sono dovuti al `SBOX` lookup, è quello che stiamo cercando.
Generalmente usiamo i valori assoluti nei nostri processi, quindi qui troviamo valori negativi.

Vedendo meglio, ci sono `16` spikes in un determinato lasso temporale, quindi volendo possiamo anche diminuire le catture e ottenere lo stesso risultato.

<br>

### 2.2) PGE vs TRACES
Plottiamo ora la **Partial Guessing Entropy (PGE)** a confronto con il numero di tracce.

> [!latex]
> $$\text{PGE = di quanti spot è lontana la subkey attuale dal top spot}$$
> $$\text{nella nostra tabella dei guess}$$

Se ci sono 7 subkey guesses che hanno una correlazione più alta della subkey attuale, quest'ultima avrà $PGE = 7$.

Il plot ci serve a vedere quante tracce erano effettivamente utili per rompere l'algoritmo AES.
La risoluzione del plot è dovuta dal reporting interval (nel callback bisogna chiamare `attack_results.find_maximum()`).
Nel nostro caso abbiamo un report `interval di 10`, avremo una risoluzione di 10 tracce.

Simile a quello di prima, usa `bnum` e ritorna una lista `[xrange, PGE]`:

```python
ret = plot_data.pge_vs_trace(0)
curve = hv.Curve((ret[0],ret[1]), "Traces Used in Calculation", "Partial Guessing Entropy of Byte")
for bnum in range(1, 16):
    ret = plot_data.pge_vs_trace(bnum)
    curve *= hv.Curve((ret[0],ret[1])).opts(color=byte_to_color(bnum))
curve.opts(width=900, height=600)
```

> [!figure] ![[bokeh_plot6.png]]

Possiamo notare dal plot che abbiamo rotto l'AES senza usare tutte le tracce.
Ovviamente questo è il caso nostro specifico, ma potrebbe non accadere sempre così.

<br>

### 2.3) CORRELATION vs TRACES
Anche qui la risoluzione del plot è dovuta all'intervallo (10, per ora).

Ritorna una lista `[xrange, [data_for_kguess]]`, quindi dovremo plottare ogni `guess` per ogni `subkey`.

```python
a = []
b = []
for bnum in range(0, 16):
    data = plot_data.corr_vs_trace(bnum)
    best = [0] * len(data[1][0])
    for i in range(256):
        if i == key[bnum]:
            a.append(np.array(data[1][i]))
        else:
            if max(best) < max(data[1][i]): best = data[1][i]
    b.append(np.array(best))

pda = pd.DataFrame(a).transpose().rename(str, axis='columns')
pdb = pd.DataFrame(b).transpose().rename(str, axis='columns')
curve = hv.Curve(pdb['0'].tolist(), "Iteration Number", "Max Correlation").options(color='black')
for i in range(1,len(pdb.columns)):
    curve *= hv.Curve(pdb[str(i)]).options(color='black')
    
for i in range(len(pda.columns)):
    curve *= hv.Curve(pda[str(i)]).options(color=byte_to_color(i))
            
curve.opts(width=900, height=600)
```

> [!figure] ![[bokeh_plot7.png]]
> Quante **guess** per ogni **key**

Tutte le correlazioni sono alte all'inizio, poi tutte tranne la guess corretta scendono rapidamente di valore. Dunque non sempre la correlazione più alta è la guess corretta.