# 🏗️ System Architecture

A technical write-up of how the Parking Lot Security System is designed. This document describes the engineering and design decisions; it does **not** contain proprietary source code.

---

## 1. Problem

Motorbike parking lots hold dozens to hundreds of near-identical bikes and are a prime target for theft. Human operators cannot realistically watch many CCTV feeds at once, and simple motion alarms produce far too many false positives (every passer-by triggers them). The system needed to:

1. Detect **people** and **bikes** in crowded, low-quality overhead CCTV.
2. Understand **who is doing what, over time** — not just "motion happened."
3. **Automatically record evidence** of genuinely suspicious activity.
4. Run **continuously and cheaply** on cloud infrastructure.

---

## 2. High-Level Pipeline

```mermaid
flowchart TD
    subgraph Ingest
        A[Kinesis Video Streams<br/>Live CCTV feeds] --> B[Frame Extraction<br/>rate-limited]
    end
    subgraph Perception
        B --> C[YOLOv8 / YOLO11 Detection<br/>person / bike / helmet]
        C --> D[ByteTrack + Kalman<br/>stable track IDs]
        D --> E[MediaPipe Pose<br/>posture / crouch analysis]
    end
    subgraph Reasoning
        E --> O[Bike-Owner Identity Matching<br/>authorized vs unauthorized]
        O --> F[Proximity Analysis<br/>person ↔ bike distance]
        F --> G[Dwell-Time State Machine<br/>Normal→Extended→Suspicious→Critical]
    end
    subgraph Response
        G -->|suspicious| H[Evidence Clip Recorder]
        G -->|critical| I[Alert Dispatch]
        H --> J[(S3 Evidence Storage)]
        I --> K[(SQS Alert Queue)]
    end
```

---

## 3. Perception Layer

### 3.1 Detection — YOLOv8 / YOLO11
- Detects **person**, **motorbike**/**bicycle**, and (via the dedicated module) **helmet** classes.
- Detection was **optimized through fine-tuning and hyperparameter benchmarking across YOLOv8 variants** to pick the best accuracy/speed trade-off for surveillance footage.
- Tuned confidence threshold to balance recall (don't miss a thief) against false positives in cluttered scenes.
- Model is swappable (nano → larger variants) to trade accuracy for speed depending on the deployment hardware.

### 3.2 Tracking — ByteTrack + Kalman Filter
Single-frame detection is not enough — to reason about *behavior*, each person and bike needs a **persistent identity** across time. This is provided by a custom **ByteTrack**-style tracker:

- A **Kalman filter** (constant-velocity model, 8-D state: position, size, and their velocities) predicts where each tracked object will be in the next frame.
- Detections are associated to existing tracks using **IoU-based matching** with a two-stage (high/low confidence) association, which keeps tracks alive through brief occlusions and detector dropouts.
- Tracks have a lifecycle (tentative → confirmed → lost → removed) with a configurable buffer before a lost track is discarded.

This yields stable IDs even when bikes heavily overlap in the frame.

### 3.3 Posture — MediaPipe Pose
- **MediaPipe** pose landmarks are used to classify a person's posture near a bike (e.g. upright vs. crouched/bent-over, which correlates with tampering).
- If pose estimation is unavailable, the system falls back to a **geometric heuristic** based on the person's bounding-box aspect ratio, so the pipeline degrades gracefully instead of failing.

---

## 4. Reasoning Layer — Behavior Over Time

The core insight is that **theft looks like time, not a single frame**. A legitimate owner unlocks a bike and leaves within seconds; a thief lingers, crouches, and works at the lock.

The system measures each tracked person's **proximity** to bikes and how **long** they persist there, then escalates through a state machine:

| Stage | Approx. dwell | Behavior |
|-------|---------------|----------|
| 🟢 **Normal** | up to ~15 s | Brief interaction — expected |
| 🟡 **Extended** | ~30 s | Longer than a typical unlock |
| 🟠 **Suspicious** | ~60 s | Prolonged loitering / tampering posture → **start recording evidence** |
| 🔴 **Critical** | ~120 s | Sustained suspicious activity → **dispatch alert** |

A rolling **suspicion score** aggregates recent alerts (weighted by severity and recency) into an overall scene status of `NORMAL` / `MONITORING` / `SUSPICIOUS`, which is rendered live on each frame. A **quick-test mode** compresses these thresholds so short evaluation clips can exercise the full escalation path.

### 4.1 Bike-Owner Identity Matching
Beyond raw proximity, the system associates a person with the specific bike they interact with and checks that association against expected/authorized ownership. This lets the system distinguish a legitimate owner retrieving their own bike from someone tampering with a bike that isn't theirs, and **flag unauthorized access** as a distinct, higher-priority event.

---

## 5. Response Layer

- **Automatic evidence clips** — when a scene becomes suspicious, the recorder captures an annotated clip (detections, IDs, and status overlay burned in) and persists it, along with a JSON summary of the event (max suspicion score, alert count, duration).
- **Alerting** — critical events are pushed to a message queue for operator notification.
- All artifacts are annotated so a reviewer can immediately see *why* the system flagged the moment.

---

## 6. Helmet-Detection Module

A separate, **custom-trained YOLOv8** model provides helmet-compliance detection (`helmet` / `no_helmet`):

- Trained in-house and evaluated across multiple checkpoints.
- The **25 → 100 epoch** comparison (see [RESULTS.md](docs/RESULTS.md)) demonstrates the value of continued training: recall improved from detecting a single rider to reliably detecting all riders in frame, at higher confidence.
- The model generalizes from traffic imagery to overhead CCTV footage.

---

## 7. Cloud Processing & Cost Optimization

Continuous video inference is expensive, so the deployment pipeline is engineered for **cost and resilience**:

- **AWS SageMaker** for managed model hosting / batch inference.
- **EC2 Spot instances** for cheap GPU/CPU compute, with an **automatic failover orchestrator**: it monitors for Spot interruption notices and migrates work to a backup instance with minimal data loss.
- **Cost-optimization controls** — frame-rate throttling, price ceilings, and instance-type selection keep the hourly cost bounded.
- **S3** for evidence storage and **SQS** for the alert queue.
- **Kinesis Video Streams** for live camera ingestion.

*(Specific account identifiers, resource names, and infrastructure configuration are intentionally omitted from this public repository.)*

---

## 8. Real-World Deployment

The completed system was **pitched for production deployment to AIR University and NASTP Rawalpindi**, validated against live CCTV footage from both sites. This drove several practical requirements reflected in the design: robustness to low-quality overhead camera angles, low false-alarm rates for operator trust, and a cost-bounded cloud pipeline suitable for continuous 24/7 operation.

---

## 9. Design Principles

- **Reason over time, not frames** — dramatically reduces false alarms.
- **Graceful degradation** — every advanced component (pose, GPU, helmet model) has a fallback.
- **Annotate everything** — outputs are self-explanatory for human reviewers.
- **Cost-aware by default** — the cloud layer assumes 24/7 operation on a budget.
