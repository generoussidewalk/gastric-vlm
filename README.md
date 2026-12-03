# Zero-Shot Gastric Tissue Classification with Vision-Language Models

Code for evaluating general-purpose and pathology-specific vision-language models (VLMs) as zero-shot labelers for gastric cancer tumor microenvironment (TME) classification.

## Overview

We benchmark six VLMs, two frontier general-purpose models (GPT-5.5, Gemini-3.1-pro-preview), two open-weight general-purpose models (Inkling, Kimi-K2.6), and two pathology-specialized models (PathGen-LLaVA, CONCH), on an 800-image, 8-class subset of the Gastric Cancer Histopathology Tissue Image Dataset (GCHTID). Each model is queried zero-shot with a fixed prompt across three replicates.

## Repository contents

| File | Description |
|---|---|
| `pipeline_GPT.ipynb` | Classification pipeline for GPT-5.5 (OpenAI API) |
| `pipeline_gemini.ipynb` | Classification pipeline for Gemini-3.1-pro-preview (Google GenAI API) |
| `pipeline_inkling.ipynb` | Classification pipeline for Inkling (via OpenRouter) |
| `pipeline_kimi-k2_6.ipynb` | Classification pipeline for Kimi-K2.6 (via OpenRouter) |
| `pipeline_PathGen.ipynb` | Classification pipeline for PathGen-LLaVA (local inference via LLaVA) |
| `pipeline_CONCH.ipynb` | Zero-shot classification via CONCH's text-image similarity |
| `grading.ipynb` | Aggregates predictions across all models/replicates; computes accuracy, per-class F1, Wilson 95% CIs, and confusion matrices; generates summary figures |

## Classes

Each image is classified into one of eight TME-relevant tissue classes: Adipose, Debris, Lymphocytes, Mucus, Smooth Muscle, Normal Colon Mucosa, Cancer-associated Stroma, Tumor.

## Requirements
Notebooks are designed to run in Google Colab and expect:
- A Google Drive folder containing the image dataset (organized by class-prefix subfolders) and a `Gastric Cancer Filename-Labels.xlsx` ground-truth file
- API keys for OpenAI, Google GenAI, and OpenRouter
- A Hugging Face token for PathGen-LLaVA and CONCH model weights

Package versions were not pinned except where noted below; all other packages (pandas, NumPy, Matplotlib, Seaborn, PyTorch, the OpenAI and Google GenAI SDKs) installed whichever release was current in Colab at runtime. `pipeline_PathGen.ipynb` pins `transformers==4.37.2`, `tokenizers==0.15.1`, and `accelerate==0.27.2`.

## Usage

1. Run each `pipeline_*.ipynb` notebook to generate per-model classification results (`.xlsx` files).
2. Run `grading.ipynb`, pointing `RESULTS_FILES` at the output paths, to compute metrics and generate figures.
