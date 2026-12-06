---
tags: [PrithviEO, 위성영상, 파인튜닝, 임베딩, 산불]
updated: 2026-12-07
repo: https://github.com/yuncyyuncy-alt/agu26-prithvi-fms-workshop
---

[[AGU26 Prithvi 워크숍]]

# Prithvi EO 튜토리얼

## 모델
- **Prithvi-EO-2.0 300M** ViT 인코더 (NASA/IBM). 입력은 HLS 표면반사 6밴드(B, G, R, NIR-narrow, SWIR1, SWIR2) 224×224 크롭 → 16×16 패치 → 14×14 토큰 그리드, 토큰당 1024차원
- 세그멘테이션: 패치 토큰을 피처 그리드로 복원 → FCN 디코더(128ch, conv×4) → 2클래스(비연소/연소흔) 헤드
- 데이터: HLS Burn Scars (CC BY 4.0, HuggingFace)

## 노트북
1. `01_prithvi_eo_finetuning.ipynb` — 어댑테이션 전략 4종 비교: linear probe / frozen encoder / LoRA / full fine-tune (`configs/*.yaml`에 각 설정). 기본 설정은 `results/`의 저장된 참조 결과를 보여주고, 학습은 선택(5 epoch 1전략이 워크숍 세션 분량). 로컬 실행 완료.
2. `02_prithvi_eo_embeddings.ipynb` — mean-pooled/CLS/패치 토큰 임베딩 추출, t-SNE로 연소 비율과의 관계 탐색, 코사인 유사도 칩 검색, 교차검증 프로브로 밴드 평균 대비 예측력 검정. **아직 미실행**.
3. `03_scratch_baseline.ipynb` (자작) — full fine-tune 설정에서 `backbone_pretrained: false`만 바꿔 **사전학습 효과를 분리 검증**. LR 1e-5(동일 조건)·1e-4(랜덤 초기화에 공정) 두 런, 출력 `outputs/scratch_baseline/`, 튜토리얼 configs·참조 결과는 건드리지 않음.

## 참조 결과 (`prithvi-eo/results/`)
- `experiment_summaries.csv/json` + figures: IoU, 손실 곡선, 검증 mIoU, 학습 파라미터 수, 성능-효율 비교, 임베딩 t-SNE 등

## Colab 대안
- 노트북 첫 셀이 Colab에서 저장소를 자동 클론 — 무료 T4로 실행 가능 (README의 Colab 링크 사용)
