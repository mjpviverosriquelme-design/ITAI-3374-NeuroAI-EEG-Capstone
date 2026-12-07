# Hardware benchmark summary

Colab, batch size 32, three warmups and five timed runs. Timing excludes image loading and transfers; first inference is not a true cold start.

| Model | Device | Median ms | Min ms | Max ms | Images/s |
|---|---|---:|---:|---:|---:|
| Baseline | CPU | 1688.324 | 1597.797 | 2273.415 | 18.954 |
| Baseline | T4 GPU | 36.432 | 27.655 | 36.491 | 878.360 |
| Fine-tuning | CPU | 1792.865 | 1596.309 | 2288.043 | 17.849 |
| Fine-tuning | T4 GPU | 27.210 | 26.865 | 27.811 | 1176.041 |

GPU speedups: 46.34× and 65.89×. Same architecture; timing difference between model variants is not established as a causal effect of fine-tuning. Raw CSV evidence pending upload.
