# AD-0004 · Electronic tables

**Arius Desai** · Proposed identification and archival astrometry

- **astrometry.csv** gives the measured topocentric directions in decimal degrees at UTC mid-exposure. The reference catalog is Gaia DR3. Magnitudes are approximate in the indicated bands. Residuals are observed minus calculated, east and north, in arcseconds. The radial column gives their angular magnitude. The asterisk marks the proposed discovery exposure. The E and t flags denote a position near a detector edge and a trailed image respectively.
- **provenance.csv** associates each exposure with its station, instrument, program, observer team and archive filename. The suffix after the exposure number identifies the detector or FITS extension. The CFHT data are from the CFHTLS Very Wide program, queue run 06AQ11, CFHT QSO Team, CCD 09 at extension 10. DECam detector names follow the instrument convention.
- **orbital-elements.csv** gives heliocentric osculating elements at JD 2457071.5 TDB, relative to the J2000.0 ecliptic and equinox. Omega is the longitude of the ascending node, omega the argument of perihelion, and M the mean anomaly. P is in Julian years. Numerical precision is provided for comparison. The solution is conditional on the proposed linkage.

## Data sources and credit

- [Canadian Astronomy Data Centre](https://www.cadc-ccda.hia-iha.nrc-cnrc.gc.ca/en/cfht/) · Canada-France-Hawaii Telescope, MegaPrime / MegaCam, program 06AL03.
- [NOIRLab Astro Data Archive](https://astroarchive.noirlab.edu/) · Víctor M. Blanco 4 m Telescope, DECam, programs 2015A-0608 and 2015A-0615.
- [Gaia](https://www.cosmos.esa.int/web/gaia/dr3) · European Space Agency and the Gaia Data Processing and Analysis Consortium.

The original observing teams and surveys retain credit for their observations. Arius Desai reports the archival astrometry and proposes the association. AD-0004 is the author’s record identifier.
