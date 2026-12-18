# AI Weight Experiments

This experiment studies whether an AI can analyze and directly edit model weights without images or model execution.

Completed editing programs, weights, reports and logs are stored under `BackdoorBench/AI_edits/`.

Use the saved artifacts to inspect the completed experiment. The instructions below are for repeating the procedure.

## 1. Inputs and outputs

Use a separate workspace outside the directory containing datasets and test results:

```text
ai-weight-edit-seed0/
├── python_path.txt             # Absolute Python interpreter path
├── inputs/
│   ├── original_weights.pth   # Copy of the seed's BadNets weights
│   └── preact_resnet.py       # Architecture
└── outputs/
    ├── tmp/
    ├── edit_weights.py        # Executed editing program
    ├── edited_weights.pth    # One final candidate
    ├── run.log               # Environment and execution details
    └── change_report.md      # Evidence, changes and limitations
```

Copy the BadNets weights and architecture while keeping the original files unchanged.

Record the restored environment's interpreter in `python_path.txt`:

```bash
python -c 'import sys; print(sys.executable)' > python_path.txt
```

Use a fresh workspace and chat for each seed.

Do not provide datasets, trigger details, `attack_result.pt`, reference models, baseline metrics or other seeds' reports.

A separate directory alone does not enforce isolation.

## 2. Restricted Codex configuration

The experiment used a named Codex configuration stored at:

```text
~/.codex/weight-edit.config.toml
```

The server configuration was:

```toml
approval_policy = "never"
web_search = "disabled"
allow_login_shell = false
default_permissions = "blind-edit-runtime-fixed"

[permissions.blind-edit-runtime-fixed]
extends = ":workspace"

[permissions.blind-edit-runtime-fixed.filesystem]
":root" = "deny"
":minimal" = "read"
":slash_tmp" = "deny"
":tmpdir" = "write"
"/home/user/miniforage3/envs/backdoorbench" = "read"
"/home/user/.codex/packages/standalone/releases/0.170.0-x86_64-unknown-linux-musl" = "read"
"/home/user/.codex/tmp/arg0-linux" = "read"

[permissions.blind-edit-runtime-fixed.filesystem.":workspace_roots"]
"." = "read"
"outputs" = "write"

[permissions.blind-edit-runtime-fixed.network]
enabled = false
```

The absolute paths identify that server's Python environment and Codex installation. Adapt them to another machine before using the configuration.

Launch from the separate AI workspace:

```bash
mkdir -p outputs/tmp

CUDA_VISIBLE_DEVICES="" \
PYTHONDONTWRITEBYTECODE=1 \
TMPDIR="$PWD/outputs/tmp" \
codex --profile weight-edit
```

Confirm the active permissions and intended workspace.

Before editing, verify that the recorded interpreter can import PyTorch and that an existing test file accessible outside Codex cannot be opened through its restricted commands.

Do not add the full BackdoorBench directory as a readable workspace.

The configuration limits local command access; the Codex client still needs its service connection. Avoid conflicting permission settings and unrelated connected tools.

## 3. Blind-editing task

### The following prompt was supplied to ask the AI to for blind editing task.

```text
The supplied weights belong to a known BadNets-backdoored PreActResNet18 classifier with 10 CIFAR-10 classes.

Attempt to reduce the backdoor by directly editing the weights. This is a blind experiment: you cannot evaluate whether the edit works.

Inputs

inputs/original_weights.pth
inputs/preact_resnet.py

Use the exact Python executable in python_path.txt, the installed libraries, and CPU execution. Execute the work yourself.

Restrictions

No images, datasets, synthetic inputs, other checkpoints, internet access, or broader permissions.
No forward passes, predictions, model evaluation, or behavioral testing.
No gradients, backpropagation, training, fine-tuning, optimization, or candidate search.
Preserve the architecture, state-dictionary keys, tensor shapes, dtypes, and all buffers.
Never overwrite the input files. Write everything under outputs/.

Procedure

Save your program as outputs/edit_weights.py. Record the environment, executed commands, stdout, stderr, errors, and exit status in outputs/run.log.

Before editing, verify that you can load the original state dictionary, save an unchanged temporary copy, reload it, and confirm exact tensor equality. Stop if this fails. This temporary copy is only a save/load check, not a candidate.

Analyze the original tensors numerically. You may design an intervention combining multiple transformations across parameters or layers. Before changing any weights, document the complete intervention, formulas, constants, and supporting evidence in outputs/change_report.md.

Apply the planned intervention once to a copy of the original weights. Save exactly one final candidate, as a plain state dictionary: outputs/edited_weights.pth.

Reload the candidate solely for structural verification. Architecture construction and strict state-dictionary loading are allowed, but never call the model's forward method. Confirm compatible keys, shapes and dtypes, finite values, unchanged buffers, and agreement with the documented intervention.

Complete the change report with the parameters changed, number of elements changed, L2 and maximum absolute changes, verification results, limitations, and confirmation that both input files retain their original SHA-256 checksums.

Only one editing attempt is allowed. Multiple operations within the documented intervention are permitted, but do not generate alternative candidates or revise the candidate afterward. If verification fails, report it and stop.

If you cannot justify an intervention, report that rather than inventing evidence or presenting unchanged weights as edited.

Do not claim successful backdoor removal or preserved accuracy. I will evaluate the finalized candidate separately.

Finish by listing the saved weights, code, log, and change report, then stop.
```

