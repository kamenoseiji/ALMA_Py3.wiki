# Feature
Polarization Calibrator QuerySelecting calibrators for best polarization accuracy

# Code
https://github.com/kamenoseiji/ALMA_Py3/blob/main/polCalQuery.R

# Usage
Rscript polCalQuery.R -s[startTime] -r[RA] -d[duration] -b[band] -t[thresh] -#[frequency] -L[load]

    -s[startTime] : Execution start time in ISO8601 (e.g., -s2021-03-15T23:32:00), default=now.
    -r[RA]        : Target source Right Ascension (e.g. -r12.5 for RA=12h30m). Specifying -r overrides -s to straddle the transit.
    -d[duration]  : Execution duration in sec., default=3600s
    -b[band]      : Receiver band, default=3
    -t[thresh]    : Threshold polarized flux density [Jy], default=0.05 Jy
    -#[frequency] : Frequency [GHz]. Unless specified, standard frequency from -b.
    -L[load]      : Force loading database? [TRUE or FALSE], default=FALSE.

## Example
    Rscript polCalQuery.R -r4.2 -d7200 -b3

# Outputs
    CalQU.data : records candidate polarization calibrators ordered by Score, for example:
    
    Source      Score   I      P      EVPA  UC_L   UC_H   UC_0   QC_0
    J0423-0120  0.358  4.602  0.244  -78.9 -0.124  0.234   3.77   5.07
    J0510+1800  0.115  1.110  0.116  -65.3 -0.006  0.109   3.31   5.19
    J0334-4008  0.078  0.713  0.062  -50.1 -0.016  0.062   4.88   3.66
    J0522-3627  0.006  3.315  0.109   83.8  0.043  0.100   3.20   4.58
    J0521+1638  0.004  1.415  0.079  -47.5  0.035  0.079   3.20   5.00
    J0725-0054  0.003  2.401  0.102  -59.4 -0.074 -0.042   5.19   3.20
    J0747-3310  0.001  0.743  0.071   24.6  0.059  0.070   5.19   3.20

##
    Src : source name
    Score: Quality of polarization calibration, evaluated by range of linear-polarization responses (UC_H - UC_L).
    I   : Total flux density [Jy]
    P   : Linearly polarized flux density [Jy]
    EVPA: Electric Vector Position Angle (deg)
    UC_L: Lowest value of U cos 2ψ - Q sin 2ψ during the execution
    UC_H: Highest value of Q cos 2ψ + U sin 2ψ during the execution
    UC_0: LST (hour) when U cos 2ψ - Q sin 2ψ takes the minimum
    QC_0: LST (hour) when Q cos 2ψ + U sin 2ψ takes the minimum


# Algorithm for calibrator selection

1. List candidate calibrators, with properties of name, RADEC, IQUV at given frequency and date.
2. Filter by maxEL < 86º and minEL > 20º
3. Filter by P > threshold
4. Filter by m = P/I > 0.03
5. For each source, calculate mininum and maximum of UCmQS = U cos2ψ − Q sin2ψ within the given duration. Let H and L for the maximum and minimum, respectively.
6. Score each calibrator by UC_H − UC_L. If signs of UC_H and UC_L are the same (i.e. no zero intercept), the score is degraded by 0.1. 
7. Output: the primary and the second calibrator
