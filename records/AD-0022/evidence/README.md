# AD-0022 · A proposed linkage of eight Subaru tracklets

Arius Desai proposes that eight existing tracklets from the Subaru Telescope on Maunakea (MPC station T09) trace one object. The 37 reports span 60.06225 days from January 21 to March 22, 2017 UTC. The observing team supplied all measurements. AD-0022 is the proposer’s record label. Official identification rests with the Minor Planet Center.

## Observations

[Original reports](original.obs) contains the exact 80-column lines from the [Minor Planet Center Isolated Tracklet File](https://minorplanetcenter.net/iau/ITF/itf.txt.gz), ordered by time with LF line endings. The file can change. [Fit metadata](fit.json) records SHA-256 hashes for the source gzip and the extracted lines.

[Astrometry](astrometry.csv) uses one-based line numbers in that extract. Its columns give the tracklet, station, UTC timestamp, equatorial right ascension and declination in degrees, reported magnitude and band, and ASSIST radial residual in arcseconds. Decimal conversions preserve the reported values within the original precision. Magnitudes do not enter either orbit fit. [Nightly totals](nights.csv) group observations by UTC date. Each date corresponds to one observing night at Subaru.

## Orbit models

The [orbital elements](orbital-elements.csv) describe a heliocentric osculating orbit at the ASSIST epoch. [Layup](https://github.com/Smithsonian/layup) 1.1.0 with ASSIST 1.2.3 used the station location, light travel time and an assumed 0.20 arcsecond uncertainty per coordinate. The fitted heliocentric distance is 20.997 au. The second fit gives every night equal total weight by multiplying tangent-plane residuals by the inverse square root of the number of reports that night. It uses barycentric Newtonian integration with the Sun, eight planets and Moon, a two-day maximum Runge–Kutta step and light travel time.

The two Cartesian states in [fit.json](fit.json) have different epochs, origins and axes. Epochs are Julian dates on the TDB scale. State components are positions in au followed by velocities in au per day. The ASSIST state and angles use the mean ecliptic and equinox of J2000. Its covariance matrices follow the listed component order, with entries in products of the corresponding units. Formal one-standard-error estimates depend on the selected measurements and weights. Shared calibration errors and nonlinear uncertainty can enlarge the actual errors.

## Predictive checks

Each [single-night](omissions.csv) and [paired-night](paired-omissions.csv) test excludes the named dates before initialization and refitting. A pass (1) requires a converged bound solution and every withheld position within 2 arcseconds. A failure is 0. The RMS values are unweighted root mean square angular residuals over the fitted reports. Both models pass all eight single-night and all 28 paired-night tests. Their largest paired errors are 1.528″ with equal night weights and 1.786″ with ASSIST.

Reports 15 and 16 in H506621 have identical rounded positions and magnitude, 330.912 seconds apart. Their independence is uncertain. [Sensitivity tests](duplicate-sensitivity.csv) omit one or both. Blank cells indicate tests outside that row’s scope. Omitting both leaves 35 reports on all eight nights. ASSIST then predicts both excluded directions within 0.385″. In the 35-report columns of the paired tests, only the omission of both March dates exceeds 2″, at 2.029″.

All tests reuse one observing season. A fit to the first four nights misses the last four by up to 3.04″. These checks assess consistency of the proposed association. They cannot establish physical size or support precise long-term pointing.
