\- log buffer space : 리두로그버퍼에 리두 엔트리를 기록하기 위해 대기하는 이벤트. 리두로그 버퍼의 리두 엔트리들을 리두로그파일로 내리기 위해 LGWR가 작업하는 동안에는 신규 리두엔트리를 기록하지 못하기 때문에
                            발생하는 현상
  - 생성되는 리두의 양에 비해 로그버퍼의 크기가 작은 경우 (LOG_BUFFERS크기를 충분히 크게 한다. 참고로 STATIC PARAMETER임)

\- redo file parallel write : LGWR의 작업 자체가 느려서 발생하는 이벤트
  - File System I/O 성능에 문제가 있음 (redo write / redo blocks written/ redo write time)
  - Redo 발생량이 많다 (redo size/redo entries)

\- log file switch completion : 로그 스위치가 완료되기까지 대기하는 이벤트
  - 생성되는 리두의 양에 비해 로그버퍼의 크기가 작은 경우 (v$sysstat redo size 지표 모니터링 및 LOG_BUFFERS 파라미터 사이즈 확인)

\- log file sync : 커밋/롤백 후에 LGWR작업이 끝날 때까지 대기하는 이벤트 (sync write 통계정보)
  - 과다한 COMMIT 횟수
  - I/O 시스템의 성능 저하
  - 불필요한 REDO 데이터 생성
  - REDO BUFFER가 지나치게 크게 설정된 경우
