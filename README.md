# Airborne LiDAR Data Analysis

## Abstract

This repository contains an independent literature review of airborne LiDAR data processing and analysis. The work examines representative methodologies reported in the scientific literature and proposes a structured classification of the main processing stages.

The proposed framework organizes LiDAR data processing into four stages: data acquisition and registration, point cloud generation, low-level data processing, and high-level data analysis. Selected methodologies, including geometric calibration, radiometric correction, intensity normalization, and machine learning approaches, are examined and discussed.

---

## Research Paper

**Title:** Airborne LiDAR Data Analysis: A Short Review of the State of the Art

**Author:** Victor F. Caipo

**Affiliation:** University of Ulm, Germany

**Research Area:** Remote Sensing, Point Cloud Processing, Airborne LiDAR, Machine Learning.

**Document:** PDF | IEEE Conference Format

[**Read the full research paper (PDF)**](Paper/Airborne%20LiDAR%20data%20analysis.pdf)

---

## 1. Introduction

Airborne Light Detection and Ranging (LiDAR) is an active remote sensing technology used to acquire three-dimensional information about the Earth's surface and surrounding objects.

Despite its widespread applications, differences in sensor configurations, acquisition technologies, measurement principles, and data representations have resulted in a variety of processing methodologies across the literature.

This review addresses this diversity by proposing a conceptual framework that organizes the principal stages involved in airborne LiDAR data processing and analysis.

## 2. Processing Framework

The proposed classification consists of four main stages.

### 2.1. Data Acquisition and Registration

This stage concerns the acquisition of laser measurements and the recording of backscattered signals. It includes different ranging principles and data recording technologies, such as discrete-return and full-waveform LiDAR systems.

### 2.2. Point Cloud Generation

This stage involves determining the three-dimensional coordinates of measured points by combining laser ranges, scanning angles, and aircraft trajectory information obtained through GNSS and IMU measurements.

### 2.3. Low-Level Data Processing

Low-level processing focuses on improving the geometric and radiometric quality and consistency of LiDAR measurements and point cloud data.

The review examines the following operations:

- Geometric calibration
- Radiometric correction
- Radiometric normalization
- LiDAR preprocessing tools

### 2.4. High-Level Data Analysis

High-level analysis focuses on identifying, characterizing, and extracting information from LiDAR-derived data.

The main approaches examined include:

- Segmentation
- Classification
- Object detection and extraction
- Feature extraction and parameter estimation
- 3D reconstruction and modelling
- Machine learning techniques
- Visual analytics frameworks

---

## 3. Scope and Contributions

The main contributions of this work are:

1. A structured classification of the principal stages of airborne LiDAR data processing.
2. An overview of representative low-level and high-level processing methodologies.
3. An examination of selected machine learning applications in LiDAR data analysis.
4. A comparative summary of reported results and contributions from selected scientific publications.

The proposed framework is intended as an organizational reference rather than a universal processing pipeline. Its applicability depends on sensor characteristics, data representations, and specific analysis objectives.

---

## 4. Repository Structure

```text
airborne-lidar-processing-state-of-the-art/
│
├── Bibliografia/
│   └── Scientific publications and references
│
├── Paper/
│   └── Airborne LiDAR data analysis.pdf
│
└── README.md
```

---

## 5. Keywords

Airborne LiDAR · Point Cloud Processing · Remote Sensing · Waveform Analysis · Machine Learning · Data Analysis

---

## 6. Author

**Victor F. Caipo**

M.Sc. Mathematical Data Science  
University of Ulm  
Ulm, Germany

---

## 7. Citation

If you wish to reference this work, please use the following citation:

Caipo, V. F. (2026). *Airborne LiDAR Data Analysis: A Short Review of the State of the Art*. Independent literature review, University of Ulm, Germany.

---

*Independent research project · 2026*