# AD-0023 · A proposed January extension of DT1

**Arius Desai proposes adding two existing Subaru tracklets, H504276 and H504287, to [SkyDex’s DT1 linkage](https://skydex.org/sky-hunt-itf-links-2026-12).** SkyDex linked the first 60 reports on nine nights in 2019. The [published catalog](https://github.com/WoshuaJolk/skydex/blob/main/findings/code/sky-hunt-itf-links-2026-12/catalog.csv#L120) and [source lines](https://github.com/WoshuaJolk/skydex/blob/main/findings/code/sky-hunt-itf-links-2026-12/itf_lines.txt#L2396) identify that earlier work. All measurements come from the original Subaru Telescope observations at Maunakea, MPC station T09. AD-0023 is a project record number.

H504276 covers January 20 and 22, 2020, under one tracklet label. H504287 covers January 26. The proposed extension adds 16 reports and increases the arc from 89.93 to 118.91 days. The combined sample covers one observing season.

## What the earlier orbit predicts

Fitting only the 2019 observations with [Layup](https://github.com/Smithsonian/layup) and ASSIST predicts the 16 withheld January positions with 0.357″ radial RMS error and a 0.528″ maximum. [January predictions](january-predictions.csv) compares those errors with two separate fits to the same earlier measurements. The final column omits just the indicated tracklet and retains the other January label. All these tests are retrospective. January’s reports were known when the tests were designed.

With nightly and tracklet correlations included, the estimated standard error of the semimajor axis falls from 0.683 to 0.451 au. This roughly 34% reduction depends on the assumed error model. The [numerical results](fit.json) include a more conservative model and a comparison of moving and stationary positions after allowing an independent position offset on each January night.

## Observations and provenance

- [Original reports](original.obs) reproduces all 76 public 80-column MPC lines from the [Isolated Tracklet File](https://minorplanetcenter.net/iau/ITF/itf.txt.gz) in chronological order with LF endings. The source changes over time. The numerical results record the SHA-256 hashes of the source gzip and this extract.
- [Astrometry](astrometry.csv) indexes those lines from 1. It gives reported UTC, equatorial right ascension and declination in degrees, magnitude, band and radial residual in arcseconds from the full ASSIST solution. [Observing nights](nights.csv) uses UTC dates, which coincide one-to-one with the Subaru observing sessions here.
- Distinct [SMOKA exposure-log entries](https://smoka.nao.ac.jp/status/obslog.jsp) match all 76 reports by time, field and filter. The exposure identifiers and Hyper Suprime-Cam filters are included in the astrometry table. The fits retain the reported times. This log check does not verify detections in the images.

## Methods and limits

The full orbit uses Layup 1.1.0 and ASSIST 1.2.3 with a topocentric observer, light travel time and an assumed 0.20″ error per coordinate. [Osculating elements](orbital-elements.csv) and the Cartesian state use heliocentric J2000 ecliptic axes at the recorded Julian date in TDB. Positions are in au, velocities in au per day and angles in degrees. The covariance entries use products of the listed units. Formal errors are conditional on this sample and the adopted weights.

The sensitivity tests fit a massless body under the gravity of the Sun, eight planets and Moon. They use light travel time and a common reference epoch of JD 2458816.5 TDB. The equal-night fit weights each night equally. The correlated fits use generalized least squares with independent, per-night, per-tracklet and shared position errors. The four error components are listed in arcseconds per coordinate in the numerical results. The equal-night covariance allows the same correlations as the standard correlated fit.

[Single-night tests](omissions.csv) and [two-night tests](paired-omissions.csv) withhold entire nights before fitting. Both methods return bound solutions within 2″ on all 12 and 66 tests, respectively. A pass is 1 and a failure is 0. The training RMS is the unweighted root mean square angular residual on the retained data. The tests overlap and do not measure a discovery probability.

[Repeated positions](duplicate-sensitivity.csv) lists six pairs with identical rounded directions in separate exposures. Their independence is uncertain. The table gives the predicted motion from the 64 remaining reports and the error when either or both members of each pair are withheld. Omitting all 12 repeated positions still gives a 0.620″ maximum over the 66 ASSIST paired-night tests. Those reduced tests exclude these positions from both training and scoring.

The January r-band median of 26.45 is fainter than the September through November median of 25.50. Correcting for distance leaves 0.91 magnitude unexplained. The January i-band median of 25.35 is close to 25.40 in 2019. The filters were observed on different nights. SkyDex reports that an earlier image check fell short of its threshold. No independent pixel recovery or second observing season is established here. The orbital fit cannot establish physical size.
