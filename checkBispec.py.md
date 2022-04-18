# Feature
Plot baseline-based visibility amplitudes and closure phases.

# Usage
Prepare a running script (e.g. [checkCLP.py](https://github.com/kamenoseiji/ALMA_Py3/blob/main/Examples/checkCLP.py)) 
```
SCR_DIR = '/users/skameno/ALMA_Py3/'
wd = './'
spw = 7
antFlag = ['CM04','CM05','CM06','CM07']
scanList = [3]
refant = 'CM01'
prefix = 'uid___A002_Xb0ebd1_Xb03f'
exec(open(SCR_DIR + 'checkBispec.py').read())
```

then, run casa -c checkCLP.py.

# Outputs
* Visibility amplitudes and closure phases in PDF and PNG. Closure-phase panels are colored in light yellow.
![Closure phase and visibility amplitude plots](https://raw.githubusercontent.com/kamenoseiji/ALMA_Py3/main/Figures/BS_uid___A002_Xf49cca_X23897_SPW21-1.png)