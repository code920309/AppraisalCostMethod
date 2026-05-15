# 🏢 AppraisalCost AI - 스마트 감정평가 및 결함 스캔 솔루션

> **원가법(Cost Method) 기반 부동산 감정평가 자동화 플랫폼**  
> 딥러닝 기반의 정밀 스캔을 통해 건축물의 물리적 결함을 정량화하고, 감정평가 가액 산출의 객관성을 높이는 AI 솔루션입니다.

---

## 🌟 프로젝트 개요

본 프로젝트는 부동산 감정평가의 **원가법**을 자동화하고, 육안에 의존하던 건물 상태 조사를 **Computer Vision(YOLOv8 Segmentation)** 기술로 대체하여 정밀한 **물리적 감가 보정치**를 도출하는 것을 목표로 합니다.

특히, 모델 간 비교(Benchmark)를 통해 구버전 엔진과 최신 엔진의 성능 차이를 시각화하여 데이터 기반의 신뢰도 높은 평가 리포트를 제공합니다.

## 🚀 주요 기능

- **AI 결함 스캔**: 업로드된 이미지를 분석하여 균열(Crack), 박리(Spalling), 철근 노출 등 결함 부위를 정밀하게 탐지 및 분할.
- **모델 성능 비교**: 보유한 3종 모델(Nano, Small, Medium)의 하드웨어 리소스 및 탐지 정밀도 비교 분석.
- **물리적 감가율 산출**: 결함 면적 대비 단면 비율(Defect Ratio)을 계산하여 '주의', '심각' 등 상태 등급 부여.
- **감정평가 시뮬레이션**: 재조달원가 대비 경과 연수와 AI 탐지 결함을 반영한 최종 적산가액 자동 계산.

---

## 📊 보유 모델 벤치마크 (Actual Model Stats)

현재 프로젝트 폴더(`models/`)에 탑재된 실제 모델들의 하드웨어 리소스 및 연산량 분석 결과입니다.

| 모델 파일명 | 아키텍처 (Scale) | 파라미터 수 (Params) | 연산량 (GFLOPs) | 특징 |
| :--- | :---: | :---: | :---: | :--- |
| `best_trained.pt` | **YOLOv8n-seg** | **3.2 M** | **11.5** | 초경량, 빠른 추론 (엣지 기기용) |
| `yolov8s-seg.pt` | **YOLOv8s-seg** | **11.8 M** | **40.3** | 성능과 속도의 균형 (V1 엔진) |
| `yolov8m-seg.pt` | **YOLOv8m-seg** | **27.2 M** | **104.7** | **최고 정밀도 (V2 엔진)** |

> [!IMPORTANT]
> **Appraisal V2(Medium)** 엔진은 V1(Small) 대비 약 **2.3배 많은 파라미터**를 보유하여, 복잡한 건축물 표면의 미세 균열을 더욱 정교하게 분리해낼 수 있습니다.

---

## 📈 모델 학습 성능 분석 (Visual Report)

### 📊 Confusion Matrix
모델 학습 과정에서 **균열, 박리박락, 철근노출** 등 주요 결함 항목에 대한 실제 탐지 정확도 지표입니다.

![Confusion Matrix Comparison](./confusion_matrix_comparison.png)

### 📸 서비스 분석 결과 비교
구버전 알고리즘 대비 **신형 AI 엔진(Appraisal V2)**의 실제 탐지 정밀도 차이를 확인하실 수 있습니다.

![Real Dashboard Comparison](./real_dashboard_comparison.png)

---

## 🛠 Tech Stack

- **Language**: Python 3.9+
- **Frontend**: Streamlit
- **Deep Learning**: Ultralytics YOLOv8 (Instance Segmentation)
- **Computer Vision**: OpenCV, Pillow
- **Data Analysis**: Pandas, NumPy

## 💻 실행 방법 (Getting Started)

### 1. 환경 설정
```bash
git clone https://github.com/your-repo/AppraisalCostMethod.git
cd AppraisalCostMethod
pip install -r requirements.txt
```

### 2. 실행
```bash
streamlit run src/app.py
```

## 📂 프로젝트 구조

```text
AppraisalCostMethod/
├── models/             # YOLOv8 실제 모델 가중치 (n, s, m scale)
├── src/
│   └── app.py          # Streamlit 메인 어플리케이션
├── confusion_matrix_comparison.png # 모델 성능 분석 결과
├── real_dashboard_comparison.png    # 실제 서비스 분석 비교
├── requirements.txt    # 필수 라이브러리 목록
└── README.md           # 프로젝트 문서
```

---
**Developed by [Your Name]**  
*본 프로젝트는 실제 AI 모델 연산량 분석을 기반으로 최적의 감정평가 솔루션을 제안합니다.*
