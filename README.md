# Agentic AI 한눈에 — LLM 서비스 알아보기

글보다 **그림과 애니메이션 중심**으로 LLM의 진화, 작동 원리, 주요 서비스의 특징과 활용법을 정리한 인터랙티브 웹 페이지입니다. 일반인이 이해할 수 있는 눈높이로, 전문가가 정리한 듯한 깊이를 목표로 합니다.

## 구성

- **`index.html` — Introduction**
  - LLM 진화 타임라인 (문장 기계 → 에이전트)
  - 지금 할 수 있는 일 / 사람 vs LLM / 에이전트 루프
  - 잘 쓰기 위한 고민의 진화 (프롬프트 → 컨텍스트 → 하네스)
  - 주요 LLM의 성격 (Claude · OpenAI · Gemini · 오픈소스) + 각 심층 페이지 연결

- **`claude.html` — Claude 심층**
  - 처음이라면: 3분 예습 (챗봇 vs 에이전트 비교 · 루프 애니메이션 · 용어 8개)
  - 제품 지도 / 5층 구조 (CLAUDE.md · MCP · Skills · Hooks · Subagents)
  - 실습 시나리오 / 직접 해보기 (복사용 첫 프롬프트 3개 · 안심 가이드 · FAQ)
  - 잘 쓰는 법 방법론 (진통제 원칙 · 권고 vs 강제 · 오케스트레이션)

- **`openai.html` — OpenAI 심층**
  - ChatGPT(에이전트 모드) · Atlas · Codex(앱/CLI/Cloud) · Agents SDK
  - 5층 구조 (AGENTS.md · 승인정책/샌드박스 · MCP · Cloud 위임 · SDK)
  - Claude 개념 번역표 · 실습 시나리오 · 로드맵

- **`gemini.html` — Google Gemini 심층**
  - Gemini 앱 · NotebookLM · Antigravity(IDE/CLI) · Jules · ADK/A2A
  - 5층 구조 (지침 파일 · Agent Manager · Artifacts · Browser · 확장)
  - Claude 개념 번역표 · 실습 시나리오 · 로드맵

- **`opensource.html` — 오픈소스 진영 심층**
  - 진입로 지도 (LM Studio · Ollama · Cline · Aider · OpenHands · 호스팅)
  - 조립 5층 (모델 · 실행기 · 하네스 · MCP/AGENTS.md · 오케스트레이션)
  - 내 하드웨어로 뭘 돌릴 수 있나 (인터랙티브) · 번역표 · 로드맵

## 보는 법

`index.html`을 브라우저로 열면 됩니다. 별도 빌드나 의존성 없이 동작하는 순수 HTML/CSS/JS 단일 파일들입니다.

---

2026년 7월 기준 정보. 모델·제품 기능은 빠르게 바뀌므로 공식 문서로 최신값을 확인하세요.
