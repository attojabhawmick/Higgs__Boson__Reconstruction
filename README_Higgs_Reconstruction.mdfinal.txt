# Higgs Boson Reconstruction in the Diphoton Channel (H → γγ)

## Project overview

This project studies the reconstruction of a Higgs-boson candidate using
the diphoton decay channel, H → γγ, with the ATLAS 13 TeV Open Data. The
analysis selects photon candidates, combines photon pairs, and examines
the resulting diphoton invariant-mass distribution.

This is an educational data-analysis project. It is not an official
ATLAS measurement and does not claim a new discovery.

## Repository contents

-   `Higgs_Reconstruction.ipynb` --- the Python analysis notebook
    exported from Google Colab.
-   `Initial_Approach_Revised.pdf` --- the three-page initial-approach
    document, including the cut-flow table and three analysis plots.
-   `Higgs_Technical_Report.pdf` --- the technical report describing the
    analysis, results, checks, and limitations.
-   `Higgs_Presentation.pptx` --- slides summarising the project.
-   `requirements.txt` --- Python package dependencies used by the
    notebook.
-   `results/plots/` --- plots used in the project documentation.

## Dataset and documentation

The analysis uses the ATLAS Open Data 13 TeV diphoton dataset:

-   Dataset record: https://opendata.cern.ch/record/atlas-15006
-   ATLAS Open Data notebook documentation:
    https://atlas-open-data-docs.github.io/WoW/13tevdocjupyternotebooks/

The ROOT data files are distributed through the official dataset source
and are not stored in this repository.

## Analysis workflow

The notebook carries out the following stages:

1.  Imports the Python libraries used for data handling, numerical
    calculations, fitting, and plotting.
2.  Reads the relevant ATLAS ROOT data and inspects the available event
    branches.
3.  Applies photon identification, transverse-momentum, pseudorapidity,
    and isolation selections.
4.  Applies the diphoton trigger and event-level selection requirements.
5.  Reconstructs the diphoton invariant mass from the selected photon
    pairs.
6.  Combines the selected data periods and produces the invariant-mass
    distribution.
7.  Studies the background description and simulated signal
    contribution, then performs additional uncertainty, robustness, and
    residual checks.

The notebook contains the implementation and computational outputs. The
reports and presentation summarise selected results from that analysis.

## Reproducing the analysis

The notebook is designed to run in Google Colab or a compatible Jupyter
environment.

1.  Install the packages listed in `requirements.txt`.
2.  Obtain the required ROOT files from the official ATLAS Open Data
    record.
3.  Make the data files available at the locations expected by the
    notebook, adjusting file paths if necessary.
4.  Run the notebook cells in order.

The ROOT files are not included because of their size and should be
obtained from the official source. Results may depend on the exact input
files, software versions, and analysis configuration.

## Selection and result notes

The analysis applies photon identification and kinematic/isolation
requirements before reconstructing the diphoton invariant mass. The
notebook reports a final selected-event count of 76,483 for the combined
periods A--D.

The estimated excess is sensitive to the chosen background model and
selection thresholds. A simple excess-to-uncertainty ratio is not, by
itself, a formal discovery significance. These limitations are discussed
in the technical report.

## Acknowledgements

The project uses publicly available ATLAS Open Data and its accompanying
educational documentation. AI tools assisted with editing and
organisation of some project documentation; the analysis author is
responsible for the code, interpretation, and final submitted work.
