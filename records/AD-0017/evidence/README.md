# AD-0017 · Proposed association of Rubin alert observations

**Arius Desai** · Orbital reconstruction from 19 reported directions

I propose that 19 Vera C. Rubin Observatory detections on seven observing nights belong to one retrograde Solar System body. The observations span 18.00032 days, from June 26 to July 14, 2026 UTC. At the reference epoch the fitted heliocentric distance is 12.549 au and the inclination is 112.7514°.

## What the observations establish

The full orbit reproduces the reported positions with a radial RMS of 0.1206 arcseconds and a maximum residual of 0.3528 arcseconds. The RMS per coordinate is 0.0853 arcseconds. These statistics describe the selected detections.

The orbit predicted each withheld night within 0.357 arcseconds. The largest error over the 21 tests withholding two nights was 0.592 arcseconds. The tests overlap and reuse the same observing season. They measure the stability of this association under omissions. They cannot determine a discovery probability or substitute for an observation from another season.

The five measurements from the first three dates alone yielded an unbound fit and missed the remaining directions by up to 4.53 arcseconds. The later four dates alone yielded a bound fit and predicted the first three within 0.677 arcseconds. The short arc and the orbit’s proximity to escape speed make long-term predictions sensitive to the observations and their weights. The fit establishes neither physical size nor a permanent dynamical classification.

## Reading the evidence

- [Astrometry and photometry](astrometry.csv) lists the 19 original Rubin visit and alert detection identifiers, exposure midpoints in UTC, equatorial ICRS coordinates in degrees, coordinate uncertainties in arcseconds, their correlation, AB magnitudes and uncertainties, and passbands. The identifiers should be imported as text. The filters Lg, Lr, Li and Lz denote Rubin g, r, i and z. The reported uncertainties precede the fitting error floor.
- The east and north residuals are observed minus computed in arcseconds on the sky. East includes the cosine of declination. The radial residual is their quadrature sum. The final two columns describe the formal uncertainty in the fitted direction alone.
- [Observing nights](nights.csv) gives the count, first and last UTC Julian dates, unweighted radial RMS and largest residual on each date. Each UTC date in this sample corresponds to one observing night, including dates with only one detection.
- [Single-night tests](omissions.csv) and [paired-night tests](paired-omissions.csv) omit entire observing dates before fitting. A pass requires a converged bound orbit and a maximum withheld error no larger than 2 arcseconds. Indicator columns use 1 for true and 0 for false. The fitted RMS uses the training positions only. This is a local diagnostic threshold.
- [Orbital elements](orbital-elements.csv) and [Cartesian state](state.csv) refer to a heliocentric osculating solution at JD 2461230.849027305 TDB, in the mean ecliptic and equinox of J2000. Angles are in degrees. Position is in au and velocity in au per day. The period is the instantaneous two-body value using solar GM of 132712440041.279419 km³/s² and 365.25 days per Julian year.
- [Numerical solution](orbit.json) includes both covariance matrices, with their component order and units. The formal one-standard-error columns use local linear covariance propagation, including the covariance of semimajor axis and eccentricity for perihelion and aphelion. They are conditional on the selected observations and the assumed weights. Correlations between visits, catalog systematics and nonlinear effects can make the true uncertainty larger.

## Method and credit

I refitted the original directions using the local numerical routines of [Rubin SARC Check v0.16.0](https://github.com/lsst-ssp/sarc-guidance/tree/v0.16.0) and [Layup](https://github.com/Smithsonian/layup) with the ASSIST integrator. The fit uses the observer at station X05 and light travel time. It adds 0.01 arcseconds in quadrature to each reported coordinate uncertainty, once. The fit treats the two coordinates as separately weighted. The source correlation is retained in the evidence table. The solution has reduced χ² of 1.0663.

Rubin Observatory acquired the exposures and supplied the astrometry and photometry. [Fink](https://fink-broker.org/) distributed the alerts. My contribution is the proposed association and orbit. AD-0017 is my record identifier. The Minor Planet Center determines official assignment and discovery credit.

**Observation sources.** NSF–DOE Vera C. Rubin Observatory, [Legacy Survey of Space and Time Prompt Products](https://doi.org/10.71929/rubin/3020138) and [Alert Production with the Vera C. Rubin Observatory](https://doi.org/10.71929/rubin/3019817). SLAC National Accelerator Laboratory and NSF–DOE Vera C. Rubin Observatory, [The LSST Camera](https://doi.org/10.71929/rubin/2571927).
