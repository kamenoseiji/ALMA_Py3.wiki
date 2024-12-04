# Feature
Plot time-averaged power spectra and time variance.

# Usage
```
casa -c ~/ALMA_Py3/checkAspec.py [options]

ptions:
  -h, --help   show this help message and exit
  -u prefix    EB UID   e.g. uid___A002_X10dadb6_X18e6
  -a antName   Antennas to plot e.g. PM01,PM03
  -s spwList   SPW List e.g. 0,1,2,3
  -c scanList  Scan List  e.g. 3,6,8
```

# Outputs
* The script generates a PDF that contains time-averaged power spectra and spectral variance for specified antennas, SPWs, and scans.
![Power spectra](PDF/AC_uid___A002_X11dd2e2_X7579-Scan3-1.png)
