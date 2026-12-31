---
source: https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=149820170&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F
---
**[Database](https://m.blog.naver.com/PostList.nhn?blogId=bluebriz&categoryNo=3&logCode=0&categoryName=Database)**

### \[Altibase\] Altibase 설치

[![[coffee.jpg|35x35]]](https://m.blog.naver.com/PostList.nhn?blogId=bluebriz)
[**zing**](https://m.blog.naver.com/PostList.nhn?blogId=bluebriz)

2012\. 2. 3. 3:32

[이웃추가](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=149820170&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)

![[thumb_blank.png|81x115]]

**ALTIBASE HDB 완벽가이드**

작가
권순용, 윤경익|이지웅|이가혜|권선민
출판
북스홀릭
발매
2011.10.12

[리뷰보기zz](http://book.naver.com/bookdb/book_detail.php?bid=6761434)
﻿﻿

'ALTIBASE HDB 완벽가이드' 책을 받고 설치를 해봤다.

 

**1\. ﻿ 설치파일 다운로드 및 라이센스 획득**

  1) ATC(Altibase Techinical Center)에 접속하여, 내 OS에 맞는 설치파일을 다운받는다. ![[1_download(1).jpg|743x291]]

atc([http://atc.altibase.com)에](http://atc.altibase.xn--com%29-uw20a/) 로그인 후, '다운로드' 클릭

![[1_download(2).jpg|644x636]]

내 OS(HP-UX PARISC 11.11 64bit)에 맞는 설치파일을 클릭하여 다운로드

  2) '라이센스 신청' 클릭

![[2_license(1).jpg|743x418]]

ATC에서 설치파일을 다운로드 받았기 때문에 2번째 메뉴인 'MY DOWNLOAD'를 눌렀지만, 어쩐일인지 라이센스 신청 버튼이 활성화되지 않아 그냥 '일반 라이센스 신청'을 진행했다.

![[2_license(2).jpg|636x549]]

여러 정보들을 입력한 후 '신청' 버튼을 클릭한다.

※ HP-UX(PARISC)에서 'Host ID'는 uname 명령어로 알아낼 수 있다.

$ uname -a

HP-UX vms02 B.11.11 U 9000/800 2902791965 unlimited-user license

$ uname -i

2902791965

라이센스 신청이 완료되면, 기재한 e-mail로 라이센스 파일이 들어온다.

**2\. 서버 설정**

  1) 계정 생성 : 'altibase' 계정을 생성했다.

  2) 환경변수 설정

.profile 파일에 ALTIBASE_HOME, PATH, LD_LIBRARY_PATH 환경변수를 등록한다.

export ALTIBASE_HOME=$HOME/altibase_home

export PATH=$ALTIBASE_HOME/bin:$PATH

export LD_LIBRARY_PATH=$ALTIBASE_HOME/lib:$LD_LIBRARY_PATH

※ 저장, 종료 후 .profile 파일 reload

$ . .profile 

  3) 설치파일/라이센스파일 업로드

라이센스 파일은 $ALTIBASE_HOME/conf 디렉토리에 갖다 놓는다.

**3\. 설치 시작**

  1) 설치파일 실행

ftp 로 받은 설치파일이 실행권한을 부여한다.

$ chmod +x altibase-server-5.5.1.2-HPUX-PARISC-64bit-patch_0_0_2_5.run 

  2) 설치 디렉토리 설정

$ altibase-server-5.5.1.2-HPUX-PARISC-64bit-patch_0_0_2_5.run 

\----------------------------------------------------------------------------

Welcome to the ALTIBASE HDB Server Patch 5.5.1.2.5 Setup Wizard.

\----------------------------------------------------------------------------

Installation Directory

Please specify the installation directory for ALTIBASE HDB Server Patch 

5.5.1.2.5

Installation Directory \[/home/altibase/altibase_home\]: 

\[기본위치\]대로 설치했다.

  3) install type 설정

Please select the installation type.

Install type

