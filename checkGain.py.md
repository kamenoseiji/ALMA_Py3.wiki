# Feature
Generate antenna-based gain solutions of bandpass and phase-cal scans.

# Usage
```
Usage: checkGain.py [options]

Options:
  -h, --help    show this help message and exit
  -u prefix     EB UID   e.g. uid___A002_X10dadb6_X18e6
  -a antFlag    Antennas to flag e.g. DA41,DV08
  -b BPprefix   Bandpass uid and scan to apply e.g. uid___A002_X10dadb6_X18e63
  -c scanList   Scan ID  e.g. 3,5,7
  -s spw        SPW e.g. 26
  -p plotAnt    Antennas to plot
  -t timeBunch  Time average
  -T threshold  SNR threshold to flag
  -P            Plot PDF
  -R refant     Reference antenna e.g. DA42
```

# Outputs
* Gain plots (amplitude and phase) in [PDF](PDF/GA_uid___A002_X1214b55_X18b9-SPW16.pdf)
![Amplitude](PDF/GA_uid___A002_X1214b55_X18b9-SPW16-1.png) ![Phase](PDF/GA_uid___A002_X1214b55_X18b9-SPW16-2.png)

