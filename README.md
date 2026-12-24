# Correct or Adapt?

**LLM-based spelling correction versus Noise-Augmented Training for Customer Intent Classification**

Arwa Alafifi, Raghad Almfarriji, and Raghad Alshabhee

## Overview

This study compares three systems for intent classification on BANKING77.

| System | Approach |
| --- | --- |
| A | DistilBERT trained on original messages |
| B | Qwen spelling correction followed by the corresponding frozen System A classifier |
| C | DistilBERT trained on original and synthetically perturbed messages |

The official test partition contains 3,080 messages. Each of the original, synthetic, and human-derived conditions uses the same message identifiers, across three training seeds. The final evaluation contains 27 system/seed/condition combinations and 83,160 predictions. We report accuracy, Macro-F1, paired bootstrap intervals, correction harm and rescue, latency, and sensitivity analyses. A separate exploratory manual review assessed meaning preservation for 30 input–correction pairs.

## Repository status

**Private review candidate, 24 December 2026.** This archive contains output-cleared copies of five available notebooks and saved aggregate results. The original code cells have been retained. Non-heading Markdown, embedded images, execution outputs and notebook metadata were removed for this review copy.

The notebooks were developed in Google Colab and use the authors' original Drive paths and staged runtime state. Some cells have execution flags enabled in the source. Do not use Run All on the review copies. Inspect paths, access gates and dependencies before executing any cell. Use an isolated output location for reproduction and preserve the frozen study artifacts.

This is not yet a complete, standalone reproduction package. The final execution notebooks for training, correction, classification evaluation, statistical analysis and the additional intent-exclusion analysis must be reconciled with the team's saved evidence before release. The freeze notebook contains audited definitions and configuration evidence, but does not replace the actual run notebooks.

## Contents and workflow

| File | Purpose |
| --- | --- |
| `notebooks/Correct_or_Adapt.ipynb` | Development history: dataset preparation, perturbation, baseline feasibility, correction pipeline, audits, classifier definitions, validation timing and prompt selection |
| `notebooks/Correct_or_Adapt_Learning_Rate_Selection.ipynb` | System A learning-rate selection |
| `notebooks/Correct_or_Adapt_Augmentation_Ratio_Selection.ipynb` | System C augmentation-share selection |
| `notebooks/Correct_or_Adapt_Final_Configuration_v4_clean.ipynb` | Configuration verification and freeze |
| `notebooks/Correct_or_Adapt_Correction_Harm_and_Meaning_Preservation_Final.ipynb` | Quantitative harm/rescue and manual meaning-preservation analysis using existing predictions |
| `config/frozen_settings_summary.json` | Documentation-only summary extracted from the frozen configuration |
| `results/` | Saved aggregate evaluation, statistical, coverage, sensitivity, and meaning-preservation results |
| `REVIEW_CHECKLIST.md` | Outstanding source and access checks |
| `SHA256SUMS.txt` | Checksums of included files |

The intended experimental order is dataset preparation and generator validation; validation-only selection of learning rate, augmentation share and correction prompt; final configuration freeze; independent final classifier training and test-set correction; final paired classification evaluation; statistical and sensitivity analyses; and manual meaning-preservation assessment. The preliminary baseline feasibility experiment appears in the development notebook and is separate from the final validation-based configuration selection.

### Frozen settings

- BANKING77 revision: `5724874eb34f7571b611868e14cba91202b9b2a9`; 77 intent labels.
- Classifier: `distilbert/distilbert-base-uncased`, revision `12040accade4e8a0f71eabdb258fecc2e7e948be`.
- Corrector: `Qwen/Qwen2.5-3B-Instruct`, revision `aa8e72537993ba99e69dfaafa59ed015b17504d1`; selected prompt P3, FP16, greedy decoding, maximum new tokens equal to input tokens + 16.
- 8,902 original training messages and 999 messages per validation condition after exclusions; seeds 1, 2 and 3.
- Learning rate 5e-5; 1,671 optimizer steps, evaluation and saving every 557 steps. System C uses 3,815 synthetic copies (30% of its 12,717-message training pool).
- 10,000 paired bootstrap resamples, seed 42, 95% percentile intervals and Holm adjustment for primary comparisons.
- Tesla T4, inference batch size 1; ten warm-up messages per system/seed/session.

### Runtime and input requirements

The authors used Google Colab with Tesla T4 GPUs for model training and correction. The frozen manifest records a CPU metadata-verification snapshot with Python 3.13.18, transformers 5.24.0, datasets 4.8.5, accelerate 1.16.0 and scikit-learn 1.6.1. The GPU tuning evidence records torch 2.14.1+cu130 and transformers 5.24.0. The CPU snapshot and GPU runtime are distinct; do not install the CPU torch build as a CUDA environment. Consult the actual saved run environment before attempting reproduction.

The historical notebooks require saved split and dataset manifests, generator settings, model checkpoints, correction caches and prediction files at their configured paths. The configuration summary here is for documentation and cannot replace the original frozen manifest. Exact reproduction requires access to the original verified inputs and runtime artifacts, in addition to the missing execution notebooks.

## Data availability and restrictions

- BANKING77: [PolyAI/banking77](https://huggingface.co/datasets/PolyAI/banking77), using the pinned dataset revision above. The project records its CC BY 4.0 license. Obtain the benchmark from the original provider and retain its attribution.
- Human-derived spelling errors: Birkbeck spelling-error corpus, Oxford Text Archive resource 0643. The team did not independently establish redistribution rights for the compiled misspelling lookup and its restricted derived texts. Obtain the source through its original provider and confirm applicable permissions before use.
- The raw restricted corpus, lookup, private test data, corrected texts, message-level predictions, reviewer worksheets, independent judgments, private mapping, and model weights are not included as separate artifacts in this review archive.
- The original code may contain research-specific paths, identifiers or example literals. Review the source before any external release, remove any sensitive material, and confirm team approval. Do not publish the original project/private Drive folders.

## Saved results

The supplied aggregate files originate from the executed project. The final meaning review found preservation in 30/30 sampled pairs, including 23 changed texts, with 100% observed agreement and zero disagreements. These descriptive results do not estimate the population preservation rate.

The additional intent-changed exclusion results currently reported in the paper require the evaluator's saved analysis before they can be added to this package. No new experiments were executed to make this archive. The official frozen results were not modified.

To check archive integrity after extraction on a system with coreutils:

```bash
sha256sum -c SHA256SUMS.txt
```

This verifies included file bytes, not an end-to-end rerun of the experiments.
