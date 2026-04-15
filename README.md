# AlphaFold Structure Validation: The p53 Case Study

![Project Cover](./results/figures/p53_alignment_viz.png)
## 🧬 Overview
This project is a high-precision bioinformatics study validating **AlphaFold2** predicted structures against experimental **X-ray crystallography** data. Focusing on the human **p53 tumor suppressor** ("The Guardian of the Genome"), we demonstrate that AI-driven structural predictions can achieve sub-angstrom accuracy (RMSD < 1.0 Å) for well-defined functional domains.

---

## 🚀 Key Discovery: 0.93 Å RMSD
The most significant result of this project is the near-perfect alignment between the AlphaFold prediction and the experimental **1TUP** crystal structure.


- **Predicted**: AlphaFold2 (via ColabFold)
- **Experimental**: X-ray Crystallography (PDB: 1TUP)
- **Structural Similarity**: **0.93 \u00c5 RMSD** over 195 residues.
- **Interpretation**: The AI model is virtually indistinguishable from the experimental "truth" in the core DNA-binding domain.

---

## 🛠️ Project Pipeline
The workflow is divided into four structured stages, each documented in a dedicated Jupyter notebook:

1.  **[Sequence Retrieval](file:///home/clawncore/FP/alphafold-structure-validation/notebooks/01_sequence_retrieval.ipynb)**
    *   Sourcing verified p53 amino acid sequences from UniProt (P04637).
2.  **[Structure Prediction](file:///home/clawncore/FP/alphafold-structure-validation/notebooks/02_structure_prediction.ipynb)**
    *   3D modeling using ColabFold and analysis of confidence metrics (pLDDT & PAE).
3.  **[Structure Comparison](file:///home/clawncore/FP/alphafold-structure-validation/notebooks/03_structure_comparison.ipynb)**
    *   Superposition and RMSD calculation using **TM-align**.
4.  **[Final Analysis](file:///home/clawncore/FP/alphafold-structure-validation/notebooks/04_analysis.ipynb)**
    *   A deep dive into the scientific implications and discovery of intrinsically disordered regions (IDRs).

---

## 📂 Project Structure
```text
alphafold-structure-validation/
\u251c\u2500\u2500 data/
\u2502   \u251c\u2500\u2500 sequences/                # Raw FASTA sequences
\u2502   \u251c\u2500\u2500 experimental_structures/  # PDB files from RCSB (1TUP)
\u2502   \u2514\u2500\u2500 predicted_structures/     # AlphaFold models (Rank 1)
\u251c\u2500\u2500 notebooks/               # Step-by-step documentation
\u251c\u2500\u2500 results/
\u2502   \u251c\u2500\u2500 figures/                  # Confidence plots & renders
\u2502   \u2514\u2500\u2500 metrics/                  # Alignment reports & logs
\u2514\u2500\u2500 scripts/                 # Local TM-align binary & helpers
```

---

## 🔬 Scientific Context
p53 is arguably the most famous protein in molecular biology. Mutations in this protein are found in over 50% of human cancers. By validating AlphaFold's performance on such a critical molecule, we demonstrate the reliability of AI-modeled structures for drug discovery and functional genomics.

---

> [!TIP]
> **Getting Started**: Open `notebooks/01_sequence_retrieval.ipynb` to begin the walkthrough of the discovery process.
