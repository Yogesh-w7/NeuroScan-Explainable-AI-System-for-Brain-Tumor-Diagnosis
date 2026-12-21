 <div align="center">

<!-- =============== HERO BANNER =============== -->

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,35:0F172A,70:164E63,100:0891B2&height=250&section=header&text=NeuroScan&fontSize=76&fontColor=FFFFFF&fontAlignY=36&desc=INTELLIGENT%20BRAIN%20MRI%20ANALYSIS%20%7C%20EXPLAINABLE%20AI&descSize=14&descAlignY=59&descColor=67E8F9&animation=fadeIn" />

<h3>🧠 Seeing Beyond the Scan with Explainable AI</h3>

<p>
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=14&duration=2500&pause=900&color=22D3EE&center=true&vCenter=true&width=700&lines=Deep+Learning+%2B+Medical+Image+Analysis;DenseNet121+%7C+YOLO+%7C+Segment+Anything+Model;4-Class+Brain+MRI+Classification;Tumor+Localization+%26+Segmentation;Flask-Based+AI+Analysis+Platform" />
</p>

<br/>

<a href="#-project-overview">
<img src="https://img.shields.io/badge/EXPLORE_PROJECT-0891B2?style=for-the-badge&logo=github&logoColor=white"/>
</a>
<a href="#-model-performance">
<img src="https://img.shields.io/badge/MODEL_METRICS-10B981?style=for-the-badge&logo=target&logoColor=white"/>
</a>
<a href="#-visual-showcase">
<img src="https://img.shields.io/badge/VIEW_GALLERY-6366F1?style=for-the-badge&logo=googlephotos&logoColor=white"/>
</a>

<br/><br/>

<img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/TensorFlow-Deep_Learning-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
<img src="https://img.shields.io/badge/DenseNet121-Transfer_Learning-0891B2?style=flat-square"/>
<img src="https://img.shields.io/badge/YOLO-Detection-7C3AED?style=flat-square"/>
<img src="https://img.shields.io/badge/SAM-Segmentation-6366F1?style=flat-square"/>
<img src="https://img.shields.io/badge/Flask-Web_App-0F172A?style=flat-square&logo=flask&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenCV-Image_Processing-16A34A?style=flat-square&logo=opencv&logoColor=white"/>

<br/><br/>

| 97% Accuracy | 1,083 MRI Samples | 4 Classes | 0.999 Best ROC-AUC |
|:---:|:---:|:---:|:---:|
| Classification | Evaluation | Prediction | Best class-wise AUC |

</div>

---

## 🧭 Quick Navigation

<div align="center">

