# Experimental results

Final holdout: 10 participants, 300 spectrograms (15 per eye state per participant).

| Metric | Baseline | Fine-tuning |
|---|---:|---:|
| Accuracy | 75.33% | 86.33% |
| Macro F1 | 0.7528 | 0.8624 |
| Correct | 226 | 259 |
| Incorrect | 74 | 41 |

Confusion matrices (rows actual, columns predicted; Open, Closed): baseline [[106,44],[30,120]], fine-tuning [[117,33],[8,142]]. Paired participant-level mean gain 11 percentage points; t(9)=4.7143, p=0.001098, 95% CI [5.72,16.28] pp; exploratory post hoc analysis. No clinical or population-level validation. Original experimental CSVs and figures are pending upload.
