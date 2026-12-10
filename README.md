# Physics-Guided Geometrical Graph Neural Network with Orbital-Inspired Representations for Formation Energy Prediction

Official implementation of **GROMatNet** (Graph Representation and Orbital-based Materials Network) developed by **SymMatriX Labs**, a physics-guided Graph Neural Network designed for formation energy prediction across crystal families, including metal-ternary (MMM) intermetallics, Heusler, Pyrochlore, and Skutterudite compounds.

This repository accompanies the manuscript:

> **A Physics-Guided Geometrical Graph Neural Network with Orbital-Inspired Representations for Formation Energy Prediction**
>
> Submitted to *Neural Computing and Applications (NCAA).*

---

# Table of Contents

- Introduction
- Prerequisites
- Dataset
- Installation
- Usage
- Pre-trained Models
- Explainability
- Citation
- License

---

# Introduction

The attached software package represents **GROMatNet (Graph Representation and Orbital-based Materials Network)**, a physics-guided graph neural network that integrates materials science knowledge with geometric deep learning to predict the formation energy of crystalline materials.

GROMatNet constructs crystal graphs via Voronoi tessellation and enriches atomic representations by combining learnable atomic embeddings with Slater-Type Orbital (STO)-inspired exponential transformations of Pauling electronegativity, alongside ten physically relevant elemental descriptors. Local three-dimensional coordination environments are captured through stacked Triplet Interaction Blocks that fuse Gaussian radial basis distance encodings, Fourier-based bond-angle embeddings, and central-atom features via gated residual updates, followed by a dual attentional-and-mean pooling readout.

The model is trained on a specialized dataset of 8,129 metal-ternary (MMM) compounds from the Materials Project and is further benchmarked — both trained from scratch and via transfer learning from the MMM-pretrained model — on three structurally and chemically distinct crystal families: **Heusler** (1,766 structures), **Pyrochlore** (184 structures), and **Skutterudite** (75 structures).

The repository contains the implementation corresponding to the manuscript, including the primary Physics-Informed GROMatNet notebook, baseline/benchmark model comparisons (CGCNN, MEGNet, SchNet), the cross-family transfer-learning workflow, the explainability workflow, pre-trained model checkpoints, and the processed datasets required for reproducing the reported experiments.

---

# Prerequisites

The implementation was developed using Python together with the PyTorch ecosystem.

Recommended software requirements include:

- Python 3.10+
- PyTorch
- PyTorch Geometric
- NumPy
- Pandas
- Scikit-learn
- Pymatgen
- Matplotlib
- NetworkX
- Jupyter Notebook

A CUDA-enabled GPU is recommended for efficient model training and inference.

---

# Dataset

The datasets used in this study are provided within the repository. All crystal structures and associated properties were sourced from the Materials Project database via its REST API.

- **MMM_dataset.csv** — the primary training dataset of 8,129 ternary intermetallic (MMM) compounds (stoichiometric forms X₂YZ and XYZ) with target formation energies.
- **Heusler_dataset.csv, Pyrochlore_dataset.csv, Skutterudite_dataset.csv** — cross-family benchmark datasets (1,766 / 184 / 75 structures respectively) used for scratch-training and MMM-pretrained fine-tuning experiments, with no overlap against the MMM dataset.
- **cif_files/** containing the corresponding crystal structures (Crystallographic Information Files) for all datasets above.
- **graphs_enhanced.pt**, a preprocessed graph dataset (constructed via Voronoi tessellation) generated from the crystal structures and used directly as input to the GROMatNet framework.

The supplied graph datasets eliminate the need for repeated graph construction, enabling direct reproduction of the within-family and cross-family experiments presented in the accompanying manuscript.

---

# Installation

Clone the repository

```bash
git clone https://github.com/SymMatriX-Labs/GROMatNet.git
```

Move into the project directory

```bash
cd GROMatNet
```

Install the required Python dependencies

```bash
pip install -r requirements.txt
```

---

# Usage

The complete implementation of the proposed framework is available in

```
Notebooks/GROMatNet_PhysicsInformed.ipynb
```

The notebook performs:

- loading the processed graph dataset (`graphs_enhanced.pt`)
- model definition
- training
- validation
- testing
- performance evaluation

Cross-family benchmarking and transfer-learning experiments (scratch-training vs. MMM-pretrained fine-tuning on Heusler, Pyrochlore, and Skutterudite datasets) are available in

```
Notebooks/GROMatNet_CrossFamily_TransferLearning.ipynb
```

---

# Pre-trained Models

## MMM Dataset Checkpoints

Three trained checkpoints used during this study are provided.

| Model | Description |
|-------|-------------|
| Data-Driven GNN | Baseline graph neural network |
| Feature-Transformed GNN | Enhanced feature representation model |
| Physics-Informed GROMatNet | Final proposed model reported in the manuscript |

## Cross-Family Checkpoints

Additional checkpoints are provided for the Heusler, Pyrochlore, and Skutterudite benchmarks, each trained from scratch and via MMM-pretrained fine-tuning:

| Family | Scratch-trained | MMM-pretrained (fine-tuned) |
|--------|------------------|------------------------------|
| Heusler | ✔ | ✔ |
| Pyrochlore | ✔ | ✔ |
| Skutterudite | ✔ | ✔ |

These checkpoints may be loaded directly for inference or further evaluation without retraining.

---

# Explainability

The repository additionally includes

```
Notebooks/GROMatNet_Explainability.ipynb
```

which contains the explainability workflow used to analyse the predictions of the proposed GROMatNet model and investigate the learned representations reported in the manuscript, including linear probing, Centered Kernel Alignment (CKA), Integrated Gradients, Grad-CAM, and GNNExplainer analyses.

---

# Citation

If you find this repository useful in your research, please cite the accompanying manuscript.

```bibtex
TBD
```

The citation will be updated following publication.

---

# License

This project is released under the **MIT License**.

See the accompanying `LICENSE` file for complete licensing information.
