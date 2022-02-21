# Instruction about QA0 and QA0+ for Polarization Projects

ALMA polarization session consists of series of continuous ExecBlocks without destroying the array. This requirement for polarization calibration (D-term measurements and XY-phase correction) is to have sufficient <XY*> cross correlations. So far, QA0 for polarization projects addresses coverage of parallactic angle (PA) to be greater than 60º. This criterion is not a sharp indicator of polarization calibration quality: sometimes narrower PA range meets polarization calibration while wider range can fail. To improve QA0 for polarization projects, I prepared scripts for QA0 and QA0+ that addresses determinant of D-term and XY phase using U cos 2ψ - Q sin 2ψ as a better indicator. See also the [document](https://www.alma.cl/~skameno/Documents/PolarizationQA0.pdf) for detail.

This Wiki page describes manual procedures of QA0 and QA0+ for polarization projects. The procedures should be implemented in AQUA when approved.

## Description
* Polarization Session : a series of continuous ExecBlocks of a polarization Scheduling Blocks without destroying array
* QA0 : quality assurance just after executions of a polarization session. This process checks the range of U cos 2ψ - Q sin 2ψ using metadata of ASDMs without downloading ASDMBinary files. It takes a few minutes for whole polarization QA0.
* QA0+ : quality assurance of a polarization session using real visibilities in ASDMBinary files. The processes covers not only the range of U cos 2ψ - Q sin 2ψ but also XY phase in bandpass, Stokes measurements of the polarization calibrator, measurements of D-term spectra, and time stability of the XY phase. Thus, QA0+ is more realistic than QA0 but it takes longer time to process (typically a few hours).

## QA0
* You have a series of ExecBlock UIDs of the session.
* Prepare a script 

## QA0+

