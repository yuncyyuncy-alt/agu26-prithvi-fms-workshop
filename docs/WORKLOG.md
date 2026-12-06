# WORKLOG — AGU26 Prithvi 워크숍

> 세션 간 인수인계 기록 원본. 주제별 요약은 `wiki/AGU26 Prithvi 워크숍/` 참조.

## 2026-12-07 — 환경 구축, EO 노트북 실행, 위키 생성

- ClarkCGA/agu26-prithvi-fms-workshop 클론 (`C:\Users\admin\Documents\2026\agu-prithvi-2026`)
- pixi 0.86.0 설치 → `pixi install` (win-64-cuda, CUDA 12.9 PyTorch) → `pixi run download-eo` (HLS Burn Scars 2.65 GB) → `pixi run lab`으로 JupyterLab 가동 확인
- GPU: RTX 4070 Laptop 8 GB — EO는 가능, WxC 가중치 실행 불가(24 GB 필요), WxC 가중치 58 GB 다운로드는 생략
- `01_prithvi_eo_finetuning.ipynb` 로컬 실행 (출력 커밋됨)
- `03_scratch_baseline.ipynb` 신규 작성: full fine-tune 설정에서 `backbone_pretrained: false`로 사전학습 효과 분리 비교 (LR 1e-5 / 1e-4 두 런, 출력 `outputs/scratch_baseline/`)
- 푸시 권한 없는 origin 대신 포크 사용: `fork` 리모트 = https://github.com/yuncyyuncy-alt/agu26-prithvi-fms-workshop, 커밋 `11084ae` 푸시
- 표준 형식 적용: `wiki/` Obsidian 볼트(허브 + 노트 4개), `docs/WORKLOG.md`, 프로젝트 `CLAUDE.md`, `.gitignore`에 위키 휘발 상태 제외 추가

### 저자 확인 거리
- JupyterLab 접속(localhost:8888) 및 01 노트북 출력이 의도대로 커밋됐는지 확인
- 03_scratch_baseline.ipynb 두 런(LR 1e-5 / 1e-4) 설계가 비교 목적에 맞는지 검토

### 다음 세션
- `02_prithvi_eo_embeddings.ipynb` 실행
- 03 스크래치 베이스라인 결과를 참조 full fine-tune과 비교
- (선택) `pixi run download-wxc --no-weights`로 WxC 코드 흐름 따라가기
