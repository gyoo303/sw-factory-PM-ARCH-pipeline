# 04. 범위 정의 (C1)

## Architect 요약 블록
최종 확인: 확인됨 (user, 2026-12-04)
- 도메인: 한국어 음성 메모 한 건 → 수신자 한 명·용건·마감 추출 → 주소록 동기화 → 채점·보완(최대 2회) → 발송 처리(콘솔 로깅) → 이력 조회. 로컬 단일 사용자 도구 (`03-domain.md` §1)
- 현재 사이클: C1 / 진행 방식: 분석 / 규모: 경량 / 사용 형태: 단일 사용자 도구 / 실행 범위: 로컬 전용
- 특성: 해당: TR-07(Must), TR-08(Must), TR-09(Must), TR-17(Must), TR-18(Must), TR-P01(Must, `00-intake.md` §프로젝트 특성) / 해당(대체): 없음 / 해당 없음: 나머지 / 불명: 0 / 팩: 없음
- 범위 등급: 없음(MoSCoW만). 밸런스 변수: 없음
- 마일스톤(n일차, C-13 순서): M1 US-01 / M2 US-02~06 / M3 US-07 / M4 US-08·09 / M5 US-10·11 / M6 통합 (D-001)
- 확정 식별자(C-08·C-09·C-11): `VoiceMailState`, `quality_score`, `iteration_count`, `contacts_db`, `thread_id`, 노드 `process_audio`·`sync_contacts`·`critique_draft`·`refine_draft`·`send_email`, API `POST /v1/voice-mail/process`·`GET /v1/voice-mail/{thread_id}/history`
- 후보 식별자: `VoiceMemo`, `Contact`, `MailDraft`, `Critique`, `RunOutcome`, `upload_voice_memo`
- 실행 상태: 접수됨 → 추출됨 → 수신자 확정 → 검수됨 ⇄ 보완됨 → 발송됨(통과)·발송됨(기준 미달)·실패 (`03-domain.md` §5)
- INV: INV-01~10
- 반영할 C-ID: C-01~C-14 (모두 `고정`, C-01~C-13은 Q-004, C-14는 CR-001). C-12는 `범위 제외`(발송 → 콘솔 로깅), C-14는 로컬 PostgreSQL을 Docker Desktop으로
- →ARCH 질문: AQ-001~AQ-011 (`02-assumptions-questions.md` 끝)
- 화면: SCR-01 처리(업로드), SCR-02 이력, SCR-03 API 확인 경로. 업로드는 로컬 폴더 저장 후 경로로 처리 API 호출 (D-003 R7)
- 자율 결정: D-005, D-006 (`decision-log.md`)
- 읽을 곳: 규칙·상태·INV `03-domain.md` §4·5·7 / 거부 시나리오 `05-user-stories.md` REJ / 시험 기준 `06-acceptance-criteria.md` / 추적 `08-traceability.md`


## 1. MoSCoW 분류

범위 등급(프로파일 §5) 없음 → MoSCoW만 쓴다. 모든 REQ는 아래 한 칸에만 들어간다.

| 칸 | REQ | 근거 |
|---|---|---|
| Must | REQ-003~006, REQ-008~013, REQ-015~049 (45개) | 과제 명세의 지정 기능·제약(C-01~C-13 `고정`) |
| Should | 없음 | |
| Could | 없음 | |
| Won't | REQ-007의 "실제 메일 발송" | C-12 `범위 제외`: 발송은 콘솔 로깅과 발송 완료 메시지 기록으로 대신한다(REQ-043, REQ-044가 Must로 받음) |
| 배경 | REQ-001, REQ-002, REQ-014 | `[배경]` 태그 |

- 합계: Must 45 + Won't 1 + 배경 3 = 49 (누락·중복 0).
- REQ가 없는 Must: 화면 파일 업로드(Q-013 답, D-003 R7 확인). 최소 화면 2개(Q-002 답, C-05).

### 다른 Won't (요구사항에 없는 기능)
- 계정·로그인·여러 사용자(사용 형태 단일 사용자 도구)
- 데이터 삭제·보관 기간 관리(ASM-006, D-003 R6 확인)
- 수신자 여러 명, 참조(CC)(Q-010)
- 음성 외 입력(텍스트로 메일 요청), 메일 수정 화면
- 배포·외부 공개(실행 범위 로컬 전용)

## 2. 마일스톤

프로파일 §4 일정이 `미정`이라 날짜 대신 `n일차`로 쓴다. 순서는 C-13(Step 1 → 2 → 3 → 4)을 따른다. 

| ID | 이름 | 타임박스 | 완료 기준 |
|---|---|---|---|
| M1 | 실행 골격 (Step 1) | 1일차 | Docker Desktop으로 PostgreSQL 준비(C-14), `VoiceMailState` 정의, 예시 연락처 3건 (REQ-031, REQ-032, ASM-004) — US-01, AC-01-* |
| M2 | 노드 (Step 2) | 2~3일차 | `process_audio`·`sync_contacts`·`critique_draft`·`refine_draft`·`send_email` 각각 단독으로 동작, 실패 사유 기록 (REQ-015~020, REQ-033~044) — US-02~06, AC-02-*~AC-06-* |
| M3 | 분기·루프 (Step 3) | 4일차 | 그래프로 이어 통과·보완 1회·한도 도달·실패 경로가 끝까지 감 (REQ-021~025, REQ-045, REQ-046) — US-07, AC-07-1~4, NFR-03 |
| M4 | 체크포인터·API (Step 4) | 5일차 | lifespan 초기화, 처리·이력 API 2개, 형식·중복 실행 거부 (REQ-012, REQ-013, REQ-047~049) — US-08·09, AC-08-*, AC-09-* |
| M5 | 최소 화면 | 6일차 | 처리 화면(업로드)·결과·이력 화면 2개 (REQ-029, Q-002, Q-013) — US-10·11, AC-10-*, AC-11-* |
| M6 | 통합 점검·문서 | 7일차 | 처음부터 끝까지 실행 확인, 실행 방법 문서 — NFR-01·02·04·05 |

## 3. 범위 통제 근거
- **범위 등급 순서 규칙**: 없음(프로파일 §5 없음).
- **요구사항에 없는 기능은 Won't**: §1 "다른 Won't". 추가하려면 다음 사이클 입력으로 넣는다.
- **`범위 제외` 제약의 대체 방식**: C-12 — 실제 발송 대신 `send_email`이 메일 정보를 콘솔에 로깅하고 발송 완료 메시지를 기록한다.
- **고정 제약**: C-01~C-14는 모두 `고정`(Q-004 답, CR-001). 이름·순서·분기 조건·API 경로를 바꾸지 않는다.
