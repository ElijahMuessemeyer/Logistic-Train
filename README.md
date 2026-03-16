# Logistic Train

TensorFlow training event logs for TensorBoard.

## Contents

- `events.out.tfevents...`: TensorBoard event log produced during model training.
- `requirements.txt`: optional dependency for viewing the log locally.

## Usage

Install TensorBoard if needed:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Launch TensorBoard from this directory:

```bash
tensorboard --logdir .
```

Then open the local TensorBoard URL shown in the terminal.

## Notes

- This repository contains training logs only, not the training script that produced them.
- The original event file was copied from `cta4_option2/logistic-train/`.
