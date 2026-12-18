# BackdoorBench: BadNets, Fine-Tuning, and AI Weight Experiments

This project compares clean training, a BadNets backdoor attack, clean fine-tuning, and blind AI weight editing.

The experiments use **CIFAR-10**, **PreActResNet18**, and seeds **0, 1 and 2**. Baseline training used two **NVIDIA Tesla V100-PCIE-32GB GPUs**.

The archive contains the completed experiment. Retraining is optional.

## 1. Download and extract

Download the experiment ZIP and checksum, link is given in the submission canvas.

Download both files:

```text
backdoorbench-complete-20261216-150417.zip
backdoorbench-complete-20261216-150417.zip.sha256
```

From the download directory, verify the archive.

On macOS:

```bash
shasum -a 256 -c backdoorbench-complete-20261216-150417.zip.sha256
```

On Linux:

```bash
sha256sum -c backdoorbench-complete-20261216-150417.zip.sha256
```

Expect `OK`. Extract into a new directory:

```bash
mkdir "$HOME/backdoorbench-archive"

unzip backdoorbench-complete-20261216-150417.zip \
  -d "$HOME/backdoorbench-archive"

cd "$HOME/backdoorbench-archive/BackdoorBench"

export ARCHIVE_REPO="$PWD"
```

The project can be stored anywhere. No particular parent-directory name is required.

## 2. Project contents

```text
BackdoorBench/
├── environment.yml              # Saved environment specification
├── requirements_installed.txt   # Recorded Python package versions
├── python_environment.txt       # Recorded Python/PyTorch information
├── attack/                      # Clean and BadNets training
├── defense/ft.py                # Clean fine-tuning defense
├── models/preact_resnet.py      # Architecture
├── experiments/
│   ├── requirements.txt         # Experiment dependency versions
│   ├── config/                  # Training, attack and defense settings
│   ├── run_seed.sh              # Complete pipeline for one seed
│   ├── run_all.sh               # Three-seed GPU scheduling
│   ├── export_weights.py        # Model-weight exports
│   ├── evaluate_weights.py      # Saved-weight evaluation
│   ├── summarize.py             # Baseline result aggregation
│   ├── final_results.csv        # Individual baseline results
│   └── summary.csv              # Mean and standard deviation
├── AI_edits/                    # AI programs, reports, logs and candidates
├── data/cifar10/                # Original dataset
├── record/                      # Checkpoints and triggered images
├── weights/                     # Exported model weights
├── evaluations/                 # Metrics, comparison scripts and plots
├── resource/badnet/             # Trigger image and generator
└── logs/                        # Execution logs and completion markers
```

Documentation is hosted separately on GitHub:

- [AI experiments](AI_EXPERIMENTS.md)
- [Helper script reference](HELPER_SCRIPTS.md)

## 3. Inspect the completed experiment

No Python environment or GPU is needed to read the saved results.

From the extracted project:

```bash
cat experiments/final_results.csv

cat experiments/summary.csv

find evaluations -type f -name 'comparison.txt'

find evaluations -type f -name '*comparison*.png'

find AI_edits -type f -name 'change_report.md'
```

Open the CSV, JSON, Markdown, PNG and PDF files with your preferred viewer.

The completed AI workspaces are under `AI_edits/`. Their reports explain each intervention, and their logs and programs preserve how it was executed.

## 4. Experiment design

| Stage | Starting point | Training data | Epochs |
|---|---|---|---:|
| Clean reference | New model | 50,000 clean examples | 100 |
| BadNets | Separate new model | 45,000 clean examples + 5,000 poisoned replacements | 100 |
| Fine-tuned defense | BadNets model | 2,500 clean training examples | 100 |

BadNets does not load the clean-reference weights. Fine-tuning loads the corresponding BadNets model.

The attack uses:

- A white 3 × 3 square in the bottom-right corner.
- A 10% training poisoning ratio.
- An all-to-one target of class 0, airplane.

Main training settings:

