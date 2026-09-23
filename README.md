# Emotion Detection

This project is a Python-based face recognition and emotion-analysis system built around OpenCV, dlib, and the `face-recognition` library. The repository contains multiple execution modes, separate modules for advanced detection work, reference-person image data, report generation, and integration scripts for alerts and attendance-style summaries.

## What the code shows

The project includes:

- Stable and enhanced recognition entry points: `run_stable.py`, `run_working_ultra.py`, `run_ultra.py`, and `run_super_enhanced.py`
- Core recognition logic under `core/`
- Advanced detection and emotion analysis under `advanced/`
- Extra integrations for alerts, dashboards, reports, batch processing, and multi-camera workflows
- Reference image and face-encoding data under `data/`
- Generated attendance and recognition outputs under `reports/`

## Technology stack

- Python
- OpenCV (`opencv-python`)
- `face-recognition`
- dlib
- NumPy
- Pillow
- imutils

## Setup

```bash
python -m venv .venv
source .venv/bin/activate       # macOS/Linux
# .venv\Scripts\activate        # Windows PowerShell
pip install -r requirement.txt
```

## Run

The project includes several mode-specific runners. The super-enhanced mode is documented as the most complete option:

```bash
python run_super_enhanced.py --mode super_enhanced
```

Other available runners include:

```bash
python run_stable.py
python run_working_ultra.py
python run_ultra.py
```

## Security and privacy

This repository includes reference images, recognition logs, attendance reports, and encoded face data. These are biometric and identity-related artifacts and should be treated as sensitive. Only use images and records you are authorized to process and avoid sharing them publicly unless you have consent and a clear retention policy.

## Project structure

```text
advanced/               Advanced emotion detection and face analysis
core/                   Stable recognition implementation
data/                   Face encodings and reference image data
docs/                   Summary/report artifacts
integrations/           Alerting, dashboard, batch, API, and multi-camera code
reports/                Generated CSV/JSON reports
src/                    Supplementary detection and system modules
run_*.py                Execution entry points
requirement.txt         Dependency list
```

## Important notes

- The repository contains multiple experimental pipelines, so behavior can vary by environment and platform.
- Dlib installation can be platform-specific and may require OS-level build support.
- This project is a research/demo-style computer-vision application; no benchmark or production-readiness claim is implied by the repository content.

## Best next steps

- Add automated tests for recognition and reporting modules
- Consolidate the multiple runner patterns into a single documented interface
- Move generated outputs and biometric assets behind a more controlled storage workflow
- Add privacy/consent documentation for any real-world deployment

## Author

Built by [Apurva Raj](https://github.com/Apurvaraj08).
