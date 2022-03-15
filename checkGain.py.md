# Feature
Generate antenna-based gain solutions of bandpass and phase-cal scans.

# Usage
Prepare a running script (e.g. checkGainExec.py) that describes for example:

    SCR_DIR = '/users/skameno/ALMA_Py3/'
    wd = './'
    antFlag = ['CM04']           # Bad antennas to flag out 
    scanList = [6,8,10,12,14]    # scan numbers
    prefix = 'uid___A002_Xf624a9_X582'
    spw = 16
    exec(open(SCR_DIR + 'checkGain.py').read())

then, run casa -c checkGainExec.py
Note that reference antenna is automatically selected if omitted. You can specify as refant = 'CM02'.

# Outputs
* Gain plots (amplitude and phase) in [PDF](https://github.com/kamenoseiji/ALMA_Py3/blob/main/Figures/GA_uid___A002_Xf624a9_X582-SPW16.pdf).
![Amplitude](https://github.com/kamenoseiji/ALMA_Py3/blob/main/Figures/GA_uid___A002_Xf624a9_X582-SPW16-1.png) ![Phase](https://github.com/kamenoseiji/ALMA_Py3/blob/main/Figures/GA_uid___A002_Xf624a9_X582-SPW16-2.png)
