# Feature
Produce antenna-based complex bandpass table.

# Usage
Prepare a running script (e.g. checkBPexec.py).

    SCR_DIR = '/users/skameno/ALMA_Py3/'  # Path to the directory where you deployed git clone
    wd = './'
    BPPLOT   = True            # to generate a PDF file
    antFlag  = ['DA42']        # specify bad antenna name to flag out
    polName = ['XX', 'YY']     # for full-polarization EB, describe ['XX', 'XY', 'YX', 'YY']
    spwList  = [5, 7, 9, 11]   # List SPWs 
    BPscan = 3                 # Scan number
    prefix = 'uid___A002_Xdf15dc_X307'
    exec(open(SCR_DIR + 'checkBP.py').read())

then, run with a command:

    casa -c checkBPexec.py

# Outputs
- PDF file (e.g. [BP_BB1_REFDA61_Scan49.pdf](https://github.com/kamenoseiji/ALMA_SV/wiki/Xc20718_X3af7/PDF/BP_BB1_REFDA61_Scan49.pdf) )
- npy (bandpass table)