---
tags: [MOC, 워크숍, Prithvi, 파운데이션모델, 지구관측]
updated: 2026-12-07
repo: https://github.com/yuncyyuncy-alt/agu26-prithvi-fms-workshop
---

# AGU26 Prithvi 워크숍 (허브)

> 이 폴더는 프로젝트의 LLM 위키. 상세 인수인계 원본은 저장소의 `docs/WORKLOG.md`.
> 로컬 저장소: `C:\Users\admin\Documents\2026\agu-prithvi-2026`

## 한 줄 요약
2026 AGU Fall Meeting 워크숍(ClarkCGA) 튜토리얼로 NASA/IBM **Prithvi 파운데이션 모델** 2종을 실습 — **Prithvi EO**(위성영상: 산불 피해지 매핑 파인튜닝·임베딩 탐색)와 **Prithvi WxC**(기상·기후: 제로샷 추론·롤아웃 예보). 원본은 ClarkCGA/agu26-prithvi-fms-workshop, 작업분은 개인 포크에 푸시.

## 위키 노트
- [[AGU26 Prithvi 워크숍 진행상황]] — 현재 상태·다음 할 일 (수시 갱신)
- [[환경 설정]] — pixi 환경, GPU 사양, 데이터 다운로드, JupyterLab 실행
- [[Prithvi EO 튜토리얼]] — 노트북 01·02 + 자작 03(스크래치 베이스라인) 내용
- [[Prithvi WxC 튜토리얼]] — 노트북 구성과 이 PC에서의 하드웨어 제약

## 저장소 구조
- `prithvi-eo/` — EO 노트북(notebooks/), 어댑테이션 전략별 configs/, 참조 결과 results/
- `prithvi-wxc/` — WxC 노트북, 모델 코드(PrithviWxC/), 데이터 다운로드 스크립트
- `pixi.toml` / `pixi.lock` — EO·WxC 공용 환경 정의

## 리모트 구성
- `origin` = ClarkCGA 원본 (pull 전용, 푸시 권한 없음)
- `fork` = yuncyyuncy-alt 포크 (푸시 대상)

## 작업 루틴
- 세션 시작: `git pull origin main` → `docs/WORKLOG.md` 읽기
- 세션 종료: WORKLOG 갱신 → 위키 갱신(`updated` 날짜) → 커밋 → `git push fork main`
