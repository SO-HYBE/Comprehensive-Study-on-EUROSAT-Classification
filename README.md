# Comprehensive Study on EuroSAT Classification

A comparative deep-learning study of **land-use and land-cover classification** using the EuroSAT Sentinel-2 satellite imagery dataset. The project evaluates models trained from scratch alongside a transfer-learning approach, examines model performance, and uses visual explanations to help interpret predictions.

## Project Overview

The experiments use the EuroSAT benchmark, which contains **27,000 labelled satellite-image patches across 10 land-use and land-cover classes**. The study investigates how different neural-network architectures perform on this classification task and compares training from scratch with transfer learning.

The repository is organised into three experiment tracks:

- **Neural networks trained from scratch** — the first set of baseline experiments.
- **Convolutional neural networks trained from scratch** — the second set of experiments, focused on spatial feature learning.
- **TensorFlow transfer-learning experiments** — the third track, including EfficientNet-B0.

The best-performing experiment achieved a **97.63% test accuracy** in the reported evaluation. Grad-CAM visualisations were also used to examine the image regions influencing model predictions. An accompanying Streamlit application provides an interactive way to explore the classifier.

## 🚀 Interactive Demo

Try the live EuroSAT image classification demo (It may take some time for the website to wake up):

[**Launch the EuroSAT Classifier (Streamlit)**](https://eurosat-classification.streamlit.app/)

## Main Features

- Comparative evaluation of six architectures trained from scratch.
- Transfer-learning experiments using EfficientNet-B0.
- Evaluation on the 10-class EuroSAT land-use and land-cover classification task.
- Performance analysis and visualisations.
- Grad-CAM-based model interpretation.
- Streamlit application for interactive model exploration.
- Research paper and supporting figures included in the repository.

## Repository Structure

```text
Comprehensive-Study-on-EUROSAT-Classification/
│
├── eurosat-from-scratch-nn-p1/   # Part 1: neural networks trained from scratch
├── eurosat-from-scratch-cnn-p2/  # Part 2: CNNs trained from scratch
├── eurosat-SOTA-TF-p3/           # Part 3: TensorFlow transfer-learning experiments
├── figures/                      # Figures and experiment visualisations
├── paper/                        # Project paper
└── streamlit_app/                # Interactive Streamlit application
```

## Dataset

This project uses **EuroSAT**, a land-use and land-cover dataset derived from Sentinel-2 satellite imagery. It contains 27,000 labelled and geo-referenced image patches distributed across 10 classes.

- [Official EuroSAT dataset repository](https://github.com/phelber/eurosat)
- [EuroSAT dataset on Zenodo](https://zenodo.org/records/7711810)

Download the dataset separately if it is not already available in your environment. Follow the dataset path and preprocessing instructions specified in the relevant experiment notebook or application files.

## Exploring the Experiments

The project is divided into three parts. To inspect or reproduce an experiment:

1. Open the corresponding `eurosat-*` directory.
2. Start with the notebook or script provided in that directory.
3. Review its preprocessing, dataset-path, training, and evaluation sections before running it.
4. Use the saved figures and the paper for the comparative analysis and reported results.

The experiment folders may have their own dependencies and data-path assumptions, so use the instructions in the relevant folder rather than assuming one environment configuration applies to the entire repository.

## Interactive Application

The `streamlit_app/` directory contains the project's interactive application. Open that directory to inspect its entry point and any application-specific setup instructions before launching it.

## Model Interpretability

In addition to evaluating predictive performance, the project uses **Gradient-weighted Class Activation Mapping (Grad-CAM)** to visualise image regions that contribute to model predictions. These visualisations provide a qualitative view of what the trained model attends to when assigning a land-use or land-cover label.

## Research Paper

The project paper and its supporting figures are available in the [`paper/`](paper/) and [`figures/`](figures/) directories.

## Dataset Reference

Please cite the original EuroSAT dataset paper when using the dataset:

> Helber, P., Bischke, B., Dengel, A., & Borth, D. (2019). EuroSAT: A Novel Dataset and Deep Learning Benchmark for Land Use and Land Cover Classification. *IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing, 12*(7), 2217–2226. https://doi.org/10.1109/JSTARS.2019.2918242

---

**Project repository:** [SO-HYBE/Comprehensive-Study-on-EUROSAT-Classification](https://github.com/SO-HYBE/Comprehensive-Study-on-EUROSAT-Classification)
