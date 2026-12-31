# When three states cease to suffice in noise-adaptive minimax recovery

Verification package 2.0.0 · Atsuo Sadahiro · [ORCID](https://orcid.org/0009-0007-0245-0426) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

[Paper on Hexagon](https://hexagonmath.org/2612.10152v2)

Download all seven parts (00–06) into one directory. Reassemble the ZIP and check its SHA-256 before extraction.

```sh
cat QSPACE-UNIVERSAL-P2-v2.0.0.zip.part0[0-6] > QSPACE-UNIVERSAL-P2-v2.0.0.zip
sha256sum QSPACE-UNIVERSAL-P2-v2.0.0.zip
```

Expected SHA-256: `23e4701540fe1180321ef7c874ed42364a27311fbdccde35b28b1b768ac1a5ec`.

Extract `QSPACE-UNIVERSAL-P2-v2.0.0.zip` into a fresh directory. From that directory, use Python 3 with assertions enabled.

```sh
sha256sum -c SHA256SUMS
python3 -B anc/replay.py --flint
(cd anc/ext && python3 -B verify41.py && python3 -B crosscheck41.py && python3 -B checkmath.py)
```

Install python-flint for the extended replay. Appendix F checks rely on supplied intervals and derivative bounds. Full elimination, factor generation and earlier search trees are outside this archive. The outer minimum comparison remains open.

The manuscript (main.tex) and ancillary files are byte-for-byte copies of entries in the submitted ZIP (SHA-256 `2d5cdec5fb881aed053691725d27d1fda0c48984034e17fb940904a3146ead1a`). The logs directory contains output from the release checks.

[Previous release](https://github.com/atsuosadahiro-gif/noise-adaptive-minimax-companion/releases/tag/v1.0.0) · [Zenodo 1.0.0](https://doi.org/10.5281/zenodo.25715626)
