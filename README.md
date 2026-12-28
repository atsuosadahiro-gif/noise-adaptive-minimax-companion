# When three states cease to suffice in noise-adaptive minimax recovery

Verification package v1.0.0 · Atsuo Sadahiro · [ORCID](https://orcid.org/0009-0007-0245-0426)

[Paper on Hexagon](https://hexagonmath.org/2612.10152v1) · [Release files](https://github.com/atsuosadahiro-gif/noise-adaptive-minimax-companion/releases/tag/v1.0.0)

Download `QSPACE-UNIVERSAL-P2-v1.0.0.zip` from the release and extract it. The package contains the submitted TeX source, ancillary programs, reference material and a replay log.

## Reproduce the checks

Use Python 3.12.16 with python-flint 0.9.0. Run from the extracted directory with assertions enabled.

```sh
python3 -B anc/replay.py --flint
```

The replay verifies the supplied intermediate tables and certificates. The optional FLINT checks cover the Taylor lift and leading products. Full elimination and factor generation are outside this package.

## License

Atsuo Sadahiro, 2026. [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).
