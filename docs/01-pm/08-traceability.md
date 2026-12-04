# 08. 추적 매트릭스 (C1)

> 외부 평가 기준 없음(프로파일 §6) → 기본 추적만 한다.

## 1. REQ → US / NFR / Won't / 배경
| REQ | 연결 | NFR |
|---|---|---|
| REQ-001 | 배경 |  |
| REQ-002 | 배경 |  |
| REQ-003 | US-02 |  |
| REQ-004 | US-03 |  |
| REQ-005 | US-02, US-05 |  |
| REQ-006 | US-04 |  |
| REQ-007 | Won't(실제 발송, C-12) / US-06 |  |
| REQ-008 | US-02 |  |
| REQ-009 | US-02 |  |
| REQ-010 | US-03 |  |
| REQ-011 | US-07 |  |
| REQ-012 | US-08 |  |
| REQ-013 | US-08 |  |
| REQ-014 | 배경 |  |
| REQ-015 | US-02 |  |
| REQ-016 | US-02 |  |
| REQ-017 | US-02 |  |
| REQ-018 | US-03 |  |
| REQ-019 | US-03 |  |
| REQ-020 | US-04 |  |
| REQ-021 | US-07 |  |
| REQ-022 | US-07 |  |
| REQ-023 | US-07 |  |
| REQ-024 | US-07 |  |
| REQ-025 | US-07 |  |
| REQ-026 | US-07 |  |
| REQ-027 | US-02 |  |
| REQ-028 | US-08 |  |
| REQ-029 | US-10, US-11 |  |
| REQ-030 | US-01 | NFR-05 |
| REQ-031 | US-01 | NFR-01 |
| REQ-032 | US-01 |  |
| REQ-033 | US-02 | NFR-04 |
| REQ-034 | US-02 |  |
| REQ-035 | US-02 | NFR-04 |
| REQ-036 | US-03 |  |
| REQ-037 | US-03 |  |
| REQ-038 | US-03 |  |
| REQ-039 | US-04 |  |
| REQ-040 | US-04 |  |
| REQ-041 | US-05 |  |
| REQ-042 | US-05 |  |
| REQ-043 | US-06 |  |
| REQ-044 | US-06 |  |
| REQ-045 | US-07 | NFR-03 |
| REQ-046 | US-07 | NFR-03 |
| REQ-047 | US-08 |  |
| REQ-048 | US-08 |  |
| REQ-049 | US-09, US-11 |  |

- 49/49 연결, 빈 행 0. 배경 3, Won't 1(REQ-007의 실제 발송 부분, 발송 단계 자체는 US-06).
- REQ가 없는 Must 근거: Q-002(최소 화면) → US-10·US-11, Q-013(업로드) → US-10.

## 2. US → AC → SCR
| US | MoSCoW | 마일스톤 | AC | SCR·확인 경로 |
|---|---|---|---|---|
| US-01 | Must | M1 | AC-01-1, AC-01-2, AC-01-3 | SCR-03 |
| US-02 | Must | M2 | AC-02-1, AC-02-2, AC-02-3, AC-02-4, AC-02-5, AC-02-6 | SCR-03 (결과는 SCR-01) |
| US-03 | Must | M2 | AC-03-1, AC-03-2, AC-03-3, AC-03-4, AC-03-5 | SCR-03 (주소록은 SCR-02) |
| US-04 | Must | M2 | AC-04-1, AC-04-2 | SCR-03 (SCR-02 회차별 채점) |
| US-05 | Must | M2 | AC-05-1, AC-05-2 | SCR-03 (SCR-02 단계별 진행) |
| US-06 | Must | M2 | AC-06-1, AC-06-2 | SCR-01 결과 상자 |
| US-07 | Must | M3 | AC-07-1, AC-07-2, AC-07-3, AC-07-4 | SCR-02 단계별 진행 |
| US-08 | Must | M4 | AC-08-1, AC-08-2, AC-08-3, AC-08-4, AC-08-5, AC-08-6 | SCR-03, SCR-01 |
| US-09 | Must | M4 | AC-09-1, AC-09-2 | SCR-03, SCR-02 |
| US-10 | Must | M5 | AC-10-1, AC-10-2, AC-10-3 | SCR-01 |
| US-11 | Must | M5 | AC-11-1, AC-11-2 | SCR-02 |

- 모든 US에 AC ≥ 1, 예외 AC 포함. 모든 Must US에 SCR 또는 확인 경로 있음.

## 3. NFR 근거
| NFR | 근거 |
|---|---|
| NFR-01 | REQ-031, C-14, AQ-008 |
| NFR-02 | Q-008 |
| NFR-03 | C-10, REQ-045, REQ-046, INV-01 |
| NFR-04 | C-03, REQ-035, INV-09 |
| NFR-05 | ASM-004 (D-003 R4) |
| NFR-06 | Q-012 |
| NFR-07 | D-003 R5, AQ-002 |

## 4. 특성(TR) → 산출물
| TR | P3 | P5 REJ | P6 AC·NFR | P7 |
|---|---|---|---|---|
| TR-07 파일 | §4 음성 메모 규칙 | REJ-11, REJ-16 | AC-08-2, AC-10-2, NFR-06 | SCR-01 입력 오류 |
| TR-08 외부 연동 | §5 실패 행 | REJ-05, REJ-09 | AC-02-6, AC-05-2, NFR-07 | SCR-01 실패 |
| TR-09 화면 | — | REJ-16~18 | AC-10-*, AC-11-* | SCR-01, SCR-02 상태별 표시 |
| TR-17 보존 | §6 | — | NFR-04 | SCR-02 갱신된 주소록 |
| TR-18 AI 모델 | §4 추출·검수 규칙 | REJ-02~05, REJ-08 | AC-02-4~6, AC-04-2 | — |
| TR-P01 에이전트 워크플로 | §5 실행 상태 흐름, INV-01·07·10 | REJ-10 | AC-07-1~4, NFR-03, AC-09-1 | SCR-02 단계별 진행 |
