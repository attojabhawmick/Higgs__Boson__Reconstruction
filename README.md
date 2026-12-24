# Higgs Boson Reconstruction Using ATLAS Open Data

## Project Overview

This project investigates the reconstruction of the Higgs boson through its diphoton decay channel (H → γγ), using publicly available ATLAS 13 TeV Open Data.

The analysis involves photon selection, diphoton invariant-mass reconstruction, background modelling, simulated signal comparison, statistical studies and robustness checks.

## Objectives

- Explore ATLAS collision data.
- Apply photon identification and selection criteria.
- Reconstruct the diphoton invariant-mass spectrum.
- Fit and compare background models.
- Study simulated Higgs signal samples.
- Evaluate statistical uncertainties and selection robustness.

## Dataset

The analysis uses ATLAS diphoton data from periods A, B, C and D.

Dataset: https://opendata.cern.ch/record/atlas-15006

The ROOT files are accessed through the analysis notebook and are not included in this repository.

## Methodology

1. Import and inspect the ROOT data.
2. Apply photon identification and kinematic selections.
3. Apply photon isolation requirements.
4. Reconstruct the diphoton invariant mass.
5. Combine the selected data periods.
6. Fit exponential and power-law background models.
7. Compare the observed spectrum with simulated Higgs signal samples.
8. Perform statistical and robustness studies.

## Main Results

- Selected diphoton events: 76,483.
- Observed events in the 120–130 GeV region: 15,509.
- Power-law background prediction: approximately 15,171.
- Nominal excess over the power-law background: approximately 338 events.
- Combined simulated signal yield in the 120–130 GeV region: approximately 365 events.
- Weighted reconstructed simulated signal mass: approximately 124.96 GeV.

The estimated excess is sensitive to the choice of background model. The results are therefore interpreted cautiously.

## Scientific Limitations

This is an educational and exploratory analysis. The nominal excess-to-uncertainty ratio is not a formal discovery significance. The project does not constitute an official ATLAS measurement or establish a Higgs boson discovery.

## Repository Contents

- `Higgs_Boson_Reconstruction.ipynb` — Main analysis notebook.
- `Higgs Boson Reconstruction Technical Report final.pdf` — Technical report.
- `Background Model Comparison final.pdf` — Background-model comparison.
- `Initial_Approach_final.pdf` — Initial project methodology.
- `Higgs_Presentation_Revised.pptx` — Project presentation.
- `requirements.txt` — Python dependencies.

## Software

Python, Google Colab, NumPy, Pandas, Matplotlib, SciPy, Uproot and Awkward Array.

## References

- CERN Open Data: https://opendata.cern.ch/
- ATLAS Open Data documentation: https://atlas-open-data-docs.github.io/WoW/13tevdocjupyternotebooks/
- ATLAS Experiment: https://atlas.cern/

## Acknowledgements

This project uses publicly available ATLAS Open Data and educational resources provided by CERN and the ATLAS Collaboration.
