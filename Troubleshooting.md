```
ERROR : CUDA ERROR : out of memory !!
```
Solution: Reduce [[NSTREAM | GPU#NSTREAM]]
in [[Input__Parameter | Runtime-Parameters#input__parameter]]
to 16 or even smaller if the issue persists.