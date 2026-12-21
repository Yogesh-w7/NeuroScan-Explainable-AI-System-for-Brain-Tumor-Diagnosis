<div align="center">

<!-- Header Banner (section=header first to prevent § entity conversion) -->
<img width="100%" src="https://capsule-render.vercel.app/api?section=header&type=waving&color=0:020617,35:0F172A,70:164E63,100:0891B2&height=230&text=NeuroScan&fontSize=72&fontColor=FFFFFF&fontAlignY=37&desc=EXPLAINABLE%20AI%20FOR%20BRAIN%20MRI%20CLASSIFICATION%2C%20DETECTION%20%26%20SEGMENTATION&descSize=13&descAlignY=62&descColor=67E8F9&animation=fadeIn" alt="NeuroScan Banner"/>

<!-- Animated Subtitle (center=true first to prevent ¢ entity conversion) -->
<a href="https://github.com/Yogesh-w7">
  <img src="https://readme-typing-svg.demolab.com?center=true&vCenter=true&font=JetBrains+Mono&weight=600&size=14&duration=2500&pause=900&color=22D3EE&width=700&lines=DenseNet121+Transfer+Learning+%E2%80%A2+97%25+Classification+Accuracy;1%2C083+MRI+Evaluation+Samples+%E2%80%A2+0.999+Best+ROC-AUC;YOLO+Tumor+Localization+%2B+SAM+Region+Segmentation;Flask-Based+End-to-End+Medical+AI+Application" alt="NeuroScan Highlights"/>
</a>

<br/><br/>

<!-- Primary Action Buttons -->
<p>
  <a href="#key-highlights">
    <img src="https://img.shields.io/badge/PROJECT_OVERVIEW-0891B2?style=for-the-badge&logo=github&logoColor=white" alt="Overview"/>
  </a>
  <a href="#model-performance">
    <img src="https://img.shields.io/badge/METRICS-97%25_Accuracy-10B981?style=for-the-badge&logo=target&logoColor=white" alt="Metrics"/>
  </a>
  <a href="#visual-results">
    <img src="https://img.shields.io/badge/RESULTS_GALLERY-View_Outputs-4F46E5?style=for-the-badge&logo=opencv&logoColor=white" alt="Results Gallery"/>
  </a>
  <a href="#quick-start">
    <img src="https://img.shields.io/badge/QUICK_START-Run_Locally-0F172A?style=for-the-badge&logo=python&logoColor=white" alt="Quick Start"/>
  </a>
</p>

<!-- Tech Stack Badges -->
<p>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow"/>
  <img src="https://img.shields.io/badge/DenseNet121-Transfer_Learning-0891B2?style=flat-square" alt="DenseNet121"/>
  <img src="https://img.shields.io/badge/YOLO-Object_Detection-7C3AED?style=flat-square" alt="YOLO"/>
  <img src="https://img.shields.io/badge/SAM-Segmentation-6366F1?style=flat-square" alt="SAM"/>
  <img src="https://img.shields.io/badge/OpenCV-16A34A?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV"/>
  <img src="https://img.shields.io/badge/Flask-0F172A?style=flat-square&logo=flask&logoColor=white" alt="Flask"/>
</p>

<!-- Pill Navigation -->
<p>
  <a href="#key-highlights"><img src="https://img.shields.io/badge/Highlights-1E293B?style=flat-square" alt="Highlights"/></a>
  <a href="#features"><img src="https://img.shields.io/badge/Features-1E293B?style=flat-square" alt="Features"/></a>
  <a href="#model-performance"><img src="https://img.shields.io/badge/Performance-1E293B?style=flat-square" alt="Performance"/></a>
  <a href="#visual-results"><img src="https://img.shields.io/badge/Results-1E293B?style=flat-square" alt="Results"/></a>
  <a href="#tech-stack"><img src="https://img.shields.io/badge/Tech_Stack-1E293B?style=flat-square" alt="Tech Stack"/></a>
  <a href="#quick-start"><img src="https://img.shields.io/badge/Quick_Start-1E293B?style=flat-square" alt="Quick Start"/></a>
  <a href="#roadmap"><img src="https://img.shields.io/badge/Roadmap-1E293B?style=flat-square" alt="Roadmap"/></a>
</p>

<br/>

| Accuracy | Evaluation Set | Target Classes | Best ROC-AUC |
| :---: | :---: | :---: | :---: |
| **`97%`** | **`1,083` MRIs** | **`4` Classes** | **`0.999`** |

</div>

---

## Key Highlights

**NeuroScan** is an end-to-end Explainable AI brain MRI analysis application engineered with **TensorFlow**, **YOLO**, **Segment Anything Model (SAM)**, **OpenCV**, and **Flask**.

- **Transfer Learning at Scale:** Customized an ImageNet-pretrained **DenseNet121** backbone with selective layer unfreezing, dropout regularization, and fine-tuning to achieve **97% classification accuracy** across **1,083 MRI scans**.
- **Beyond Black-Box Classification:** Combined 4-class prediction with **YOLO** tumor localization and **SAM** segmentation masks to deliver visually interpretable outputs.
- **Production-Style Web Workflow:** Built a **Flask** application supporting image upload validation, inference orchestration, visual result rendering, and patient analysis history tracking.
- **Rigorous Evaluation:** Validated using class-wise precision, recall, F1-score, confusion matrix, and multi-class ROC-AUC curves (up to **0.999**).