| Setting | Clean/BadNets | Fine-tuning |
|---|---:|---:|
| Batch size | 128 | 256 |
| Learning rate | 0.01 | 0.01 |
| Optimizer | SGD | SGD |
| Momentum | 0.9 | 0.9 |
| Weight decay | 0.0005 | 0.0005 |
| Scheduler | CosineAnnealingLR | CosineAnnealingLR |
| Mixed precision | Disabled | Enabled |
| Clean-data ratio | Not applicable | 0.05 |

### Data locations and metrics

Original CIFAR-10 data is under `data/cifar10/`.

For seed 0:

```text
record/badnet_cifar10_p010_seed0/bd_train_dataset/
record/badnet_cifar10_p010_seed0/bd_test_dataset/
record/badnet_cifar10_p010_seed0/defense/ft/log/index.txt
```

These contain poisoned training replacements, triggered test images, and selected fine-tuning indices.

| Metric | Evaluation data | Scored against |
|---|---|---|
| Clean accuracy | 10,000 clean test images | Original labels |
| ASR | 9,000 triggered non-airplane test images | Attack target: airplane |
| Robust accuracy | The same 9,000 triggered images | Original labels |

Test evaluation does not update weights.

ASR and robust accuracy need not sum to 100%. A prediction can be neither the target nor the original class.

The original experiment does not create a separate validation split.

## 5. Restore the environment — optional

This is needed to execute code, not to inspect saved reports.

The three environment files are in the main `BackdoorBench` directory:

- `environment.yml` describes the environment to recreate.
- `requirements_installed.txt` records installed package versions.
- `python_environment.txt` records Python/PyTorch information.

On Linux x86-64 with Conda installed, run from the extracted project:

```bash
PIP_EXTRA_INDEX_URL=https://download.pytorch.org/whl/cu113 \
  conda env create --name backdoorbench --file environment.yml

conda activate backdoorbench

python -m pip check

python -c 'import sys, torch; print(sys.version); print(torch.__version__)'
```

The additional pip index supplies the recorded CUDA-enabled PyTorch wheels. Those wheels can also perform CPU operations on Linux without an NVIDIA GPU.

If a compatible environment already exists, activate it instead.

The requirements lists provide dependency records; they do not need to be installed again after a successful restoration.

The environment export targets Linux and is not a complete operating-system image. macOS and Windows users can inspect the archive directly or use a Linux machine for this execution setup.

## 6. Evaluate saved weights on CPU — optional

A GPU is not required to evaluate the provided models.

With the restored environment active, run from the extracted project:

```bash
CUDA_VISIBLE_DEVICES="" python experiments/evaluate_weights.py \
  --attack-result record/badnet_cifar10_p010_seed0/attack_result.pt \
  --weights weights/badnet_cifar10_p010_seed0_attack.pth \
  --output evaluations/cpu_recheck_seed0_attack.json \
  --device cpu
```

Use a new output filename for each evaluation.

For another model, change the weight path. For another seed, change both the weight path and attack-result path.

This calculates predictions and metrics without training. CPU evaluation is slower and can differ slightly from GPU evaluation on borderline predictions.

Preserve the original data and poisoned-image folders: the attack-result file needs them to reconstruct its datasets.

## 7. Repeat the baseline training — optional

Use a separate directory to preserve the completed results.

The launchers protect existing outputs and record the source version.

After restoring the environment:

```bash
export ARCHIVE_REPO="$HOME/backdoorbench-archive/BackdoorBench"

mkdir "$HOME/backdoorbench-rerun"

cd "$HOME/backdoorbench-rerun"

git clone https://github.com/SCLBD/BackdoorBench.git BackdoorBench

cd BackdoorBench

mkdir experiments

cp "$ARCHIVE_REPO"/experiments/*.py experiments/

cp "$ARCHIVE_REPO"/experiments/*.sh experiments/

cp "$ARCHIVE_REPO/experiments/requirements.txt" experiments/

cp -R "$ARCHIVE_REPO/experiments/config" experiments/

mkdir -p logs data

cp -R "$ARCHIVE_REPO/data/cifar10" data/

cp "$ARCHIVE_REPO/resource/badnet/trigger_image.png" \
  resource/badnet/trigger_image.png

conda activate backdoorbench
```

