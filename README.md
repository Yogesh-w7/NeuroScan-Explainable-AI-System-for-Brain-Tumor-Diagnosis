<div align="center">

<!-- Header Banner (section=header placed first to prevent § entity conversion) -->
<img width="100%" src="https://capsule-render.vercel.app/api?section=header&type=waving&color=0:0B1120,50:0F2A3F,100:0E7490&height=230&text=NeuroScan&fontSize=68&fontColor=FFFFFF&fontAlignY=37&animation=fadeIn&desc=Explainable%20AI%20System%20for%20Brain%20Tumor%20Classification%2C%20Detection%20%26%20Segmentation&descSize=15&descAlignY=63&descColor=CBD5E1" alt="NeuroScan Banner"/>

<!-- Animated Subtitle (center=true placed first to prevent ¢ entity conversion) -->
<a href="https://github.com/Yogesh-w7">
  <img src="https://readme-typing-svg.demolab.com?center=true&vCenter=true&font=JetBrains+Mono&weight=600&size=15&duration=2600&pause=900&color=22D3EE&width=700&lines=DenseNet121+Transfer+Learning+%E2%80%A2+97%25+Classification+Accuracy;YOLO+Tumor+Localization+%2B+SAM+Region+Segmentation;1%2C083+MRI+Samples+%E2%80%A2+4+Classes+%E2%80%A2+0.999+Best+ROC-AUC;Flask+Web+App+with+History+%26+Progression+Tracking" alt="NeuroScan Highlights"/>
</a>

<br/><br/>

<!-- Primary Action Buttons -->
<p>
  <a href="#system-architecture">
    <img src="https://img.shields.io/badge/ARCHITECTURE-Pipeline_Diagram-0E7490?style=for-the-badge&logo=diagramsdotnet&logoColor=FFFFFF" alt="Architecture"/>
  </a>
  <a href="#model-performance">
    <img src="https://img.shields.io/badge/METRICS-97%25_Accuracy-10B981?style=for-the-badge&logo=target&logoColor=FFFFFF" alt="Metrics"/>
  </a>
  <a href="#visual-results--screenshots">
    <img src="https://img.shields.io/badge/GALLERY-YOLO_%26_SAM_Outputs-4F46E5?style=for-the-badge&logo=opencv&logoColor=FFFFFF" alt="Gallery"/>
  </a>
  <a href="#installation--setup">
    <img src="https://img.shields.io/badge/QUICK_START-Setup_Guide-0F172A?style=for-the-badge&logo=python&logoColor=FFFFFF" alt="Quick Start"/>
  </a>
</p>

<!-- Core Tech & Headline Stat Badges -->
<p>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.x"/>
  <img src="https://img.shields.io/badge/TensorFlow-Deep_Learning-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow"/>
  <img src="https://img.shields.io/badge/DenseNet121-Transfer_Learning-0E7490?style=flat-square" alt="DenseNet121"/>
  <img src="https://img.shields.io/badge/YOLO-Object_Detection-7C3AED?style=flat-square" alt="YOLO"/>
  <img src="https://img.shields.io/badge/SAM-Segmentation-6366F1?style=flat-square" alt="SAM"/>
  <img src="https://img.shields.io/badge/OpenCV-Image_Processing-16A34A?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV"/>
  <img src="https://img.shields.io/badge/Flask-Web_Framework-0F172A?style=flat-square&logo=flask&logoColor=white" alt="Flask"/>
</p>

<!-- Pill Navigation Bar -->
<p>
  <a href="#overview"><img src="https://img.shields.io/badge/Overview-1E293B?style=flat-square" alt="Overview"/></a>
  <a href="#key-features"><img src="https://img.shields.io/badge/Features-1E293B?style=flat-square" alt="Features"/></a>
  <a href="#system-architecture"><img src="https://img.shields.io/badge/Architecture-1E293B?style=flat-square" alt="Architecture"/></a>
  <a href="#model-performance"><img src="https://img.shields.io/badge/Performance-1E293B?style=flat-square" alt="Performance"/></a>
  <a href="#visual-results--screenshots"><img src="https://img.shields.io/badge/Results-1E293B?style=flat-square" alt="Results"/></a>
  <a href="#installation--setup"><img src="https://img.shields.io/badge/Setup-1E293B?style=flat-square" alt="Setup"/></a>
  <a href="#disclaimer"><img src="https://img.shields.io/badge/Disclaimer-1E293B?style=flat-square" alt="Disclaimer"/></a>
</p>

</div>

---

## Overview

**NeuroScan** is an Explainable AI brain MRI analysis system combining **deep learning**, **object detection**, and **foundation-model segmentation** inside a **Flask** web application.

At its core, a customized **DenseNet121** model fine-tuned with transfer learning classifies brain MRI scans into four categories (**Glioma**, **Meningioma**, **Pituitary**, and **No Tumor**). Beyond classification, NeuroScan integrates **YOLO** for tumor localization and the **Segment Anything Model (SAM)** for mask generation—paired with visual interpretation, patient history management, and progression tracking.

