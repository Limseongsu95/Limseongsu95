# 안녕하세요, 임성수입니다.

> **반복은 자동화로 줄이고, 서비스의 완성도는 데이터로 높이는 QA 엔지니어 / SDET**입니다.  
> 현업 QA 경험을 바탕으로 **웹 UI · API · 보안 · 시각적 회귀 · 성능 부하 · SQL 데이터 정합성 · LLM 평가/가드레일**까지 아우르는 8대 품질 게이트와 PR 자동 차단 파이프라인을 구축하고 있습니다.  
> **Shift-Left 생산성 자동화:** 외부 LLM 의존 없이 YAML·IssueOps(`github-actions[bot]`) 기반으로 경계값·예외 테스트 케이스(CSV/MD/JSON)를 결정론적으로 생성하고, 사내 데이터 격리(`.gitignore`·파라미터화) 구조를 설계합니다.

---

### 🛠 Tech Stack & Tools

**Automation & Testing**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Locust](https://img.shields.io/badge/Locust-00A651?style=flat-square&logo=locust&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![LLM Eval](https://img.shields.io/badge/LLM_Eval-111827?style=flat-square)
![PyYAML](https://img.shields.io/badge/PyYAML-CB171E?style=flat-square)
![IssueOps](https://img.shields.io/badge/IssueOps-24292F?style=flat-square)

**Data, Dashboard & Collaboration**
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)
![Confluence](https://img.shields.io/badge/Confluence-172B4D?style=flat-square&logo=confluence&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

### 📂 Featured QA Engineering Projects

| 영역 | 프로젝트 | 핵심 내용 | 기술 스택 |
| :--- | :--- | :--- | :--- |
| **Quality Gate ⭐** | **[qa-enterprise-quality-gate-hub](https://github.com/Limseongsu95/qa-enterprise-quality-gate-hub)** | FastAPI·SQLite 기반 **8대 품질 게이트**(API 계약, DAST 보안, 시각적 회귀, WCAG 접근성, 반응형 E2E, Locust SLA, SQL DQ, **LLM 평가·가드레일**) 병렬 CI/CD DAG, 통합 HTML 대시보드·PR 자동 차단/봇 코멘트([PR #1 데모](https://github.com/Limseongsu95/qa-enterprise-quality-gate-hub/pull/1)), **스펙(YAML)/IssueOps 기반 TC 밑바탕 자동 생성기**(`tc_generator/`, [Issue #5 데모](https://github.com/Limseongsu95/qa-enterprise-quality-gate-hub/issues/5)), Docker Compose 재현 환경 및 Jira/Slack 알림 자동화 | `FastAPI` `SQLite` `Playwright` `Locust` `GitHub Actions` `Docker` `PyYAML` `IssueOps` |
| **DB / DQ** | **[qa-sql-data-validation](https://github.com/Limseongsu95/qa-sql-data-validation)** | 정규화 이커머스 DB(1,000건+) 6대 결함 시뮬레이터, SQL 검증 엔진, Streamlit 품질 관제 대시보드 및 pytest CI | `Python` `SQL` `SQLite` `Streamlit` `pytest` |
| **Performance** | **[qa-performance-locust](https://github.com/Limseongsu95/qa-performance-locust)** | 계단식 부하 모델(`LoadTestShape`), 가중치 시나리오, SLA 품질 게이트 자동 판정 및 HTML/CSV 리포트 CI | `Python` `Locust` `GitHub Actions` |
| **UI E2E** | **[qa-playwright-e2e](https://github.com/Limseongsu95/qa-playwright-e2e)** | POM 패턴 기반 웹 UI E2E 테스트 자동화 및 실패 시 스크린샷 저장 CI 구축 | `Python` `Playwright` `pytest` |
| **API** | **[qa-api-automation](https://github.com/Limseongsu95/qa-api-automation)** | API 클라이언트 분리, JSON Schema·SLA·CRUD·예외 검증 및 HTML 리포트 자동 생성 | `Python` `requests` `jsonschema` |
| **Test Design** | **[qa-test-design-cases](https://github.com/Limseongsu95/qa-test-design-cases)** | ISTQB 기법(EP, BVA, Pairwise) 기반 테스트 계획서, TC 표, 실무형 결함 리포트 문서화 | `Markdown` `ISTQB` `Jira` |

---

### 📊 Other Projects
- **[National-Population](https://github.com/Limseongsu95/National-Population)** — 서울시 인구 데이터 수집·분석 및 웹 대시보드 구현 (`Python` `Streamlit` `Flask` `React` `MongoDB`)
- **[population-insight-app](https://github.com/Limseongsu95/population-insight-app)** — 인구 데이터 시각화 및 인사이트 탐색 웹 애플리케이션

---

### 🏆 Awards & Highlights
- **한신 AISW 경진대회** — 안랩(AhnLab) 특별상
- **추계학술대회** — 대학생 부문 동상

---

### 📫 Contact
- **Email:** sungsu1118@naver.com
- **GitHub:** [github.com/Limseongsu95](https://github.com/Limseongsu95)
