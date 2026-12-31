1) srvctl 유틸로 리스너 추가 (grid user)
    srvctl add listener -l LSNR_RACSRC -p 1551

2) oracle 계정으로 local listener 등록 (apply to each node)

   alter system set local_listener='(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.0.141)(PORT=1551))' scope=both;
   alter system set local_listener='(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.0.142)(PORT=1551))' scope=both;

3) 서비스 등록
   alter system register;

4) 클라이언트 측의 $ORACLE_HOME/newtork/admin/tnsnames.ora의 tns정보 수정
