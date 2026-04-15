# AlphaFold Protein Structure Validation

Can an Artificial Intelligence correctly predict the 3D shape of the most important protein in cancer research? This project takes a deep dive into that question by comparing state-of-the-art AI models against real-world experimental data.

## The Mission
Scientists have spent decades trying to "see" the shapes of proteins. Knowing the exact shape of a protein is the key to creating new medicines and understanding diseases. Traditionally, this required millions of dollars and massive X-ray machines. Now, Google's AlphaFold AI claims it can do this using just a computer. This project is a rigorous test to see if those AI models are actually accurate enough to trust.

## Our Case Study: The p53 Protein
We chose to focus on a protein called p53. In biology, it is famous as "The Guardian of the Genome." Its job is to detect damage in our DNA and stop cancer before it starts. 
- Over 50% of human cancers involve a broken p53 protein.
- Because it is so flexible and complex, it is a "final boss" for structural biology.
- If AlphaFold can predict p53 correctly, it can likely predict almost anything.

## The Experiment
We performed a "side-by-side" comparison:
1. Experimental Data: We took a verified 3D structure (ID: 1TUP) that was discovered using X-ray crystallography (the gold standard).
2. AI Data: We used AlphaFold to "guess" the shape of the same protein using only its amino acid sequence.
3. The Match: We used a high-performance C++ tool called TM-align to rotate and slide the two models on top of each other to see how well they fit.

## The Results: A Near-Perfect Match
The results were better than we expected. We measured the difference using a score called RMSD (Root Mean Square Deviation). 
- Our score: 0.93 Angstroms (Å).
- What it means: In biology, any score under 2.0 is Good, and any score under 1.0 is Excellent. 
- Conclusion: At 0.93 Å, the AI model is virtually identical to the real-life structure. The "guess" was as good as the experiment.

## The Technology: Python meets C++
To handle this complex project, we used two different languages that work together:
- Python: We used Python in Jupyter Notebooks to download data, organize sequences, and create the visual graphs you see in the results folder.
- C++: For the heavy mathematical lifting (aligning thousands of 3D atoms), we used a tool written in C++. This is because C++ is significantly faster for complex geometry calculations.

## Step-by-Step Guide
The project is organized into four logical steps. Each step has its own notebook that explains exactly what is happening:
1. Retrieval: Sourcing the p53 sequence from international databases.
2. Prediction: Running the AI and checking its own "confidence" scores.
3. Comparison: Using the C++ tool to calculate the 0.93 Å match.
4. Analysis: Interpreting the results and finding the flexible regions that the AI couldn't predict.

## Folder Organization
- data: The raw ingredients (FASTA sequences and PDB coordinate files).
- notebooks: The step-by-step tutorial and analysis records.
- results: The final output (plots, reports, and 3D alignment images).
- scripts: The technical engine (TM-align C++ source code and binary).

## How to Get Started
To explore the project, simply go into the notebooks folder and open 01_sequence_retrieval.ipynb. Each notebook is designed to lead into the next one, so you can follow the entire scientific journey from start to finish.

---
Created for the Protein Structure Validation Workshop 2026.
