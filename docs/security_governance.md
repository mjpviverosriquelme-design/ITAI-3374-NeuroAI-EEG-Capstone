# Security and governance

NIST AI RMF: GOVERN (owner and intended use), MAP (data and user boundaries), MEASURE (independent evaluation, errors and timing), MANAGE (controls and incident response).

Academic-only conditional recommendation, not formal clinical approval. Public PhysioNet data only. No demographic fairness claim. Fine-tuned model made 41 errors on 300 holdout images; an incorrect high-softmax example demonstrates that scores are not calibrated certainty.

Project owner reviews errors, stops inappropriate use, maintains backups and documents incidents. Proposed controls: identity, least privilege, authorization before restricted data retrieval, dependency patching, safe logs, secrets management, checksum verification and monitoring. Prototype authorization is simulated, not production authentication. Invalid-input and unauthorized-request execution evidence pending review.
