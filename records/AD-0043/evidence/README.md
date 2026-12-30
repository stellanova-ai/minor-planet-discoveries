# AD-0043 · A three-season Subaru candidate

**Arius Desai** proposes a linkage of 5 Subaru tracklets from Maunakea (MPC station T09) covering 5 observing dates. The 21 observations were already reported to the Minor Planet Center. The original observers and measurers retain credit for their measurements. AD-0043 is a project record number.

The [original lines](original.obs) come from the [MPC Isolated Tracklet File](https://minorplanetcenter.net/iau/ITF/itf.txt.gz). The [position table](astrometry.csv) preserves the original UTC times and derives degrees from the printed sexagesimal positions. The last column identifies a matching shot in the [Subaru HSC exposure logs](https://smoka.nao.ac.jp/status/obslog.jsp). The logs were checked by time and filter. No independent pixel confirmation or new astrometry is claimed. The [label table](nights.csv) groups measurements by tracklet. Each calendar date is withheld as a unit.

[Layup](https://github.com/Smithsonian/layup) and ASSIST were used to fit the orbit with light travel time and the observer position included. The assumed uncertainty is 0.20 arcsecond per coordinate. [Fit details](fit.json) and [orbital elements](orbital-elements.csv) describe the nominal heliocentric solution. RMS and peak are radial position residuals in arcseconds. The data do not establish physical size, designation or discovery credit.

[Single-date](omissions.csv) and [paired-date](paired-omissions.csv) tests refit from the retained dates and predict the omitted measurements. A pass requires a bound solution, training RMS at most 0.35″, training peak at most 0.90″ and withheld peak at most 2″. These are internal diagnostics. They overlap and cannot be interpreted as a probability of identification. A failed solution has blank residuals.

Each outer date is uniquely recovered inside its wide model uncertainty. Using one exposure at an endpoint predicts the rest of that sequence within 0.25 arcsecond.

Each outer season has only one tracklet. Omitting the 2019 night gives a 165 arcsecond miss. Some ten-arcsecond shifts also fit. Two rounded positions repeat.

The [MPC](https://docs.minorplanetcenter.net/mpc-ops-docs/identifications/) makes the final decision.

A separate six-component initialization was calculated from only the retained reports for each test, with a cold start if no bound initialization was available. For tracklets sharing a label, the table and the identification distinguish their original dates and submission blocks. A date with one retained anchor report is an internal check of motion, not an independent recovery. Some recorded exposures are at the camera edge.
