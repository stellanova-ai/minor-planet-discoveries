# AD-0021 · Subaru tracklet association

**Arius Desai** · Proposed identification and orbital reconstruction

I propose that 6 Subaru tracklets recorded at Minor Planet Center station T09 belong to a single body. The 22 reported directions span 419.90640 days. The orbit fits them with a radial RMS of 0.1620 arcseconds and a largest residual of 0.2933 arcseconds. The fitted heliocentric distance at the state epoch is 37.3838 au.

## Observations and credit

The original observing teams and surveys retain credit for the reported observations. Arius Desai proposes the association and orbit. The Minor Planet Center determines acceptance, designation and discovery credit. AD-0021 is an author-assigned record number. This record adds no new astrometry.

The source is the Minor Planet Center [Isolated Tracklet File](https://minorplanetcenter.net/iau/ITF/itf.txt.gz), last modified 2026-12-29 17:27:02 UTC. The compressed snapshot contains 8,933,911 records and has SHA-256 digest `c6e3cc6e97c498d0b65577fe5e56165a0bc4f1b7b539ed5ab0627b03c289598d`. The public file changes over time. The individual 80-column records below preserve the exact reported characters and station markings.

## Reading the tables

- [original.obs](original.obs) contains the source records in chronological order, with an LF after each 80-byte line. Each row corresponds to the same numbered row of [astrometry.csv](astrometry.csv). Original flags and rounded coordinates are preserved, including repeated coordinates at distinct times.
- [tracklets.csv](tracklets.csv) lists the original station, UTC observing date, tracklet label, number of directions, first and last UTC Julian dates, and unweighted radial RMS and maximum residual per tracklet.
- [astrometry.csv](astrometry.csv) gives the one-based row in this record and the source snapshot, date and time, reported and modeled equatorial coordinates in degrees, signed observed-minus-computed offsets and their radial length in arcseconds. East is the tangent-plane right-ascension offset, including the cosine of declination. North points toward increasing declination. UTC Julian dates derive from the original fractional day. Propagation uses barycentric dynamical time (TDB). The final two columns describe formal uncertainty of the fitted direction only. The source supplies no individual error bars in this format.
- [state.csv](state.csv) gives heliocentric Cartesian position in au and velocity in au per day at JD 2457576.8229223858 TDB. The frame is the mean ecliptic and equinox of J2000 using obliquity 84381.448 arcseconds. The positive x axis points toward the J2000 equinox.
- [orbital-elements.csv](orbital-elements.csv) gives heliocentric osculating elements at that same epoch. The node and argument of perihelion follow the direction of motion. The instantaneous two-body period uses 365.25 days per year and solar GM of 132712440041.279419 km³/s². These elements describe a fitted orbit at one epoch. They do not establish the object's size or a long-term dynamical classification.

## Fit and validation

The fit minimizes angular residuals with equal total weight per UTC observing night. The reconstruction uses topocentric T09 geometry, light travel time and gravitational perturbations from the Sun, eight planets and Moon. The direction residuals here were independently propagated with an adaptive eighth-order integrator and checked against the original numerical fit.

The `formal_sigma` and directional uncertainty columns are local, linearized one-standard-error estimates. Each position on a night with n measurements receives weight 1/n in the sum of squared residuals. The covariance uses the weighted Jacobian of the predicted tangent-plane directions with the weighted residual sum of squares divided by twice the number of observations minus six. The state and elements use the same local covariance. These figures assume independent coordinate errors within that weighting model. Nightly correlations, catalog biases, competing associations and nonlinear uncertainty can increase the actual error, especially over long extrapolations. Extra digits support numerical checks.

[omissions.csv](omissions.csv) and [paired-omissions.csv](paired-omissions.csv) report every single-night and paired-night test. Each test excludes the indicated dates before fitting and predicts their positions from the remainder. A value of 1 means true, 0 means false. A pass requires convergence, a bound solution and a largest withheld error no greater than 2 arcseconds. The fitted RMS uses only retained positions. The tests share data and do not give a discovery probability.

All 6 individual nights passed. Of 15 pairs, 13 passed. The worst single-night and paired errors were 0.393 and 22.287 arcseconds. The two failed paired-night tests are important limits. One withholds both 2015 dates. The other withholds the final two dates. The fit is sensitive to the time baseline.
