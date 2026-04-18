# Team Paradise at SMM4H-HeaRD 2026 — Task 3

System description for **SMM4H-HeaRD 2026, Task 3: Estimating Flu Vaccine Effectiveness from Social Media Posts**.

| Metric | Score |
|---|---|
| Subtask 1 — Flu Vaccination Status (Micro-F1) | **0.8434** |
| Subtask 2 — Flu Test Result (Micro-F1) | **0.8936** |
| Codabench ID | 675165 |

---

## Task Overview

The goal is to mine X (Twitter) for self-reported flu-related information to approximate the CDC's test-negative design for vaccine effectiveness (VE) estimation:

```
OR = (Vac-Pos / Vac-Neg) ÷ (Unvac-Pos / Unvac-Neg)
VE = 1 − OR
```

**Subtask 1 — Flu Vaccination Status:** Classify tweets into one of 5 labels:
`Currently-Vaccinated`, `Currently-Unvaccinated`, `Previously-Vaccinated`, `Possibly-Vaccinated`, `Other`

**Subtask 2 — Flu Test Result:** Classify tweets into one of 5 labels:
`Currently-Positive`, `Currently-Negative`, `Previously-Positive`, `Previously-Negative`, `Other`

---

## Our Approach: Three-Stage Hybrid Pipeline

```
Tweet Text + created_at timestamp
         │
         ▼
┌─────────────────────────────────────────┐
│  Stage 1: twitter-RoBERTa Fine-Tuned   │
│  cardiffnlp/twitter-roberta-base-2022  │
│  124M params · Weighted cross-entropy  │
│  → 5-class softmax probability vector  │
└──────────────────┬──────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────┐
│  Stage 2: Temporal Resolver            │
│  Rule-based · tweet date + keywords    │
│  Corrects Currently↔Previously         │
└──────────────────┬──────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────┐
│  Stage 3: Linguistic Post-Processor    │
│  Sarcasm · Caregiver · Non-human flu   │
│  Overrides to "Other" when matched     │
└──────────────────┬──────────────────────┘
                   │
                   ▼
           Final Predicted Label
```

---

## Key Hyperparameters

| Parameter | Value |
|---|---|
| Base model | `cardiffnlp/twitter-roberta-base-2022-154m` |
| Max token length | 128 |
| Batch size | 16 |
| Learning rate | 2e-5 |
| Warmup ratio | 10% |
| Dropout | 0.3 |
| Classifier head | Linear(768→256) + GELU + Linear(256→5) |
| Class weights | Balanced (sklearn) |
| Early stopping | Patience = 3 on dev Micro-F1 |
| Hardware | Tesla T4 16GB (Google Colab) |
| Framework | PyTorch + HuggingFace Transformers |

---

## Repository Structure

```
SMM4H_TASK3/
├── README.md
├── code.ipynb                  # Full pipeline (unexecuted)
├── requirements.txt
└── data/
    └── sample_submission/
        ├── flu_vaccination.csv     # Subtask 1 submission format
        └── flu_test_result.csv     # Subtask 2 submission format
```

> **Note:** Tweet data is not included due to Twitter Terms of Service. Register for the shared task at [Codabench](https://www.codabench.org/competitions/14035/) to obtain the dataset.

---

## Submission Format

**flu_vaccination.csv** (Subtask 1):
```
id,label
1331674986273148928,Currently-Vaccinated
1338134663584477191,Other
...
```

**flu_test_result.csv** (Subtask 2):
```
id,label
1343987819966959616,Other
1332011170107183104,Currently-Positive
...
```

Submit both as a ZIP file to [Codabench](https://www.codabench.org/competitions/14035/).

---

## Results

### Subtask 1 — Flu Vaccination Status (Official Test)

| Label | Precision | Recall | F1 |
|---|---|---|---|
| Other | 0.9568 | 0.8762 | 0.9147 |
| Currently-Vaccinated | 0.8062 | 0.8966 | 0.8490 |
| Currently-Unvaccinated | 0.9015 | 0.8380 | 0.8686 |
| Possibly-Vaccinated | 0.6463 | 0.8154 | 0.7211 |
| Previously-Vaccinated | 0.6176 | 0.5676 | 0.5915 |
| **Micro-F1** | | | **0.8434** |

### Subtask 2 — Flu Test Result (Official Test)

| Label | Precision | Recall | F1 |
|---|---|---|---|
| Other | 0.9639 | 0.9303 | 0.9468 |
| Currently-Positive | 0.7368 | 0.7778 | 0.7568 |
| Currently-Negative | 0.7500 | 0.6522 | 0.6977 |
| Previously-Positive | 0.5556 | 0.6250 | 0.5882 |
| Previously-Negative | 0.7750 | 0.9688 | 0.8611 |
| **Micro-F1** | | | **0.8936** |

---

## Citation

If you use this work, please cite:

```bibtex
@inproceedings{goyal2026paradise,
  title     = {Team Paradise at {SMM4H}-{HeaRD} 2026: A Three-Stage Hybrid Pipeline 
               for Flu Vaccine Effectiveness Estimation from Social Media},
  author    = {Goyal, Dhruv},
  booktitle = {Proceedings of the 11th Social Media Mining for Health Workshop},
  year      = {2026}
}
```

Also cite the shared task overview:
```bibtex
@inproceedings{xu2026smm4h,
  title     = {{SMM4H}-{HeaRD} 2026 Shared Task Overview},
  author    = {Xu, Dongfang and others},
  booktitle = {Proceedings of the 11th Social Media Mining for Health Workshop},
  year      = {2026}
}
```

---

## Contact

**Dhruv Goyal** · TIET Patiala  
Task organizer: Dongfang Xu — [xudffaint@gmail.com](mailto:xudffaint@gmail.com)  
Shared task: [https://www.codabench.org/competitions/14035/](https://www.codabench.org/competitions/14035/)  
Baseline paper: [https://www.medrxiv.org/content/10.1101/2025.03.26.25324701v1](https://www.medrxiv.org/content/10.1101/2025.03.26.25324701v1)
