# Infra Intelligence Department

harness-infra 구조 시각화·IR 자료·지속 운영 데이터 관리.

## 라우팅

→ `routing.md`

## 참조

| 파일 | 내용 |
|------|------|
| `data/meta.json` | 스캔 메타 (last_scan, version, component_count) |
| `data/inventory.json` | 전체 컴포넌트 목록 |
| `ir/slides.json` | IR 슬라이드 데이터 |
| `~/.claude/references/workspace-context.md` | 워크스페이스 전체 구조 |

## 데이터 흐름

```
harness-infra → infra-viz skill → data/*.json + ir/ → GitHub → helix-co /api/infra-ir
```
