# Gauge Extraction & Digitalization Pipeline

This project provides a robust computer vision pipeline to transform visual data from analog gauges into structured digital information. It leverages **Meta’s SAM2** for automated object segmentation and **OpenCV** for real-time needle tracking and coordinate mapping.

---

## 🚀 Key Features

* **Automated Segmentation**: Uses **SAM2 (Segment Anything Model 2)** to isolate gauge faces from complex industrial backgrounds automatically.
* **Coordinate Remapping**: Features a `get_crop_offset` utility that maps tracking data from cropped "normalized" images back to the original full-frame coordinates.
* **Persistent Data Logging**: Automatically generates a `gauge_readings_log.csv` containing timestamps, digital values, units, and raw angles for audit trails.
* **Geometric Calibration**: Maps physical needle angles to digital values (e.g., PSI, Bar) through a polar coordinate transformation.
* **Real-time Tracking**: Leverages a radial line scan algorithm in OpenCV to track needle positions in live video feeds.

---

## 🛠️ Prerequisites

* **Python 3.x**
* **PyTorch** (CUDA recommended for SAM2 performance)
* **OpenCV** (`cv2`)
* **Pandas** (for offset and metadata management)
* **SAM2 Library** (Segment Anything Model 2)

---

## ⚙️ Configuration & Data Flow

The pipeline follows a specific architectural flow to ensure data integrity and refinery-level safety:


1.  **Ingestion**: Receives video from Ex-rated cameras (explosion-proof infrastructure).
2.  **Mapping**: `get_crop_offset()` looks for `gauge_objects.csv` to ensure the tracking center matches the original high-res frame.
3.  **Analysis**: The `run_live_tracker` performs a 360-degree radial scan to find the darkest pixels representing the needle.
4.  **Digitization**: Angles are converted to values based on `vmin` and `vmax` parameters defined during calibration.
5.  **Storage**: Every reading is appended to a local CSV and is formatted for streaming to **Microsoft Fabric** or **Databricks**.

---

## 📖 Usage

### 1. Calibration
Run the Calibrator UI (included in the notebook) to define the center, radius, and scale (start/end points). This generates a `LATEST_CONFIG_PATH` JSON file.

### 2. Live Tracking & Logging
Run the `run_live_tracker(config_path)` function. 
* **Visual Feedback**: A green line indicates the tracked needle; the digital value is overlaid on the video frame.
* **Data Export**: Pressing **'q'** stops the tracker and safely saves the `gauge_readings_log.csv` file.

---

## 📊 Output Schema

The `gauge_readings_log.csv` follows this structure:

| timestamp | value | unit | raw_angle |
| :--- | :--- | :--- | :--- |
| 2026-02-15 10:01:05 | 42.5031 | PSI | 185.2 |
| 2026-02-15 10:01:06 | 42.5122 | PSI | 185.3 |

---

## 🚧 Roadmap
* **Auto-Calibration**: Implementing OCR to read scale numbers and units automatically.
* **Cloud Streaming**: Integrating MQTT producers to send values directly to a Lakehouse for real-time monitoring.
