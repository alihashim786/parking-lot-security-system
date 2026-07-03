# 📊 Results & Evaluation

Real inputs and real model outputs produced by the Parking Lot Security System. All media referenced here lives in [`../media`](../media) and [`images/`](images).

---

## 1. Suspicious-Behavior Detection (Parking Lot)

**Scenario:** overhead CCTV of a dense motorbike parking lot; a person interacts with a bike among dozens of near-identical bikes.

| Input (raw CCTV) | Output (AI detection) |
|---|---|
| Crowded lot, no annotations | Person tracked (green), bikes detected (blue), live status overlay |

![Input vs Output](images/parking-input-output.png)

**What the demo shows**
- Correct separation of the **person** from the surrounding **bikes** in a highly cluttered scene.
- Stable tracking IDs as the person moves and partially occludes bikes.
- Continuous evaluation of person-to-bike proximity feeding the behavior state machine.

▶️ Motion demo: [`media/parking-lot-demo.gif`](../media/parking-lot-demo.gif) · Full clip: [`media/parking-lot-demo.mp4`](../media/parking-lot-demo.mp4)

---

## 2. Helmet Detection — Training Progression

The helmet model was trained and evaluated across checkpoints. The clearest result is the jump between **25** and **100** epochs on the same frame:

| Checkpoint | Riders detected | Confidence | Notes |
|-----------|-----------------|------------|-------|
| **25 epochs** | 1 of 2 | ~0.80 | Misses the second rider |
| **100 epochs** | 2 of 2 | ~0.91 / ~0.80 | Detects both riders reliably |
| *later checkpoint* | 2 of 2 | high | Higher recall but began producing occasional false positives → **100 epochs selected** as the best trade-off |

![Epoch comparison](images/helmet-epoch-still.png)

**Takeaway:** continued training measurably improved recall; evaluating multiple checkpoints (rather than assuming "more epochs = better") was necessary to pick the model with the best precision/recall balance.

▶️ Motion comparison: [`media/helmet-epoch-comparison.gif`](../media/helmet-epoch-comparison.gif)

---

## 3. Helmet Detection — In Traffic

The selected model detecting helmets on live bridge/traffic footage:

▶️ [`media/helmet-detection.gif`](../media/helmet-detection.gif) · Full clip: [`media/helmet-detection.mp4`](../media/helmet-detection.mp4)

- Detects multiple riders' helmets simultaneously.
- High confidence on clear, front-facing helmets.

---

## 4. Helmet Detection — Generalization to CCTV

The same model, trained on traffic imagery, applied to overhead **parking-lot CCTV**:

![Helmet on CCTV](images/helmet-cctv-still.png)

- Correctly detects helmets on people present in the lot.
- Does **not** fire on the empty lot or parked bikes (no false positives on background), which is important for a low-noise alerting system.

▶️ [`media/helmet-on-cctv.gif`](../media/helmet-on-cctv.gif) · Full clip: [`media/helmet-on-cctv.mp4`](../media/helmet-on-cctv.mp4)

---

## 5. Qualitative Summary

| Capability | Result |
|-----------|--------|
| Person/bike detection in cluttered CCTV | ✅ Reliable |
| Multi-object tracking through occlusion | ✅ Stable IDs (Kalman instability resolved) |
| Bike-owner identity matching | ✅ Flags unauthorized access |
| Behavior escalation (time-based) | ✅ Suppresses passer-by false alarms |
| Automatic evidence capture | ✅ Hands-free |
| Custom helmet model | ✅ 1 → all riders (25 → 100 epochs) |
| Generalization to new camera views | ✅ Traffic → CCTV |
| Cloud cost efficiency | ✅ Spot + failover + throttling |
| Real-world validation | 🚀 Pitched for deployment at AIR University & NASTP Rawalpindi |

*Note: quantitative accuracy metrics (mAP, precision/recall tables) were computed internally at Camsense and are not published here, in line with the repository's confidentiality scope.*