\[1\] Patch package: patch package install

\[2\] Full package: full package install

Please choose an option \[1\] : 2

※ 책의 설치과정에는 linux 의 예가 나와있는데, HP-UX의 설치 순서와는 차이가 있었다. (install type 설정 부분은 나와있지도 않았다)

'2' Full package 설치 선택

  4) system environment(kernel parameters) 설정 확인

Pre-Installation requirements for ALTIBASE HDB

It is first, necessary to set your system environment to ensure that ALTIBASE 

HDB will run properly. 

...

\================ HP UX ================

\[ Recommended Kernel Parameter Values \] 

shmmax = 2147483648

shmmni = 500 

shmseg = 200 

semmap = 1001

semmni = 1000

semmns = 4096

semmnu = 1000

semume = 1000

...

\[ How to modify kernel parameter values \] 

/usr/sbin/kmtune -s shmmax=2147483648

/usr/sbin/kmtune -s shmmni=500 

/usr/sbin/kmtune -s shmseg=200

...

These values must be set in order for the ALTIBASE HDB to operate properly.

They must be set such that they are suitable for the system configuration.

\=======================================

Press \[Enter\] to continue :  

HP-UX에서의 kernel parameter 권장사항 값들을 나열하고, 변경하는 방법/이유까지 설명해준다.

실제로 내 서버의 kernel configuration에 설정되어 있는 값과는 차이가 있었으나, 최대 2G짜리 시험용 DB를 설치하는 것이기에 그대로 설치를 진행했다.

  5) Altibase property 설정(step 1 : Basic Database Operation Properties)

ALTIBASE HDB Property Settings

Step 1: Basic Database Operation Properties

Database name \[mydb\]: zingdb

ALTIBASE HDB connection port number (1024-65535)      \[20300\]: 

Maximum size of memory database

\-MIN value:16M (K,M,G)      \[2G\]: 

Buffer area size for caching disk-based database pages

\-MIN value:1M (K,M,G)      \[128M\]: 

Do you want to create a database after the installation is complete?

\[1\] YES

\[2\] NO

Please choose an option \[1\] : ALTIBASE HDB Property Settings

\- Database name : 'zingdb'로 설정

\- 기본 포트 : 20300 선택

\- Database max memory size : 2G로 설정

\- disk 기반 DB 페이지의 캐쉬를 위한 버퍼영역 크기 : 128M로 설정

  6) Altibase property 설정(step 2 : Database Creation Properties)

ALTIBASE HDB Property Settings

Step 2: Database Creation Properties

Initialization database size

\-4M~2G (K,M,G)      \[10M\]: 1G

Database archive logging mode 

\[1\] NoArchivelog

\[2\] Archivelog

Please choose an option \[1\] : 

Database character set

\[1\] MS949

\[2\] US7ASCII

\[3\] KO16KSC5601

\[4\] BIG5

\[5\] GB231280

\[6\] UTF-8

\[7\] SHIFT-JIS

\[8\] EUC-JP

Please choose an option \[1\] : 3

National character set

\[1\] UTF-16

\[2\] UTF-8

Please choose an option \[1\] : 

\- 기본 database 크기 : 100M로 설정

\- database archive logging mode : noarchivelog 선택

\- character set : KO16KSC5601 선택

\- national character set : UTF-16 선택

  7) Altibase property 설정(step 3 : Database Directory Properties)

ALTIBASE HDB Property Settings

Step 3: Database Directory Properties

Default disk database directory \[/home/altibase/altibase_home/dbs\]: 

Memory database directory \[/home/altibase/altibase_home/dbs\]: 

Archive log directory \[/home/altibase/altibase_home/arch_logs\]: 

Transaction log directory \[/home/altibase/altibase_home/logs\]: 

\[Log Anchor file Directories \]

...

Directory 1. \[/home/altibase/altibase_home/logs\]: 

Directory 2. \[/home/altibase/altibase_home/logs\]: 

Directory 3. \[/home/altibase/altibase_home/logs\]: 

