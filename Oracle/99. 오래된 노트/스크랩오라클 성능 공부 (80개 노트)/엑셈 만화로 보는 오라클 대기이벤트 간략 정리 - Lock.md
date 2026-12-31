\- enq:TX - row lock contention : 동일한 row를 dml작업하기 위해 대기하는 이벤트, Insert중 PK 제약조건 위배 시 발생
  - v$lock, v$session.blocking_session 등을 찾아 확인.
  - 락 홀더 세션의 작업자에게 커밋, 롤백 요청하거나 심하면 kill session해야 함
  - 비트맵 인덱스 사용 (비트맵 인덱스는 DML 작업 시 세그먼트 단위의 락이 발생하여 다른 DML을 모두 막아버림)

\- enq: TX - index contention : insert해야 하는 인덱스 블록이 꽉 차서 인덱스 분할(split)이 발생할 때 대기하는 이벤트
                                           시퀀스 값으로 데이터를 입력하는 인덱스의 경우 동일한 블록에 대한 insert가 빈번하여 특정 블록에 dml이 몰린다.
  - 동시에 여러 세션이 동일한 테이블에 대한 대량의 dml 발생
  - 인덱스 키 컬럼의 변겅, 인덱스 블록의 크기 변경, reverse index사용하여 블록 경합 방지
  - v$sysstat의 leaf node splits, leaf node 90-10 splits, branch node splits 통계정보 이용.

\- enq: TX - allocate ITL Entry : 블록 헤더의 ITL Entry (Transaction Slot)를 확보하지 못해 대기하는 이벤트
  - v$segment_statistics 뷰를 통해 어떤 세그먼트에서 ITL 부족에 의한 경합이 발생하는지 확인(ITL waits 통계정보)
  - INITRANS, MAXTRANS 값은 11g부터는 조정 불가능, PCTFREE값을 비정상적으로 설정하는 경우 ITL Entry를 생성할 공간이 부족해져 발생할 수 잇다.

\- enq: TM-contention : 테이블에 대한 DDL로 TM락을 X모드로 확보하여 DML 작업을 할 수 없는 경우
  - 9i버전 : 인덱스가 없는 FK.(FK 인덱스 생성하여 해소, 10g이상부터는 이런 현상 없음)
  - 부적절한 DDL 수행(DBA_DML_LOCK 뷰를 통해 확인, ONLINE 옵션 사용, PARALLEL DDL 사용)

\- enq:US-contention : 언두 세그먼트 확보를 위해 대기하는 이벤트
  - 온라인 US의 개수가 적은 상태에서 다량의 트랜잭션 발생 (10511 이벤트 수행하여 SMON이 US를 오프라인 상태로 변경하지 못하도록 설정)

\- enq:SQ-contention : 캐시 속성을 부여한 시퀀스에서 채번을 기다리는 이벤트 (row cache lock과 sv락과는 구별해야 한다)
  - 캐시 값을 크게 증가시켜야 함, RAC 환경에서는 가능한 NOORDER 속성 부여

\- enq:HW-contention : HWM를 변경 완료되기까지 대기하는 이벤트
  - FLM을 사용하는 환경 : FREELIST 속성값을 동시 트랜잭션 수를 고려해 충분히 설정 (10 이상은 무의미함)
                                     \_BUMP_HIGHWATER_MARK_COUNT 히든 파라미터 값을 크게 설정
  - ASSM : 익스텐트의 크기를 크게 설정

\- enq:ST-contention : 딕셔너리 익스텐트 관리 방식의 시스템에서 FET$, UET$ 딕셔너리 테이블에 대한 경합으로 발생
  - 오라클 8i부터 제공되는 LMT (LOCALLY) 도입으로 대부분 해소된다.

\- enq:TC-contention : 병렬 쿼리에서 DIRECT PATH READ를 위한 PARTIAL CHECKPOINT가 완료될 때까지 대기하는 이벤트
  - Thread Checkpoint 락의 준말 
  - 잦은 Parallel SQL 수행. (Parallel SQL수행이 불필요한지 확인)
