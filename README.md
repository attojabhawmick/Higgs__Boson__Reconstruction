# Higgs Boson Reconstruction Using ATLAS Open Data

## Project Overview

This project explores the reconstruction of the Higgs boson through its diphoton decay channel (H → γγ) using publicly available ATLAS 13 TeV collision data.

The analysis focuses on identifying photon candidates, applying selection criteria, reconstructing the diphoton invariant mass, modelling the background distribution and studying the possible signal contribution near the Higgs boson mass region.

## Objectives

- Explore and analyse ATLAS 13 TeV Open Data.
- Apply photon identification and selection criteria.
- Reconstruct the diphoton invariant-mass distribution.
- Study background distributions using mathematical models.
- Compare observed data with simulated Higgs signal samples.
- Perform exploratory and robustness studies.

## Dataset

The project uses the ATLAS diphoton dataset:

https://opendata.cern.ch/record/atlas-15006

Data periods A, B, C and D are included in the analysis.

## Tools and Technologies

- Python
- Google Colab
- Uproot
- Awkward Array
- NumPy
- SciPy
- Matplotlib
- ROOT data format

## Methodology

The analysis follows these stages:

1. Importing the required Python libraries.
2. Accessing ATLAS ROOT data.
3. Inspecting data branches and validating variables.
4. Applying photon identification and kinematic selection.
5. Applying isolation requirements.
6. Reconstructing diphoton invariant mass.
7. Combining data from different periods.
8. Modelling the background distribution.
9. Comparing data with simulated Higgs signal samples.
10. Performing robustness and residual analyses.

## Preliminary Results

The analysis selected 76,483 events in the diphoton invariant-mass range of 105–160 GeV.

Two background parameterisations, exponential and power-law functions, were investigated. Their comparison demonstrates the importance of background modelling when estimating a possible signal contribution.

The analysis is educational and exploratory. It does not constitute an official ATLAS measurement or establish a Higgs boson discovery.

## Repository Contents

- `README.md` – Project documentation.
- `*.ipynb` – Google Colab/Jupyter analysis notebook.
- `*.pdf` – Technical report and project documentation.
- `*.pptx` – Project presentation.

## References

1. CERN Open Data: https://opendata.cern.ch/
2. ATLAS Open Data Documentation: https://atlas-open-data-docs.github.io/WoW/13tevdocjupyternotebooks/
3. ATLAS Experiment: https://atlas.cern/
   

##Result summary
Quantity	                                Result
Selected diphoton events	                76,483
Observed events in 120–130 GeV	          15,509
Power-law background prediction	          15,171.49
Excess over power-law background	        337.51
Exponential background prediction	        15,669.80
Excess over exponential background        −160.80
Simulated signal yield in 120–130 GeV	    365.15
Weighted reconstructed signal mass	      124.96 GeV
Important interpretation:
The estimated excess depends on the chosen background parameterisation. The difference between the exponential and power-law predictions is larger than the nominal excess obtained with the power-law model. Therefore, the observed excess should be interpreted cautiously and does not establish a Higgs boson discovery. 

## Acknowledgements

This project uses publicly available ATLAS Open Data and educational resources provided by CERN and the ATLAS Collaboration.

---

**Project:** Higgs Boson Reconstruction  
**Channel:** H → γγ  
**Collision energy:** 13 TeV
