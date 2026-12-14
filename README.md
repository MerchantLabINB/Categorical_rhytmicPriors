# Categorical Rhythmic Priors in Macaques

This repository contains the MATLAB code and data analysis pipeline for the study:  
**"Categorical rhythmic priors in macaques"** (Castillo-Almazán et al., 2025).

The codebase supports the investigation of rhythmic synchronization and categorical internal representations in Rhesus monkeys (*Macaca mulatta*), specifically focusing on their ability to generalize complex rhythms across varied tempi. All the code and datasets can be found in the next page: **https://doi.org/10.5281/zenodo.24958814**


## 📋 Table of Contents
- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Installation & Requirements](#installation--requirements)
- [Citation](#citation)
- [Contact](#contact)

## 🔬 Project Overview
Humans show a strong bias toward simple integer-ratio rhythms (e.g. 1:1, 1:2, 2:1). We tested whether rhesus monkeys (*Macaca mulatta*) synchronize to complex rhythms and using an **Iterated Reproduction** paradigm (similar to the "broken telephone game") showed comparable rhythmic categories. Four experiments are included: 

**ISTT** – isochronous synchronization tapping task | `Isochrony_DatasetAndCode/` | Monkeys M, D | Tapping in synchrony with a visual metronome, 16 inter-stimulus intervals (400–1150 ms, 50 ms steps). Asynchronies, Weber fraction, circular statistics | *Fig. 1b–d, Supp. Fig. 2*. 

**2iRT** – two-interval rhythm (synchronization) task | `2iRT/` | Monkeys M, D; humans | Three repetitions of a short-long or long-short rhythm; 52 target ratios (0.29–0.71, first interval/total duration) × 8 total durations (1000–1700 ms) | *Fig. 2c–f, Supp. Fig. 4b–d*.

**Full-range 2iRT** | `LargeRange/` | Monkey M | 54 uniformly distributed ratios (0.18–0.82), total duration 1600 ms, uncued metronome | *Supp. Fig. 5* .

**Iterated task** | `IteratedTask/` | Monkey M; humans (visual and auditory) | The produced rhythm becomes the next target (15 iterations per chain), amplifying internal biases and revealing rhythmic priors | *Fig. 3*.

Each task has its own folder and whithin each folder the corresponding dataset is contained (`Data\`)

NOTE: The analysis and the plot for each task are generally independent, except for the ISTT and finding peaks. 

## 🚀 Key Features
The MATLAB scripts included in the Zenodo repository perform the following:
* **Isochronous synchronization tapping task** `Corr_Plot_AllTrials_Isochrony.m` (set `mky = 'MM'` or `'MD'` depending on the monkey of interest)
Computes global mean asynchrony and Weber fraction, bootstrap CIs by interval, Pearson correlation of each measure with interval duration (bootstrap CI, 10,000 resamples, `rng(42)`).
* **Two-interval rhythm task (2iRT)** `Analysis_2iRST.m`
Computes global mean and bootstrap CI of the Weber fraction and asynchrony, and their correlation with total duration; explained variance (R²) of the **produced interval** and the **produced ratio** under three models: (1) mean per total duration, (2) mean per target ratio, (3) linear regression on the target (bootstrap, 10,000 resamples, `rng(42)`).
* **Full-range 2iRT** `Analysis_LargeRange.m`
Computes mean and bootstrap CI of WF and asynchrony, correlation with ratio, and explained variance of the produced ratio (models by serial order, by target ratio, and linear regression on target ratio).
* **Iterated Reproduction Analysis:** `JSD_Analysis4IT.m`
Evaluates convergence using **Jensen-Shannon divergence (JSD)**.
* **Categorical Analysis:** `FindPeaksAnalysis_and_plot.m`
Identifies peaks in rhythmic ratios and performs bootstrapping for 95% confidence intervals.
![exemple fig](FigGitHub.png)

*NOTE:* All datasets provided here are preprocessed from raw data on a trial-by-trial basis. In general, each row corresponds to a single trial result, pairing its experimental conditions (such as tempo, ratio, serial order...) with aggregated behavioral metrics.

## 💻 Installation & Requirements
- **Software:** MATLAB (Recommended version R2021a or later, `boxchart` and `exportgraphics` require R2020a or newer). For the analysis in the article, MATLAB R2025b was used.
- Statistics and Machine Learning Toolbox (`fitlm`, `ksdensity`, `datasample`) and Signal Processing Toolbox (`findpeaks`).
- Third-party toolboxes, bundled with their own licenses: [boundedline](https://github.com/kakearney/boundedline-pkg) (K. Kearney) and [CircStat](https://github.com/circstat/circstat-matlab) (P. Berens).

1. Download and unzip the repository from Zenodo (https://doi.org/10.5281/zenodo.24958814).
2. Set the paths (general helper functions are in the main folder, and each task has its own functions in its corresponding folder).
3. Choose the subject at the top of the script where indicated (`mky = 'MM'`, `'MD'` or `'Human'`; or `sbj = 1/2/3` in the iterated-task scripts).
4. Run the script section by section (`%%` cells) or as a whole.

## 📝 Citation
If you use the dataset or the code, please cite the original article:
Castillo-Almazán, A., Prado, L., Jacoby, N., & Merchant, H. (2025). Categorical rhythmic priors in macaques. bioRxiv. [https://www.biorxiv.org/content/10.64898/2025.12.29.696861v1]

## 📬 Contact
For any questions or queries about the project, please contact:
Hugo Merchant, hugomerchant@unam.mx

For any query on the code or dataset, please contact:
Ameyaltzin Castillo-A, ameyaltzin.ca@gmail.com
