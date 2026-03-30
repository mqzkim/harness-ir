# Infra Viz — 상세 가이드

harness-infra 경로: `C:/Users/my/workspace/harness-infra`
harness-ir 경로: `C:/Users/my/workspace/harness-ir`
harness-ir GitHub: `https://github.com/mqzkim/harness-ir`

출력 경로 매핑:
| 출력물 | harness-ir 경로 |
|--------|----------------|
| 컴포넌트 인벤토리 | `data/inventory.json` |
| 변경 로그 | `data/changelog.json` |
| 스캔 메타 | `data/meta.json` |
| IR 슬라이드 | `ir/slides.json` |
| 전체 다이어그램 | `diagrams/architecture.mmd` |
| 레이어별 다이어그램 | `diagrams/layers/{layer}.mmd` |

---

## scan

harness-infra의 4개 레이어를 탐색하여 컴포넌트 인벤토리를 생성한다.

### 탐색 대상

| 레이어 | 경로 | 컴포넌트 유형 |
|--------|------|-------------|
| Agents | `harness-infra/agents/` | `*.md` |
| Scripts | `harness-infra/scripts/` | `*.mjs` |
| References | `harness-infra/references/` | `*.md` |
| Skills | `harness-infra/skills/` | `*/SKILL.md` |

### 페르소나 역할

- **Researcher**: 각 컴포넌트의 목적·의존 관계 파악
- **Historian**: 마지막 수정 시간 기록 (git log 활용)
- **Curator**: 중요도별 분류 (core / extension / utility)

### 출력 형식 (`inventory.md`)

```markdown
# Harness-Infra Inventory
생성일: YYYY-MM-DD

## Agents (N개)
| 이름 | 용도 | 의존 |
...

## Scripts (N개)
...
```

---

## diagram

컴포넌트 인벤토리를 바탕으로 Mermaid 다이어그램을 생성한다.

### 다이어그램 종류

#### 1. 전체 아키텍처 (`architecture.mmd`)

```mermaid
graph TD
  subgraph "User Scope (~/.claude)"
    Agents["Agents\n(architect, evaluators, creators)"]
    References["References\n(guides, criteria, formats)"]
    Scripts["Scripts\n(eval, loop, deploy)"]
  end
  subgraph "Project Scope (.claude/)"
    Skills["Skills\n(project-specific)"]
    Routing["routing.md"]
  end
  HarnessInfra["harness-infra\n(source)"] -->|symlink| Agents
  HarnessInfra -->|symlink| References
  HarnessInfra -->|symlink| Scripts
  Routing --> Skills
```

#### 2. 레이어별 다이어그램 (`layers/`)

- `layers/agents.mmd` — agent 간 호출 관계
- `layers/scripts.mmd` — script 의존성 흐름
- `layers/lifecycle.mmd` — lifecycle 단계 흐름도

### 페르소나 역할

- **Architect**: 레이어 분리와 의존 방향 결정
- **User Advocate**: 각 청중(신규 개발자/투자자/운영자)에 맞는 다이어그램 선택

---

## ir

투자자 및 신규 합류자를 위한 IR 덱을 마크다운으로 생성한다.

### IR 덱 구조 (`ir-deck.md`)

```
# Harness-Infra — System Overview

## 1. What Is This?
  - 한 문장 요약
  - 해결하는 문제

## 2. Architecture
  - 임베디드 Mermaid 다이어그램 (전체 아키텍처)

## 3. Key Components
  - Agents: 역할 목록
  - Scripts: 자동화 파이프라인
  - References: 평가 기준 체계

## 4. How It Works
  - 요청 흐름: 사용자 프롬프트 → routing → skill/agent
  - 평가 루프: creator → evaluator → PASS/FAIL → fix

## 5. Personas
  - 18개 페르소나 시스템 요약

## 6. Getting Started
  - 3분 온보딩 체크리스트
```

### 청중별 버전

| 버전 | 파일 | 초점 |
|------|------|------|
| 기술자 | `ir-deck-tech.md` | 아키텍처·코드 흐름 |
| 투자자 | `ir-deck-investor.md` | 가치 제안·확장성 |
| 신규 합류자 | `ir-deck-onboard.md` | 온보딩·운영 방법 |

### 페르소나 역할

- **User Advocate**: 청중별 언어·톤 조정
- **Curator**: 각 버전에서 우선 표시할 내용 선별

---

## update

harness-infra 변경을 감지하고 영향받는 자산만 재생성한다.

### 변경 감지

```bash
# 마지막 업데이트 이후 변경 파일
git -C <harness-infra-path> log --since="<last-update>" --name-only --format=""
```

### 영향 매핑

| 변경 파일 | 재생성 대상 |
|-----------|-----------|
| `agents/*.md` | `inventory.md`, `layers/agents.mmd` |
| `scripts/*.mjs` | `inventory.md`, `layers/scripts.mmd` |
| `references/lifecycle*.md` | `layers/lifecycle.mmd`, `ir-deck*.md` |
| `references/persona-catalog.md` | `ir-deck*.md` (섹션 5) |

### harness-ir 커밋

자산 재생성 후 반드시 harness-ir 레포에 커밋·푸시한다.

```bash
# 1. meta.json의 last_scan 업데이트
# 2. 영향받은 파일 스테이징
git -C <harness-ir-path> add data/ diagrams/ ir/

# 3. 커밋 (변경 요약 포함)
git -C <harness-ir-path> commit -m "update: <변경 내용 요약> (<날짜>)"

# 4. 푸시
git -C <harness-ir-path> push origin main
```

helix-co의 `/api/infra-ir` 라우트는 ISR(1시간) 캐시이므로
푸시 후 최대 1시간 내 helix-co 대시보드에 반영된다.

### 페르소나 역할

- **Historian**: 변경 이력 추적, changelog.json 업데이트
- **Optimizer**: 불필요한 재생성 최소화 (영향 범위만 갱신)
