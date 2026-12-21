# ConfTrack

**BK21+ CS Conference Deadline Tracker & Submission Planner**

> **Live Demo:** https://tiensh12369.github.io/ConfTrack/

한국연구재단 **BK21+ Computer Science 분야 우수국제학술대회(BKCSA001–188)**의 정규(Full) · Short 논문 마감 일정, 분야별 재투고 플래너, 월별 개최 세계 지도를 한눈에 볼 수 있는 **단일 HTML 웹 앱**입니다.

- **한국어 / English 즉시 전환** (우측 상단 버튼, `?lang=ko` / `?lang=en` 지원)
- **실시간 오늘 날짜 기준 D-day** 및 지난 마감 자동 숨기기
- **빌드·서버·외부 API 불필요** — `index.html` 하나만으로 로컬 또는 GitHub Pages에서 즉시 실행
- **PWA 앱 설치 & 오프라인 지원** — 모바일/데스크톱 브라우저에서 "홈 화면에 추가 / 앱 설치" 가능

---

## 주요 기능 및 화면 예시

### 1. 전체 마감표 (All Deadlines)
- 184개 BK21+ CS 학회의 정규 논문 마감일, 초록 마감일, 채택 통보일, 개최 기간·장소, 인정 IF(1~4) 및 short paper 점수 인정 여부를 월별로 정리합니다.
- 확인된 **Short Paper 별도/동일 마감일**(`SIGIR`, `Eurographics`, `CIKM`, `ACL/EMNLP` 등)을 논문 마감 칸 아래에 함께 표시합니다.
- 키워드·도시·학회명 실시간 검색(한/영 키워드 모두 검색 가능), 분야·IF·상태 필터 및 컬럼별 정렬을 지원합니다.

![전체 마감표 예시](assets/preview-table.png)

### 2. 분야별 투고 플랜 (Submission Planner)
- 184개 학회를 **중복 허용 12개 연구 트랙**(`AI·ML 코어`, `NLP·LLM`, `비전·멀티모달`, `데이터·검색·추천`, `AI 시스템(MLSys)`, `시스템·클라우드`, `네트워크·모바일`, `보안·암호`, `SE·PL·정형검증`, `아키텍처·EDA`, `HCI·그래픽스`, `이론·알고리즘·바이오`)으로 묶어 월별 타임라인으로 보여줍니다.
- **1차 → 2차 → 3차 재투고 시뮬레이터**: 타임라인이나 내 플랜에서 1차 목표 학회를 클릭하면, 채택 통보일 이후 바로 재투고할 수 있는 **2차 적합(초록)** · **3차 후보(보라)**가 자동 강조되며 상단 고정 배너의 **바로 이동** 칩과 **추천만 보기** 버튼으로 즉시 탐색할 수 있습니다.
- **내 논문 투고 플랜**: `+ 플랜`으로 담은 학회를 마감 순으로 정리하고, 연속 학회 간 통보일·마감일 간격(여유 일수 / 동시투고 위험)을 자동 점검하며 Markdown으로 클립보드에 복사할 수 있습니다. (`localStorage` 자동 저장)

![분야별 투고 플랜 예시](assets/preview-planner.png)

### 3. 개최 지도 (Venue Map)
- **Natural Earth 110m 176개국 정밀 SVG 세계 지도**를 내장해 외부 지도 API 호출 없이 즉시 렌더링됩니다.
- **월별(`1월`~`12월`) · 대륙별 · 분야 · 최소 IF** 필터와 **마우스 휠 확대/축소(최대 8배) · 드래그 이동**을 지원하며, 2배 이상 확대 시 도시 핀 옆에 학회 약칭 라벨이 표시됩니다.
- 대륙이나 도시 핀을 클릭하면 우측 패널에 해당 지역·도시에서 열리는 학회 목록이 연동됩니다.

![개최 지도 예시](assets/preview-map.png)

---

## 사용 방법

### 로컬에서 바로 열기
저장소를 내려받은 뒤 `index.html`을 브라우저에서 바로 열면 됩니다.

### URL 파라미터 (딥링크)
- 언어 지정: `index.html?lang=en` 또는 `index.html?lang=ko`
- 특정 탭 바로 열기: `index.html?view=planner` 또는 `index.html?view=map`
- 특정 트랙·1차 목표 지정: `index.html?view=planner&track=aiml&sim=ICML`

---

## 데이터 안내 및 출처
- **기준 목록**: 한국연구재단 BK21+ Computer Science 우수국제학술대회 목록 (`BKCSA001–188`)
- **조사 기간**: 2026-11-19 ~ 2027-11-19 (최근 데이터 갱신: `2026-12-21`)
- **지도 데이터**: Natural Earth 110m Countries (Public Domain)
- **채택률 통계**: [Xovee/cs-conf-stats](https://github.com/Xovee/cs-conf-stats) (MIT License, 주요 92개 학회 최근 채택률·투고/채택 편수 및 3개년 추이)
- 일정은 학회 공식 페이지를 우선으로 조사했으나 변동될 수 있으므로, 투고 전 비고의 공식 출처 링크에서 최종 확인하시기 바랍니다.
