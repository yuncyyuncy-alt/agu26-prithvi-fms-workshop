# AGU26 Prithvi 워크숍 — 프로젝트 규칙

AGU 2026 Fall Meeting Prithvi 파운데이션 모델 워크숍(ClarkCGA) 튜토리얼 실습 저장소.

## 세션 루틴
- 시작: `git pull origin main`(원본 업데이트 반영) → `docs/WORKLOG.md` 읽기
- 종료("정리하고 커밋"): WORKLOG 갱신 → `wiki/AGU26 Prithvi 워크숍/` 노트 갱신(`updated` 날짜) → 커밋 → `git push fork main`

## 리모트
- `origin` = ClarkCGA/agu26-prithvi-fms-workshop — pull 전용 (푸시 권한 없음)
- `fork` = yuncyyuncy-alt/agu26-prithvi-fms-workshop — 푸시 대상

## 환경
- pixi 사용 (`pixi install` / `pixi run download-eo` / `pixi run lab`), 환경은 `.pixi/`에 설치됨
- GPU VRAM 8 GB: EO 튜토리얼만 로컬 실행. WxC는 가중치 다운로드·실행 금지(디스크 58 GB, VRAM 24 GB 필요) — 샘플 데이터만 쓰려면 `pixi run download-wxc --no-weights`

## 작업 원칙
- 원본 튜토리얼 노트북(01, 02)·configs·results는 가급적 보존, 자체 실험은 새 노트북(예: 03) + `outputs/`에 작성
- 위키는 주제별 요약, 상세 기록 원본은 `docs/WORKLOG.md`
