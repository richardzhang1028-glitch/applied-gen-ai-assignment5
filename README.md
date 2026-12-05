# Assignment 5: RL Post-Training

This repository contains the Colab notebook for a small policy-gradient post-training experiment using a GPT-2 SQuAD checkpoint.

## Run

1. Open `Assignment5_RL_Clean.ipynb` in Google Colab.
2. Select a GPU runtime.
3. Place the Module 9 checkpoint in Google Drive at `MyDrive/Assignment5/gpt2-squad`.
4. Run the notebook cells in order.

The notebook saves model checkpoints and evaluation artifacts to Google Drive. Large model weights are intentionally not committed here.

## Results

Observed results from the completed run (format success / content F1 / joint success):

| Split | Decoding | Before | After |
|---|---|---:|---:|
| Held-out | Greedy | 0.000 / 0.950 / 0.000 | 0.750 / 1.000 / 0.750 |
| Held-out | Sampled | 0.000 / 0.686 / 0.025 | 0.650 / 1.000 / 0.650 |
| Train | Greedy | 0.000 / 0.800 / 0.000 | 0.500 / 0.881 / 0.375 |
| Train | Sampled | 0.025 / 0.686 / 0.025 | 0.425 / 0.864 / 0.300 |

This run improved format and joint success on the four held-out questions. The sample is very small, and token F1 is not a semantic correctness measure, so these results do not establish general QA improvement. See the notebook outputs and Drive artifacts for per-question results and the training curve.
