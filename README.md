# AppraisalCost AI - Model Evolution & Benchmark

> **원가법 기반 감정평가를 위한 AI 모델 고도화 및 선정 과정 리포트**  
> 본 저장소는 건축물 결함(균열, 박리박락, 철근노출) 탐지를 위한 **최적의 모델(YOLOv8 Segmentation)을 선정하기 위해 진행된 단계별 실험, 성능 검증 및 고도화 히스토리**를 기록하고 증명하기 위한 포트폴리오 목적의 프로젝트입니다.

---

## 목차 (Table of Contents)
1. [프로젝트 목적 (Purpose)](#프로젝트-목적-purpose)
2. [단계별 성능 고도화 히스토리 (Model Evolution)](#단계별-성능-고도화-히스토리-model-evolution)
3. [탐지 정확도 검증 (Confusion Matrix Analysis)](#탐지-정확도-검증-confusion-matrix-analysis)
4. [실제 환경 추론 비교 (Inference Comparison)](#실제-환경-추론-비교-inference-comparison)
5. [프로젝트 구조 및 사용 방법](#프로젝트-구조-및-사용-방법)

---

## 프로젝트 목적 (Purpose)

단순히 AI 모델을 적용하는 것에 그치지 않고, 제한된 데이터와 연산 리소스 환경에서 **어떤 기준으로 모델의 체급(Scale)과 하이퍼파라터를 상향하며 최적점을 찾았는지** 그 과정을 시각적인 데이터와 함께 보여줍니다.

---

## 단계별 성능 고도화 히스토리 (Model Evolution)

초기 파이프라인 검증용 가벼운 모델부터, 실무 적용을 위한 복합 모델까지 점진적으로 데이터를 확장하고 모델 규모를 키워가며 검증을 수행했습니다.

![Model Evolution Chart](./model_evolution.png)

| 단계 | 모델 체급 | 이미지 해상도 | 학습 횟수 | 정밀도 (mAP50) | 비고 및 주요 전략 | 데이터 (GB) |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **0. 초기 단계** | **Nano** (6MB) | 640 px | 50 Epochs | **0.380** | 기초 탐지 및 파이프라인 검증 | 470장 (0.5GB) |
| **1. Precision v1** | **Small** (24MB) | 640 px | 100 Epochs | **0.424** | 학습량 상향을 통한 미세 균열 인식 | 1,720장 (2.6GB) |
| **2. 최종 단계** | **Medium** (55MB+) | 800 px | 100 Epochs | **0.464** | 체급 확장 및 복합적 노후 패턴 학습 | 1,720장 (2.6GB) |

> **전략적 선택 (Decision Insight)**  
> 1단계(Small)에서 데이터셋을 확충하여 mAP를 향상시켰으며, 최종 2단계(Medium)에서는 입력 이미지 해상도(800px)와 모델 체급을 동시에 올려 **미세한 구조적 균열 탐지에 필요한 해상력을 극대화**했습니다.

---

## 탐지 정확도 검증 (Confusion Matrix Analysis)

학습 단계 및 모델 규모에 따른 클래스별(균열, 박리박락, 철근노출) 분류 성능 변화입니다. 

![Confusion Matrix Comparison](./confusion_matrix_comparison.png)

*   **50 Epochs (초기)**: 전반적인 예측 분산도가 높고 Background 오탐(False Positive)이 잦음.
*   **Precision v1 (Small)**: 객체 인식률이 크게 개선되었으나, 복합적인 파손에서 라벨 혼동 발생.
*   **Medium v1 (최종)**: 대각선(True Positive)의 밀도가 가장 높으며, 각 결함 유형을 명확하게 구분하는 높은 정밀도를 확보함.

---

## 실제 환경 추론 비교 (Inference Comparison)

선정된 모델들의 실제 현장 이미지 추론 능력 비교입니다. 

![Real Dashboard Comparison](./real_dashboard_comparison.png)

*   **구버전 알고리즘 (Legacy)**: 뚜렷한 큰 균열은 탐지하지만 주변부의 미세한 균열을 놓침.
*   **신형 AI 엔진 (Appraisal V2 - Medium)**: 단순한 BBox를 넘어 균열의 복잡한 형태를 정밀한 **다각형 마스크(Segmentation)**로 분할해내며, 감정평가에서 가장 중요한 **'정확한 결함 면적 산출(Defect Ratio)'**이 가능함을 입증.

---

## 프로젝트 구조 및 사용 방법

본 저장소의 `src/app.py`를 실행하여 직접 모델 간의 성능 차이를 테스트해 볼 수 있습니다.

### 1. 환경 설정 및 실행
```bash
git clone https://github.com/code920309/AppraisalCostMethod.git
cd AppraisalCostMethod
pip install -r requirements.txt
streamlit run src/app.py
```

### 2. 저장소 구조
```text
AppraisalCostMethod/
├── models/             # 단계별 YOLOv8 가중치 파일 (best_trained.pt, yolov8s-seg.pt, yolov8m-seg.pt)
├── src/
│   └── app.py          # 모델 비교 및 결함 분석용 Streamlit 대시보드
├── model_evolution.png              # 성능 고도화 차트
├── confusion_matrix_comparison.png  # Confusion Matrix 비교
├── real_dashboard_comparison.png    # 실제 이미지 추론 비교
└── README.md           # 본 포트폴리오 문서
```

---
**Developed by [Your Name]**  
*본 저장소는 문제 해결을 위한 가설 수립, 실험, 그리고 데이터 기반의 의사결정 과정을 증명합니다.*
