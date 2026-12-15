# AD-0003 • Electronic tables

**Arius Desai** · Proposed identification and orbit determination

## Observational record

[original.obs](original.obs) preserves the 14 original MPC records in 80-column format. Each row was reported from Subaru Telescope, Maunakea, station T09. The station, tracklet label and original fractional UTC day identify the observation. The original observing teams retain attribution for their observations. The proposed contribution is the association of the four groups and the orbit determined from their positions.

[astrometry.csv](astrometry.csv) gives recorded UTC, J2000 equatorial coordinates in degrees, reported photometry where supplied and residuals in arcseconds. East is positive with increasing right ascension and north with increasing declination. O-C denotes observed minus computed. The January and February photometry fields are blank in the original records. Decimal digits preserve conversions of the published values. Read identifiers as case-sensitive text. [tracklets.csv](tracklets.csv) lists displacement between the first and last positions of each night.

## Two prediction checks

[april.csv](april.csv) records the April 5 prediction from the original January–March association before the April positions entered the fit. The final column of astrometry.csv refers to that prediction. The original search was retrospective across a larger archive. [omissions.csv](omissions.csv) gives separate later refits that each withhold one complete observing night. Their different weighting produces a slightly different April prediction. The held-night residuals and the residuals of the full 14-position solution answer different questions.

## Orbital elements

[orbital-elements.csv](orbital-elements.csv) describes the 14-position heliocentric osculating solution in the J2000.0 ecliptic. Epoch and perihelion time use Julian days in TT. The epoch is also supplied in TDB. The six elements are semimajor axis a, eccentricity e, inclination i, longitude of the ascending node Omega, argument of perihelion omega and mean anomaly M. The table gives perihelion distance q and the next osculating perihelion time Tp. Angular intervals are continuous around the nominal value and can exceed 360 degrees.

Formal sigma is the weighted marginal standard deviation and p025 and p975 give the corresponding 2.5th and 97.5th percentiles across 4,096 state samples. They describe the uncertainty conditional on the proposed linkage and measurement errors. The arc spans a single apparition. The nominal values preserve numerical precision.

## Sources and credit

- Subaru Telescope, National Astronomical Observatory of Japan. The observations were obtained on Maunakea, a place of deep cultural significance to Native Hawaiians.
- [Minor Planet Center isolated-tracklet archive](https://minorplanetcenter.net/iau/ITF/itf.txt.gz) · [Identification documentation](https://docs.minorplanetcenter.net/mpc-ops-docs/identifications/)
- [Subaru S18B schedule](https://subarutelescope.org/Observing/Visit/S18B_SASupport.pdf) and [S19A schedule](https://subarutelescope.org/Observing/Visit/S19A_SASupport.pdf). Schedules establish observing context.
