# 06. 수용 기준 (C1)

> 결과의 종류(성공, 입력 오류, 충돌, 대상 없음, 실패)를 상태 코드로 바꾸는 대응은 Architect가 정한다. 모델 응답이 필요한 AC는 가짜 모델 응답으로 시험한다(방법은 ARCH, TR-P01). 문구는 핵심 낱말 포함이 기본이다.

## 기능 AC

### US-01
- AC-01-1 Given 빈 상태 저장소 When 서버를 처음 띄우면 Then 주소록에 예시 연락처 3건이 있다
- AC-01-2 Given 예시 연락처가 이미 있음 When 서버를 다시 띄우면 Then 주소록은 여전히 3건이다
- AC-01-3 Given 상태 저장소에 연결할 수 없음 When 서버를 띄우면 Then 서버가 시작하지 않고 연결 실패 사유가 로그에 남는다

### US-02
- AC-02-1 Given 수신자 이름·용건·"다음 주 금요일까지"가 담긴 한국어 음성 When `process_audio`가 실행되면 Then 상태에 전사 원문·수신자 이름·제목·본문이 채워지고 본문에 한국 시간 기준 실제 날짜(YYYY-MM-DD 또는 월·일)가 들어간다
- AC-02-2 Given 마감을 말하지 않은 음성 When 추출하면 Then 본문에 날짜가 들어가지 않는다 (INV-08)
- AC-02-3 Given 이메일 주소를 말한 음성 When 추출하면 Then 수신자 이메일이 상태에 채워진다
- AC-02-4 Given 수신자 두 명이 나오는 음성 When 추출하면 Then 실행이 실패로 끝나고 사유에 "수신자가 여러 명"이 있다
- AC-02-5 Given 모델이 필수 항목 없는 응답(또는 형식이 어긋난 응답)을 줌 When 추출하면 Then 실패로 끝나고 사유에 "추출 실패"가 있다
- AC-02-6 Given 모델 호출이 오류·쿼터 초과·시간 초과로 끝남 When 추출하면 Then 실패로 끝나고 사유가 남으며, 사유·로그에 API 키가 없다

### US-03
- AC-03-1 Given 예시 연락처 중 한 이름을 말하고 주소는 말하지 않은 음성 When `sync_contacts` Then 수신자 이메일이 주소록의 주소로 확정된다
- AC-03-2 Given 주소록에 없는 이름, 음성에 주소 있음 When 동기화 Then 그 이름·주소가 주소록에 새로 등록된다
- AC-03-3 Given 주소록에 있는 이름, 음성에 다른 주소 When 동기화 Then 주소록이 음성 주소로 갱신되고 주소록의 그 이름은 여전히 1건이다
- AC-03-4 Given 주소록에 없는 이름, 음성에 주소 없음 When 동기화 Then 실패로 끝나고 사유에 "수신자 주소 없음"이 있으며 발송 처리 로그가 없다
- AC-03-5 Given 음성의 주소가 이메일 형식이 아님 When 동기화 Then 실패("이메일 형식 오류")로 끝나고 주소록은 바뀌지 않는다

### US-04
- AC-04-1 Given 초안 When `critique_draft` Then `quality_score`가 1~5 정수이고 피드백이 비어 있지 않다
- AC-04-2 Given 모델이 점수 없는 응답(또는 6점)을 줌 When 채점 Then 실패("채점 실패")로 끝난다

### US-05
- AC-05-1 Given `iteration_count` = 0, 피드백 있음 When `refine_draft` Then 제목 또는 본문이 바뀌고 `iteration_count` = 1이다
- AC-05-2 Given 다시 쓰기 중 모델 오류 When `refine_draft` Then 실패로 끝나고 `iteration_count`는 늘지 않는다

### US-06
- AC-06-1 Given 점수 4 이상 초안 When `send_email` Then 콘솔에 수신자·제목·본문이 한 번 로깅되고 발송 완료 메시지가 기록된다
- AC-06-2 Given 보완 2회 후 점수 3 When `send_email` Then 결과·이력에 "품질 기준 미달"과 마지막 점수·피드백이 남는다

