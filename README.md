# Autonomous-Aerial-Repair-Inspection-System-for-Structural-Health-Monitoring-
 This paper proposes AERIS-SHM, an autonomous drone system capable of damage detection, structural mapping, severity assessment, predictive analysis, and temporary repair using Shape Memory Alloy (SMA) patches. The integration of AI-based predictive maintenance and autonomous navigation represents a significant step toward intelligent .
Autonomous Aerial Repair & Inspection System for Structural Health Monitoring

📌 Abstract

AERIS-SHM is an intelligent UAV-based system designed for automated structural health monitoring and micro-repair of civil infrastructure. The system integrates autonomous navigation, deep learning-based crack detection, and Shape Memory Alloy (SMA) actuation to enable real-time inspection and minor crack remediation.

The objective is to reduce manual inspection risks, improve damage detection accuracy, and enable predictive infrastructure maintenance.

🧠 Research Motivation

Traditional SHM systems:

Require hazardous manual inspection

Are costly and time-intensive

Lack integrated inspection + repair mechanisms

AERIS-SHM proposes a unified aerial platform combining AI perception with smart material-based actuation.

🏗 System Architecture
Hardware Layer

UAV Platform

Pixhawk flight controller

NVIDIA Jetson Nano (Edge AI processing)

RGB + Thermal camera

SMA-based micro-repair module

Software Layer

Crack Detection CNN

Image Segmentation Model

SLAM-based navigation

Severity scoring algorithm

Data logging & analytics

🔬 Methodology

Autonomous flight path planning

Real-time image acquisition

Deep learning-based crack segmentation

Damage severity classification

Conditional SMA-based micro-repair

Structural data archival for predictive modeling

📊 Model Details

Framework: PyTorch / TensorFlow

Model Type: CNN-based segmentation

Dataset: Concrete crack dataset (custom / public)

Loss Function: Binary Cross Entropy / Dice Loss

Evaluation Metrics:

IoU

F1 Score

Precision / Recall
