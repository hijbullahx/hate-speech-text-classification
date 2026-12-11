# Hate Speech & Offensive Language Classification

AI Lab Task B — Strategic 3-class tweet classification (`0: Hate Speech`, `1: Offensive Language`, `2: Neither`) on the Davidson et al. (2017) dataset (`tdavidson/hate_speech_offensive`), targeting Test Macro F1 > **0.754**.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hijbullahx/hate-speech-text-classification/blob/main/22303142_TextTask.ipynb)

## Repository Contents
- `22303142_TextTask.ipynb` — Complete end-to-end reproducible notebook (EDA, Preprocessing, 7 Classical ML models, 4 Deep Learning models, 4 Fine-tuned Transformers, Validation Threshold & Ensemble Tuning, Single Test Evaluation, Error Analysis).
- `train_split.csv`, `val_split.csv`, `test_split.csv` — Stratified 70/10/20 splits (`random_state=42`, 17,347 / 2,479 / 4,957 rows).
- `requirements.txt` — Python dependencies.
- `Text Classification.pdf` — Lab task specification and evaluation protocol.

## How to Run in Google Colab (Recommended)
1. Click the **Open In Colab** badge above (or open `22303142_TextTask.ipynb` from GitHub inside Google Colab).
2. Switch runtime to **GPU** (`Runtime -> Change runtime type -> T4 GPU`).
3. Run **Runtime -> Run all**. The first cell automatically clones this repository and sets up dependencies.
4. Once complete, download `22303142_TextTask.ipynb` (with outputs kept) and `22303142_TextTask_predictions.csv` (plus `outputs/results_table.csv` and plots) back to this repo.
