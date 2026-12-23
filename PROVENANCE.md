# Provenance of the PPD files

The original files were taken, unmodified, from HP's open-source HPLIP package.

| | |
|---|---|
| Project | HPLIP (HP Linux Imaging and Printing) |
| Project page | https://developers.hp.com/hp-linux-imaging-and-printing |
| Release | 3.26.10 |
| Package URL | https://downloads.sourceforge.net/project/hplip/hplip/3.26.10/hplip-3.26.10.tar.gz |
| Accessed | 2026-12-23 |
| Path in package | `hplip-3.26.10/prnt/ps/hp-laserjet_<model>-ps.ppd.gz` (decompressed with gunzip) |
| License | MIT, stated in the header of each file |

## SHA-256 checksums

| File | SHA-256 |
|---|---|
| `hplip-3.26.10.tar.gz` | `55ddf24e22d3050bbbfd95ffd797c20f83d6e962bb40157b3e07a35d9e5eec45` |
| `hp-laserjet_4200-ps.ppd.gz` | `dd0a6fed857b358de2d343f67efcc72f93d12246b2b5834efe3434aec0a78034` |
| `hp-laserjet_4200-ps.ppd` (original) | `3888570012890f5e854c547ce73b6f4687e3a0a520397ab901ea465e7ca571b7` |
| `hp-laserjet_4240-ps.ppd.gz` | `a3fd7c7d5e4ace27565de76cc6ed211efaaf47751f26e34e852175e935e95a1b` |
| `hp-laserjet_4240-ps.ppd` (original) | `a7cfece1c53e04282c80da9ebdde7e8e8c51e536b123ed2dd19a01ba6f861b3c` |
| `hp-laserjet_4250-ps.ppd.gz` | `c1c00cb1a85127fff2217a6da6486cc5c6ab05b6bc335043e1c2d1c9034baca6` |
| `hp-laserjet_4250-ps.ppd` (original) | `f2803998fbdd65b621835bc4b82125e8d1e443d15e29234ad4cfca7274daf4b1` |
| `hp-laserjet_4300-ps.ppd.gz` | `75f975c82ed5db5775249317738187a4bed0aa6ce3c9d18a47c009c99c1dbef1` |
| `hp-laserjet_4300-ps.ppd` (original) | `04da46400e658bd6bf66d20bb6ea10c2b039278cc2302bd8f274a20b1d6d6ff2` |
| `hp-laserjet_4350-ps.ppd.gz` | `cc69ffaccc9898faf506bf5bb17dc1553699b6a50197c7d294d144d8cec1279f` |
| `hp-laserjet_4350-ps.ppd` (original) | `86b454aa9c87bc1ccf1aef4c5184b8b72ed3d1207af155921741fe172eb744af` |

Each original was committed to this repository before any changes were made, so
the full set of changes can be seen with, for example,
`git log -p hp-laserjet_4350-ps.ppd`.
