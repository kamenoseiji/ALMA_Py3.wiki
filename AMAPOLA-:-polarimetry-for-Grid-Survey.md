# Abstract
Analytic Matrix for ALMA POLArimetry (AMAPOLA) is a set of polarization calibration scripts to characterize polarization performance of ALMA. The scripts are used for [monitoring Stokes parameters of Grid Survey sources](https://www.alma.cl/~skameno/AMAPOLA/). This document describes how it works and practical performance.

# 1. Introduction
AMAPOLA regularly qualifies polarization calibration quality of every PI science in full-polarization mode, as described in [QA0 and QA0 plus for Polarization Projects](https://github.com/kamenoseiji/ALMA_Py3/wiki/QA0-and-QA0-plus--for-Polarization-Projects). Every full-polarization session involves polarization calibration scans observing a highly polarized (p > 3%) calibrator for a wide parallactic-angle (PA) coverage > 60º. QA0+ results are published in [Polarization QA0+](https://www.alma.cl/~skameno/POL/) website.
On the other hand, polarization calibration for Grid Survey executions, including per-source-observation (PSO) Grid, cone search, and baseline monitor, do not cover sufficient PA ranges for each source. Each ExecBlock consists of short (30 s - 120 s) scans for each sources. Therefore, polarimetry for Grid Survey executions requires a different approach from that for PI-science polarization projects.

# 2. Methods
## 2.1 Gain calibration
Interferometric gain calibration process involves characterization of bandpass, amplitude, and phase in antenna-base and application them to acquired visibilities. See also [GainCalibration.pdf](https://github.com/user-attachments/files/16168517/GainCalibration.pdf) for detail. The relation between 

```math
\hat{\cal V}_k(\nu, t) = \boldsymbol{G}_j(\nu, t) \boldsymbol{G}^*_i(\nu, t) S_k(\nu, u, v),
```
where $\hat{\cal V}_k$ is the acquired visibility at the frequency, $\nu$ and time $t$. $\boldsymbol{G}$ is the antenna-based complex gain, and $S_k$ is the true visibility at the spatial frequency of $(u, v)$. By determining $\boldsymbol{G}$, we can derive calibrated visibilities from $\hat{\cal V}_k$.
Practical gain calibration assumes that $\boldsymbol{G}(\nu, t)$ can be separated into the bandpass $\boldsymbol{B}(\nu)$ and gain \boldsymbol{g}(t) as $\boldsymbol{G}(\nu, t) = \boldsymbol{B}(\nu) \boldsymbol{g}(t)$.

### 2.1.1 Bandpass Calibration
$\boldsymbol{B}(\nu)$ can be obtained by observing a bandpass calibrator, which is an unresolved continuum source with a strong flux density. For later polarization calibration, a bandpass calibrator is required to deliver a sufficiently high signal-to-noise ratio (SNR) in cross-polarization visibilities. Therefore, highly polarized sources are desired.
Since a Grid Survey execution consists of short scans toward multiple sources, AMAPOLA averages bandpass solutions obtained in multiple scans to enhance SNR.

### 2.1.2 Gain phase Calibration
AMAPOLA applies self-calibration with a point-source model to obtain antenna-based gain solutions. Bandpass table will be applied before self-calibration to align visibility phases in all spectral windows (SPWs) and two polarizations.

### 2.1.3 Gain amplitude Calibration

## 2.2 Polarization Calibration Process
See also [the poster in the ALMA 10-years conference](https://zenodo.org/records/10245760), and the slides 
[PolCalibration.pdf](https://github.com/user-attachments/files/16175719/PolCalibration.pdf) for more detail.
After bandpass calibration, phase calibration, and flux calibration using parallel-hand visibilities, a polarization calibration process consists of 
1. XY phase calibration
2. D-term calibration

### 2.2.1 XY phase calibration
XY phase indicates the phase offset between X-polarization array and Y-polarization array. This can be measured by observing a linearly polarized but circularly unpolarized source and acquiring XY and YX visibilities. However, it involves 180º ambiguity in the 

### 2.2.2 D-term calibration

# 3 Reduction procedure overview
See also [AMAPOLAprocedure20190403.pdf](https://github.com/user-attachments/files/15956331/AMAPOLAprocedure20190403.pdf)

## 3.1 Step-by-step processes

## 3.2 Difference from QA0+ for PI-science polarization projects

# 3. Performance