<div align="center">

| Overall Accuracy | Evaluation Samples | Target Classes | Best ROC-AUC | Pipeline Stack |
| :---: | :---: | :---: | :---: | :---: |
| **`97%`** | **`1,083` MRIs** | **`4` Classes** | **`0.999`** | **DenseNet121 · YOLO · SAM** |

</div>

---

## Key Features

| Classification & Transfer Learning | Detection & Segmentation | Web App & Tracking |
| :--- | :--- | :--- |
| **Customized DenseNet121**<br/>ImageNet-pretrained backbone with selective layer unfreezing, dropout regularization, and reduced fine-tuning LR. | **YOLO Tumor Localization**<br/>Detects and localizes candidate tumor regions directly inside uploaded MRI scans. | **Flask Web Interface**<br/>Handles MRI upload validation, inference orchestration, and visual prediction rendering. |
| **4-Class Brain MRI Diagnosis**<br/>Predicts **Glioma**, **Meningioma**, **No Tumor**, and **Pituitary** tumors with softmax probabilities. | **SAM Region Segmentation**<br/>Generates crisp tumor segmentation masks for visual inspection and interpretability. | **History & Progression**<br/>Records patient analysis logs and supports reviewing tumor-related trends over time. |

---

## System Architecture

<div align="center">

<img width="95%" src="https://res.cloudinary.com/dyelgucps/image/upload/v1797846791/ChatGPT_Image_Apr_6_2026_07_26_49_PM_jxyz8o.png" alt="NeuroScan System Architecture"/>

<br/>
<sub><em>NeuroScan end-to-end architecture combining DenseNet121 classification, YOLO detection, and SAM segmentation.</em></sub>

</div>

<br/>

```mermaid
flowchart LR
    classDef io fill:#0B1120,stroke:#334155,color:#F8FAFC,stroke-width:1.4px;
    classDef clf fill:#0E7490,stroke:#22D3EE,color:#FFFFFF,stroke-width:1.4px;
    classDef det fill:#4F46E5,stroke:#818CF8,color:#FFFFFF,stroke-width:1.4px;
    classDef ui fill:#065F46,stroke:#34D399,color:#FFFFFF,stroke-width:1.4px;

    A["MRI Upload<br/>(Flask UI)"]:::io --> B["Validation &<br/>Preprocessing"]:::io
    B --> C["DenseNet121<br/>4-Class Classification"]:::clf
    B --> D["YOLO<br/>Tumor Localization"]:::det
    D --> E["SAM<br/>Region Segmentation"]:::det
    C --> F["Visual Results &<br/>Patient History"]:::ui
    E --> F
```

<details>
<summary><b>Inspect DenseNet121 Model Modifications & Classification Classes</b></summary>

<br/>

**Architecture Customizations**
- ImageNet-pretrained **DenseNet121** backbone (initial layers frozen)
- **Global Average Pooling** layer
- Custom fully connected dense layers with **Dropout** regularization
- Selective layer unfreezing and fine-tuning with a **reduced learning rate**
- **Softmax** output layer for 4-class prediction

**Classification Categories**

| Class | Badge | Description |
| :--- | :---: | :--- |
| **Glioma** | <img src="https://img.shields.io/badge/Glioma-0E7490?style=flat-square" alt="Glioma"/> | Glioma brain tumor |
| **Meningioma** | <img src="https://img.shields.io/badge/Meningioma-4F46E5?style=flat-square" alt="Meningioma"/> | Meningioma brain tumor |
| **No Tumor** | <img src="https://img.shields.io/badge/No_Tumor-10B981?style=flat-square" alt="No Tumor"/> | No tumor detected by the classifier |
| **Pituitary** | <img src="https://img.shields.io/badge/Pituitary-7C3AED?style=flat-square" alt="Pituitary"/> | Pituitary brain tumor |

</details>

---

## Model Performance

Evaluated across **1,083 brain MRI samples**, NeuroScan achieved **97% overall classification accuracy** and up to **0.999 ROC-AUC**.

<div align="center">

<p>
  <img src="https://geps.dev/progress/97?dangerColor=ef4444&warningColor=f59e0b&successColor=10b981" alt="97% Overall Accuracy"/>
    <strong>Overall Classification Accuracy: 97% (1,083 samples · 4 classes)</strong>
</p>

</div>

### Class-Wise Metrics & ROC-AUC

| Class | Precision | Recall | F1-Score | Support | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Glioma** | `0.97` | `0.96` | `0.97` | `244` | **`0.998`** |
| **Meningioma** | `0.96` | `0.94` | `0.95` | `268` | **`0.994`** |
| **No Tumor** | `0.98` | `0.99` | `0.99` | `301` | **`0.999`** |
| **Pituitary** | `0.96` | `0.99` | `0.97` | `270` | **`0.999`** |

---

## Visual Results & Screenshots

### Evaluation Plots

