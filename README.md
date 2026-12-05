### Hi, I'm Maria

Biomedical engineering student at Bauman Moscow State Technical University.
I work on face recognition and biometrics, and mostly on one question:
**how do you measure whether a recognition system actually works?**

- Biometrics internship (summer 2026): evaluated a commercial face recognition system,
  FAR/FRR and EER, threshold choice for different scenarios, robustness to image defects.
- Interested in computer vision / ML engineering with a product angle, and in systems analysis.

#### Featured project

**[face-verification-benchmark](https://github.com/marrxse/face-verification-benchmark)**:
reproducible evaluation of face verification with confidence intervals, not single numbers.

- ArcFace (InsightFace `buffalo_l`) on LFW: 10-fold accuracy **99.82 % ± 0.19** (published 99.83 %), EER 0.30 %.
- 16 image defects on 6000 pairs: only 3 raise EER significantly (paired bootstrap).
  Strong sensor noise mainly breaks face *detection*: counting lost pairs, FRR grows from 0.67 % to 5.13 %.

#### Next

- FAR growth with gallery size (1:N identification)
- Liveness and presentation-attack detection

#### Stack

Python · NumPy · InsightFace · ONNX Runtime · Matplotlib · pytest · Hypothesis · GitHub Actions
