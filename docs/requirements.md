# Requirements and acceptance criteria

Intended users: students and academic researchers. Input: preprocessed RGB EEG spectrograms. Output: binary eye-state prediction, uncalibrated softmax score and latency. Not for clinical use.

| Requirement | Proposed target | Observed |
|---|---|---|
| Independent accuracy | ≥80% | 86.33% |
| Macro F1 | ≥0.80 | 0.8624 |
| Final holdout participants | ≥10 | 10 |
| GPU batch median latency | ≤50 ms | 27.21 ms (32 images) |
| GPU throughput | ≥1000 images/s | 1176.04 |
| Participant overlap | None | None reported |
| Local CPU demo | Functional | Demonstrated |
| Invalid input and authorization | Reject | Test evidence pending review |

Targets were proposed retrospectively, not preregistered.
