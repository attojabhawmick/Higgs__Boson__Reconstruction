# Higgs Boson Reconstruction Using ATLAS Open Data

## 1. Project Overview

This project investigates the reconstruction of the Higgs boson through its diphoton decay channel (H → γγ), using publicly available ATLAS 13 TeV collision data.

The analysis focuses on photon identification and selection, diphoton invariant-mass reconstruction, background modelling, simulated signal comparison, statistical interpretation and robustness studies.

## 2. Project Objectives

- Explore and analyse ATLAS 13 TeV Open Data.
- Apply photon identification and kinematic selection criteria.
- Reconstruct the diphoton invariant-mass distribution.
- Study the background using mathematical models.
- Compare observed data with simulated Higgs signal samples.
- Evaluate statistical uncertainties and selection robustness.

## 3. Dataset

The project uses the ATLAS diphoton dataset:

https://opendata.cern.ch/record/atlas-15006

Data periods A, B, C and D are included in the analysis.

The analysis also uses simulated Higgs signal samples corresponding to gluon-gluon fusion (ggH) and vector-boson fusion (VBF) production.

The ROOT data files are accessed separately and are not included in this repository.

## 4. Tools and Technologies

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- SciPy
- Uproot
- Awkward Array
- ROOT data format

## 5. Methodology

The analysis follows these stages:

1. Import the required Python libraries.
2. Access and inspect the ATLAS ROOT data.
3. Validate the relevant data branches and variables.
4. Apply photon identification and kinematic selection.
5. Apply photon isolation requirements.
6. Reconstruct the diphoton invariant mass.
7. Combine selected data from periods A, B, C and D.
8. Construct the diphoton invariant-mass spectrum.
9. Fit and compare exponential and power-law background models.
10. Analyse simulated Higgs signal samples.
11. Compare data with the expected simulated signal contribution.
12. Perform statistical, residual and robustness studies.

The diphoton invariant mass is calculated using:

\[
m_{\gamma\gamma} =
\sqrt{2p_{T1}p_{T2}
[\cosh(\eta_1-\eta_2)-\cos(\phi_1-\phi_2)]}
\]

## 6. Main Results

The final event selection produced 76,483 diphoton events in the invariant-mass range of 105–160 GeV.

The principal results include:

| Quantity | Result |
|---|---:|
| Selected diphoton events | 76,483 |
| Observed events in 120–130 GeV | 15,509 |
| Power-law background prediction | 15,171.49 |
| Excess over power-law background | 337.51 |
| Exponential background prediction | 15,669.80 |
| Excess over exponential background | −160.80 |
| Simulated signal yield in 120–130 GeV | 365.15 |
| Weighted reconstructed signal mass | 124.96 GeV |
| Weighted reconstructed mass spread | 2.10 GeV |

The analysis investigates two background parameterisations: exponential and power-law functions.

The estimated excess depends on the selected background model. The difference between the two background predictions is larger than the nominal excess obtained using the power-law model. This demonstrates the importance of background modelling and motivates a cautious interpretation.

## 7. Statistical Interpretation and Limitations

The nominal excess-to-uncertainty ratio obtained using the power-law background model is approximately 2.43.

This is a preliminary diagnostic quantity and is not a formal Higgs boson discovery significance.

The analysis is educational and exploratory. It does not constitute an official ATLAS measurement and does not establish a Higgs boson discovery.

The weighted standard deviation of the reconstructed simulated signal mass distribution describes its spread after selection and detector-related effects represented in the simulation. It is not the intrinsic Higgs boson decay width.

## 8. Reproducibility and Execution Instructions

The analysis is implemented in a Jupyter notebook and can be executed using Google Colab.

### Requirements

The following Python libraries are required:

- NumPy
- Pandas
- Matplotlib
- SciPy
- Uproot
- Awkward Array

### Steps to Run the Analysis

1. Open the analysis notebook, `Copy_of_01_Introduction_and_Setup.ipynb`, from this repository.
2. Open it in Google Colab.
3. Select a Python 3 runtime.
4. Install the required libraries using:

```python
!pip install numpy pandas matplotlib scipy uproot awkward
```

5. Execute the notebook cells sequentially, starting from the beginning.
6. Follow the data-access instructions in the notebook to obtain the required ATLAS ROOT files.
7. Run the selection, invariant-mass reconstruction, background fitting, simulated signal comparison and statistical analysis sections.

### Data Availability

The ATLAS ROOT data files are not stored directly in this GitHub repository. They must be accessed separately using the dataset references and data-loading instructions provided in the notebook.

### Reproducibility Note

The notebook contains the analysis workflow, selection criteria, calculations, plots and statistical studies. The results may depend on the dataset files, event selections, software environment and background-model assumptions.

## 9. Repository Contents

- `Copy_of_01_Introduction_and_Setup.ipynb` — Main analysis notebook.
- `Higgs Boson Reconstruction Technical Report final.pdf` — Technical report.
- `Background Model Comparison final.pdf` — Comparison of background models.
- `Initial_Approach_final.pdf` — Initial project methodology.
- `Higgs_Presentation_Revised.pptx` — Project presentation.
- `requirements.txt` — Python dependencies.

## 10. References

1. CERN Open Data: https://opendata.cern.ch/
2. ATLAS Open Data Documentation: https://atlas-open-data-docs.github.io/WoW/13tevdocjupyternotebooks/
3. ATLAS Experiment: https://atlas.cern/

## 11. Acknowledgements

This project uses publicly available ATLAS Open Data and educational resources provided by CERN and the ATLAS Collaboration.
