\- latch:library cache : library cache 래치를 잡기 위해 대기하는 이벤트. soft parsing을 위해 필요하다.
  - 하드파싱이 과다한 경우 (바인드 변수 사용, STATIC SQL 사용, session_cached_cursor 값 증가)
  - 자식커서가 많은 경우 (v$sqlarea.version_count)
  - SGA영역의 페이지 아웃 (메모리 과다사용 검출, 서버 파라미터 확인)

\- latch:cache buffers chains : DB버퍼캐시에 원하는 블록이 있는지 찾기 위해  래치 점유를 대기하는 이벤트
  - 블록을 과다사용하는 SQL 튜닝
  - 핫 블록 (PCTFREE를 높게 주거나 작은 크기의 블록 사용, 파티셔닝 적용, 해당블록의 로우들만 삭제 후 재삽입. 블록 경합을 줄여야)

\- latch:cache buffers lru chain : 프리버퍼를 찾기 위해 필요한 래치를 기다리는 이벤트
  - 블록을 과다사용하는 SQL튜닝
  - DB 버퍼 캐시 크기가 너무 작은 경우
  - 체크포인트 주기가 지나치게 짧은 경우 (FAST_START_MTTR_TARGET값 증가)

\- library cache pin :  LCO의 실행정보를 바꾸거나 참조하는 과정에서 경합이 발생할 때
  - 온라인 업무 중 DDL명령 수행 (업무 중 DDL 사용금지)

\- latch:shared pool(bind mismatch) : shared pool latch를 확보하기 위해 대기하는 이벤트
  - 동시에 여러 세션이 청크를 할당받아야 하는 경우
  - Shared Pool 단편화가 발생할 경우
  - Literal SQL로 인한 Hard Parsing의 과다 수행 (v$sysstat의 parse count(hard), parse time scp, parse time elapsed 지표 확인, 바인드 변수 사용)

\- kksfbc child complete : 자식 커서 생성이 완료될 때까지 세션이 대기하는 이벤트
  - 과도한 hard parsing (Static SQL, Bind Mismatch, Oracle Bug)

\- cursor : pin x wait on x : library cache pin 이벤트와 비슷하다. 래치가 아닌 뮤텍스다. 동일한 리소스를 사용하기 위해 뮤텍스를 대기하는 이벤트
  - \_kks_use_mutex_pin 파라미터 설정 값 확인 (10g 버전 : \_kks_use_mutex_pin 파라미터 false 변경, 11g부터는 \_kks_use_mutex_pin 파라미터 존재하지 않음)

\- latch free(simulator lru latch) : DB Cache Advisor 기능이 사용하는 메모리 영역을 보호하는 래치.
  - DB Buffer cache 가 수 GB 이상 사용시 simulator lru latch 경합 발생 (DB_CACHE_ADVICE 파라미터를 통하여 DB Cache Advisor 비활성화)
