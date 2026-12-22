# Adi Mendelowitz

[![Website](https://img.shields.io/badge/website-adimendelowitz.dev-2b6cb0)](https://adimendelowitz.dev)
[![Blog](https://img.shields.io/badge/blog-blog.adimendelowitz.dev-2b6cb0)](https://blog.adimendelowitz.dev)
[![TMLR 2026 paper](https://img.shields.io/badge/paper-TMLR%202026-b31b1b)](https://openreview.net/forum?id=aiUZ2y8UNl)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-adimendelowitz-2b6cb0)](https://www.linkedin.com/in/adimendelowitz)

**Applied ML and senior data scientist. Forecasting, reliability, research.**

Six years of production machine learning, most of it on telemetry from millions of solar inverters and batteries, and a sole-author paper published in TMLR (2026). Every project below links to its code, tests and results.

## At a glance

| Project | Area | Headline result |
| :-- | :-- | :-- |
| [cd-ci-patchtst](https://github.com/AdiMendelowitz/cd-ci-patchtst) | Forecasting research, TMLR (2026) | Equal accuracy within ±1% at 6.7x lower training cost |
| [static-malware-detection](https://github.com/AdiMendelowitz/static-malware-detection) | PySpark, XGBoost, MLflow | 82.90% detected at 0.060% benign flagged, ROC AUC 0.9972 |
| [applied-ml](https://github.com/AdiMendelowitz/applied-ml) | Computer vision, robustness | 47.24% under PGD-20 where the undefended model holds 0.00% |
| [ab-test-forensics](https://github.com/AdiMendelowitz/ab-test-forensics) | Experimentation | Three ways a test reaches the wrong call, each measured and fixed |
| [agentic-equity-research](https://github.com/AdiMendelowitz/agentic-equity-research) | LLM agents, evaluation | 0.565 balanced accuracy on a planted signal, 86.0% of tokens free |
| [instrumented_skills](https://github.com/AdiMendelowitz/instrumented_skills) | Agent tooling | Six skills that read their last log before acting |

## Selected work

### [cd-ci-patchtst](https://github.com/AdiMendelowitz/cd-ci-patchtst)

<sub>#time-series-forecasting #transformers #controlled-experiments #reproducible-research</sub>

My TMLR (2026) paper asks whether letting PatchTST see every channel at once is worth what it costs to train.

- Across every controlled setting, the two training modes stayed within ±1% of each other on test error.
- A channel-dependent epoch on ECL took 6.7 times as long, 956 s against 143 s on a T4.
- 639 training runs, and every number in the paper rebuilds in under a minute on a CPU.

<p align="center">
  <img src="https://raw.githubusercontent.com/AdiMendelowitz/cd-ci-patchtst/main/paper/figures/heatmap.png" width="360" alt="Ratio of channel-dependent to channel-independent test error across nine synthetic settings, three channel counts by three correlation strengths. Every cell lies between 0.998 and 1.006, so neither mode is meaningfully more accurate.">
</p>

### [static-malware-detection](https://github.com/AdiMendelowitz/static-malware-detection)

<sub>#pyspark #databricks #xgboost #mlflow #temporal-evaluation</sub>

An XGBoost classifier for Windows malware, built with PySpark on Databricks from 640,000 EMBER2024 records with 2,568 features each, tracked in MLflow and promoted through a Unity Catalog gate.

- At a threshold frozen before scoring, it detects 82.90% of malware on test weeks 53 to 64 while flagging 0.060% of benign files.
- ROC AUC on the test weeks is 0.9972.
- It detects 0.99% of the challenge files dated in those weeks, reported beside the headline.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AdiMendelowitz/static-malware-detection/main/assets/hero-dark.svg">
    <img src="https://raw.githubusercontent.com/AdiMendelowitz/static-malware-detection/main/assets/hero-light.svg" width="520" alt="At a threshold frozen before scoring, 82.90% of malware detected and 0.060% of benign files flagged on test weeks 53 to 64, and 0.99% of challenge files detected in the same weeks.">
  </picture>
</p>

### [applied-ml](https://github.com/AdiMendelowitz/applied-ml)

<sub>#computer-vision #adversarial-robustness #model-compression #pytorch</sub>

PyTorch and NumPy implementations across computer vision, adversarial attacks and forecasting, with 233 tests.

- A ResNet-18 trained from scratch reaches 93.43% on CIFAR-10.
- After PGD adversarial training it holds 47.24% under PGD-20, where the undefended model holds 0.00%.
- Static INT8 quantisation makes it 3.95 times smaller and 1.52 times faster at the same accuracy.

<p align="center">
  <img src="https://raw.githubusercontent.com/AdiMendelowitz/applied-ml/main/adversarial-ml-toolkit/experiments/results/fgsm_examples_by_eps.png" width="480" alt="Ten CIFAR-10 images attacked with FGSM at increasing strength, from 2/255 to 16/255. The changes are barely visible, yet almost every prediction flips to a wrong class.">
</p>

### [ab-test-forensics](https://github.com/AdiMendelowitz/ab-test-forensics)

<sub>#experimentation #delta-method #power-analysis #simulation</sub>

Three case studies of A/B tests that reach the wrong decision, each on data with a known ground truth so the damage can be measured. The [blog series](https://blog.adimendelowitz.dev/) walks through each one.

- Lost scan logs take false positives from 5.1% to 10.7%, measured over 5,000 simulated experiments per scenario.
- Testing impressions as independent rejects a true null in 16.8% of 400 A/A splits of real readers, where the user-level delta method keeps 4.5%.
- An hour-level test on real hourly load rejects 53.0%, where the epoch jackknife keeps 4.8%.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AdiMendelowitz/ab-test-forensics/main/.github/readme/dark/stats.svg">
    <img src="https://raw.githubusercontent.com/AdiMendelowitz/ab-test-forensics/main/.github/readme/light/stats.svg" width="640" alt="Case 01 dashboard 10.7% false positives; Case 02 per impression 16.8%; Case 03 per hour 53.0%; all at nominal 5%. Case 01 SRM on scans chi-square 85.6; routing chi-square 0.38.">
  </picture>
</p>

### [agentic-equity-research](https://github.com/AdiMendelowitz/agentic-equity-research)

<sub>#llm-agents #evaluation #calibration #cost-control</sub>

A five-agent LangGraph research pipeline behind a calibrated ML gate that may abstain, with an [evaluation report](https://adimendelowitz.github.io/agentic-equity-research/) rebuilt on every push.

- In a pre-registered control the harness finds a planted signal at 0.565 balanced accuracy over 46 seeds, and scores 0.516 when none is planted.
- The gate is a LightGBM and logistic-regression ensemble on 37 features, calibrated out of fold, with a 15% holdout behind purged folds.
- Model calls are routed like orders, and free providers served 86.0% of 16.3M tokens across 7,033 calls.

```mermaid
flowchart LR
    A[Indicators] --> B[Five agents] --> C[Synthesis] --> D{ML gate}
    D --> E[Prediction]
    D -.-> F[Abstain]
```

### [instrumented_skills](https://github.com/AdiMendelowitz/instrumented_skills)

<sub>#agent-workflows #evals #retrieval #session-memory</sub>

Six Claude Code skills that write their state to disk and read it back before acting, so the next session starts from what the last one settled. The [blog series](https://blog.adimendelowitz.dev/skills/intro.html) explains each one.

- BM25 search over the logs with the standard library only, and no model call.
- Tested in CI on Linux and Windows with Python 3.12, 3.13 and 3.15.

```mermaid
flowchart LR
    A[Read the log] --> B[Do the work]
    B --> C[Update the log]
    C -. next session .-> A
```

## Background

- B.Sc. in Mathematics, then six years of production ML.
- At SolarEdge I built a real-time thermal estimation system that cut overheating incidents 30% fleet-wide, traced a field failure to a heatsink defect and cut those failures 60%, then led the fleet data team monitoring millions of inverters and batteries.
- At GE Healthcare I managed the continuous learning cycle for models on clinical speech and text.
- Tools I use most: Python, SQL, PyTorch, scikit-learn, statsmodels, PySpark, Databricks, MLflow and AWS.

## Contact

The quickest way to reach me is [LinkedIn](https://www.linkedin.com/in/adimendelowitz) or the contact section of [adimendelowitz.dev](https://adimendelowitz.dev).
