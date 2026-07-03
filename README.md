<h1 align="center">🅿️ Parking Lot Security System</h1>
<p align="center">
  <b>AI-powered surveillance for motorbike parking lots — real-time theft &amp; suspicious-behavior detection, plus custom helmet-compliance recognition.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Computer%20Vision-YOLOv8%20%7C%20YOLO11-blue" alt="CV">
  <img src="https://img.shields.io/badge/Tracking-ByteTrack%20%2B%20Kalman-8A2BE2" alt="Tracking">
  <img src="https://img.shields.io/badge/Pose-MediaPipe-orange" alt="MediaPipe">
  <img src="https://img.shields.io/badge/Cloud-AWS%20SageMaker%20%7C%20EC2%20Spot-FF9900" alt="AWS">
  <img src="https://img.shields.io/badge/Language-Python-3776AB" alt="Python">
  <img src="https://img.shields.io/badge/Pitched%20for-Production%20Deployment-brightgreen" alt="Deployment">
</p>

<p align="center">
  <img src="media/parking-lot-demo.gif" width="88%" alt="Parking lot detection demo">
</p>

> **About this repository.** This is a **portfolio showcase** of a computer-vision system I built during my internship at **Camsense**. Out of respect for the company's intellectual property, **no proprietary source code, trained model weights, or credentials are included here** — this repo documents the system, the engineering decisions behind it, and demonstrates real input/output results. See [License & Ownership](#-license--ownership).

---

## 📌 Overview

Motorbike parking lots are high-theft environments that are difficult to monitor manually across dozens of CCTV feeds. This project is an **end-to-end intelligent surveillance system** that watches live camera streams, understands what people are doing near parked bikes, and automatically flags and records suspicious activity — so a single operator can supervise many lots at once.

The system combines **object detection**, **multi-object tracking**, and **human-pose analysis** to reason about behavior over time (not just single frames), and runs on a **cost-optimized AWS cloud pipeline** designed to process continuous video affordably.

A second module adds **helmet-compliance detection** using a **custom-trained** model, extending the platform toward road-safety monitoring.

> 🚀 **Real-world impact:** the completed system was **pitched for production deployment to AIR University and NASTP Rawalpindi**, using live CCTV footage from both sites.

---

## ✨ Key Features

