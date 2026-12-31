# AD-0055 · H505778 across seven Subaru nights

Arius Desai proposes that seven tracklets from the Subaru Telescope on Maunakea (station T09) belong to one trans-Neptunian object. The 36 observations span September 29 through November 2, 2019. The original observers and measurers retain credit for their work. AD-0055 is a project identifier. The Minor Planet Center determines identification and credit.

## Observations

[Original MPC records](original.obs) preserve the reports in the [Isolated Tracklet File](https://minorplanetcenter.net/iau/ITF/itf.txt.gz). The [position table](astrometry.csv) gives the UTC times, sky coordinates, residuals and exposure references from the [Subaru HSC logs](https://smoka.nao.ac.jp/status/obslog.jsp). Exposure matching used time and filter. Each record has a distinct exposure. Two observations on October 31 repeat a rounded position 330.912 seconds apart. Removing both leaves all seven single-night predictions within tolerance. The [night table](nights.csv) groups the original reports by date.

## Orbit and checks

The [orbital elements](orbital-elements.csv) and [fit details](fit.json) describe the heliocentric solution. Layup and ASSIST include observer motion and light travel time. The nominal fit assigns 0.20 arcsecond uncertainty per coordinate. Radial residuals have an RMS of 0.224 arcseconds and a peak of 0.487 arcseconds. A separate fit accounting for correlated errors within each night found a local semimajor-axis range of 43.31 to 57.14 au. This range depends on the measurement model. The short arc leaves longer-term predictions uncertain.

Each [single-night](omissions.csv) or [two-night](paired-omissions.csv) test uses only the retained observations to refit the orbit. A pass requires a bound orbit, training RMS at most 0.35 arcsecond, training peak at most 0.90 arcsecond and largest withheld error at most 2 arcseconds. All seven single-night tests passed. The largest single-night error was 0.505 arcsecond. Twenty of 21 two-night tests passed. The largest paired error was 2.79 arcseconds when September 29 and October 4 were both withheld. Every single-night test passed. These tests share observations and do not estimate a discovery probability.

An earlier cross-season search also linked an artificially displaced control. This proposal uses only the original seven dates. It adds no new astrometry and makes no claim about object size or discovery status.
