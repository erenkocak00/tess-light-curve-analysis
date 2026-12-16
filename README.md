# WASP-18 b — TESS Light Curve Analysis

## Overview

An undergraduate astronomy portfolio project focused on
exoplanet transit analysis using publicly available NASA
TESS photometric observations.

## Tools and Libraries

- Python
- Lightkurve
- NumPy
- Pandas
- Matplotlib
- Astropy
- Jupyter Notebook

## Results

| Parameter | Sector 02 | Sector 03 | Reference |
|---|---:|---:|---:|
| Orbital period (days) | 0.941531 | 0.941657 | 0.941453 |
| Transit duration (hours) | 1.872 | 1.872 | 2.179 |
| Transit depth (%) | 1.0114 | 1.0003 | 0.9333 |
| Period deviation (seconds) | 6.81 | 17.63 | — |

The estimated planetary radius from Sector 02 is
approximately 1.29 Jupiter radii.

## Installation

Install the required Python libraries using:
Tested environment: Python 3.13.17 on macOS.

`pip install -r requirements.txt`

Open the notebook in VS Code with the Jupyter extension.

## Limitations

Transit parameters were estimated using a simplified
BLS model. Formal measurement uncertainties were not
calculated.
Approximately 30% of Sector 03 cadences were excluded
by the quality mask during data retrieval.

## References

- [NASA TESS](https://science.nasa.gov/mission/tess/)
- [MAST](https://mast.stsci.edu/)
- [Lightkurve](https://docs.lightkurve.org/)
- [Nediyedath et al. (2026)](https://doi.org/10.3847/1538-3881/ae75e8)
- [Exo.MAST — WASP-18 b](https://exo.mast.stsci.edu/exomast_planet.html?planet=WASP18b)

## AI Assistance

This project was completed as a guided learning exercise
with ChatGPT assistance in coding, debugging, methodology,
scientific interpretation, and documentation.

## Author

Eren Koçak — Astronomy and Space Sciences Undergraduate
