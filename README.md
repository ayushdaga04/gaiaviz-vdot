# GaiaViz VDOT — 3D Data Fusion for Realtime Situational Awareness

> A capstone project integrating GaiaViz's 3D visualization engine with Virginia Department of Transportation (VDOT) transportation data for real-time situational awareness on the **I-66** and **I-395** corridors in Arlington, VA.

---

## 📌 Project Overview

This repository contains the data pipelines, scene updater scripts, and datasets used to visualize VDOT transportation data inside the **GaiaViz** 3D visualization platform. Multiple live data streams are fused — traffic occupancy, YOLO object detection results, and weather events — into a single interactive 3D scene for operators.

---

## 📁 Repository Structure

```
gaiaviz-vdot/
│
├── scene_updater/                          # Python package — updates GaiaViz scenes
│   ├── __init__.py
│   ├── __main__.py                         # Entry point: python -m scene_updater
│   ├── config.py                           # All node IDs, colors, thresholds (edit for new scenes)
│   ├── loaders.py                          # CSV loading utilities
│   ├── links.py                            # Link color update (traffic occupancy)
│   ├── leaves.py                           # Leaf glyph color + scale (YOLO detections)
│   ├── textures.py                         # Camera + weather texture fixes
│   └── main.py                             # Orchestrator: load → update → save
│
├── data/
│   └── gaia_2025-02-02_app/
│       ├── User/
│       │   ├── _Global_/csv/               # Global startup settings & presets
│       │   └── xWeather/DTN/xWeather-Gz/
│       │       ├── py+data/xWeather.py     # Weather data pipeline script
│       │       ├── py+data/*.json          # Raw weather event data
│       │       └── csv/                    # Output node/tag tables for GaiaViz
│       └── Docs/                           # GaiaViz documentation & licenses
│
├── requirements.txt
├── .gitignore
└── README.md

---

## 🔧 Prerequisites

- **OS**: Windows (GaiaViz.exe is Windows-only; can run on Mac via VM)
- **Python**: 3.10+

```bash
pip install -r requirements.txt
```

> If GaiaViz.exe shows a missing DLL error on startup, run `vcredist_x86.exe` (not included — download from Microsoft).

---

## 🚀 Quick Start

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/gaiaviz-vdot.git
cd gaiaviz-vdot
pip install -r requirements.txt
```

### 2. Run the Scene Updater

```bash
# Full update — links + leaves + textures:
python -m scene_updater \
  --node Subgrid-np_node.csv \
  --traffic fused_events_traffic_weather_dataset.csv \
  --detections image_level_results.csv \
  --asset Subgrid-np_asset.csv \
  --output final_np_node.csv

# Only update link colors (traffic):
python -m scene_updater --node Subgrid-np_node.csv \
  --traffic fused_events_traffic_weather_dataset.csv \
  --skip-leaves --skip-textures

# Only update leaf glyphs (YOLO):
python -m scene_updater --node Subgrid-np_node.csv \
  --detections image_level_results.csv \
  --skip-links --skip-textures
```

### 3. Regenerate weather CSV data

```bash
cd data/gaia_2025-02-02_app/User/xWeather/DTN/xWeather-Gz/py+data/
python xWeather.py
```

---

## ⚙️ Scene Updater Arguments

| Argument | Required | Description |
|---|---|---|
| `--node` | ✅ Yes | Path to the GaiaViz node CSV |
| `--traffic` | No | Fused traffic/weather/events CSV |
| `--detections` | No | YOLO detection results CSV |
| `--asset` | No | GaiaViz asset CSV (for texture fixes) |
| `--output` | No | Output path (default: overwrites `--node`) |
| `--skip-links` | No | Skip link color update |
| `--skip-leaves` | No | Skip leaf color/scale update |
| `--skip-textures` | No | Skip texture fixes |
| `--no-backup` | No | Skip timestamped backup |

---

## 🗺️ How the Pipeline Works

```
Traffic CSV + YOLO Detections CSV + Weather JSON
            │
            ▼
   scene_updater (Python)
   ├── links.py   → color road segment links by occupancy (green/yellow/red)
   ├── leaves.py  → color + scale detection glyphs by vehicle count
   └── textures.py→ assign correct camera/weather images to scene nodes
            │
            ▼
   Updated np_node.csv
            │
            ▼
   GaiaViz.exe — Live 3D Scene
```

---

## 📍 Monitored Locations (Arlington, VA)

| Location | Route | Coordinates |
|---|---|---|
| Dunn Loring | I-66 West | 38.8844, -77.1526 |
| Ballston / Glebe | I-66 Mid | 38.8879, -77.1150 |
| Rosslyn | I-66 East | 38.8953, -77.0999 |
| Shirlington | I-395 South | 38.8326, -77.1050 |
| Pentagon | I-395 North | 38.8690, -77.0590 |

---

## 🤝 Team

Capstone project in collaboration with **GaiaViz LLC** and **VDOT**.

---

## 📄 License

- **GaiaViz App**: CC BY-ND 4.0 — Copyright 2024 Shane Saxon
- **scene_updater & data pipelines**: Apache-2.0
- See `data/gaia_2025-02-02_app/Docs/` for full third-party licenses.

---

## 🔗 Resources

- [GaiaViz Official Site](https://gaiaviz.com)
- [GaiaViz Wiki – User Commands](https://github.com/GaiaViz/GaiaViz/wiki/User-Commands/)
