Oracle Wallet
\- 오라클이 제공하는 데이터 암복호화 솔루션
\- Wallet은 데이터를 암복호화할 수 있는 메커니즘을 보유하지만 키가 없으면 활성화되지 않는다.
  계좌정보를 확인하는데 공인인증서가 필요하지만 공인인증서를 활성화하기 위해
  사용자의 인증 (비밀번호 입력 또는 지문인식)이 필수인 것과 같은 이치이다.

wallet 사용법
1) DBA가 알고 있는 비밀번호로 wallet 활성화
  - DB와 wallet과 띨띨한 DBA 1명으로 DB 절도 가능.
2) 자동 로그인
  - 애플리케이션 기동 시 DBA의 개입 없이 DB를 접속하게 하는 기능
  - DB가 있어야 할 서버에서만 wallet이 활성화된다. 다른 머신에서는 작동 불능
  - DB와 wallet과 그 DB가 원래 있어야할 서버 기계까지 탈취해야 DB절도 가능.
3) HSM
  - DB 머신이 아닌 외부에 키를 보관. 안전성이 더욱 높아짐.

wallet 설정 시 유의사항 (출처 : 굿어스 기술문서)

1) CPU Overhead
\- 암,복호화 과정에서 5~10% 정도의 Overhead를 유발한다.

2) Storage 
\- 11g : Tablespace 암호화 시 Storage Overhead가 없다.
\- 10g : Column암호화 데이터는 일반 데이터보다 더 많은 용량을 사용한다.

3) Large Table Encryption
\- 사이즈가 큰 테이블에 대해 암호화 설정 시 redo size가 늘어나기 때문에 online redo log, redo log buffer 용량을 늘려야 한다.
\- Column 암호화 시 용량에 비례하여 암호화에 상당한 시간이 걸린다. 따라서 인덱스 제거 후 no salt 옵션으로 암호화 실행 후 인덱스를 재생성해야 한다.

4) Wallet file 관리
\- Wallet file을 원래의 위치 외에도 백업용으로 하나 더 복사해 두어야 한다.

5) RAC에서의 wallet
\- 공유 스토리지 (cf. ACFS, NFS 등) 또는 ASM에 Wallet file을 두어야 한다.

- 기타 제약사항은 굿어스 기술문서 참고
	

wallet 설정 방법 (완료되면 DB Restert)

1) sqlnet.ora 에 wallet 설정 ($ORACLE_HOME/network/admin/sqlnet.ora) 
   ENCRYPTION_WALLET_LOCATION=(SOURCE=(METHOD=FILE)(METHOD_DATA=(DIRECTORY=/u01/app/wallet)))

2) alter system으로 wallet 설정
  alter system set encryption key identified by "oracle"; -- oracle 비밀번호를 가진 wallet 생성 확인

- DB 시작 시 wallet은 closed된 상태이다. 암호화된 데이터를 읽고 쓰기 위해서는 반드시 wallet을 open해야 한다.

Transparent 컬럼 레벨 암호화 (10gR2)

1) 컬럼 레벨 암호화 설정
create table t 2 (c1 varchar2(30)
                      ,c2 varchar2(30) ENCRYPT  using ‘3DES168’ no salt 'NOMAC'<- 암호화 대상 컬럼에 추가해야 할 키워드 , 언두, 리두에 있는 데이터까지 모두 암호화된다.
) 

\- no salt : salt란 임의의 문자열을 seed로 하여 암호화하는 것으로 보안성을 강화한다. 하지만 1 row 당 16byte의 용량이 추가되며 인덱스로 사용할 컬럼이라면 salt 옵션을 사용해선 안된다.
\- NOMAC : 암/복호화 시 무결성 체크를 하지 않게 하여 Overhead를 경감시킨다. 암호화 데이터 부분 외에도 20byte의 용량을 요구한다.
\- 제약사항 : 암호화 컬럼에 함수기반 인덱스를 사용할 수 없다. 꼭 사용해야 한다면 Tablespace 레벨 암호화가 된 테이블스페이스로 테이블을 move해야 한다.

Tablespace 레벨 암호화

1) Tablespace 레벨 암호화 설정방법

 create tablespace _Tablespace_name_
 datafile ’ Itmp/encrypted.dbf ’
 size 1m encryption default storage (encrypt)

2) Tablespace 레벨 암호화 해지
\- Tablespace 에 속한 테이블을 datapump, sqlloader 등을 이용하여 일반 Tablespace로 move하면 된다.

좀더 알아보기

\- 암호화 테이블에 대한 제약사항 더 살펴보기
\- 자동로그인 방법과 한계 알아보기 (orapki)
\- OWM으로 wallet을 gui환경에서 관리하기
