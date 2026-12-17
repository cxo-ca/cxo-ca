# 정호영 | Data Science & AI Engineering

**데이터를 검증하고, AI를 실제 업무 흐름에 연결합니다.**

공개 유전체 자료의 통계 분석·재현성 검증, 선박 업무 지원 서비스의 백엔드·LLM 연동, 인식 결과를 사용자가 수정하는 앱 화면을 구현했습니다.

**관심 직무: Data Scientist / AI Engineer**

[포트폴리오](https://sites.google.com/view/cxo-ca) · [LinkedIn](https://www.linkedin.com/in/호영-정-26356b388)

## 핵심 경험

| 프로젝트 · 역할 | 직접 수행한 작업 | 확인할 근거 |
|---|---|---|
| **대장암 GWAS·eQTL 분석** · 개인 분석 | **100개 유전자·144개 조합** 분석, **432회** 통계 결과를 별도 Python 계산으로 검증 | [분석 개요](https://github.com/cxo-ca/crc-gwas-eqtl) · [최종 보고서](https://github.com/cxo-ca/crc-gwas-eqtl/blob/main/reports/final_report.md) |
| **해답 · SEA THE ANSWER** · LLM Agent·백엔드 | FastAPI·PostgreSQL, 계정·권한, 근거·인용 검증, 선박·계산 문맥 처리. 실제 서버에서 후속 계산 **6/6** 확인 | [개인 기여·검증](https://github.com/cxo-ca/sea-the-answer#readme) · [팀 코드·실행](https://github.com/dudco/sea-the-answer#readme) |
| **손결 · Ear-Dream** · 팀 프런트엔드 | React Native 인식 결과 화면·후보 수정·문장 전달, **300개 어휘 픽토그램** 적용 | [화면·팀 코드](https://github.com/Ear-Dream/Ear-Dream-Core) · [적용 PR #22](https://github.com/Ear-Dream/Ear-Dream-Core/pull/22) |

## 주요 프로젝트

### 대장암 GWAS·eQTL 분석 — 수집부터 검증·보고서까지

대장암 연관 신호와 대장 조직의 유전자 발현 조절 신호를 연결하는 **R·Python 프로젝트**입니다.

**분석 흐름:** 공개 요약통계 수집 → QC·대립유전자 정렬 → 공위치·민감도 분석 → 독립 계산 검증 → 보고서

- 초기 후보 **102개** 중 **100개 유전자·144개 유전자–조직 조합**을 분석하고, 사전확률 세 설정의 **432회 결과**를 별도 Python 계산과 대조했습니다. 사후확률 최대 절대 차이는 약 **5×10⁻¹⁶**입니다.
- 세 설정에서 PP.H4 ≥ 0.8을 유지한 **조건부 후보 9개 유전자·11개 조합**을 분류하고, 미분석 후보·입력 체크섬·누락 점검을 함께 기록했습니다.
- 자료 수집의 응답·캐시 일관성과 R 입력 사전 검사를 회귀 테스트로 보완했습니다.

**해석 범위:** 144개 조합 중 137개에서 정제 구간의 최강 GWAS 변이가 공통 입력에 없습니다. 후보는 자료·모델에 조건부이며 원인 유전자 확정을 의미하지 않습니다. 수치는 2026-09-23 보고서 기준입니다.

[연구 요약·재분석](https://github.com/cxo-ca/crc-gwas-eqtl) · [한 장 요약(PDF)](https://github.com/cxo-ca/crc-gwas-eqtl/blob/main/reports/overview/research_overview.pdf) · [검증 수치](https://github.com/cxo-ca/crc-gwas-eqtl/blob/main/results/final/final_summary.json)

### 해답 — 선박 업무의 근거와 계산을 연결하는 백엔드

**동국대학교 캡스톤디자인 4팀 · LLM Agent / 백엔드 · 2026년 12월 17일 최종보고서 및 발표 완료**

선원이 해사 규정과 운항 기록을 한 화면에서 조회하고, 근거와 계산 조건을 확인한 뒤 보고서 초안을 작성하는 서비스입니다. 저는 FastAPI·PostgreSQL 기반 API, LLM과 조회·계산 도구의 연동, 계정·권한, 선박 및 계산 문맥 처리를 맡았습니다.

- **백엔드와 접근 제어** — FastAPI·PostgreSQL 전환, SQLite 이전, 백업·복구 및 동시 수정 검사, 선원·관리자 개인 계정과 서버 권한 검사를 구현했습니다. [#7](https://github.com/dudco/sea-the-answer/pull/7) · [#18](https://github.com/dudco/sea-the-answer/pull/18)
- **근거 기반 답변** — OpenAI 호환 모델 연동과 공급자별 인증을 구성했습니다. 근거 ID·원문 인용 검증, 실패 시 발췌 전환, 문서 근거 표와 운항 차트, 한국어 고정 근거 16개 평가 사례를 구현·보완했습니다. [#13](https://github.com/dudco/sea-the-answer/pull/13) · [#20](https://github.com/dudco/sea-the-answer/pull/20) · [#22](https://github.com/dudco/sea-the-answer/pull/22)
- **선박 질의와 후속 계산** — 선박 약칭·특정 날짜 위치 조회와 동일 대화의 계산 조건 재사용을 구현했습니다. 문서 목록을 조회한 뒤 계산으로 돌아가는 질문의 오분류를 수정했고, 12월 15일 팀 서버의 인증 API에서 **후속 계산 6개 시나리오**와 해답 2호의 날짜별 가상 위치 조회를 확인했습니다. [#32](https://github.com/dudco/sea-the-answer/pull/32) · [#36](https://github.com/dudco/sea-the-answer/pull/36) · [#39](https://github.com/dudco/sea-the-answer/pull/39) · [#46](https://github.com/dudco/sea-the-answer/pull/46)
- **시연과 검증** — 인천–포트사이드 가상 항차 재현 도구를 개발하고, 백엔드·프런트엔드·브라우저 통합 검증을 GitHub Actions에 구성했습니다. [#26](https://github.com/dudco/sea-the-answer/pull/26) · [#14](https://github.com/dudco/sea-the-answer/pull/14)

**팀 최종 평가:** 17개 항목 중 14개 합격. 평가 서버에서 일반 질의 20건의 P95는 3.05초였으며, 답변·출처 일치율은 16/30으로 개선 과제를 남겼습니다. (2026년 12월 16일 팀 최종보고서 8.2절)

[개인 기여·실측](https://github.com/cxo-ca/sea-the-answer#readme) · [팀 코드·실행 안내](https://github.com/dudco/sea-the-answer#readme)

### 손결 — 인식 결과를 의사소통으로 연결하는 화면

한손 수어 의사소통 보조 서비스인 **SKT FLY AI 9기 팀 프로젝트**에서 React Native·Expo 프런트엔드를 담당했습니다.

**화면 흐름:** 인식 단어 누적 → 후보 선택으로 오인식 수정 → 문장 조합·전달

- 단어 후보 선택·삭제·문장 결과 화면과 음성·수어 화면 간 전환을 구현했습니다. [#8](https://github.com/Ear-Dream/Ear-Dream-Core/pull/8) · [#21](https://github.com/Ear-Dream/Ear-Dream-Core/pull/21)
- 웹의 실제 마이크 수준과 연동한 파형, 카메라 오버레이·뒤로가기와 화면 배치를 개선했습니다. [#7](https://github.com/Ear-Dream/Ear-Dream-Core/pull/7) · [#25](https://github.com/Ear-Dream/Ear-Dream-Core/pull/25)
- 픽토그램을 어휘 ID로 연결해 **300/300개 일치, 누락·중복 0개**를 확인했습니다. [#22](https://github.com/Ear-Dream/Ear-Dream-Core/pull/22)

**검증 범위:** 300/300은 어휘 ID와 픽토그램 자산의 매칭 결과입니다.

[실제 화면·실행 안내](https://github.com/Ear-Dream/Ear-Dream-Core)

## 데이터 처리·시각화

**[교통 데이터 ETL](https://github.com/cxo-ca/project-etl-sql) → [Streamlit 대시보드](https://github.com/cxo-ca/project-eda-dashboard)**

**처리 흐름:** CSV → `date / hour / speed` 정규화 → SQLite upsert → 출근(07–09시)·퇴근(17–19시) 평균속도 조회

적재기는 같은 날짜·시간의 값을 갱신하며, [6개 회귀 테스트](https://github.com/cxo-ca/project-etl-sql/blob/main/tests/test_loader.py)로 최초 적재·갱신·인코딩·입력 예외를 확인합니다. 대시보드의 **CSV/XLSX 탐색과 DB 조회는 독립 기능**이며, 업로드 파일은 자동 적재하지 않습니다.

**데이터 범위:** 데모는 가상 시연 자료를 사용합니다. 공공 API 수집기는 주소·키·응답 구조 설정이 필요한 템플릿입니다.

## 기술과 적용 경험

| 영역 | 실제 적용 |
|---|---|
| 데이터·통계 | **Python · SQL · R · Pandas · SQLite · coloc** — 자료 정제·집계·통계 분석·독립 검증 |
| 백엔드·AI | **FastAPI · PostgreSQL · OpenAI 호환 API** — 업무 API·계정 권한·도구 연동·원문 인용 검사 |
| 화면·검증 | **React Native · Expo · TypeScript · Streamlit · pytest · Playwright · Docker Compose** — 입력 UX·분석 화면·회귀·통합 검증 |

## 수상·협업

- **SKT FLY AI 9기:** 개인 우수상 · 팀 우수상
- **TECH4GOOD Hackathon:** 팀 우수상 — 무장애 여행 서비스 '편해질지도'의 팀장·PM으로 문제 정의, MVP 범위·우선순위와 역할을 조율했습니다.
- **동국대학교 정보통신공학과** · 2027.02 졸업 예정 · **ADsP**

<details>
<summary>기초 학습·구현 기록</summary>

| 저장소 | 내용 |
|---|---|
| [LeetCode_HY](https://github.com/cxo-ca/LeetCode_HY) | Python 자료구조·알고리즘 풀이 |
| [mysql-practice](https://github.com/cxo-ca/mysql-practice) | SQL 집계·JOIN·서브쿼리·데이터 모델링 실습 |
| [commento-frontend-intro](https://github.com/cxo-ca/commento-frontend-intro) | HTML/CSS/JavaScript 과제와 실행 데모 |
| [guestbook](https://github.com/cxo-ca/guestbook) | Express 방명록·Azure 배포 실습 |
| [ai-future-society-2025](https://github.com/cxo-ca/ai-future-society-2025) | AI 사회·윤리·산업 관련 강의 노트·과제 |

</details>

<sub>해답 프로젝트와 개인 PR 상태 확인 · 2026-12-17</sub>
