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

# Outputs
* PDF (e.g. [GA_BB1-SPW0.GA.npy.pdf](https://github.com/kamenoseiji/ALMA_SV/wiki/Xc20718_X3af7/PDF/GA_BB1-SPW0.GA.npy.pdf) )
* npy (Gain table)
