# AI Agent Engineering 학습 로드맵

## 1. 학습 자료 목록

| 순서 | 자료명 및 원문 링크 | 최초 공개일 | 출처 | 핵심 주제 |
|---|---|---|---|---|
| 01 | [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) | 2024.12.19 | Anthropic [anthropic.com](https://www.anthropic.com/research/building-effective-agents?utm_source=chatgpt.com) | Agent 기본 구조 및 설계 패턴 |
| 02 | [Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | 2025.09.29 | Anthropic [anthropic.com](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents?utm_source=chatgpt.com) | Context 관리 및 최적화 |
| 03 | [How We Built Our Multi-Agent Research System](https://www.anthropic.com/engineering/multi-agent-research-system) | 2025.06.13 | Anthropic [anthropic.com](https://www.anthropic.com/research/multi-agent-research-system?utm_source=chatgpt.com) | 멀티에이전트 설계 및 병렬화 |
| 04 | [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | 2025.11.26 | Anthropic [anthropic.com](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents?utm_source=chatgpt.com) | 장기 실행 및 세션 관리 |
| 05 | [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | 2026.01.09 | Anthropic [anthropic.com](https://www.anthropic.com/research/demystifying-evals-for-ai-agents?utm_source=chatgpt.com) | 에이전트 성능 평가 방법론 |
| 06 | [Harness Engineering](https://openai.com/index/harness-engineering/) | 2026.02.11 | OpenAI [OpenAI](https://openai.com/index/harness-engineering/?utm_source=chatgpt.com) | Codex 기반 개발환경 설계 |
| 07 | [Harness Design for Long-Running Apps](https://www.anthropic.com/research/harness-design-long-running-apps) | 2026.03.24 | Anthropic [anthropic.com](https://www.anthropic.com/research/harness-design-long-running-apps?utm_source=chatgpt.com) | 하네스 구조 실험 및 최적화 |
| 08 | [Scaling Managed Agents with Stable Interfaces](https://www.anthropic.com/research/managed-agents) | 2026.04.08 | Anthropic [anthropic.com](https://www.anthropic.com/research/managed-agents?utm_source=chatgpt.com) | Agent Runtime 및 인프라 |
| 09 | [Introducing the Agents API](https://openai.com/index/introducing-the-agents-api/) | 2026.09.10 | OpenAI [OpenAI](https://openai.com/index/introducing-the-agents-api/?utm_source=chatgpt.com) | 상용 에이전트 플랫폼 구조 |

※ 모두 기업에서 직접 공개한 기술 문서이며, 동료 심사를 거친 학술 논문과는 구분해야 해.

## 2. 학습 단계 및 중요도

네가 직접 Agent Harness를 개발하고 TSB 업무에 적용한다는 목표를 기준으로 선정했어.

| 단계 | 학습 영역 | 해당 자료 | 중요도 |
|---|---|---|---|
| Phase 1 | Agent 기본 원리 | 01 | ★★★★★ |
| Phase 2 | Context Engineering | 02 | ★★★★★ |
| Phase 3 | Multi-Agent Architecture | 03 | ★★★★☆ |
| Phase 4 | Harness Engineering | 04, 06, 07 | ★★★★★ |
| Phase 5 | Agent Evaluation | 05 | ★★★★★ |
| Phase 6 | Agent Runtime & Infrastructure | 08 | ★★★★★ |
| Phase 7 | 상용 플랫폼 분석 | 09 | ★★★☆☆ |

---

# 3. 자료별 상세 요약

## 01. Building Effective Agents

**2024.12.19 · Anthropic**

[공식 원문](https://www.anthropic.com/research/building-effective-agents)

### 핵심 내용

Agentic System의 기본 개념을 정의하고, LLM 기반 시스템을 구축하기 위한 설계 패턴을 소개한다.

가장 중요한 부분은 Workflow와 Agent의 구분이다.

| 구분 | Workflow | Agent |
|---|---|---|
| 제어 주체 | 개발자가 작성한 코드 | LLM |
| 실행 경로 | 사전 정의 | 동적 결정 |
| 예측 가능성 | 상대적으로 높음 | 상대적으로 낮음 |
| 적합한 작업 | 정형화된 업무 | 개방형 문제 해결 |

### 주요 학습 개념

- Augmented LLM
- Prompt Chaining
- Routing
- Parallelization
- Orchestrator-Workers
- Evaluator-Optimizer
- Autonomous Agent
- Agent-Computer Interface(ACI)

복잡한 프레임워크를 도입하기 전에 단순한 구조부터 시작하고, 실제 성능 개선이 확인될 때 복잡성을 추가하는 것을 권장한다. [anthropic.com](https://www.anthropic.com/research/building-effective-agents?utm_source=chatgpt.com)

**학습 목표 — 어떤 문제에 Agent가 필요하며, 어떤 구조로 설계해야 하는지 판단할 수 있는가?**

---

## 02. Effective Context Engineering for AI Agents

**2025.09.29 · Anthropic**

[공식 원문](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

### 핵심 내용

LLM이 추론하는 매 순간 제공되는 정보 전체를 설계하고 관리하는 방법을 다룬다.

| 구분 | 관리 대상 |
|---|---|
| Prompt Engineering | 지시문의 내용과 표현 |
| Context Engineering | 모델에 입력되는 전체 토큰과 정보 구성 |

Context에는 다음 요소들이 포함된다.

- System Prompt
- User Message
- Conversation History
- Tool Description
- Tool Result
- Retrieved Documents
- Memory

### 주요 학습 개념

| 기술 | 설명 |
|---|---|
| Context Rot | Context가 길어지면서 정보 활용 성능이 저하되는 현상 |
| Just-in-time Retrieval | 필요한 시점에 필요한 정보를 조회 |
| Compaction | 기존 대화 기록을 압축 |
| Structured Note-taking | 중요한 상태를 외부에 구조화하여 기록 |
| Subagent Architecture | 독립적인 Context에서 작업을 수행하고 결과 전달 |

Context Window의 최대 크기와 모델이 정보를 효과적으로 활용할 수 있는 범위에는 차이가 있다는 점을 다룬다. [anthropic.com](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents?utm_source=chatgpt.com)

**학습 목표 — Agent의 매 추론 시점에 어떤 정보를 입력하고, 어떤 정보를 제거하거나 외부에 저장할 것인가?**

---

## 03. How We Built Our Multi-Agent Research System

**2025.06.13 · Anthropic**

[공식 원문](https://www.anthropic.com/engineering/multi-agent-research-system)

### 핵심 내용

Anthropic이 실제 Claude Research 기능을 개발하며 사용한 멀티에이전트 아키텍처와 시행착오를 공개한 문서다.

```mermaid
flowchart TD
    A[User Query] --> B[Lead Agent]
    B --> C[Subagent 1]
    B --> D[Subagent 2]
    B --> E[Subagent 3]
    C --> F[결과 통합]
    D --> F
    E --> F
    F --> G[Citation Agent]
    G --> H[Final Answer]
```

Lead Agent가 문제를 분석하고 독립적인 하위 작업을 생성한다. 각 Subagent는 자체 Context에서 탐색한 후 핵심 결과를 반환한다.

### 주요 실험 결과

| 평가 항목 | 결과 |
|---|---:|
| 단일 Opus 4 대비 멀티에이전트 성능 상대 개선 | 90.2% |
| 일반 채팅 대비 단일 Agent 토큰 사용량 | 약 4배 |
| 일반 채팅 대비 Multi-Agent 토큰 사용량 | 약 15배 |

Anthropic 내부 리서치 평가 결과이므로 일반적인 코딩 업무에서도 동일한 개선이 발생한다고 해석하면 안 된다. [anthropic.com](https://www.anthropic.com/research/multi-agent-research-system?utm_source=chatgpt.com)

### 주요 학습 개념

- Orchestrator-Worker Architecture
- Dynamic Task Decomposition
- Parallel Tool Calling
- Context Isolation
- Task Delegation
- Token Budget Management

**학습 목표 — 어떤 작업을 독립적인 Agent에 위임하고, 어떻게 병렬화하며, 결과를 통합할 것인가?**

---

## 04. Effective Harnesses for Long-Running Agents

**2025.11.26 · Anthropic**

[공식 원문](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)

### 핵심 내용

하나의 Context Window에서 완료할 수 없는 대규모 작업을 여러 세션에 걸쳐 수행하는 방법을 다룬다.

새로운 세션이 시작될 때마다 이전 작업에 대한 기억이 없는 에이전트가 어떻게 작업을 이어받을 수 있는지가 핵심 문제다.

### 제안하는 구조

```mermaid
flowchart TD
    A[User Request] --> B[Initializer Agent]
    B --> C[작업 목록 및 환경 구성]
    C --> D[Coding Agent]
    D --> E[기능 하나 구현]
    E --> F[테스트 및 검증]
    F --> G[진행 상태 저장]
    G --> H{전체 완료}
    H -->|아니오| I[새로운 세션]
    I --> D
    H -->|예| J[종료]
```

### 주요 관리 파일

| 파일 및 도구 | 역할 |
|---|---|
| `init.sh` | 개발 및 실행 환경 초기화 |
| `feature_list.json` 등 기능 목록 | 구현 대상과 완료 여부 관리 |
| `claude-progress.txt` | 세션 간 진행 상황 전달 |
| Git | 변경 이력 관리 및 복구 |
| Browser Automation | 실제 기능 동작 검증 |

이러한 외부 상태 관리를 통해 다음 세션의 Agent가 기존 작업을 파악하고 점진적으로 기능을 완성하도록 설계한다. [anthropic.com](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents?utm_source=chatgpt.com)

**학습 목표 — Context가 완전히 초기화되더라도 작업의 연속성을 어떻게 보장할 것인가?**

네가 구상했던 새로운 세션 기반 개발환경과 가장 직접적으로 연결되는 자료야.

---

## 05. Demystifying Evals for AI Agents

**2026.01.09 · Anthropic**

[공식 원문](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

### 핵심 내용

비결정적으로 동작하는 에이전트의 성능과 신뢰성을 정량적으로 평가하는 방법을 설명한다.

### 평가 시스템 구성 요소

| 구성 요소 | 의미 |
|---|---|
| Task | 수행해야 하는 문제 |
| Trial | 개별 실행 시도 |
| Grader | 결과를 채점하는 시스템 |
| Transcript | 전체 실행 과정의 기록 |
| Outcome | 실행 이후 실제 환경 상태 |
| Evaluation Harness | 평가를 수행하는 실행 인프라 |

### 평가 방법

- Code-based Grader
- Model-based Grader
- Human Grader

특히 다음 두 평가 지표의 차이가 중요하다.

단일 실행 성공 확률이 80%이고 각 실행이 독립적이라고 가정하자.

| 지표 | 의미 | 3회 실행 결과 |
|---|---|---:|
| pass@3 | 3번 중 한 번 이상 성공 | 99.2% |
| pass³ | 3번 모두 성공 | 51.2% |

\[
\operatorname{pass@k}=1-(1-p)^k
\]

\[
\operatorname{pass}^{k}=p^k
\]

코딩 문제에서 여러 후보 중 하나만 정답이면 되는 경우와, 실무 자동화에서 매번 정확해야 하는 경우에는 서로 다른 평가 지표가 필요하다. [anthropic.com](https://www.anthropic.com/research/demystifying-evals-for-ai-agents?utm_source=chatgpt.com)

**학습 목표 — 내가 개발한 Agent가 실제로 얼마나 잘 작동하는지 어떻게 증명할 것인가?**

---

## 06. Harness Engineering

**2026.02.11 · OpenAI**

[공식 원문](https://openai.com/index/harness-engineering/)

### 핵심 내용

OpenAI 내부에서 Codex를 활용해 대규모 소프트웨어를 개발하면서 인간 엔지니어의 역할과 개발환경을 어떻게 재설계했는지 설명한다.

### 주요 설계 원칙

| 구성 요소 | 역할 |
|---|---|
| `AGENTS.md` | 에이전트의 프로젝트 탐색 및 작업 지침 |
| `docs/` | 프로젝트 지식 저장소 |
| Architecture Rules | 모듈 간 의존성 및 구조 제한 |
| Custom Linters | 아키텍처 규칙 자동 검사 |
| Observability | 실행 결과와 시스템 상태 관찰 |
| Automated Review | 변경 사항 자동 검증 |

핵심은 에이전트가 저장소 내부에서 필요한 지식을 찾고, 직접 실행하며, 자신의 결과를 검증할 수 있도록 환경을 구축하는 것이다.

또한 아키텍처 제약을 문서와 프롬프트에만 의존하지 않고 코드와 자동화 도구를 통해 강제한다. [OpenAI](https://openai.com/index/harness-engineering/?utm_source=chatgpt.com)

**학습 목표 — Agent가 독립적으로 개발하더라도 프로젝트 아키텍처와 코드 품질을 어떻게 유지할 것인가?**

네가 이전에 개발하려던 `architecture-linter`, `ARCHITECTURE.md`, `AGENTS.md`와 직접적으로 연결돼.

---

## 07. Harness Design for Long-Running Apps

**2026.03.24 · Anthropic**

[공식 원문](https://www.anthropic.com/research/harness-design-long-running-apps)

### 핵심 내용

04번 문서에서 제시했던 장기 실행 하네스를 발전시키고, 모델의 성능 변화에 따라 하네스의 구성 요소가 얼마나 필요한지 실험한다.

### 주요 아키텍처

```mermaid
flowchart TD
    A[User Request] --> B[Planner]
    B --> C[Specification]
    C --> D[Generator]
    D --> E[Application]
    E --> F[Evaluator]
    F --> G{기준 충족}
    G -->|실패| D
    G -->|성공| H[완료]
```

| Agent | 담당 업무 |
|---|---|
| Planner | 요구사항 분석 및 상세 명세 작성 |
| Generator | 실제 애플리케이션 구현 |
| Evaluator | 독립적 품질 평가 및 피드백 |

### 모델 발전에 따른 설계 변화

| 모델 | 실험에서 적용한 변화 |
|---|---|
| Sonnet 4.5 | 명시적인 Context Reset 활용 |
| Opus 4.5 | Context Reset 제거 및 자동 압축 활용 |
| Opus 4.6 | 명시적인 Sprint 단위 분할 제거 실험 |

모델 자체의 능력이 개선되면 기존의 하네스 구성 요소가 불필요해지거나 오히려 성능을 제한할 수 있다. 따라서 구성 요소를 하나씩 제거하며 효과를 검증하는 과정이 중요하다. [anthropic.com](https://www.anthropic.com/research/harness-design-long-running-apps?utm_source=chatgpt.com)

**학습 목표 — Harness의 각 구성 요소가 실제 성능에 얼마나 기여하는지 어떻게 실험할 것인가?**

---

## 08. Scaling Managed Agents with Stable Interfaces

**2026.04.08 · Anthropic**

[공식 원문](https://www.anthropic.com/research/managed-agents)

### 핵심 내용

Claude Managed Agents를 구축하면서 에이전트 실행 인프라를 어떻게 설계했는지 공개한 문서다.

9개 자료 중 백엔드 및 시스템 아키텍처 관점에서 특히 중요한 자료다.

### 핵심 아키텍처

```mermaid
flowchart TD
    A[Client] --> B[Session]
    B <--> C[Harness]
    C <--> D[LLM]
    C <--> E[Sandbox]
    B <--> F[(Event Log)]
    E <--> G[File System]
    E <--> H[Tools]
```

| 구성 요소 | 책임 |
|---|---|
| Session | 영속적인 실행 기록 관리 |
| Harness | 모델 호출 및 실행 흐름 제어 |
| Sandbox | 코드 실행 및 환경 상호작용 |

### 주요 설계 원칙

- Session과 Context Window 분리
- Harness와 실행 환경 분리
- Event Log 기반 상태 복구
- 실행 인스턴스 교체 가능성 확보
- 모델 변경에 대응할 수 있는 안정적인 인터페이스 설계

특히 **Session이 보유하는 전체 실행 기록과 LLM에 실제 입력되는 Context를 분리한다**는 개념이 중요하다.

Harness가 비정상적으로 종료되더라도 새로운 인스턴스에서 기존 Session의 이벤트 기록을 조회하여 작업을 재개할 수 있다. [anthropic.com](https://www.anthropic.com/research/managed-agents?utm_source=chatgpt.com)

**학습 목표 — 장시간 실행되고 장애 복구가 가능한 Agent Runtime을 어떻게 설계할 것인가?**

---

## 09. Introducing the Agents API

**2026.09.10 · OpenAI**

[공식 원문](https://openai.com/index/introducing-the-agents-api/)

### 핵심 내용

OpenAI가 Codex에 사용되는 하네스와 실행 인프라를 개발자에게 API 형태로 제공하기 위해 공개한 제품 발표 문서다.

최초 공개 당시 Public Beta로 출시됐다.

### 주요 제공 기능

- Managed Agent Harness
- Cloud Execution Environment
- Sandbox
- 장기 작업 실행
- 파일 및 코드 실행 환경
- Tool Search
- 실행 환경 리소스 구성

특히 Tool Search를 활용해 필요한 도구의 정의를 동적으로 불러오고, 불필요한 Context 소비를 줄이는 방식을 소개한다. [OpenAI](https://openai.com/index/introducing-the-agents-api/?utm_source=chatgpt.com)

이 문서는 상용 플랫폼이 개발자의 어떤 구현 부담을 대신 처리하는지 파악하는 용도로 읽으면 된다.

**학습 목표 — 직접 구현해야 하는 영역과 기존 Agent 플랫폼에 위임할 수 있는 영역을 어떻게 구분할 것인가?**

---

# 4. 전체 기술 발전 흐름

```mermaid
flowchart TD
    A["2024.12 · Agent 설계 패턴"] --> B["2025.06 · Multi-Agent"]
    B --> C["2025.09 · Context Engineering"]
    C --> D["2025.11 · Long-running Harness"]
    D --> E["2026.01 · Agent Evaluation"]
    E --> F["2026.02 · 개발환경 설계"]
    F --> G["2026.03 · Harness 최적화"]
    G --> H["2026.04 · Agent Runtime"]
    H --> I["2026.09 · Managed Agent Platform"]
```

위 흐름은 해당 문서들의 공개 순서를 기반으로 정리한 것이며, 각 기술이 최초로 등장한 시기를 의미하지는 않아.

개인적으로 네 상황에서는 **01 → 02 → 04 → 06 → 08**을 가장 중요한 다섯 가지 자료로 선정하겠어.

이 다섯 개를 제대로 이해하면 다음의 설계 문제를 연결해서 생각할 수 있어.

- **Agent** — 누가 다음 행동을 결정하는가?
- **Context** — 모델은 어떤 정보를 보고 판단하는가?
- **Harness** — 모델의 행동을 어떻게 실행하고 통제하는가?
- **Environment** — 모델이 어떻게 실제 업무를 수행하고 검증하는가?
- **Runtime** — 실행을 어떻게 지속하고 복구하는가?

이후 03, 05, 07을 통해 병렬화와 성능 평가, 구조 최적화까지 공부하면 돼.