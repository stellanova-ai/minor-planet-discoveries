# AD-0002 • Electronic tables

**Arius Desai** · Identification and orbital reconstruction

## Original reports

The 14 records in [original.obs](original.obs) retain the MPC 80-column format and their original fractional UTC day. [original-reports.csv](original-reports.csv) lists their exact case-sensitive labels, observation and tracklet IDs, UTC time, equatorial J2000 coordinates in decimal degrees, radial fit errors and errors when the entire night was omitted. Both residual columns are in arcseconds. Preserve identifiers as text, including leading zeros. The reporting observers grouped the two ALA0UA nights under one label. The two distinct tracklet IDs refer to 2 and 4 November 2010.

## Working astrometry

[astrometry.csv](astrometry.csv) contains the 80 positions on 31 nights in the main solution. The 14 previously reported exposures are included once. The eight Apache Point directions retain reported sky positions with revised exposure times. For the six reported Maunakea exposures this solution uses new measurements on the original images. The other 66 directions come from additional exposures. The tables preserve the station codes associated with the original measurements.

[early-2001.csv](early-2001.csv) records the three conditional positions from the single earlier Sloan scan. Its signed and radial residuals refer to the 83-position solution. Its baseline prediction column measures the separation from the 80-position forecast. The working solution excludes this night.

- The unique source ID identifies the image product. Camera times are reception times. ISO dates are UTC. The Julian days are supplied in UTC and TDB. Where available, mpc_utc is the reported time and fit_minus_mpc_s is the signed difference in seconds. The revised station 705 times precede the reported times by 32.05 to 33.14 seconds.
- Coordinates are J2000 equatorial directions in degrees. The per-axis scale is the nominal angular error scale. East and north offsets are observed minus computed, with the RA difference multiplied by cosine of declination. All offsets and residuals are in arcseconds. The backward comparison uses 44 image positions on 25 dates distinct from all six historical tracklet dates. Their identification was informed by the original association.
- [provenance.csv](provenance.csv) maps all 83 products to archive references, detector identification, exposure length and SHA-256 checksums of the retained products. CFHT records refer to detector sections. Some DECam products are single extensions extracted from larger files. The Sloan detector strings combine filter and camera column.

## Elements

[orbital-elements.csv](orbital-elements.csv) gives heliocentric osculating elements in the ecliptic J2000.0 frame at JD 2454023.5 TT. The rows distinguish the 14-direction native solution, 80-direction working solution and 83-direction conditional solution. The table identifies semimajor axis a, eccentricity e, inclination i, ascending node Omega, argument of perihelion omega, mean anomaly M, perihelion distance q and preceding osculating perihelion time Tp. Tp is in JD TT. Formal uncertainties are conditional on the associated positions, clocks and error assumptions. Nominal values retain precision for reproduction. The endpoints p025 and p975 delimit marginal 95% intervals.

## Observations and credits

- [Minor Planet Center Isolated Tracklet File](https://minorplanetcenter.net/iau/ITF/itf.txt.gz). Original observers and reporting surveys at stations 705 and 568 retain credit for the 14 reports.
- [Sloan Digital Sky Survey](https://www.sdss.org/collaboration/image-use-policy/), Apache Point. [SDSS archive](https://classic.sdss.org/dr7/coverage/credits.php) and [SDSS-III DR12](https://www.sdss3.org/collaboration/boiler-plate.php). The three earlier image panels use run 2766, camera column 2, field 15. Figure preparation by Arius Desai.
- Canada-France-Hawaii Telescope, station 568. MegaPrime/MegaCam was developed by CFHT and CEA/DAPNIA. CFHT is operated by the National Research Council of Canada, the Institut national des sciences de l’Univers of the CNRS in France, and the University of Hawaiʻi. We acknowledge the observatory staff, the cultural significance of Maunakea, and the [Canadian Astronomy Data Centre](https://www4.cadc-ccda.hia-iha.nrc-cnrc.gc.ca/en/cfht/credits.html?wbdisable=true), supported by NRC Canada and the Canadian Space Agency. [CFHT publication credits](https://www.cfht.hawaii.edu/en/science/Publications/index.php).
- Dark Energy Camera on the Víctor M. Blanco 4 m telescope at Cerro Tololo Inter-American Observatory, station W84. Archival data from the [NOIRLab Astro Data Archive](https://astroarchive.noirlab.edu/) and the [DESI Legacy Imaging Surveys](https://www.legacysurvey.org/acknowledgment/). Legacy Surveys / D. Lang (Perimeter Institute).
- The European Space Agency’s [Gaia mission](https://www.cosmos.esa.int/web/gaia) and the Gaia Data Processing and Analysis Consortium provided the stellar reference catalog.
