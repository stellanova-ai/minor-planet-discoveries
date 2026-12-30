# Proposed January extension of SkyDex DT1

**Arius Desai** · AD-0023 · Proposed extension of SkyDex DT1

I propose extending SkyDex’s DT1 linkage with H504276 and H504287. These two Subaru tracklets add 16 previously reported observations from January 20, 22 and 26, 2020. The combined arc covers 76 observations on 12 nights from September 29, 2019 to January 26, 2020, spanning 118.91 days.

[Scientific note](AD-0023.pdf) · [Original reports](evidence/original.obs) · [Astrometry](evidence/astrometry.csv) · [Orbital elements](evidence/orbital-elements.csv) · [Methods](evidence/README.md)

| Station | Tracklet | UTC date | Reports |
|---|---|---|---:|
| T09 | H503790 | 2019-09-29 | 9 |
| T09 | H503708 | 2019-10-27 | 5 |
| T09 | H503700 | 2019-10-31 | 8 |
| T09 | H503715 | 2019-11-01 | 6 |
| T09 | H503736 | 2019-11-27 | 6 |
| T09 | H503742 | 2019-11-29 | 5 |
| T09 | H503749 | 2019-12-04 | 9 |
| T09 | H503755 | 2019-12-22 | 6 |
| T09 | H503785 | 2019-12-28 | 6 |
| T09 | H504276 | 2020-01-20 | 4 |
| T09 | H504276 | 2020-01-22 | 6 |
| T09 | H504287 | 2020-01-26 | 6 |

## How well does the orbit predict withheld nights?

The orbit fitted to the 60 earlier observations [predicts the 16 January reports](evidence/january-predictions.csv) with a maximum error of 0.528″. All 12 [single-night tests](evidence/omissions.csv) and 66 [paired-night tests](evidence/paired-omissions.csv) passed a 2″ threshold. These retrospective tests share observations.

The combined fit gives a heliocentric distance of 40.78 au and a radial RMS residual of 0.217″. The 11 labels include H504276 once, covering two observing nights. Six pairs of distinct exposures have identical rounded positions. [Removing all 12 reports in those pairs](evidence/duplicate-sensitivity.csv) still gives 66 successful paired-night tests.

January’s r-band observations are about 0.9 magnitudes fainter than the pre-December baseline after correcting for distance. The cause remains uncertain. Exposure records were checked, but no independent image confirmation or second observing season is claimed. The single-season orbit does not establish physical size.

## Attribution and evidence

The Minor Planet Center acknowledged receipt of the proposed identification on 2026-12-30 UTC. Credit for the original 2019 linkage belongs to [SkyDex](https://skydex.org/sky-hunt-itf-links-2026-12). Its [DT1 catalog entry](https://github.com/WoshuaJolk/skydex/blob/main/findings/code/sky-hunt-itf-links-2026-12/catalog.csv#L120) records submission on December 23, 2026. Those [60 reports](https://github.com/WoshuaJolk/skydex/blob/main/findings/code/sky-hunt-itf-links-2026-12/itf_lines.txt#L2396) are unchanged. AD-0023 is a project identifier. No new astrometry was submitted.

[Prior commitment](record.txt) · [Evidence archive](AD-0023-evidence.zip) · [Archive checksum](SHA256SUMS) · [File checksums](FILES.sha256) · [Release and timestamp evidence](https://github.com/stellanova-ai/minor-planet-discoveries/releases/tag/AD-0023-v2)

SHA-256 `d867d004e0c83a82acf49918860ad8d60b315c76545f984d9d77fef223e20c31`

SkyDex proposed DT1 using the original nine Subaru tracklets. Arius Desai proposes adding H504276 and H504287 and takes responsibility for this extension and orbital reconstruction. The original observing teams retain credit for the measurements. The Minor Planet Center determines acceptance, designation and discovery credit.
