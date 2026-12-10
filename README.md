# Adi Mendelowitz

[![Website](https://img.shields.io/badge/website-adimendelowitz.dev-2b6cb0)](https://adimendelowitz.dev)
[![Blog](https://img.shields.io/badge/blog-blog.adimendelowitz.dev-2b6cb0)](https://blog.adimendelowitz.dev)
[![TMLR 2026 paper](https://img.shields.io/badge/paper-TMLR%202026-b31b1b)](https://openreview.net/forum?id=aiUZ2y8UNl)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-adimendelowitz-2b6cb0)](https://www.linkedin.com/in/adimendelowitz)

**Applied ML and senior data scientist. Forecasting, reliability, research.**

I have six years of production machine learning behind me, most of it on telemetry from millions of solar inverters and batteries, and a sole-author paper published in TMLR (2026). Each project below links to its code, tests and results, including the results that did not go my way.

## Selected work

### [cd-ci-patchtst](https://github.com/AdiMendelowitz/cd-ci-patchtst)

<sub>#time-series-forecasting #transformers #controlled-experiments #reproducible-research</sub>

My paper in TMLR (2026) asks whether letting a forecasting model look at every channel at once is worth what it costs to train. On controlled synthetic data, accuracy stayed inside a 1% band fixed in advance, while a channel-dependent epoch on the ECL dataset took 6.7 times as long. The cheaper per-channel model was the better choice in every setting I tested, and the repository rebuilds every number in the paper in under a minute on a CPU.

<p align="center">
  <img src="https://raw.githubusercontent.com/AdiMendelowitz/cd-ci-patchtst/main/paper/figures/heatmap.png" width="360" alt="Ratio of channel-dependent to channel-independent test error across nine synthetic settings, three channel counts by three correlation strengths. Every cell lies between 0.998 and 1.006, so neither mode is meaningfully more accurate.">
</p>

### [static-malware-detection](https://github.com/AdiMendelowitz/static-malware-detection)

<sub>#pyspark #databricks #xgboost #mlflow #temporal-evaluation</sub>

An XGBoost classifier for Windows malware, trained on features built with PySpark on Databricks from 640,000 EMBER2024 records and tracked in MLflow, with a promotion gate on the Unity Catalog registry. The decision threshold was frozen on earlier weeks before the twelve test weeks were scored once, and on those weeks it detects 82.90% of malware while flagging 0.060% of benign files. The same model detects only 0.99% of the challenge files dated in those weeks, and the README reports that figure beside the headline, together with how the labels were checked.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AdiMendelowitz/static-malware-detection/main/assets/hero-dark.svg">
    <img src="https://raw.githubusercontent.com/AdiMendelowitz/static-malware-detection/main/assets/hero-light.svg" width="520" alt="At a threshold frozen before scoring, 82.90% of malware detected and 0.060% of benign files flagged on test weeks 53 to 64, and 0.99% of challenge files detected in the same weeks.">
  </picture>
</p>

### [ab-test-forensics](https://github.com/AdiMendelowitz/ab-test-forensics)

<sub>#experimentation #power-analysis #missing-data #simulation</sub>

Case studies of experiments that went wrong, each built on data with a known ground truth so the damage can be measured. In the first case, lost scan logs make the dashboard's reading look like a win, while the analysis of every routed product stays inside the noise. The [blog series](https://blog.adimendelowitz.dev/ab-test-forensics/lost-logs-found-lift-part-1.html) walks through it, with two of three parts published.

<p align="center">
  <img src="https://raw.githubusercontent.com/AdiMendelowitz/ab-test-forensics/main/case_studies/01_lost_logs_found_lift/figures/fig3_naive_vs_itt.png" width="520" alt="The same experiment read on two populations: the analysis of all routed products gives a lift of +1.9% with an interval crossing zero, while the dashboard's population of products with a logged scan gives +5.5%, clearing the +1% ship threshold.">
</p>

### [agentic-equity-research](https://github.com/AdiMendelowitz/agentic-equity-research)

<sub>#evaluation #calibration #llm-agents #cost-control</sub>

A multi-agent equity-research pipeline with cost-governed model routing and a calibrated gate that is allowed to abstain. The part I care about is the evaluation. On recorded output it found no measurable edge, with 342 of 707 resolved calls correct, and a pre-registered control on synthetic prices shows the harness does detect a signal when one exists. It is a research demonstration and gives no investment advice, and its [evaluation report](https://adimendelowitz.github.io/agentic-equity-research/) is rebuilt on every push.

### [applied-ml](https://github.com/AdiMendelowitz/applied-ml)

<sub>#computer-vision #adversarial-robustness #model-compression #pytorch</sub>

PyTorch and NumPy code I wrote across computer vision, adversarial attacks and forecasting, with 233 tests. One result I like is that static INT8 quantisation made a ResNet-18 3.95 times smaller and 1.52 times faster at the same accuracy.

<p align="center">
  <img src="https://raw.githubusercontent.com/AdiMendelowitz/applied-ml/main/adversarial-ml-toolkit/experiments/results/fgsm_examples_by_eps.png" width="480" alt="Ten CIFAR-10 images attacked with FGSM at increasing strength, from 2/255 to 16/255. The changes are barely visible, yet almost every prediction flips to a wrong class.">
</p>

### [instrumented_skills](https://github.com/AdiMendelowitz/instrumented_skills)

<sub>#agent-workflows #evals #adversarial-review #session-memory</sub>

Skills I built so that repeated work on the same file carries over between sessions. Each one logs its state outside the conversation and reads it back before acting, and the [blog series](https://blog.adimendelowitz.dev/skills/intro.html) explains the reasoning behind each.

```mermaid
flowchart LR
    A[Read the log] --> B[Do the work]
    B --> C[Update the log]
    C -. next session .-> A
```

## Background

After a B.Sc. in Mathematics, I spent six years in production ML. At SolarEdge I built a real-time thermal estimation system that cut overheating incidents 30% fleet-wide, traced a severe field failure to a heatsink defect and reduced those failures 60%, and then led the fleet data team monitoring millions of inverters and battery units. Before that, at GE Healthcare, I managed the continuous learning cycle for models on clinical speech and text data.

The tools I use most are Python, SQL, PyTorch, scikit-learn, statsmodels, PySpark, Databricks, MLflow and AWS.

## Contact

The quickest way to reach me is through [LinkedIn](https://www.linkedin.com/in/adimendelowitz) or the contact section of [adimendelowitz.dev](https://adimendelowitz.dev).
