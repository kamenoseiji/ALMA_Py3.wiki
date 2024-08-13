# Feature
Parse the ACS log and filter CalibratorCatalog entries.

# Code
[checkOSS.py](https://github.com/kamenoseiji/ALMA_Py3/blob/main/checkOSS.py)

# Usage
1. Copy acslog from ape1-gns.osf.alma.cl:/alma/acslogs/logs/APE1/SYSTEM/[YYYY-MM-DD]/log-APE1-[ONLINE SYSTEM VERSION]-YYYY-MM-DD-hh-mm-ss_YYYY-MM-DD-hh-mm-ss.xml.gz
2. Extract using gzip -d *.gz
3. Run this script
```
checkOSS.py -a [Array name] -t [ACS log file name]
e.g. checkOSS.py -a Array8-ACA -t log-APE1-ONLINE-CYCLE10-B-34-2024-04-17-05-00-00_2024-08-10T09:33:48.004_2024-08-10T09:38:08.647.xml
```

# Outputs
Entries filtered by the array name and the keyword 'CalibratorCatalog', [for example](https://github.com/kamenoseiji/ALMA_Py3/blob/main/Examples/checkOSS.result).