\- disk database 디렉토리

\- memory database 디렉토리

\- archive log 디렉토리

\- transaction log 디렉토리

\- log anchor file 디렉토리

모두 기본 위치로 설정했다.

  8) 설정값 최종 확인

Property Review

Please check your property settings.

To change these properties after installation is complete, 

please modify the following file :

  /home/altibase/altibase_home/conf/altibase.properties.

...

  9) 설치 시작!!

Setup is now ready to install ALTIBASE HDB Server Patch 5.5.1.2.5.

Do you want to continue? \[Y/n\]: Y

'Y' 입력 !

**4\. 설치 마무리**

  1) 라이센스 입력

Please wait until the setup wizard finishes installing ALTIBASE HDB Server Patch 

5.5.1.2.5.

 Installing

 0% \_\_\_\_\_\_\_\_\_\_\_\_\_\_ 50% \_\_\_\_\_\_\_\_\_\_\_\_\_\_ 100%

 #########################################

\----------------------------------------------------------------------------
ALTIBASE HDB License

If a license has not been issued, or if it has expired,
ALTIBASE HDB services will not start.

...

Choose an option for ALTIBASE license registration.

\[1\] Input a license key.
\[2\] Select a license file.
\[3\] I will use the ALTIBASE evaluation license.
\[4\] I do not have an ALTIBASE license.
Please choose an option \[1\] : 2

Please select your license file \[/home/altibase/altibase_home\]: /home/altibase/altibase_home/conf/license

발급받은 라이센스 파일을 이미 갖다 놓았기 때문에 '2' 선택 후, 해당 디렉토리 입력

  2) (설치가 완료되며) 설치 요약 정보 출력

\- root 계정으로 kernel parameter 를 추천 값으로 바꿔라.

\- 라이센스 파일을 발급받아 conf 디렉토리에 갖다 놓아라.

\- 사용자 환경 설정(/home/altibase/altibase_home/install/post_install.sh 파일 실행)

\- DB server 재구동해라.

\- iSQL을 이용하여 DB 접속해라.

이런 추천 내용(?)들이 출력되는데, 마지막에 친절하게도 post_install.sh 파일을 실행하겠냐고 물어본다.

Would you like to launch 'post_install.sh' now ?
 - It will create the ALTIBASE user environment file and the database. \[Y/n\]: Y

'Y' 를 입력하여 스크립트 파일 실행하니, 잠시 후에 결과 화면이 출력된다.

Result
\[HP-UX Env.\]
        Target : /home/altibase/altibase_home/conf/altibase_user.env

        created  ----------------------- Altibase environment setup file.
        added    ----------------------- ALTIBASE_HOME
        added    ----------------------- PATH
        added    ----------------------- LD_LIBRARY_PATH
        added    ----------------------- CLASSPATH
        added    ----------------------- SHLIB_PATH
        added    ----------------------- PTHREAD_FORCE_SCOPE_SYSTEM

        export ----------------------- 'altibase_user.env' into '/home/altibase/.profile'

\-----------------------------------------------------------------
     Altibase Client Query utility.
     Release Version 5.5.1.2.5
     Copyright 2000, ALTIBASE Corporation or its subsidiaries.
     All Rights Reserved.
\-----------------------------------------------------------------
ISQL_CONNECTION = UNIX, SERVER = localhost, PORT_NO = 20300
Press \[Enter\] to continue :
\[ERR-910FB : Connected to idle instance\]
Connecting to the DB server..... Connected.
...

DB Info (Page Size     = 32768)
        (Page Count    = 3201)
        (Total DB Size = 104890368)
        (DB File Size  = 1073741824)
        Creating MMDB FILES     \[SUCCESS\]
        Creating Catalog Tables \[SUCCESS\]
        Creating DRDB FILES     \[SUCCESS\]

  \[SM\] Rebuilding Indices \[Total Count:0\]  \[SUCCESS\]

DB Writing Completed. All Done.