---

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Brain Tumor Classification</strong><br/>
      4-class softmax classification (<em>Glioma, Meningioma, No Tumor, Pituitary</em>) powered by fine-tuned DenseNet121.
    </td>
    <td width="50%" valign="top">
      <strong>YOLO Tumor Localization</strong><br/>
      Detects and highlights candidate tumor regions inside uploaded MRI scans with bounding-box overlays.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>SAM Region Segmentation</strong><br/>
      Generates pixel-level segmentation masks for selected tumor regions to aid visual inspection.
    </td>
    <td width="50%" valign="top">
      <strong>Web Dashboard & History</strong><br/>
      Flask interface with MRI validation, prediction display, patient record logs, and progression tracking.
    </td>
  </tr>
</table>

<details>
<summary><b>Inspect DenseNet121 Fine-Tuning Strategy & Target Classes</b></summary>

<br/>

- ImageNet-pretrained **DenseNet121** backbone with initial layers frozen
- **Global Average Pooling** followed by custom dense layers and **Dropout** regularization
- Selective layer unfreezing with a **reduced learning rate** during fine-tuning
- 4-class **Softmax** output layer

| Class | Label | Description |
| :---: | :---: | :--- |
| **01** | <img src="https://img.shields.io/badge/Glioma-0891B2?style=flat-square" alt="Glioma"/> | Glioma tumor category |
| **02** | <img src="https://img.shields.io/badge/Meningioma-4F46E5?style=flat-square" alt="Meningioma"/> | Meningioma tumor category |
| **03** | <img src="https://img.shields.io/badge/No_Tumor-10B981?style=flat-square" alt="No Tumor"/> | No tumor detected by the classifier |
| **04** | <img src="https://img.shields.io/badge/Pituitary-7C3AED?style=flat-square" alt="Pituitary"/> | Pituitary tumor category |

</details>

---

## Model Performance

<div align="center">

<p>
  <img src="https://geps.dev/progress/97?dangerColor=ef4444&warningColor=f59e0b&successColor=10b981" alt="97% Overall Accuracy"/>
    <strong>Overall Classification Accuracy: 97% (1,083 MRI samples)</strong>
</p>

</div>

| Class | Precision | Recall | F1-Score | Support | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Glioma** | `0.97` | `0.96` | `0.97` | `244` | **`0.998`** |
| **Meningioma** | `0.96` | `0.94` | `0.95` | `268` | **`0.994`** |
| **No Tumor** | `0.98` | `0.99` | `0.99` | `301` | **`0.999`** |
| **Pituitary** | `0.96` | `0.99` | `0.97` | `270` | **`0.999`** |

<details>
<summary><b>Metric Definitions & Evaluation Note</b></summary>

<br/>

- **Precision:** Share of predicted positives that are truly positive.
- **Recall:** Share of actual positives correctly identified.
- **F1-Score:** Harmonic mean of precision and recall.
- **ROC-AUC:** Class separability across decision thresholds.

*Reported metrics reflect the project's evaluation dataset (1,083 MRI scans) and do not establish clinical validation.*

</details>

---

## Visual Results

*All screenshots are displayed at uniform dimensions (`420×280`) — click any image to open full resolution.*

<div align="center">

<table>
  <tr>
    <th width="50%">Training Accuracy & Loss</th>
    <th width="50%">Multi-Class ROC Curve</th>
  </tr>
  <tr>
    <td align="center">
      <a href="https://res.cloudinary.com/dyelgucps/image/upload/v1797845825/Screenshot_2026-12-21_145231_qukpmi.png">
        <img src="https://res.cloudinary.com/dyelgucps/image/upload/v1797845825/Screenshot_2026-12-21_145231_qukpmi.png" width="420" height="280" alt="Training Accuracy and Loss"/>
      </a>
    </td>
    <td align="center">
      <a href="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145256_i1ne19.png">
        <img src="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145256_i1ne19.png" width="420" height="280" alt="Multi-Class ROC Curve"/>
      </a>
    </td>
  </tr>
  <tr>
    <th width="50%">YOLO — Tumor Detection</th>
    <th width="50%">SAM — Region Segmentation</th>
  </tr>
  <tr>
    <td align="center">
      <a href="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145354_llgedb.png">
        <img src="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145354_llgedb.png" width="420" height="280" alt="YOLO Tumor Detection"/>
      </a>
    </td>
    <td align="center">
      <a href="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145405_rhqhlm.png">
        <img src="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145405_rhqhlm.png" width="420" height="280" alt="SAM Region Segmentation"/>
      </a>
    </td>
  </tr>
</table>

<br/>

