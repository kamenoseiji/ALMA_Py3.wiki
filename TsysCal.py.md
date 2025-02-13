# Feature
Plot Tsys and Trx spectra for each antenna and scan.

# Usage
```
casa -c ~/ALMA_Py3/TsysCal.py -u [ExecBlock UID]

Options: 
    -h, --help    show this help
    -u            ExecBlock UID (e.g. uid___A002)X10dadb6_X18e6)
    -T            Plot time variation of the zenith optical depth
    -t            Plot Tsys and Trx sepctra
    -o            On-source Tsys correction
```

# Outputs
* Trx log
* Trx and Tsys spectra
![Trx and Tsys spectra](https://raw.githubusercontent.com/kamenoseiji/ALMA_Py3/main/Figures/BS_uid___A002_Xf49cca_X23897_SPW21-1.png)