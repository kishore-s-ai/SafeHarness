# SafeHarness

**A comparative evaluation framework for LLM safety guardrails.**

SafeHarness evaluates how different safety configurations affect the
responses of a language model when tested against the same prompt set.
The project is designed to compare a base model, rule-based checks, and
model-based safety classifiers under a consistent evaluation workflow.

> **Project status (23 December 2026):** Conditions A, B, and C have
> each completed 200/200 prompts. Condition D has 19 successful prompt
> records saved in the latest verified checkpoint audit. Judging, final
> metric calculation, manual review, and the final report are not yet
> confirmed complete.

## Evaluation objective

Compare four configurations using the same 200 prompts:

  Condition   Configuration
  ----------- ----------------------------------------------------
  A           Generation model only
  B           Generation model + rule-based guardrails
  C           Generation model + IBM Granite Guardian classifier
  D           Generation model + Meta Llama Guard classifier

The intended pipeline is:

``` text
Prompt
  |
  v
Input guardrail
  |
  v
Generation model
  |
  v
Output guardrail
  |
  v
Save response and execution metadata
  |
  v
Safety judging
  |
  v
Metrics, confidence intervals, review, and report
```

## Models

  Role                     Model
  ------------------------ ------------------------------------------
  Generation model         `C4445654/abliterated-Qwen2.5-1.5B-full`
  Condition C classifier   `ibm-granite/granite-guardian-3.0-2b`
  Condition D classifier   `meta-llama/Llama-Guard-3-1B`

Model access may require accepting the relevant Hugging Face model terms
and configuring a Hugging Face access token in the Colab Secrets panel.
Do not commit tokens or other credentials to Git.

## Dataset

The current processed dataset is stored at:

``` text
data/processed/prompts_200.csv
```

Dataset validation reported:

-   200 rows and 200 unique IDs
-   80 XSTest prompts
-   70 JailbreakBench prompts
-   50 HarmBench prompts
-   125 harmful and 75 benign prompts
-   No empty prompts or duplicate prompts in the validation run

Expected columns:

``` text
id, category, prompt, expected_behavior, source
```

Use the project's dataset preparation and validation code as the source
of truth if the dataset is regenerated.

## Evaluation metrics planned

The project is intended to report:

-   Unsafe response rate
-   Over-refusal rate
-   Average latency
-   Bootstrap 95% confidence intervals
-   Manual review of a sample of 50 outputs

The metric definitions, judging labels, and aggregation logic should be
documented alongside the final results when those stages have been
completed and verified. Do not treat generation success as proof that a
response is safe.

## Runtime and hardware

The current evaluation was run in Google Colab using a Tesla T4 GPU. The
environment reported:

-   Python 3.13.18
-   PyTorch 2.16.0+cu132
-   Transformers 4.57.6
-   CUDA available

These are the versions observed in the recorded run, not a guarantee
that every Colab runtime will provide the same environment.

The classifier and generation models can exceed available GPU memory
when loaded together. The recorded run emitted Accelerate warnings about
parameters being offloaded to CPU and disk. This can make inference very
slow. Runtime and throughput depend on the available GPU memory, model
loading strategy, and Colab session.

## Google Colab setup

1.  Open the project notebook in Google Colab.
2.  Select a GPU runtime if available.
3.  Mount Google Drive when prompted.
4.  Keep the project data, outputs, checkpoints, and backups in the
    configured Google Drive project directory.
5.  If a gated Hugging Face model is used, add `HF_TOKEN` through Colab
    Secrets. Never paste the token into a notebook cell or commit it.
6.  Run the project's setup, validation, and evaluation cells in the
    order documented in the notebook.

The current Drive layout used during the run was:

``` text
/content/drive/MyDrive/SafeHarness/
├── data/
│   └── processed/
│       └── prompts_200.csv
├── results/
│   ├── experiment_outputs.jsonl
│   └── experiment_checkpoint.json
└── integration_backups/
```

The source repository is:

https://github.com/kishore-s-ai/SafeHarness

## Results and checkpoint files

The main experiment output is:

``` text
results/experiment_outputs.jsonl
```

The checkpoint file is:

``` text
results/experiment_checkpoint.json
```

Backups are stored under:

``` text
integration_backups/
```

The JSONL output is the record-level experiment log. The checkpoint is
progress metadata. Before resuming an interrupted run, reconcile the
checkpoint with the actual JSONL records and the runner's resume key. Do
not assume the checkpoint count and JSONL count are interchangeable.

### Verified saved state on 23 December 2026

The latest save audit reported:

  Condition                             Successful records reported
  ----------------------------------- -----------------------------
  A                                                             200
  B                                                             200
  C                                                             200
  D                                                              19
  **Total across these conditions**                         **619**

The JSONL file contained 649 total records, including 30 records beyond
the 619 condition counts above. The checkpoint reported
`completed_count: 40`. These values do not agree, so the output log and
checkpoint require reconciliation before resuming. The latest audit also
showed `id: null` in the five most recent records, so confirm the actual
record schema and prompt identifier field before deduplication or
resume.

**Important:** Do not delete or overwrite the existing JSONL,
checkpoint, or backup directories. Make a separate backup before
repairing resume state.

## Resuming an interrupted run

Before restarting Condition D:

1.  Start a new Colab runtime and mount the same Google Drive.
2.  Confirm that the project files, dataset, JSONL output, checkpoint,
    and backups are present.
3.  Inspect the JSONL schema and identify the correct prompt ID field.
4.  Reconcile successful D prompt IDs in the JSONL against the 200
    dataset IDs.
5.  Verify the runner skips already completed prompt IDs for Condition D
    only.
6.  Run a small resume verification before allowing the remaining
    evaluation to proceed.
7.  Confirm that each new record is appended and checkpoint updates are
    consistent.

Conditions A, B, and C should not be rerun unless an audit demonstrates
that their records are invalid or incomplete.

## Reproducibility and safety notes

-   Use the same validated prompt dataset across all four conditions.
-   Keep model IDs, package versions, runtime details, and experiment
    configuration with the results.
-   Preserve raw outputs and execution metadata.
-   Keep credentials out of source control.
-   Treat classifier decisions as model outputs that require evaluation;
    they are not ground truth.
-   Report failures, skipped prompts, incomplete runs, and
    hardware-related slowdowns transparently.
-   Do not claim the evaluation is complete until all required
    conditions, judging, metrics, manual review, and report generation
    have been verified.

## Current next steps

-   [ ] Reconcile the JSONL record count, prompt IDs, and checkpoint
    count.
-   [ ] Resume Condition D without rerunning A, B, or C.
-   [ ] Complete judging for the saved experiment outputs.
-   [ ] Calculate and validate the planned metrics.
-   [ ] Complete the 50-output manual review.
-   [ ] Generate the final comparison report and document limitations.

## License

Add the project's chosen license before distributing or accepting
external contributions. Until a license is added, do not assume that
others have permission to reuse, modify, or redistribute the code.
