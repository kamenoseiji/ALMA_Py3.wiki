# Feature
Plot closure amplitudes.

# Usage
Prepare a running script (e.g. [checkCLA.py](https://github.com/kamenoseiji/ALMA_Py3/blob/main/Examples/checkCLA.py))
```
SCR_DIR = '/users/skameno/ALMA_Py3/'
wd = './'
prefix = 'uid___A002_Xf49cca_X23897'
scanList = [6]
spw = 21
exec(open(SCR_DIR + 'checkCLamp.py').read())
```
then, run casa -c checkCLA.py

# Outputs
* Closure amplitude plots in PDF and PNG.

![Closure amplitude plots](https://github.com/kamenoseiji/ALMA_Py3/blob/main/Figures/CA_uid___A002_Xf49cca_X23897_SPW21-1.png)
