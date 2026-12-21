### System Architecture

```mermaid
flowchart TB
    A(["MRI IMAGE INPUT"]) --> B["Image Validation & Preprocessing"]

    B --> C["DenseNet121 Classification"]
    B --> D["YOLO Object Detection"]

    C --> E["Four-Class Prediction"]
    D --> F["Candidate Region Localization"]

    F --> G["SAM Segmentation"]
    G --> H["Segmentation Mask"]

    E --> I["Integrated Analysis Results"]
    H --> I

    I --> J["Flask Visualization Interface"]
    J --> K["Analysis History & Review"]

    classDef input fill:#0F172A,stroke:#22D3EE,color:#FFFFFF
    classDef classify fill:#164E63,stroke:#67E8F9,color:#FFFFFF
    classDef detect fill:#312E81,stroke:#818CF8,color:#FFFFFF
    classDef output fill:#064E3B,stroke:#34D399,color:#FFFFFF

    class A,B input
    class C,E classify
    class D,F,G,H detect
    class I,J,K output
```

\<div align="center">

\<img src="[https://img.shields.io/badge/STAGE_01-IMAGE_INPUT-0F172A?style=flat-square](https://img.shields.io/badge/STAGE_01-IMAGE_INPUT-0F172A?style=flat-square)"/> \<img src="[https://img.shields.io/badge/STAGE_02-CLASSIFICATION-164E63?style=flat-square](https://img.shields.io/badge/STAGE_02-CLASSIFICATION-164E63?style=flat-square)"/> \<img src="[https://img.shields.io/badge/STAGE_03-DETECTION\_&\_SEGMENTATION-312E81?style=flat-square](https://img.shields.io/badge/STAGE_03-DETECTION_&_SEGMENTATION-312E81?style=flat-square)"/> \<img src="[https://img.shields.io/badge/STAGE_04-RESULTS-064E3B?style=flat-square](https://img.shields.io/badge/STAGE_04-RESULTS-064E3B?style=flat-square)"/>

\</div>
