# 🎙️ SecureVoice: AI Anti-Phishing Solution

> **MFCC 기반 음성 특징과 Deep Neural Network를 활용한 AI 합성 음성 탐지 프로젝트**

생성형 AI 기반 Voice Cloning 기술의 악용 가능성에 대응하기 위해  
**실제 음성(Real Voice)과 AI 합성 음성(Fake Voice)을 판별하는 딥러닝 모델**을 구현하고, 실시간 음성 탐지 PoC를 개발했습니다.


---


## 📌 Project Overview

- **주제:** AI 합성 음성 기반 Voice Phishing 위협 탐지
- **인원:** 3인 팀 프로젝트
- **역할:** Team Leader · Deep Learning
- **성과:** 제5회 정보보호학과 소학회 연합 세미나 우수 프로젝트상 수상


---


## 📊 Dataset

| Class | Description | Samples |
|---|---|---:|
| Fake Voice | AI 음성 합성 플랫폼으로 생성한 합성 음성 | 410 |
| Real Voice | 팀에서 직접 녹음한 실제 음성 | 340 |
| **Total** |  | **750** |

모든 음성 데이터를 WAV 형식으로 통일하고, `Librosa`를 이용해 각 음성에서 **13개의 MFCC 특징**을 추출했습니다.

> 개인정보 보호를 위해 원본 음성 데이터셋은 공개 저장소에 포함하지 않습니다.


---


## 🔬 Methodology

```text
Voice Dataset
      ↓
WAV Preprocessing
      ↓
13 MFCC Feature Extraction
      ↓
DNN Binary Classification
      ↓
Real / Fake Detection
```

분류 모델은 **128 → 64 → 1 구조의 DNN**으로 구성했으며, 과적합 완화를 위해 각 Hidden Layer에 **Dropout(0.3)** 을 적용했습니다.

실시간 탐지 PoC에서는 `PyAudio`로 **16 kHz 음성을 10초간 입력**받아 MFCC 특징을 추출한 뒤 학습된 모델을 통해 Real/Fake를 판별합니다.


---


## 📈 Results

| Metric | Result |
|---|---:|
| **Test Accuracy** | **98.65%** |
| Test Loss | 0.0488 |

> 위 결과는 프로젝트에서 구축한 750개 음성 데이터셋을 기준으로 측정한 결과이며, 실제 환경에서의 일반화 성능을 의미하지 않습니다.


---


## 🛠️ Tech Stack

<div style="text-align: left;">
      <img src="https://img.shields.io/badge/python-%233776AB.svg?&style=for-the-badge&logo=python&logoColor=white">
      <img src="https://img.shields.io/badge/tensorflow-%23FF6F00.svg?&style=for-the-badge&logo=tensorflow&logoColor=white">
      <img src="https://img.shields.io/badge/keras-%23D00000.svg?&style=for-the-badge&logo=keras&logoColor=white">
      <img src="https://img.shields.io/badge/numpy-%23013243.svg?&style=for-the-badge&logo=numpy&logoColor=white">
      <img src="https://img.shields.io/badge/scikit--learn-%23F7931E.svg?&style=for-the-badge&logo=scikit-learn&logoColor=black">
      <img src="https://img.shields.io/badge/google%20colab-%23F9AB00.svg?&style=for-the-badge&logo=google%20colab&logoColor=black">
      <img src="https://img.shields.io/badge/jupyter-%23F37626.svg?&style=for-the-badge&logo=jupyter&logoColor=white">
</div>


---


## 📂 Repository

```text
SecureVoice/
├── README.md
├── securevoice_training_pipeline.ipynb
└── securevoice_realtime_detection.ipynb
```

- **securevoice_training_pipeline.ipynb** — 데이터 로딩, MFCC 특징 추출, DNN 학습 및 성능 평가
- **securevoice_realtime_detection.ipynb** — PyAudio 기반 실시간 음성 입력 및 Real/Fake 탐지 PoC
