# AD-0009 · Astrometric evidence

Arius Desai proposes an outer main-belt linkage with original MPC groups MB7855, H395609, P22kwlc and P12kWlA.

- new-W84.csv lists 15 individual measured DECam positions with UTC midpoints, plate diagnostic errors, observing program, original observer, image and mask URLs and SHA-256 digests. Orbital positions are topocentric equatorial degrees. Measurement weights are in arcseconds per tangent coordinate. Image magnitudes remain research estimates in the original filters.
- prior-bulk-recheck.csv lists the exact identifiers and the header date and full-file digest in record.json identify the MPC export. original-reports.obs preserves all 12 original fixed-width lines. The 807 remeasurements derive from the same exposures.
- singleton-support.csv records separately measured, supporting positions from nights with only one detection in the earlier draft. These observations are outside the revised ADES payload.
- fit-summary.csv and orbital-residuals.csv distinguish the orbit fitted to both new and original directions from fits with subsets omitted. Do not add up the residual rows across models. State vectors in solutions.npz are barycentric equatorial J2000 in au and au/day. The epoch is Julian date TDB. Osculating elements are heliocentric ecliptic J2000.
- Use the empirical Gaia centers for the July image remeasurement. The 35- and 37-position research fits include other data. The proposed W84 payload uses the three multi-measurement February 2015 nights.

Original FITS observers retain observing attribution. We acknowledge the Blanco telescope and DECam teams, the NSF NOIRLab Astro Data Archive, the DESI Legacy Imaging Surveys, and Gaia DR3 with its Data Processing and Analysis Consortium. F01 also uses CFHT MegaPrime images made available by the Canadian Astronomy Data Centre.

[Legacy Surveys acknowledgments](https://www.legacysurvey.org/acknowledgment/) · [NOIRLab archive](https://astroarchive.noirlab.edu/) · [MPC isolated-tracklet documentation](https://docs.minorplanetcenter.net/mpc-ops-docs/identifications/)
