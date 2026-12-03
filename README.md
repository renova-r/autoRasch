# autoRasch

Semi-Automated Rasch Analysis.

Compatibility updates by Renova.

## Changes in 0.2.2.9002

- Uses the C++ standard selected by R and keeps the existing OpenMP and BLAS configuration. Removes the stale optional DESCRIPTION date.

## Changes in 0.2.2.9001

- Updates R help formatting and links in `man/autoRaschOptions.Rd`, `man/fit.Rd`, `man/pcm.Rd`, `man/pcm_dif.Rd`, `man/reliability.Rd`.

## Installation

```r
install.packages("autoRasch", repos = c(
  Renova = "https://renova-r.r-universe.dev",
  CRAN = "https://cloud.r-project.org"
))
```

Version `0.2.2.9001` is based on [CRAN 0.2.2](https://cran.r-project.org/package=autoRasch).

## Credit

Feri Wijayanto [aut, cre], Ioan Gabriel Bucur [aut], Perry Groot [aut], Tom Heskes [aut], Karlien Mul [ctb], Baziel G.M. van Engelen [ctb]

Original license `GPL-2`. The source DESCRIPTION retains the author's metadata.
