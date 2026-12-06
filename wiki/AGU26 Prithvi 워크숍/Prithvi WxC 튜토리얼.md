---
tags: [PrithviWxC, 기상, 기후, 예보]
updated: 2026-12-07
repo: https://github.com/yuncyyuncy-alt/agu26-prithvi-fms-workshop
---

[[AGU26 Prithvi 워크숍]]

# Prithvi WxC 튜토리얼

## 모델
- **Prithvi WxC** — NASA/IBM 기상·기후 파운데이션 모델. MERRA-2 재분석 데이터 기반 (`PrithviWxC/dataloaders/merra2*.py`)

## 노트북
1. `01-basic-inference.ipynb` — 제로샷 추론, persistence·climatology 대비 스코어링, 마스킹 영역 복원
2. `02-rollout-forecast.ipynb` — 자기회귀 롤아웃 예보, 리드타임별 skill 추적

## 이 PC에서의 제약 ⚠
- 전체 모델 1회 forward에 GPU 메모리 ~20 GB 필요 → **RTX 4070 Laptop 8 GB로는 가중치 실행 불가** (무료 Colab도 불가)
- 노트북별 가중치 각 ~28 GB, 둘 다 받으면 디스크 ~60 GB
- 대안: `pixi run download-wxc --no-weights`로 샘플 데이터 2 GB만 받고, 노트북에서 `USE_PRETRAINED_WEIGHTS = False`로 랜덤 가중치 실행 → 코드 흐름 학습용 (예보 품질은 무의미)

관련: [[환경 설정]]
