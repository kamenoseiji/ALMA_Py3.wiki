# Instruction about QA0 and QA0+ for Polarization Projects

ALMA polarization session consists of series of continuous ExecBlocks without destroying the array. This requirement for polarization calibration (D-term measurements and XY-phase correction) is to have sufficient <XY*> cross correlations. So far, QA0 for polarization projects addresses coverage of parallactic angle (PA) to be greater than 60º. This criterion is not a sharp indicator of polarization calibration quality: sometimes narrower PA range meets polarization calibration while wider range can fail. To improve QA0 for polarization projects, I prepared scripts for QA0 and QA0+ that addresses determinant of D-term and XY phase using U cos 2ψ - Q sin 2ψ as a better indicator. See also the [document](https://www.alma.cl/~skameno/Documents/PolarizationQA0.pdf) for detail.

This Wiki page describes manual procedures of QA0 and QA0+ for polarization projects. The procedures should be implemented in AQUA when approved.

## Description
* Polarization Session : a series of continuous ExecBlocks of a polarization Scheduling Blocks without destroying array
* QA0 : quality assurance just after executions of a polarization session. This process checks the range of U cos 2ψ - Q sin 2ψ using metadata of ASDMs without downloading ASDMBinary files. It takes a few minutes for whole polarization QA0.
* QA0+ : quality assurance of a polarization session using real visibilities in ASDMBinary files. The processes covers not only the range of U cos 2ψ - Q sin 2ψ but also XY phase in bandpass, Stokes measurements of the polarization calibrator, measurements of D-term spectra, and time stability of the XY phase. Thus, QA0+ is more realistic than QA0 but it takes longer time to process (typically a few hours).

## QA0
* You have a series of ExecBlock UIDs of the session.
* Prepare a text file that lists session name and ExecBlock UIDs (e.g. [SessionList](https://raw.githubusercontent.com/kamenoseiji/ALMA_Py3/main/Examples/SessionList) ).
* Copy the script [PolQA0.py](https://raw.githubusercontent.com/kamenoseiji/ALMA_Py3/main/Examples/PolQA0.py) onto the working directory where you can export ASDMs.
* Execute `casa -c PolQA0.py`

Then the script logs the messages such as [PolQA0.result](https://raw.githubusercontent.com/kamenoseiji/ALMA_Py3/main/Examples/PolQA0.result).
```
ALMA_RB_06 : BandPA = 0.79
Scan   3 : J1751+0939 2022/03/09/08:46:17 - 2022/03/09/08:51:20
Scan   9 : J1751+0939 2022/03/09/09:00:23 - 2022/03/09/09:05:26
Scan  24 : J1751+0939 2022/03/09/09:43:20 - 2022/03/09/09:48:23
Scan  36 : J1751+0939 2022/03/09/10:07:45 - 2022/03/09/10:12:47
Scan  11 : J1751+0939 2022/03/09/10:26:37 - 2022/03/09/10:31:39
Scan  27 : J1751+0939 2022/03/09/11:09:50 - 2022/03/09/11:14:52
Scan  39 : J1751+0939 2022/03/09/11:33:46 - 2022/03/09/11:38:49
Scan  11 : J1751+0939 2022/03/09/11:54:54 - 2022/03/09/11:59:56
/usr/bin/Rscript /users/skameno/ALMA_Py3/polQuery.R -D2022/03/09/10:17:11 -F233.000000
Source     |  I[Jy]  Q[Jy]  U[Jy] p[%] EVPA[d]|   min   max    det  QA
-----------+----------------------------------+-------------------------
J1751+0939 |  1.132 -0.024 -0.062  5.9  -55.7 | -0.02  0.07   89.1  Pass
----------------------------------------------+-------------------------
Combined solution                             | -0.02  0.07   89.1  Pass
```
See the columns 'min', 'max', 'det' and 'QA'. The QA will be suggested PASS when |max - min| > 0.05 Jy and determinant > 20. If only single condition is met, it suggests running QA0+. Otherwise, QA0 fail.

The script also generates a PNG file to plot the XY correlation as a function of PA. Check that
* The model (line) fits the visibility points consistently.
* XY cross correlations are detected significantly detected, i.e., the peak amplitude is sufficiently higher than the scatter.
* XY cross correlations cover enough width in amplitude range. Ideally, both null point and max or min should be covered.
![XY - PA plot](https://github.com/kamenoseiji/ALMA_Py3/blob/main/Figures/Xf60928.Band6.QUXY.png)

## QA0+
* All ExecBlocks in the session have been properly stored in the archive. The script attempts download ASDMbinaries of the ExecBlocks.
* Use the same text file that lists session name and ExecBlock UIDs (e.g. [SessionList](https://raw.githubusercontent.com/kamenoseiji/ALMA_Py3/main/Examples/SessionList) ).
* Copy the script [PolQA0+.py](https://raw.githubusercontent.com/kamenoseiji/ALMA_Py3/main/Examples/PolQA0+.py) onto the working directory where you can export ASDMs.
* Edit PolQA0+.py if necessary
* * INTList to list scan intents to process
* * chBunch for binning spectral channels (especially for high spectral resolution observations)
* * SNR_THRESH for flagging out
* * antFlag to list the antenna name to flag out.
* If ASDM metadata exists in the working directory, delete them.
* Execute `casa -c PolQA0+.py`

The script exports scans with the specified intent in INTList, covert to measurement sets, split to save FULL_RES spectral windows, and concatenate into a single MS. Then, it proceeds bandpass calibration, phase calibration, polarimetry of the calibrator, XY-phase determination, and D-term correction.
The results of QA0+ is stored in the session name directory under the working directory. And it also upload the results onto [http://www.alma.cl/~skameno/POL/](http://www.alma.cl/~skameno/POL/).
Then, check the plots in Session/PDF/ directory:
* Gain plot (e.g. [GA_2023.1.01268.S_X10eb7e9_Xb120-SPW1.pdf](https://www.alma.cl/~skameno/POL/2023.1.01268.S_X10eb7e9_Xb120/PDF/GA_2023.1.01268.S_X10eb7e9_Xb120-SPW1.pdf)) : antenna-based gain solutions toward the polarization calibrator. Check that all antennas show sufficiently high SNR in amplitude and good phase stability. If you find affected antennas (e.g. gain too low, phase too unstable), please flag them out and retry.
<img src="https://github.com/kamenoseiji/ALMA_Py3/blob/main/Figures/GA_Xf60928_4a9f-SPW0-1.png" alt="Gain Amplitude" width="360"><img src="https://github.com/kamenoseiji/ALMA_Py3/blob/main/Figures/GA_Xf60928_4a9f-SPW0-2.png" alt="Gain Phase" width="360">

* Cross correlation - PA plot (e.g. [2023.1.01268.S_X10eb7e9_Xb120-SPW1-CM02-QUXY.pdf](https://www.alma.cl/~skameno/POL/2023.1.01268.S_X10eb7e9_Xb120/PDF/2023.1.01268.S_X10eb7e9_Xb120-SPW1-CM02-QUXY.pdf)) : similar to the plot in QA0 but this plot uses the real observed data.
<img src="https://github.com/kamenoseiji/ALMA_Py3/blob/main/Figures/Xf60928_4a9f-SPW0-DA57-QUXY-1.png" alt="XY-PA" width="480">

* XY plot (e.g. [XY_2023.1.01268.S_X10eb7e9_Xb120-REFCM02-SPW1.pdf](https://www.alma.cl/~skameno/POL/2023.1.01268.S_X10eb7e9_Xb120/PDF/XY_2023.1.01268.S_X10eb7e9_Xb120-REFCM02-SPW1.pdf)) : XY* cross correlation as a function of U cos 2ψ - Q sin 2ψ. Check the determinant of the intercept.
<img src="https://github.com/kamenoseiji/ALMA_Py3/blob/main/Figures/XY_Xf60928_4a9f-REFDA57-SPW0-1.png" alt="XY-U cos 2ψ - Q sin 2ψ" width="480">

* D-term spectra (e.g. [D_2023.1.01268.S_X10eb7e9_Xb120-REFCM02-Dspec.pdf](https://www.alma.cl/~skameno/POL/2023.1.01268.S_X10eb7e9_Xb120/PDF/D_2023.1.01268.S_X10eb7e9_Xb120-REFCM02-Dspec.pdf)) : check the D-term spectra are well determined. Real and imaginary parts of the D-term spectra should be settled in ±0.1.
<img src="https://github.com/kamenoseiji/ALMA_Py3/blob/main/Figures/D_Xf60928_4a9f-REFDA57-Dspec-01.png" alt="Dterm spectra" width="480">

* XY phase (e.g. [XYP_2023.1.01268.S_X10eb7e9_Xb120-SPW1-CM02.XYC.npy.pdf](https://www.alma.cl/~skameno/POL/2023.1.01268.S_X10eb7e9_Xb120/PDF/XYP_2023.1.01268.S_X10eb7e9_Xb120-SPW1-CM02.XYC.npy.pdf)) : the XY phase should be determined and the residuals should be around 0. Presence of some scans with high phase scatter does not matter.
<img src="https://github.com/kamenoseiji/ALMA_Py3/blob/main/Figures/XYP_Xf60928_4a9f-SPW0-DA57.XYC-1.png" alt="XY phase" width="480">

* Stokes parameters of the calibrator (e.g. [SP_2023.1.01268.S_X10eb7e9_Xb120-REFCM02-J0522-3627-SPW1.pdf](https://www.alma.cl/~skameno/POL/2023.1.01268.S_X10eb7e9_Xb120/PDF/SP_2023.1.01268.S_X10eb7e9_Xb120-REFCM02-J0522-3627-SPW1.pdf)) : Stokes spectra of the polarization calibrator should be determined.
<img src="https://github.com/kamenoseiji/ALMA_Py3/blob/main/Figures/SP_Xf60928_4a9f-REFDA57-J1751+0939-SPW0-1.png" alt="Stokes spectra" width="480">

The Stokes parameters are also recorded in a text file (e.g. [Stokes.2023.1.01268.S_X10eb7e9_Xb120-SPW1.txt](https://www.alma.cl/~skameno/POL/2023.1.01268.S_X10eb7e9_Xb120/LOG/Stokes.2023.1.01268.S_X10eb7e9_Xb120-SPW1.txt)) or a dictionary file (e.g. [Stokes.2023.1.01268.S_X10eb7e9_Xb120-SPW1.dic](https://www.alma.cl/~skameno/POL/2023.1.01268.S_X10eb7e9_Xb120/LOG/Stokes.2023.1.01268.S_X10eb7e9_Xb120-SPW1.dic)).
