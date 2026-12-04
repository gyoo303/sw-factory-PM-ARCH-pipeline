# 에이전트 파이프라인 템플릿

사용자 요구사항에서 기획 → 설계 → 구현 → 검증까지를 Claude 에이전트 단계로 나눠 진행하기 위한 저장소입니다. 아직 특정 프로젝트의 코드는 없습니다.

> 프로젝트를 시작하면 이 파일은 ARCH 단계가 정한 README 티켓에서 그 프로젝트의 README로 바뀝니다.

## 단계

```
PM → ARCH → DB → BE → FE → QA → 사람 확인 → PR merge
```

| 단계 | 스킬 | 하는 일 |
|---|---|---|
| PM | `pm-agent` | 프로젝트 분류(특성 판정), 요구사항 정리, 질문, 도메인·범위·스토리·수용 기준 |
| ARCH | `architect-agent` | 드라이버, ADR, 데이터·인터페이스 설계, 구조·컨벤션, 품질 게이트, 구현 티켓 |
| DB·BE·FE·QA | `db-agent` 등 | ARCH 티켓 단위 구현과 검증 |

## 시작하는 법

1. 요구사항 문서를 `docs/00-inputs/`에 넣습니다. 형식은 자유입니다(마크다운, PDF, 워드, 슬라이드, 스프레드시트, 이미지 등).
2. Claude Code에서 `pm-agent` 스킬로 PM 단계를 시작합니다(헤드리스: `scripts/run-stage.sh PM`).
3. PM이 먼저 입력 문서를 등록하고 프로젝트 프로파일 초안(`docs/00-inputs/project-profile.md`: 입력 문서 목록, 제약 대장, 일정·팀 등)을 근거와 함께 씁니다. 초안을 검토하고 질문에 답해 확인하면 PM이 다음 태스크로 진행합니다. 결정이 필요한 곳에서는 선택지별 장단점을 쉬운 말로 보여 주고 묻습니다.

프로파일을 직접 쓰고 싶으면 `.claude/skills/pm-agent/references/project-profile-template.md`를 복사해 채우고 첫 줄을 `상태: 확인됨 (C1, 날짜, 작성자)`로 둡니다. 이때 PM은 초안 단계를 건너뜁니다.

## 기준 문서

- `AGENTS.md`: 모든 에이전트가 따르는 파이프라인 규칙
- `docs/PIPELINE.md`: 산출물 경로 레지스트리, 사용 규칙, 점검·실행 방법
- `.claude/skills/pm-agent/references/`: 프로파일 템플릿, 특성 카탈로그, 특성별 팩
- `scripts/check-handoff.mjs`, `scripts/run-stage.sh`: 단계 입력·산출물 점검과 순차 실행 (Node 필요)
