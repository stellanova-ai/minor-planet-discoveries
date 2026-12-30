# AD-0018 · Seven nights of Subaru observations

**Arius Desai** proposes a linkage of 7 Subaru tracklets from Maunakea (MPC station T09) covering 7 observing dates. The 32 observations were already reported to the Minor Planet Center. The original observers and measurers retain credit for their measurements. AD-0018 is a project record number.

The [original lines](original.obs) come from the [MPC Isolated Tracklet File](https://minorplanetcenter.net/iau/ITF/itf.txt.gz). The [position table](astrometry.csv) preserves the original UTC times and derives degrees from the printed sexagesimal positions. The last column identifies a matching shot in the [Subaru HSC exposure logs](https://smoka.nao.ac.jp/status/obslog.jsp). The logs were checked by time and filter. No independent pixel confirmation or new astrometry is claimed. The [label table](nights.csv) groups measurements by tracklet. Each calendar date is withheld as a unit.

[Layup](https://github.com/Smithsonian/layup) and ASSIST were used to fit the orbit with light travel time and the observer position included. The assumed uncertainty is 0.20 arcsecond per coordinate. [Fit details](fit.json) and [orbital elements](orbital-elements.csv) describe the nominal heliocentric solution. RMS and peak are radial position residuals in arcseconds. The data do not establish physical size, designation or discovery credit.

[Single-date](omissions.csv) and [paired-date](paired-omissions.csv) tests refit from the retained dates and predict the omitted measurements. A pass requires a bound solution, training RMS at most 0.35″, training peak at most 0.90″ and withheld peak at most 2″. These are internal diagnostics. They overlap and cannot be interpreted as a probability of identification. A failed solution has blank residuals.

Removing either or both repeated positions preserves every paired-night test. The competing tracklet H506581 was excluded after its forecast missed by at least 8.8 arcseconds.

Two H506612 reports repeat the same rounded position in separate exposures about 663 seconds apart. Their statistical independence is uncertain.

The [MPC](https://docs.minorplanetcenter.net/mpc-ops-docs/identifications/) makes the final decision.
