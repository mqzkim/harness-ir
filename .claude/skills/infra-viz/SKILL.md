---
name: infra-viz
description: harness-infra 구조를 스캔하여 Mermaid 다이어그램, 컴포넌트 맵, IR 덱, 변경 로그 등 시각화 자산을 생성하고 지속 갱신한다. 시각화, visualization, IR, 프레젠테이션, 구조도, harness map 요청 시 사용한다.
user-invocable: true
argument-hint: "[scan|ir|diagram|update|all] [대상 경로 또는 컴포넌트 이름]"
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, Agent
personas: [Researcher, Architect, User Advocate, Historian, Curator]
---

# Infra Viz — Infra Intelligence 부서 핵심 스킬

harness-infra 전체 구조를 다양한 청중에게 전달 가능한 시각 자산으로 변환하고 지속 운영한다.

## 작업 유형

| 명령 | 동작 | 참조 |
|------|------|------|
| `scan` | harness-infra 구조 탐색 → 컴포넌트 인벤토리 생성 | `references/guide.md#scan` |
| `diagram` | Mermaid 다이어그램 생성 (전체/레이어별) | `references/guide.md#diagram` |
| `ir` | IR 덱 마크다운 생성 (투자자/신규 합류자용) | `references/guide.md#ir` |
| `update` | harness-infra 변경 감지 → 영향 자산 재생성 | `references/guide.md#update` |
| `all` | scan → diagram → ir 순서로 전체 실행 | — |

## 실행 절차

### Step 1: 인수 파싱

`$ARGUMENTS`에서 명령(`scan|ir|diagram|update|all`)과 대상 경로를 추출한다.
인수 없으면 → `all` 로 처리한다.

### Step 2: 참조 가이드 로드

```
Read: .claude/skills/infra-viz/references/guide.md
```

### Step 3: 명령 실행

명령별 상세 절차는 `references/guide.md` 참조.

출력 경로: `docs/infra-viz/` (없으면 생성)

| 출력물 | 파일 |
|--------|------|
| 컴포넌트 인벤토리 | `docs/infra-viz/inventory.md` |
| 전체 구조 다이어그램 | `docs/infra-viz/architecture.mmd` |
| 레이어별 다이어그램 | `docs/infra-viz/layers/` |
| IR 덱 | `docs/infra-viz/ir-deck.md` |
| 변경 로그 | `docs/infra-viz/changelog.md` |

### Step 4: 결과 보고

생성/갱신된 파일 목록과 주요 변경 요약을 출력한다.
