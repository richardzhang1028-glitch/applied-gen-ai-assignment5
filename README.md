# Assignment 5: RL Post-Training

This repository contains the Colab notebook for a small policy-gradient post-training experiment using a GPT-2 SQuAD checkpoint.

## Run

1. Open `Assignment5_RL_Clean.ipynb` in Google Colab.
2. Select a GPU runtime.
3. Place the Module 9 checkpoint in Google Drive at `MyDrive/Assignment5/gpt2-squad`.
4. Run the notebook cells in order.

The notebook uses 8 training questions and 4 held-out questions. Training runs for 80 steps with 4 sampled responses per step, a leave-one-out group baseline, and an AdamW learning rate of `5e-6`. The reward is `2 × token F1 + token F1 × (format checks passed / 3)`. The three checks require a nonempty single-line response, an uppercase first alphabetic character, and a final period.

Evaluation uses one greedy response and five sampled responses per question, before and after training. Joint success requires all three format checks and token F1 of at least `0.8`. The notebook saves checkpoints and evaluation artifacts to `MyDrive/Assignment5/rl_sentence_format_clean`. Large model weights are intentionally not committed here; reproducing the run requires the Module 9 checkpoint at the path above.

## Results

Observed results from the completed run (format success / content F1 / joint success):

| Split | Decoding | Before | After |
|---|---|---:|---:|
| Held-out | Greedy | 0.000 / 0.950 / 0.000 | 0.750 / 1.000 / 0.750 |
| Held-out | Sampled | 0.050 / 0.870 / 0.050 | 0.650 / 1.000 / 0.650 |
| Train | Greedy | 0.000 / 0.800 / 0.000 | 0.500 / 0.881 / 0.375 |
| Train | Sampled | 0.025 / 0.686 / 0.025 | 0.425 / 0.864 / 0.300 |

These values come from the completed Colab run's [summary.csv](results/summary.csv). The [per-response evaluation](results/evaluation.csv), [80-step training log](results/training.csv), and [training curves](results/training_curves.png) are included as evidence. The checked-in notebook contains code but no saved cell outputs.

This run improved format and joint success on the four held-out questions. The sample is very small, and token F1 is not a semantic correctness measure, so these results do not establish general QA improvement.
