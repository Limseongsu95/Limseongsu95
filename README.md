# Hi, I'm Seongsu Lim (임성수) 👋

**QA Engineer / SDET** aiming to build reliable, automated release quality gates.  
단순 수동 테스트를 넘어 **API 계약, 보안(DAST), 시각적 회귀, 웹 접근성(WCAG), 반응형 E2E, 성능 부하(SLA), SQL 데이터 정합성**을 하나의 CI/CD 파이프라인으로 자동화하는 데 집중하고 있습니다.

---

## 🛠️ Tech Stack & Tools
- **Test Automation:** Playwright, pytest, Locust, requests
- **Backend & Data:** Python, FastAPI, SQLite, MongoDB, SQL (Data Quality Audit)
- **CI/CD & DevOps:** GitHub Actions (Multi-Stage DAG, Cross-Browser Matrix), Job Summary Reporting
- **QA & Diagnostics:** OpenAPI Contract, OWASP DAST Basics, Visual Pixel Diff (Pillow), WCAG 2.1 a11y, Jira / Confluence

---

## 🚀 Featured QA Engineering Projects

### 1. [Enterprise Quality Gate Hub](https://github.com/Limseongsu95/qa-enterprise-quality-gate-hub) ⭐ Flagship
배포 전 종합 품질 게이트(Release Quality Gate)를 단일 저장소에 구현한 엔터프라이즈급 풀스택 QA 자동화 플랫폼입니다.
- **3-Stage DAG CI/CD Pipeline:** `Build & Bootstrap` → 4개 병렬 검증(`API Contract`, `Security DAST`, `Visual/a11y/E2E`, `Locust SLA & SQL DQ`) → `Release Quality Gate & Dashboard`
- **7 Core Quality Gates:**
  - **API & Auth:** OpenAPI 스펙 계약 검증, HMAC 토큰 위변조 방어, RBAC(403), 경계값 검증
  - **Security (DAST):** SQL Injection, 로그인 우회, Reflected XSS, 민감 정보 노출 차단
  - **Visual & a11y:** Light/Dark 모드 픽셀 Diff 이미지 생성, WCAG 2.1 핵심 DOM 자동 감사
  - **Performance & Data:** Locust 계단식 부하 테스트(P95 SLA 자동 판정), SQL 3자 대사(중복 결제·금액 불일치·고아 결제·음수 재고)
- **Automated Reporting & Collaboration:** 통합 HTML 대시보드, GitHub Job Summary(`RELEASE APPROVED` / `BLOCKED`), Jira 버그 티켓 초안 & Slack 알림 페이로드 자동 생성

### 2. [QA Fullstack E-Commerce Lab](https://github.com/Limseongsu95/qa-fullstack-ecommerce-lab)
자체 구축한 FastAPI 미니 이커머스 서비스를 대상으로 **크로스 브라우저 병렬 Matrix 및 네트워크 장애 모킹(Chaos Testing)**을 수행하는 E2E 자동화 프로젝트입니다.
- **Cross-Browser Matrix:** GitHub Actions에서 `Chromium`, `Firefox`, `WebKit` 3개 브라우저 동시 병렬 검증
- **Chaos Mocking (`page.route()`):** API 500 장애 주입, 빈 배열 Boundary UI, 결제 실패 시 장바구니 데이터 보존 검증
- **Failure Diagnostics:** 실패 시 풀페이지 스크린샷 및 Playwright Trace 자동 아티팩트 저장 + JUnit XML 기반 Job Summary 리포트

---

## 🏆 Awards & Milestones
- **동상** — 추계학술대회 (서울시 인구 웹 대시보드 / Python, Streamlit, Flask, React.js, MongoDB, 2025)
- **안랩(AhnLab) 특별상** — AISW 한신페스티벌 (2025)
- **정보처리기사 필기 합격** (2025)

---

## 📫 Contact
- **GitHub:** [@Limseongsu95](https://github.com/Limseongsu95)
