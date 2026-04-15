# AlphaFold-Based Protein Structure Prediction and Validation

## Overview
The goal of this project is to predict the three-dimensional structure of the p53 protein and validate the accuracy of the prediction against experimental data. p53 is a critical tumor suppressor protein, often referred to as the guardian of the genome, as it regulates cell cycle progression and apoptosis to prevent oncogenesis.

## Workflow
The project follows a standardized bioinformatics pipeline:
Sequence Retrieval → AlphaFold Prediction → Experimental Structure Retrieval → Structural Alignment → Validation and Analysis.

## Data Sources
*   **UniProt**: Used to retrieve the primary amino acid sequence for human p53 (P04637).
*   **Protein Data Bank (PDB)**: The experimental structure used for validation was retrieved from the PDB (ID: 1TUP).

## Structure Prediction
Structure prediction was conducted using AlphaFold2 via the ColabFold implementation. The model was generated using default parameters to produce a ranked set of predicted structures. The top-ranked model (Rank 1) was exported as a PDB file for subsequent alignment.

## Experimental Structure
The experimental reference structure (PDB ID: 1TUP) is a human p53 tumor suppressor DNA-binding domain. It was determined via X-ray crystallography at a resolution of 2.2 Å. It is important to note that this structure represents a specific functional domain rather than the full-length protein.

## Structural Validation
Structural alignment between the AlphaFold prediction and the experimental crystal structure was performed using TM-align. This tool produces scores that quantify the similarity between the two 3D models.

*   **RMSD**: 0.93 Å
*   **TM-score**: 0.98 (normalized by reference length)

## Results and Interpretation
The low Root Mean Square Deviation (RMSD) of 0.93 Å indicates high local structural similarity between the predicted and experimental models. A TM-score > 0.5 generally indicates that the proteins share the same fold, while a score of 0.98 signifies near-perfect structural alignment. Differences observed are primarily located in flexible loops and terminal regions, which are known to be intrinsically disordered in the full-length p53 protein.

## Visualizations

![Structural Alignment](results/p53_alignment_viz.png)

*Comparison of predicted and experimental structures.*

### Confidence Metrics
The following plots provide internal validation of the AlphaFold prediction model:

![pLDDT Plot](results/p53_plddt.png)
*Predicted Local Distance Difference Test (pLDDT) per residue.*

![PAE Plot](results/p53_pae.png)
*Predicted Aligned Error (PAE) matrix.*

## Limitations
*   **Domain Mismatch**: The experimental structure (1TUP) covers only the DNA-binding domain, whereas the AlphaFold prediction may involve longer sequence fragments.
*   **Intrinsically Disordered Regions**: p53 contains significant disordered segments that cannot be accurately represented by a single static structure.
*   **Static Modeling**: This analysis does not involve molecular dynamics simulations to account for protein flexibility in a solvent environment.

## Conclusion
The results demonstrate the high reliability of AlphaFold for predicting the core structural domains of complex proteins like p53. The sub-angstrom RMSD confirms that AI-driven modeling is a robust alternative for structural analysis when high-resolution experimental data is unavailable.

## Reproducibility
This project was implemented using a structured workflow involving Linux terminal commands and Jupyter notebooks to ensure full reproducibility. All steps from sequence retrieval to structural comparison are documented in the following directory structure:

*   data/sequences/p53.fasta
*   data/predicted_structures/p53_predicted.pdb
*   data/experimental_structures/p53_experimental.pdb
*   results/
*   notebooks/

---
Created for the Protein Structure Validation Workshop 2026.