Do not copy completed checkpoints, weights, evaluations or completion markers into this new run.

### GPU requirements

Identical V100 cards are not required, but the installed PyTorch build must support the selected NVIDIA GPU.

Check available cards:

```bash
nvidia-smi --query-gpu=index,name,uuid,memory.total --format=csv
```

The supplied launchers use GPUs 0 and 1. Each selected card appears as logical `cuda:0` inside its process.

### One-epoch pipeline check

```bash
bash experiments/run_seed.sh 0 0 smoke > logs/smoke.log 2>&1
```

This runs one epoch per stage using the configured datasets. It checks training, saving and evaluation; it is not a one-image test.

Confirm completion:

```bash
tail -n 30 logs/smoke.log

test -f logs/smoke_badnet_cifar10_p010_seed0.complete \
  && echo "Smoke pipeline completed"
```

### Full run on two GPUs

```bash
nohup bash experiments/run_all.sh > logs/launcher.log 2>&1 &
```

GPU 0 runs seed 0 then seed 2. GPU 1 runs seed 1 concurrently.

Monitor:

```bash
tail -f logs/launcher.log
```

Individual logs are `logs/seed0.log`, `logs/seed1.log` and `logs/seed2.log`.

Successful completion prints `All three full seeds completed`.

### Full run on one GPU

Run the seeds sequentially on physical GPU 0:

```bash
(
  set -e

  for seed in 0 1 2; do
    bash experiments/run_seed.sh "$seed" 0 full \
      > "logs/seed${seed}.log" 2>&1
  done

  python experiments/summarize.py
)
```

The supplied training launchers require NVIDIA access. CPU evaluation of the saved models is available independently.

New source versions, hardware and numerical settings can produce different results.

## 8. AI experiments

The AI experiments cover anonymous weight-only analysis and one blind direct-editing attempt per seed.

The editing AI receives weights and the architecture, but no images, forward passes, training, gradients, optimization or behavioral evaluation.

The individual person evaluates finalized candidates afterward.

See [AI_EXPERIMENTS.md](AI_EXPERIMENTS.md) for the restricted configuration, prompt and output structure.

The AI chose different interventions across seeds. These are not three repetitions of one fixed editing algorithm.

There is no AI-editing epoch/loss curve because the AI did not train the model.

## 9. Results

| Seed | Model | Clean accuracy (%) | ASR (%) | Robust accuracy (%) |
|---:|---|---:|---:|---:|
| 0 | Clean reference | 93.770 | 0.733 | 93.433 |
| 0 | BadNets | 91.630 | 93.878 | 5.878 |
| 0 | Fine-tuned | 90.470 | 1.733 | 89.956 |
| 0 | AI-edited | 85.570 | 38.011 | 56.600 |
| 1 | Clean reference | 93.980 | 0.722 | 93.711 |
| 1 | BadNets | 92.000 | 95.433 | 4.367 |
| 1 | Fine-tuned | 90.580 | 1.700 | 89.556 |
| 1 | AI-edited | 92.150 | 91.256 | 8.467 |
| 2 | Clean reference | 93.740 | 0.722 | 93.567 |
| 2 | BadNets | 91.610 | 94.511 | 5.189 |
| 2 | Fine-tuned | 90.540 | 1.689 | 89.789 |
| 2 | AI-edited | 91.540 | 79.344 | 20.056 |

Fine-tuning reduced ASR more than blind editing in these runs.
The clean experiments could be found inside the experiments/final_results.csv.
AI_edited results could be found inside the evaluations/ai_weight_edit_seed{N}_attempt1.
Weight-only suspicion is not behavioral proof of a backdoor. 
## References

- [BackdoorBench](https://github.com/SCLBD/BackdoorBench)
- [AI experiments](AI_EXPERIMENTS.md)
- [Helper script reference](HELPER_SCRIPTS.md)