Create success.

...

\----------------------------------------------------------------------------
Setup has finished installing the ALTIBASE HDB Server Patch 5.5.1.2.5 on your 
host.

Database 생성 완료 !!!

  3) 커맨드로 설치 정보 확인

$ altibase -v
version 5.5.1.2.5 HP_HPUX_11.11-64bit-5.5.1.2.5-release-aCC (hppa2.0w-hp-hpux11.11) Nov 22 2011 18:32:25, binary db version 5.4.1, meta version 5.9.1, cm protocol version 5.6.2, replication protocol version 5.6.1

중간에 실수로  Ctrl+C 를 눌러서 설치가 중지되기도하고, 라이센스 파일 선택하는 단계에서 왜인지 꽤 오랫동안 진행이 안되기도 했으나,

Altibase 설치는 간단하다고 느꼈다.

캡쳐화면과 설치화면을 붙여넣을 필요가 없었다고 생각이 될 정도로.. -\_-;

- [#알티베이스](https://m.blog.naver.com/BlogTagView.nhn?blogId=bluebriz&logNo=149820170&tagName=%EC%95%8C%ED%8B%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4&page=1)

- [#altibase](https://m.blog.naver.com/BlogTagView.nhn?blogId=bluebriz&logNo=149820170&tagName=altibase&page=1)
- [#설치](https://m.blog.naver.com/BlogTagView.nhn?blogId=bluebriz&logNo=149820170&tagName=%EC%84%A4%EC%B9%98&page=1)

[_0_](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=149820170&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)

[댓글 _0_](https://m.blog.naver.com/CommentList.nhn?blogId=bluebriz&logNo=149820170) 

[![[coffee.jpg|48x48]]
**zing**

따땃한 계절 ㅎ.ㅎ](https://m.blog.naver.com/bluebriz)
[이웃추가](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=149820170&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)

## [이 블로그  **Database**  카테고리 글](https://m.blog.naver.com/PostList.nhn?blogId=bluebriz&categoryNo=3&logCode=0)

- [Altibase Altibase 설치
	2012. 2. 3.](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=149820170)
- [MySQL DATE, DATETIME, TIMESTAMP Types
	2012. 1. 13.](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=148220083)
- [MySQL Date and Time Functions
	2012. 1. 12.](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=148146118)
- [공유 ora - 00054
	2008. 12. 18.](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=58810031)
- [exp/imp parameter
	2008. 10. 14.](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=55775993)

_이전_ [_다음_](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=149820170&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)

## [이 블로그  인기글](https://m.blog.naver.com/PostList.nhn?blogId=bluebriz)

- [짜증나는 번호이동 제도 (+번호변경안내서비스)
	
	_0_
	
	댓글 3](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=50046777&targetKeyword=&targetRecommendationCode=1)
- [naVee NV3-HLink (Multi IDE/SATA HDD/ODD Linker)
	
	_0_
	
	댓글 3](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=163123371&targetKeyword=&targetRecommendationCode=1)
- [스완 노패킹 도수수경(SRCL-1M-SMBL)
	댓글 9](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=49568481&targetKeyword=&targetRecommendationCode=1)
- [AKG K430
	
	_0_
	
	댓글 2](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=102563298&targetKeyword=&targetRecommendationCode=1)
- [NFS mount
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=90699247&targetKeyword=&targetRecommendationCode=1)

- [FIN_WAIT kill
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=44420067&targetKeyword=&targetRecommendationCode=1)
- [컨피던스 confidence ~*
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=49567211&targetKeyword=&targetRecommendationCode=1)
- [내가 몰랐던 쓸만한 unix command
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=53736548&targetKeyword=&targetRecommendationCode=1)
- [커널형 이어폰 (Audio-Technica ATH-CKX35)
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=70277026&targetKeyword=&targetRecommendationCode=1)

_이전_ [_다음_](https://m.blog.naver.com/PostView.nhn?blogId=bluebriz&logNo=149820170&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)
