# NOSE

[![Paper](https://img.shields.io/badge/Paper-IEEE%20TAFFC-00629B.svg)](https://ieeexplore.ieee.org/document/11495192)
[![DOI](https://img.shields.io/badge/DOI-10.1109%2FTAFFC.2026.3687968-blue.svg)](https://doi.org/10.1109/TAFFC.2026.3687968)
[![Dataset](https://img.shields.io/badge/Dataset-ZH%20%26%20EN-green.svg)](#dataset-overview)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Pandahoow/NOSE/pulls)

## Overview

This repository contains the official dataset and annotation resources for our paper: **Nested Opinion Sextuple Extraction: Design of the Task, Dataset and Extraction Model** (*IEEE Transactions on Affective Computing*, 2026).

Existing opinion analysis studies mostly focus on sentence-level triplet or quadruple extraction, neglecting nested structures in real-world opinion expressions. To bridge this gap, we introduce the **Nested Opinion Sextuple Extraction (NOSE)** task, which has two key characteristics:

1. **Unified Nested Modeling**: Both first-order opinion quadruples `(H1, E1, T1, P1)` and nested second-order opinion sextuples `(H2, E2, (H1, E1, T1, P1))` are considered.
2. **Document-Level Scope**: Extraction ranges are extended to multiple sentences and coreference chains are involved, making it a document-level task.

We further propose an end-to-end sequence-to-sequence model based on **FlanT5**, featuring a **Coreference- and Syntactic-enhanced Encoder (CSE)** that fuses coreference, dependency, and constituency graphs via GCN, and a **CoT-enhanced Decoder** that performs four-step Chain-of-Thought (CoT) reasoning.

## Paper

- **Title**: Nested Opinion Sextuple Extraction: Design of the Task, Dataset and Extraction Model
- **Venue**: *IEEE Transactions on Affective Computing*, Vol. 17, No. 3, pp. 3337–3349, 2026
- **Link**: [IEEE Xplore](https://ieeexplore.ieee.org/document/11495192) | [DOI: 10.1109/TAFFC.2026.3687968](https://doi.org/10.1109/TAFFC.2026.3687968)

## Model Architecture

<p align="center">
  <img src="model.png" alt="NOSE Model Architecture" width="90%">
</p>

Our end-to-end model follows a sequence-to-sequence architecture composed of three modules:
- **Input Representation Layer**: Concatenates word embeddings, predicate binary markers, semantic role embeddings, and coreference notation vectors.
- **Coreference- and Syntactic-enhanced Encoder (CSE)**: Constructs three GCN graphs (coreference, constituency, and dependency) and merges them via dynamic attention fusion.
- **CoT-enhanced Decoder**: Executes a four-step reasoning pipeline—(1) Opinion Elements Extraction, (2) Opinion Triplet Extraction, (3) Opinion Quadruple Extraction, and (4) Opinion Sextuple Extraction.

## Dataset Overview

We construct a bilingual **Chinese–English** NOSE dataset from social media texts (Cohen's Kappa = 0.85 for annotation consistency):

| Dataset | Documents | Sentences | Quadruples | Nested Sextuples | Coreference Chains | Nested Ratio |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Chinese** | 2,176 | 4,081 | 3,481 | 1,272 | 538 | 26.8% |
| **English** | 2,176 | 4,081 | 3,445 | 1,259 | 538 | 26.8% |

## Main Results

Performance of our full model (**FlanT5-CSE-CoT**) on the NOSE test sets:

| Dataset | QF1 | SF1 | Q&SF1 |
| :--- | :---: | :---: | :---: |
| **Chinese** | 47.4 | 45.1 | 46.8 |
| **English** | 43.0 | 41.6 | 42.9 |

## Repository Structure

```text
NOSE/
├── Annotation Manual/   # Detailed annotation guidelines and schema definitions
├── DATASET/             # Bilingual NOSE dataset files
├── Dateset Demo/        # Example data samples for quick inspection
├── model.png            # Model architecture diagram
└── README.md
```

## Citation

If you find our work or dataset useful for your research, please consider citing our paper:

```bibtex
@ARTICLE{nose,
  author={Huang, Yujie and Zheng, Li and Xu, Qiujing and Xu, Han and Li, Jinbo and Huan, Changpeng and Cheng, E and Li, Fei and Teng, Chong and Ji, Donghong},
  journal={IEEE Transactions on Affective Computing}, 
  title={Nested Opinion Sextuple Extraction: Design of the Task, Dataset and Extraction Model}, 
  year={2026},
  volume={17},
  number={3},
  pages={3337-3349},
  keywords={Opinion analysis;nested opinion sextuple extraction;document-level;chain-of-thought},
  doi={10.1109/TAFFC.2026.3687968}}
```
