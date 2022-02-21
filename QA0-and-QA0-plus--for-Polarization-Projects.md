# Instruction about QA0 and QA0+ for Polarization Projects

ALMA polarization session consists of series of continuous ExecBlocks without destroying the array. This requirement for polarization calibration (D-term measurements and XY-phase correction) is to have sufficient <XY*> cross correlations. So far, QA0 for polarization projects addresses coverage of parallactic angle (PA) to be greater than 60º. This criterion is not a sharp indicator of polarization calibration quality: sometimes narrower PA range meets polarization calibration while wider range can fail. To improve QA0 for polarization projects, I prepared scripts for QA0 and QA0+ that addresses determinant of D-term and XY phase using U cos 2ψ - Q sin 2ψ as a better indicator. See also the [document](https://www.alma.cl/~skameno/Documents/PolarizationQA0.pdf) for detail.

This Wiki page describes manual procedures of QA0 and QA0+ for polarization projects. The procedures should be implemented in AQUA when approved.

## Description
* Polarization Session : a series of continuous ExecBlocks of a polarization Scheduling Blocks without destroying array
* QA0 : quality assurance just after executions of a polarization session. This process checks the range of U cos 2ψ - Q sin 2ψ using metadata of ASDMs without downloading ASDMBinary files. It takes a few minutes for whole polarization QA0.
* QA0+ : quality assurance of a polarization session using real visibilities in ASDMBinary files. The processes covers not only the range of U cos 2ψ - Q sin 2ψ but also XY phase in bandpass, Stokes measurements of the polarization calibrator, measurements of D-term spectra, and time stability of the XY phase. Thus, QA0+ is more realistic than QA0 but it takes longer time to process (typically a few hours).

## QA0
* You have a series of ExecBlock UIDs of the session.
* Prepare a script (e.g. [PolQA0.py](https://raw.githubusercontent.com/kamenoseiji/ALMA_Py3/main/Examples/PolQA0.py) ) and edit prefixList to list of ExecBlock UIDs
* Execute `casa -c PolQA0.py`

Then the script logs the messages such as
```
ALMA_RB_06 : BandPA = 0.79
Scan  14 : J0510+1800 2017/07/09/13:46:36 - 2017/07/09/13:50:43
Scan  42 : J0510+1800 2017/07/09/14:27:37 - 2017/07/09/14:31:45
Scan  49 : J0510+1800 2017/07/09/14:37:40 - 2017/07/09/14:41:54
Scan  18 : J0510+1800 2017/07/09/15:08:45 - 2017/07/09/15:12:52
Scan  44 : J0510+1800 2017/07/09/15:47:12 - 2017/07/09/15:51:27
Scan   2 : J0510+1800 2017/07/09/15:53:47 - 2017/07/09/15:57:55
Scan  28 : J0510+1800 2017/07/09/16:33:50 - 2017/07/09/16:37:57
Scan  41 : J0510+1800 2017/07/09/16:54:17 - 2017/07/09/16:58:31
/usr/bin/Rscript /users/skameno/ALMA_Py3/polQuery.R -D2017/07/09/15:27:59 -F233.000000
Source     |  I[Jy]  Q[Jy]  U[Jy] p[%] EVPA[d]|   min   max    det  QA
-----------+----------------------------------+-------------------------
J0510+1800 |  1.326 -0.071  0.016  5.5   83.6 |  0.02  0.07   18.6  Pending QA0+
----------------------------------------------+-------------------------
Combined solution                             |  0.02  0.07   18.6  Pending QA0+
```
See the columns 'min', 'max', 'det' and 'QA'. The QA will be suggested PASS when |max - min| > 0.05 Jy and determinant > 20. If only single condition is met, it suggests running QA0+. Otherwise, QA0 fail.

The script also generates a PNG file to plot the XY correlation as a function of PA.
![XY - PA plot](https://github.com/kamenoseiji/ALMA_Py3/blob/main/Figures/Xc1e2be.Band6.QUXY.png)

## QA0+