<table>
  <tr>
    <th>Confusion Matrix — Class-Wise Predictions</th>
  </tr>
  <tr>
    <td align="center">
      <a href="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145242_bjgyk4.png">
        <img src="https://res.cloudinary.com/dyelgucps/image/upload/v1797845824/Screenshot_2026-12-21_145242_bjgyk4.png" width="420" height="280" alt="Confusion Matrix"/>
      </a>
    </td>
  </tr>
</table>

</div>

---

## Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **Core Language** | <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> |
| **Deep Learning** | <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow"/> <img src="https://img.shields.io/badge/DenseNet121-0891B2?style=flat-square" alt="DenseNet121"/> <img src="https://img.shields.io/badge/ImageNet_Transfer_Learning-0F172A?style=flat-square" alt="ImageNet"/> |
| **Detection & Segmentation** | <img src="https://img.shields.io/badge/YOLO-7C3AED?style=flat-square" alt="YOLO"/> <img src="https://img.shields.io/badge/SAM-6366F1?style=flat-square" alt="SAM"/> <img src="https://img.shields.io/badge/OpenCV-16A34A?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV"/> |
| **Web & Evaluation** | <img src="https://img.shields.io/badge/Flask-0F172A?style=flat-square&logo=flask&logoColor=white" alt="Flask"/> <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="Scikit-learn"/> <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" alt="Matplotlib"/> |

<details>
<summary><b>Browse Project Structure</b></summary>

<br/>

```text
NeuroScan/
├── backend/
│   ├── app.py                # Flask entry point
│   ├── models/               # DenseNet121, YOLO & SAM loaders
│   └── utils/                # Validation & preprocessing helpers
├── frontend/                 # Templates & static assets
├── training/
│   ├── train.py              # Transfer learning & fine-tuning script
│   └── evaluation.py         # Metrics, confusion matrix & ROC plots
├── results/                  # Saved evaluation visualizations
├── screenshots/              # Detection & segmentation outputs
├── requirements.txt          # Dependencies
├── README.md                 # Documentation
└── .gitignore
```

<sub>Illustrative layout — adjust paths to match your exact repository tree.</sub>

</details>

---

## Quick Start

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd NeuroScan

# Create & activate virtual environment (Windows PowerShell)
python -m venv venv
.\venv\Scripts\Activate.ps1

# Install dependencies
pip install -r requirements.txt

# Place trained DenseNet121, YOLO & SAM weights in expected folders, then run:
python app.py
```

<sub>If your Flask entry point lives inside <code>backend/</code>, run <code>python backend/app.py</code>.</sub>

---

## Roadmap

| Capability | Status |
| :--- | :---: |
| DenseNet121 4-Class MRI Classification | <img src="https://img.shields.io/badge/Implemented-10B981?style=flat-square" alt="Implemented"/> |
| YOLO Tumor Localization | <img src="https://img.shields.io/badge/Implemented-10B981?style=flat-square" alt="Implemented"/> |
| SAM Segmentation Masks | <img src="https://img.shields.io/badge/Implemented-10B981?style=flat-square" alt="Implemented"/> |
| Flask Web App & History Tracking | <img src="https://img.shields.io/badge/Implemented-10B981?style=flat-square" alt="Implemented"/> |
| Grad-CAM Explainability Maps | <img src="https://img.shields.io/badge/Planned-6366F1?style=flat-square" alt="Planned"/> |
| Model Quantization & Pruning | <img src="https://img.shields.io/badge/Planned-6366F1?style=flat-square" alt="Planned"/> |
| CPU/GPU Latency & Memory Benchmarks | <img src="https://img.shields.io/badge/Planned-6366F1?style=flat-square" alt="Planned"/> |
| Validation on Independent MRI Datasets | <img src="https://img.shields.io/badge/Planned-6366F1?style=flat-square" alt="Planned"/> |
| Edge Deployment Optimization | <img src="https://img.shields.io/badge/Planned-6366F1?style=flat-square" alt="Planned"/> |

---

## Disclaimer

> **Academic & Research Use Only:** NeuroScan is an experimental AI project built for educational and research purposes. It is **not** a clinically validated medical diagnostic system and must **not** be used as a substitute for professional medical evaluation, radiological interpretation, or clinical decision-making.

---

## Author

<div align="center">

### **Yogesh Waghmare**
*Computer Science Engineering Graduate · AI/ML · Deep Learning · Full-Stack Development*

<p>
  <a href="https://github.com/Yogesh-w7">
    <img src="https://img.shields.io/badge/GitHub-Yogesh--w7-0F172A?style=for-the-badge&logo=github&logoColor=FFFFFF" alt="GitHub"/>
  </a>
</p>

<sub>Building intelligent systems at the intersection of AI and real-world problem solving.</sub>

<br/><br/>

<a href="#neuroscan">
  <img src="https://img.shields.io/badge/Back_to_Top-↑-1E293B?style=flat-square" alt="Back to Top"/>
</a>

<!-- Footer Wave (section=footer first to prevent § entity conversion) -->
<img width="100%" src="https://capsule-render.vercel.app/api?section=footer&type=waving&color=0:020617,50:164E63,100:0891B2&height=110" alt="Footer"/>

</div>
