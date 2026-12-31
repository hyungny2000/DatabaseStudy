1-3. RAC 정지 (노드 2~4개, CRS까지)

    1-3-1. DB 정지 (RAC의 모든 인스턴스를 내려야) (오라클 계정)

      - 첫 번째 노드에서만 DB종료 명령어 쓸 준비
        - sqlplus에 접속해서 (ss) show parameter name
          - db_name : 데이터베이스 이름
          - instance_name ; 인스턴스 이름
        - oracle> srvctl stop database -d db_home
      - 나머지 세 노드에는 alert log를 tail로 본다.
      - 첫 번째 노드에서 DB종료 명령어 실행
      - ps -ef|grep pmon : 조회가 안되면 OK
      - 각 노드마다 alert log를 확인한다.

    1-3-2. CRS정지 (root 계정에서 실행)(노드마다 명령어를 쳐야 한다.)

       - 각 노드마다 명령어 실행
         - su -
         - crsctl stop crs
       - crsctl status res -t : 조회 안되면 OK
       - ps -ef|grep d.bin
         - 아무것도 안뜨거나 grep d.bin만 뜨면 OK

    -- RAC 노드 하나만 정지하기

    1. 정지할 노드로 접속해서 정지
      - sqlplus에 접속해서 show parameter name : db_name, instance_name을 알아낸다.
        - oracle> srvctl stop instance -d db_name -i instance_name
      - ps -ef|grep pmon : 조회안되면 ok

1-4. RAC 켜기

    1-4-1. 서버를 재기동할 때 CRS와 instance가 자동으로 올라오므로 따로 조치할 건 없다.
      - log와 프로세스 확인
        - dblog : alert log경로로 곧바로 이동하는 alias
        - vi alert\* 명령으로 alert log의 내용을 확인하여 에러체크
        - ps -ef|grep pmon, ps -ef|grep d.bin으로 인스턴스, CRS기동 확인
    1-4-2. instance가 online인지 확인
    1-4-3. 오렌지로 붙는지 확인하여 리스너 체크
       - srvctl status listener -l listener_name
    1-4-4. 리소스 확인
       - srvctl status res -t
       - ora.DB_NAME.db : 인스턴스. open 확인
       - asm : asm. start 확인

1-5. RAC에서 데이터 이관 시 noarchiveliog mode로 변환

    1-5-1. RAC를 다 내린 상태에서 sys,system로 들어감
    1-5-2. 한쪽 인스턴스에서 STARTUP MOUNT
    1-5-3. alter database noarchivelog
    1-5-4. archive log list
    1-5-5. shutdown immediate
