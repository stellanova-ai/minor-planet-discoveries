# AD-0048 · A short arc from Haleakala and Mt. Lemmon

**Arius Desai** proposes a linkage of 13 existing observations on 4 UTC dates. The original observing teams at Pan-STARRS 2 at Haleakala (F52) and the University of Arizona Mt. Lemmon Survey (G96) supplied the measurements. This project identifier carries no official designation or discovery credit.

## Observations

The [original 80-column reports](original.obs) come from the [Minor Planet Center Isolated Tracklet File](https://minorplanetcenter.net/iau/ITF/itf.txt.gz). The [astrometry table](astrometry.csv) indexes the chronological extract from line 1. It preserves the station, UTC timestamp, band and magnitude from each report and converts the equatorial coordinates into degrees. The exposure column is blank because the reports do not supply independent exposure identifiers.

The [date table](nights.csv) keeps each station, date and case-sensitive label together. A repeated label on another date has its own row. Each complete UTC date is withheld as one group. This evidence contains no new measurement or independent pixel confirmation.

## Orbit and prediction tests

The [Layup](https://github.com/Smithsonian/layup) fit uses ASSIST, light travel time and the recorded observing station for every position. It assumes 0.20 arcseconds per coordinate. The [fit](fit.json) and [orbital elements](orbital-elements.csv) give the heliocentric solution in the J2000 ecliptic at the listed Julian date in TDB. Distances are in au and angles in degrees. RMS and peak residuals are radial angular errors in arcseconds.

The [single-date](omissions.csv) and [paired-date](paired-omissions.csv) tests refit from the retained observations before predicting the excluded positions. Paired omissions were not run on this four-date sample. The paired file has a header only and its counts are zero. An internal pass (1) requires a converged bound orbit, training RMS at most 0.35″, training peak at most 0.90″ and prediction peak at most 2″. Failed tests are marked 0. A solution that did not converge has blank residuals. These overlapping diagnostics do not give a probability of identification.

The largest measured prediction error came from withholding Dec 19. Its peak was 0.440″. Paired omissions were not run on this four-date sample.

The measurements span 11.83 days. This short arc leaves the long-term trajectory uncertain. Additional dates would test the linkage beyond the reported interval.

The [Minor Planet Center](https://docs.minorplanetcenter.net/mpc-ops-docs/identifications/) makes the final determination.
