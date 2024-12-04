# Feature
Produce cross power spectra (amplitude and phase as functions of frequency) in all baselines.

# Usage
```
casa -c ~/ALMA_Py3/checkXspec.py [options]

Options:
  -h, --help    show this help message and exit
  -u prefix     EB UID   e.g. uid___A002_X10dadb6_X18e6
  -b chBunch    Channel binning  e.g. 2
  -c scanID     Scan ID  e.g. 2
  -s spwList    SPW List e.g. 0,1,2,3
  -S startTime  Start time e.g. 2020-03-03T14:11:25
  -i integTime  Integration [s] e.g. 60
  -M plotMax    Max amplitude to plot
```

# Outputs
* PNG files of cross power spectra 
![Cross power spectra of all baselines](PDF/PS_uid___A002_X1214b55_X18b9_Scan3_SPW5-1.png)
