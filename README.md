# ROFEX 2.0 — Predictive, Night-Adaptive Rural Road Speed Management & Multi-Weather Pothole Detection

> **Early warnings. Visibility-aware thresholds. Measurable speed response.**

**ROFEX 2.0** combines an **offline, LoRa-connected roadside curve warning system** (ESP32 + 433 MHz LoRa + IR break-beam gates + LDR/rain adaptation) with a **Multi-Weather Pothole Detection (MWPD)** computer vision dataset and benchmark suite (YOLO11n / YOLO26n) designed to support road-surface hazard alerts on damaged rural and highway stretches.

---

## Repository Structure

```text
rofex/
├── README.md                              # Project documentation, architecture, BOM, and ML benchmarks
├── .gitignore
├── docs/
│   └── ROFEX Prototype Design.htm         # Interactive / HTML prototype design reference
└── datasets/
    └── MWPD/                              # Multi-Weather Pothole Detection dataset (YOLO format)
        ├── data.yaml                      # Dataset configuration (1 class: Potholes)
        ├── train/                         # 2,730 images + 2,730 YOLO label files
        ├── valid/                         # 260 images + 260 YOLO label files
        └── test/                          # 97 images + 97 YOLO label files
```

---

## 1. ROFEX 2.0 Roadside System Overview

### Problem & Road Safety Context
Drivers frequently approach blind curves on two-lane rural roads and highway approaches at speeds too high to decelerate safely within the available sight distance—especially when opposing traffic is hidden or night, rain, and fog reduce visibility. Static warning signs cannot adapt to live approach speed, opposing vehicles, or weather conditions, and provide no verification of whether drivers actually slow down.

- **Target Users:** Motorcyclists, car drivers, bus/truck occupants, and slow-moving local road users (tractors, bicycles, pedestrians) sharing undivided corridors.
- **2024 India Road Safety Evidence (Theme 01 Brief):**
  - **70.8%** of road deaths occurred in rural areas.
  - **~70%** of crashes were linked to over-speeding.
  - **36.6%** of road deaths occurred on National Highways (~31% of crashes).
- **Project Scope & Safety Boundary:** ROFEX 2.0 is a **roadside advisory warning system**, not an automatic vehicle control or automated enforcement device. The hackathon Proof of Concept (PoC) is validated on a controlled scaled model road.

### System Architecture & Workflow

Two **ESP32** roadside units placed on opposite approaches of a blind curve measure vehicle speed and direction using paired shrouded IR break-beam gates and exchange live traffic state over **433 MHz LoRa** (`SX1278 / RA-02`) with zero cellular or cloud dependency:

1. **Detect:** Upstream shrouded IR break-beam speed gates measure approach speed ($v$) and direction, while an **LDR** (ambient light) and **rain sensor** detect dark or wet conditions.
2. **Warn (Predictive Risk Logic):**
   - Night & wet-weather sensing automatically lowers the curve advisory speed ($v_t$) and boosts high-contrast LED beacon visibility.
   - For measured approach speed $v > v_t$, each node estimates required slowing distance:
     $$D = v \cdot t_r + \frac{v^2 - v_t^2}{2a}$$
     comparing $D$ (plus communication/processing latency margin) against available distance before the curve to trigger tiered visual/audible alerts on the OLED display, high-visibility LEDs, and buzzer:
     `SAFE` → `CAUTION` → `REDUCE SPEED` → `VEHICLE AHEAD` → `HIGH RISK`.
3. **Verify (Closed-Loop Speed Verification):** An additional downstream sensor gate on Approach A re-measures vehicle speed just before curve entry, logging before-and-after speeds to measure advisory compliance.
4. **Fail-Safe Radio Health Monitoring:** Stale, missing, or malformed LoRa packets immediately trigger a visible `SYSTEM FAULT / CAUTION` display rather than falsely assuming the road is clear.

### 2-Node PoC Hardware Bill of Materials (BOM)

| Component Group (2-Node PoC) | Qty. | Est. Cost (INR) |
|---|---:|---:|
| ESP32 DevKit V1 boards | 2 | ₹700 |
| SX1278 / RA-02 LoRa 433 MHz modules | 2 | ₹500 |
| IR break-beam sensor pairs (shrouded gates) | 6 pairs | ₹600 |
| 0.96" SSD1306 I2C OLED displays | 2 | ₹300 |
| LDR + Rain sensor module (night/wet adaptation) | 1 each | ₹130 |
| High-brightness warning LEDs, active buzzers, resistors | Set | ₹150 |
| Breadboards, jumper wires & 3.3V regulator/capacitors | Set | ₹350 |
| 5V power supply / USB power banks | Set | ₹400 |
| Curved model road base, mounts & scale test vehicles | Set | ₹800 |
| **Estimated Total PoC Hardware Cost** | **Complete Kit** | **₹3,930** |

### Planned PoC Validation Targets & Controlled Test Plan

| Metric | Target & Measurement Method |
|---|---|
| Speed measurement error | Mean absolute percentage error (MAPE) `< 10%` vs. independent video/stopwatch timing |
| Detection & LoRa reliability | `≥ 95%` valid vehicle detections and packet delivery across controlled runs |
| Warning latency | `< 1 second` from sensor detection to local/opposite-node warning activation |
| Mode comparison | Compare unsafe curve-entry counts: fixed-threshold baseline vs. predictive + night/rain adaptive mode |
| Speed-response logging | Record initial upstream speed, downstream curve-entry speed, `%` reduction, and advisory compliance |

