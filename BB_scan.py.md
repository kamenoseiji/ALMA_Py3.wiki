# Feature
Plot power measurements of all scans of specified SQLD or channel-averaged SPW, specified a specified antenna.

# Usage
```
casa -c ~/ALMA_Py3/BB_scan.py -u [ExecBlock UID] -a [antenna name] -s [spw ID] -c [scan List]

Options: 
    -h, --help    show this help
    -u            ExecBlock UID
    -a            antenna name
    -s            spw ID
    -c            scan List

e.g. casa -c ~/ALMA_Py3/BB_scan.py -u uid___A002_X10dadb6_X18e6 -a DA51 -s 0 -c 2,5,21,37,55,71,87,103
```

# Outputs
![](https://github.com/kamenoseiji/ALMA_Py3/wiki/PDF/SQLD_uid___A002_X10dadb6_X18e6_DA51_SPW0.png)
- PDF file (e.g. [SQLD_uid___A002_X10dadb6_X18e6_DA51_Scan2.pdf](https://github.com/kamenoseiji/ALMA_Py3/wiki/PDF/SQLD_uid___A002_X10dadb6_X18e6_DA51_SPW0.pdf) )