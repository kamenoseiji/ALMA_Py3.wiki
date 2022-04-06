# Initial Setup
* All of scripts run on CASA. The scripts must be located in a directory accessible from CASA.
* Some of scripts require Analysis Utilities. See [the support page](https://casaguides.nrao.edu/index.php/Analysis_Utilities) to import analysisUtils.
* Polarization reduction of scripts require [R statistical language](https://www.r-project.org) version 3.5.4 or later. Install before running.
* To install ALMA_Py3 scripts, type "git clone https://github.com/kamenoseiji/ALMA_Py3.git" at the directory where you want to put them. Hereafter, let us call the directory */ALMA_Py3/ "SCR_DIR".
* Every time you run the scripts, it is recommended to update by the command "git pull" at the SCR_DIR.

# Usage
* Prepare a running script for each command (e.g. "checkBPexec.py" to run checkBP.py). Contents inside the running scripts will be described in each command instruction.
* Start CASA
* Execute the running script on CASA (e.g. "execfile('checkBPexec.py')").
* Or, you can directly run the script with a '-c' option (e.g. "casa -c checkBPexec.py").

# Command list
* [checkBP](https://github.com/kamenoseiji/ALMA_Py3/wiki/checkBP.py) : generate antenna-based bandpass
* [checkXspec](https://github.com/kamenoseiji/ALMA_Py3/wiki/checkXspec) : generate baseline-based cross power spectra
* [checkGain](https://github.com/kamenoseiji/ALMA_Py3/wiki/checkGain.py) : generate antenna-based gain solutions
* [checkTsys]
* [Polarization QA](https://github.com/kamenoseiji/ALMA_Py3/wiki/QA0-and-QA0-plus--for-Polarization-Projects) : PolQA0.py and PolQA0+.py for QA0 and QA0+, respectively.