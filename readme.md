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

python main.py


## About the Datasets and Metrics

### Datasets

The evaluation of FairLearner is conducted on **9 publicly available datasets** covering diverse application domains, including criminal justice, finance, healthcare, education, income prediction, and banking. These datasets contain different types of protected attributes, including **sex, race, and age**, enabling evaluation of FairLearner across a diverse range of fairness-sensitive prediction tasks.

The study considers **13 prediction tasks** by pairing datasets with different protected attributes. For example, COMPAS is evaluated using both sex and race as protected attributes, while Adult is evaluated using sex and race. The complete list of datasets and their characteristics is provided in [Table 1](#table-1-overview-of-the-datasets-utilized-in-this-study).

### Evaluation Metrics

FairLearner is evaluated using both **fairness** and **predictive performance** metrics.

#### Fairness Metrics

The study employs four fairness metrics:

- **Average Odds Difference (AOD):** Measures the difference in the average of TPR and FPR between unprivileged and privileged groups.
- **Equal Opportunity Difference (EOD):** Measures the difference in true positive rates between unprivileged and privileged groups.
- **Statistical Parity Difference (SPD):** Measures the difference in the probability of receiving a favorable prediction between groups.
- **Flip Rate (FR):** Measures the proportion of instances for which the predicted label changes when the protected attribute is reversed.

For AOD, EOD, SPD, and FR, values closer to **0** indicate better fairness.

#### Predictive Performance Metrics

Four commonly used predictive performance metrics are considered:

- **Accuracy**
- **Recall**
- **Precision**
- **F1 Score**

For all predictive performance metrics, **higher values indicate better performance**.

The complete definitions and formulas of the fairness and predictive performance metrics are provided in [Table 2](#table-2-fairness-and-performance-metrics-used-in-this-study).
