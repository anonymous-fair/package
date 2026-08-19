# FairLearner

This repository provides the replication package for the research paper:

> **FairLearner: Enhancing Fairness–Performance Trade-off via Biased Label Correction and Counterfactual Decision Refinement in Machine Learning Software**

FairLearner is a hybrid bias mitigation approach that combines **pre-processing** and **post-processing** techniques to mitigate bias in machine learning (ML) software. The pre-processing stage identifies and corrects potentially biased labels in the training data, while the post-processing stage refines model predictions using counterfactual reasoning and a confidence-based ensemble strategy.

The replication package contains the source code and resources required to reproduce the experiments and results reported in the paper.

---

## Replication Package

The complete replication package, including the experimental code, is available at:

**[Download the FairLearner Replication Package](https://drive.google.com/drive/folders/1KFxGWAg9Yp25EOpKMM6ABpNIu2wM1rCR)**

The package is organized into experiment-specific folders. Each folder contains a `main.py` script that executes the corresponding experiment.

---

## Running the Experiments

### Step 1: Download the Package

Download the complete replication package using the link above and extract the contents locally.

### Step 2: Navigate to an Experiment Folder

Each experiment is organized in a separate folder. Navigate to the folder corresponding to the experiment you want to reproduce.

### Step 3: Run the Experiment

Run the `main.py` script:

```bash
python main.py
