---
source: http://semode.tistory.com/84
---
## [oracle rac tde](http://semode.tistory.com/84)

2016.12.08 16:35

1\. 구성 절차 (RAC 2대)

  1) RAC 에서는 먼저 1 번노드에서 Wallet 과 Master Key 를 생성 

  2) 2 번노드로 Copy 를 하여 reopen 

  3) 2 번 노드로 copy 를 한 후에는 wallet 을 재오픈 \[ID 567287.1\]

  cat  $ORACLE_HOME/network/admin/sqlnet.ora

  ENCRYPTION_WALLET_LOCATION= (SOURCE=(METHOD=FILE)(METHOD_DATA= (DIRECTORY=/oracle/test1/)))

 alter system set encryption key identified by "oracle";  -- master 키 생성 

  select \* from v$encryption_wallet;

   alter system set wallet close identified by ‚oracle‛;

   alter system set wallet open identified by "oracle";

   또는

   mkstore -wrl  .  -create

2\. 주의 사항 

 - 각 인스턴스의 SQLNET.ORA 파일은 wallet 경로가 기입되어 있어야 한다. 

 - 하나의 인스턴스에서 Master Key 를 생성 및 설정을 해주어야 하고, 그 이후에 다른 노드로 copy 를 해야 한다. 

 - 다른 노드로 복사가 완료 되었다면 모든 인스턴스에서 wallet 을 재오픈

 - Master Key 의 대한 변경 및 설정시에는 Wallet 을 Open 하거나 Close 를 하면 안된다.  - Master Key 의 대한 변경 및 설정시에는 모든 TDE 작업을 수행되어선 안된다. 

 - Wallet Open 또는 Close 시에는 RAC 모든 인스턴스에서 Open, Close 를 해야한다. 

3\. orakpi를 사용한 자동 로그인

  orapki wallet create -wallet /oracle/test1/ -auto_login -pwd "oracle"

  orapki wallet display -wallet .

   ALTER SYSTEM SET ENCRYPTION KEY \["certificate_ID"\] IDENTIFIED BY "password" 

   alter system set wallet open identified by ‚password‛;   -- wallet open 

   alter system set wallet close identified by ‚password‛;   -- wallet close 

   alter system set wallet close;    -- auto-login wallet 사용시 wallet close 

4\. orakpi를 사용한 패스워드 변경

   orapki wallet change_pwd -wallet \-oldpwd \-newpwd  

5\. tablespace 암호화

 CREATE TABLESPACE test DATAFILE '/oradata/test01.dbf' SIZE 1000M ENCRYPTION USING 'AES256' DEFAULT STORAGE(ENCRYPT); 

 select \* from v$encrypted_tablespaces; 

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=84>

#### '[RDB](http://semode.tistory.com/category/RDB) > [Oracle](http://semode.tistory.com/category/RDB/Oracle)' 카테고리의 다른 글

|     |     |
| :--- | ---: |
| [logmnr 설정](http://semode.tistory.com/169)  (0) | 2017.07.18 |
| [DBCA 오라클 DB생성](http://semode.tistory.com/86)  (0) | 2017.01.23 |
| [oracle rac tde](http://semode.tistory.com/84)  (0) | 2016.12.08 |
| [Oracle RAC: Rotating the TDE Master Key and Oracle Wallet Password with a Wallet Copy on Each Node](http://semode.tistory.com/83)  (0) | 2016.12.08 |
| [oracle key vault 구성](http://semode.tistory.com/82)  (0) | 2016.12.08 |
| [Oracle Odbc를 사용한 MySQL 데이터 연결](http://semode.tistory.com/3)  (0) | 2015.12.07 |

NAME
PASSWORD
HOMEPAGE

SECRET

[PREV](http://semode.tistory.com/86) [1](http://semode.tistory.com/169)[69](http://semode.tistory.com/89)[70](http://semode.tistory.com/88)[71](http://semode.tistory.com/87)[72](http://semode.tistory.com/86)[74](http://semode.tistory.com/83)[75](http://semode.tistory.com/82)[76](http://semode.tistory.com/81)[77](http://semode.tistory.com/80)[145](http://semode.tistory.com/2) [NEXT](http://semode.tistory.com/83)

#### [+ Recent posts](http://semode.tistory.com/category)

- [logmnr 설정](http://semode.tistory.com/169)

- [docker](http://semode.tistory.com/167)
- [ansible playbook 반복 처리..](http://semode.tistory.com/166)
- [ansible task 주요 설정키](http://semode.tistory.com/165)

Powered by [Tistory](http://www.tistory.com/), Designed by [wallel](http://wallel.com/)
[Rss Feed](http://semode.tistory.com/rss) and [Twitter](https://www.twitter.com/), [Facebook](https://www.facebook.com/), [Youtube](https://www.youtube.com/), [Google+](https://plus.google.com/)

1\. rac 환경

![[]]

ENCRYPTION_WALLET_LOCATION = (SOURCE = (METHOD = FILE) (METHOD_DATA = (DIRECTORY = /etc/ORACLE/WALLETS/rac-hr/))) 

mkdir –pv ORACLE/WALLETS/rac-hr

chown –R oracle:oinstall ORACLE  

chmod –R 700 ORACLE 

\-- RAC TNS_ADMIN 환경 등록

 srvctl setenv database –d rac-hr –t TNS_ADMIN=/u01/app/oracle/product/11.2/rac-hr/network/admin

\-- master key 변경

alter system set encryption key identified by "password"

\-- wallet 내용 확인

orapki wallet display -wallet 

\-- wallet 패스워드 변경

orapki wallet change_pwd -wallet /etc/ORACLE/WALLETS/rac-hr

![[]]

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=83>

#### '[RDB](http://semode.tistory.com/category/RDB) > [Oracle](http://semode.tistory.com/category/RDB/Oracle)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [logmnr 설정](http://semode.tistory.com/169)  (0) | 2017.07.18 |
| [DBCA 오라클 DB생성](http://semode.tistory.com/86)  (0) | 2017.01.23 |
| [oracle rac tde](http://semode.tistory.com/84)  (0) | 2016.12.08 |
| [Oracle RAC: Rotating the TDE Master Key and Oracle Wallet Password with a Wallet Copy on Each Node](http://semode.tistory.com/83)  (0) | 2016.12.08 |
| [oracle key vault 구성](http://semode.tistory.com/82)  (0) | 2016.12.08 |
| [Oracle Odbc를 사용한 MySQL 데이터 연결](http://semode.tistory.com/3)  (0) | 2015.12.07 |

NAME
PASSWORD
HOMEPAGE

SECRET

1. 제공 기능
	1) A centralized platform to securely store and manage encryption keys, [credential file](https://docs.oracle.com/cd/E50341_01/doc.1210/e41361/glossary.htm#BABHGGCE)s, Oracle wallets, and Java keystores. 
	    - Manage the key lifecycle, including creation, rotation, and removal, for all endpoints
	    - Prevent the loss of keys and wallets due to forgotten passwords or accidentally deleted wallets and keystores
	2) Easy enrollment and provisioning of endpoints
	3) The ability to work with other Oracle products
	
2.  기본 아키텍처![[okvag_vm_015.png]]
	1) Transparent Data Encryption refers to Oracle databases that have tables and tablespaces configured to use TDE
	2) Other Keystore Files can be JCEKS keystores that you upload to Oracle Key Vault from endpoints or download from Key Vault to endpoint
	3) Management Console refers to the Oracle Key Vault graphical user interface, in which you log in to manage objects that you upload to Key Vault
	4) Appliance Backup refers to a backup device for Oracle Key Vault data, which you configure for a high availability environment
	5) Oracle Wallets and Java Keystores refers to the wallets and keystores that you upload to Oracle Key Vault and download to endpoints
	
3. 구성 절차
	1) Install and configure Oracle Key Vault
	2) Configure a high availability environment for your Oracle Key Vault endpoints
	3) Create users to manage the day-to-day tasks for Oracle Key Vault
	4) Add endpoints so that users can use Oracle Key Vault to store their security objects
	5) Manage the Oracle Key Vault [virtual wallet](https://docs.oracle.com/cd/E50341_01/doc.1210/e41361/glossary.htm#BABBBFJB)s
	6) Enroll endpoints and then upload or download security objects between the endpoints and Oracle Key Vault
	7) Manage the endpoint data
	8) Perform periodic maintenance tasks
	
4.  인프라 구성
	![[okvag_vm_004.png]]
	1) 서버 사양
	    - cpu : 최소 2 x86 cores (Intel Westmere or later)
	    - memory : 최소 4GB 이상
	    - Disk : 최소 500GB 이상
	    - Network interface : one network interface 
	    - os : oracle linux release 5 update 10
	2) 네트웍 포트
	
	| Port Number | Protocol | Descriptions |
	| --- | --- | --- |
	| `22` | SSH/SCP Port | Used by Oracle Key Vault administrators and support personnel to remotely administer Oracle Key Vault.<br><br>See the description of the Network Services pane under ["Settings for Configurations Page"](https://docs.oracle.com/cd/E50341_01/doc.1210/e41361/okv_appliance.htm#CHDFJDAG). |
	| `443` | HTTPS Port | Used by web clients such as browsers to communicate with Oracle Key Vault. |
	| `1522` | Database TCPS Listener Port | Listener Port<br><br>Used for communication between the Oracle Key Vault primary and standby appliances in high availability configurations. |
	| `5696` | KMIP Port | Used by Oracle Key Vault endpoints and third party KMIP clients to communicate with the Oracle Key Vault KMIP Server.<br><br>See ["Endpoint okvclient.ora Configuration File"](https://docs.oracle.com/cd/E50341_01/doc.1210/e41361/okv_endpoints.htm#CIACFBAJ). |
	
	3) install 과정
	
	   - IP, network mask, gateway 확인후
	
	   - key vault cd insert 
	
	     ![[okv_27.png]]
	
	     => install 입력
	
	     ![[okv_28.png]]
	
	     => install password 입력 (대문자, 소문자, 숫자, 특수기호 포함하여 8자 이상 입력)
	
	     ![[okv_29.png]]
	
	     => interface 선택
	
	     ![[okv_30.png]]
	
	     => select 선택하여 다음으로 진행
	     ![[okv_32.png]]
	     => 네트웍 정보 입력
	     ![[okv31.png]]
	     => 설치가 완료후 위와 같은 화면이 표시됨
	
5. install후 진행과정
	
	postinstallation tasks에서 administrative user accouts, recovery passphrase, and optionally, dsn 설정을 진행
	
	1) open a web browser
	
	2) oracle key value 서버에 접속 => [https://192.0.2.254](https://192.0.2.254/)  (위에 install 과정시 지정한 ip 주소)
	
	    인증키에 대해 untrusted 메시지가 나올 경우 무시하고 계속해서 진행
	
	3) 다음 화면이 나오면, 초기 입력한 패스워드를 입력하고 login in 수행
	
	    ![[initial_screen1.png]]
	
	4) one time post-install 설정 페이지에서 아래와 같은 정보 입력
	
	    - Administrative role information  (key, system, audit 계정 설정)
	
	     ![[okv_14.png]]
	
	      ![[okv_14a.png]]
	
	\- Recovery passphrase (backup 데이터 접근시 사용하는 패스워드 설정, 새로운 roles 또는 복구시 사용)
	
	    ![[okv_14b.png]]
	
	    Root/Support 패스워드는 복구시 기존에 백업과 동일하게 복구,  Time과 DNS 입력 
	
	5) 지금까지 입력한 정보를 저장 (save)
	
	   입력 완료후 로그인 화면으로 
	
	   ![[okv16.png]]
	
6. Management console
	
	key vault에 대한 대부분에 작업을 수행하기 위해 아래와 같이 웹페이지 로그인하여 작업을 수행
	
	1) open a web browser
	
	2) https 웹페이지 접근
	
	    [https://192.0.2.254](https://192.0.2.254/)  (이전에 셋팅한 ip address)
	
	   ![[okv16.png]]
	
7. Endpoint 추가
	1) endpoint 등록 2가지 방식
	    - Administrator-initiated enrollment : system administrator에 의해 생성
	    - Endpoint self-enrollment : test 목적으로 유용하며,  share 되지 않은 개별키 저장시 적합
	2) endpoint 등록 상태
	    - Registered : admin에 의해 endpoint가 등록되고 enrollment token이 발급되어 있는 상태
	                          하지만, okvclient.jar 파일 endpoint에 download 되지 않은 상태
	    - enrolled : endpoint가 enrollment token를 가지고 있는 상태
	3) endpoint 등록 
	    - Key vault management로 로그인
	    - endpoint tab에서 endpoint 선택
	      ![[okv_001.png]]
	   - 위에 화면에서 add 버튼 선택후 아래 정보 입력
	      ![[okv_002.png]]
	   - register 버튼 click (temporary one-time token 생성)
	4) endpoint 삭제 또는 재동록
	   - Log in to the Oracle Key Vault management console
	   - Select the Endpoints tab, and then select Endpoints.
	   - Select the check box beside the endpoint name
	   - Click Delete or Enroll
	5) endpoint를 group 추가
	   - Log in to the Oracle Key Vault management console
	   - Select the Endpoints tab, and then select Endpoints
	   - Select the endpoint to be added to a group
	   - Click Add in the Endpoint Group Membership region of the Endpoint Details page
	   - Click Save
	
8. endpint groups  추가
	1) endpoint group 추가
	   - Log in to the Oracle Key Vault management console
	   - Select the Endpoints tab
	   - Select Endpoint Groups
	     ![[okv_004.png]]   - Click the Create Endpoint Group button
	   - On the Create Endpoint Group page, enter the name of the new group and a brief description
	   - Select the check box next to each endpoint name that you want to add to the group
	     ![[okv_34.png]]
	   - save
	
9. endpoint client 설치 및 구성
	1) enrool and provision the endpoing
	   - As an [endpoint administrator](https://docs.oracle.com/cd/E50341_01/doc.1210/e41361/glossary.htm#BABHFCJG), log in to the endpoint (db 서버)
	   - Connect to the Oracle Key Vault management console
	     [https://192.0.2.254](https://192.0.2.254/)
	   - When the Oracle Key Vault management console login page appears, do not log in
	     ![[okv_login_screen.png]]
	   - Under the login area, click the Endpoint Enrollment and Software Download link
	     ![[okv_15.png]]  -  Under Enroll Endpoint, do one of the following:
	      Enter the enrollment token that was supplied by the Oracle Key Vault user with the System Administrator role and press Submit Token
	  - Click Enroll to complete the process
	  - Save the file to the desired location
	  - Install the `okvclient.jar` file on the endpoint 
	2) install the oracle key vault client software
	  - Ensure that you have the necessary privileges to install software on the endpoint.
	  - Ensure that you have JDK 1.4 or later installed and that the `PATH` environment variable includes the `java` executable
	  - Navigate to the directory in which you saved the `okvclient.jar` file
	  - Run the `java` command to install the `okvclient.jar` file
	    java -jar okvclient.jar -d /home/oracle/okvutil -v
	    The `-d` argument specifies the directory location for the Oracle Key Vault software and configuration files, in this case, the `$OKV_HOME` directory  - When prompted, do one of the following to store the credentials for accessing Oracle Key Vault in an Oracle wallet file
	    a. For a password-protected wallet, enter a password between 8 and 30 characters, and then press Enter. This password will be required when the endpoint connects to Oracle Key Vault.
	        (If necessary, you can change this password later on by using the `okvutil changepwd` command.)    b. For an auto-login wallet, do not enter a password. Press Enter only. No password is required when the endpoint connects to Oracle Key Vault
	  - If you are planning to use a TDE direct connection, then run `root.sh` to copy the `liborapkcs.so` file (located in the `lib` directory) to the following directory
	    sudo ./$OKV_HOME/bin/root.sh (/opt/oracle/extapi/64/hsm/oracle/1.0.0)
	  - `OKV_HOME`  set
	3) okvutil utility 사용
	  The `okvutil` utility syntax enables you to list, download, upload, and change passwords for security objects.  - okvutil command arguments \[-v verbosity_level\]    okvutil list \[-l location -t type | -g group\] \[-v verbosity_level\]     type : wallet, jks, jceks    exam) okvutil list -t WALLET -l /home/oracle/wallets  
	    okvutil upload \[-o\] -l location -t type \[-g group\] \[-d description\] \[-v verbosity_level\]    exam)  okvutil upload -l ./fin_jceks.jck -t JCEKS -g fin_wal -v 2                 okvutil upload -l . -t WALLET -g FinanceWallet   (input password without password)
	    okvutil download -l location -t type \[-g group | -i object_id\] \[-o\] \[-v verbosity_level\]    exam)  okvutil download -l ./fin/okv/work -t JCEKS -g FinanceWallet    the `okvutil changepwd` enables you to change the password of a Key Vault endpoint.
	    okvutil changepwd -l ./home/oracle/okvutil/ssl -t WALLET     For a password-protected wallet, enter a password between 8 and 30 characters, and then press Enter. This password will be required when the endpoint connects to Oracle Key Vault. (If necessary, you can change this password later on by using the `okvutil changepwd` command.) 
10.  기존 TDE wallet 를 oracle key vault로 마이그 
	1) Back up the database that contains the data that you want to migrate
	2) Complete the enrollment of the endpoint
	3) If you have not done so already, then upload the existing Oracle wallet to Key Vault, by using the `okvutil upload` command
	4) Configure the Oracle Database `sqlnet.ora` file for the HSM as follows
	      ENCRYPTION_WALLET_LOCATION=(SOURCE=(METHOD=HSM)(METHOD_DATA=(DIRECTORY=wallet_location)))
	5) Reconnect to the database if you are in SQL\*Plus
	6) Query the `V$ENCRYPTION_WALLET` dynamic view to ensure that the `METHOD_DATA` setting in the `sqlnet.ora file` changed. The output of the query should now show `METHOD=HSM`
	  SELECT \* FROM V$ENCRYPTION_WALLET;7) If the endpoint is a Release 11gR2 Oracle database, then close the local Oracle wallet and open the HSM wallet
	    - auto login case    oracle$ cd <wallet location>
	    oracle$ mv cwallet.sso cwallet.sso.bak
	    sqlplus> alter system set wallet close;
	    - password-protected case
	    alter system set wallet open identified by "<HSM connect string>";
	8) Migrate from TDE wallets to Oracle Key Vault
	   - with password for installing endpoint client software     alter system set encryption key identified by "<endpoint password>" migrate using "<wallet password>"; 
	   - auto login case
	    alter system set encryption key identified by "null" migrate using "<wallet password>"; 
	9) Open the wallet. If the endpoint requires a password to connect to Oracle Key Vault, then enter the password
	    ALTER SYSTEM SET ENCRYPTION WALLET OPEN IDENTIFIED BY "Key_Vault_endpoint_password"; 
	10) After you complete the migration, if you are using an auto-login wallet, then re-enable it by renaming the `cwallet.sso.bak` file to `cwallet.sso`
11.  High Availability, backup and restore.
	
	분리된 2대에 appliacees를 준비해서 각각 서버에 인증서를 copy 및 복제
	1) High Availability 
	   - Acquire the IP address and certificate for both of the appliances involved as follows:
	   - Go to the Oracle Key Vault management console for the standby appliance
	
	   - From this appliance, select the System tab
	
	   - Click the High Availability menu
	
	   - Enter the IP address of the primary server in the Peer system IP Address field
	
	   - Paste the certificate of the primary server in a Peer system Certificate
	
	   - Click Save
	
	   - Log in to the Oracle Key Vault management console for the primary appliance
	
	   - Select the System tab/the High Availability menu
	
	   - Select the Configure this system as the Primary server check box
	
	      ![[okv_23.png]]
	
	      Failover Timeout를 입력 (10분 입력시 10분후 take over 수행)
	
	     - In the Peer system IP Address field, enter the IP address of the standby server as a peer system
	
	     - In the Peer system Certificate field, paste in the certificate of the standby server as a Peer system
	
	     - Click Save
	
	     - Click Activate  (시스템 reboot 발생)
	
	      ![[okv_23a.png]]
	
	2) Backup
	
	   - Select the System tab, and then click the System Backup menu   ![[okv_17.png]]   - Click Manage Backup Destinations
	
	![[okv_19.jpg]]
	
	  - Select Create to create a new remote backup destination, which will appear in the table
	
	![[okv_20.jpg]]
	
	백업은 스케쥴이 가능하며, 해당 스케쥴을 작성하여 등록하여 수행
	

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=82>

#### '[RDB](http://semode.tistory.com/category/RDB) > [Oracle](http://semode.tistory.com/category/RDB/Oracle)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [logmnr 설정](http://semode.tistory.com/169)  (0) | 2017.07.18 |
| [DBCA 오라클 DB생성](http://semode.tistory.com/86)  (0) | 2017.01.23 |
| [oracle rac tde](http://semode.tistory.com/84)  (0) | 2016.12.08 |
| [Oracle RAC: Rotating the TDE Master Key and Oracle Wallet Password with a Wallet Copy on Each Node](http://semode.tistory.com/83)  (0) | 2016.12.08 |
| [oracle key vault 구성](http://semode.tistory.com/82)  (0) | 2016.12.08 |
| [Oracle Odbc를 사용한 MySQL 데이터 연결](http://semode.tistory.com/3)  (0) | 2015.12.07 |

1\. spark application on yarn

   1) cpu 옵션

      --executor-cores  (spark.executor.cores)

   2) 메모리 옵션

      --executor-memory (spark.executor.memory)

   3) executor 수 

      --num-executors (spark.executor.instances)

2\. spark memory 사용

![[spark-tuning2-f1.png]]

spark.yarn.executor.memoryOverhead  => max(384, .07 \* spark.executor.memroy)

applicationmaster가 yarn에게 해당 container를 요청

1) client mode

    1 core and 1GB

2) cluster mode (applicationmaster -> driver call)

    --driver-memroy 

    --driver-cores

    single executor 기준 : 최대 64GB 사용 가능

3) example

   nodemanager : 6개  (cpu : 16 cores, memory : 64GB)

   yarn.nodemanager.resource.memory-mb : 63 \* 1024

   yarn.nodemanager.resource.cpu-vcores : 15

   (os 자원 사용을 위해 전체 할당은 금지)

   설정 : --num-executors 6 --executor-cores 15 --executor-memory 63G

   ==> application master가 1core를 사용함으로 불가, 메모리도 memoryoverhead가

         필요함으로 63G 설정불가

   변경 : --num-executors 17 --executor-cores 5 --executor-memroy 19G

   ==> executor 수 : 17/6(서버) = 3,     63/3 = 21.21 - (21.21 \* 0.07) = 19G     

3\.  partitions 수 튜닝 (shuffing 최소화)

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=81>

![[image_03_001.jpg]]

![[243BEC47584405E72A4684.png|530]]

1\. create datafram from rdd

val colors = List("white","green","yellow","red","brown","pink")  

val color_df = sc.parallelize(colors).map(x => (x,x.length)).toDF("color","length")

color_df 

res0: org.apache.spark.sql.DataFrame = \[color: string, length: int\] 

color_df.dtypes  //Note the implicit type inference   

res1: Array\[(String, String)\] = Array((color,StringType), (length,IntegerType)) 

color_df.show()

2 create dataframe from json

val df = sqlContext.read.json("./authors.json")

df.show()

3\. create dataframe from jdbc

spark-shell --driver-class-path /user/share/mysql-connector.jar

val peopleDF = sqlContext.read.format("jdbc").options( 

           Map("url" -> "jdbc:mysql://localhost", 

               "dbtable" -> "test.people", 

               "user" -> "root", 

               "password" -> "mysql")).load()

peopleDF.show() 

4\. create dataframe from apache parquet

peopleDF.write.parquet("writers.parquet")

val writersDF = sqlContext.read.parquet("writers.parquet")  

5\. 기타 operations

val colors = List("white","green","yellow","red","brown","pink") 

val color_df = sc.parallelize(colors) 

        .map(x => (x,x.length)).toDF("color","length") 

color_df.dtypes 

color_df.count()

color_df.columns

color_df.drop("length").show()

color_df.toJSON.first() 

color_df.filter(color_df("length").between(4,5)) 

       .select(color_df("color").alias("mid_length")).show() 

color_df.filter(color_df("length") > 4).filter(color_df( "color")!=="white").show()

color_df..sort("color").show()

color_df.orderBy("length","color").take(4) 

color_df.sort(color_df("length").desc, color_df("color").asc).show()

color_df.groupBy("length").count().show() 

val df1 = sqlContext.read.json("./authors_missing.json") 

df1.show()

val df2 = df1.na.drop() 

df2.show()

1. young \= users.filter(users.age < 21)

- young.registerTempTable("young")
- context.sql("SELECT count(\*) FROM young")

df.createOrReplaceTempView("people")

**val** sqlDF **\=** spark.sql("SELECT \* FROM people")
sqlDF.show()

1. 

**import** **spark.implicits.\_**
df.printSchema()
**case** **class** **Person**(name**:** String, age**:** Long)

_// Encoders are created for case classes_
**val** caseClassDS **\=** **Seq**(**Person**("Andy", 32)).toDS()
caseClassDS.show()
_// +----+---+_
_// |name|age|_
_// +----+---+_
_// |Andy| 32|_
_// +----+---+_

_// Encoders for most common types are automatically provided by importing spark.implicits.\__
**val** primitiveDS **\=** **Seq**(1, 2, 3).toDS()
primitiveDS.map(**\_** + 1).collect() _// Returns: Array(2, 3, 4)_

