# Robust Diffusion-Based Anomaly Detection under Extreme Percentile Thresholding for Network Traffic Time-Series Data

[![GitHub Repository](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/ghuhn/Time-series-Anomaly-Detection-using-CESNET-Timeseries24.git)

**Dataset Notice:** The complete **[CESNET TimeSeries24 dataset](https://zenodo.org/records/13382427)** utilized in this project is approximately **45 GB** in size and therefore cannot be attached to this repository. The dataset offers immense value for network security research, featuring high-quality, multivariate time-series data of network traffic. It accurately captures complex intrusion patterns and realistic extreme class imbalances, making it an excellent benchmark for evaluating anomaly detection models under real-world, heavy-tail distribution conditions.

## 🔷 One-Line Summary
A diffusion-based anomaly detection system was developed and evaluated for robustness under extreme percentile thresholds to simulate rare-event detection in network traffic data.

## 📁 Repository Structure
```
.
├── notebooks/
│   ├── main_pipeline.ipynb                 # Full end-to-end pipeline of the project (Final selected training)
│   └── exploratory/
│       └── bigger_subset_exploratory.ipynb # Pipeline tested on a much larger dataset subset
├── models/
│   ├── final_models/                       # Final selected diffusion models for the main pipeline
│   └── exploratory_models/                 # Models trained on the larger subset
├── results/
│   ├── final_scores/                       # (Ignored by Git) Raw anomaly scores for final model
│   └── phase1_quantitative_results.csv     # Quantitative evaluation metrics
├── images/
│   ├── main_pipeline_images/               # Plots and figures for the main pipeline
│   └── exploratory_images/                 # Plots and figures for the larger subset testing
└── data/                                   # (Ignored by Git) Contains large raw and intermediate datasets
```

**Note on Exploratory Folders:** 
The `exploratory` folders do *not* imply that we were exploring different pipeline methodologies. Instead, they contain the code, models, and images derived from running the exact same pipeline on a **bigger subset** of the entire CESNET dataset. We experimented with different subset sizes, but the larger dataset experiments did not work out optimally—they required a significantly higher number of epochs and computational power to converge correctly compared to the main pipeline subset.

## 🔷 Problem Statement
Modern network systems generate large-scale multivariate time-series traffic data. Detecting anomalies (intrusions, attacks, misuse) is critical but challenging due to:
- Extreme class imbalance (anomalies are very rare)
- High-dimensional correlated features
- Anomalies occurring in the extreme upper tail of score distributions
- High sensitivity to threshold selection

Traditional approaches mostly use fixed thresholds and rarely evaluate robustness under extreme rare-event conditions.

## 🔷 Objective
The goal of this project is to build a diffusion-based anomaly detection framework and compare three model variants:
1. **Baseline Model**
2. **Adaptive Model**
3. **Smooth-Adaptive Model**

We perform an anomaly detection study using purely percentile-based thresholds (99.5, 99.7, 99.9 percentiles) to evaluate model robustness under extreme anomaly rarity. Performance is analyzed using ROC-AUC, Precision, Recall, and F1-score metrics.

## 🔷 Dataset & Preprocessing
- **Dataset**: *CESNET TimeSeries24* (Multivariate network traffic time-series data)
- **Segmentation**: Sliding window of **192 time steps** converts the time-series into 6,840,540 training/testing samples.

## 🔷 Core Pipeline
1. **Network Traffic Data**
2. **Sliding Window (192)**
3. **Diffusion Model Scoring** (Assigns anomaly score μ)
4. **Percentile Thresholding** (99.5 / 99.7 / 99.9)  *(Anomaly if μ > threshold)*
5. **Predictions & Evaluation**

## 🔷 Key Results
- The **Smooth-Adaptive** model proved to be the best and most robust architecture.
- **ROC-AUC** ≈ 0.98–1.00 at standard percentiles.
- **ROC-AUC** remains > 0.95 even at the extreme 99.9 percentile.
- Precision correctly drops at extreme thresholds due to rarity, but **Recall and ROC-AUC remain strong**, proving the model's high capability to discriminate normal traffic from attacks without degrading.

## 🔷 Novelty
This project introduces a robust percentile-based anomaly evaluation methodology testing algorithms specifically under **extreme, real-world heavy-tail distribution conditions**, advancing beyond fixed-threshold legacy constraints.

---
**Keywords:** Diffusion Models, Anomaly Detection, Time-Series, Network Traffic, Sliding Window, Percentile Thresholding, ROC-AUC, Class Imbalance, Rare Event Detection
