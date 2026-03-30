# harness-ir

harness-infra 시스템의 시각화 자산 및 IR 자료 저장소.

## 구조

```
harness-ir/
├── data/
│   ├── meta.json        # 스캔 메타 (마지막 업데이트, 버전, 컴포넌트 수)
│   ├── inventory.json   # 전체 컴포넌트 목록 (agents, scripts, references, skills)
│   └── changelog.json   # harness-infra 변경 이력
├── diagrams/
│   ├── architecture.mmd # 전체 아키텍처 Mermaid 다이어그램
│   └── layers/          # 레이어별 다이어그램
└── ir/
    └── slides.json      # IR 슬라이드 데이터 (helix-co에서 서빙)
```

## 업데이트

helix-co의 `infra-viz` skill이 harness-infra를 스캔하여 이 레포를 자동 업데이트한다.

```
/infra-viz update   # harness-infra 변경 감지 → 영향받는 자산만 재생성 → 이 레포에 커밋
/infra-viz all      # 전체 재생성
```

## 연계

```
harness-infra  →  infra-viz skill  →  harness-ir  →  helix-co API  →  infra-intel 페이지
(소스)             (스캔·생성)          (자산 저장)     (서빙·캐싱)        (시각화 렌더)
```

## Raw API

helix-co는 아래 GitHub Raw URL로 데이터를 fetch한다.

```
https://raw.githubusercontent.com/mqzkim/harness-ir/main/data/meta.json
https://raw.githubusercontent.com/mqzkim/harness-ir/main/data/inventory.json
https://raw.githubusercontent.com/mqzkim/harness-ir/main/data/changelog.json
https://raw.githubusercontent.com/mqzkim/harness-ir/main/ir/slides.json
```
