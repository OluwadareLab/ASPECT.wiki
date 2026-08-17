# Execution Instructions

This page documents all runnable scripts in the `SpliceRead` repository along with their purpose, expected inputs, outputs, and example commands.

### Step 1: Binary-Class Model Training
```bash
./run_training_docker.sh start -d <dataset> -g <gpu_id> -t <num_trials>
```

**Parameters:**
- `-d`: Dataset name (`cassette_vs_alt_three`, `cassette_vs_alt_five`, `alt_three_vs_alt_five`, `constitutive_vs_cassette`, `constitutive_vs_alt_three`, `constitutive_vs_alt_five`)
- `-g`: GPU ID (e.g., `0` or `1`)
- `-t`: Number of Optuna trials (e.g., `20`)

**Configuration:**
- **Data Path**: Edit `DATASET_PATH` on line 187 in `run_training_docker.sh` (default: `/app/data_preprocessing/balanced_binary_datasets/${DATASET}`)
- **Output Directory**: Edit `RESULTS_DIR` on line 26 in `run_training_docker.sh` (default: `/app/binary_model_training/result_mn`)

**Example:**
```bash
./run_training_docker.sh start -d cassette_vs_alt_three -g 0 -t 20
```

**View logs:** `./run_training_docker.sh logs`  
**Check status:** `./run_training_docker.sh status`  
**Stop training:** `./run_training_docker.sh stop`

### Step 2: Train Hierarchical Cascade Models

Trains the full model set for all five events:

1. root **5-class** model
2. all **4-class** subset models
3. all **3-class** subset models
4. all **2-class (binary)** subset models

```bash
docker run --rm --gpus all \
  -v $(pwd):/app \
  -w /app \
  -e DATA_DIR=/app/cancer_derived_data \
  -e MODELS_DIR=/app/cancer_models \
  -e USE_OPTUNA=True \
  -e OPTUNA_TRIALS=15 \
  -e USE_CLASS_WEIGHTS=True \
  -e OPTUNA_TARGET_METRIC=auto \
  -e MODEL_MAX_LENGTH=256 \
  -e TRAIN_BS=32 \
  -e EVAL_BS=32 \
  -e USE_WANDB=False \
  aspect-gpu \
  bash training/train_all_cascade_models.sh
```

**Example (GPU 0, 20 Optuna trials):**

```bash
docker run --rm --gpus '"device=0"' \
  -v $(pwd):/app \
  -w /app \
  -e DATA_DIR=/app/cancer_derived_data \
  -e MODELS_DIR=/app/cancer_models \
  -e OPTUNA_TRIALS=20 \
  -e USE_CLASS_WEIGHTS=True \
  -e USE_WANDB=False \
  aspect-gpu \
  bash training/train_all_cascade_models.sh
```

**Train one model only:**

```bash
docker run --rm --gpus all \
  -v $(pwd):/app \
  -w /app \
  -e RESULTS_DIR=/app/cancer_models/multi_class_datasets \
  aspect-gpu \
  python training/train_classifier.py \
    --data_path /app/cancer_derived_data/multi_class_datasets \
    --use_optuna True \
    --optuna_trials 15 \
    --use_class_weights True \
    --model_max_length 256 \
    --per_device_train_batch_size 32 \
    --per_device_eval_batch_size 32 \
    --use_wandb False
```

Checkpoints are written under `cancer_models/`. Existing `best_model/` directories are skipped.

---

### Step 3: Hierarchical Inference

Input CSV columns:

| Column | Required | Description |
|--------|----------|-------------|
| `sequence` | yes | DNA sequence |
| `splice_type` | no | Ground truth (`AA/AD/ES/ME/RI`) for metrics |

**Internal test split (using Zenodo data + models):**

```bash
docker run --rm --gpus all \
  -v $(pwd):/app \
  -w /app \
  aspect-gpu \
  python inference/hierarchical_cascade.py \
    --input-csv /app/cancer_derived_data/multi_class_datasets/test.csv \
    --models-root /app/cancer_models \
    --training-runs-retrain none \
    --out-dir /app/results/internal_test \
    --write-metrics \
    --device cuda
```

**Holdout / custom CSV:**

```bash
docker run --rm --gpus all \
  -v $(pwd):/app \
  -w /app \
  aspect-gpu \
  python inference/hierarchical_cascade.py \
    --input-csv /app/cancer_derived_data/holdout_BRCA.csv \
    --models-root /app/cancer_models \
    --training-runs-retrain none \
    --out-dir /app/results/holdout_BRCA \
    --write-metrics \
    --device cuda
```

**Default thresholds:**

| Stage | Probability (`τ`) | Normalized entropy (`η`) |
|-------|-------------------|--------------------------|
| 5-class | 0.90 | 0.10 |
| 4-class | 0.90 | 0.18 |
| 3-class | 0.86 | 0.16 |
| 2-class | 0.78 | 0.14 |

Shared margin (`δ`): **0.65**

**Output:**

```text
results/<run>/
├── hierarchical_predictions.csv
├── hierarchical_predictions.jsonl
├── summary.json
├── metrics_summary.json
├── classification_report_stage5.csv
├── classification_report_final.csv
├── confusion_matrix_stage5.png
└── confusion_matrix_final.png
```

---

### Step 4: Evaluate Predictions

```bash
docker run --rm \
  -v $(pwd):/app \
  -w /app \
  aspect-gpu \
  python inference/evaluate_predictions.py \
    --run-dir /app/results/internal_test
```

---

## Citation

If you use ASPECT in your research, please cite our repository:

**Zenodo DOI**: [https://doi.org/10.5281/zenodo.18272796](https://doi.org/10.5281/zenodo.18272796)

---
If any script fails to run, verify that the data/model paths are correctly replaced and that you are running the command from within the Docker container.