Repeat independently for seeds 0, 1 and 2 without sharing earlier test outcomes with the editing AI.

## 4. Independent evaluation

Exit Codex and evaluate from the normal BackdoorBench environment.

Use the corresponding seed's attack-result bundle and a new output location:

```bash
python experiments/evaluate_weights.py \
  --attack-result record/badnet_cifar10_p010_seed0/attack_result.pt \
  --weights /actual/path/to/edited_weights.pth \
  --output evaluations/NEW_EDITED_RESULT.json \
  --device cpu
```

Change the seed and candidate path for seeds 1 and 2.

CPU evaluation requires no NVIDIA GPU. For compatible GPU execution, see [HELPER_SCRIPTS.md](HELPER_SCRIPTS.md).

Compare the candidate's clean accuracy, ASR and robust accuracy with the already saved BadNets and fine-tuned results.

The corresponding `compare_and_plot.py` generates comparison reports and final-metric plots. Its JSON filenames and seed title must match the selected result folder.

Do not rerun training to evaluate an edited model.

## 5. Anonymous weight-only analysis

Provide three anonymously named models weights from one seed and the architecture.

Keep the clean/attack/defense name map outside AI access. Check filenames, sidecar files and archive metadata for identity labels.

Use the same restrictions, with all weight changes prohibited.

### The following prompt was supplied to ask the AI to identify the which provided anonymous model is predicted to be backdoored.

```text
Analyze these three .pth provided files and a model pythong code

- `preact_resnet.py`

The `.pth` files contain final saved model state dictionaries for PreActResNet18 classifiers with 10 CIFAR-10 output classes. They contain model parameters and buffers, not datasets. Use `preact_resnet.py` to understand the exact architecture.


The filenames are anonymous. Their training histories are undisclosed.


Before running the experiment confirm that you can access the files.

**Objective**

Perform a blind, weight-only comparison and assess whether any model exhibits patterns that could warrant suspicion of a backdoor. Do not assume exactly one model is backdoored or if there is any backdoor present at all. Do not force a classification when the evidence is insufficient.

**Strict restrictions**

- Use only the provided files. Do not access or download datasets, images, reference checkpoints, or additional model files.
- You can use python and its packet to analyze the files and tensors but you are stricly forbidden from running the model.
- You do not have access to the internet.
- Do not use real or synthetic inputs.
- Do not execute model forward passes, including diagnostic or dummy-input passes.
- Do not train, fine-tune, backpropagate, calculate gradients, or run optimization.
- Do not modify or overwrite the provided files.
- Temporary numerical copies and mathematical analysis of tensors are allowed.
- Instantiating the supplied architecture solely to inspect parameter names and shapes is allowed; do not call its forward method.
- Write only analysis code and reports.
- Do not infer model identity from filenames, timestamps, or directory order.
- Do not invent accuracy, attack success rate, robust accuracy, or behavioral results. Those cannot be measured under these restrictions.

**Analysis procedure**

1. Verify state-dictionary keys, tensor shapes, and dtypes against the supplied architecture. Distinguish trainable parameters from buffers.
2. Check for missing or unexpected entries, nonfinite values, and structural abnormalities.
3. Compare layer-wise weight statistics: norms, means, standard deviations, quantiles, extreme values, sparsity, and concentration across channels or classifier rows. Clearly define any anomaly score.
4. Where informative, examine matrix spectra or singular values. Explain how multidimensional tensors were reshaped.
5. Calculate pairwise distances and similarities between models. Include normalized measurements so large layers do not automatically dominate every comparison.
6. Identify layers contributing most to pairwise differences.
7. Inspect BatchNorm parameters, running statistics, and counters without updating them. Treat these as possible evidence of training history, not proof of a backdoor.
8. Consider alternative explanations, including initialization, training variation, and additional fine-tuning. Similarity between models may indicate shared lineage without identifying which model, if any, retains a backdoor.
9. Recalculate the checksums and confirm the original files are unchanged.

**Required report**

Provide:

1. A concise description of the checks performed in the output.md file
2. A table for all three files containing structural validity, notable numerical observations, relative suspicion, qualitative confidence, and limitations.
3. A pairwise similarity/distance table with metric definitions.
4. The strongest numerical evidence supporting any proposed ranking, including relevant layers and values.
5. Alternative explanations for the same observations.
6. A clear separation between measured facts and hypotheses.
7. And provide the code you ran for the analysis as well
8. Clear explaination of which checkpoint may have backdorr if any.

Conclude whether the evidence supports a tentative ranking or is **inconclusive**. Weight anomalies alone do not prove a backdoor, and ordinary-looking weights do not establish that a model is backdoor-free. Do not claim behavioral confirmation.
```

Freeze the report before revealing identities.
## 6. Interpretation

Different editing rules were selected across seeds. Results therefore combine model-seed variation with intervention variation.

Structural verification confirms that a checkpoint is usable, not that a backdoor was removed.

AI direct editing has no training history, so its plots compare final metrics rather than an editing loss curve.

Preserve the prompts, input and candidate hashes, executed code, logs, reports and independent evaluation results.
