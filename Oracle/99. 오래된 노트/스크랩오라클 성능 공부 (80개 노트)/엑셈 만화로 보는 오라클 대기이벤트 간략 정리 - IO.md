IO
\-db file sequential read : 싱글블록 I/O 수행 시 대기하는 이벤트
 - 비효율적인 인덱스 스캔
 - ROW CHAINING, ROW MIGRATION (analyze table)
 - Selectivity가 좋지 않은 인덱스

\- db file scattered read : 멀티블록 I/O 수행 시 대기하는 이벤트
 - 비효율적인 table full scan
 - DB 버퍼 크기가 지나치게 작아 반복적인 physical I/O 유발
 - 불필요한 IFFS 사용

\- direct path read : 병렬 쿼리 수행 시 슬레이브 세션에서 direct path I/O에 의해 발생된다.
  - 병렬쿼리 튜닝

\- direct path write : CTAS, INSERT APPEND, SQL LOADER WITH DIRECT MODE로 수행 시 동반됨
  - 대량 DIRECT LOAD를 유발하는 SQL문 파악하여 병렬 모드로 수행하게끔 유도
  - 너무 오래 또는 자주 나타나면 성능 지연이 나타날 수 있으나 잠깐 등장하는 것은 큰 문제가 되지 않는다.

\- direct path read temp (direct path write temp) : 정렬작업을 위해 임시 테이블스페이스를 I/O할 때 나타남
  - 대용량 정렬작업을 하는 SQL문 찾아 튜닝
  - 튜닝 후에도 개선이 되지 않으면 PGA_AGGREGATE_TARGET 값 증가시켜야

\- db file parallel read :  prefetch (NL join 10g New Feature)
  - SQL NL JOIN시 발생하는 PREFETCH는 긍정적인 영향이나. 성능 저하시에는 SQL 실행계획을 점검해야 한다.

\- db file parallel write : DBWR가 프리버퍼를 확보하기 위해 더티블록을 디스크로 내리는 동안 발생하는 이벤트. 기다리는 세션에는 free buffer wait이벤트가 발생
                                 DBWR의 디스크 I/O가 너무 많거나 너무 느리거나 하면 성능 저하로 이어질 수도 있으나, 잠깐 나타나는 정도로는 문제되지 않는다.
  - I/O시스템의 저하된 성능 향상(Raw Device 사용, DB_WRITER_PROCESSES 값 증가)
  - 불필요한 체크포인트 줄여야 함(FAST_START_MTTR_TARGET 증가, 리두로그 파일의 크기 증가시킴)
  - 비효율적인 DB버퍼 사용 줄여야 함 (KEEP, RECYCLE 영역 사용 고려)

\- control file parallel write : 세션이 모든 컨트롤파일에 대한 쓰기 요청이 완료되기를 대기할 때 발생함.
  - 로그 스위치의 빈도수 줄여야 함 (v$log_history 등으로 확인, 리두버퍼 용량 늘리거나 리두로그 파일 용량, 그룹 수 늘려야)
  - Nologging에 의한 데이터파일의 잦은 변경

\- read by other session : 세션1이 디스크로 올리고자 하는 버퍼를 이미 다른 세션인 세션2가 디스크로 올리는 중일 때 발생
  - 크게 문제가 되지 않음
  - physical I/O를 줄여야 함. 

\- write complete waits : 세션들이 DBWR프로세스의 체크포인트 작업 중인 버퍼들을 읽고자 할 때 체크포인트가 끝날 때까지 대기하는 이벤트
  - DBWR의 과도한 작업량 (FAST_START_MTTR_TARGET 값 증가, DB 버퍼 캐시의 용량 증가시켜 Physical I/O 감소)
