# One orbit for eight Subaru tracklets

**Arius Desai** · AD-0022 · Proposed identification

I propose that eight Subaru tracklets trace one object. The 37 previously reported positions span 60.06 days from January 21 to March 22, 2017. The nominal fit gives a heliocentric distance of 21.00 au at the reference epoch and a radial RMS residual of 0.208 arcseconds.

[Scientific note](AD-0022.pdf) · [Original reports](evidence/original.obs) · [Astrometry](evidence/astrometry.csv) · [Orbital elements](evidence/orbital-elements.csv) · [Methods](evidence/README.md)

| Station | Tracklet | UTC date | Reports |
|---|---|---|---:|
| T09 | H506629 | 2017-01-21 | 4 |
| T09 | H506643 | 2017-01-23 | 3 |
| T09 | H506520 | 2017-01-30 | 6 |
| T09 | H506621 | 2017-02-21 | 6 |
| T09 | H506589 | 2017-02-23 | 6 |
| T09 | H506550 | 2017-02-25 | 3 |
| T09 | H506537 | 2017-03-04 | 5 |
| T09 | H506650 | 2017-03-22 | 4 |

## How well does the orbit predict withheld nights?

When I refit the orbit with [one night omitted](evidence/omissions.csv), the largest prediction error on an omitted night was 0.487″. All 28 [paired-night tests](evidence/paired-omissions.csv) passed the 2″ threshold. These tests share measurements.

Two reports in H506621 have identical rounded coordinates and magnitude, 330.912 seconds apart. Their statistical independence is uncertain. [Removing both](evidence/duplicate-sensitivity.csv) left 35 positions on eight nights. With that smaller sample, 27 of 28 paired tests passed. Omitting both March nights gave a 2.029″ miss.

The nominal orbit is consistent with a Centaur. The measurements cover only one observing season. They cannot establish physical size or precise long-term predictions.

## Attribution and evidence

The Minor Planet Center acknowledged receipt of the proposed identification on 2026-12-30 UTC. The Subaru observing teams retain credit for the measurements. Arius Desai proposes the association and orbital reconstruction. AD-0022 is an author-assigned record identifier. The Minor Planet Center determines acceptance, official designation and discovery credit.

[Prior commitment](record.txt) · [Evidence archive](AD-0022-evidence.zip) · [Archive checksum](SHA256SUMS) · [File checksums](FILES.sha256) · [Release and timestamp evidence](https://github.com/stellanova-ai/minor-planet-discoveries/releases/tag/AD-0022-v2)

SHA-256 `d0d32516b7b883439dc1dd829b921ac29a2b0b93556f3bfcc3c9744fdcd86090`

Arius Desai asserts authorship of the proposed identification and orbital reconstruction. Arius Desai expressly reserves all claims to priority, discovery credit and eligibility to propose a name under the applicable MPC and IAU rules.
