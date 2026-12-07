# System architecture

PhysioNet public EEG (30 participants, 60 EDF recordings) → MNE bandpass 1–45 Hz → four-second windows → STFT (128 samples, overlap 96) → average channel power → RGB spectrograms (224 × 224) → ResNet-18 → Eyes Open / Eyes Closed.

Development: 20 participants (14 train, 3 validation, 3 initial test); final holdout: 10 different participants, 300 images. Each participant contributes 15 images per eye state. Training: Colab Tesla T4. Deployment: local Windows CPU, Streamlit. Academic use only.

```mermaid
flowchart TD
 A[PhysioNet EDF] --> B[MNE preprocessing]
 B --> C[STFT spectrograms]
 C --> D[Participant-level split]
 D --> E[Baseline ResNet-18]
 D --> F[Fine-tuned ResNet-18]
 E --> G[Independent evaluation]
 F --> G
 G --> H[NeuroAI local demo]
```
