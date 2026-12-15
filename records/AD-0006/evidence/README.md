# AD-0006 | Astrometric record

Arius Desai proposes a single orbit linking six isolated reporting groups from 2005 and 2013 through six CFHT observations from September 2012. The 19 positions span 2,932.16543 days. AD-0006 identifies this work in the author’s series. AD0006 is the temporary label for the 2012 measurements.

- [Astrometry](astrometry.csv) gives UTC midpoints, ICRS angles in degrees and east and north residuals in arcseconds. The east residual includes the declination cosine. Each reference is the original MPC observation ID or the author’s CFHT measurement identifier. Preserve identifiers as text. Magnitudes are individual estimates in native MegaCam filters. Original survey photometry remains in the fixed-width file.
- [Original reports](original.obs) preserves 13 lines in MPC 80-column form from the [MPC Isolated Tracklet File](https://minorplanetcenter.net/iau/ITF/itf.txt.gz), version of 15 December 2026 at 13:27:08 UTC. Discovery marks in this file belong to the original reports. Reporters at stations 705 and 695 retain their original contributions.
- [CFHT provenance](provenance.csv) identifies six exposures, their detectors, observers and filters. Exposure numbers correspond to the suffixes in the astrometry table. The star reference is Gaia DR3. The September 19 exposure 1571881 carries a detector-edge flag. Native passband estimates have no transformation to a standard stellar color.
- [Elements](orbital-elements.csv) gives a heliocentric osculating solution in the J2000 ecliptic plane. Epoch and perihelion time are Julian dates in TDB. Angles are in degrees and distances in au. The additional digits support reproduction. Accuracy is limited by measurement errors, model choice and the selected sample. The September 13 comparison is outside this orbit.

## Credits

I thank the original Apache Point and Kitt Peak observers, the [Minor Planet Center](https://minorplanetcenter.net/), the [Canadian Astronomy Data Centre](https://www.cadc-ccda.hia-iha.nrc-cnrc.gc.ca/en/cfht/) and the [CFHT staff](https://www.cfht.hawaii.edu/Instruments/Imaging/MegaPrime/megaprimepublitext.html). CFHT program 12BH07 was led by J. Patrick Henry. Peter Forshay and Lisa Wells obtained the reported images for the QSO team. Adam Draginda obtained the separate September 13 comparison. MegaPrime/MegaCam was developed by CFHT and CEA Saclay. The telescope partners are Canada's NRC, France's CNRS and the University of Hawaii. I acknowledge the deep significance of Maunakea to Native Hawaiians and the opportunity to study these observations.

This record uses ESA [Gaia DR3](https://doi.org/10.1051/0004-6361/202243940) data prepared by the Gaia Data Processing and Analysis Consortium with support from its participating national institutions.