### US-07
- AC-07-1 (통과) Given 첫 채점 4점 When 실행 Then 노드 순서가 process_audio → sync_contacts → critique_draft → send_email이고 `iteration_count` = 0이다
- AC-07-2 (보완 1회) Given 채점 3점, 보완 뒤 4점 When 실행 Then critique_draft가 2번, refine_draft가 1번 실행되고 발송됨(통과)으로 끝난다
- AC-07-3 (한도 도달) Given 채점이 항상 2점 When 실행 Then refine_draft는 정확히 2번, critique_draft는 3번 실행되고 발송됨(기준 미달)으로 끝난다 (INV-01)
- AC-07-4 (실패) Given `sync_contacts`에서 실패 When 실행 Then critique_draft·send_email이 실행되지 않고 실패 상태와 사유가 저장된다

### US-08
- AC-08-1 Given 조건에 맞는 wav 파일 경로, 새 thread_id When 처리 요청 Then 성공으로 끝 상태와 최종 메일(수신자·제목·본문)·점수를 돌려받는다
- AC-08-2 Given 없는 경로 / .m4a 파일 / 3분 초과 / 20MB 초과 When 처리 요청 Then 각각 입력 오류이고 사유에 "파일 없음" / "형식" / "길이" / "크기"가 있으며 실행이 만들어지지 않는다
- AC-08-3 Given 빈 thread_id When 처리 요청 Then 입력 오류
- AC-08-4 Given 이미 처리한 thread_id When 다시 요청 Then 충돌("이미 있는 실행")이고 기존 이력은 바뀌지 않는다
- AC-08-5 Given 파이프라인이 실패하는 음성 When 처리 요청 Then 실패 결과(끝 상태 실패, 사유)를 돌려받고 이력 조회로도 같은 사유가 보인다
- AC-08-6 Given 서버 시작 When lifespan이 실행되면 Then 체크포인터 setup이 끝난 뒤 요청을 받는다

### US-09
- AC-09-1 Given 끝난 실행 When 이력 조회 Then 단계별 진행, 회차별 점수·피드백, 최종 메일, 갱신된 주소록, 끝 상태가 있다
- AC-09-2 Given 없는 thread_id When 이력 조회 Then 대상 없음

### US-10
- AC-10-1 Given 처리 화면 When 조건에 맞는 파일과 새 thread_id로 처리 Then 처리 중 표시 뒤 끝 상태와 최종 메일이 보이고, 파일이 로컬 업로드 폴더에 저장된다
- AC-10-2 Given 20MB 초과 파일 When 처리 Then 파일이 저장되지 않고 "크기" 사유가 화면에 보인다
- AC-10-3 Given 이미 쓴 thread_id When 처리 Then "이미 있는 실행"이 화면에 보인다

### US-11
- AC-11-1 Given 기준 미달로 끝난 실행 When 이력 화면에서 조회 Then 회차별 점수·피드백과 "품질 기준 미달" 표시가 보인다
- AC-11-2 Given 없는 thread_id When 조회 Then "실행을 찾을 수 없음"이 보인다

## 비기능 NFR

| ID | 영역 | 기준 | 근거 |
|---|---|---|---|
| NFR-01 | 실행 | Docker Desktop으로 PostgreSQL을 띄운 뒤 문서화된 실행 명령으로 기동 시 오류 0 (명령은 ARCH가 정함, AQ-008) | REQ-031, C-14, M6 |
| NFR-02 | 예외 | 모든 오류 응답이 같은 형식(결과의 종류 + 사유)이고, 같은 원인은 항상 같은 결과의 종류 | Q-008 |
| NFR-03 | 루프 | 어떤 모델 응답에서도 `critique_draft` 실행 ≤ 3회, `refine_draft` ≤ 2회 | C-10, INV-01 |
| NFR-04 | 보안 | 응답·이력·콘솔 로그 어디에도 API 키 문자열이 0회 나타남 | C-03, INV-09 |
| NFR-05 | 데이터 | 첫 기동 후 주소록 3건 | ASM-004 |
| NFR-06 | 입력 | wav·mp3, 3분·20MB 이하만 처리 | Q-012 |
| NFR-07 | 시간 | 모델 호출 1회가 시간 제한(ARCH가 정함, AQ-002)을 넘으면 실패로 끝남 | D-003 R5 |
