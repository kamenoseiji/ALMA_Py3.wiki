# Feature
Produce antenna-based complex bandpass table.

# Code
[checkBP.py](https://github.com/kamenoseiji/ALMA_Py3/blob/main/checkBP.py)

# Usage
```
    casa -c checkBP.py [options]
    e.g. casa -c checkBP.py -u uid___A002_X11bcac1_Xb593 -c 3 -s 25,27,29,31,33 -a DV17 -P
    
Options:
  -h, --help   show this help message and exit
  -u prefix    EB UID   e.g. uid___A002_X10dadb6_X18e6
  -a antFlag   Antennas to flag e.g. DA41,DV08
  -b bunchNum  Channel binning
  -c scanID    Scan ID  e.g. 2
  -f           Apply flagging
  -m plotMin   Plot range minimum
  -M plotMax   Plot range minimum
  -s spwList   SPW List e.g. 0,1,2,3
  -P           Plot PDF
  -R refant    reference antenna
```
# Outputs
- PDF file, with -P option (e.g. [BP_uid___A002_X1214b55_X18b9_REFDA45_Scan3.pdf](PDF/BP_uid___A002_X1214b55_X18b9_REFDA45_Scan3.pdf) )
  ![DA41 Bandpass](PDF/BP_uid___A002_X1214b55_X18b9_REFDA45_Scan3-02.png)