_// DataFrames can be converted to a Dataset by providing a class. Mapping will be done by name_
**val** path **\=** "examples/src/main/resources/people.json"
**val** peopleDS **\=** spark.read.json(path).as\[Person\]
peopleDS.show()

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=80>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Spark](http://semode.tistory.com/category/NoSQL/Spark)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [spark sql](http://semode.tistory.com/80)  (0) | 2016.12.02 |
| [spark library 유형](http://semode.tistory.com/75)  (0) | 2016.11.06 |
| [spark 파일(데이터) 포맷](http://semode.tistory.com/53)  (0) | 2016.07.05 |
| [spark 대화형 쉘](http://semode.tistory.com/50)  (0) | 2016.07.01 |
| [spark configuration for elasticsearch-hadoop](http://semode.tistory.com/48)  (1) | 2016.06.22 |

데이터 치환(Data Redaction)은 모든 개인 식별 정보(PII: Personally Identifiable Information)와 같은 민감한 정보를 보호하는 주요 방법입니다. 개인 식별 정보(PII)는자체 데이터로만 또는 다른 정보와 결합되어 특정 개인을 식별하거나 그 사람의 위치 정보를 식별할 수 있는 것을 의미합니다. Redaction 기능을 사용하면 PII 정보를 식별 정보를 포함하지 않는 패턴으로 변환 할 수 있습니다. 예를 들면, 123-45-6789와 같은 주민번호(Social Security Number)를 다음과 같은 형식과 같이 인지할 수 없는 문자열로 변환할 수 있습니다: XXX-XX-XXXX 또는 XXX-XX-6789.

하둡내의 데이터를 보호하기 위해서 암호화 기술을 사용할 수 있지만, 암호화만을 사용하여 하둡내의 데이터를 보호하는 경우에 발생할 수 있는 문제점은 클러스터내의 모든 데이터에 대한 접근 권한을 가지는 관리자의 경우, 이 관리자는 복호화된 민감한 사용자 데이터에 대한 접근 권한을 가지는 것을 의미합니다. 비록 데이터에 적절한 ACL이 있는 사용자 조차도 민감한 데이터에 대한 로그나 쿼리에 대한 접근 권한을 가질수 있기 때문에 이러한 환경에서는 민감한 데이터가 전체 또는 일부 유출될 수도 있습니다. 

데이터 치환(Data Redaction)은 PCI와 HIPAA와 같은 산업 표준 규정을 준수하기 위해 활용해야되는 중요 기능을 제공합니다. 이 기능을 활용하여 민감한 사용자 정보는 클러스터 관리자나 데이터 분석가와 같은 다른 채널의 사용자들이 활용할 수 없도록 방지해야 합니다.   

## Log and Query Redaction - Scope and Rules

CDH내의 데이터 치환(Data Redaction)은 민감한 SQL 데이터 및  로그 파일을 대상으로 합니다. HDFS 서비스\-수준 구성정보를 변경하여 전체 클러스터 대상으로 Redaction을 Enable 또는 Disable 할 수 있습니다. Redaction은 메타데이터가 아닌 데이터 자체에 민감한 정보가 있음을 가정으로 구현됩니다. 특정 파일에 대한 Redaction 기능을 활성화한 경우, 해당 파일내에 있는 민감한 데이터만이 치환됩니다. 파일의 이름이나 파일의 소유자와 같은 메타데이터는 치환대상이 될 수 없습니다.

Data Redaction이 enabled된 경우, 다음과 같은 데이터들이 치환됩니다 :

·         HDFS내의 로그 및 종속된 모든 클러스터 서비스. Log Redaction 기능은 Isilon기반의 클러스터에서는 사용할 수 없습니다.

·         Cloudera Navigator에 전송되는 감사 데이터(Audit Data)

·         Hue, Hive 및 Impala에서 출력되는 SQL 쿼리 스트링.

**Redaction Rules**

Redaction 기능은 패턴 매칭을 기반으로 합니다. 주민등록번호, 신용카드 번호와 일자와 같은 민감한 정보의 패턴을 검색할 수 있는 Redaction Rule을 정의하기 위해서 Regular Expression을 사용합니다. 

Redaction Rule을 생성하기 위해서 다음과 같이 Cloudera Manager를 사용합니다:  

·         **Search:** 데이터에 매핑되는 정규식 표현(Regular Expression). 데이터에 정규식과 매핑되는 패턴이 검출되는 경우, 대체 문자열(Replace String)으로 해당 데이터가 변경됩니다. 예를 들어, 신용카드 번호를 치환하기 위한 정규식 표현식(Regular Expression)은 "\\d{4}\[^\\w\]\\d{4}\[^\\w\]\\d{4}\[^\\w\]\\d{4}"와 같습니다..

·         **Replace:** 정규식 표현식으로 검색된 데이터를 수정할 문자열(String)로 스트링 값입니다. 예를 들어, 신용카드의 카드 번호를 X 문자열로 변경하기 위해서는 대체 문자열(Replace String)의 값은 XXXX-XXXX-XXXX-XXXX입니다.

·         **Trigger:** 데이터 상에서 검색할 간략한 문자열을 지정(선택 사항). Redactor는Trigger에 정의된 문자열이 해당 데이터에 있는 경우에만 정규식 표현식과 데이터가 일치하는지 여부를 검색합니다. Trigger 항목을 기입하지 않는 경우에는 데이터가 검색 정규 표현식과 패턴이 매핑되는 경우에만 데이터를 수정합니다. 단순한 스트링 매칭이 Regular Expression Matching 보다는 빠르기 때문에, 이 옵션을 사용하면 성능을 개선 시킬 수 있습니다. 

다음은 Cloudera Manager에 사전에 정의된 Redaction Rule입니다. 복수 개의 Redaction Rule은 순차적으로 실행됩니다. 아래의 예에서는 최초 신용카드의 데이터가 치환되며, 그 다음으로 SSN, Email 정보 순서로 치환되며, 마지막에는 Hostname의 정보가 치환됩니다. 

| **Redaction Rule** | **Search Expression** | **Replace Expression** |
| --- | --- | --- |
| Credit Card numbers (with separator) | \\d{4}\[^\\w\]\\d{4}\[^\\w\]\\d{4}\[^\\w\]\\d{4} | XXXX-XXXX-XXXX-XXXX |
| Social Security numbers (with separator) | \\d{3}\[^\\w\]\\d{2}\[^\\w\]\\d{4} | XXX-XX-XXXX |
| Email addresses | \\b(\[A-Za-z0-9\]\|\[A-Za-z0-9\]\[A-Za-z0-9\\-\\.\_\] \\ \*\[A-Za-z0-9\])@((\[A-Za-z0-9\]\|\[A-Za-z\] \\ \[A-Za-z0-9\\-\]\*\[A-Za-z0-9\])\\.)+(\[A-Za-z0-9\] \\ \|\[A-Za-z0-9\]\[A-Za-z0-9\\-\]\*\[A-Za-z0-9\])\\b | [email@redacted.host](http://semode.tistory.com/84mailto:email@redacted.host) |
| Hostnames | \\b((\[A-Za-z\]\|\[A-Za-z\]\[A-Za-z0-9\\-\] \\ \*\[A-Za-z0-9\])\\.)+(\[A-Za-z0-9\] \\ \|\[A-Za-z0-9\]\[A-Za-z0-9\\-\]\*\[A-Za-z0-9\])\\b | HOSTNAME.REDACTED |

## Enabling Log and Query Redaction Using Cloudera Manager

Cloudera Manager의 레이아웃은 크게 1) Classic Layout과 2) New Layout이 있으며, Cloudera는 클래식 모드 대신 New Layout 사용을 권장합니다. New Layout은 Redaction Rule을 사전에 구성하고 테스트 할 수 있습니다. Cloudera Manager를 활용하여 "Log and Query Redaction"을 구성하기 위해서는 :

1.    **HDFS** 서비스로 이동.

2.    **Configuration** 탭 클릭.

3.    검색 창에서, 다음과 같은 Redaction 속성을 표시하기 위해 옵션 값을 입력: 

| **Property** | **Description** |
| --- | --- |
| **Enable Log and Query Redaction** | 클러스터에 "Log and Query Redaction"을 적용하기 위한 체크박스 - 체크박스 확인란을 선택 |
| **Log and Query Redaction Policy** | Log 파일과 Query 스트링에서 민감한 정보를 수정하는 룰(Rule) 목록입니다. 미리 구성된 룰을 사용하거나, 사용자 룰(Custom Rule)을 추가하십시오. "**Test Redaction Rules**"에 테스트용 데이터를 입력하고, "**Test Redaction**"을 클릭. 정규식 표현식과 패턴이 매핑되지 않는 경우에는, 입력한 텍스트는 변화되지 않고 반환됩니다. |

4.    변경사항을 적용하기 위해서, "**Save Changes"**을 클릭.

5.    클러스터 재시작

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=79>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [cloudera](http://semode.tistory.com/category/NoSQL/cloudera)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [cdh data redaction](http://semode.tistory.com/79)  (0) | 2016.11.28 |
| [cdh install](http://semode.tistory.com/73)  (0) | 2016.10.26 |
| [CDH 인증, 권한, 암호화, navi](http://semode.tistory.com/67)  (0) | 2016.10.18 |

1\.  sqoop 수행

임시테이블 만들어 데이터 import

sqoop import --connect jdbc:mysql://localhost/test --table CUSTOMER 

\--username test1 --password test -m 1 --create-hive-table 

\--hive-table CUSTOMER --as-avrodatafile  --target-dir /tmp/test/customer

sqoop import --connect jdbc:mysql://localhost/test --table CUSTOMER 

\--username test1 --password test -m 1 --as-avrodatafile  --target-dir /tmp/test/customer

2\. avro 파일 export후 스키마 정보 추출

hdfs dfs -get /tmp/test/customer/part-m-00000.avro

java -jar avro-tools-1.8.1.jar getchema part-m-00000.avro > customer.avrc

3\. 스키마 정보 upload

hdfs dfs -put customer.avrc /tmp/test

4\. 자동으로 데이터 import  (oozie 사용)

sqoop import --connect jdbc:mysql://localhost/test --table CUSTOMER 

\--username test1 --password test -m 1 --create-hive-table 

\--hive-table CUSTOMER --as-avrodatafile  --target-dir /tmp/test/customer

sqoop import --connect jdbc:mysql://localhost/test --query 'select \* from customer where $CONDITIONS' --username test1 --password test -m 1  --compression-code snappy

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=77>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Hive](http://semode.tistory.com/category/NoSQL/Hive)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [hive table merge](http://semode.tistory.com/88)  (0) | 2017.02.18 |
| [hive skip line 설정](http://semode.tistory.com/87)  (0) | 2017.02.16 |
| [hive avro table 자동적재 using sqoop](http://semode.tistory.com/77)  (0) | 2016.11.11 |
| [Hive authentification](http://semode.tistory.com/66)  (0) | 2016.10.16 |
| [Hive authorization](http://semode.tistory.com/65)  (0) | 2016.10.16 |
| [Hive DML](http://semode.tistory.com/64)  (0) | 2016.10.15 |

1\. spark sql : sql statements or data frame api 사용

2\. spark streaming : live data stream  

3\. spark mlib : machine learning applications

4\. spark graphx : graph processing and graph algorithms

5\. spark yarn 동작

1) yarn-cluster

![[260BA13458439BCE2FCF17.png|530]]

2) yarn-client

![[2578423458439C7F331670.png|530]]

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=75>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Spark](http://semode.tistory.com/category/NoSQL/Spark)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [spark sql](http://semode.tistory.com/80)  (0) | 2016.12.02 |
| [spark library 유형](http://semode.tistory.com/75)  (0) | 2016.11.06 |
| [spark 파일(데이터) 포맷](http://semode.tistory.com/53)  (0) | 2016.07.05 |
| [spark 대화형 쉘](http://semode.tistory.com/50)  (0) | 2016.07.01 |
| [spark configuration for elasticsearch-hadoop](http://semode.tistory.com/48)  (1) | 2016.06.22 |

NAME
PASSWORD
HOMEPAGE

SECRET

1\. mysql 5.7 다운로드

  http://dev.mysql.com

2\. package 설치

  yum install libaio

3\. 디렉토리 구조

  bin, scripts : mysqld server, client and utility programs

  data         : log files, databases

  docs         : mysql manual info format

  man          : unix manual pages

  include      : include(header) files

  lib            : Libraries

  share        : miscellaneous support files

4\. 설치

   > groupadd mysql 

   > useradd -r -g mysql -s /bin/false mysql

   > tar zxvf /path/to/mysql-VESION-os.tar.gz

   > ln -s full-path-to-mysql  mysql

   > cd mysql

   > mkdir mysql-files

   > chmod 750 mysql-files

   > chown -R mysql .

   > chgrp -R mysql .

   > bin/mysql_install_db --user=mysql      # mysql 5.7.6 이하버전

   > bin/mysqld --initialize --user=mysql    # mysql 5.7.6 이상

   > bin/mysql_ssl_rsa_setup

   > chown -R root .

   > chown -R mysql data mysql-files

   > bin/mysqld_safe  --user=mysql &

   > cp support-files/mysql.server   /etc/init.d/mysql.server

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=74>

#### '[RDB](http://semode.tistory.com/category/RDB) > [MySQL](http://semode.tistory.com/category/RDB/MySQL)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [mysql5.7 install](http://semode.tistory.com/74)  (0) | 2016.10.29 |
| [Performance 설정](http://semode.tistory.com/59)  (0) | 2016.08.10 |
| [mysql status중 handler](http://semode.tistory.com/58)  (0) | 2016.08.10 |
| [mysql 기본 데이터 타입](http://semode.tistory.com/20)  (0) | 2016.05.28 |
| [maridb mysql install 및 documentation](http://semode.tistory.com/19)  (0) | 2016.05.27 |

1\. 서버 환경 구성

   1) centos 7.2 설치 (xfs 파일시스템)

   2) dns 등록 (forward/reverse)

   3) 커널 옵션 조정 (ipv6 disable, swapiness, transparent 등등)

   4) jdk 설치 (1.8.31...)

2\. yum repo 구성 

   yum repolist

3\. yum cloudera manager install 

   yum install cloudera-manager-daemons cloudea-manager-server

   (/etc/default/cloudera-scm-server 설정, -Xmx2G -> 4G for oracle)

4\. external mysql install

   - install mysql using tar.. or bin

   - /sbin/chkconfig mysqld on

     /sbin/chkconfig --list mysqld mysqld

   - cp mysql-connector-java-5.1.31-bin.jar /usr/share/java/mysql-connector-java.jar

   - service database 생성 ( amon, rman, sentry, nav, navms.. )

   - my.cnf 특징

     transaction-isolation = READ-COMMITTED

     max_connections = 550

 5. external db setting

   - db 설정 : /etc/cloudera-scm-server/db.properties

   - db 임시 admin 권한 부여

     grant all on \*.\* to 'temp'@'%' identified by 'temp' with grant option;

   - db 설정 변경 

     scm_prepare_database.sh mysql -h mysqldb1 -utemp -ptemp --scm-host cmanger1 scm scm scm (db, user, pass)

     (/usr/share/cmf/schema/scm_prepare_database.sh)

   - db 임시 admin 삭제

     drop user 'temp'@'%';

 6. service start

    service cloudera-scm-server start  (manager)

    service cloudera-scm-agent start  (agent)

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=73>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [cloudera](http://semode.tistory.com/category/NoSQL/cloudera)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [cdh data redaction](http://semode.tistory.com/79)  (0) | 2016.11.28 |
| [cdh install](http://semode.tistory.com/73)  (0) | 2016.10.26 |
| [CDH 인증, 권한, 암호화, navi](http://semode.tistory.com/67)  (0) | 2016.10.18 |

1\. hadoop kerberos 적용

   1) create HDFS, MapRed, and YARN principals

   2) create HDFS, MapRed, and YARN keytabs

   3) copy the keytabs to all slaves

   4) setup proper permissions for keytabs file

   5) update hadoop configurations

   6) configure secured datanode and tasktracker

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=72>

#### '[기타](http://semode.tistory.com/category/%EA%B8%B0%ED%83%80)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [인증서 java keystore 인증서](http://semode.tistory.com/145)  (0) | 2017.03.23 |
| [인증서 openssl 인증서](http://semode.tistory.com/144)  (0) | 2017.03.23 |
| [hadoop 보안](http://semode.tistory.com/72)  (0) | 2016.10.25 |
| [kerberos 구조](http://semode.tistory.com/71)  (0) | 2016.10.23 |
| [kerberos keytab](http://semode.tistory.com/70)  (0) | 2016.10.22 |
| [Oozie](http://semode.tistory.com/68)  (0) | 2016.10.19 |

NAME
PASSWORD
HOMEPAGE

SECRET

# [세모데](http://semode.tistory.com/)

- [분류 전체보기](http://semode.tistory.com/category)
	- [RDB](http://semode.tistory.com/category/RDB)
		-  [Oracle](http://semode.tistory.com/category/RDB/Oracle)
		-  [MySQL](http://semode.tistory.com/category/RDB/MySQL)
		-  [PostreSQL](http://semode.tistory.com/category/RDB/PostreSQL)
		-  [OGG](http://semode.tistory.com/category/RDB/OGG)
		-  [Mig](http://semode.tistory.com/category/RDB/Mig)
	- [Cache](http://semode.tistory.com/category/Cache)
		-  [redis](http://semode.tistory.com/category/Cache/redis)
	- [NoSQL](http://semode.tistory.com/category/NoSQL)
		-  [Hadoop](http://semode.tistory.com/category/NoSQL/Hadoop)
		-  [oozie](http://semode.tistory.com/category/NoSQL/oozie)
		-  [Spark](http://semode.tistory.com/category/NoSQL/Spark)
		-  [Elasticsearch](http://semode.tistory.com/category/NoSQL/Elasticsearch)
		-  [cassandra](http://semode.tistory.com/category/NoSQL/cassandra)
		-  [Hive](http://semode.tistory.com/category/NoSQL/Hive)
		-  [impala](http://semode.tistory.com/category/NoSQL/impala)
		-  [cloudera](http://semode.tistory.com/category/NoSQL/cloudera)
	- [오픈소스](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4)
		-  [Logstash](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4/Logstash)
		-  [Kibana](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4/Kibana)
		-  [Zeppelin](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4/Zeppelin)
	- [Language](http://semode.tistory.com/category/Language)
		-  [python](http://semode.tistory.com/category/Language/python)
		-  [scala](http://semode.tistory.com/category/Language/scala)
	- [Devops](http://semode.tistory.com/category/Devops)
	- [GIT](http://semode.tistory.com/category/GIT)
	- [RaspBerry PI](http://semode.tistory.com/category/RaspBerry%20PI)
	- [아두이노](http://semode.tistory.com/category/%EC%95%84%EB%91%90%EC%9D%B4%EB%85%B8)
	- [기타](http://semode.tistory.com/category/%EA%B8%B0%ED%83%80)

- [홈](http://semode.tistory.com/)
- [태그](http://semode.tistory.com/tag)
- [미디어로그](http://semode.tistory.com/media)
- [위치로그](http://semode.tistory.com/location)
- [방명록](http://semode.tistory.com/guestbook)

- [잘 읽고 가여~](http://semode.tistory.com/48#comment12510509)
- [좋은글 감사](http://semode.tistory.com/44#comment12497684)
- [좋은 정보 잘보고 갑니다](http://semode.tistory.com/21#comment12489231)

60 / 12 / 14,715

## [kerberos 구조](http://semode.tistory.com/71)

2016.10.23 16:42

![[224D134F580C69DE1E1DA7.png|530]]

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=71>

#### '[기타](http://semode.tistory.com/category/%EA%B8%B0%ED%83%80)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [인증서 openssl 인증서](http://semode.tistory.com/144)  (0) | 2017.03.23 |
| [hadoop 보안](http://semode.tistory.com/72)  (0) | 2016.10.25 |
| [kerberos 구조](http://semode.tistory.com/71)  (0) | 2016.10.23 |
| [kerberos keytab](http://semode.tistory.com/70)  (0) | 2016.10.22 |
| [Oozie](http://semode.tistory.com/68)  (0) | 2016.10.19 |
| [go](http://semode.tistory.com/55)  (0) | 2016.07.06 |

NAME
PASSWORD
HOMEPAGE

SECRET

[PREV](http://semode.tistory.com/72) [1](http://semode.tistory.com/169)[80](http://semode.tistory.com/75)[81](http://semode.tistory.com/74)[82](http://semode.tistory.com/73)[83](http://semode.tistory.com/72)[85](http://semode.tistory.com/70)[86](http://semode.tistory.com/69)[87](http://semode.tistory.com/68)[88](http://semode.tistory.com/67)[145](http://semode.tistory.com/2) [NEXT](http://semode.tistory.com/70)

#### [+ Recent posts](http://semode.tistory.com/category)

- [logmnr 설정](http://semode.tistory.com/169)
- [docker](http://semode.tistory.com/167)
- [ansible playbook 반복 처리..](http://semode.tistory.com/166)
- [ansible task 주요 설정키](http://semode.tistory.com/165)

Powered by [Tistory](http://www.tistory.com/), Designed by [wallel](http://wallel.com/)
[Rss Feed](http://semode.tistory.com/rss) and [Twitter](https://www.twitter.com/), [Facebook](https://www.facebook.com/), [Youtube](https://www.youtube.com/), [Google+](https://plus.google.com/)

__

[Daum](http://www.daum.net/?nil_ref=tistory)

[Tistory](http://www.tistory.com/)

[로그인](https://www.tistory.com/auth/login)

![["http://t1.daumcdn.net/tistory_admin/blogs/plugins/lightbox/assets/css/../images/close.png") url("http://t1.daumcdn.net/tistory_admin/blogs/plugins/lightbox/assets/css/../images/loading.gif") url("http://t1.daumcdn.net/tistory_admin/blogs/plugins/lightbox/assets/css/../images/prev.png") url("http://t1.daumcdn.net/tistory_admin/blogs/plugins/lightbox/assets/css/../images/next.png"]]

1\. keytab

   kerberos 사용자 및 encrypted key를 포함하는 file (패스워드 없이 다양한 시스템 로그)

2\. keytab 파일 생성

\> ktutil (mit)

   ktutil: addent -password -p test@test.com -k 1 -e rc4-hmac

   >>>>> password <<<<<

   ktutil: addent -password -p test@test.com -k 1 -e aes256-cts

   >>>>> password <<<<<

   ktutil: wkt username.keytab

   ktutil: quit

\> ktuil -k username.keytab add -p test@test.com -e arcfour-hmac-md5 -V 1 (heimdal)

3\. keytab key list

\> klist -k username.keytab

\> ktutil -k username.keytab list  (heimdal)

4\. keytab key delete

\> ktutil

   ktutil: read_kt username.keytab

   ktutil: list

   slot#  version# .......

   ktutil: delent slot#

\> ktutil -k username.keytab remove -V version# -e type test@test.com (heimdal)

5\. keytab merge

\> ktutil

ktutil: read_kt  ktab-1

ktutil: read_kt  ktab-2

ktutil: read_kt  ktab-3

ktutil: write_kt  username.keytab

ktutil: quit

\> klist -k username.keytab

\> ktutil copy ktab-1  username.keytab  (heimdal)

\> ktutil copy ktab-2  username.keytab 

\> ktutil -k username.keytab list

6\. script 수행

\> kinit test -k -t test.keytab; script.sh

7\. user config files

.k5login  ( 사용자 리스트 추가 )

8\. user command

\> kdestroy : 사용자 ticket 삭제

\> kinit : 사용자 ticket 획득

\> klist : 사용자 ticket 보기

\> kpasswd : 사용자 password 변경

\> krb5-config 

\> ksu : su 로 변경

\> kswitch : 

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=70>

#### '[기타](http://semode.tistory.com/category/%EA%B8%B0%ED%83%80)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [인증서 openssl 인증서](http://semode.tistory.com/144)  (0) | 2017.03.23 |
| [hadoop 보안](http://semode.tistory.com/72)  (0) | 2016.10.25 |
| [kerberos 구조](http://semode.tistory.com/71)  (0) | 2016.10.23 |
| [kerberos keytab](http://semode.tistory.com/70)  (0) | 2016.10.22 |
| [Oozie](http://semode.tistory.com/68)  (0) | 2016.10.19 |
| [go](http://semode.tistory.com/55)  (0) | 2016.07.06 |

1\. impala 

   impala-shell -i host12.devtest.example.com:21000

2\. impala 명령

   cat > test1.txt

   1, a, b, 4

   2, c, d, 3

   3, e, f, 5

   4, g, h, 6

   hadoop dfs -mkdir /user/hive/staging

   hadoop dfs -put test1.txt /user/hive/staging

   impala-shell -i master01
   > create database test;
   > use test;
   > create table test1 (id int, n1 string, n2 string, wei float)
      row format delimited fields terminated by ',';
   > describe formatted test1;

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=69>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [impala](http://semode.tistory.com/category/NoSQL/impala)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [impala slow query 분석](http://semode.tistory.com/94)  (0) | 2017.02.25 |
| [impala](http://semode.tistory.com/69)  (0) | 2016.10.22 |

NAME
PASSWORD
HOMEPAGE

SECRET

1\. Oozie

   - workflow scheduler system to run apache hadoop job.

   - workflow jobs is DAG (Directed Acyclic Graphs)

   1) workflow : what to do

   2) coordinator : when to do a task

   3) bundles : what all things to do together as a group

2\. Oozie languge 

   1) basic el constants

       - KB : 1 kilobyte

       - MB : 1 megabyte

       - GB : 1 gigabyte

       - TB : 1 terabyte

       - PB : 1 petabyte

   2) basic el functions

       - String timestamp() : iso8601 format

       - String trim(String s) : trimmed value

   3) workflow el functions

       - String wf:id() : gives the workflow job id

       - String wf:name() : gives workflow application name

       - String wf:lastErrorNode() : gives the name of the last workflow action

       - String wf:errorMessage(String message) : gives the error mesage

   4) hadoop el constants

       - records 

       - map_in

       - map_out

       - reduce_in

       - reduce_out

       - groups

   5) hdfs el functions

       path format : hdfs://test:8020/tmp/t1

       - boolean fs:exists(String path) 

       - boolean fs:isDir(String path)

       - long fs:dirSize(String path)

       - long fs:fileSize(String path)

3\. oozie 사용

   1) oozie job -run -oozie http://localhost:11000/oozie -config commandline/job.properties

   2) oozie job -info <id>

![[B04860_03_06.jpg]]

prep : job이 server summit 되고 아직 되지 않고 있는 상태

running : job이 수행시점

suspended : job이 중단된 상태

succeeded : job이 완료된 상태

killed : admin이 created, running, suspended된 job이 killed된 상태

failed : job이 error 발생한 상태

4\. 예제

1) mapreduce job

jobTracker=test1:8050

nameNode=hdfs://test1:8020

oozie.use.system.libpath=True

oozie.wf.application.path=hdfs://test1:8020/tmp/mapreduce

oozie.libpath=hdfs://test1:8020/user/oozie/share/lib

input=/tmp/input/

output=/tmp/output

oozie job -run -oozie http://localhost:11000/oozie -config job.properties

![[2274F54A581CA1AE360926.png|530]]

oozie mapreduce -config job.properties -oozie http://localhost:11000/oozie

2) hive job

![[2777924D581D94C507212A.png|530]]

load data inpath '/tmp/test1' into table test

oozie hive -config job.prpperties -file insert.sql --oozie http://localhost:11000/oozie

3) sqoop job

![[245BF043581DCCFA0ABC73.png|530]]

import --connect jdbc:mysql://localhost/database --username sqoop --password sqoop --table  tablen --hive-import --hive-table tablen

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=68>

#### '[기타](http://semode.tistory.com/category/%EA%B8%B0%ED%83%80)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [인증서 openssl 인증서](http://semode.tistory.com/144)  (0) | 2017.03.23 |
| [hadoop 보안](http://semode.tistory.com/72)  (0) | 2016.10.25 |
| [kerberos 구조](http://semode.tistory.com/71)  (0) | 2016.10.23 |
| [kerberos keytab](http://semode.tistory.com/70)  (0) | 2016.10.22 |
| [Oozie](http://semode.tistory.com/68)  (0) | 2016.10.19 |
| [go](http://semode.tistory.com/55)  (0) | 2016.07.06 |

# [세모데](http://semode.tistory.com/)

- [분류 전체보기](http://semode.tistory.com/category)
	- [RDB](http://semode.tistory.com/category/RDB)
		-  [Oracle](http://semode.tistory.com/category/RDB/Oracle)
		-  [MySQL](http://semode.tistory.com/category/RDB/MySQL)
		-  [PostreSQL](http://semode.tistory.com/category/RDB/PostreSQL)
		-  [OGG](http://semode.tistory.com/category/RDB/OGG)
		-  [Mig](http://semode.tistory.com/category/RDB/Mig)
	- [Cache](http://semode.tistory.com/category/Cache)
		-  [redis](http://semode.tistory.com/category/Cache/redis)
	- [NoSQL](http://semode.tistory.com/category/NoSQL)
		-  [Hadoop](http://semode.tistory.com/category/NoSQL/Hadoop)
		-  [oozie](http://semode.tistory.com/category/NoSQL/oozie)
		-  [Spark](http://semode.tistory.com/category/NoSQL/Spark)
		-  [Elasticsearch](http://semode.tistory.com/category/NoSQL/Elasticsearch)
		-  [cassandra](http://semode.tistory.com/category/NoSQL/cassandra)
		-  [Hive](http://semode.tistory.com/category/NoSQL/Hive)
		-  [impala](http://semode.tistory.com/category/NoSQL/impala)
		-  [cloudera](http://semode.tistory.com/category/NoSQL/cloudera)
	- [오픈소스](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4)
		-  [Logstash](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4/Logstash)
		-  [Kibana](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4/Kibana)
		-  [Zeppelin](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4/Zeppelin)
	- [Language](http://semode.tistory.com/category/Language)
		-  [python](http://semode.tistory.com/category/Language/python)
		-  [scala](http://semode.tistory.com/category/Language/scala)
	- [Devops](http://semode.tistory.com/category/Devops)
	- [GIT](http://semode.tistory.com/category/GIT)
	- [RaspBerry PI](http://semode.tistory.com/category/RaspBerry%20PI)
	- [아두이노](http://semode.tistory.com/category/%EC%95%84%EB%91%90%EC%9D%B4%EB%85%B8)
	- [기타](http://semode.tistory.com/category/%EA%B8%B0%ED%83%80)

- [홈](http://semode.tistory.com/)
- [태그](http://semode.tistory.com/tag)
- [미디어로그](http://semode.tistory.com/media)
- [위치로그](http://semode.tistory.com/location)
- [방명록](http://semode.tistory.com/guestbook)

- [잘 읽고 가여~](http://semode.tistory.com/48#comment12510509)
- [좋은글 감사](http://semode.tistory.com/44#comment12497684)
- [좋은 정보 잘보고 갑니다](http://semode.tistory.com/21#comment12489231)

60 / 12 / 14,715

## [CDH 인증, 권한, 암호화, navi](http://semode.tistory.com/67)

2016.10.18 01:43

authentifiction

![[direct_ad.png]]

encryption/decryption  

![[xenc_overview.png.pagespeed.ic.lSqgiIhIWQ.png]]

![[xhdfs_enc_architecture.png.pagespeed.ic.pVHZeUxsFK.png]]

![[xenc_keys_files.png.pagespeed.ic.uhk6Er5hwz.png]]

![[add_file_to_enc_zone.png]]

sentry & authoriztion

![[xsentry_components.png.pagespeed.ic.oERTmw8Tfd.png]]

![[sentry_hadoop_ecosystem.png]]

Hive

![[sentry_hive.png]]

impala

![[sentry_impala.png]]

navigator

![[xmetadata_arch.png.pagespeed.ic.0dUpw-lQub.png]]

![[xnav_lineage.png.pagespeed.ic.gphjhZ8NIl.png]]

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=67>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [cloudera](http://semode.tistory.com/category/NoSQL/cloudera)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [cdh data redaction](http://semode.tistory.com/79)  (0) | 2016.11.28 |
| [cdh install](http://semode.tistory.com/73)  (0) | 2016.10.26 |
| [CDH 인증, 권한, 암호화, navi](http://semode.tistory.com/67)  (0) | 2016.10.18 |

NAME
PASSWORD
HOMEPAGE

SECRET

[PREV](http://semode.tistory.com/68) [1](http://semode.tistory.com/169)[84](http://semode.tistory.com/71)[85](http://semode.tistory.com/70)[86](http://semode.tistory.com/69)[87](http://semode.tistory.com/68)[89](http://semode.tistory.com/66)[90](http://semode.tistory.com/65)[91](http://semode.tistory.com/64)[92](http://semode.tistory.com/63)[145](http://semode.tistory.com/2) [NEXT](http://semode.tistory.com/66)

#### [+ Recent posts](http://semode.tistory.com/category)

- [logmnr 설정](http://semode.tistory.com/169)
- [docker](http://semode.tistory.com/167)
- [ansible playbook 반복 처리..](http://semode.tistory.com/166)
- [ansible task 주요 설정키](http://semode.tistory.com/165)

Powered by [Tistory](http://www.tistory.com/), Designed by [wallel](http://wallel.com/)
[Rss Feed](http://semode.tistory.com/rss) and [Twitter](https://www.twitter.com/), [Facebook](https://www.facebook.com/), [Youtube](https://www.youtube.com/), [Google+](https://plus.google.com/)

__

[Daum](http://www.daum.net/?nil_ref=tistory)

[Tistory](http://www.tistory.com/)

[로그인](https://www.tistory.com/auth/login)

![["http://t1.daumcdn.net/tistory_admin/blogs/plugins/lightbox/assets/css/../images/close.png") url("http://t1.daumcdn.net/tistory_admin/blogs/plugins/lightbox/assets/css/../images/loading.gif") url("http://t1.daumcdn.net/tistory_admin/blogs/plugins/lightbox/assets/css/../images/prev.png") url("http://t1.daumcdn.net/tistory_admin/blogs/plugins/lightbox/assets/css/../images/next.png"]]

1\. 방식

Anonymous with SASL

Anonymous without SASL

Kerberos (GSSAPI)

LDAP

PAM

Custom

2\. kerberos 설정  (hive-site.xml)

<property>

  <name>hive.server2.authentication</name>

  <value>KERBEROS</value>

</property>

<property>

  <name>hive.server2.authentication.kerberos.principal</name>

  <value> <<Kerberos principle for HiveServer2>> </value>

</property>

<property>

  <name>hive.server2.authentication.kerberos.keytab</name>

  <value> <<Keytab for server principal>> </value>

</property>

\* hive2 접속 방법

jdbc:hive2://<hostname>:<port>/<database>;principal=<Kerberos_Server_Principal_of_HiveServer2>.

jdbc:hive2://hiveserver_hostname:10000/default;principal=hive/hiveserver_hostname@YOUR-REALM.COM

$HIVE_HOME/bin/beeline

beeline> !connect jdbc:hive2://hiveserver_hostname:10000/default;principal=hive/ hiveserver_hostname@YOUR-REALM.COM org.apache.hive.jdbc.HiveDriver

String url = " jdbc:hive2://hiveserver_hostname:10000/default;principal=hive/ hiveserver_hostname@YOUR-REALM.COM"

Connection con = DriverManager.getConnection(url);

3\. ldap 접근방법 (hive-site.xml)

<property>

  <name>hive.server2.authentication</name>

  <value>LDAP</value>

</property>

<property>

  <name>hive.server2.authentication.ldap.url</name>

  <value>LDAP_URL</value>

</property>

<property>

  <name>hive.server2.authentication.ldap.baseDN</name>

  <value>LDAP_BaseDN</value>

</property>

<property>

  <name>hive.server2.authentication.ldap.Domain</name>

  <value>LDAP_Domain</value>

</property>

jdbc:hive2://<HOSTNAME>:<PORT>/<DATABASE>;user=<USER_NAME>;password=<PASSWORD>

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=66>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Hive](http://semode.tistory.com/category/NoSQL/Hive)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [hive skip line 설정](http://semode.tistory.com/87)  (0) | 2017.02.16 |
| [hive avro table 자동적재 using sqoop](http://semode.tistory.com/77)  (0) | 2016.11.11 |
| [Hive authentification](http://semode.tistory.com/66)  (0) | 2016.10.16 |
| [Hive authorization](http://semode.tistory.com/65)  (0) | 2016.10.16 |
| [Hive DML](http://semode.tistory.com/64)  (0) | 2016.10.15 |
| [Hive DDL](http://semode.tistory.com/63)  (0) | 2016.10.15 |

1\.  설정 (hiveserver2-site.xml)

<configuration>

  <property>

    <name>hive.server2.enable.doAs</name>

    <value>true</value>

  </property>

  <property>

    <name>hive.users.in.admin.role</name>

    <value>root</value>

  </property>

  <property>

     <name>hive.security.metastore.authorization.manager</name>

    <value>org.apache.hadoop.hive.ql.security.authorization.MetaStoreAuthzAPIAuthorizerEmbedOnly</value>

  </property>

  <property>

    <name>hive.security.authorization.enabled</name>

    <value>true</value>

  </property>

  <property>

    <name>hive.security.authorization.manager</name><value>org.apache.hadoop.hive.ql.security.authorization.plugin.sqlstd.SQLStdHiveAuthorizerFactory</value>

  </property>

  <property>

    <name>hive.security.authenticator.manager</name><value>org.apache.hadoop.hive.ql.security.SessionStateUserAuthenticator</value>

  </property>

  <property>

    <name>hive.metastore.uris</name>

    <value></value>

  </property>

</configuration>

$HIVE_HOME/ bin/hive --service metastore &

$HIVE_HOME/ bin/hive --service hiveserver2 &

2\. command

show roles;

create role rolename;

drop role rolename;

show current roles;

set role rolename;

set role all;

drop role all;

GRANT rolename1 \[, rolename2, ...\] TO principal_spec1 \[,principal_spec2, . . .\]\[ WITH ADMIN OPTION \];

REVOKE \[ADMIN OPTION FOR\] rolename1 \[, rolename2, ...\] FROM principal_spec1 \[,principal_spec2, . . .\];

show role grant user | role name;

show principals rolename;

GRANT privilege_type \[, privilege_type, ...\] ON table_or_view_name TO principal_spec \[, principal_spec, ...\]\[WITH GRANT OPTION\];

REVOKE \[GRANT OPTION FOR\] privilege_type \[, privilege_type, ...\] ON table_or_view_name FROM principal_spec \[, principal_spec, ...\];

show grant user | role name on all | table_or_view_name

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=65>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Hive](http://semode.tistory.com/category/NoSQL/Hive)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [hive avro table 자동적재 using sqoop](http://semode.tistory.com/77)  (0) | 2016.11.11 |
| [Hive authentification](http://semode.tistory.com/66)  (0) | 2016.10.16 |
| [Hive authorization](http://semode.tistory.com/65)  (0) | 2016.10.16 |
| [Hive DML](http://semode.tistory.com/64)  (0) | 2016.10.15 |
| [Hive DDL](http://semode.tistory.com/63)  (0) | 2016.10.15 |
| [Hive Tuning](http://semode.tistory.com/49)  (0) | 2016.06.27 |

1\. load file

  1) syntax

     load data \[local\] inpath 'filepath' \[overwrite\] into table

     tablename \[partition (partcol1=val1, partcol2=val2 ...)\]

  2) example

     load data local inpath '/tmp/sales.txt' into table sales;

     load data inpath '/sales.txt' into table sales;

     load data inpath '/sales.txt' overwrite into table sales;

2\. insert data 

  1) syntax

     insert overwrite table tablename \[partition (partcol1=val1, partcol2=val2 ...)

     \[if not exists\] select select select_statement from table;

     FROM from_statement

     INSERT OVERWRITE TABLE tablename1 \[PARTITION (partcol1=val1, partcol2=val2 ...) \[IF NOT EXISTS\]\] select select_statement1

     \[INSERT OVERWRITE TABLE tablename2 \[PARTITION ... \[IF NOT EXISTS\]\] select      select_statement2\] \[INSERT INTO TABLE tablename2 \[PARTITION ...\] select select_statement2\] ...;

  2) example

     insert into sales select \* from sales_rgn;

     insert into sales select \* from sales_rgn where state = 'Test';

     insert overwrite table sales select \* from sales_rgn;

     insert overwrite table sales select \* from sales_rgn where id = 1;

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=64>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Hive](http://semode.tistory.com/category/NoSQL/Hive)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Hive authentification](http://semode.tistory.com/66)  (0) | 2016.10.16 |
| [Hive authorization](http://semode.tistory.com/65)  (0) | 2016.10.16 |
| [Hive DML](http://semode.tistory.com/64)  (0) | 2016.10.15 |
| [Hive DDL](http://semode.tistory.com/63)  (0) | 2016.10.15 |
| [Hive Tuning](http://semode.tistory.com/49)  (0) | 2016.06.27 |
| [Hue 구성](http://semode.tistory.com/39)  (0) | 2016.06.14 |

1\. create database schema

1) syntax

CREATE (DATABASE|SCHEMA) \[IF NOT EXISTS\] database_name

  \[COMMENT database_comment\]

  \[LOCATION hdfs_path\]

  \[WITH DBPROPERTIES (property_name=property_value, ...)\];

  \* DBPROPERTIES : 데이터베이스 속성을 정의

2) example

  create database hivetest;

  create database if not exists hivetest;

  create database if not exists hivetest comment 'test' location '/tmp/test';

  create database if not exists hivetest comment 'test' location '/tmp/test'

  with dbproperties ('Created by' = 'User', 'Created on' = '1-Jan-2015');

2\. drop database schema

1) synax

  DROP (DATABASE|SCHEMA) \[IF EXISTS\] database_name \[RESTRICT|CASCADE\];

2) example

  drop database hivetest;

  drop database if exists hivetest;

  drop database if exists hivetest  restrict;

  drop database if exists hivetest  cascade;

3\. alter database schema
 1) syntax
   ALTER (DATABASE|SCHEMA) database_name SET DBPROPERTIES (property_name=property_value, ...);

 2) example
   alter database hivetest set dbproperties ('Created by' = 'User1', 'Created on'='');

4\. use database schema
  1) syntax
    use (database|schema) database_name;

 2) example
    use database hivetest;

5\. show database schema
 1) syntax
    show (database|shema) \[like identifier-with-wildcards\]

 2) example
    show databases;
    show database like 'hive\*';

6\. describe database schema
  1) syntax
    describe database \[extended\] db_name;
    describe schema \[extended\] db_name;

  2) example
    describe database hivetest;
    describe schema hivetest;
    describe database extended hivetest;

7\. create table
  1) syntax

CREATE \[TEMPORARY\] \[EXTERNAL\] TABLE \[IF NOT EXISTS\]
    \[db_name.\] table_name
    \[(col_name data_type \[COMMENT col_comment\], ...)\]
    \[COMMENT table_comment\]
    \[PARTITIONED BY (col_name data_type \[COMMENT col_comment\], ...)\]
    \[CLUSTERED BY (col_name, col_name, ...) \[SORTED BY (col_name \[ASC|DESC\], ...)\] INTO num_buckets BUCKETS\]
    \[SKEWED BY (col_name, col_name, ...)
    ON ((col_value, col_value, ...), (col_value, col_value, ...), ...)
    \[STORED AS DIRECTORIES\]
    \[
    \[ROW FORMAT row_format\]
    \[STORED AS file_format\]
    | STORED BY 'storage.handler.class.name' \[WITH SERDEPROPERTIES (...)\]
    \]
    \[LOCATION hdfs_path\]
    \[TBLPROPERTIES (property_name=property_value, ...)\]
    \[AS select_statement\];

    \* like : 데이터를 제외한 테이블 뼈대만 생성 

8\. drop table
  1) syntax
     drop table \[if exists\] table_name \[purge\];

  2) example
     drop table if exists hivetest;
     drop table if exists hivetest purge;

9\. truncate table
  1) syntax
     truncate table table_name \[ partition partition_spec\]

  2) example
     truncate table hivetest;

10\. rename table
  1) syntax
     alter table table_name rename to new_table;

  2) example
     alter table hivetest rename to hivetest2;

11\. alter table properties
  1) syntax
     alter table table_name set talproperties table_properties;

  2) example
     alter table hivetest set tblproperties ( 'comment' = 'test');

12\. create view
  1) syntax

CREATE VIEW \[IF NOT EXISTS\] view_name \[(column_name \[COMMENT column_comment\], ...)\]
    \[COMMENT view_comment\]
    \[TBLPROPERTIES (property_name = property_value, ...)\]
    AS SELECT ...;

 2) example
    create view hiveview as select \* from hivetest;
    create view if not exists hiveview1 as select id, firstname from
    hivetest where firstname = 'John';

13\. drop table
  1) syntax
     drop view \[if exists\] view_name;

  2) example
     drop view hiveview;

14\. alter the view properties
  1) syntax
     alter view view_name set tblproperties table_properties;

  2) example
     alter view hiveview set tblproperties ('comment' = 'test');

15\. alter the view as select
  1) syntax
     alter view view_name as select_statement;

  2) example
     alter view hiveview as select id, firstname from sales;

16\. show tables
  1) syntax
     show tables \[in database_name\] \['identifier_with_wildcards'\]

  2) example
     show tables;
     show tables in hiveview;
     show tables 'hive@';

17\. show partitions
   1) syntax
      show partitions \[db_name.\]table_name \[partition(partition_spec)\];

   2) example
      show partitions sales;
      show partitions sales partition(dop='2015-01-01');
      show partitions hivetest.sales partition(dop='2015-01-01');

18\. show table properties
   1) syntax
      show talproperties tblname;

   2) example
      show talproperties sales;
      show partitions sales ('numFiles');

19\. show create table
   1) syntax
      show create table (\[db_name.\]table_name | view_name);

   2) example
      show create table sales;
      show create table hivetest.sales;

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=63>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Hive](http://semode.tistory.com/category/NoSQL/Hive)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Hive authorization](http://semode.tistory.com/65)  (0) | 2016.10.16 |
| [Hive DML](http://semode.tistory.com/64)  (0) | 2016.10.15 |
| [Hive DDL](http://semode.tistory.com/63)  (0) | 2016.10.15 |
| [Hive Tuning](http://semode.tistory.com/49)  (0) | 2016.06.27 |
| [Hue 구성](http://semode.tistory.com/39)  (0) | 2016.06.14 |
| [Hive 실행계획](http://semode.tistory.com/37)  (0) | 2016.06.14 |

1\. ansible 설치

   1) epel 설치

      yum install epel-release

   2) ansible 설치

      yum install ansible

2\. ansible 구성요소

   1) ansible : 대상 호스트에 명령어(모듈)을 실행

   2) ansible-galaxy : Ansbile Galaxy 툴을 사용

   3) ansible-pull : 대상 호스트에서 pull 형태에 playbook 수집

   4) ansible-doc : 모듈 도규먼트 표시

   5) ansible-playbook : 대상 호스트에 Playbook 실행

   6) ansible-vault : 파일 암호화, 암호화 파일 편집/ 복호화

   \* ansible 환경변수

\- 환경변수 ANSIBLE_CONFIG 지정 경로

\- 현재 디렉토리 .ansible.cfg

\- 홈 디렉토리 .ansible.cfg

\- /etc/ansible/ansible.cfg

3\. ansible 동작 예제

   1) 디렉토리 구조

         ![[B03800_02_06.jpg]]

    2) 내부 호출

![[B03800_02_04.jpg]]

![[B03800_03_02.jpg]]

3) 실제 nginx 설치 및 시작 playbook 예제

![[anur_0101.png]]

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=62>

#### '[Devops](http://semode.tistory.com/category/Devops)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [docker](http://semode.tistory.com/167)  (0) | 2017.07.11 |
| [ansible playbook 반복 처리 및 필터](http://semode.tistory.com/166)  (0) | 2017.06.30 |
| [ansible task 주요 설정키](http://semode.tistory.com/165)  (0) | 2017.06.30 |
| [Ansible play 주요 설정키](http://semode.tistory.com/164)  (0) | 2017.06.30 |
| [yaml 구문](http://semode.tistory.com/163)  (0) | 2017.06.30 |
| [자동화툴 ansible](http://semode.tistory.com/62)  (0) | 2016.09.12 |

NAME
PASSWORD
HOMEPAGE

SECRET

1\. Markdown 

   Markdown은 web writers를 위한 text to HTML or XHTML 변환 도구를 제공함

   1) plain text formatting syntax

   2) software tool written in Perl

   Markdown 테스트 사이트 : http://daringfireball.net/project/markdown/dingus

   Markdown API 문서 : http://daringfireball.net/project/markdown/syntax

2\. Markdown 사용예

1) Markdown 사용예제 1

\= / -   :  header text style ( = : <h1>,    - : <h2> )

\#        : heder text style ( # : <h1>,  ## : <h2>,  ### : <h3>, #### : <h4>, 

           ##### : <h5>, ###### : <h6> )

\>       : blockqutes

A. Markdown text 문서

    A First Level Header
    ====================
    
    A Second Level Header
    ---------------------
    
    Now is the time for all good men to come to
    the aid of their country. This is just a
    regular paragraph.
    
    The quick brown fox jumped over the lazy
    dog's back.
    
    ### Header 3
    
    > This is a blockquote.
    > 
    > This is the second paragraph in the blockquote.
    >
    > ## This is an H2 in a blockquote

B. Markdown html 변환 문서

    <h1>A First Level Header</h1>
    
    <h2>A Second Level Header</h2>
    
    <p>Now is the time for all good men to come to
    the aid of their country. This is just a
    regular paragraph.</p>
    
    <p>The quick brown fox jumped over the lazy
    dog's back.</p>
    
    <h3>Header 3</h3>
    
    <blockquote>
        <p>This is a blockquote.</p>
    
        <p>This is the second paragraph in the blockquote.</p>
    
        <h2>This is an H2 in a blockquote</h2>
    </blockquote>

2) Markdown 사용예제2  (강조)

\*\* / \_\_  :  text emphasis  (텍스트 강조시)

A. Markdown text 문서

    Some of these words *are emphasized*.
    Some of these words _are emphasized also_.
    
    Use two asterisks for **strong emphasis**.
    Or, if you prefer, __use two underscores instead__.

B. Markdown html 변환 문서

    <p>Some of these words <em>are emphasized</em>.
    Some of these words <em>are emphasized also</em>.</p>
    
    <p>Use two asterisks for <strong>strong emphasis</strong>.
    Or, if you prefer, <strong>use two underscores instead</strong>.</p>

3) Markdown 사용예제3  (List)

List는 \* / + / - 3가지 기호를 사용하여 표시

Ordered list는 숫자와 .으로 표시

A. Markdown text 문서

	-   Candy.
	-   Gum.
	-   Booze.

	-   Candy.
	-   Gum.
	-   Booze.

	-   Candy.
	-   Gum.
	-   Booze.

	1.  Red
	2.  Green
	3.  Blue

B. Markdown html 변환 문서

    <ul>
    <li>Candy.</li>
    <li>Gum.</li>
    <li>Booze.</li>
    </ul>

    <ol>
    <li>Red</li>
    <li>Green</li>
    <li>Blue</li>
    </ol>

4) Markdown 사용예제4 (Links)

inline : link하고자 하는 텍스트 뒤에 바로 url 연결 

          \[text link\](http://www.google.com)

reference : document 다른곳에 이름을 정의하고 텍스트에서 사용

A. inline 방식

    This is an [example link](http://example.com/).

    <p>This is an <a href="http://example.com/">
    example link</a>.</p>

    This is an [example link](http://example.com/ "With a Title").  ==> title 추가시

B. reference 방식

    I get 10 times more traffic from [Google][1] than from
    [Yahoo][2] or [MSN][3].
    
    [1]: http://google.com/        "Google"
    [2]: http://search.yahoo.com/  "Yahoo Search"
    [3]: http://search.msn.com/    "MSN Search"

    <p>I get 10 times more traffic from <a href="http://google.com/"
    title="Google">Google</a> than from <a href="http://search.yahoo.com/"
    title="Yahoo Search">Yahoo</a> or <a href="http://search.msn.com/"
    title="MSN Search">MSN</a>.</p>

    I start my morning with a cup of coffee and
    [The New York Times][NY Times].
    
    [ny times]: http://www.nytimes.com/

    <p>I start my morning with a cup of coffee and
    <a href="http://www.nytimes.com/">The New York Times</a>.</p>

5) Markdown 사용예제5 (images)

A. inline 방식

    ![alt text](/path/to/img.jpg "Title")

    <img src="/path/to/img.jpg" alt="alt text" title="Title" />

B. reference 방식

    ![alt text][id]
    
    [id]: /path/to/img.jpg "Title"

    <img src="/path/to/img.jpg" alt="alt text" title="Title" />

6) Markdown 사용예제6 (code)

&와 <를 사용해서 표시하면 해당 코드가 그대로 html에 표시

    I strongly recommend against using any `<blink>` tags.
    
    I wish SmartyPants used named entities like `&mdash;`
    instead of decimal-encoded entites like `&#8212;`.

    <p>I strongly recommend against using any
    <code>&lt;blink&gt;</code> tags.</p>
    
    <p>I wish SmartyPants used named entities like
    <code>&amp;mdash;</code> instead of decimal-encoded
    entites like <code>&amp;#8212;</code>.</p>

reference :   http://daringfireball.net/projects/markdown

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=60>

#### '[오픈소스](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4) > [Kibana](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4/Kibana)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Visual tool중 markdown 설정](http://semode.tistory.com/60)  (0) | 2016.08.10 |

\[MySQL 5.6 기준\]

1\. thread에 수행된 sql 로깅

   select \* from performance_schema.setup_consumers where name like 

'events_statements\_%';

   결과를 보면

   event_statements_current  : YES

   event_statements_history : NO

   event_statements_history_long : NO

   thread에서 실행시킨 sql에 대해 로깅을 남기기 위해서 update문을 통해 NO를 YES변경

   update performance_schema.setup_consumers

   set enabled = 'YES' where name like 'event_statements\_%';

   event_statements_history 테이블은 thread당 10개(default) history를 남김.

   event_statements_history_long 테이블은 전체 10,000개(default) history를 남김

   my.cnf 설정값을 통해 변경 가능 (static 변수)

   performace_schema_event_statements_history_size

   performace_schema_event_statements_history_long_size

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=59>

#### '[RDB](http://semode.tistory.com/category/RDB) > [MySQL](http://semode.tistory.com/category/RDB/MySQL)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [mysql5.7 install](http://semode.tistory.com/74)  (0) | 2016.10.29 |
| [Performance 설정](http://semode.tistory.com/59)  (0) | 2016.08.10 |
| [mysql status중 handler](http://semode.tistory.com/58)  (0) | 2016.08.10 |
| [mysql 기본 데이터 타입](http://semode.tistory.com/20)  (0) | 2016.05.28 |
| [maridb mysql install 및 documentation](http://semode.tistory.com/19)  (0) | 2016.05.27 |

Mysql 누적 정보중 handler의미는 다음과 같습니다.

1\. Handler_Read_First

   index full scan으로 데이터를 읽어 들인 count

+-------------+          +---+---+
| Table       |          | Index |
|             |          |   |   |
|             |          |   |   |
|             |          |   |   |
|             |          |   |   |
|             |          |   v   |
|             |          |       |
|             |          |       |
+-------------+          +-------+

\=> 실행계획 extra 표시 using index 

2\. Handler_Read_Key

index key를 통해 데이터를 읽어 들인 count  (index range scan)

+-------------+          +-------+
| Table       |          | Index |
|             | <------  |       | <--+
|             |          |       |
|             |          |       |
|             |          |       |
|             |          |       |
|             |          |       |
|             |          |       |
+-------------+          +-------+

\=> 실행계획 extra 표시 using where; using index

3\. Handler_Read_Next

Handler_Read_Key와 동일 여러 데이터를 index key를 통해 데이터를 읽어 들인 count 

(index range scan)

+-------------+          +-------+
| Table       |          | Index |
|             |          |       |
|             | <------  |   +   |
|             | <------  |   |   |
|             | <------  |   v   |
|             |          |       |
|             |          |       |
|             |          |       |
+-------------+          +-------+

\=> 실행계획 extra 표시 using where; using index

4\. Handler_Read_Prev

index key 순서로 반대로 데이터를 읽어 들인 count

+-------------+          +-------+
| Table       |          | Index |
|             |          |       |
|             | <------  |   ^   |
|             | <------  |   |   |
|             | <------  |   +   |
|             |          |       |
|             |          |       |
|             |          |       |
+-------------+          +-------+

\=> 실행계획은 3번과 동일하게 표시되며, select문에 order by colum desc가 포함시..

5\. Handler_Read_Rnd, Handler_Read_Rnd_Next

fixed position(random read)를 기반으로 데이터를 읽어 들인 count

보통 order by로 전체 테이블을 정렬할때 발생함

+------+------+          +-------+
| Table|      |          | Index |
|      |      |          |       |
|      |      |          |       |
|      |      |          |       |
|      |      |          |       |
|      v      |          |       |
|             |          |       |
|             |          |       |
+-------------+          +-------+

\=> 실행계획은 type은 ALL로 표시되며 sort시 extra 항목에 using filesort로 표시됨

+----+-------------+-------+------+---------------+------+---------+------+------+----+
| id | select_type | table | type | possible_keys | key  | key_len  | ref    | rows | Extra |
+----+-------------+-------+------+---------------+------+---------+------+------+----+
|  1 | SIMPLE      | test  | ALL  | NULL           | NULL | NULL   | NULL |   10  |         |
+----+-------------+-------+------+---------------+------+---------+------+------+----+

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=58>

#### '[RDB](http://semode.tistory.com/category/RDB) > [MySQL](http://semode.tistory.com/category/RDB/MySQL)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [mysql5.7 install](http://semode.tistory.com/74)  (0) | 2016.10.29 |
| [Performance 설정](http://semode.tistory.com/59)  (0) | 2016.08.10 |
| [mysql status중 handler](http://semode.tistory.com/58)  (0) | 2016.08.10 |
| [mysql 기본 데이터 타입](http://semode.tistory.com/20)  (0) | 2016.05.28 |
| [maridb mysql install 및 documentation](http://semode.tistory.com/19)  (0) | 2016.05.27 |

1\. logstash 구성도

![[2677AD38577F074B013570.png|530]]

2\. logtash configure

\# The # character at the beginning of a line indicates a comment. Use
\# comments to describe your configuration.
input {
}
\# The filter part of this file is commented out to indicate that it is
\# optional.
\# filter {
#
\# }
output {
}

input {

stdin {   }

}

output {

stdout { 

codec => rubydebug   -- pretty display

}

}

input {

stdin {   }

}

output {

elasticsearch { host = localhost } }   -- elasticsearch 

}

JVM등 리소스 사용량을 줄이기 위해 logstash forwarder 사용

Logstash forwarder -config Logstash forwarder.conf

input {

    lumberjack {

         port => 2000

         ssl_certificate => "path/to/ssl.crt"

         ssl_key => "path/to/ssl.key"

         type => "log type"

    }

} 

input {

file {

path => files...  (csv)

start_position => default end.. (options...) 

tags => (options..)

type => (options..)

}

}

filter {

csv {

columns => colname1, colname2...

separator =>  default ","

}

}

filter {

date {

match => \[...\]    match => \[ "field", "MMM dd YYY HH:mm:ss", "MMddYYYY",...\]

target => default : "@timestamp"

timezone =>...

}

date {   -- date 타입 map

match => \["field", "yyyy-MM-dd"\]

target => "@timestamp"

}

mutate {

convert => hash of field and data type

(  convert => \["t1", "float"\]

   convert => \["t2", "float"\]

   convert => \["t3", "integer"\]

)

join =>

lowercase => 

merge => 

rename =>

replace =>

split =>

strip =>

uppercase =>

}

}

output {

elasticsearch {

action => default ("index") or "delete"

cluster =>

host =>

document_id => default ("nil")

index => default ("logstash-%{+YYYY.MM.dd}")

index_type =>

port =>

protocol => "node", "transport", "http"

}

}  

3\. logstash plugins

   1) input plugin

      - file : stemas log events from file

      - redis : from redis instance

      - stdin : from standard input

      - syslog : from standard input

      - ganglia : ganglia packets over the network via udp.

      - lumberjack : lumberjack protocol

      - eventlog : from windows event log

      - s3 : from s3 bucket

      - elasticsearch :  

      input {

file {

path => "/path/logfiles/\*"

add_field => { "input_time" => "%{@timestamp}" }

codec => "json" (default : "plan")

delimiter => "@" (default : "\\n")

exclude => "\*.gz"

sincedb_path => "/tmp/.sincedb\*"  -- file read 위치 정보

sincedb_write_interval => "30" (default 15 secound)

start_position => "end" ("beginning" or "end")

tags => \["test"\]  --> filter에서 조건을 체크 할수 있음.

}

file {

path => \["/tmp/t1/\*"\]

type => "syslog"                --> type에 의한 filter 조건 처리

}

file {

path => \["/tmp/t2/\*"\]

type => "apache"

}

stdin {

add_field =>

codec =>

tags => (default : line)

type =>

}

}

filter {

if "test" in tags\[\] {   -- tag에 의한 조건처리

}

      if \[type\] == "syslog" {

          grok {

     }

}

if \[type\] == "apache" {

grok {

}

}

}     

   2) filter plugin

      - date : parse  data from incoming events.

      - drop : drop from incoming events

      - grok : parse unstructured date from events to structured format

      - multiline : multiple lines to one logstash event

      - dns : resolve ip address

      - mutate : rename, remove, modify, replace fields 

      - geoip : add geographic info based on ip address.

   3) output plugin

      - file

      - e-mail

      - elasticsearch

      - stdout

      - redis

      - mongodb

      - kafka

   4) codec plugin

      - avro

      - json

      - line

      - multiline

      - plain

      - rubydebug

      - spool

4\. plugins 확인

    1) plugin 전체 리스트

    bin/plugin list

    2) plugin 이름으로 조회

    bin/plugin list <name...>

    3) plugin group name으로 조회

    bin/plugin list --group input/filter/output

5\. plugin 데이터 타입

    1) array :  path => \[ "v1", "v2" \]

    2) boolean : periodic_path => false

    3) codec : codec => "json"

    4) hash : match => { "k1" => "v1" "k2" => "v2" }

    5) string : value => "test"

    6) comments : #test

    7) field references : \[field_name\]...  

6\. logstash 조건

   1) 형식

   if < conditional exp > {

   }

   else if < conditional exp > {

   }

   else {

   }

   2)  comparison operators.

   Equality operators:  ==, !=, <, >, <=, >=

   Regular expressions:  =~, !~

   Inclusion:  in, not in

   Boolean : and, or, nand, xor

   Unary operators : !

   3) example

   filter {

if \[action\] == "test" {

mutate { remove => "data" }

}

   }

   output {

if \[log\] == "ERROR" and \[level\] == "CRITICAL" {

email {

}

}

   }

7\. plugin별 세부 옵션 사항

  1) input

  input {

      twitter {

add_field =>

codec =>

consumer_key =>

consumer_secret =>

full_tweet => (default : false) 

keywords => array type \["test1", "test2"\]

oauth_token => 인증 토큰

oauth_token_secret => 인증 토큰

tags =>

type =>

}

  }

  input {

lumberjack {

port =>  (require)

ssl_certificate => (require)

ssl_key =>  (require)

add_field =>

codec =>

host => (default : 0.0.0.0)

ssl_key_passphrase =>

tags =>

type =>

} 

  }

  input {

redis {

add_field =>

codec =>

data_type => "list" or "channel" or "pattern_channel"

host =>

key => "list" or "channel"

password =>

port =>

}

  }

input {

  jdbc {

    statement => "SELECT id, mycolumn1, mycolumn2 FROM my_table WHERE id > :sql_last_value"

    use_column_value => true

    tracking_column => id

    # ... other configuration bits

  }

}

  output {

csv {

path => "/tmp/t1.csv"

fields => \["col1","col2","col3"\]

codec => default("plain")

csv_options => \["col_sep" => "|" "row_sep" => "\\r\\n"\]

gzip => default : 

file => "/tmp/csv.out"

max_size => ??

}

  }

  output {

eamil {

to => "test@test.com"

attachment => \[ \] array of file

body =>""

cc => multi e-mail ids in a comma separated

from => default ("logstash.alert@nowhere.com")

to =>

htmlbody => html format

replyto =>

subject => default ("")

}

  }

  output {

elasticsearch {

action => "index"

bind_port =>

bind_host =>

cacert =>

cluster =>

document_id =>

document_type =>

host =>

index => default : "logstash-%{+YYYY.MM.dd}"

max_retries => default : 3

node_name =>

password =>

port =>

user =>

}

  }

  output {

ganglia {

metric =>

unit =>

value =>

}

  }

  install : bin/plugin install logstash-output-jira

  output {

jira {

issuetypeid =>

password =>

priority =>

projectid =>

summary =>

username =>

assignee =>

reporter =>

}

  }

  output {

kafka {

topic_id =>

}

  }

  output {

lumberjack {

hosts =>

port =>

ssl_certificate =>

}

  }

  output {

      rabbitmq {

exchange =>

exchange_type =>

host =>

      }

  }

  output {

stdout { }

  }

  install : bin/plugin install logstash-output-mongodb

  output {

mongodb {

collection =>

database =>

uri =>

}

  }

  filter {

mutate {

add_field => { }

add_tag => \[\]

covert => 

join =>

lowercase =>

merge =>

remove_field =>

remove_tag =>

replace =>

split =>

strip =>

update =>

uppercase =>

}

  }

  input {

file {

path => "/test/test.lst"

codec => multiline {

pattern => "^%{TIMESTAMP_ISO8601} "

negate => true

what => previous

}

}

  }

7\.  안정적인 logstash 사용구조

![[252FDE505785AB840426E8.png|530]]

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=56>

#### '[오픈소스](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4) > [Logstash](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4/Logstash)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [logstash 구성](http://semode.tistory.com/56)  (0) | 2016.07.06 |

1\. go 예약어

break        default      func         interface    selectcase         defer        go           map          structchan         else         goto         package      switchconst        fallthrough  if           range        typecontinue     for          import       return       var

2\. go 데이터 타입과 func

|     |     |
| --- | --- | 
| Constants: | true false iota nil |
| Types: | int int8 int16 int32 int64 |
|     | uint uint8 uint16 uint32 uint64 uintptr |
|     | float32 float64 complex128 complex64 |
|     | bool byte rune string error |
| Functions: | make len cap new append copy close delete |
|     | complex real imag |
|     | panic recover |

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=55>

#### '[기타](http://semode.tistory.com/category/%EA%B8%B0%ED%83%80)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [인증서 openssl 인증서](http://semode.tistory.com/144)  (0) | 2017.03.23 |
| [hadoop 보안](http://semode.tistory.com/72)  (0) | 2016.10.25 |
| [kerberos 구조](http://semode.tistory.com/71)  (0) | 2016.10.23 |
| [kerberos keytab](http://semode.tistory.com/70)  (0) | 2016.10.22 |
| [Oozie](http://semode.tistory.com/68)  (0) | 2016.10.19 |
| [go](http://semode.tistory.com/55)  (0) | 2016.07.06 |

mavel 라이센스는 30 사용할수 있어서 아래와 같이 라이센스를 update를 수행하면 됨

https://www.elastic.co/guide/en/marvel/current/license-management.html

위 사이트를 방문하여 register for a Basic licnese url를 클릭하여 license 받아서 아래와 같이 작업

\-- full support license

curl -XPUT -u admin 'http://localhsot:9200/\_license' -d @license.json(license 파일)

\-- 

curl -XPUT -u admin 'http://localhsot:9200/\_license?acknowledge=true' -d @license.json(license 파일)

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=54>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Elasticsearch](http://semode.tistory.com/category/NoSQL/Elasticsearch)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [설치 elk 5.2.2 시스템 설정](http://semode.tistory.com/125)  (0) | 2017.03.20 |
| [설치 elk 5.2.2 자바버전](http://semode.tistory.com/124)  (0) | 2017.03.20 |
| [kibana mavel 라이센스 update](http://semode.tistory.com/54)  (0) | 2016.07.05 |
| [elasticsearch hw 및 config 설정](http://semode.tistory.com/46)  (0) | 2016.06.21 |
| [elasticsearch snapshot and restore](http://semode.tistory.com/44)  (1) | 2016.06.15 |
| [elasticsearch monitoring](http://semode.tistory.com/43)  (0) | 2016.06.15 |

NAME
PASSWORD
HOMEPAGE

SECRET

1\. 스파크가 지원하는 파일 포맷

   1) file format : text, json, seqfile, protocol buffer, etc

   2) file system : nfs, hdfs, s3, etc

   3) key/value 저장소 : 카산드라, hase, elastic search, jdbc support db etc

2\. text file

   spark sell를 사용하여 text 파일 불러오기

   - 단일 파일

   input = sc.textFile("file:///~~~~/text.file")

   - 다중 파일

   input = sc.wholeTextFile("file:///~~/")

   rdd_result.saveAsTextFile(outfile)

3\. Json 

   텍스트 또는 Json 직렬화 라이브러리, 하둡 포맷을 통해서 이용

   import json

   data = input.map(lambda x: json.loads(x))

   (data.filter(lamda x: x\['lovepandas'\].map(lambda x:json.dumps(x)).saveAsTextfile(outfile)

4\. 시퀀스 

   val data = sc.sequencefile(infile, 'org.apache.hadoop.io.text', 'org.apache.hadoop.io.intwritetable')

   val data = sc.parallelize(list('a', 1),('b', 2))

   data.saveAsSequenceFile(outfile)

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=53>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Spark](http://semode.tistory.com/category/NoSQL/Spark)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [spark sql](http://semode.tistory.com/80)  (0) | 2016.12.02 |
| [spark library 유형](http://semode.tistory.com/75)  (0) | 2016.11.06 |
| [spark 파일(데이터) 포맷](http://semode.tistory.com/53)  (0) | 2016.07.05 |
| [spark 대화형 쉘](http://semode.tistory.com/50)  (0) | 2016.07.01 |
| [spark configuration for elasticsearch-hadoop](http://semode.tistory.com/48)  (1) | 2016.06.22 |

$HADOOP_PREFIX/bin/hadoop  jar $HADOOP_PREFIX/share/hadoop/tools/lib/hadoop-streaming-2.2.0.jar  **\\**

    \-input myInputDir **\\**    \-output myOutputDir **\\**    \-mapper mapper.py **\\**    \-reducer reducer.py **\\**    \-file mapper.py **\\**    \-file reducer.py

1) mapper 

$HADOOP_PREFIX/bin/hadoop  jar $HADOOP_PREFIX/share/hadoop/tools/lib/hadoop-streaming-2.2.0.jar  **\\**    -input myInputDir **\\**    -output myOutputDir **\\**    -mapper mapper.py **\\**    -reducer reducer.py **\\**    -file mapper.py **\\**    -file reducer.py

2) reducer

**from** **operator** **import** itemgetter**import** **sys**

currentWord = NonecurrentCount = **0**

**for** line **in** sys.stdin:
    line = line.strip()

\# Get elements of pair created by the mapper    word, count = line.split()

\# Convert count to an integer    **try**:
        count = int(count)    **except** **ValueError**:        **continue**

    **if** currentWord != word:        **if** currentWord **is** **not** None:            **print**('%s**\\t**%d' % (currentWord, currentCount))
        currentWord = word
        currentCount = **0**

currentCount += count

\# Output last word group if needed
**if** currentCount > **0**:    **print**('%s**\\t**%d' % (currentWord, currentCount))

# [세모데](http://semode.tistory.com/)

- [분류 전체보기](http://semode.tistory.com/category)
	- [RDB](http://semode.tistory.com/category/RDB)
		-  [Oracle](http://semode.tistory.com/category/RDB/Oracle)
		-  [MySQL](http://semode.tistory.com/category/RDB/MySQL)
		-  [PostreSQL](http://semode.tistory.com/category/RDB/PostreSQL)
		-  [OGG](http://semode.tistory.com/category/RDB/OGG)
		-  [Mig](http://semode.tistory.com/category/RDB/Mig)
	- [Cache](http://semode.tistory.com/category/Cache)
		-  [redis](http://semode.tistory.com/category/Cache/redis)
	- [NoSQL](http://semode.tistory.com/category/NoSQL)
		-  [Hadoop](http://semode.tistory.com/category/NoSQL/Hadoop)
		-  [oozie](http://semode.tistory.com/category/NoSQL/oozie)
		-  [Spark](http://semode.tistory.com/category/NoSQL/Spark)
		-  [Elasticsearch](http://semode.tistory.com/category/NoSQL/Elasticsearch)
		-  [cassandra](http://semode.tistory.com/category/NoSQL/cassandra)
		-  [Hive](http://semode.tistory.com/category/NoSQL/Hive)
		-  [impala](http://semode.tistory.com/category/NoSQL/impala)
		-  [cloudera](http://semode.tistory.com/category/NoSQL/cloudera)
	- [오픈소스](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4)
		-  [Logstash](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4/Logstash)
		-  [Kibana](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4/Kibana)
		-  [Zeppelin](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4/Zeppelin)
	- [Language](http://semode.tistory.com/category/Language)
		-  [python](http://semode.tistory.com/category/Language/python)
		-  [scala](http://semode.tistory.com/category/Language/scala)
	- [Devops](http://semode.tistory.com/category/Devops)
	- [GIT](http://semode.tistory.com/category/GIT)
	- [RaspBerry PI](http://semode.tistory.com/category/RaspBerry%20PI)
	- [아두이노](http://semode.tistory.com/category/%EC%95%84%EB%91%90%EC%9D%B4%EB%85%B8)
	- [기타](http://semode.tistory.com/category/%EA%B8%B0%ED%83%80)

- [홈](http://semode.tistory.com/)
- [태그](http://semode.tistory.com/tag)
- [미디어로그](http://semode.tistory.com/media)
- [위치로그](http://semode.tistory.com/location)
- [방명록](http://semode.tistory.com/guestbook)

- [잘 읽고 가여~](http://semode.tistory.com/48#comment12510509)
- [좋은글 감사](http://semode.tistory.com/44#comment12497684)
- [좋은 정보 잘보고 갑니다](http://semode.tistory.com/21#comment12489231)

60 / 12 / 14,715

## [spark 대화형 쉘](http://semode.tistory.com/50)

2016.07.01 14:11

1\. python

   bin/pyspark

2\. scala

   bin/spark-shell

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=50>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Spark](http://semode.tistory.com/category/NoSQL/Spark)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [spark sql](http://semode.tistory.com/80)  (0) | 2016.12.02 |
| [spark library 유형](http://semode.tistory.com/75)  (0) | 2016.11.06 |
| [spark 파일(데이터) 포맷](http://semode.tistory.com/53)  (0) | 2016.07.05 |
| [spark 대화형 쉘](http://semode.tistory.com/50)  (0) | 2016.07.01 |
| [spark configuration for elasticsearch-hadoop](http://semode.tistory.com/48)  (1) | 2016.06.22 |

NAME
PASSWORD
HOMEPAGE

SECRET

[PREV](http://semode.tistory.com/52) [1](http://semode.tistory.com/169)[98](http://semode.tistory.com/55)[99](http://semode.tistory.com/54)[100](http://semode.tistory.com/53)[101](http://semode.tistory.com/52)[103](http://semode.tistory.com/49)[104](http://semode.tistory.com/48)[105](http://semode.tistory.com/46)[106](http://semode.tistory.com/44)[145](http://semode.tistory.com/2) [NEXT](http://semode.tistory.com/49)

#### [+ Recent posts](http://semode.tistory.com/category)

- [logmnr 설정](http://semode.tistory.com/169)
- [docker](http://semode.tistory.com/167)
- [ansible playbook 반복 처리..](http://semode.tistory.com/166)
- [ansible task 주요 설정키](http://semode.tistory.com/165)

Powered by [Tistory](http://www.tistory.com/), Designed by [wallel](http://wallel.com/)
[Rss Feed](http://semode.tistory.com/rss) and [Twitter](https://www.twitter.com/), [Facebook](https://www.facebook.com/), [Youtube](https://www.youtube.com/), [Google+](https://plus.google.com/)

__

[Daum](http://www.daum.net/?nil_ref=tistory)

[Tistory](http://www.tistory.com/)

[로그인](https://www.tistory.com/auth/login)

![["http://t1.daumcdn.net/tistory_admin/blogs/plugins/lightbox/assets/css/../images/close.png") url("http://t1.daumcdn.net/tistory_admin/blogs/plugins/lightbox/assets/css/../images/loading.gif") url("http://t1.daumcdn.net/tistory_admin/blogs/plugins/lightbox/assets/css/../images/prev.png") url("http://t1.daumcdn.net/tistory_admin/blogs/plugins/lightbox/assets/css/../images/next.png"]]

1\. enable ppd(predicate pushdown) 

   hive.optimize.ppd = true;

   select시 filter 조건으로 인한 효율성이 더 클 경우 join보다 filter 조건을 먼저 수행하도록 함.

   select a.\*, b.\* from user a join department d on a.part_id = b.pard_id

   where b.part_name = '영업부';

   part_name은 DB에서 처리에서 처리되고 나머지 표현은 hive에서 처리됨.

2\. map number 최적화

   1) mappers 수를 조정하기 위해 아래 옵션을 사용하여 조정

      mapreduce.input.fileinputformat.split.maxsize

      mapreduce.input.fileinputformat.split.minsize    -- old version 설정

      mapred.max.split.size = 3000

      mapred.min.split.size = 3000      -- new version

      작업할 파일 대상이 10000bytes라면 해당 파일에 대한 작업 3개로 나누어서

      진행함, 만약 input split 사이즈가 지정되어 있지 않으면 hdfs block 사이즈에

      맞춰 mapper 개수가 지정됨

      hive.merge.mapfiles=true

      map job이 끝나면 작업 파일들을 merge함

      hive.input.format=org.apache.hadoop.hive.ql.io.CombineHiveInputFormat;

      같은 노드에 있는 minsize보다 작은 파일들을 merge 함

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=49>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Hive](http://semode.tistory.com/category/NoSQL/Hive)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Hive DML](http://semode.tistory.com/64)  (0) | 2016.10.15 |
| [Hive DDL](http://semode.tistory.com/63)  (0) | 2016.10.15 |
| [Hive Tuning](http://semode.tistory.com/49)  (0) | 2016.06.27 |
| [Hue 구성](http://semode.tistory.com/39)  (0) | 2016.06.14 |
| [Hive 실행계획](http://semode.tistory.com/37)  (0) | 2016.06.14 |
| [HiveServer2 avaliability](http://semode.tistory.com/36)  (0) | 2016.06.14 |

1\. spark download

   wget –O /usr/local/spark.tgz http://www.apache.org/dyn/closer.cgi/spark/spark-1.4.1/spark-1.4.1-bin-hadoop2.4.tgz 

   $ cd /user/local

   $ sudo tar –xvf spark.tgz

   $ sudo mv spark-1.4.1-bin-hadoop2.4 spark

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=48>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Spark](http://semode.tistory.com/category/NoSQL/Spark)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [spark sql](http://semode.tistory.com/80)  (0) | 2016.12.02 |
| [spark library 유형](http://semode.tistory.com/75)  (0) | 2016.11.06 |
| [spark 파일(데이터) 포맷](http://semode.tistory.com/53)  (0) | 2016.07.05 |
| [spark 대화형 쉘](http://semode.tistory.com/50)  (0) | 2016.07.01 |
| [spark configuration for elasticsearch-hadoop](http://semode.tistory.com/48)  (1) | 2016.06.22 |

1\.  Hardware

    작은 서버 보다는 중간 또는 큰 서버로 구성하는게 적은 cluster를 구성하는게 바람직함

  1) Memory  :  운영환경에서 16GB ~ 64GB로 구성

     disable os swapping : sudo swapoff -a or /etc/fstab

                                  /etc/sysctl.conf에 swapiness값을 1로 조정

  2) cpu : clock이 빠른것보다는 core수가 많은것을 권장

  3) disk : io job이 많으므로 ssd 사용하여 구성하는걸 권장

  4) network : node간 데이터 교환이 많으므로 high speed 권장

  5) 기타

     file descripter 설정 조정 (/etc/security/limit/conf)

     username    soft    nofile    65535

    username    hard    nofile    65535

  \* cluster내 node 서버구성은 같은 사양과 component로 구성하는걸 권장함

2\. cluster 설정

   설정파일 : /$ES_HOME/config/elasticsearch.yml

   1) cluster 이름 설정

      cluster.name : test

   2) cluster node 이름 설정

      node.name : test1

   3) path 설정

      data, plugins, log, backup 디렉토리를 별로 설정

      path.data: /es/data

      path.plugins :  /es/plugins

      path.logs : /es/logs

   4) 메모리 설정

      \* 서버 메모리 사이즈에 50% 할당 (es는 os-level 캐쉬도 사용)

      \* heap 사이즈로 30GB 이하 설정을 권장 

        (시스템에 메모리가 클 경우 multi es instance 구성권장)

      \* user_home/.bashrc에 설정추가

        export ES_HEAP_SIZE=30g

      \* elasticsearch start시 아래 옵션

        ./bin/elasticsearch -Xmx30g -Xms30g

  5) 네트웍 brain split 방지

      마스터 노드 대상이 3이라고 가정하면

      discovery.zen.minimum_master_nodes : 2 or 3

      (마스터 노드 대상 : node.master : true )

      discovery.zen.ping_timeout: 큰값으로 설정

  6) recovery config

     3개 노드가 cluster에 join 된후 recovery 수행

     gateway.recover_after_nodes : 3

     or
     gateway.expected_nodes : 5
     gateway.recovery_after_time : 5m

  7) index throttle or refresh 조정
     아래 옵션은 대용량 데이터 index 작업시 설정후 작업후 원복

      -- no merge
     curl -XPU 'localhost:9200/\_cluster/settings' -d '
     {

         "transient" : {

"indices.store.throttle.type" : "none"

    }

     }'     

    -- no index refresh

    index.refresh_interval: -1

    -- log flush size (write ahead log)

    index.translog.flush_threshold_size=1GB

    -- disable replicas (작업후 꼭 재조정 필요)

    curl -XPU 'localhost:9200/\[index_name\]/settings' -d '

     {

         "index" : {

"number_of_replicas" : 0

    }

     }'     

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=46>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Elasticsearch](http://semode.tistory.com/category/NoSQL/Elasticsearch)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [설치 elk 5.2.2 자바버전](http://semode.tistory.com/124)  (0) | 2017.03.20 |
| [kibana mavel 라이센스 update](http://semode.tistory.com/54)  (0) | 2016.07.05 |
| [elasticsearch hw 및 config 설정](http://semode.tistory.com/46)  (0) | 2016.06.21 |
| [elasticsearch snapshot and restore](http://semode.tistory.com/44)  (1) | 2016.06.15 |
| [elasticsearch monitoring](http://semode.tistory.com/43)  (0) | 2016.06.15 |
| [elsticsearch 성능](http://semode.tistory.com/42)  (0) | 2016.06.15 |

1\. snapshot

   indices 및 모든 cluster에 대해서 remote repository로 데이터 백업

2\. snapshot repository 등록

1) 환경설정

elasticsearch.yml파일에

path.repo: \["/home/backup"\] 등록

2) repository 등록

curl -XPUT 'http://localhost:9200/\_snapshot/backup' -d '{

    "type": "fs",

    "settings": {

        "location": "/home/backup",

        "compress": true

    }

}'

3) repository 등록 확인

curl -XGET 'http://localhost:9200/\_snapshot/backup?pretty'

curl -XGET 'http://localhost:9200/\_snapshot?pretty'

curl -XGET 'http://localhost:9200/\_snapshot/\_all?pretty'

4) repository 상태 검증

curl -XGET 'http://localhost:9200/\_snapshot/backup/\_verify?pretty'

3\. snapshot dump( 백업 진행 )

curl -XPUT 'http://localhost:9200/\_snapshot/backup/snap_1?wait_for_completion=true' -d 

'{

"indices" : "test1, test2",

"ignore_unavailable" : "true",

"include_global_state" : false

}'

wait_for_completion : 작업이 완료될때까지 기달림

ignore_unavailable : index를 이용하지 못할때 그냥 ignore하고 계속 진행 (true)

include_global_state : snapshot에 cluster global status 저장되는거 방지(false)

\* index snapshot은 incremental 방식이여서, 마지막 백업이후 변경된 부분만 추가

\-- 백업 정보 확인

curl -XPUT 'http://localhost:9200/\_snapshot/backup/snapshot_1'

curl -XPUT 'http://localhost:9200/\_snapshot/backup/snapshot\_\*,other_snapshot'

curl -XPUT 'http://localhost:9200/\_snapshot/backup/\_all'

\-- 현재 snapshot 정보

curl -XPUT 'http://localhost:9200/\_snapshot/backup/\_current'

4\. snapshot dump 삭제

curl -XDELETE 'http://localhost:9200/\_snapshot/backup/snapshot_1'

\* snapshot이 만들어질때 delete 진행하면, 기존 dump는 중단되고 clean됨

  (오래 수행되는 dump를 중단할때 사용되기도 함)

5\. restore snapshot

curl -XPOST 'http://localhost:9200/\_snapshot/backup/snapshot_1/\_restore'

curl -XPOST 'http://localhost:9200/\_snapshot/backup/snapshot_1/\_restore

{

  "indices": "index_1,index_2",              -- restore할 대상

  "ignore_unavailable": "true", 

  "include_global_state": false,

  "rename_pattern": "index\_(.+)",          --  index로 시작하는          

  "rename_replacement": "restored_index\_$1"   -- 해당 이름으로 변경

}'

\-- restore시 index 생성 옵션 변경

curl -XPOST 'http://localhost:9200/\_snapshot/backup/snapshot_1/\_restore

{

  "indices": "index_1",

  "index_settings": {

    "index.number_of_replicas": 0

  },

  "ignore_index_settings": \[

    "index.refresh_interval"

  \]

}'

\* 기존 존재하는 인덱스에 복구시에는 같은 수에 shards를 가지고 있는지와 반드시 해당 인덱스를 closed 하고 난 다음 진행해야 함.

6\. snapshot 모니터링

curl -XPOST 'http://localhost:9200/\_snapshot/\_status'    -- 전체

curl -XPOST 'http://localhost:9200/\_snapshot/backup/\_status'    -- backup repostory

curl -XPOST 'http://localhost:9200/\_snapshot/backup/snap_1/\_status'    -- snap_1 id

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=44>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Elasticsearch](http://semode.tistory.com/category/NoSQL/Elasticsearch)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [kibana mavel 라이센스 update](http://semode.tistory.com/54)  (0) | 2016.07.05 |
| [elasticsearch hw 및 config 설정](http://semode.tistory.com/46)  (0) | 2016.06.21 |
| [elasticsearch snapshot and restore](http://semode.tistory.com/44)  (1) | 2016.06.15 |
| [elasticsearch monitoring](http://semode.tistory.com/43)  (0) | 2016.06.15 |
| [elsticsearch 성능](http://semode.tistory.com/42)  (0) | 2016.06.15 |
| [elasticsearch optimize api](http://semode.tistory.com/41)  (0) | 2016.06.15 |

1\. 전체  cluster health 체크

  http://localhost:9200/\_cluster/health?pretty

     status : green,yellow,red

     active_primary_shards : primary shard 수

     active_shards : primary + replica

     initializing_shards : restart후 disk에서 읽은 shards 수

     unassigned_shards : cluster노드에 수가 적든 무슨원인으로 아직 할당 못한 shard

     number_of_pending_tasks : 아직 수행못한 변경

  http://localhost:9200/\_cluster/health?pretty&level=indics

     위에 cluster에서 문제 발생시 index 레벨에서 문제 확인

2\. 노드 통계 체크

  http://localhost:9200/\_nodes/stats?pretty&all=true

  (클러스터 이름/색인/운영체제/JVM...)

3\. 클러스터 상태 체크

  http://localhost:9200/\_cluster/state?pretty

4\. 이슈 쓰레드 확인

  http://localhost:9200/\_nodes/hot_threads?pretty

5\. 큐 태스트 확인

  http://localhost:9200/\_cluster/pending_tasks?pertty

5\. Field 통계 정보 확인

  curl -XGET "http://localhost:9200/\_field_stats?fields=rating, answer_count"

  {

   "\_shards": {

      "total": 1,

      "successful": 1,

      "failed": 0

   },

   "indices": {

      "\_all": { 

         "fields": {

            "creation_date": {

               "max_doc": 1326564,

               "doc_count": 564633,

               "density": 42,

               "sum_doc_freq": 2258532,

               "sum_total_term_freq": -1,

               "min_value": "2008-08-01T16:37:51.513Z",

               "max_value": "2013-06-02T03:23:11.593Z"

            }

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=43>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Elasticsearch](http://semode.tistory.com/category/NoSQL/Elasticsearch)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [elasticsearch hw 및 config 설정](http://semode.tistory.com/46)  (0) | 2016.06.21 |
| [elasticsearch snapshot and restore](http://semode.tistory.com/44)  (1) | 2016.06.15 |
| [elasticsearch monitoring](http://semode.tistory.com/43)  (0) | 2016.06.15 |
| [elsticsearch 성능](http://semode.tistory.com/42)  (0) | 2016.06.15 |
| [elasticsearch optimize api](http://semode.tistory.com/41)  (0) | 2016.06.15 |
| [elasticsearch warmers](http://semode.tistory.com/40)  (0) | 2016.06.15 |

1\. scroll

   elasticsearch에서 배치작업등 데이터에 대한 배치 작업시 scroll을 사용하여 처리할수 있음 (scroll은 해당 데이터를 메모리로 올려 놓기 때문에 oom 발생 가능)

   1) 생성시

curl -XGET 'localhost:9200/twitter/tweet/\_search?scroll=1m' -d '

{

    "query": {

        "match" : {

            "title" : "elasticsearch"

        }

    }

}'

      1y = 1year, 1M = 1month, 1m = 1minute, 1h = 1hour

처음 수행하면 scroll_id가 알수 있어서, 다음번 수행시 scroll_id를 가지고 검색

curl -XGET  'localhost:9200/\_search/scroll'  -d'

{

    "scroll" : "1m", 

    "scroll_id" : "c2Nhbjs2OzM0NDg1ODpzRlBLc0FXNlNyNm5JWUc1" 

}

    2) 삭제시

      curl -XDELETE localhost:9200/\_search/scroll -d '

{

    "scroll_id" : \["c2Nhbjs2OzM0NDg1ODpzRlBLc0FXNlNyNm5JWUc1"\]

}'

curl -XDELETE localhost:9200/\_search/scroll -d '      -- multi

{

    "scroll_id" : \["c2Nhbjs2OzM0NDg1ODpzRlBLc0FXNlNyNm5JWUc1", "aGVuRmV0Y2g7NTsxOnkxaDZ"\]

}'  

2\. explain api

   특정한 document 또는 쿼리에 대해서 score 계산에 대한 내용을 확인을 하는 api

   curl -XGET 'localhost:9200/test/t1/1/\_expain' 

   curl -XGET 'localhost:9200/test/t1/1/\_expain' -d '{ ~~~}'

3\. profile api

   느린 쿼리 확인 및 성능 향상을 위해서 쿼리 수행시 내부 개개의 component 수행에 대한 자세한 시간정보를 제공해 주는 api

   curl -XGET 'localhost:9200/\_search' -d '{

"profile" : true,

"query" : {

"match" : { "message" : "search test" }

}

   }'

  결과는 query, collectors, rewrite section을 포함하여 return.

4\. index alias를 사용한 index 교체

     1. testA에 대한 alias test 추가

curl -XPOST 'http://localhost:9200/\_aliases' -d '

{

    "actions" : \[

        { "add" : { "index" : "testA", "alias" : "test" } }

    \]

}'

2\. alias testA에 대한 정보확인

curl -XGET 'http://localhost:9200/\_alias/suggest?pretty=true'

3\. 새로운 index 생성 및 test alias 추가

curl -XPOST 'http://localhost:9200/\_aliases' -d '

{

    "actions" : \[

        { "add" : { "index" : "testB", "alias" : "test" } }

    \]

}'

4\. testA 삭제하고 testB 인덱스로 서비스 제공

curl -XPOST 'http://localhost:9200/\_aliases' -d '

{

    "actions" : \[

        { "remove" : { "index" : "testA", "alias" : "test" } }

    \]

}'

5\. refresh_interval 값 조정

   인덱스에 인덱싱 주기를 조정하는 값

curl -XPUT localhost:9200/test/\_settings -d '{

    "index" : {

        "refresh_interval" : "30s"

    } }'

6\. sort 성능

elasticsearch.yml 파일에 아래와 같이 설정후 restart..

index.fielddata.cache: soft 

indices.fielddata.cache.size: 80%

indices.fielddata.cache.expire: 24h

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=42>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Elasticsearch](http://semode.tistory.com/category/NoSQL/Elasticsearch)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [elasticsearch snapshot and restore](http://semode.tistory.com/44)  (1) | 2016.06.15 |
| [elasticsearch monitoring](http://semode.tistory.com/43)  (0) | 2016.06.15 |
| [elsticsearch 성능](http://semode.tistory.com/42)  (0) | 2016.06.15 |
| [elasticsearch optimize api](http://semode.tistory.com/41)  (0) | 2016.06.15 |
| [elasticsearch warmers](http://semode.tistory.com/40)  (0) | 2016.06.15 |
| [elasticsearch cluster 상태확인](http://semode.tistory.com/38)  (0) | 2016.06.14 |

1\. optimize api

   하나 이상의 index을 최적화하는 api로 수동 호출되는 되고, 빠른 검색 동작을 위해 최적화를 수행함.

  curl -XPOST 'http://localhost:9200/test/\_optimize'                  --single call

  curl -XPOST 'http://localhost:9200/test1,test2/\_optimize'         --multi call

  curl -XPOST 'http://localhost:9200/\_optimize?only_expunge_deletes=true'

2\. 매개변수

  1) max_sum_segments : 최적화할 세그먼트 개수 (기본값 : -1, 최적화값 : 1)

  2) only_expunge_deletes : 최적화 작업시 데이터 삭제하면서 생긴 세그먼트를 제거할지 정의

  3) flush : 최적화 작업후 flush 수행할지 여부 (기본값 : true)

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=41>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Elasticsearch](http://semode.tistory.com/category/NoSQL/Elasticsearch)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [elasticsearch monitoring](http://semode.tistory.com/43)  (0) | 2016.06.15 |
| [elsticsearch 성능](http://semode.tistory.com/42)  (0) | 2016.06.15 |
| [elasticsearch optimize api](http://semode.tistory.com/41)  (0) | 2016.06.15 |
| [elasticsearch warmers](http://semode.tistory.com/40)  (0) | 2016.06.15 |
| [elasticsearch cluster 상태확인](http://semode.tistory.com/38)  (0) | 2016.06.14 |
| [elasticsearch 구성](http://semode.tistory.com/31)  (0) | 2016.06.13 |

NAME
PASSWORD
HOMEPAGE

SECRET

1\. warmers

   데이터를 검색하기전 미리 데이터를 메모리에 올려 놓는 API

2\. 사용방법

PUT \_warmer/{warmer_name} PUT/DELETE /{index}/\_warmer/{warmer_name} PUT /{index}/{type}/\_warmer/{warmer_name}

     {index} :   \* | \_all | glob pattern | name1, name2 ....

     {type}  :   \* | \_all | glob pattern | name1, name2 ...

   1) index 생성시

curl -XPUT localhost:9200/test -d '{

    "warmers" : {

        "warmer_1" : {

            "types" : \[\],

            "source" : {

                "query" : {

                    ...

                },

                "aggs" : {

                    ...

                }

            }

        }

    }

}'

  2) 사용시

      - index 적용

curl -XPUT localhost:9200/test/\_warmer/warmer_1 -d '{

    "query" : {

        "match_all" : {}

    },

    "aggs" : {

        "aggs_1" : {

            "terms" : {

                "field" : "field"

            }

        }

    }

}'

     - type 적용

curl -XPUT localhost:9200/test/type1/\_warmer/warmer_1 -d '{

    "query" : {

        "match_all" : {}

    },

    "aggs" : {

        "aggs_1" : {

            "terms" : {

                "field" : "field"

            }

        }

    }

}'

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=40>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Elasticsearch](http://semode.tistory.com/category/NoSQL/Elasticsearch)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [elsticsearch 성능](http://semode.tistory.com/42)  (0) | 2016.06.15 |
| [elasticsearch optimize api](http://semode.tistory.com/41)  (0) | 2016.06.15 |
| [elasticsearch warmers](http://semode.tistory.com/40)  (0) | 2016.06.15 |
| [elasticsearch cluster 상태확인](http://semode.tistory.com/38)  (0) | 2016.06.14 |
| [elasticsearch 구성](http://semode.tistory.com/31)  (0) | 2016.06.13 |
| [elasticsearch 사용법](http://semode.tistory.com/30)  (0) | 2016.06.10 |

1\. Hue (Hadoop User Experience)

   Hadoop과 ecosystem component들에 데이터 분석을 위한 web interface 제공

2\. Hue 기능

   1) The file browser for HDFS

   2) The job browser for MapReduce or YARN

   3) Query editors for Apache Hive

   4) Query editors for Apache Pig

   5) The Apache Sqoop2 editor

   6) The Apache ZooKeeper browser

   7) The Apache HBase browser

3\. 필요한 package

   sudo yum install -y ant

   sudo yum install -y gcc g++

   sudo yum install python-devel.x86_64

   sudo yum groupinstall "Development Tools"

   sudo yum install krb5-devel

   sudo yum install libxslt-devel libxml2-devel

   sudo yum install mysql-devel.x86_64 

   sudo yum install ncurses-devel zlib-devel texinfo gtk+-devel gtk2-devel qt-devel tcl-devel tk-devel kernel-headers kernel-devel

   sudo yum install gmp-devel.x86_64

   sudo yum intall sqlite-devel.x86_64

   sudo yum install cyrus-sasl.x86_64

   sudo yum install postfix system-switch-mail cyrus-imapd cyrus-plain cyrus-md5 cyrus-utils

   sudo yum install libevent libevent-devel 

   sudo yum install memcached-devel.x86_64

   sudo yum install postfix

   sudo yum install cyrus-sasl 

   sudo yum install cyrus-imapd

   sudo yum install openldap-devel

4\. Hue 설치

   1) 프로그램 다운로드

      wget https://dl.dropboxusercontent.com/u/730827/hue/releases/3.9.0/hue-3.9.0.tgz

   2) 압축 풀고 compile

      tar -xzvf hue-3.9.0.tgz

      sudo make install

   3) config 

      chown -R hadoop:hadoop /usr/local/hue

      -- /usr/local/hue/desktop/conf/hue.ini 파일수정

      \[beeswax\]

      hive_server_host=localhost  #Host where HiveServer2 is running

  4) hue 시작

      cd /usr/local/hue/build/env/bin

      ./supervisor \[-d : 데몬\]

5\. Hue 접속

   http://localhost:8888  (userid : admin, password : admin)

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=39>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Hive](http://semode.tistory.com/category/NoSQL/Hive)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Hive DDL](http://semode.tistory.com/63)  (0) | 2016.10.15 |
| [Hive Tuning](http://semode.tistory.com/49)  (0) | 2016.06.27 |
| [Hue 구성](http://semode.tistory.com/39)  (0) | 2016.06.14 |
| [Hive 실행계획](http://semode.tistory.com/37)  (0) | 2016.06.14 |
| [HiveServer2 avaliability](http://semode.tistory.com/36)  (0) | 2016.06.14 |
| [Hive configuration](http://semode.tistory.com/35)  (0) | 2016.06.14 |

# [세모데](http://semode.tistory.com/)

- [분류 전체보기](http://semode.tistory.com/category)
	- [RDB](http://semode.tistory.com/category/RDB)
		-  [Oracle](http://semode.tistory.com/category/RDB/Oracle)
		-  [MySQL](http://semode.tistory.com/category/RDB/MySQL)
		-  [PostreSQL](http://semode.tistory.com/category/RDB/PostreSQL)
		-  [OGG](http://semode.tistory.com/category/RDB/OGG)
		-  [Mig](http://semode.tistory.com/category/RDB/Mig)
	- [Cache](http://semode.tistory.com/category/Cache)
		-  [redis](http://semode.tistory.com/category/Cache/redis)
	- [NoSQL](http://semode.tistory.com/category/NoSQL)
		-  [Hadoop](http://semode.tistory.com/category/NoSQL/Hadoop)
		-  [oozie](http://semode.tistory.com/category/NoSQL/oozie)
		-  [Spark](http://semode.tistory.com/category/NoSQL/Spark)
		-  [Elasticsearch](http://semode.tistory.com/category/NoSQL/Elasticsearch)
		-  [cassandra](http://semode.tistory.com/category/NoSQL/cassandra)
		-  [Hive](http://semode.tistory.com/category/NoSQL/Hive)
		-  [impala](http://semode.tistory.com/category/NoSQL/impala)
		-  [cloudera](http://semode.tistory.com/category/NoSQL/cloudera)
	- [오픈소스](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4)
		-  [Logstash](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4/Logstash)
		-  [Kibana](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4/Kibana)
		-  [Zeppelin](http://semode.tistory.com/category/%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4/Zeppelin)
	- [Language](http://semode.tistory.com/category/Language)
		-  [python](http://semode.tistory.com/category/Language/python)
		-  [scala](http://semode.tistory.com/category/Language/scala)
	- [Devops](http://semode.tistory.com/category/Devops)
	- [GIT](http://semode.tistory.com/category/GIT)
	- [RaspBerry PI](http://semode.tistory.com/category/RaspBerry%20PI)
	- [아두이노](http://semode.tistory.com/category/%EC%95%84%EB%91%90%EC%9D%B4%EB%85%B8)
	- [기타](http://semode.tistory.com/category/%EA%B8%B0%ED%83%80)

- [홈](http://semode.tistory.com/)
- [태그](http://semode.tistory.com/tag)
- [미디어로그](http://semode.tistory.com/media)
- [위치로그](http://semode.tistory.com/location)
- [방명록](http://semode.tistory.com/guestbook)

- [잘 읽고 가여~](http://semode.tistory.com/48#comment12510509)
- [좋은글 감사](http://semode.tistory.com/44#comment12497684)
- [좋은 정보 잘보고 갑니다](http://semode.tistory.com/21#comment12489231)

60 / 12 / 14,715

## [elasticsearch cluster 상태확인](http://semode.tistory.com/38)

2016.06.14 14:41

1\. 상태체크

http://172.21.128.38:9200/\_nodes/process?pretty

http://172.21.128.38:9200/\_nodes/stats?pretty

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=38>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Elasticsearch](http://semode.tistory.com/category/NoSQL/Elasticsearch)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [elasticsearch optimize api](http://semode.tistory.com/41)  (0) | 2016.06.15 |
| [elasticsearch warmers](http://semode.tistory.com/40)  (0) | 2016.06.15 |
| [elasticsearch cluster 상태확인](http://semode.tistory.com/38)  (0) | 2016.06.14 |
| [elasticsearch 구성](http://semode.tistory.com/31)  (0) | 2016.06.13 |
| [elasticsearch 사용법](http://semode.tistory.com/30)  (0) | 2016.06.10 |
| [es-hadoop](http://semode.tistory.com/24)  (0) | 2016.06.07 |

NAME
PASSWORD
HOMEPAGE

SECRET

[PREV](http://semode.tistory.com/39) [1](http://semode.tistory.com/169)[108](http://semode.tistory.com/42)[109](http://semode.tistory.com/41)[110](http://semode.tistory.com/40)[111](http://semode.tistory.com/39)[113](http://semode.tistory.com/37)[114](http://semode.tistory.com/36)[115](http://semode.tistory.com/35)[116](http://semode.tistory.com/34)[145](http://semode.tistory.com/2) [NEXT](http://semode.tistory.com/37)

#### [+ Recent posts](http://semode.tistory.com/category)

- [logmnr 설정](http://semode.tistory.com/169)
- [docker](http://semode.tistory.com/167)
- [ansible playbook 반복 처리..](http://semode.tistory.com/166)
- [ansible task 주요 설정키](http://semode.tistory.com/165)

Powered by [Tistory](http://www.tistory.com/), Designed by [wallel](http://wallel.com/)
[Rss Feed](http://semode.tistory.com/rss) and [Twitter](https://www.twitter.com/), [Facebook](https://www.facebook.com/), [Youtube](https://www.youtube.com/), [Google+](https://plus.google.com/)

__

[Daum](http://www.daum.net/?nil_ref=tistory)

[Tistory](http://www.tistory.com/)

[로그인](https://www.tistory.com/auth/login)

![["http://t1.daumcdn.net/tistory_admin/blogs/plugins/lightbox/assets/css/../images/close.png") url("http://t1.daumcdn.net/tistory_admin/blogs/plugins/lightbox/assets/css/../images/loading.gif") url("http://t1.daumcdn.net/tistory_admin/blogs/plugins/lightbox/assets/css/../images/prev.png") url("http://t1.daumcdn.net/tistory_admin/blogs/plugins/lightbox/assets/css/../images/next.png"]]

1\. 실행계획 보기

   hive> EXPLAIN \[EXTENDED | DEPENDENCY\] query

   \* DEPENDENCY 옵션 : 부가정보를 추가적 출력

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=37>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Hive](http://semode.tistory.com/category/NoSQL/Hive)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Hive Tuning](http://semode.tistory.com/49)  (0) | 2016.06.27 |
| [Hue 구성](http://semode.tistory.com/39)  (0) | 2016.06.14 |
| [Hive 실행계획](http://semode.tistory.com/37)  (0) | 2016.06.14 |
| [HiveServer2 avaliability](http://semode.tistory.com/36)  (0) | 2016.06.14 |
| [Hive configuration](http://semode.tistory.com/35)  (0) | 2016.06.14 |
| [Hive Debug](http://semode.tistory.com/34)  (0) | 2016.06.14 |

NAME
PASSWORD
HOMEPAGE

SECRET

ZooKeeper 사용하여 configuration 정보를 저장하여 ha 제공

1\. ZooKeeper 설치 및 설정

2\. Hive에 hive-site.xml에 ZooKeeper 설정

<property>

    <name>hive.zookeeper.quorum</name>

    <value>Zookeeper client's session timeout in milliseconds </value>

</property>

<property>

    <name>hive.zookeeper.session.timeout</name>

    <value>Comma separated list of zookeeper quorum</value>

</property>

<property>

    <name>hive.server2.support.dynamic.service.discovery</name>

    <value>true</value>

</property>

<property>

    <name>hive.server2.zookeeper.namespace</name>

    <value>hiveserver2</value>

</property>

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=36>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Hive](http://semode.tistory.com/category/NoSQL/Hive)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Hue 구성](http://semode.tistory.com/39)  (0) | 2016.06.14 |
| [Hive 실행계획](http://semode.tistory.com/37)  (0) | 2016.06.14 |
| [HiveServer2 avaliability](http://semode.tistory.com/36)  (0) | 2016.06.14 |
| [Hive configuration](http://semode.tistory.com/35)  (0) | 2016.06.14 |
| [Hive Debug](http://semode.tistory.com/34)  (0) | 2016.06.14 |
| [Hive 구성](http://semode.tistory.com/33)  (0) | 2016.06.13 |

1\. 설정방법

   1) session

      set key=value

      set mapred.job.tracker=localhost:50030

      set Hive.exec.mode.local.auto=false

   2) 영구적으로 반영

      Hive-site.xml에 등록

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=35>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Hive](http://semode.tistory.com/category/NoSQL/Hive)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Hive 실행계획](http://semode.tistory.com/37)  (0) | 2016.06.14 |
| [HiveServer2 avaliability](http://semode.tistory.com/36)  (0) | 2016.06.14 |
| [Hive configuration](http://semode.tistory.com/35)  (0) | 2016.06.14 |
| [Hive Debug](http://semode.tistory.com/34)  (0) | 2016.06.14 |
| [Hive 구성](http://semode.tistory.com/33)  (0) | 2016.06.13 |
| [Hive metastore](http://semode.tistory.com/32)  (0) | 2016.06.13 |

NAME
PASSWORD
HOMEPAGE

SECRET

1\. 설정

   아래에 설정을 terminal 또는 profile에 등록

   export HIVE_DEBUG_PORT=8000

   export HIVE_DEBUG="-Xdebug -Xrunjdwp:transport=dt_socket,address=${HIVE_DEBUG_PORT},server=y,suspend=y"

2\. cli 수행

   hive --debug

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=34>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Hive](http://semode.tistory.com/category/NoSQL/Hive)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [HiveServer2 avaliability](http://semode.tistory.com/36)  (0) | 2016.06.14 |
| [Hive configuration](http://semode.tistory.com/35)  (0) | 2016.06.14 |
| [Hive Debug](http://semode.tistory.com/34)  (0) | 2016.06.14 |
| [Hive 구성](http://semode.tistory.com/33)  (0) | 2016.06.13 |
| [Hive metastore](http://semode.tistory.com/32)  (0) | 2016.06.13 |
| [Hive 구성](http://semode.tistory.com/28)  (0) | 2016.06.10 |

NAME
PASSWORD
HOMEPAGE

SECRET

1\. Hive download

   wget   http://~~~/apache-hive-1.2.1-bin.tar.gz

2\. Hive install

   1) embedded type

      tar –xzvf apache-hive-1.2.1-bin.tar.gz

      export HIVE_HOME=hive home directory 

      export PATH=$HIVE_HOME/bin:$PATH

      $> hive

      hive> show tabels;

   2) local metastore

      tar –xzvf apache-hive-1.2.1-bin.tar.gz

      export HIVE_HOME=hive home directory 

      export PATH=$HIVE_HOME/bin:$PATH

      -- mysql config

      yum install mysql-server

      -- mysql connector for connectiong between mysql and hive

      http://dev.mysql.com/downloads/connector/j/

      -- hive-site.xml에 metastore 정보 설정

<configuration>

<property>

<name>javax.jdo.option.ConnectionURL</name>

<value>jdbc:mysql://localhost:3306/metastore_db?createDatabaseIfNotExist=true</value>

<description>metadata is stored in a MySQL server</description>

</property>

<property>

<name>javax.jdo.option.ConnectionDriverName</name>

<value>com.mysql.jdbc.Driver</value>

<description>MySQL JDBC driver class</description>

</property>

<property>

<name>javax.jdo.option.ConnectionUserName</name>

<value>hive</value>

<description>user name for connecting to mysql server     

</description>

</property>

<property>

<name>javax.jdo.option.ConnectionPassword</name>

<value>passwd</value>

<description>password for connecting to mysql server</description>

</property>

</configuration>

$> hive

  3) remote metastore

    2) local metastore 설정까지 동일하고 추가적으로 아래와 같이 설정

    bin/hive --service metastore &

    $> hive

    $> netstat -an | grep 9083  ( metastore interface )

3\. HCatalog 설정

   remote metastore 설정이 완료된 다음 HCatalog 설정

   hcat           : print a usage message

   hcat -g test  : test group 생성

4\. Hive components

   1) hive metastore

      RDB datastore에 database, table, schema, other entities를 조회하는 api 제공

      hvie --service metastore &

   2) hiveserver2   

      클라이언트에게 Hive 쿼리 수행 및 결과를 얻을수 있는 interface제공 (Thrift RPC)

      hive --service hiveserver2 &

   3) hive clients

      - Hive Cli : interactive and batch mode query 환경 제공

      - beeline : interact with hive through Hiveserver2

        $HIVE_HOME/bin/beeline   (username and password)

        beeline -u <database url> -n <username> -p <password> -e <query> -f <file>

        beeline -u 'jdbc:hive2://localhost:10000/default' -n root -p xxx -d org.apache.hive.jdbc.HiveDriver -e "select \* from sales;"

5\. Hive execute

   1) hive cli

      $HIVE_HOME/bin/hive

   2) hiveserver2 and beeline

      $HIVE_HOME/bin/hiveserver2

      (설정 참조 : https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties#ConfigurationProperties-HiveServer2)

      $HIVE_HOME/bin/beeline -u jdbc:Hive2://$hostserver2_host:$port

   3) hcatalog and hcatalog server

      $HIVE_HOME/hcatalog/sbin/hcat_server.sh

   4) hcatalog cli

      $HIVE_HOME/hcatalog/bin/hcat

   5) webhcat

      $HIVE_HOME/hcatalog/sbin/webhcat_server.sh

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=33>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Hive](http://semode.tistory.com/category/NoSQL/Hive)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Hive configuration](http://semode.tistory.com/35)  (0) | 2016.06.14 |
| [Hive Debug](http://semode.tistory.com/34)  (0) | 2016.06.14 |
| [Hive 구성](http://semode.tistory.com/33)  (0) | 2016.06.13 |
| [Hive metastore](http://semode.tistory.com/32)  (0) | 2016.06.13 |
| [Hive 구성](http://semode.tistory.com/28)  (0) | 2016.06.10 |
| [Hive Data Types](http://semode.tistory.com/27)  (0) | 2016.06.09 |

hive metastore 아래와 같은 3가지중에 1개로 구성

1\. embedded metastore

![[2640833A575E3FB32C2963.png|500]]

 default 형태로 제공되는 것으로 one session 접근만 허용되며, metastore 파일이 만들어진 위치로 동일하게 접속하여야 함  (only single, not multiple)

2\. local metastore

![[2471223A575E3FB30F19B7.png|500]]

 메타스토어와 Hive 서비스가 같은 노드에서 실행  

3\. remote metastore

metastore 서비스가 분리된 JVM에서 실행

![[22403A3A575E3FB42C0D49.png|500]]

 <property>

    <name> hive.metastore.uris</name>

    <value></value>

    <description> The URIs specifying the remote metastore servers to connect to.           If there are multiple remote servers, clients connect in a round-robin fashion

    </description>

</property>

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=32>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Hive](http://semode.tistory.com/category/NoSQL/Hive)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Hive Debug](http://semode.tistory.com/34)  (0) | 2016.06.14 |
| [Hive 구성](http://semode.tistory.com/33)  (0) | 2016.06.13 |
| [Hive metastore](http://semode.tistory.com/32)  (0) | 2016.06.13 |
| [Hive 구성](http://semode.tistory.com/28)  (0) | 2016.06.10 |
| [Hive Data Types](http://semode.tistory.com/27)  (0) | 2016.06.09 |
| [Hive 파티션](http://semode.tistory.com/26)  (0) | 2016.06.09 |

NAME
PASSWORD
HOMEPAGE

SECRET

1\. master node

   clster-wide 변화를 관리 및 조정 

   (인덱스/맵핑 관리, cluter에 node 추가/삭제, shard reallocating, balancing)

   \[elasticsearch.yml\]

   node.master: true 

   node.data : false 

   master 역할만 하고 date 노드 역할은 하지 않음

2\. data node

   Lucene index로 완전한 기능을 가진 nodes 

   (real indexing and query operations)

   node.maser : false

   node.data : true    (data node 기능만)

3\. client node

   http request를 조정하는 load balancer 역할 수행

   각각의 노드들로부터 쿼리 결과를 조합하여 사용자에게 응답

   node.master : false

   node.data : false  (http.enabled : false)

4\. tribe node

   여러개의 개별 elasticsearch cluster 사이에 brige 역할 수행

   tribe.cluster1.cluster.name : cluster1-name

   tribe.cluster2.cluster.name : cluster2-name

5\. node discovery

   같은 cluster.name내에서 추가된 다른노드를 자동으로 발견

   (zen discovery 모듈을 통해서 자동 발견)

   각각 노드들은 ping request를 다른 노드에 보냄

   ( multicast : development dev, multicast로 임의적으로 cluster 조인

     unicast : product dev, 정확한 주소와 port를 가지고 cluster 조인

   )

   discovery.zen.ping.multicast.enabled = false (multicase disable)

   discovery.zen.ping.unicast.hosts: \[ "node1:9200", "node2:9200", "node3:\[10000-10100\]"\]

6\. Data inside clusters

   elasticsearch는 데이터를 데이터 노드에 저장

   1) shards

      전체 indexed Elasticsearch documents의 subset를 포함하는 elasticsearch 

      index의 partition.   

      (shard는 single unit 형태로 single node에 저장)

      shard는 unit of parallelism in the query execution이고 기본적으로 5개의

      shard를 가지고 있음

   2) replicas

      shard 데이터 one copy가 primary로 마크되면, 다른거는 replicas로 마크됨

      만약 primary가 dies 되면 같은 shard의 replicas중에 하나가 primary로

      promotion됨

      create index시 shards와 replicas의 default number 변경가능

      curl -XPOST  http://localhost:9200/test -d '{

"settings" : {

"index" : {

"number_of_shards" : 10,

"number_of_replicas" : 2

}

}

      }'

7\. shard allocation

   Elasticsearch cluster로부터 node를 add 하거나 삭제할때 마스터 노드는 primary와 

   replica shards를 다른 노드로 재할당함

    shard lifecycle은 4가지 상태를 가짐 (unassigned, initializing, started, relocating)

    1) 시작시

       - cluster 시작시 노드들 shard들을 initialize

       - primary shard 시작

       - replica shard initialize

    2) 노드 추가시

       - 노드가 추가되면 마스터는 replicas를 relocating 결정

       - 새로운 노드에서 replicas 시작

    3) 노드 다운시

       - 해당 노드에 primary와 replica를 새로 만듬

8\. elasticsearch 서버 교체

    1) reallocation 방지 설정

 curl -XPUT localhost:9200/\_cluster/settings -d '{

                "transient" : {

                    "cluster.routing.allocation.enable" : "none"

          }

  }' 

    2) 새 장비에서 elasticsearch 데몬 시작

       bin/elasticsearch -d

    3) 교체 장비 elasticsearch 종료

       curl -XPOST 'http://localhost:9200/\_cluster_nodes/\_local/\_shutdown'

    4) reallocation 수행

    curl -XPUT localhost:9200/\_cluster/settings -d '{

                "transient" : {

                    "cluster.routing.allocation.enable" : "all"

          }

   }'    

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=31>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Elasticsearch](http://semode.tistory.com/category/NoSQL/Elasticsearch)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [elasticsearch optimize api](http://semode.tistory.com/41)  (0) | 2016.06.15 |
| [elasticsearch warmers](http://semode.tistory.com/40)  (0) | 2016.06.15 |
| [elasticsearch cluster 상태확인](http://semode.tistory.com/38)  (0) | 2016.06.14 |
| [elasticsearch 구성](http://semode.tistory.com/31)  (0) | 2016.06.13 |
| [elasticsearch 사용법](http://semode.tistory.com/30)  (0) | 2016.06.10 |
| [es-hadoop](http://semode.tistory.com/24)  (0) | 2016.06.07 |

1\. Elasticsearch 용어

   1) index 

      - collection of different types of document  under on logical namespace 

        (rdb에서 schema와 같은 역할)

      - shard의 수 및 replica를 설정

      - multitenant 지원 하고 자유로이 생성 및 삭제가능

   2) type

      - logical collection of documents like the same entity

        (rdb에서 table와 같은 역할)

      - table과 같은 domain objects 표현 (client, company, user...)

   3) document

      - logical unit that represents the instance of an entity

        (rdb에서 row와 같은 역할)

      - json object

   4) field

      - multiple fields that are organized as JSON key / value pairs.

        (rdb에서 columns와 같은 역할)

2\. Elasticsearch Rest API 

   CRUD (create, update, retrieve, delete)을 API로 지원

   1) document 생성

      curl -XPUT http://localhost:9200/test/users/1?pretty -d '{

"id" : "test1",

"firstname" : "first",

"lastname" : "name",

"roles" : \[ "admin", "guest"\]

}'

http://<es-host>:<port>/<index_name>/<type_name>/<id>

   2) document 읽기

     curl -XGET http://localhost:9200/test/users/1?pretty

     document metadata와 document 내용을 return

   3) document update

     curl -XPOST http://localhost:9200/test/users/1/\_update?pretty -d {

"doc": {

"age" : 20

}

}'

document은 변경되지 않기 때문에 get-modify-update 과정이 발생함

   4) document mapping

      curl -XPOST http://localhost:9200/test/users/\_mapping?pretty

      type mapping에 대한 정보

      {

             "test" : {

"mappings" : {

"users" : {

"properties" {

"id" : { 

"type": "long"

},

\- mapping 정보 수정

  curl -XPUT  http://localhost:9200/test/users/\_mapping?pretty -d '{

         "properties" {

"first": {

"type" : "string"

"index" : "not_analyzed"   --> disable the analysis

}

"address" : {

"type" : "object",

"properties": {

"city" : {

"type" : "string"

}

"region" : {

"type" : "string"

}

}

}

   }

   }'

   \* 들어오는 데이터에 따라 date type을 자동으로 맵핑 설정

     curl -XPUT http://localhost:9200/test1/type1/\_mapping -d '{

"dynamic_date_format" : \["MM/dd/yy HH:mm"\]

     }'

\- mapping templates

        template를 생성하여 같은 이름 패턴을 사용하는 index에 자동 적용

        curl -XPUT  http://localhost:9200/\_template/test-template?pretty -d '{

"template" : "test\*",

"mappings" : {

"users" : {

}

}

   }

   5) document delete

      -- 전체 지우기

      curl -XDELETE 'http://localhost:9200/\_all'  or 'http://localhost:9200/\*'

      -- index 삭제

      curl -XDELETE 'http://localhost:9200/test'

      -- 특정 type document 삭제

      curl -XDELETE 'http://localhost:9200/test/cup/\_query -d 

'{

"query" : {

"bool" : {

"must" : \[

{ "match_all" : {} }

\]

}

}

}'

3\. Date types

   1) string

   2) byte, short, int, long

   3) float, double

   4) boolean

   5) date

   6) array, nested loops, ipv4, geo points, geo shape

   \* 1~ 5 core types

4\. index processing

![[B04791_03_01.jpg]]

1) custom analyzer 생성 및 적용

   index가 생성될때 custom analyzer 생성하여 적용할수 있음

   (whitespace, keyword. lowercase, standard, n-gram etc)

   curl -XPUT http://localhost:9200/test?pretty -d '{

"settings" : {

"analysis" : {

"analyzer": {

"test_analyzer": {

"tokenizer" : "whitespace",

"filter": \[ "simple", "stop", "lowercase", "snowball"\]

}

}

}

}

}

5\. elasticsearch searching 방식

   1) uri search 

      curl -XGET http://localhost:9200/test/users/\_search?pretty=true&q=first:park

   2) match all

       curl -XPOST http://localhost:9200/test/users/\_search?pretty -d  '{

"query" : {

"match_all" : {}

}

  }'

  3) term 

     search term에 정확히 매치되는 document만 search

     curl -XPOST http://localhost:9200/test/users/\_search?pretty -d '{

"query" : {

"term" : {

"role" : {

"value" : "guest"

}

}

},

"size" : 10         

     }'

  4) Boolean

     must, must_not, should 사용하여 and와 or 연산을 구현하여 search

     curl -XPOST http://localhost:9200/test/users/\_search?pretty -d '{

"query" : {

"bool": {

"must" : \[

{

"term" : {

"city" : {

"value" : "seoul"

}

}

}

\],

"should": \[

"terms": {

"role": \["guest"\]

}

\]

}

}"

}'

5) match

   or 연산자처럼 동작하는 boolean type

   curl -XPOST http://localhost:9200/test/users/\_search?pretty -d '{

"query": {

"match" : {

"last" : {

"query" : "test data"

}

}

}

   }'

   curl -XPOST http://localhost:9200/test/users/\_search?pretty -d '{

"query": {

"match" : {

"last" : {

"query" : "test data",

"type" : "phrase"

}

}

}

   }'

6) range

   gt, gte, lt, lte를 사용하여 range 검색

   curl -XPOST http://localhost:9200/test/users/\_search?pretty -d '{

"query": {

"range" : {

"age" : {

"gte" : 15,

"lte" : 30

}

}

}

   }'

7) wildcard 
   not_analyzed 필드 사용
   ( \* : all characters match,   ? : single character match)

   curl -XPOST http://localhost:9200/test/users/\_search?pertty -d '{
"query" : {
"wildcard" : {
"first" : {
"value" : "k\*"
}
}
}
   }

8) filers  (query보다 filter가 경우에 따라 빠름)
   curl -XPOST http://localhost:9200/test/users/\_search?pretty -d '{
"query" : {
"filtered" : {
"filter" : }

}
}
}
   }'

9) exists 
   non-null인 컬럼에 일치하는 값이 존재하는지 체크

   curl -XPOST http://localhost:9200/test/users/\_search?pretty -d '{
"query" : {
"filtered" : {
"filter" {
"exists" : {
"field" : "test"
}
}
}
}
   }'

10) geo distance

    특정 위치(지역)안에 document 검색

    curl -XPOST  http://localhost:9200/test/users/\_search?petty -d '{

"query" : {

"filtered" : {

"query" : {

"match_all" : {}

},

"filter" : {

"geo_distance" : {

"distance" : "50km",

"region" : {

"lat" : 33.10,

"lon" : 55.23

}

}

}

}

}

    }' 

5\. aggregations

\[표기법\]

 "aggregations" : {

    "<aggregation_name>" : {

        "<aggregation_type>" : {

            <aggregation_body>

        }

        \[,"meta" : {  \[<meta_data_body>\] } \]?

        \[,"aggregations" : { \[<sub_aggregation>\]+ } \]?

    }

    \[,"<aggregation_name_2>" : { ... } \]\*

}

  3가지 형태에 aggregation 지원

  1) Bucketing : SQL의 Group by와 같으며, 특정 기준으로 buckets에 수행

     - terms aggregation

       top n 결과를 가져오기 위해 size 사용

       curl -XPOST http://localhost:9200/test/users/\_search?pretty -d '{

"aggs" : {

"cand_by_region" : {

"field" : "region",

"size" : 3

}

 }'      

      \* 하위 N 결과 (count로 ascending..)

       "terms" : {

"field" : "region",

"size" : 3,

"order": {

"\_count" : "asc"

}

  }

 \*terms aggregation 사용시 해당 필드를 not_analyzed로 설정

\- histograms

  consistent interval를 가지고 aggreation 수행

  curl -XPOST http://localhost:9200/test/users/\_search?pretty -d '{

"aggs" : {

"cand_exp" : {

"histogram" : {

"field" : "work time",

"interval" : 5,

"min_doc_count" : 0

}

}

}

  '}

     - range 

       numeric or date type으로 정확한 ranges aggreation 수행

       curl -XPOST http://localhost:9200/test/users/\_search?pretty -d '{

"aggs" : {

"cand_exp" : {

"range" : {

"field" : "work time",

"ranges" : \[

{

"from" : 1,

"to" : 4

},

{

}

}

}

}

  }'

\- geo distance

  curl -XPOST http://localhost:9200/test/users/\_search?pretty -d '{

"query" : {

"term" {

"role" : {

"value" : "admin"

}

}

},

"aggs" : {

"test_agg" : {

"geo_distance" : {

"field" : "geo",

"origin" : "34 23",

"unit" : "km",

"ranges" : \[

{

"from" : 10,

"to"   : 20

},

{

"from" : 20,

"to" : 50

}

\]

}

}

}

  }

  2) Metrics : SQL의 aggregate 함수와 유사 (simple, count, average, sum..)

     - sub-aggregations

 select city, role, avg(work_time)

 from users c left join work on id = cid

 group by city, role;

 위에 rdb select문을 elasticsearch로 구성

 curl -XPOST http://localhost:9200/test/users/\_search?pretty -d '{

"aggs" : {

"groupby_city" : {

"terms" : {

"field" : "city",

"size" : 5

},

"aggs" : {

"groupby_role" : {

"terms" : {

"field" : "role",

"size" : 5

}

}

},

"aggs" : {

"average" : {

"avg" : {

"field" : "work_time"

}

}

}

}

},

"size" : 1

 }' 

  3) Pipeline

     다른 aggregations 작업에 추가적으로 aggeraton을 적용하여 결과 생성

the_sum 적용후 추가적으로 the_movavq 적용후 결과생성

{

    "my_date_histo":{

        "date_histogram":{

            "field":"timestamp",

            "interval":"day"

        },

        "aggs":{

            "the_sum":{

                "sum":{ "field": "lemmings" } 

            },

            "the_movavg":{

                "moving_avg":{ "buckets_path": "the_sum" } 

            }

        }

    }

}

  기타) value 스크립트  사용법

{

    "aggs" : {

        ...

        "aggs" : {

            "avg_corrected_grade" : {

                "avg" : {

                    "field" : "grade",

                    "script" : {

                        "inline": "\_value \* correction",

                        "params" : {

                            "correction" : 1.2

                        }

                    }

                }

            }

        }

    }

}

6\. index 

  1) index 생성

    curl -XPUT 'http://localhost:9200/twitter/' -d '{

    "settings" : {

        "index" : {

            "number_of_shards" : 3, 

            "number_of_replicas" : 2 

        }

    }

  }'

  2) index 맵핑

curl -XPOST localhost:9200/test -d '{

    "settings" : {

        "number_of_shards" : 1

    },

    "mappings" : {

        "type1" : {

            "properties" : {

                "field1" : { "type" : "string", "index" : "not_analyzed" }

            }

        }

    }

}'

 3) index Alias

curl -XPUT localhost:9200/test -d '{

    "aliases" : {

        "alias_1" : {},

        "alias_2" : {

            "filter" : {

                "term" : {"user" : "kimchy" }

            },

            "routing" : "kimchy"

        }

    }

}'

 4) index create date

    index 생성시 create_date가 자동으로 생성되나 아래와 같이 수동으로 설정가능

curl -XPUT localhost:9200/test -d '{

    "creation_date" : 1407751337000 

}'

5) index delete

   twitter 인덱스 삭제.

   curl -XDELETE 'http://localhost:9200/twitter/'

6) index get

   curl -XGET 'http://localhost:9200/twitter/'

   curl -XGET 'http://localhost:9200/twitter/\_settings,\_mappings'   -- filter, meta 정보 get

7) index exists

   curl -XHEAD -i 'http://localhost:9200/twitter'           -- 인덱스

   curl -XHEAD -i 'http://localhost:9200/twitter/tweet'   -- type 존재체크

8) index open/close

   curl -XPOST 'localhost:9200/my_index/\_close'

   curl -XPOST 'localhost:9200/my_index/\_open'

9) index put mapping

     -- 신규 tweet type과 message 필드 추가

PUT twitter 

{

  "mappings": {

    "tweet": {

      "properties": {

        "message": {

          "type": "string"

        }

      }

    }

  }

}

\-- user 타입에 name 필드 추가

PUT twitter/\_mapping/user 

{

  "properties": {

    "name": {

      "type": "string"

    }

  }

}

 10) index template

PUT /\_template/template_1

{

  "template": "te\*",

  "settings": {

    "number_of_shards": 1

  },

  "mappings": {

    "type1": {

      "\_source": {

        "enabled": false

      },

      "properties": {

        "host_name": {

          "type": "string",

          "index": "not_analyzed"

        },

        "created_at": {

          "type": "date",

          "format": "EEE MMM dd HH:mm:ss Z YYYY"

        }

      }

    }

  }

}

인덱스 생성시 적용

curl -XDELETE localhost:9200/\_template/template_1   -- 삭제

curl -XGET localhost:9200/\_template/template_1        -- 정보get

  11) index 기타

      - index stats

        curl localhost:9200/index1,index2/\_stats

      - index segments

        curl -XGET 'http://localhost:9200/test1,test2/\_segments'

      - index recovery 

        index recovery 정보 표시

        curl -XGET http://localhost:9200/index1,index2/\_recovery?pretty&human

      - index shard 정보 표시

        curl -XGET 'http://localhost:9200/test1,test2/\_shard_stores'

      - index clear cache

        curl -XPOST 'http://localhost:9200/kimchy,elasticsearch/\_cache/clear'

      - index flush

        메모리에 완료된 트랜잭션 데이터를 디스크로 이동

        curl -XPOST 'http://localhost:9200/twitter/\_flush'

      - index merge

        curl -XPOST 'http://localhost:9200/kimchy,elasticsearch/\_forcemerge'

      - index cat

        verbose형태로 master 인덱스 내용 cat

        curl 'localhost:9200/\_cat/master?v'

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=30>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Elasticsearch](http://semode.tistory.com/category/NoSQL/Elasticsearch)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [elasticsearch optimize api](http://semode.tistory.com/41)  (0) | 2016.06.15 |
| [elasticsearch warmers](http://semode.tistory.com/40)  (0) | 2016.06.15 |
| [elasticsearch cluster 상태확인](http://semode.tistory.com/38)  (0) | 2016.06.14 |
| [elasticsearch 구성](http://semode.tistory.com/31)  (0) | 2016.06.13 |
| [elasticsearch 사용법](http://semode.tistory.com/30)  (0) | 2016.06.10 |
| [es-hadoop](http://semode.tistory.com/24)  (0) | 2016.06.07 |

1\. Hive 설치

  1) Hive 다운로드 

     https://hive.apache.org/downloads.html

  2) 다운로드 파일 설치

     tar -xzvf hive-x.y.z.tar.gz (x,y,z 버전 숫자)

    export HIVE_HOME 설정 (profile에 등록)

    export PATH=$HIVE_HOME/bin:$PATH

 3) hive 명령어 수행

    hive

    - hive 옵션

      - f 옵션 : HiveQL 명령어가 저장된 파일을 실행하기

        ex> hive -f test.sql   

      - e 옵션 : 명령어가 짧으면 인라인 형태 수행하기

        ex> hive -e 'show tables'

      - S 옵션 : 쿼리가 수행된 결과면 확인하기

        ex> hive -S -e 'show tables'

2\.  Hive 기본 사용법

 1) 테이블 생성

     create table test (id int, name string, role string)

     row format delimited

     fields terminated by '\\t';

 2) 데이터 로드

     load data local inpath '/tmp/test.txt' overwrite into table test;

 3) 데이터 검색

     select max(id), name

     from test

     where name = 'test';

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=28>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Hive](http://semode.tistory.com/category/NoSQL/Hive)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Hive 구성](http://semode.tistory.com/33)  (0) | 2016.06.13 |
| [Hive metastore](http://semode.tistory.com/32)  (0) | 2016.06.13 |
| [Hive 구성](http://semode.tistory.com/28)  (0) | 2016.06.10 |
| [Hive Data Types](http://semode.tistory.com/27)  (0) | 2016.06.09 |
| [Hive 파티션](http://semode.tistory.com/26)  (0) | 2016.06.09 |
| [Troubleshooting hive](http://semode.tistory.com/25)  (0) | 2016.06.08 |

Hive는 아래와 같이 2가지 방식에 데이터타입을 지원

1\. Primitive data types

   1) Numeric data type

       - tinyint : 1-byte

       - smallint : 2-byte

       - int : 4-byte

       - bigint : 8-byte

       - float : 4-byte single-precision

       - double : 8-byte double-precision

       - decimal : 17-byte (38 digits)

       create table test (id bigint, price decimal(10,2));

   2) String data type

       - string    :  sequence of characters

       - varchar  :  variable-length character (1 ~ 65355 )

       - char      : fixed-length character ( 1 ~ 255 )

   3) Date/Time data type

       - Timestamp : YYYY-MM-DD HH:MM:SS.fffffffff

       - Date : YYYY-MM-DD 

         (Date 타입은 Date, Timestamp, String으로 변환가능)

       create table test (id int, created_dt date, update_dt timestamp);

   4) etc

       - Boolean : true or false

       - Binary : sequence of bytes 

2\. Complex data tyeps

   1) Struct : similar c struct type.

       struct < column : data_type(primitive type), .........>

       struct_coumn.column로 참조        

       create table test1 (id int, name struct<first:string, last:string>);

   2) Map : key-value pairs

 map_column->name

   3) Array : ordered sequece of similar elements like string..

       t\[ 'a', 'b','c' \], t\[0\], t\[1\]

   4) UNIONTYPE : store different data types.

       uniontype<data type,.....>

       create table test2(c1 uniontype<int, double, array<string>, struct<age:int, country:string>>);

3\. operators

   1) 비교 연산

      - A = B

      - A != B

      - A <=> B : A and B NUL 이면 true

      - A <> B

      - A< B : A or B가 NULL이면 NULL, A < B이면 TRUE

      - A <= B 

      - A >= B

      - A between B and C : A or B or C 가 NULL 이면 NULL

      - A not between B and C

      - A is null 

      - A is not null

      - A like B : A or B가 NULL이면 NULL

      - A not like B 

      - A RLIKE B  : A or B가 NULL이면 NULL, A의 substring이 B에 매칭되면 true

      - A regexp B 

  2) 산술 연산

      A or B중 NULL이면 결과 NULL이고 모든 연산의 결과는 숫자

      A + B , A-B, A\*B...

      hive> select 10+10 from test;

  3) 논리 연산

      연산자는 AND, OR이며 모든 결과는 TRUE, FALSE이며, operand중 NULL이면 

      결과도 NULL

      A and B, A && B, A OR B, ! A , A IN (v1, v2..), A in (subquery)

      A not in (v1, v2..), A not in (subquery), exists (subquery), 

      not exists (subquery)

  4) 복잡 연산

      A\[i\], B\[key\], C.a

      select A\[2\] from test;

      select C.a from test;

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=27>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Hive](http://semode.tistory.com/category/NoSQL/Hive)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Hive 구성](http://semode.tistory.com/33)  (0) | 2016.06.13 |
| [Hive metastore](http://semode.tistory.com/32)  (0) | 2016.06.13 |
| [Hive 구성](http://semode.tistory.com/28)  (0) | 2016.06.10 |
| [Hive Data Types](http://semode.tistory.com/27)  (0) | 2016.06.09 |
| [Hive 파티션](http://semode.tistory.com/26)  (0) | 2016.06.09 |
| [Troubleshooting hive](http://semode.tistory.com/25)  (0) | 2016.06.08 |

1\. 파티션

   큰 규모에 데이터를 물리적으로 나누어서 성능을 개선하고자 하는 역할로 파티션을

   사용함

   create \[external\] table \[if not exists\] \[database_name.\]table_name

      \[(column_name data_type \[ COMMENT column_comment\], ...)\]

      \[PARTITIONED BY (column_name data_type \[COMMENT column_comment\], ...)\];

   1) partitioning a managed table

       - conutry 기준 파티션

       create table customer

       (

           id      string,

           name string,

           sex    string,

           state  string

       ) partitoned by (country string);

       생성시 디렉토리 구조

        /usr/hive/warehause 

                                    /test.db

                                                /customer 

                                                              /country=KR

       - conutry, state 기준 파티션

       create table customer

       (

           id      string,

           name string,

           sex    string

       ) partitoned by (country string);

      \* 파티션키는 table 컬럼에 포함시키지 못함.

       생성시 디렉토리 구조

        /usr/hive/warehause 

                                    /test.db

                                                /customer 

                                                              /country=KR

                                                                                /state=TB

     hive> set hive.mapred.mode=strict;

     hive> select \* from customer;       --- strict모드에서는 table full scan이 안됨

     hive> set hive.mapred.mode=nonstrict;

     hive> select \* from customer;  

     hive> show partitions customer    --- 파티션 테이블 정보 all list

             show partitions customer partition(country = 'KR')   -- 해당 country 

     hive> describe customer             --- 파티션 테이블 컬럼 정보 출력

     -- ALTER 구문

     alter table table_name add \[IF NOT EXISTS\] PARTITION partition_spec

            \[LOCATION 'loc1'\] partition_spec \[LOCATION 'loc2'\] ...;

     partiton_spec:

           : (partition_column = partition_column_value, partition_column = partition_colum_value, ...)

     alter table test add partition (dt='20160530') location '/test/20160530'

     -- RENAME 구문

     alter table table_name PARTITION partition_spec RENAME TO partition partition_spec;

     -- EXCHANGE 구문

     alter table tablen1 exchange partition (partition_spec) with table tablen2;

     ex) alter table tablen1 exchange partition (ct='1') with table tablen2;

          (table@ct=1 테이블이 없어야 하고, tablen1과 tablen2 구조가 같아야 함)

     -- DROP 구문

     alter table tablen1 drop \[if exists\] partition partition_spec\[, partition partition_spec, ...\]\[ignore protection\]\[purge\];

     -- LOAD 구문

     load data \[local\] inpath 'filepath' \[overwrite\] into table tablename 

          \[partition (partcolumn1=v1, partcolum2=v2 ...)\]

     -- INSERT 구문

     insert overwrite table tablename \[ partition (partcolumn1=v1, ...)\]

                                                                select ........  from tablename;

     insert into table tablename \[ partition (partcolumn=v1

                                                                select ........  from tablename;

     \* dynamic partition을 사용할때문 insert구문에서 partiotn 컬럼만 정의해서 사용

       set hive.exec.dynamic.partition = true;

       set hive.exec.dynamic.partition.mode = nonstrict;

 2) partitioning an external table

    파티션을 삭제할때 data file이 삭제 되지 않을것을 제외하고 managed랑 동일

       create external table customer

       (

           id      string,

           name string,

           sex    string,

           state  string

       ) partitoned by (country string);

       -- ALTER 구문

       alter table customer add partition(country='US') location '/user/hive/~~~'

       -- refresh to add new partition

       msck repair table test;

  3) Bucketing

     파티션키를 unique한 컬럼을 선택하면 파티션 개수가 많아져서 잘 동작하지 않는

     문제를 해결하기 위해 특정 개수만큼 지정할수 있도록 제공해 주는 기능 (hash)

     Bucket number = hash_function(bucketing_column) mod num_buckets

     set hive.enforce.bucketing=true (default : false)

     create \[external\] table \[db_name.\]tablename 

         \[(col_name datatype \[comment col_comment\], ...)\]

         clustered by (col_name datatype \[comment col_comment\], ...)

     into n buckets;

     \* clustered by 파티션키 정의

       create table customer_bucket

       (

           id      string,

           name string,

           sex    string,

           state  string

       ) clustered by (id) into 10 buckets;

       insert into   customer_bucket select \* from customer;

      \* bucket 방식에 파티션 테이블은 파티션 컬럼이 파티션 테이블에 포함 가능하며,

        load data는 사용할수 없으므로 insert 구문을 사용하면 됨.

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=26>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Hive](http://semode.tistory.com/category/NoSQL/Hive)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Hive 구성](http://semode.tistory.com/33)  (0) | 2016.06.13 |
| [Hive metastore](http://semode.tistory.com/32)  (0) | 2016.06.13 |
| [Hive 구성](http://semode.tistory.com/28)  (0) | 2016.06.10 |
| [Hive Data Types](http://semode.tistory.com/27)  (0) | 2016.06.09 |
| [Hive 파티션](http://semode.tistory.com/26)  (0) | 2016.06.09 |
| [Troubleshooting hive](http://semode.tistory.com/25)  (0) | 2016.06.08 |

1\. create table시 mysql key 에러

   1) 에러 내용 

      An exception was thrown while adding/validating classes) : Specified key was too long; max key length is 767 bytes 

   2) 해결 방안

     해당 에러는 hive에 meta 테이블 생성시 발생하는 오류로 기존 설치되어 있는

     mysql db에 charactset을 latin1으로 변경

     (제 경우는 utf-8로 설정하여 오류가 나는 경우였음)

     alter database meta_db_name character set lation1;

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=25>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Hive](http://semode.tistory.com/category/NoSQL/Hive)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Hive 구성](http://semode.tistory.com/33)  (0) | 2016.06.13 |
| [Hive metastore](http://semode.tistory.com/32)  (0) | 2016.06.13 |
| [Hive 구성](http://semode.tistory.com/28)  (0) | 2016.06.10 |
| [Hive Data Types](http://semode.tistory.com/27)  (0) | 2016.06.09 |
| [Hive 파티션](http://semode.tistory.com/26)  (0) | 2016.06.09 |
| [Troubleshooting hive](http://semode.tistory.com/25)  (0) | 2016.06.08 |

NAME
PASSWORD
HOMEPAGE

SECRET

1\. elasticsearch와 hadoop

![[]]

2\. elasticsearch와 hadoop 연결 방법

   elasticsearch와 hadoop간 데이터 교환을 위해서는 아래 2가지 방법으로 연동을 함.

   1) elasticsearch on yarn

hadoop yarn cluster 안에서 elasticsearch가 동작하도록 하는 방식으로 현재 

beta 환경이여서 사용시 주의가 필요함

\- elastic.co에서 elasticsearch-yarn 버전 다운로드

\- hadoop에서 아래와 같은 명령어 수행하여 elasticsearch 설치

  $ hadoop jar elasticsearch\-yarn\-<version\>.jar

No command specified Usage: \-download\-es : Downloads Elasticsearch.zip \-install : Installs/Provisions Elasticsearch\-YARN into HDFS \-install\-es : Installs/Provisions Elasticsearch into HDFS \-start : Starts provisioned Elasticsearch in YARN \-status : Reports status of Elasticsearch in YARN \-stop : Stops Elasticsearch in YARN \-help : Prints this help

  $ hadoop jar elasticsearch\-yarn\-<version\>.jar \-install\-es

$ hadoop jar elasticsearch\-yarn\-<version\>.jar \-install

$ hadoop dfs \-ls /apps/elasticsearch

\- yarn 기반하에 elasticseach 시작 및 종료

$ hadoop jar elasticsearch\-yarn\-<version\>.jar \-start containers\=2

 $ hadoop jar elasticsearch\-yarn\-<version\>.jar \-status

$ hadoop jar elasticsearch\-yarn\-<version\>.jar \-stop

   2) elasticsearch for apache hadoop

     기존 hadoop과 elasticsearch가 설치되어 있는 상태에서 연결 driver를 설정하여

     연동시키는 방법

     - java, elasticsearch, hadoop 상태 및 버전 check

       $ java \-version ==> 1.7_55 버전 이상

$ curl -XGET http://localhost:9200 ==> 1.x 버전 이상

$ hadoop version ==> 1.x 혹은 2.x

연동하는 방법은 여러가지(map/reduce, cascading, hive, pig, spark, storm등)

있으나 hive로 사용

$ hive --version ==> 0.10 이상

\- elastic.co에서 elasticsearch-hadoop 버전 다운로드

     - hive 설정파일에 다운로드 받은 jar 파일 위치(hadoop 파일시스템) 등록

       <property>

        <name>hive.aux.jars.path</name>

        <value>/lib/elasticsearch-hadoop.jar</value>

 </property>

     - hive 시작

       (metadata 저장공간으로 mysql을 사용하여 구성하는게 편함)

     - elasticsearch와 연결을 위한 external 테이블 생성

       create external table artists (...)

       stored by 'org.elasticsearch.hadoop.hive.EsStorageHandler'

       tableproperties('es.resource' = 'radio/artists', 'es.index.auto.create' = 'false')

       => radio : index,   artists : type

        \* 다른 옶션 : es.batch.size.bytes, es.batch.size.entries

3\. es-hadoop 동작 방식

![[B04791_06_04.jpg]]

3\. es-hadoop configuration 파라미터

   1) es.resource   (ex: es.resource=<index>/<type>)

      es.resource.read

      es.resource.write

   2) es.nodes    (ex: es.nodes=localhost)

   3) es.port      (ex: es.port=9200)

   4) es.query    (uri / query dsl / external resource)

   5) es.input.json (default : false)

   6) es.write.operation (document 존재할때 처리방안, index/create/update/upsert)

   7) es.update.script, es.update.script.lang

   8) es.update.script.params, es.update.script.params.json 

   9) es.batch.size.bytes (bulk api writing size, default: 1mb)

 10) es.batch.size.entries (maximum number of entries, default: 1000)

 11) es.batch.write.refresh (default: true)

 12) es.batch.write.retry.count (default: 3,  -값으면 무한정 수행)

 --- 13번부터 mapping 관련 config

 13) es.mapping.id (es.mapping.id=id  id를 es에 \_id에 맵핑)

 14) es.mapping.parent (default:none)

 15) es.mapping.version  (es에 \_version과 맵핑)

 16) es.mapping.version.type (internal/external/external_gt/external_gte/force)

 17) es.mapping.routing (es에 \_routing과 맵핑)

 18) es.mapping.ttl (es에 \_ttl과 맵핑)

 19) es.mapping.timestamp (es에 \_timestamp와 맵핑)

 20) es.mapping.date.rich (default : true)

 21) es.mapping.include  (comma로 분리된 field 기술, 해당 데이터만 사용)

 22) es.mapping.exclude (comma로 분리된 field 기술, 해당 데이터는 사용하지 않음)

 --- 23번부터 index 관련 config

 23) es.index.auto.create (default:yes, index가 없으면 자동으로 생성)

 24) es.index.read.missing.as.empty (default:no, index가 없으면 exception 발생)

 25) es.field.read.empty.as.null (default:yes, empty field를 null 처리할지)

 26) es.field.read.validate.persense (default:warn, ignore/warn/strict, missing field가 발견될때 대응)

 -- 27번부터 network 관련 config

 27) es.nodes.discovery (default:true, cluster내 다른 노드를 찾을지...)

 28) es.nodes.client.only (default:false, true일 경우 모든 요청을 client를 통해서)

 29) es.http.timeout (default:1m,  es와 http connection 타임아웃값 설정)

 30) es.http.retries (default:3, http fail시 retry 횟수)

 31) es.scroll.keepalive (default:10m, scroll query에 타임아웃값 설정)

 32) es.scroll.size (default:50, 각 scroll 요청시 return되는 document 수)

 33) es.action.heart.beat.lead (default: 15s)

 -- 34번부터 인증관련 config

 34) es.net.http.auth.user 

 35) es.net.http.auth.pass

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=24>

#### '[NoSQL](http://semode.tistory.com/category/NoSQL) > [Elasticsearch](http://semode.tistory.com/category/NoSQL/Elasticsearch)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [elasticsearch optimize api](http://semode.tistory.com/41)  (0) | 2016.06.15 |
| [elasticsearch warmers](http://semode.tistory.com/40)  (0) | 2016.06.15 |
| [elasticsearch cluster 상태확인](http://semode.tistory.com/38)  (0) | 2016.06.14 |
| [elasticsearch 구성](http://semode.tistory.com/31)  (0) | 2016.06.13 |
| [elasticsearch 사용법](http://semode.tistory.com/30)  (0) | 2016.06.10 |
| [es-hadoop](http://semode.tistory.com/24)  (0) | 2016.06.07 |

1\. Raspberry 

![[model-b-plus.png]]

기존에 비해

\- More GPIO : 40 pins

\- More USB : 4 USB 2.0 port

\- Micro SD 

\- Lower power consumption : reduced power consumption between 0.5 and 1w

\- Better audio

\- Neater from factor

2\. OS install

  - 적당한 SD 카드 준비(8GB ~ 64GB)

  - NOOBS 프로그램 다운로드 (https://www.raspberrypi.org/downloads/noobs/)

  - SD Formatter 프로그램으로 SD card 포맷 

    (https://www.sdcard.org/downloads/formatter_4/)

  - 다운로드 받은 NOOBS_vxx.zip 파일 풀고 해당 데이터를 SD card 로 복사

  - 키보드, 마우스, 모니터를 Raspberry에 연결

  - USB 파워 케이블 연결

  - Raspberry boot 하고 Raspbian 선택후 install

  - default login 계정으로 login ( pi/raspberry )

  - x window start (startx)

3\. ssh 설정

  - sshd 데몬이 가동중인지 체크 (ps aux | grep sshd)

  - sshd 데문이 없으면 아래와 같이 가동

    /etc/init.d/ssh start   

4\. Raspberry에 audoino ide 설치

  - apt-get install arduino

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=23>

#### '[RaspBerry PI](http://semode.tistory.com/category/RaspBerry%20PI)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Raspberry Pi 설정](http://semode.tistory.com/23)  (0) | 2016.06.07 |

1\. 아두이노 종류

|     |     |     |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Name | Processor | Operating/Input<br>Voltage | CPU Speed | Analog In/Out | Digital IO/PWM | EEPROM \[kB\] | SRAM \[kB\] | Flash \[kB\] | USB | UART |
| [101](https://www.arduino.cc/en/Main/ArduinoBoard101) | Intel® Curie | 3.3 V/ 7-12V | 32MHz | 6/0 | 14/4 | \-  | 24  | 196 | Regular | \-  |
| [Due](https://www.arduino.cc/en/Main/ArduinoBoardDue) | ATSAM3X8E | 3.3 V / 7-12 V | 84 MHz | 12/2 | 54/12 | \-  | 96  | 512 | 2 Micro | 4   |
| [Gemma](https://www.arduino.cc/en/Main/ArduinoGemma) | ATtiny85 | 3.3 V / 4-16 V | 8 MHz | 1/0 | 3/2 | 0.5 | 0.5 | 8   | Micro | 0   |
| [LilyPad](https://www.arduino.cc/en/Main/ArduinoBoardLilyPad) | ATmega168V<br>ATmega328P | 2.7-5.5 V /<br>2.7-5.5 V | 8MHz | 6/0 | 14/6 | 0.512 | 1   | 16  | \-  | \-  |
| [LilyPad SimpleSnap](https://www.arduino.cc/en/Main/ArduinoBoardLilyPadSimple) | ATmega328P | 2.7-5.5 V /<br>2.7-5.5 V | 8 MHz | 4/0 | 9/4 | 1   | 2   | 32  | \-  | \-  |
| [LilyPad USB](https://www.arduino.cc/en/Main/ArduinoBoardLilyPadUSB) | ATmega32U4 | 3.3 V / 3.8-5 V | 8 MHz | 4/0 | 9/4 | 1   | 2.5 | 32  | Micro | \-  |
| [Mega 2560](https://www.arduino.cc/en/Main/ArduinoBoardMega2560) | ATmega2560 | 5 V / 7-12 V | 16 MHz | 16/0 | 54/15 | 4   | 8   | 256 | Regular | 4   |
| [Mega ADK](https://www.arduino.cc/en/Main/ArduinoBoardMegaADK) | ATmega2560 | 5 V / 7-12 V | 16 MHz | 16/0 | 54/15 | 4   | 8   | 256 | Regular | 4   |
| [Micro](https://www.arduino.cc/en/Main/ArduinoBoardMicro) | ATmega32U4 | 5 V / 7-12 V | 16 MHz | 12/0 | 20/7 | 1   | 2.5 | 32  | Micro | 1   |
| [MKR1000](https://www.arduino.cc/en/Main/ArduinoMKR1000) | SAMD21 Cortex-M0+ | 3.3 V/ 5V | 48MHz | 7/1 | 8/4 | \-  | 32  | 256 | Micro | 1   |
| [Nano](https://www.arduino.cc/en/Main/ArduinoBoardNano) | ATmega168<br>ATmega328P | 5 V / 7-9 V | 16 MHz | 8/0 | 14/6 | 0.512<br>1 | 1<br>2 | 16<br>32 | Mini | 1   |
| [Pro](https://www.arduino.cc/en/Main/ArduinoBoardPro) | ATmega168 <br>ATmega328P | 3.3 V / 3.35-12 V<br>5 V / 5-12 V | 8 MHz <br>16 MHz | 6/0 | 14/6 | 0.512 <br>1 | 1 <br>2 | 16 <br>32 | \-  | 1   |
| [Pro Mini](https://www.arduino.cc/en/Main/ArduinoBoardProMini) | ATmega328P | 3.3 V / 3.35-12 V<br>5 V / 5-12 V | 8 MHz <br>16 MHz | 6/0 | 14/6 | 1   | 1   | 32  | \-  | 1   |
| [Uno](https://www.arduino.cc/en/Main/ArduinoBoardUno) | ATmega328P | 5 V / 7-12 V | 16 MHz | 6/0 | 14/6 | 1   | 2   | 32  | Regular | 1   |
| [Yùn](https://www.arduino.cc/en/Main/ArduinoBoardYun) | ATmega32U4<br>AR9331 Linux | 5 V | 16 MHz<br>400MHz | 12/0 | 20/7 | 1   | 2.5<br>16MB | 32<br>64MB | Micro | 1   |
| [Zero](https://www.arduino.cc/en/Main/ArduinoBoardZero) | ATSAMD21G18 | 3.3 V / 7-12 V | 48 MHz | 6/1 | 14/10 | \-  | 32  | 256 | 2 Micro | 2   |

2\. 아두이노 Uno 

![[9207_01_01.jpg]]

3\. IoT 용 Cooking Hacks

![[9207_01_02.jpg]]

 [http://www.cooking-hacks.com](http://www.cooking-hacks.com/)

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=22>

#### '[아두이노](http://semode.tistory.com/category/%EC%95%84%EB%91%90%EC%9D%B4%EB%85%B8)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [아두이노 종류](http://semode.tistory.com/22)  (0) | 2016.06.06 |
| [아두이노](http://semode.tistory.com/21)  (1) | 2016.05.30 |

1\. 아두이노 

   마이크로컨트롤러를 포함하여 여러가지 전자 부품을 가지고 있는 초소형 미니 

   컴퓨터입니다.

![[800px-ArduinoUno.jpg]]

출처 : http://commons.wikimedia.org/wiki/File:ArduinoUno.jpg

2\. 아두이노 동작원리

프로그램 작성 --> 컴파일 --> 아두이노로 업로딩 --> 동작

프로그램 작성 : 아두이노 IDE (C기반), http://arduino.cc/

3\. 기본 프로그램 예제

1) LED 켜기

![[2378CA4E574C0687329F86.png|403]]

  아두이노 5V전원과 저항(220옴) 및 LED 연결하여 LED 불켜기 

   (5V : +  Ground : -, LED는 다리가 긴쪽이 +)

99\. 저항에 대한 이해

1) 저항이 필요한 이유

LED(발광 다이오드)가 빛나기 위해서는 2V에 전압이 필요하며, 건전지 1개는 전압이

너무 낮고, 건전지 2개는 전압이 너무 높아, 저항으로 적절한 전류 흐름을 제어하여

전자 기기가 동작하도록 도와 주는 역할을 합니다.

![[image_gallery.gif]]          ![[image_gallery 1.gif]]

2) 저항에 대한 기본 내용 및 공식

전기 공식 : V = I X R (V : 전압, I : 전류, R : 저항)

|     |     |     |     |
| --- | --- | --- | --- |
| 부품종류 | 회로 기호 | 알파벳 약호 | 단위  |
| 저항  | ![[re01_xxk.gif\|51x37]] | R   | Ω (ohm) |

![[re01_vir.gif]]

저항에 전류가 흐르면 전압이 감소하며, 전압의 크기만큼 저항은 전략을 소모한다. 

계산식은

![[re01_wvi.gif]]

저항이 동작하는 데에도 소비전력이 필요하며, 이 소비전력에 맞춰 전압을 가하면 됩니다.

아래는 직렬저항과 병렬저항을 나타내며, 직렬 저항일 경우 저항기가 많을수록 저항이

커지며, 병렬저항일 경우 저항기가 많을 수록 합성 저항이 작업집니다.

![[image_gallery 2.gif]]          

2) 대표적인 저항

대표적인 저항은 탄소피막 저항기로 탄소분말을 피막 형태로 입힌 후 나선형으로 홈을 파서 저항 값을 조절

![[03_pic01.jpg.gif]]     

![[03_pic02.jpg.gif]]

 저항값은 아래표를 이용하여 왼쪽에서 오른쪽으로 읽음

![[re04_box.gif]]

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=21>

#### '[아두이노](http://semode.tistory.com/category/%EC%95%84%EB%91%90%EC%9D%B4%EB%85%B8)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [아두이노 종류](http://semode.tistory.com/22)  (0) | 2016.06.06 |
| [아두이노](http://semode.tistory.com/21)  (1) | 2016.05.30 |

1\. 숫자형

|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |     
| Data Type | Storage Used (Bytes) | Min. Signed | Max. Signed | Min. Unsigned | Max. Unsigned |
| TINYINT | 1   | \-128 127 | 127 | 0   | 255 |
| SMALLINT | 2   | \-32,768 | 32,767 | 0   | 65,535 |
| MEDIUMINT | 3   | \-8,388,608 | 8,388,607 | 0   | 6,777,215 |
| INTEGER | 4   | \-2,147,483,648 | 2,147,483,647 | 0   | 4,294,967,295 |
| BIGINT | 8   | \-9,223,372, | 9,223,372, | 0   | 18,446,744, |
| 036,854,775, | 036,854,775, | 073,709,551, |
| 808 | 807 | 615 |

2\. 문자형 타입

|     |     |     |
| --- | --- | --- |  
| Data Type | Storage Used (Bytes) | Maximum |
| CHAR(m) | m × maximum-size character in the character set | 255 chars |
| VARCHAR(m) | up to 2 bytes + m × maximum-size character in the character set | 65,535 chars |
| TEXT | size of string in bytes + 2 | 65,535 chars |
| TINYTEXT | size of string in bytes + 1 | 255 chars |
| MEDIUMTEXT | size of string in bytes + 3 | 16,777,215 chars |
| LONGTEXT | size of string in bytes + 4 | 4,294,967,295 chars |
| BINARY(m) | m   | 255 bytes |
| VARBINARY(m) | up to 2 bytes + m | 65,535 bytes |
| BLOB | size of string in bytes + 2 | 65,535 bytes |
| TINYBLOB | size of string in bytes + 1 | 255 bytes |
| MEDIUMBLOB | size of string in bytes + 3 | 16,777,215 bytes |
| LONGBLOB | size of string in bytes + 4 | 4,294,967,295 bytes |
| ENUM | up to 2 bytes | 65,535 values |
| SET | up to 8 bytes | 64 members |

3\. Date 타입

|     |     |     |     |
| --- | --- | --- | --- |   
| Data Type | Storage Used (Bytes) | Minimum | Maximum |
| DATETIME | 8   | 1000-01-01 00:00:00 | 9999-12-31 23:59 |
| TIMESTAMP | 4   | 1970-01-01 00:00:01 UTC | 2038-01-19 03:14:07 UTC |
| DATE | 3   | 1000-01-01 | 9999-12-31 |
| TIME | 3   | \-838:59:59 | 838:59:59 |
| YEAR | 1   | 1901 | 2155 |

4\. 스토리지엔진별 지원내역

|     |     |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | 
| Feature | InnoDB | MyISAM | Archive | Blackhole | CSV | Federated | Merge | Memory | NDB |
| Storage limit | 64TB | 256TB | No Limit | N/A | File system | N/A | No Limit | RAM | 384EB |
| ACID | Yes | No  | No  | No  | No  | ?   | No  | No  | Yes |
| Foreign keys enforced | Yes | No  | No  | No  | No  | ?   | No  | No  | Yes |
| Indexes | Yes | Yes | No  | N/A | No  | No  | Yes | Yes | Yes |
| Concurrent inserts | Yes | Yes | Yes | Yes | Yes | ?   | Yes | No  | Yes |
| UNIQUE enforced | Yes | Yes | No  | No  | No  | ?   | No  | Yes | Yes |
| Fulltext search | Yes | Yes | No  | N/A | No  | ?   | No  | No  | No  |
| Lock level | Row | Table | Table | Table | Table | ?   | Table | Table | Row |
| Transactions | Yes | No  | No  | No  | No  | ?   | No  | No  | Yes |
| Spatial data types | Yes | Yes | Yes | Yes | No  | ?   | No  | No  | Yes |
| Encryption | Yes | Yes | Yes | N/A | Yes | Yes | Yes | Yes | Yes |
| Replication | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Clustering | No  | No  | No  | No  | No  | No  | No  | No  | Yes |

5\. 데이터 사용예제

CREATE TABLE employee (

    employee_id INTEGER UNSIGNED NOT NULL AUTO_INCREMENT,

    last_name VARCHAR(30) NOT NULL,

    first_name VARCHAR(30) NOT NULL,

    email VARCHAR(100) NOT NULL,

    hire_date DATE NOT NULL,

    notes MEDIUMTEXT,

    PRIMARY KEY (employee_id),

    INDEX (last_name),

    UNIQUE (email)

)

ENGINE=InnoDB;

CREATE TABLE address (

    employee_id INTEGER UNSIGNED NOT NULL,

    address VARCHAR(50) NOT NULL,

    city VARCHAR(30) NOT NULL,

    state CHAR(2) NOT NULL,

    postcode CHAR(5) NOT NULL,

    FOREIGN KEY (employee_id)

        REFERENCES employee (employee_id)

)

ENGINE=InnoDB;

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=20>

#### '[RDB](http://semode.tistory.com/category/RDB) > [MySQL](http://semode.tistory.com/category/RDB/MySQL)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [mysql5.7 install](http://semode.tistory.com/74)  (0) | 2016.10.29 |
| [Performance 설정](http://semode.tistory.com/59)  (0) | 2016.08.10 |
| [mysql status중 handler](http://semode.tistory.com/58)  (0) | 2016.08.10 |
| [mysql 기본 데이터 타입](http://semode.tistory.com/20)  (0) | 2016.05.28 |
| [maridb mysql install 및 documentation](http://semode.tistory.com/19)  (0) | 2016.05.27 |

1\. binary 다운로드 

   https://downloads.mariadb.org/

   2016년 5월 기준

   1) maridb 10.1 Series : current stable (GA), mysql 5.6 & 5.7 features 반영

      - Galera : multi-master 지원 및 2개 새로운 테이블 

                    (wsrep_membership과 wsrep_status)

      - Encryption : table, tablespace, log encryption

      - page compression : innodb/xtradb page compression

                                  funsionIO용 page compression 

      - replication : optimistic mode for parallel replication, filter, trigger etc

      - roles, optimization, gis, xtradb/innodb

   2) maridb 10.2 Series : current development release 

   3) maridb 10.0 Series : stable release, mysql 5.5 base로 mysql 5.6 일부 features

   4) maridb galera cluster 5.5 Series : galera + maridb 5.5

   5) maridb galera cluster 10.0 Series : galera + maridb 10.0

2\. binary 설치

   1) 1에서 받은 binary 파일을 mysql 서버에 copy

   2) mysql directory 생성 (root로 생성)

      mkdir /usr/local/mysql

   3) mysql 계정 생성 (linux 기준)

      groupadd mysql

      useradd -g mysql -d /usr/local/mysql -s /bin/bash -m mysql

   4) 1)에서 copy한 설치 파일을 mysql 홈 디렉토리에 unzip

   5) /etc/my.cnf 파일 생성

      설치 디렉토리밑에 support-files 디렉토리에 db 사이징에 맞게  my.cnf를 제공함

      으로 해당 파일중 1개를 선택하여 /etc/my.cnf로 copy

      ------------------------       아래는 예제     ----------------------------------------

      port      = 3306

socket    = /tmp/mysql.sock

skip-external-locking

skip-name-resolve

datadir = /usr/local/mysql/data

user = mysql

init_connect = "SET NAMES utf8"

init_connect = "SET CHARACTER SET utf8"

      character-set-server = utf8

      lower_case_table_names = 1

      transaction-isolation = READ-COMMITTED

      key_buffer_size = 256M

      max_allowed_packet = 1M

      table_open_cache = 256

      sort_buffer_size = 1M

      read_buffer_size = 1M

      read_rnd_buffer_size = 4M

      myisam_sort_buffer_size = 64M

      thread_cache_size = 8

      query_cache_size = 16M

      thread_concurrency = 8

      performance_schema = ON

      tmpdir = /usr/local/mysql/tmp

      log-bin = /usr/local/mysql/binlog/mysql-bin

      binlog_format = mixed

      server-id = 1

      innodb_data_home_dir = /usr/local/mysql/data

      innodb_data_file_path = ibdata1:10M:autoextend

      innodb_log_group_home_dir = /usr/local/mysql/data/innodb_log

      innodb_buffer_pool_size = 1G

      innodb_additional_mem_pool_size = 100M

      innodb_log_file_size = 256M

      innodb_log_files_in_group = 3

      innodb_log_buffer_size = 8M

      innodb_flush_log_at_trx_commit = 1

      innodb_lock_wait_timeout = 50

      innodb_file_per_table = on

      innodb_file_format = Barracuda

      innodb_file_format_max = Barracuda

      symbolic-links= 0

  6) mysql db 설치

     1)  scripts/mysql_install_db --user=mysql 실행

         mysql과 기타 system 파일, db 생성 및 설치

     2)  mysql start 

         - support-files/mysql.server start 또는 mysqld_safe --datadir='/usr/local/mysql/ata'

     3) mysql root 패스워드 설정

         - mysqladmin -u root password 'xxxxxx' or

           mysqladmin -u root -h localhost password 'xxxxxxx'

     4) 기본적인 보안 셋팅

         mysql_secure_installation 수행후 설정

3\. maridb 기본 설명문서

   https://mariadb.com/kb/en/mariadb/documentation/

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=19>

#### '[RDB](http://semode.tistory.com/category/RDB) > [MySQL](http://semode.tistory.com/category/RDB/MySQL)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [mysql5.7 install](http://semode.tistory.com/74)  (0) | 2016.10.29 |
| [Performance 설정](http://semode.tistory.com/59)  (0) | 2016.08.10 |
| [mysql status중 handler](http://semode.tistory.com/58)  (0) | 2016.08.10 |
| [mysql 기본 데이터 타입](http://semode.tistory.com/20)  (0) | 2016.05.28 |
| [maridb mysql install 및 documentation](http://semode.tistory.com/19)  (0) | 2016.05.27 |

어떤것을 진행하든 release note는 반드시 읽고 수행하여야 함

1\. Minor release

   9.4.0 -> 9.4.1과 같이 minor 버전이 upgrade일 경우 standby 서버에 해당 테스트 작업을

   진행후 master 서버에 최종 반영

   - minor upgrade는 minor release에 나온 절차 및 command 형태로 수행

2\. Major release

  9.4->9.5로 변경하는 것처럼 major upgrade일 경우 pg_upgrade로 upgrade 수행

  - 해당 DB에 대한 전체 copy 또는 standby 서버등을 사용하여 새로운 버전 postgresql을

    설치후 DB shut down, pg_upgrade 실행하여 upgrade 체크 수행

  - system-wide analyze 수행

    \* 작업전 production db에 대한 백업은 반드시 수행해야 함.

3\. Major upgrades online

  upgrade시 최소한 다운타임을 가지기 위해 replication tool을 활용하여 upgrade 실시

  1) 새로운 시스템에 new release 소프트웨어 설치 및 구성

  2) primary에서 백업 진행후 test system으로 옮겨서 복구

  3) 모든 테스트가 끝나면 

    - PSR 또는 LSR로 기존 시스템과 replication 구성후 서비스를 switch over

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=18>

#### '[RDB](http://semode.tistory.com/category/RDB) > [PostreSQL](http://semode.tistory.com/category/RDB/PostreSQL)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Postgresql 버전 Upgrades](http://semode.tistory.com/18)  (0) | 2016.04.01 |
| [Postgresql 백업 및 복구](http://semode.tistory.com/17)  (0) | 2016.03.31 |
| [테이블 파티션](http://semode.tistory.com/16)  (0) | 2016.03.25 |
| [postgresql 실행계획](http://semode.tistory.com/15)  (0) | 2016.03.25 |
| [PostgreSQL 보안](http://semode.tistory.com/14)  (0) | 2016.03.22 |
| [postgresql index type](http://semode.tistory.com/13)  (0) | 2016.03.17 |

1\. recovery  설정

  checkpoint_segments = 10000               -- 16M base

  checkpoint_timeout = 3600

  pg_xlog space 계산 : 3 X 16MB X cheack_segments

2\. 백업 종류 및 방식

|     |     |     |     |
| --- | --- | --- | --- |   
|     | SQL dump to an archive file: pg_dump -F c | SQL dump to a script file: pg_dump -F p orpg_dumpall | Filesystem backup using pg_start_backup |
| Backup type | Logical | Logical | Physical |
| Recover to point in time? | No  | No  | Yes |
| Back up all databases? | One at a time | Yes (pg_dumpall) | Yes |
| All databases backed up at same time? | No  | No  | Yes |
| Selective backup | Yes | Yes | No (see note 3) |
| Incremental backup | No  | No  | Possible (see note 4) |
| Selective restore | Yes | Possible (see note 1) | No (see note 5) |
| DROP TABLErecovery | Yes | Yes | Possible (see note 6) |
| DROP TABLESPACErecovery | Possible (see note 2) | Possible (see note 6) | Possible (see note 6) |
| Compressed backup files | Yes | Yes | Yes |
| Backup in multiple files | No  | No  | Yes |
| Parallel backup possible? | No  | No  | Yes |
| Parallel restore possible? | Yes | No  | Yes |
| Restore to later release? | Yes | Yes | No  |
| Standalone backup | Yes | Yes | Yes (see note 7) |
| Allows DDL during backup | No  | No  | Yes |

3\. Hot logical backup of one database

  pg_dump는 one databases에 대해 parallel로 백업 가능 (snapshot export 특징 사용)

  pg_dump -F c > dumpfile

  pg_dump -F c -f dumpfile

  pg_dump -j 8 -F c     -- parallel 8로 백업수행

  pg_restore --schema-only -v dumpfile | head | grep Started ( start time 확인)

  pg_restore -j 8  -- parallel 8로 복구 수행

4\. Hot logical backup of all databases

  전체를 받는 script를 작성해주나, database 1개씩 백업을 수해하며, 복구시 순차적으로 

  복구해야 해서, pg_dump를 사용하여 여러개 db를 동시에 백업 받는 방식이 나음

  pg_dumpall -g

5\. Hot logical backup of all tables in db

  1) object가 포함된 db 확인

     select datname from pg_database where oid in (select 

     pg_tablespace_database(ts.oid) from pg_tablespace ts where spcname = 'test')

  2) DB와 테이블스페이스 이름으로 export table 추출

  SELECT 'pg_dump '

|| array_to_string(

     array_agg('-t ' || n.nspname || '.' || t.relname)

   , ' ')

|| ' -F c ' || :'DBNAME'

|| ' > dumpfile\_' || :'DBNAME' -- name of the output file

FROM pg_class t

JOIN pg_tablespace ts

  ON ts.oid = t.reltablespace

JOIN pg_namespace n

  ON n.oid = t.relnamespace

WHERE ts.spcname = :'TSNAME'

  AND t.relkind = 'r';   

  3) 위에 sql로 pg_dump script 생성

     psql -Aqt -v TSNAME=myt -f myt.sql mytdb > mytdb.sql

     ./mytdb.sql

6\. object meta 정보 백업

   pg_dumpall  --schema-only > alldbdump.sql  -- 전체 schema with all objects

  pg_dumpall --roles-only > role.sql              -- role

  pg_dumpall --tablespaces-only > tabsp.sql    -- tablespace

  pg_dumpall --global-only > global.sql           -- role and tablespaces

7\. hot physical database backup

  1) archive directory 생성

    mkdir  pgdata/archive_dest

    mkdir  pgdata/archive_dest/active

  2) postgresql.conf에 파라미터 설정

   archive_mode = on

   archive_command = 'test ! ../pgdata/archive_dest/active || 

   cp -i %p ../pgdata/archive_dest/%f'

   (active 디렉토리가 없으면 명령 실행 안됨)

   wal_level = archive

   => server restart 

 3)  backup

    psql -c "select pg_start_backup('test')"

 4)  base backup store

    tar -cv --exclude="pg_xlog/\*"  \\-f  ../pgdata/backup.tar  ../pgdata

 5) stop backup

    psql -c "select pg_stop_backup(), current_timestamp"

 6) stop archiving...

    rm ../pgdata/archive_dest/active   

 7) achive 파일 backup.tar 포함

    tar -rf  ../pgdata/backup.tar ../pgdata/archive_dest 

 8)  복구를 위해 recovery.conf 파일 생성 및 tar 포함

     restore_command = 'cp archive/%f %p'

     recovery_end_command = 'rm -R archive_dest'

    tar -rf ../pgdata/backup.tar  recovery.conf

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=17>

#### '[RDB](http://semode.tistory.com/category/RDB) > [PostreSQL](http://semode.tistory.com/category/RDB/PostreSQL)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Postgresql 버전 Upgrades](http://semode.tistory.com/18)  (0) | 2016.04.01 |
| [Postgresql 백업 및 복구](http://semode.tistory.com/17)  (0) | 2016.03.31 |
| [테이블 파티션](http://semode.tistory.com/16)  (0) | 2016.03.25 |
| [postgresql 실행계획](http://semode.tistory.com/15)  (0) | 2016.03.25 |
| [PostgreSQL 보안](http://semode.tistory.com/14)  (0) | 2016.03.22 |
| [postgresql index type](http://semode.tistory.com/13)  (0) | 2016.03.17 |

1\. 테이블 파티션의 종류

   - Vertical table partitoning 

   - Horizontal table partitioning 

2\. 테이블 파티션 구성 방법

   1) proxy 역할을 할 parent table 생성

CREATE TABLE log (

  log_id SERIAL PRIMARY KEY,

  log_information JSONB,

  log_type CHAR(1) 

);

   2) 데이터를 저장할 child tables 생성

CREATE TABLE log_u ( CHECK ( log_type = 'u') ) INHERITS (log);

CREATE TABLE log_i ( CHECK ( log_type = 'i') ) INHERITS (log);

CREATE TABLE log_d ( CHECK ( log_type = 'd') ) INHERITS (log);

   3) 파티션 기준에 따라 child tables에 데이터 저장하는 trigger 및 rule 생성

CREATE OR REPLACE FUNCTION log_insert() RETURNS TRIGGER AS $$

BEGIN

    IF ( NEW.log_type = 'u' ) THEN

        INSERT INTO log_u VALUES (NEW.\*);

    ELSIF ( NEW.log_type = 'i' ) THEN

        INSERT INTO log_i VALUES (NEW.\*);

     ELSIF ( NEW.log_type = 'd' ) THEN

        INSERT INTO log_d VALUES (NEW.\*);

    ELSE

        RAISE EXCEPTION 'Unknown log type';

    END IF;

    RETURN NULL;

END;

$$ LANGUAGE plpgsql;

CREATE TRIGGER log_insert

    BEFORE INSERT ON log

    FOR EACH ROW EXECUTE PROCEDURE log_insert();

INSERT INTO log (log_information, log_type) VALUES ('{"query": "SELECT 1", "user":"x" }', 'i');

INSERT INTO  log (log_information, log_type) VALUES ('{"query": "UPDATE ...", "user":"x" }', 'u');

   4) child tables에 check constraints 생성

   5) 실행계획 확인

      EXPLAIN SELECT \* FROM log WHERE log_type='i';

                          QUERY PLAN

\------------------------------------------------------------

 Append  (cost=0.00..1.01 rows=2 width=44)

   ->  Seq Scan on **log**  (cost=0.00..0.00 rows=1 width=44)

         Filter: (log_type = 'i'::bpchar)

   ->  Seq Scan on **log_i**  (cost=0.00..1.01 rows=1 width=45)

         Filter: (log_type = 'i'::bpchar)

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=16>

#### '[RDB](http://semode.tistory.com/category/RDB) > [PostreSQL](http://semode.tistory.com/category/RDB/PostreSQL)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Postgresql 버전 Upgrades](http://semode.tistory.com/18)  (0) | 2016.04.01 |
| [Postgresql 백업 및 복구](http://semode.tistory.com/17)  (0) | 2016.03.31 |
| [테이블 파티션](http://semode.tistory.com/16)  (0) | 2016.03.25 |
| [postgresql 실행계획](http://semode.tistory.com/15)  (0) | 2016.03.25 |
| [PostgreSQL 보안](http://semode.tistory.com/14)  (0) | 2016.03.22 |
| [postgresql index type](http://semode.tistory.com/13)  (0) | 2016.03.17 |

1\. 실행계획 명령어

EXPLAIN \[ ( option \[, ...\] ) \] statement

EXPLAIN \[ ANALYZE \] \[ VERBOSE \] statement

where option can be one of:

    ANALYZE \[ boolean \]

    VERBOSE \[ boolean \]

    COSTS \[ boolean \]

    BUFFERS \[ boolean \]

    TIMING \[ boolean \]

    FORMAT { TEXT | XML | JSON | YAML }:EXPLAIN \[ ( option \[, ...\] ) \] statement

ANALYZE TEST  ;                    -- 통계정보 UPDATE  

    ALTER TABLE ... ALTER COLUMN ...SET STATISTICS

EXPLAIN SELECT \* FROM TEST ;   -- 실행계획 확인

\-- cost 비용 계산

SELECT relpages\*current_setting('seq_page_cost')::numeric + reltuples\*current_setting('cpu_tuple_cost')::numeric as cost

FROM pg_class

WHERE relname='test_explain_1';

\-- 정확한 통계 정보 표시

EXPLAIN (ANALYZE) SELECT \* FROM test_explain_1 WHERE id >= 10 and id < 20;

EXPLAIN SELECT \* FROM test_explain_1 a JOIN test_explain_1 b ON (a.id = b.id) WHERE a.id < 100;

\-- 통계 및 buffer 정보 표시

EXPLAIN (ANALYZE, BUFFERS) SELECT \* FROM test_explain_1 WHERE id >= 10 and id < 20;

2\. 실행계획 테스트

CREATE OR REPLACE FUNCTION generate_random_text ( int  ) RETURNS TEXT AS

$$

SELECT string_agg(substr('0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ', trunc(random() \* 62)::integer + 1, 1), '')  FROM  generate_series(1, $1)

$$

LANGUAGE SQL;

CREATE TABLE login as SELECT n, generate_random_text(8) as login_name  FROM generate_series(1, 1000) as foo(n);

CREATE INDEX ON login(login_name);

VACUUM ANALYZE login;

EXPLAIN SELECT \* FROM login WHERE login_name = 'jxaG6gjJ';

Index Scan using login_login_name_idx on login  (cost=0.28..8.29 rows=1 width=13)

  Index Cond: (login_name = 'jxaG6gjJ'::text)  

EXPLAIN SELECT \* FROM login WHERE login_name = lower('jxaG6gjJ');

Index Scan using login_login_name_idx on login  (cost=0.28..8.29 rows=1 width=13)

  Index Cond: (login_name = 'jxag6gjj'::text)

\-- login_name에 function을 사용했기 때문에 seq scan 발생

EXPLAIN SELECT \* FROM login WHERE lower(login_name) = lower('jxaG6gjJ');

"Seq Scan on login  (cost=0.00..21.00 rows=5 width=13)"

"  Filter: (lower(login_name) = 'jxag6gjj'::text)"

\-- function base 인덱스 생성후 실행계획 확인

CREATE INDEX ON login(lower(login_name));

EXPLAIN SELECT \* FROM login WHERE lower(login_name) = lower('jxaG6gjJ');

Index Scan using login_lower_idx on login  (cost=0.28..8.29 rows=1 width=13)"

  Index Cond: (lower(login_name) = 'jxag6gjj'::text)

CREATE INDEX on test_explain_1 (name text_pattern_ops);

<http://semode.tistory.com/toolbar/popup/abuseReport/?entryId=15>

#### '[RDB](http://semode.tistory.com/category/RDB) > [PostreSQL](http://semode.tistory.com/category/RDB/PostreSQL)' 카테고리의 다른 글

|     |     |
| --- | --- |
| [Postgresql 백업 및 복구](http://semode.tistory.com/17)  (0) | 2016.03.31 |
| [테이블 파티션](http://semode.tistory.com/16)  (0) | 2016.03.25 |
| [postgresql 실행계획](http://semode.tistory.com/15)  (0) | 2016.03.25 |
| [PostgreSQL 보안](http://semode.tistory.com/14)  (0) | 2016.03.22 |
| [postgresql index type](http://semode.tistory.com/13)  (0) | 2016.03.17 |
| [PostgreSQL objects](http://semode.tistory.com/12)  (0) | 2016.03.16 |
