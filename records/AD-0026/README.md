# Five nights of Subaru observations

**Arius Desai** · AD-0026 · Proposed identification

I propose that 25 previously reported Subaru observations belong to a single moving object. The 5 tracklets span 5 nights from 2017-01-02 to 2017-03-04 (61.04 days). The nominal fit gives a heliocentric distance of 48.99 au and a radial RMS residual of 0.210″.

[Scientific note](AD-0026.pdf) · [Original reports](evidence/original.obs) · [Astrometry](evidence/astrometry.csv) · [Orbital elements](evidence/orbital-elements.csv) · [Methods](evidence/README.md)

| Tracklet | Date UTC | Station | Observations |
|---|---|---|---:|
| H506543 | 2017-01-02 | T09 | 6 |
| H506533 | 2017-01-21 | T09 | 6 |
| H506519 | 2017-01-23 | T09 | 4 |
| H506584 | 2017-01-30 | T09 | 6 |
| H506640 | 2017-03-04 | T09 | 3 |

## How well does the orbit predict withheld dates?

The fit passed 4 of 5 [single-date tests](evidence/omissions.csv) and 6 of 10 [paired-date tests](evidence/paired-omissions.csv). The worst errors were 2.959″ and 7.554″, respectively. The 2″ threshold is an internal diagnostic. The tests share measurements.

Leaving out the first exposure on March 4 predicts it within 0.27 arcseconds from the other positions. All five incorrect time permutations failed the peak residual test.

One pair repeats a rounded direction. The last date alone is weakly constrained. Omitting it gives a 2.96 arcsecond miss. Some artificial 5 arcsecond shifts also fit. The nominal orbit is consistent with a trans-Neptunian object. Physical size has not been established.

## Attribution and evidence

The Minor Planet Center acknowledged receipt on 2026-12-30 UTC. The Subaru observers and measurers retain credit for the original reports. This proposal links existing reports and adds no new astrometry. The Minor Planet Center determines acceptance, designation and discovery credit.

[Prior commitment](record.txt) · [Evidence archive](AD-0026-evidence.zip) · [Archive checksum](SHA256SUMS) · [File checksums](FILES.sha256) · [Release and timestamp evidence](https://github.com/stellanova-ai/minor-planet-discoveries/releases/tag/AD-0026-v2)

SHA-256 `ef256c4b01eafe94591cae12180c5475f3d31adada06363e620fd395c44d27d6`

Arius Desai asserts authorship of the proposed identification and orbital reconstruction. Arius Desai expressly reserves all claims to priority, discovery credit and eligibility to propose a name under the applicable MPC and IAU rules.
