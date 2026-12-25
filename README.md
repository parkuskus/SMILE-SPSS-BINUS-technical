# SMILE SPSS 2026 (GARUDA)

## Overview

**GARUDA** is an Indonesian financial, business, and economic sentiment classification pipeline for SMILE SPSS 2026 (`NEGATIF`, `NETRAL`, `POSITIF`), evaluated with **Macro F1**. It combines three fine-tuned transformer encoders, a lexical TF-IDF SVC, and a gated pseudo-labeling distillation student (**Twitter XLM-R Large**). In the final presentation, GARUDA achieved **0.8670** Macro F1 on the main validation fold and **0.8308** cross-validation mean.

## Features

- Preserves numerical and factual context (48.1% of sentences contain numbers; 92.9% of sentences with `turun`/`melemah` are labeled `NETRAL`).
- Leak-safe validation filtering out training sentences with word-level Jaccard similarity >= 0.90 to the validation fold.
- Dual text views: normalized text (HTML unescaping + Unicode normalization) for IndoBERT and the student, and raw casing for the other encoders.
- Three fine-tuned teacher encoders: **IndoBERT Large p2**, **Twitter XLM-R Base Sentiment**, and **XLM-R Large**.
- Lexical **TF-IDF SVC** (word and character features) acting as an agreement gate for pseudo-labeling.
- Gated self-distillation to a **Twitter XLM-R Large** student (teacher confidence >= 0.95 + SVC agreement + similarity check), boosting pseudo-label precision from **0.83** to **0.95**.

## Solution Architecture

```mermaid
flowchart LR
    A["Indonesian Financial Text<br/>(1,526 train / 654 test)"] --> B["Leak-Safe Stratified Split<br/>(Jaccard < 0.90) & Dual Preprocessing"]
    B --> C["Teacher Encoders<br/>IndoBERT Large p2 | Twitter XLM-R Base | XLM-R Large"]
    B --> D["Lexical Model<br/>(Word + Char TF-IDF SVC)"]
    C --> E["Pseudo-Label Gate<br/>(conf >= 0.95 & SVC agrees & similarity)"]
    D --> E
    E --> F["Student Distillation<br/>(Twitter XLM-R Large)"]
    C --> G["Equal-Weight Average<br/>(5 Members)"]
    D --> G
    F --> G
    G --> H["submission_garuda.csv"]
```

## Project Structure

```text
Dataset/
  train.csv                     1,526 labeled sentences (id, kalimat, sentiment)
  test.csv                      654 unlabeled test sentences (id, kalimat)
  sample_submission.csv         Required output format (id, sentiment_label)
  Dataset.md                    Additional dataset notes
guidebook/
  Teknis Lomba SMILE Babak Final.md  Final-round competition rules
GARUDA_Executed_final.ipynb     End-to-end training, distillation, and inference notebook
README.md                       Repository summary
```

## Dependencies & Prerequisites

- **Python 3** with **Jupyter Notebook**.
- GPU recommended for fine-tuning large transformer encoders.
- Python packages for transformers, PyTorch, scikit-learn, pandas, and numpy.
- Pretrained checkpoints are downloaded automatically if the local cache path is unavailable.

## How to Run

Open and run [GARUDA_Executed_final.ipynb](GARUDA_Executed_final.ipynb) sequentially from the repository root. It reads from `Dataset/`, records input and model hashes, trains all teachers, the SVC, and the distilled student, and writes `outputs/garuda_final/submission_garuda.csv`.

See [guidebook/Teknis Lomba SMILE Babak Final.md](guidebook/Teknis%20Lomba%20SMILE%20Babak%20Final.md) for final-round rules.

## Contributor

| Name | Student ID |
| --- | ---: |
| Muhammad Aufar Rizqi Kusuma | 13524061 |