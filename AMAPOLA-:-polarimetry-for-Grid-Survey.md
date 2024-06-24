# Abstract
Analytic Matrix for ALMA POLArimetry (AMAPOLA) is a set of polarization calibration scripts to characterize polarization performance of ALMA. The scripts are used for [monitoring Stokes parameters of Grid Survey sources](https://www.alma.cl/~skameno/AMAPOLA/). This document describes how it works and practical performance.

# Introduction
AMAPOLA regularly qualifies polarization calibration quality of every PI science in full-polarization mode, as described in [QA0 and QA0 plus for Polarization Projects](https://github.com/kamenoseiji/ALMA_Py3/wiki/QA0-and-QA0-plus--for-Polarization-Projects). Every full-polarization session involves polarization calibration scans observing a highly polarized (p > 3%) calibrator for a wide parallactic-angle (PA) coverage > 60º. QA0+ results are published in [Polarization QA0+](https://www.alma.cl/~skameno/POL/) website.
On the other hand, polarization calibration for Grid Survey executions, including per-source-observation (PSO) Grid, cone search, and baseline monitor, do not cover sufficient PA ranges for each source. Each ExecBlock consists of short (30 s - 120 s) scans for each sources. Therefore, polarimetry for Grid Survey executions requires a different approach from that for PI-science polarization projects.

# Methods

# Performance