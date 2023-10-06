# Feature
Plot power measurements of SPW list (SQLD and channel-averaged SPWs) for specified scan, a specified antenna.

# Usage
```
casa -c ~/ALMA_Py3/BB_spw.py -u [ExecBlock UID] -a [antenna name] -s [spwList] -c [scan]

Options: 
    -h, --help    show this help
    -u            ExecBlock UID
    -a            antenna name
    -s            spw ID
    -c            scan ID

e.g. casa -c ~/ALMA_Py3/BB_spw.py -u uid___A002_X10dadb6_X18e6 -a DA51 -s 0,1,2,3 -c 2
```

# Outputs
![](https://github.com/kamenoseiji/ALMA_Py3/wiki/PDF/SQLD_uid___A002_X10dadb6_X18e6_DA51_Scan2.png)
- PDF file (e.g. [SQLD_uid___A002_X10dadb6_X18e6_DA51_Scan2.pdf](https://github.com/kamenoseiji/ALMA_Py3/wiki/PDF/SQLD_uid___A002_X10dadb6_X18e6_DA51_Scan2.pdf) )
