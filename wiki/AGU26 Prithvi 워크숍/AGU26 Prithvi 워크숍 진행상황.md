---
tags: [진행상황, Prithvi, 워크숍]
updated: 2026-12-07
repo: https://github.com/yuncyyuncy-alt/agu26-prithvi-fms-workshop
---

[[AGU26 Prithvi 워크숍]]

# 진행상황

## 현재 상태 (2026-12-07)
- 저장소 클론, pixi 0.86.0 설치, `pixi install` 환경 구성 완료 ([[환경 설정]])
- HLS Burn Scars 데이터셋(2.65 GB) 다운로드 완료 (`pixi run download-eo`)
- JupyterLab 실행 확인 (`pixi run lab`, localhost:8888)
- `01_prithvi_eo_finetuning.ipynb` 로컬 실행 (출력 반영 커밋)
- 자작 노트북 `03_scratch_baseline.ipynb` 추가 — 사전학습 없이(`backbone_pretrained: false`) 동일 아키텍처를 학습해 Prithvi 사전학습 효과를 분리 비교. LR 1e-5(파인튜닝과 동일)·1e-4(랜덤 초기화에 유리) 두 런, 출력은 `outputs/scratch_baseline/` ([[Prithvi EO 튜토리얼]])
- 포크(yuncyyuncy-alt)에 커밋 `11084ae` 푸시 완료

## 다음 할 일
- [ ] `02_prithvi_eo_embeddings.ipynb` 실행 (임베딩 추출·t-SNE)
- [ ] 03 스크래치 베이스라인 두 런 결과를 참조 결과(full fine-tune)와 비교·정리
- [ ] (선택) WxC 샘플 데이터만 받아 코드 흐름 따라가기 — `pixi run download-wxc --no-weights` ([[Prithvi WxC 튜토리얼]])
- [ ] (선택) 03 노트북이 원본에 기여할 만하면 ClarkCGA에 PR

## 제약 사항
- GPU: RTX 4070 Laptop, VRAM 8 GB → WxC 가중치 실행 불가(24 GB 필요), EO는 문제 없음