- 🏍️ **Person & bike detection** — YOLOv8 / YOLO11 detect people and motorbikes/bicycles in crowded, real-world CCTV scenes.
- 🎯 **Multi-object tracking** — a **ByteTrack** tracker with **Kalman-filter** motion prediction (implemented from scratch) gives every person and bike a stable ID across frames.
- 🧍 **Pose & posture analysis** — **MediaPipe** pose estimation identifies crouching / tampering postures near bikes (with a geometric fallback when pose isn't available).
- ⏱️ **Behavior-over-time reasoning** — proximity + dwell-time logic escalates activity through **Normal → Extended → Suspicious → Critical** stages instead of reacting to single frames.
- 🆔 **Bike-owner identity matching** — associates a person with the bike they interact with to **flag unauthorized access** to someone else's bike.
- 🎥 **Automatic evidence clips** — when a scene turns suspicious, the system records an annotated evidence clip automatically (triggered from MediaPipe pose-detected suspicious postures) and stores it for review.
- 🚦 **Live status overlay** — every processed frame carries a real-time `STATUS: NORMAL / SUSPICIOUS` indicator and a suspicion score.
- 🪖 **Custom helmet detection** — a YOLOv8 model **trained in-house** flags helmet / no-helmet on riders.
- 🔧 **Model optimization** — detection tuned via **fine-tuning and hyperparameter benchmarking across YOLOv8 variants**, plus Kalman-filter stability fixes for reliable tracking on high-resolution surveillance footage.
- ☁️ **Cost-optimized cloud pipeline** — AWS SageMaker + **EC2 Spot instances with automatic failover** keep continuous processing cheap and resilient.

---

## 🎬 Demonstrations

> All clips below are **real inputs and real model outputs** produced by the system.

### 1 · Suspicious-behavior detection in a parking lot

The system detects the person (green) and surrounding motorbikes (blue), tracks them, and evaluates how long the person lingers in close proximity to a bike.

<p align="center">
  <img src="media/parking-lot-demo.gif" width="80%" alt="Parking lot suspicious behavior detection">
</p>

**Before → After**

![Input vs Output](docs/images/parking-input-output.png)

▶️ *Full clip: [`media/parking-lot-demo.mp4`](media/parking-lot-demo.mp4)*

---

### 2 · Custom helmet-detection model

A YOLOv8 helmet model trained in-house detects riders wearing / not wearing helmets in live traffic.

<p align="center">
  <img src="media/helmet-detection.gif" width="80%" alt="Helmet detection on traffic">
</p>

▶️ *Full clip: [`media/helmet-detection.mp4`](media/helmet-detection.mp4)*

---

### 3 · Model training progression (25 → 100 epochs)

Part of the work was **training and evaluating** the helmet model across training runs. The comparison below shows the measurable improvement: at **25 epochs** the model detects only one rider, while at **100 epochs** it correctly detects **both** riders with higher confidence.

<p align="center">
  <img src="media/helmet-epoch-comparison.gif" width="88%" alt="25 vs 100 epoch comparison">
</p>

![Epoch comparison still](docs/images/helmet-epoch-still.png)

---

### 4 · Generalization to CCTV footage

The same helmet model, trained on traffic imagery, generalizes to overhead CCTV parking-lot footage — detecting helmets on people while **not** firing on the empty lot (no false positives).

<p align="center">
  <img src="media/helmet-on-cctv.gif" width="80%" alt="Helmet detection generalizing to CCTV">
</p>

▶️ *Full clip: [`media/helmet-on-cctv.mp4`](media/helmet-on-cctv.mp4)*

---

## 🧠 How It Works

```mermaid
flowchart LR
    A[Live Camera<br/>Streams] --> B[Frame<br/>Extraction]
    B --> C[YOLOv8 / YOLO11<br/>Detection]
    C --> D[ByteTrack + Kalman<br/>Multi-Object Tracking]
    D --> E[MediaPipe<br/>Posture Analysis]
    E --> M[Bike-Owner<br/>Identity Matching]
    M --> F[Proximity + Dwell-Time<br/>Behavior Scoring]
    F -->|Suspicious| G[Auto Evidence Clip]
    F -->|Alert| H[Operator Notification]
    G --> I[(Cloud Storage)]
    H --> J[(Alert Queue)]
```

The behavior engine escalates through timed stages rather than reacting per-frame, which suppresses false alarms from people simply walking past:

| Stage | Meaning |
|-------|---------|
| 🟢 **Normal** | Brief, expected interaction near a bike |
| 🟡 **Extended** | Interaction longer than a typical unlock |
| 🟠 **Suspicious** | Prolonged loitering / tampering posture → evidence recording begins |
| 🔴 **Critical** | Sustained suspicious activity → operator alert |

📄 **A full technical write-up is in [ARCHITECTURE.md](ARCHITECTURE.md)** and detailed results are in [docs/RESULTS.md](docs/RESULTS.md).

---

## ⚙️ How It Runs (Illustrative)

The system operates as a video-analysis pipeline: point it at a live camera stream or a recorded clip, and it produces an **annotated video** plus a **structured event summary**. A representative run looks like:

```bash
# Analyze a clip and save an annotated output + JSON summary
python analyze.py \
    --input   parking_lot.mp4 \
    --output-dir results/ \
    --model   yolov8.pt \
    --conf    0.25 \
    --device  cuda        # auto-falls back to CPU if no GPU
```

Each processed video yields an annotated `.mp4` (detection boxes, track IDs, live status overlay) and a JSON summary of the analysis — for example:

```json
{
  "analysis_summary": {
    "current_status": "NORMAL",
    "current_suspicious_score": 0.0,
    "evidence_clips": []
  },
  "processing_stats": {
    "total_frames": 224,
    "average_fps": 28.0
  }
}
```

> ℹ️ Commands and configuration above are shown **for illustration only**. The proprietary implementation, trained weights, and infrastructure config are not part of this repository — see [License & Ownership](#-license--ownership).

---

## 🛠️ Tech Stack

| Area | Technologies |
|------|--------------|
| **Detection** | YOLOv8 & YOLO11 (custom-trained, variant-benchmarked), Ultralytics |
| **Tracking** | ByteTrack, Kalman filtering (custom implementation) |
| **Pose / Behavior** | MediaPipe, OpenCV, NumPy, SciPy |
| **Cloud** | AWS SageMaker, EC2 Spot (auto-failover), S3, SQS, Kinesis Video Streams |
| **Language / Tooling** | Python, PyTorch, boto3 |

---

## 👤 My Role & Contributions

**Computer Vision Engineer Intern · Camsense, Rawalpindi · Sep 2025 – Nov 2025**

I worked on this system end to end. My contributions included:

- Engineering the **multi-class detection & tracking pipeline** (YOLOv8, ByteTrack, MediaPipe) on live CCTV footage — detecting **persons, bikes, and helmets**.
- Implementing a **ByteTrack + Kalman-filter tracker** and **resolving Kalman-filter instability** to achieve stable tracking on high-resolution surveillance footage.
- Integrating **MediaPipe pose estimation** with a geometric fallback to detect tampering/crouching postures, and **auto-generating evidence clips** from pose-detected suspicious behavior.
- Developing **bike-owner identity matching** to flag unauthorized access to bikes.
- Designing the **time-based behavior-scoring logic** that escalates activity through Normal → Critical stages.
- **Optimizing detection models** via fine-tuning and **hyperparameter benchmarking across YOLOv8 variants**; training and evaluating the custom helmet model across checkpoints (25 vs 100 epochs) to select the best trade-off.
- Contributing to the **AWS cloud-processing pipeline** — **EC2 Spot failover** and **cost-optimization** for continuous video.
- Helping **pitch the completed system for production deployment** to **AIR University** and **NASTP Rawalpindi**.

---

## 📊 Results at a Glance

- ✅ Reliable person + bike detection in **dense, cluttered** real-world CCTV scenes.
- ✅ Stable multi-object tracking across occlusion and motion (Kalman instability resolved).
- ✅ Bike-owner identity matching to **flag unauthorized access**.
- ✅ Automatic, hands-free **evidence capture** of suspicious events.
- ✅ Custom helmet model improved from detecting **1 → all** riders between 25 and 100 epochs.
- ✅ Cloud pipeline engineered for **low-cost, resilient** continuous processing via Spot instances.
- 🚀 Completed system **pitched for production deployment** at AIR University & NASTP Rawalpindi.

See [docs/RESULTS.md](docs/RESULTS.md) for the full breakdown.

---

## 🔒 License & Ownership

This project was developed during my internship at **Camsense**, and the underlying implementation and trained models are the **intellectual property of the company**. This repository is a **personal showcase** published with permission to demonstrate my work:

- ✅ **Included:** documentation, architecture write-ups, and demonstration media (real inputs/outputs).
- ❌ **Not included:** proprietary source code, trained model weights, credentials, or infrastructure configuration.

Please do not treat this repository as a redistributable implementation of the product.

---

## 🤝 Contributing

Contributions are welcome! If you spot something in the documentation that could be clearer, or have suggestions to improve this showcase, feel free to **open an issue** or **submit a pull request**.

---

## 📬 Contact

**Muhammad Ali Hashim**
AI Engineer · Computer Vision · LLM Applications
BS Artificial Intelligence, National University of Computer and Emerging Sciences (FAST-NUCES) · Islamabad, PK

If you have any queries, feel free to reach out:

- 📧 [muhammadalihashim514@gmail.com](mailto:muhammadalihashim514@gmail.com)
- 📧 [i220554@nu.edu.pk](mailto:i220554@nu.edu.pk)
- 💼 [LinkedIn — /in/alihashimraza](https://www.linkedin.com/in/alihashimraza)
- 🐙 [GitHub — @alihashim786](https://github.com/alihashim786)
- 📞 +92 321 5017784

<p align="center"><sub>Built with computer vision, tracking, and a lot of real-world CCTV footage. ⭐ this repo if you found it interesting.</sub></p>
