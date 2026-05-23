```python
SCOPETYPE = 'OPENADC'
PLATFORM = 'CW308_STM32F0'
CRYPTO_TARGET='TINYAES128C'
SS_VER = 'SS_VER_1_1'
```

```batch
%run "../../Setup_Scripts/Setup_Generic.ipynb"
```

```bash
%%bash -s "$PLATFORM" "$CRYPTO_TARGET" "$SS_VER"
cd ../../../firmware/mcu/simpleserial-aes
make PLATFORM=$1 CRYPTO_TARGET=$2 SS_VER=$3 -j
```

```python
cw.program_target(scope, prog, "../../../firmware/mcu/simpleserial-aes/simpleserial-aes-{}.hex".format(PLATFORM))
```

### Oppure

```python
SCOPETYPE = 'OPENADC'
PLATFORM = 'CW308_STM32F0'
CRYPTO_TARGET='TINYAES128C'
SS_VER = 'SS_VER_1_1'
VERSION = 'HARDWARE'

if VERSION == 'HARDWARE':
    %run "Lab *_* - ***** (HARDWARE).ipynb"
elif VERSION == 'SIMULATED':
    %run "Lab *_* - ***** (SIMULATED).ipynb"
```