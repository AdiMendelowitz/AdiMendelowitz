# Adi Mendelowitz

[![Website](https://img.shields.io/badge/website-adimendelowitz.dev-2b6cb0)](https://adimendelowitz.dev)
[![Blog](https://img.shields.io/badge/blog-blog.adimendelowitz.dev-2b6cb0)](https://blog.adimendelowitz.dev)
[![TMLR 2026 paper](https://img.shields.io/badge/paper-TMLR%202026-b31b1b)](https://openreview.net/forum?id=aiUZ2y8UNl)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-adimendelowitz-2b6cb0)](https://www.linkedin.com/in/adimendelowitz)

**Senior data scientist and applied ML researcher.**

I have six years of production machine learning behind me, most of it on telemetry from millions of solar inverters and batteries at SolarEdge, where my models fed maintenance, warranty and product decisions. Since December 2025 I have worked as an independent researcher, with a sole-author paper published in TMLR (2026). Each project below has its code, tests and results in the open, and each states its limits beside its headline number.

## At a glance

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AdiMendelowitz/AdiMendelowitz/main/assets/hero-dark.svg">
    <img src="https://raw.githubusercontent.com/AdiMendelowitz/AdiMendelowitz/main/assets/hero-light.svg" width="760" alt="Six research areas with a headline number each: forecasting 6.7x cheaper training at equal accuracy, security ML 82.90% detected at 0.060% false positives, robustness 47.24% from 0.00%, experimentation 16.8% false positives found and fixed, LLM agents 0.565 on a planted signal, six agent skills.">
  </picture>
</p>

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

<sub>Time series forecasting, transformers, controlled experiments. PyTorch.</sub>

My TMLR (2026) paper asks whether letting a PatchTST forecaster see every channel at once is worth what it costs to train. The answer lets a team choose the cheaper model with evidence.

- Across every controlled setting, the two training modes stayed within ±1% of each other on test error.
- A channel-dependent epoch on ECL took 6.7 times as long, 956 s against 143 s on a T4.
- 639 training runs, and every number in the paper rebuilds in under a minute on a CPU.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AdiMendelowitz/AdiMendelowitz/main/assets/paper-dark.svg">
    <img src="https://raw.githubusercontent.com/AdiMendelowitz/AdiMendelowitz/main/assets/paper-light.svg" width="760" alt="Channel-independent PatchTST trains an epoch in 143 s against 956 s, 6.7x less, with test error within 1% in every setting, over 639 GPU runs.">
  </picture>
</p>

### [static-malware-detection](https://github.com/AdiMendelowitz/static-malware-detection)

<sub>Production ML pipeline, temporal evaluation. PySpark, Databricks, XGBoost, MLflow.</sub>

An XGBoost classifier for Windows malware, built with PySpark on Databricks from 640,000 EMBER2024 records with 2,568 features each, tracked in MLflow and promoted through a Unity Catalog gate.

- At a threshold frozen before scoring, it detects 82.90% of malware on test weeks 53 to 64 while flagging 0.060% of benign files.
- ROC AUC on the test weeks is 0.9972.
- It detects 0.99% of the challenge files dated in those weeks, reported beside the headline.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AdiMendelowitz/AdiMendelowitz/main/assets/malware-dark.svg">
    <img src="https://raw.githubusercontent.com/AdiMendelowitz/AdiMendelowitz/main/assets/malware-light.svg" width="760" alt="PySpark to a Delta table, XGBoost tracked in MLflow, a gate and a champion model. 82.90% detected at 0.060% benign flagged, ROC AUC 0.9972, and 0.99% of challenge files detected.">
  </picture>
</p>

### [applied-ml](https://github.com/AdiMendelowitz/applied-ml)

<sub>Computer vision, adversarial robustness, model compression. PyTorch, NumPy.</sub>

PyTorch and NumPy implementations across computer vision, adversarial attacks and forecasting, with 233 tests.

- A ResNet-18 trained from scratch reaches 93.43% on CIFAR-10.
- After PGD adversarial training it holds 47.24% under PGD-20, where the undefended model holds 0.00%.
- Static INT8 quantisation makes it 3.95 times smaller and 1.52 times faster at the same accuracy.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AdiMendelowitz/AdiMendelowitz/main/assets/appml-dark.svg">
    <img src="https://raw.githubusercontent.com/AdiMendelowitz/AdiMendelowitz/main/assets/appml-light.svg" width="760" alt="ResNet-18 at 93.4% clean, 0.00% under PGD-20, 47.24% after PGD training; 3.95x smaller with INT8; 233 tests.">
  </picture>
</p>

### [ab-test-forensics](https://github.com/AdiMendelowitz/ab-test-forensics)

<sub>Experimentation, power analysis, variance estimation. Python, simulation.</sub>

Three case studies of A/B tests that reach the wrong product decision, each on data with a known ground truth so the cost of the error can be measured and the fix shown. The [blog series](https://blog.adimendelowitz.dev/) walks through each one.

- Lost scan logs take false positives from 5.1% to 10.7%, measured over 5,000 simulated experiments per scenario.
- Testing impressions as independent rejects a true null in 16.8% of 400 A/A splits of real readers, where the user-level delta method keeps 4.5%.
- An hour-level test on real hourly load rejects 53.0%, where the epoch jackknife keeps 4.8%.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AdiMendelowitz/AdiMendelowitz/main/assets/ab-dark.svg">
    <img src="https://raw.githubusercontent.com/AdiMendelowitz/AdiMendelowitz/main/assets/ab-light.svg" width="760" alt="False positives at a nominal 5%: 10.7% against 5.1% for lost logs, 16.8% against 4.5% for a ratio metric, 53.0% against 4.8% for time units.">
  </picture>
</p>

### [agentic-equity-research](https://github.com/AdiMendelowitz/agentic-equity-research)

<sub>LLM agents, evaluation, calibration, cost control. LangGraph, LightGBM.</sub>

A five-agent LangGraph research pipeline behind a calibrated ML gate that may abstain, with an [evaluation report](https://adimendelowitz.github.io/agentic-equity-research/) rebuilt on every push.

- In a pre-registered control the harness finds a planted signal at 0.565 balanced accuracy over 46 seeds, and scores 0.516 when none is planted.
- The gate is a LightGBM and logistic-regression ensemble on 37 features, calibrated out of fold, with a 15% holdout behind purged folds.
- Model calls are routed like orders, and free providers served 86.0% of 16.3M tokens across 7,033 calls.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AdiMendelowitz/AdiMendelowitz/main/assets/ag-dark.svg">
    <img src="https://raw.githubusercontent.com/AdiMendelowitz/AdiMendelowitz/main/assets/ag-light.svg" width="760" alt="Indicators feed five agents, synthesis and a calibrated ML gate that predicts or abstains. 0.565 balanced accuracy on a planted signal, 37 features, 86.0% of 16.3M tokens on free models.">
  </picture>
</p>

### [instrumented_skills](https://github.com/AdiMendelowitz/instrumented_skills)

<sub>Developer tooling, retrieval, evaluation. Python standard library.</sub>

Six Claude Code skills that write their state to disk and read it back before acting, so the next session starts from what the last one settled. The [blog series](https://blog.adimendelowitz.dev/skills/intro.html) explains each one.

- BM25 search over the logs with the standard library only, and no model call.
- Tested in CI on Linux and Windows with Python 3.12, 3.13 and 3.15.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AdiMendelowitz/AdiMendelowitz/main/assets/skills-dark.svg">
    <img src="https://raw.githubusercontent.com/AdiMendelowitz/AdiMendelowitz/main/assets/skills-light.svg" width="760" alt="Read the log, do the work, update the log, and the next session starts from what the last one settled. 6 skills, 0 model calls in retrieval, CI on Linux and Windows.">
  </picture>
</p>

## Background

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AdiMendelowitz/AdiMendelowitz/main/assets/background-dark.svg">
    <img src="https://raw.githubusercontent.com/AdiMendelowitz/AdiMendelowitz/main/assets/background-light.svg" width="760" alt="Six years of production ML, millions of inverters and batteries monitored, 30% fewer overheating incidents, 60% fewer of a severe failure, a sole-author TMLR paper with 639 GPU runs, six public research repositories.">
  </picture>
</p>

- Six years of production ML across energy, healthcare and consumer tech, from fleet telemetry and clinical speech data to LLM pipelines.
- At SolarEdge I built a thermal estimation model that cut overheating incidents 30% fleet-wide, traced a severe field failure to a heatsink defect and cut it 60%, and used cohort survival analysis to set a capacity cap that raised mean time between failures from 4.0 to 4.6 years.
- I then led the fleet data team monitoring millions of inverters and batteries, and mentored a team of four to five.
- At GE Healthcare I ran the continuous learning cycle for clinical speech and text models, each release scored against a 10,000-utterance ground truth.
- My research covers forecasting, survival and reliability, anomaly detection, experimentation, computer vision, adversarial robustness, and LLM agents and their evaluation.
- B.Sc. in Mathematics, The Open University of Israel, completed while working full-time.
- English at C1 (IELTS Academic 8.0) and native Hebrew.
- Tools I use most are Python, SQL, PyTorch, scikit-learn, statsmodels, PySpark, Databricks, MLflow and AWS.

## Contact

The quickest way to reach me is [LinkedIn](https://www.linkedin.com/in/adimendelowitz) or the contact section of [adimendelowitz.dev](https://adimendelowitz.dev).
