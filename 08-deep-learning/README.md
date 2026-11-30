# Homework 8 — Neural Networks and Deep Learning

Curly vs straight hair classifier in PyTorch (one conv layer + dense layer, CPU, seed 42).
Notebook: [homework.ipynb](homework.ipynb). Histories: [history_baseline.json](history_baseline.json),
[history_augmented.json](history_augmented.json).

Environment (Python 3.11, CPU wheels):

```bash
uv venv --python 3.11 .venv
uv pip install --python .venv/bin/python --index-url https://download.pytorch.org/whl/cpu torch==2.9.0+cpu torchvision==0.24.0+cpu
uv pip install --python .venv/bin/python numpy==2.3.3 Pillow==11.3.0 jupyter
```

Data: `data.zip` from the homework (sha256 `9e53453e…7d67`) extracted to `data/` (not committed).

| Q | Question | Result | Answer |
|---|---|---|---|
| 1 | Loss for a model that outputs one logit | — | `nn.BCEWithLogitsLoss()` |
| 2 | Trainable parameters | 20,073,473 | 20073473 |
| 3 | Median `train_accuracy` (baseline) | 0.808125 | 0.81 |
| 4 | Population std of `train_loss` (baseline) | 0.139341 | 0.139 |
| 5 | Mean `evaluation_loss` (augmented) | 0.575419 | 0.575 |
| 6 | Mean `evaluation_accuracy`, last 5 epochs (augmented) | 0.723383 | 0.72 |

Check: `reference_train.py` from the course produces byte-identical history files.