<table width="100%">
  <tr>
    <th width="50%">Training Accuracy & Loss Curves</th>
    <th width="50%">Multi-Class ROC Curve</th>
  </tr>
  <tr>
    <td align="center">
      <img src="https://res.cloudinary.com/dyelgucps/image/upload/v1797845825/Screenshot_2026-12-21_145231_qukpmi.png" width="100%" alt="Model Accuracy and Loss"/>
    </td>
    <td align="center">
      <img src="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145256_i1ne19.png" width="100%" alt="ROC Curve"/>
    </td>
  </tr>
</table>

<details open>
<summary><b>Confusion Matrix & Classification Output</b></summary>

<br/>

<div align="center">
  <img src="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145242_bjgyk4.png" width="75%" alt="Confusion Matrix"/>
</div>

</details>

### Detection (YOLO) & Segmentation (SAM)

<table width="100%">
  <tr>
    <th width="50%">YOLO — Tumor Localization</th>
    <th width="50%">SAM — Tumor Region Segmentation</th>
  </tr>
  <tr>
    <td align="center">
      <img src="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145354_llgedb.png" width="100%" alt="YOLO Detection Result"/>
    </td>
    <td align="center">
      <img src="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145405_rhqhlm.png" width="100%" alt="SAM Segmentation Result"/>
    </td>
  </tr>
</table>

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Language & Core** | <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> |
| **Deep Learning** | <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow"/> <img src="https://img.shields.io/badge/DenseNet121-0E7490?style=flat-square" alt="DenseNet121"/> |
| **Detection & Segmentation** | <img src="https://img.shields.io/badge/YOLO-7C3AED?style=flat-square" alt="YOLO"/> <img src="https://img.shields.io/badge/SAM-6366F1?style=flat-square" alt="SAM"/> <img src="https://img.shields.io/badge/OpenCV-16A34A?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV"/> |
| **Web Backend** | <img src="https://img.shields.io/badge/Flask-0F172A?style=flat-square&logo=flask&logoColor=white" alt="Flask"/> |

---

## Project Structure

<details>
<summary><b>Browse Repository Structure</b></summary>

<br/>

```text
NeuroScan/
├── backend/
│   ├── app.py                  # Flask entry point
│   ├── models/                 # Classification, YOLO & SAM model loaders
│   └── utils/                  # Image validation & preprocessing helpers
├── frontend/                   # Web UI templates & assets
├── training/
│   ├── train.py                # DenseNet121 transfer learning & fine-tuning
│   └── evaluation.py           # Confusion matrix, ROC & classification report
├── results/                    # Generated evaluation plots
├── screenshots/                # Application UI & segmentation outputs
├── requirements.txt            # Python dependencies
├── README.md                   # Documentation
└── .gitignore
```

<sub>Suggested layout—adjust paths to match your actual repository structure.</sub>

</details>

---

## Installation & Setup

### Prerequisites
`Python 3.x` · `pip` · `Git` · Sufficient RAM and storage for deep learning model weights

### 1. Clone & Create Virtual Environment

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd NeuroScan
python -m venv venv
```

Activate on Windows (PowerShell):

```powershell
.\venv\Scripts\Activate.ps1
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure Model Weights & Run

Place the trained **DenseNet121**, **YOLO**, and **SAM** weights in their expected directories, then start the Flask server:

```bash
python app.py
```

Open the local URL shown in your terminal.

---

## Future Improvements

- [ ] Optimize inference for resource-constrained edge devices
- [ ] Benchmark CPU/GPU latency and memory consumption
- [ ] Explore model quantization and pruning
- [ ] Expand visual explainability with **Grad-CAM** or similar methods
- [ ] Validate across additional independent MRI datasets
- [ ] Improve production deployment and scalability

---

## Disclaimer

> **Academic & Research Use Only:** NeuroScan is an experimental AI project developed for educational and research purposes. It is **not** a clinically validated medical diagnostic tool and must **not** be used as a substitute for professional medical evaluation or clinical decision-making.

---

## Author

<div align="center">

### **Yogesh Waghmare**
*Computer Science Engineering Graduate · AI/ML & Full-Stack Development*

<p>
  <a href="https://github.com/Yogesh-w7">
    <img src="https://img.shields.io/badge/GitHub-Yogesh--w7-0F172A?style=for-the-badge&logo=github&logoColor=FFFFFF" alt="GitHub"/>
  </a>
</p>

<sub>NeuroScan — Exploring Explainable AI for Medical Image Analysis</sub>

<br/><br/>

<a href="#neuroscan">
  <img src="https://img.shields.io/badge/Back_to_Top-↑-1E293B?style=flat-square" alt="Back to Top"/>
</a>

<!-- Footer Wave (section=footer placed first to prevent § entity conversion) -->
<img width="100%" src="https://capsule-render.vercel.app/api?section=footer&type=waving&color=0:0B1120,50:0F2A3F,100:0E7490&height=110" alt="Footer"/>

</div>
