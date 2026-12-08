# Cross-script offensive-language detection in Moroccan Darija

This repository contains the code and experimental materials for a study of offensive-language detection in Moroccan Darija written in Arabic script and Latin script (Arabizi).

The study examines how changes in script affect classification performance and prediction consistency. It compares character n-gram logistic regression with XLM-R and explores paired training and consistency objectives. The evaluation considers both agreement across scripts and classification correctness.

## Repository contents

- **Notebooks:** original experiments and the supervised extension.
- **Source code:** training, evaluation, and analysis scripts.
- **Results:** saved predictions, performance metrics, and statistical comparisons.
- **Supporting materials:** experimental protocols, annotation records, and language-audit documentation.

The main project files are under `Darija/`. Results and supporting materials are under `Darija/darold_outputs/`, with separate folders for the original experiments, extension results, and extension materials.

## Getting started

Start with `darold_experiments_corrected.ipynb` for the original experiments and `darija_supervised_extension_files.ipynb` for the extension. Adjust dataset and output paths to your environment before running them. Additional workflow details are provided in the extension materials.
