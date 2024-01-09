# Feature
Predict Stokes parameters of a given source, on the given date, and at the given frequency.

# Code
https://github.com/kamenoseiji/ALMA_Py3/blob/main/polQuery.R

# Usage
Rscript polQuery.R -D[Date] -F[Frequency] [source]

    -D[Date]      : Date (e.g. 2023-12-31)
    -F[Freqyency] : Frequency in GHz
    [source]      : Source name (e.g. J0522-3627)

## Example
    Rscript polQuery.R -D2024-01-10 -F100 J0522-3627

# Outputs
- CalQU.data : records Stokes I, Q, and U in Jy.

    J0522-3627 3.22285663994976 0.0244325092343882 -0.0276315001386786

# Notes

1. Stokes I is estimated by measurements at Band-3, 6, and 7, assuming a simple power-law. 
2. Stokes Q and U are estimated by measurements at Band-3, 6, and 7, assuming a simple power-law in polarized flux and a constant Faraday RM.