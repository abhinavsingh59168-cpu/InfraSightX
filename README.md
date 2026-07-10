# InfraSight (InfraSightX)

[![Python Version](https://img.shields.io/badge/python-3.10-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Open Source](https://badges.frapsoft.com/os/v1/open-source.svg?v=103)](https://github.com/)

An end-to-end Python pipeline submitted to the **ISRO Bharatiya Antariksh Hackathon 2026** by **Team InfraSight** from the **University of Lucknow**. 

InfraSight takes raw infrared (IR) satellite imagery (such as Landsat-8 Band 10 and INSAT-3DR) and outputs a colorized, AI-enhanced, temperature-mapped, object-detected, and interactively explorable 3D terrain model.

---

## Table of Contents
- [Features](#features)
- [Pipeline Architecture](#pipeline-architecture)
- [Tech Stack](#tech-stack)
- [Data Sources](#data-sources)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Dataset Download](#dataset-download)
- [Usage](#usage)
- [Team Members](#team-members)
- [Contributing](#contributing)
- [License](#license)

---

## Features
- **Raw IR Calibration & Noise Reduction:** Automatic radiometric calibration and geospatial noise filtering.
- **AI-Powered Enhancement & Super-Resolution:** CLAHE contrast boost, edge sharpening, and ESRGAN deep-learning super-resolution.
- **Realistic Colorization:** pix2pix Conditional GAN (cGAN) to synthesize realistic RGB imagery from single-channel IR inputs.
- **Multi-layered Intelligence Layer:**
  - Automated YOLOv8 object detection on colorized output.
  - NDVI (Normalized Difference Vegetation Index) calculation for vegetation health.
  - Accurate thermal temperature mapping and overlay.
- **3D Reconstruction:** Dynamic draping of enhanced colorized images over Cartosat/SRTM Digital Elevation Models (DEM).
- **Interactive Streamlit Dashboard:** Compare before/after outputs, rotate/zoom 3D terrains in real-time, and view live metrics (Temperature Range, PSNR, SSIM, and object counts).

---

## Pipeline Architecture

```mermaid
graph TD
    A[Raw IR Satellite Image] --> B[1. Preprocessing & Calibration]
    B --> C[2. Enhancement & ESRGAN Super-Resolution]
    C --> D[3. pix2pix cGAN Colorization]
    D --> E[4. Intelligence Layer: YOLOv8, NDVI, Thermal Map]
    E --> F[5. 3D Reconstruction: PyVista DEM Draping]
    F --> G[6. Interactive Streamlit Demo]
```

1. **Preprocessing:** Calibrates raw digital numbers (DN) to Top of Atmosphere (TOA) reflectance/radiance and reduces striping or sensor noise.
2. **Enhancement:** Boosts local contrast using CLAHE, sharpens structural boundaries, and increases spatial resolution using an ESRGAN model.
3. **Colorization:** Translates single-band IR intensity into high-fidelity three-channel RGB using a generator trained on paired IR-visible datasets.
4. **Intelligence Layer:** Overlays thermal heatmaps, calculates vegetation health (NDVI), and runs object detection using YOLOv8.
5. **3D Reconstruction:** Reconstructs the terrain by mapping the colorized output as a texture over Cartosat/SRTM elevation data.
6. **Interactive Demo:** Serves the interactive 3D scene and statistics through a lightweight web interface.

---

## Tech Stack
- **Language:** Python 3.10
- **Deep Learning:** PyTorch, Ultralytics YOLOv8
- **Image Processing & GIS:** OpenCV, Rasterio, GDAL, NumPy
- **3D Rendering & Visualization:** PyVista, Open3D
- **Frontend Dashboard:** Streamlit

---

## Data Sources
- **Landsat-8 (Band 10):** Retrieved via [USGS EarthExplorer](https://earthexplorer.usgs.gov/)
- **INSAT-3DR:** Retrieved via [ISRO Bhuvan Portal](https://bhuvan.nrsc.gov.in/)
- **Digital Elevation Models (DEM):** 
  - Cartosat DEM (ISRO Bhuvan)
  - SRTM DEM (NASA Earthdata)

---

## Project Structure
```text
infrasightx/
│
├── data/
│   ├── raw/                 # Raw Landsat-8 / INSAT-3DR TIFFs
│   ├── processed/           # Calibrated and enhanced outputs
│   └── dem/                 # SRTM / Cartosat DEM files
│
├── models/
│   ├── esrgan/              # ESRGAN weights
│   ├── pix2pix/             # Trained cGAN checkpoints
│   └── yolo/                # YOLOv8 object detection weights
│
├── src/
│   ├── __init__.py
│   ├── preprocess.py        # Calibration and noise reduction
│   ├── enhance.py           # Contrast enhancement & ESRGAN
│   ├── colorize.py          # pix2pix translation
│   ├── intelligence.py      # YOLOv8, NDVI, and thermal mapping
│   └── reconstruct.py       # DEM texturing and 3D mesh creation
│
├── app.py                   # Streamlit web dashboard
├── requirements.txt         # Package dependencies
├── README.md                # Project documentation
└── LICENSE                  # MIT License
```

---

## Installation

### Prerequisites
Make sure you have [GDAL](https://gdal.org/) installed on your system. 

```bash
# Clone the repository
git clone https://github.com/Akshat-Sonker/InfraSightX.git
cd InfraSightX

# Create and activate virtual environment
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

*Note: For Windows, you may need to install pre-compiled wheels for GDAL and Rasterio from unofficial binaries or via `conda`.*

---

## Dataset Download
To download sample Landsat-8 Band 10 and Cartosat DEM data, run the helper utility:
```bash
python src/download_sample_data.py
```
Alternatively, place your raw `.tif` imagery and corresponding `.dem` elevation files under `data/raw/` and `data/dem/` directories respectively.

---

## Usage

### Running the Pipeline
You can execute the entire pipeline from raw IR to 3D reconstruction using the main entry script:

```python
from src.preprocess import calibrate_image
from src.enhance import enhance_resolution
from src.colorize import colorize_ir
from src.intelligence import run_intelligence
from src.reconstruct import build_3d_terrain

# 1. Preprocess raw satellite imagery
calibrated_img = calibrate_image("data/raw/landsat_b10.tif")

# 2. Enhance and Super-Resolve
enhanced_img = enhance_resolution(calibrated_img)

# 3. Translate IR to RGB (Colorization)
color_img = colorize_ir(enhanced_img)

# 4. Generate NDVI, Temperature Overlay, and Object Detection
results = run_intelligence(color_img, calibrated_img)

# 5. Build 3D reconstruction draping RGB image onto Cartosat DEM
mesh = build_3d_terrain(color_img, "data/dem/cartosat_dem.tif")
mesh.plot()
```

### Launching the Dashboard
Launch the Streamlit interactive dashboard to explore results and metrics in your browser:
```bash
streamlit run app.py
```

---

## Team Members
*Team InfraSight (University of Lucknow)*
- **Akshat Sonker** (Team Leader)
- **Abhinav Singh Chauhan**
- **Divyansh Maurya**
- **Khushi Gupta**

---

## Contributing
Contributions are welcome! Please follow these steps:
1. Fork the repository.
2. Create a new branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

## License
Distributed under the MIT License. See `LICENSE` for more information.