# AD-0005 | Astrometric record

**Arius Desai** proposes that the twelve X05 reports under RL00jqP in 2025 and five X05 alert detections in 2026 trace the same trans-Neptunian object. The proposed association extends the observed arc from 40.88 to 481.72 days. Rubin Observatory supplied the measurements for both apparitions. The designation and allocation of discovery credit rest with the Minor Planet Center (MPC).

## Contents

- [Original observations](original.obs) reproduces the twelve earlier MPC 80-column lines in the [Isolated Tracklet File](https://minorplanetcenter.net/iau/ITF/itf.txt.gz), snapshot dated 2026-12-15 04:27:19 UTC. The survey reported them under a single label on eight nights. Their temporary label is an observer identifier.
- [Astrometry](astrometry.csv) gives one row per exposure, in time order. Timestamps are UTC midpoints. Right ascension and declination are ICRS degrees. The first twelve rows use the precision available in the [Asteroid Institute / B612 X05 mirror](https://b612.ai/rubin-mpc-downloads/) of the MPC records, generation 1797293273977888. The fixed-width original reports round these fields.
- [Provenance](provenance.csv) joins by row number. Rows 1 to 12 cite MPC observation IDs, survey label and MPC tracklet IDs. Rows 13 to 17 cite the public Rubin alert-production DiaSources, with the LSST-AP-DS- prefix, visit numbers, detectors and PSF difference fluxes in nJy. Preserve identifiers as text. Blank fields indicate unavailable or inapplicable values. The three November records share one night. The central one carries a shape flag. Its centroid and PSF flux flags are clear.
- [Osculating elements](orbital-elements.csv) gives the heliocentric orbit in the J2000 ecliptic at JD 2460902.5 TDB. The node is the longitude of the ascending node, omega the argument of perihelion, M the mean anomaly and Tp the time of perihelion in JD TDB. Angles are in degrees. Values carry precision for numerical reconstruction. The central 95% intervals are formal, conditional on the proposed association and error model.
- [Record](record.json) gives the identification, full-precision elements and summary statistics. [Checksums](MANIFEST.sha256) cover every other file in this directory.

## Astrometric conventions

The station is X05, Simonyi Survey Telescope, LSSTCam. The astrometric errors are in arcseconds, with rmsRA on the tangent plane including cos(dec). The correlation column is dimensionless. East and north residuals are observed minus computed, in arcseconds. The last column is their radial norm. Magnitudes and their uncertainties are in the Rubin passbands indicated by Lg, Lr, Li and Lz. Photometry of the 2026 alerts refers to difference flux. The 2026 fluxes share reference-image contributions, particularly on November 12.

## Data and acknowledgments

- NSF-DOE Vera C. Rubin Observatory (2026), [Legacy Survey of Space and Time Prompt Products](https://doi.org/10.71929/rubin/3020138) and [Alert Production with the Vera C. Rubin Observatory](https://doi.org/10.71929/rubin/3019817). See the [LSST Science Pipelines](https://doi.org/10.3847/1538-4365/aeb5ed).
- Public alerts obtained from [ALeRCE](https://alerce.science/), Förster et al. (2021), [AJ 161, 242](https://doi.org/10.3847/1538-3881/abe9bc).
- The Minor Planet Center supplies the public historical reports. NASA PDCO grant 80NSSC22M0024 supports the MPC through University of Maryland and SAO subaward 106075-Z6415201. The Tamkin Foundation also supports its computing resources.
- Rubin Observatory received support through AURA from NSF awards AST-1258333, AST-2241526, AST-1202910 and 2211468, and from DOE under DE-AC02-76SF00515 through SLAC and Stanford University. Private donors, university grants and in-kind contributions from LSST Discovery Alliance institutions also supported Rubin.

Arius Desai asserts authorship of the proposed cross-apparition association and orbital reconstruction. Arius Desai expressly reserves all claims to priority, discovery credit and eligibility to propose a name under the applicable MPC and IAU rules.
