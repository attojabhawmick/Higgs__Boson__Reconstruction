# Higgs Boson Reconstruction (H → γγ)

Educational analysis using ATLAS 13 TeV Open Data.

## Contents
- `Higgs_Reconstruction.ipynb`: upload the original editable Colab notebook here.
- `Higgs_Technical_Report.pdf`: 5-page technical report based on notebook outputs.
- `Higgs_Presentation.pptx`: 7-slide project presentation.
- `results/plots/`: plots extracted from the Colab notebook PDF for documentation.
- `requirements.txt`: Python packages used by the analysis.

## Dataset
ATLAS Open Data, 13 TeV Gamma-Gamma educational dataset:
https://opendata.cern.ch/record/atlas-15006

ATLAS Open Data notebook documentation:
https://atlas-open-data-docs.github.io/WoW/13tevdocjupyternotebooks/

## Analysis summary
The notebook combines data periods A–D and reports 76,483 selected events. It applies tight photon identification, pT, eta acceptance and isolation selections, reconstructs the diphoton invariant mass, fits exponential and power-law sideband backgrounds, overlays simulated ggH/VBF signal, and performs uncertainty, robustness and residual/pull checks.

## Reproducibility
1. Upload the original `.ipynb` file exported from Google Colab into this repository root.
2. Obtain the ROOT data files from the dataset source and follow the notebook's data-path instructions.
3. Install dependencies with `pip install -r requirements.txt`.
4. Open the notebook in Google Colab or Jupyter and run cells in order.
5. Confirm the event counts and plots reproduce the report.

Do not upload multi-gigabyte ROOT datasets to the repository. Link to the official dataset and document the required file paths instead.

## Important interpretation note
The estimated excess depends strongly on the background model and photon pT threshold. The notebook's simple excess/uncertainty ratio is not a formal discovery significance. This is an educational reconstruction exercise, not a new ATLAS measurement or discovery claim.

## AI assistance
AI tools assisted with organising and editing the report and presentation. The project author is responsible for understanding, checking and defending all analysis methods, code and outputs.