**Controlled Test Scenarios (≥ 10 trials each):** (1) Safe approach, (2) Overspeeding approach, (3) Opposing traffic present, (4) Night/rain reduced advisory, (5) Simulated LoRa link failure.

### 3-Phase Deployment Roadmap
1. **Phase 1 (PoC):** Validate accuracy and fail-safe logic on a controlled model track.
2. **Phase 2 (Single-Curve Pilot):** Upgrade IR gates to road-rated Doppler radar, IP65 enclosures, and solar + LiFePO4 battery autonomy (retaining all statutory signage).
3. **Phase 3 (Corridor Expansion):** Link multi-curve corridors with optional road-surface hazard alerts (pothole/vibration/vision feeds) to lower advisory speeds on damaged stretches.

---

## 2. Multi-Weather Pothole Detection (MWPD) Dataset & Vision Benchmarks

To support Phase 3 road-surface hazard awareness across varying weather and lighting conditions, this repository includes the **MWPD** dataset in standard YOLO object-detection format (`datasets/MWPD/`).

### Dataset Summary
- **Classes (`nc: 1`):** `['Potholes']`
- **Splits:**
  - `train`: **2,730** images / **2,730** label files
  - `valid`: **260** images / **260** label files
  - `test`: **97** images / **97** label files
- **Config:** [`datasets/MWPD/data.yaml`](datasets/MWPD/data.yaml)

### Quick Start (Ultralytics YOLO)

```bash
pip install ultralytics

# Validate or train using datasets/MWPD/data.yaml
yolo detect train data=datasets/MWPD/data.yaml model=yolo26n.pt epochs=60 imgsz=640
```

### Training & Cross-Benchmark Evaluation Results

Models were trained and evaluated on Tesla T4 (14.9 GB VRAM) using Ultralytics `8.4.244`–`8.4.245` / PyTorch `2.14.1+cu130`:

#### Model A — RDD2020 India Baseline (60 epochs, `imgsz=640`)

| Model | Benchmark | Precision | Recall | mAP50 | mAP50-95 |
|---|---|---:|---:|---:|---:|
| **YOLO11n** | `rdd2020_india_val` (408 imgs) | 50.2% | 43.9% | 42.2% | 15.9% |
| **YOLO11n** | `mwpd_test` (zero-shot, 97 imgs) | 38.95% | 18.15% | 15.45% | 3.88% |
| **YOLO11n** | `water_dry_potholes` (zero-shot, 709 imgs) | 28.49% | 17.77% | 13.59% | 5.38% |
| **YOLO26n** | `mwpd_test` (zero-shot, 97 imgs) | 31.61% | 22.95% | 15.26% | 5.02% |
| **YOLO26n** | `water_dry_potholes` (zero-shot, 709 imgs) | 25.70% | 23.61% | 16.30% | 6.97% |

#### Model B — Combined RDD2020 India + MWPD (60 epochs, `imgsz=640`)

Adding MWPD dramatically improves cross-weather pothole generalization:

| Model | Benchmark | Precision | Recall | mAP50 | mAP50-95 |
|---|---|---:|---:|---:|---:|
| **YOLO11n** | `combined_val` (658 imgs) | 66.03% | 53.66% | 58.84% | 25.88% |
| **YOLO11n** | `rdd2020_india_val` (408 imgs) | 52.29% | 44.24% | 44.06% | 17.49% |
| **YOLO11n** | `mwpd_test` (97 imgs) | **70.36%** | 65.05% | 69.21% | 34.66% |
| **YOLO11n** | `water_dry_potholes` (709 imgs) | **68.67%** | 56.12% | **54.20%** | **27.06%** |
| **YOLO26n** | `combined_val` (658 imgs) | **68.02%** | **55.38%** | **60.40%** | **26.77%** |
| **YOLO26n** | `rdd2020_india_val` (408 imgs) | 51.16% | **50.62%** | **46.94%** | **17.92%** |
| **YOLO26n** | `mwpd_test` (97 imgs) | 69.21% | **67.81%** | **72.01%** | **35.58%** |
| **YOLO26n** | `water_dry_potholes` (709 imgs) | 68.31% | **59.15%** | 53.83% | 26.23% |

**Model B Efficiency & ONNX Parity:**
- **YOLO11n:** 2.605M params, 6.6 GFLOPs, 16.13 ms/img (**62.01 FPS**), 10.17 MB ONNX (max PT vs ONNX box diff ≤ `8e-05`, conf diff ≤ `1e-06`).
- **YOLO26n:** 2.534M params, 6.0 GFLOPs, 18.99 ms/img (**52.65 FPS**), 9.40 MB ONNX (max PT vs ONNX box diff ≤ `9e-05`, conf diff ≤ `2e-06`).

#### Model C — RDD2020 + MWPD + Weather Augmentation (Smoke Test: 2 epochs, `imgsz=416`)
- Pipeline verified across 5 benchmarks (`combined_val`, `rdd2020_india_val`, `mwpd_test`, `water_dry_potholes`, `adverse_weather_val`) with `YOLO11n` (21.22 FPS) and `YOLO26n` (51.38 FPS).

---

## Prototype Design Resource

Open [`docs/ROFEX Prototype Design.htm`](docs/ROFEX%20Prototype%20Design.htm) locally in a browser to view the saved prototype design specification.

---

## References
1. Hackathon Theme 01 Brief — *Safer Speeds on Rural Roads and Highways* (India 2024 road fatality & speeding statistics).
2. U.S. Federal Highway Administration (FHWA), *Evaluation of Dynamic Speed Feedback Signs on Curves*, Report FHWA-HRT-14-020 (2015).
