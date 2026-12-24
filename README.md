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




## Reproducibility and Execution Instructions

The analysis is implemented in a Jupyter notebook and can be executed using Google Colab.

### Requirements

The project uses the following Python libraries:

- NumPy
- Pandas
- Matplotlib
- SciPy
- Uproot
- Awkward Array

### Steps to Run the Analysis

1. Open the analysis notebook (`Higgs__Boson__Reconstruction.ipynb`) from this GitHub repository.
2. Open the notebook in Google Colab.
3. Select a Python 3 runtime.
4. Install the required libraries by running the following command in a code cell:

```python
!pip install numpy pandas matplotlib scipy uproot awkward
```

5. Execute the notebook cells sequentially, starting from the first cell.
6. Follow the notebook's data-access instructions to obtain and load the required ATLAS ROOT files.
7. Run the data selection, invariant-mass reconstruction, background fitting, simulated signal comparison and statistical analysis sections.

### Data Availability

The ATLAS ROOT data files are not stored directly in this GitHub repository. They must be accessed separately using the dataset references and data-loading instructions provided in the notebook.

### Reproducibility Note

The notebook contains the analysis workflow, selection criteria, calculations, plots and statistical studies. Results may depend on the exact dataset files, event selections, software environment and background-model assumptions used during execution.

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