| Section | Explore |
|:---:|:---|
| 🔬 | [Project Overview](#-project-overview) |
| ✨ | [Key Features](#-key-features) |
| 🏗️ | [System Architecture](#️-system-architecture) |
| 🧠 | [Deep Learning Pipeline](#-deep-learning-pipeline) |
| 📊 | [Model Performance](#-model-performance) |
| 🖼️ | [Visual Showcase](#️-visual-showcase) |
| 🛠️ | [Technology Stack](#️-technology-stack) |
| 📂 | [Project Structure](#-project-structure) |
| 🚀 | [Installation](#-installation--execution) |
| 🔮 | [Future Roadmap](#-future-roadmap) |

</div>

---

## 🔬 Project Overview

**NeuroScan** is an Explainable AI-based brain MRI analysis system designed to combine deep learning, object detection, and image segmentation in a unified application.

The system uses a customized **DenseNet121 transfer-learning model** to classify brain MRI scans into four categories. It further integrates **YOLO** for tumor localization and the **Segment Anything Model (SAM)** for generating segmentation masks.

A Flask-based interface brings these capabilities together, allowing users to upload MRI images, inspect model predictions, visualize analysis outputs, and review stored analysis history.

### 🎯 The Problem

Traditional medical image analysis requires expert interpretation and can involve time-consuming examination of MRI scans.

NeuroScan explores how multiple computer vision techniques can work together to provide:

- Automated four-class MRI image classification.
- Visual localization of candidate tumor regions.
- Segmentation masks for region-level inspection.
- Model evaluation through classification metrics and ROC analysis.
- A unified interface for reviewing analysis results.

### 💡 The Proposed Solution

<details>
<summary><b>Explore the NeuroScan workflow</b></summary>

1. Upload a brain MRI image through the Flask interface.
2. Validate and preprocess the image.
3. Run DenseNet121 for four-class classification.
4. Apply YOLO for candidate tumor localization.
5. Use SAM for segmentation of selected regions.
6. Present classification and visual analysis outputs.
7. Store and review analysis history.

</details>

---

## ✨ Key Features

<table>
<tr>
<td width="50%">

### 🧠 AI Classification

- Customized DenseNet121.
- ImageNet transfer learning.
- Selective layer fine-tuning.
- Dropout regularization.
- Four-class softmax prediction.

</td>
<td width="50%">

### 🎯 Tumor Detection

- YOLO-based object detection.
- Candidate region localization.
- Bounding-box visualization.
- Image-level detection outputs.

</td>
</tr>
<tr>
<td width="50%">

### 🔍 Image Segmentation

- Segment Anything Model integration.
- Tumor-region mask generation.
- Visual segmentation outputs.
- Region-level image inspection.

</td>
<td width="50%">

### 📊 Analysis Dashboard

- Flask-based interface.
- MRI upload and validation.
- Prediction visualization.
- Analysis history.
- Progression tracking features.

</td>
</tr>
</table>

---

## 🏗️ System Architecture

<div align="center">

<img width="95%" src="https://res.cloudinary.com/dyelgucps/image/upload/v1797846791/ChatGPT_Image_Apr_6_2026_07_26_49_PM_jxyz8o.png" alt="NeuroScan System Architecture"/>

<sub><b>Figure 1.</b> NeuroScan's integrated classification, detection and segmentation architecture.</sub>

</div>

### End-to-End Processing Pipeline

```mermaid
flowchart TD
    A(["🧠 Brain MRI Upload"]) --> B["Image Validation"]
    B --> C["Preprocessing"]
    
    C --> D["DenseNet121 Classification"]
    C --> E["YOLO Detection"]
    
    D --> F["4-Class Prediction"]
    E --> G["Tumor Localization"]
    
    G --> H["SAM Segmentation"]
    H --> I["Segmentation Mask"]
    
    F --> J["Result Visualization"]
    I --> J
    
    J --> K["Analysis History"]
    
    classDef input fill:#0F172A,stroke:#22D3EE,color:#FFFFFF
    classDef model fill:#164E63,stroke:#67E8F9,color:#FFFFFF
    classDef detection fill:#312E81,stroke:#818CF8,color:#FFFFFF
    classDef output fill:#065F46,stroke:#34D399,color:#FFFFFF
    
    class A,B,C input
    class D,F model
    class E,G,H,I detection
    class J,K output
```

### Architecture Components

<details>
<summary><b>01 — DenseNet121 Classification Engine</b></summary>

- ImageNet-pretrained DenseNet121 backbone.
- Initial layers frozen during initial training.
- Global Average Pooling.
- Custom fully connected classification layers.
- Dropout regularization.
- Selective layer unfreezing.
- Reduced learning rate during fine-tuning.
- Four-class Softmax output.

</details>

<details>
<summary><b>02 — YOLO Object Detection</b></summary>

YOLO is integrated to identify and localize candidate tumor regions within the MRI image.

The detection output provides visual localization through bounding boxes and detection results.

</details>

<details>
<summary><b>03 — Segment Anything Model (SAM)</b></summary>

SAM is used for segmentation-mask generation to support visual inspection of selected image regions.

The segmentation stage complements classification and object detection by providing region-level visual outputs.

</details>

<details>
<summary><b>04 — Flask Application</b></summary>

The Flask application connects the image-processing pipeline to the user interface.

Its functionality includes:

- MRI image uploads.
- Input validation.
- Model inference orchestration.
- Prediction and visualization rendering.
- Analysis history management.

</details>

---

## 🧠 Deep Learning Pipeline

### Classification Categories

| Class | Category | Description |
|:---:|:---|:---|
| 01 | 🟦 Glioma | Glioma tumor category |
| 02 | 🟪 Meningioma | Meningioma tumor category |
| 03 | 🟩 No Tumor | No tumor detected by classifier |
| 04 | 🟧 Pituitary | Pituitary tumor category |

### DenseNet121 Model Design

```mermaid
flowchart TD
    A["Input MRI Image"] --> B["ImageNet Pretrained DenseNet121"]
    B --> C["Convolutional Feature Extraction"]
    C --> D["Global Average Pooling"]
    D --> E["Fully Connected Layers"]
    E --> F["Dropout Regularization"]
    F --> G["Softmax Output"]
    G --> H["4-Class Prediction"]
```

---

## 📊 Model Performance

NeuroScan achieved **97% overall classification accuracy** across an evaluation set of 1,083 MRI samples.

<div align="center">

### Classification Performance

<img src="https://geps.dev/progress/97?dangerColor=ef4444&warningColor=f59e0b&successColor=10b981" width="80%" alt="97 Percent Accuracy"/>

<br/>

| Metric | Result |
|:---|:---:|
| Overall Accuracy | **97%** |
| Evaluation Samples | **1,083** |
| Classification Categories | **4** |
| Best Class-wise ROC-AUC | **0.999** |

</div>

### Class-Wise Evaluation

| Class | Precision | Recall | F1-Score | Support | ROC-AUC |
|:---|:---:|:---:|:---:|:---:|:---:|
| Glioma | 0.97 | 0.96 | 0.97 | 244 | 0.998 |
| Meningioma | 0.96 | 0.94 | 0.95 | 268 | 0.994 |
| No Tumor | 0.98 | 0.99 | 0.99 | 301 | 0.999 |
| Pituitary | 0.96 | 0.99 | 0.97 | 270 | 0.999 |

<details>
<summary><b>📖 Understanding the evaluation metrics</b></summary>

- **Precision:** How many predicted positive samples were actually positive.
- **Recall:** How many actual positive samples were correctly identified.
- **F1-Score:** Harmonic mean of precision and recall.
- **ROC-AUC:** Measures the model's ability to distinguish between classes.

**Note:** Reported figures should be interpreted in the context of the evaluation dataset and experimental methodology. They do not establish clinical performance.

</details>

---

## 🖼️ Visual Showcase

Explore the model's evaluation outputs and image-processing results.

### 01. Model Evaluation

<table>
<tr>
<th width="50%">Training Accuracy & Loss</th>
<th width="50%">Multi-Class ROC Curve</th>
</tr>
<tr>
<td align="center">
<a href="https://res.cloudinary.com/dyelgucps/image/upload/v1797845825/Screenshot_2026-12-21_145231_qukpmi.png">
<img src="https://res.cloudinary.com/dyelgucps/image/upload/v1797845825/Screenshot_2026-12-21_145231_qukpmi.png" width="100%" alt="Training Accuracy and Loss"/>
</a>
</td>
<td align="center">
<a href="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145256_i1ne19.png">
<img src="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145256_i1ne19.png" width="100%" alt="Multi Class ROC Curve"/>
</a>
</td>
</tr>
</table>

### 02. Confusion Matrix

<div align="center">

<a href="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145242_bjgyk4.png">
<img src="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145242_bjgyk4.png" width="80%" alt="Confusion Matrix"/>
</a>

<sub>Class-wise prediction distribution and classification errors.</sub>

</div>

### 03. Detection & Segmentation

<table>
<tr>
<th width="50%">🎯 YOLO Detection</th>
<th width="50%">🔍 SAM Segmentation</th>
</tr>
<tr>
<td align="center">
<a href="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145354_llgedb.png">
<img src="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145354_llgedb.png" width="100%" alt="YOLO Tumor Detection"/>
</a>
</td>
<td align="center">
<a href="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145405_rhqhlm.png">
<img src="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145405_rhqhlm.png" width="100%" alt="SAM Segmentation"/>
</a>
</td>
</tr>
</table>

<details>
<summary><b>View all visual results</b></summary>

| Result | Description |
|:---|:---|
| Accuracy/Loss | Model training performance |
| ROC Curve | Multi-class discrimination |
| Confusion Matrix | Classification distribution |
| YOLO Output | Candidate region localization |
| SAM Output | Segmentation visualization |

</details>

---

## 🛠️ Technology Stack

<div align="center">

| Category | Technologies |
|:---|:---|
| Programming Language | Python |
| Deep Learning | TensorFlow, DenseNet121 |
| Transfer Learning | ImageNet Pretrained Weights |
| Object Detection | YOLO |
| Segmentation | Segment Anything Model |
| Image Processing | OpenCV |
| Web Framework | Flask |
| Evaluation | Scikit-learn, Matplotlib |
| Visualization | Confusion Matrix, ROC Curves |

</div>

---

## 📂 Project Structure

```text
NeuroScan/
│
├── backend/
│   ├── app.py
│   ├── models/
│   │   ├── classification/
│   │   ├── detection/
│   │   └── segmentation/
│   └── utils/
│
├── frontend/
│   ├── templates/
│   └── static/
│
├── training/
│   ├── train.py
│   └── evaluation.py
│
├── results/
│   ├── accuracy_loss.png
│   ├── confusion_matrix.png
│   └── roc_curve.png
│
├── screenshots/
│   ├── yolo_detection.png
│   └── sam_segmentation.png
│
├── requirements.txt
├── README.md
└── .gitignore
```

<sub>Illustrative structure. Adapt filenames and directories to your actual repository.</sub>

---

## 🚀 Installation & Execution

### Prerequisites

- Python 3.x
- Git
- pip
- Sufficient RAM and storage
- Required trained model weights

### Step 1 — Clone Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd NeuroScan
```

### Step 2 — Create Virtual Environment

```bash
python -m venv venv
```

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

### Step 3 — Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4 — Configure Model Weights

Place the required trained DenseNet121, YOLO and SAM model weights in the directories expected by your application.

Check the model configuration and weight paths before running inference.

### Step 5 — Launch Application

If your Flask entry point is `backend/app.py`:

```bash
python backend/app.py
```

If it is located in the project root, use:

```bash
python app.py
```

Open the local Flask URL displayed in the terminal.

---

## 🔮 Future Roadmap

| Feature | Status |
|:---|:---:|
| DenseNet121 MRI Classification | ✅ Implemented |
| Four-Class Classification | ✅ Implemented |
| YOLO Tumor Localization | ✅ Implemented |
| SAM Segmentation | ✅ Implemented |
| Flask Integration | ✅ Implemented |
| Grad-CAM Explainability | 🔄 Planned |
| Model Quantization | 🔄 Planned |
| CPU/GPU Benchmarking | 🔄 Planned |
| Independent Dataset Validation | 🔄 Planned |
| Edge Deployment Optimization | 🔄 Planned |

---

## ⚠️ Disclaimer

> **Academic and Research Use Only**
>
> NeuroScan is an experimental AI project developed for educational and research purposes. It is not a clinically validated medical diagnostic system.
>
> Its predictions, detection outputs, and segmentation masks must not be used as substitutes for professional medical evaluation, radiological interpretation, or clinical decision-making.

---

## 👨‍💻 Author

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=soft&color=0:0F172A,100:164E63&height=100&text=Yogesh%20Waghmare&fontSize=30&fontColor=FFFFFF"/>

### Yogesh Waghmare

**Computer Science Engineering Graduate**

AI/ML • Deep Learning • Explainable AI • Full-Stack Development

<a href="https://github.com/Yogesh-w7">
<img src="https://img.shields.io/badge/GitHub-Yogesh--w7-181717?style=for-the-badge&logo=github"/>
</a>

<br/><br/>

*Building intelligent systems through the intersection of AI and real-world problem solving.*

<br/>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,50:164E63,100:0891B2&height=110&section=footer"/>

</div>
