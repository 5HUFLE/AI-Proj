# Helper Script Reference

Use the environment restored from `environment.yml`, as described in [README.md](README.md).

Run commands from the BackdoorBench root unless otherwise stated.

## 1. Scripts

| Script | Purpose |
|---|---|
| `attack/prototype.py` | Clean-reference training |
| `attack/badnet.py` | BadNets data preparation and training |
| `defense/ft.py` | Clean fine-tuning of the BadNets model |
| `experiments/run_seed.sh` | Complete pipeline for one seed |
| `experiments/run_all.sh` | Three-seed scheduling on two GPUs |
| `experiments/export_weights.py` | Plain model-weight exports |
| `experiments/evaluate_weights.py` | Evaluation of saved weights |
| `experiments/summarize.py` | Baseline result aggregation |
| `compare_and_plot.py` | Comparison reports and plots |

The launchers call training, export and evaluation automatically. Do not start duplicate stages while they are running.

## 2. One-seed pipeline

```bash
bash experiments/run_seed.sh SEED PHYSICAL_GPU MODE
```
Here, SEED is the value of seed you want to use, PHYSICAL_GPU is the GPU number you assigned and MODE is the mode you want to run the experiment in.
Examples:

```bash
bash experiments/run_seed.sh 0 0 smoke
```

```bash
bash experiments/run_seed.sh 0 0 full
```

`smoke` runs one epoch per training stage. `full` runs 100.

The order is:

```text
Clean training → clean export
BadNets training → attack export
Fine-tuning → defense export
Evaluation of all three exports → completion marker
```

The selected physical GPU becomes logical `cuda:0` inside the process.

The script preserves existing outputs and records the configurations, trigger and source version.

## 3. Three-seed launcher

```bash
nohup bash experiments/run_all.sh > logs/launcher.log 2>&1 &
```

Scheduling:

```text
GPU 0: seed 0, then seed 2
GPU 1: seed 1
```

Seed 2 starts only after seed 0 completes successfully.

The launcher runs the baseline summary after both workers succeed.

## 4. Export saved weights

```bash
python experiments/export_weights.py \
  --kind attack \
  --source record/badnet_cifar10_p010_seed0/attack_result.pt \
  --output weights/badnet_cifar10_p010_seed0_attack.pth
```

Kinds are `clean`, `attack` and `defense`.

Exports contain model parameters and buffers as a plain CPU state dictionary, with matching metadata.

They are not complete optimizer-state checkpoints for resuming training.

## 5. Evaluate saved weights

### CPU

```bash
CUDA_VISIBLE_DEVICES="" python experiments/evaluate_weights.py \
  --attack-result record/badnet_cifar10_p010_seed0/attack_result.pt \
  --weights /actual/path/to/model_weights.pth \
  --output evaluations/NEW_RESULT.json \
  --device cpu
```

### Compatible NVIDIA GPU

Select physical GPU 0:

```bash
GPU_UUID="$(nvidia-smi --id=0 --query-gpu=uuid --format=csv,noheader)"

CUDA_VISIBLE_DEVICES="$GPU_UUID" python experiments/evaluate_weights.py \
  --attack-result record/badnet_cifar10_p010_seed0/attack_result.pt \
  --weights /actual/path/to/model_weights.pth \
  --output evaluations/NEW_RESULT.json \
  --device cuda:0
```

The evaluator strictly loads the supplied weights, switches to evaluation mode and calculates predictions with gradients disabled.

It performs no training.

Use the matching seed's attack-result bundle and a new output filename.

Output fields include:

```text
weights
attack_result
clean_accuracy_pct
attack_success_pct
robust_accuracy_pct
clean_test_count
triggered_test_count
```

Preserve the original dataset and poisoned-image files needed to reconstruct the test sets.

## 6. Summarize baseline results

```bash
python experiments/summarize.py
```

Reads completed baseline results for seeds 0, 1 and 2. Smoke runs are excluded.

Outputs:

```text
experiments/final_results.csv
experiments/summary.csv
```

The summary reports means and sample standard deviations.

## 7. Compare and plot saved metrics

Locate the per-evaluation comparison scripts:

```bash
find evaluations -type f -name 'compare_and_plot*.py'
```

Run the appropriate script:

```bash
python /actual/path/to/evaluation/folder/compare_and_plot.py
```

It reads metric JSON files beside itself, typically:

```text
attack_baseline.json
ft_baseline.json
edited.json
```

Some CPU result folders use `edited_cpu.json`. Follow the corresponding script's configuration.

Check its edited-result filename, model labels and seed title before using it with another result folder.

Preserve existing reports before regenerating them.

Outputs include:

```text
comparison.txt
comparison.csv
acc_like_metric_comparison.png
acc_like_metric_comparison.pdf
```

The script reads saved metrics only. It does not load model weights, execute the model or change weights.

Its filenames and title are configured in the script rather than through command-line seed/folder arguments.

## 8. AI editing programs

The AI-generated `edit_weights.py` files and their reports describe the intervention used for each seed.

Completed files are preserved under `AI_edits/`.

Use `evaluate_weights.py` to assess a finalized candidate. Do not execute its editing program as an evaluation step.

See [AI_EXPERIMENTS.md](AI_EXPERIMENTS.md) for the restricted workspace, editing task and evaluation procedure.
