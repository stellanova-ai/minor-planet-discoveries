# AD-0001 • Electronic tables

Arius Desai · Proposed identification and orbital reconstruction

## Astrometry

Each line of [astrometry.csv](astrometry.csv) represents one direction, ordered by UTC. The source and station distinguish the ten existing MPC observations at 705 from the 34 archival measurements at 645, 568 and W84. IDs and tracklet labels are case-sensitive strings. Preserve leading zeros.

- `utc` is the recorded reception time in UTC. Station 705 dates here are conversions from the original fractional UTC days. Digits preserve the transformation. The original 80-column records use fractional days and sexagesimal coordinates. The crosswalk and electronic tables give decimal equatorial coordinates. The original reports set the precision.
- `ra_deg` and `dec_deg` are J2000 equatorial right ascension and declination in degrees. `band` records the archival filter. The ten original reports retain their photometric information in the sealed 80-column file.
- `source_id` is the observation ID for the original MPC reports or the detector product key for archival measurements. `tracklet` is the original station label when available.
- `fit44_time_offset_s` and `fit44_jd_tdb` give the adopted time correction and corresponding fit epoch in TDB. The 44-position orbit shifts station 705 times earlier by 32 s as a provisional timing assumption. All other offsets are zero.
- `fit44_oc_east_arcsec` and `fit44_oc_north_arcsec` are observed minus computed offsets along the local east and north directions. `fit44_radial_arcsec` combines both components. `fit44_axis_scale_arcsec` describes the per-coordinate scale assigned in the fit. The model also includes shared terms of 0.10 arcsec per night and 0.08 arcsec globally.
- `fit10_radial_arcsec` refers to the separate ten-observation identification at native times, as does `residual_arcsec` in the sealed crosswalk. The ten- and 44-position fits give 0.148 and 0.177 arcsec radial RMS respectively.

## Orbital elements

[orbital-elements.csv](orbital-elements.csv) gives the 44-position heliocentric osculating solution in the J2000.0 ecliptic frame. The epoch is the emission epoch in JD TDB. The six elements are semimajor axis a, eccentricity e, inclination i, longitude of the ascending node Omega, argument of perihelion omega and mean anomaly M. Perihelion distance q and the preceding osculating perihelion epoch Tp are derived. Nominal values retain numerical precision. Formal sigma is the weighted marginal standard deviation. p025 and p975 are the weighted marginal 2.5th and 97.5th percentiles across 2,048 state samples. They condition on the linkage and the adopted timing and covariance model.

The sealed archive stores the extended solution as a barycentric equatorial state in au and au per day. The heliocentric and barycentric diagnostics have different origins and central masses. The orbit under proposed_identification belongs to the five-pair solution only.

## Observations and credits

[provenance.csv](provenance.csv) provides detector identifiers, filters, exposure times, public archive URLs and hashes of the retained detector products. A hash may identify a local detector extension extracted from a larger archive file. Consult the archive URL and detector ID to recover the source exposure. The October 2003 image panels use the registered r-band data, displayed with a 0.28 arcsec Gaussian smoothing scale. Panel intensity represents measured light. Figure preparation and analysis by Arius Desai.

- Apache Point observations, station 705. [Minor Planet Center Isolated Tracklet File](https://minorplanetcenter.net/iau/ITF/itf.txt.gz). [MPC observation status definitions](https://docs.minorplanetcenter.net/mpc-ops-docs/data-and-services/schema/obs-sbn/).
- [Sloan Digital Sky Survey](https://www.sdss.org/collaboration/image-use-policy/), station 645. Data from the [SDSS archive](https://classic.sdss.org/dr7/coverage/credits.php) and [SDSS-III DR12](https://www.sdss3.org/collaboration/boiler-plate.php). The two r-band images are run 4192, camera column 2, field 435, and run 4203, camera column 2, field 484.
- Canada-France-Hawaii Telescope, station 568. MegaPrime/MegaCam was developed by CFHT and CEA/DAPNIA. CFHT is operated by the National Research Council of Canada, the Institut national des sciences de l’Univers of the CNRS in France, and the University of Hawaiʻi. We acknowledge the observatory staff, the cultural significance of Maunakea, and the [Canadian Astronomy Data Centre](https://www4.cadc-ccda.hia-iha.nrc-cnrc.gc.ca/en/cfht/credits.html?wbdisable=true), supported by NRC Canada and the Canadian Space Agency. [CFHT publication credits](https://www.cfht.hawaii.edu/en/science/Publications/index.php).
- Dark Energy Camera on the Víctor M. Blanco 4 m telescope at Cerro Tololo Inter-American Observatory, station W84. Archival data from the [NOIRLab Astro Data Archive](https://astroarchive.noirlab.edu/) and the [DESI Legacy Imaging Surveys](https://www.legacysurvey.org/acknowledgment/). Legacy Surveys / D. Lang (Perimeter Institute).
- The European Space Agency’s [Gaia mission](https://www.cosmos.esa.int/web/gaia) and the Gaia Data Processing and Analysis Consortium provided the stellar reference catalog.

## Measurement status

The additional 34 directions include six single-image nights. The October 23, 2003 profile width reached a fit boundary. The two November 2020 exposures used non-sidereal tracking. Header midpoint conventions differ by about 2.4 s there, corresponding to less than 0.003 arcsec of modeled motion. These limitations remain relevant to astrometric review. The 2025 diagnostic pair and inconclusive 2026 measurements are excluded.
