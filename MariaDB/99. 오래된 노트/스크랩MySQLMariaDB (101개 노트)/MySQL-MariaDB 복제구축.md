---
source: http://blog.naver.com/jevida/220383304252
---
**[MySQL/MariaDB](https://m.blog.naver.com/PostList.nhn?blogId=jevida&categoryNo=113&logCode=0&categoryName=MySQL%2FMariaDB)**

### MySQL/MariaDB 복제구축

[![[2 1.png|35x35]]](https://m.blog.naver.com/PostList.nhn?blogId=jevida)
[**SungWook Kang**](https://m.blog.naver.com/PostList.nhn?blogId=jevida)

2015\. 6. 8. 10:27

[이웃추가](https://m.blog.naver.com/PostView.nhn?blogId=jevida&logNo=220383304252&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)

**MySQL/MariaDB** **복제구축**

		**Version : Mariadb 5.5.4.2-WinX64**
	

MySQL/MariaDB 복제구축 방법에 대해서 알아본다. 복제를 구축하기 위해서는 최소 2대의 서버가 준비되어 있어야 한다.

**\[복제 구축 전 준비 사항\]**

		MySQL/MariaDB는 설치되어 있는가?
	

		복제에 사용할 포트는 열려 있는가? (기본 포트 3306)
	
		Slave에서 사용할 계정은 생성되어 있는가?
	
		바이너리 로그는 활성화 되어 있는가?
	
		Master, Slave의 Server-id는 고유한가?
	

이번 실습에서는 Master 서버의 호스트명이 ‘KSW_2012_2’ 이며 포트는 Master, Slave 모두 기본 포트 3306을 사용하였다.

**\[복제 설정 준비\]**

복제를 구축하기 전에 복제에 사용할 수 있도록 바이너리로그 및 Server-id, 로그캐시 등을 설정한다. 설정은 my.ini (my.cnf)에서 한다.

|     |     |
| --- | --- |
| Master (my.ini) | slave (my.ini) |
| Server-id = 101<br><br>log-bin = 1<br><br>sync_binlog = 5M<br><br>max_binlog_size = 512M<br><br>log-bin-trust-function-creators = 1 | server-id = 102<br><br>relay-log = relay_log<br><br>relay_log_purge = TRUE<br><br>read_only |

Master의 log-bin-trust-function-creators 설정값은 마스터 MariaDB에서 스토어드 함수나 트리거를 생성할 때 발생하는 경고 메시지를 제거하기 위해 적용 하였다.

Slave 서버에서는 릴레이 로그가 생성되는데 릴레이 로그를 저장할 디렉터리나 필요하지 않는 릴레이 로그를 자동으로 삭제하려면 relay-log와 relay_log_purge로그 옵션을 추가로 설정해야 한다. Slave 서버는 일반적으로 읽기 전용으로 사용되므로 read_only 설정도 함께 사용하는 편이 좋다.

설정이 완료 되었으면 Master, Slave 서버의 MariaDB 서비스를 재시작 한다. Master 서버에서 바이너리 로그가 정상적으로 기록되고 있는지는 Master 서버에서 SHOW MASTER STATUS라는 명령을 실행 한다.

**show** **master** **status**;

![[1 1.png|394x82]]

현재 사용되고 있는 바이너리 로그파일의 이름은 1.000001 이며 해당 파일에 기록된 바이너리 로그의 위치는 5765번이다. 서버가 트랜잭션을 계속해서 처리하는 중이라면 이 값은 계속 증가한다.

**\[복제 계정 준비\]**

Slave 서버가 Master 서버의 바이너리 로그를 가져오려면 Master 서버의 계정이 필요하다. 이때 Slave가 사용할 계정을 복제용 계정이라고 하는데 REPLICATION SLAVE 권한을 갖고 있어야 한다. 아래 스크립트는 Master 서버에서 실행하며 repl_user 라는 계정을 생성한다.

**create** **user** 'repl_user'@'%' **IDENTIFIED** **BY** 'slavepass';

**GRANT** **REPLICATION** **SLAVE** **ON** \*.\* **TO** 'repl_user'@'%';

**\[데이터 복사\]**

Master 데이터를 Slave로 복사하여야 하는데 Enterprise backup이나 mysqldump등을 이용해 데이터를 Slave로 복사하면 된다. 아래 스크립트는 데이터를 master_data.sql로 저장하는 명령이다.

Mysqldump –uroot –p 00opt –single-transaction –hex-blob –master-data=2 –routiness –triggers –all-databases > master_data.sql

![[2 2.png|677x207]]

생성된 SQL에는 Master 로그파일, 로그 위치 등을 포함하여 데이터베이스 생성 스크립트가 포함되어 있다.

![[3.png|689x457]]

생성된 master_data.sql을 Slave 서버에서 실행한다.

**\[복제시작\]**

Master와 Slave 복제를 시작하는 명령은 CHAGE MASTER 명령을 사용하며 Master 로그 파일 및 로그 위치는 백업 받은 파일의 헤더에서 확인 할 수 있다.

![[4.png|689x457]]

아래 명령어는 slave에서 실행하며 복제를 시작 한다.

**CHANGE** **MASTER** **TO** **MASTER_LOG_FILE**\='1.000001', **MASTER_LOG_POS**\=495, **master_host**\='KSW_2012_2', **master_port**\=3306, **master_user**\='repl_user', **master_password**\='slavepass';

Slave에서 SHOW SLAVE STATUS 명령을 실행해보면 복제 관련 정보가 등록되어 있는 것을 확인할 수 있다.

**show** **slave** **status**;

![[5.png|675x73]]

Slave_Running와 Slave_SQL_Running가 ‘NO’로 되어 있는 것을 복제 관련 정보만 등록된 것으로 동기화가 시작되지는 않은것이다. START SLAVE 명령을 실행하면 위의 두 값이 YES로 바뀌면서 동기화를 시작하게 된다.

**start** **slave**;

![[6.png|597x54]]

SHOW SLAVE STATUS정보에서 Seconds_Behind_Master의 상태값이 0이 되면 Master와 Slave의 데이터가 완전히 동기화 되었음을 표시한다. 만약 START SLAVE 명령을 실행 하였는데에도 Slave_Running와 Slave_SQL_Running가 ‘NO’로 표시되어 있다면 호스트명이나 포트 등 Slave의 접속 정보 및 네트워크가 정상적인지 확인한다.

\[참고자료\]

Real MySQL – 위키북스

**2015-06-08 / 강성욱 / [http://sqlmvp.kr](http://sqlmvp.kr/)**

MariaDB, MySQL, MySQL 복제, MariaDB 복제, MySQL Replication, MariaDB Replication, 복제설정, 바이너리로그, 복제로그

- [#MariaDB](https://m.blog.naver.com/BlogTagView.nhn?blogId=jevida&logNo=220383304252&tagName=MariaDB&page=1)

- [#MySQL](https://m.blog.naver.com/BlogTagView.nhn?blogId=jevida&logNo=220383304252&tagName=MySQL&page=1)
- [#MySQL복제](https://m.blog.naver.com/BlogTagView.nhn?blogId=jevida&logNo=220383304252&tagName=MySQL%EB%B3%B5%EC%A0%9C&page=1)
- [#MariaDB복제](https://m.blog.naver.com/BlogTagView.nhn?blogId=jevida&logNo=220383304252&tagName=MariaDB%EB%B3%B5%EC%A0%9C&page=1)
- [#MySQLReplication](https://m.blog.naver.com/BlogTagView.nhn?blogId=jevida&logNo=220383304252&tagName=MySQLReplication&page=1)
- [#MariaDBReplication](https://m.blog.naver.com/BlogTagView.nhn?blogId=jevida&logNo=220383304252&tagName=MariaDBReplication&page=1)
- [#복제설정](https://m.blog.naver.com/BlogTagView.nhn?blogId=jevida&logNo=220383304252&tagName=%EB%B3%B5%EC%A0%9C%EC%84%A4%EC%A0%95&page=1)
- [#바이너리로그](https://m.blog.naver.com/BlogTagView.nhn?blogId=jevida&logNo=220383304252&tagName=%EB%B0%94%EC%9D%B4%EB%84%88%EB%A6%AC%EB%A1%9C%EA%B7%B8&page=1)
- [#복제로그](https://m.blog.naver.com/BlogTagView.nhn?blogId=jevida&logNo=220383304252&tagName=%EB%B3%B5%EC%A0%9C%EB%A1%9C%EA%B7%B8&page=1)

[_1_](https://m.blog.naver.com/PostView.nhn?blogId=jevida&logNo=220383304252&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)

[공감한 사람 보러가기](https://m.blog.naver.com/SympathyHistoryList.nhn?blogId=jevida&logNo=220383304252)
[댓글 _1_](https://m.blog.naver.com/CommentList.nhn?blogId=jevida&logNo=220383304252) 

[![[2 1.png|48x48]]
**SungWook Kang**

미국에서 거주하고 있으며 SQL Server 및 다양한 데이터베이스를 연구하고 있습니다. 문의사항은 카톡 및 메신저, 이메일로 연락 주세요.](https://m.blog.naver.com/jevida)
[이웃추가](https://m.blog.naver.com/PostView.nhn?blogId=jevida&logNo=220383304252&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)

## [이 블로그  **MySQL/MariaDB** 의 다른 글](https://m.blog.naver.com/PostList.nhn?blogId=jevida&categoryNo=113&logCode=0)

- [MySQL/MariaDB 아키텍처 – 스레딩 구조
	2015. 6. 24.](https://m.blog.naver.com/PostView.nhn?blogId=jevida&logNo=220399675681)
- [MySQL/MariaDB 아키텍처 – Overview
	2015. 6. 22.](https://m.blog.naver.com/PostView.nhn?blogId=jevida&logNo=220397710097)
- [MySQL/MariaDB 복제구축
	2015. 6. 8.](https://m.blog.naver.com/PostView.nhn?blogId=jevida&logNo=220383304252)
- [MySQL/MariaDB Connection 관련 설정 변수
	2015. 5. 26.](https://m.blog.naver.com/PostView.nhn?blogId=jevida&logNo=220370360735)
- [MySQL/MariaDB Memory 관련 설정 변수
	2015. 5. 21.](https://m.blog.naver.com/PostView.nhn?blogId=jevida&logNo=220365937569)

[_이전_](https://m.blog.naver.com/PostView.nhn?blogId=jevida&logNo=220383304252&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#) [_다음_](https://m.blog.naver.com/PostView.nhn?blogId=jevida&logNo=220383304252&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)

## [**#MariaDB**  다른 글](https://m.blog.naver.com/BlogTagView.nhn?blogId=jevida&logNo=220383304252&tagName=MariaDB&page=1&pushNavigation=true)

- [MySQL/MariaDB 테이블의 Row count 구하기
	SungWook Kang 댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=jevida&logNo=221129717819&targetKeyword=&targetRecommendationCode=1)
- [MySQL/MariaDB InnoDB Storage Engine (Data Page)
	SungWook Kang 댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=jevida&logNo=221124955099&targetKeyword=&targetRecommendationCode=1)
- [모바일 시스템 구현하기
	tommybee 댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=tommybee&logNo=221124189585&targetKeyword=&targetRecommendationCode=1)
- [MySQL/MariaDB 데이터를 CSV로 내보내기
	SungWook Kang 댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=jevida&logNo=221124163873&targetKeyword=&targetRecommendationCode=1)
- [mysql 기본적인 명령어1
	어192 댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=doojin0463&logNo=221124015209&targetKeyword=&targetRecommendationCode=1)

- [MySQL/MariaDB Table Update Safe 모드
	SungWook Kang 댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=jevida&logNo=221123654036&targetKeyword=&targetRecommendationCode=1)
- [마리아DB/mariaDB 시퀀스, AUTO_INCREMENT 생성/초기화
	JOKER
	
	_4_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=heartflow89&logNo=221122924693&targetKeyword=&targetRecommendationCode=1)
- [마리아DB/mariaDB 자료형(데이터타입)
	JOKER
	
	_3_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=heartflow89&logNo=221122340646&targetKeyword=&targetRecommendationCode=1)
- [mariadb, mysql 원격접속
	php_](https://m.blog.naver.com/PostView.nhn?blogId=php_&logNo=221137973996&targetKeyword=&targetRecommendationCode=1)
- [리눅스(redhat) 마리아디비(maria DB) Database 생성 후 권한 설정
	imagine 댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=imagineada&logNo=221132644502&targetKeyword=&targetRecommendationCode=1)

- [ubuntu 16.04 mariadb install
	티딩
	
	_0_
	
	댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=youngchanmm&logNo=221124152442&targetKeyword=&targetRecommendationCode=1)
- [mysql 기본적인 명령어2
	어192 댓글 0](https://m.blog.naver.com/PostView.nhn?blogId=doojin0463&logNo=221124073649&targetKeyword=&targetRecommendationCode=1)

_이전_ [_다음_](https://m.blog.naver.com/PostView.nhn?blogId=jevida&logNo=220383304252&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F#)

### 파워링크 _Ads by NAVER_

		[MARIADB 엔솔시스템즈](https://adcr.naver.com/adcr?x=iaf6eCUyMkVk4QtYArzQxP///w==kREtDJN475p1hLdq8oMnW2VJzcs3qiTjE+XEh7f/7igvF13Mb7uHpwMUzj5j72TKl6Fbm/KZoK/1b6I9iaCYsxzHebDdj0W5Oia/IHk20CPiZp0rwwzSquDarNLKrvsYN1rpPPMWeO6y4POR73QFGzMO/gv/Ol1WQhsvVOhSqJfGyNKpup94L7H9QcnzZ1PA898coJEla5FMkeoruCFdoxQI7PQRtx/IsPrE1GiWotUsUgtJh7/s1clE9AAvWQLVU0TMZcqnTQy4HeTsp0Fysp5UIIPcjOmXdpjGjEcuFbJMFJT9AflymuwAii71wmBX74OYrw+fSzgUp6ma/KteQbMteupjHh2is0WBpypbBCeqNcRjpr62ttpte7eSw4RVKYZ9Xu7JgNDUdnWrL+z6r7zyAEqoGauBWovvgzAo4bvQhSd0A+GrYNLOrueugWpST8OD+J0eQvuIe6QCXjtDJ9lnIWTmtl8R1sXCcrNEneLXFcuw+PWGABUnqjABGkJW/d7Jf/yNddREwAuI2knqwuWECHs265gLnZ6k7BlI3F7zDdn7YoTJCG7kzcYw+9piMpAhoiVYvsIjp8ebRySO/T/2c42LCqZ0TzH9OXGLMdQ6s/0ihtNDWvDQvmdRW1XGCnZ4wVVEmI1hi+ZPNHwGIkA==)
	
	MARIADB구축전문, 10년 이상의 경험과 기술력, DB서버구축 및 관리운영
	
	[http://nsoll.com](https://adcr.naver.com/adcr?x=iaf6eCUyMkVk4QtYArzQxP///w==kREtDJN475p1hLdq8oMnW2VJzcs3qiTjE+XEh7f/7igvF13Mb7uHpwMUzj5j72TKl6Fbm/KZoK/1b6I9iaCYsxzHebDdj0W5Oia/IHk20CPiZp0rwwzSquDarNLKrvsYN1rpPPMWeO6y4POR73QFGzMO/gv/Ol1WQhsvVOhSqJfGyNKpup94L7H9QcnzZ1PA898coJEla5FMkeoruCFdoxQI7PQRtx/IsPrE1GiWotUsUgtJh7/s1clE9AAvWQLVU0TMZcqnTQy4HeTsp0Fysp5UIIPcjOmXdpjGjEcuFbJMFJT9AflymuwAii71wmBX74OYrw+fSzgUp6ma/KteQbMteupjHh2is0WBpypbBCeqNcRjpr62ttpte7eSw4RVKYZ9Xu7JgNDUdnWrL+z6r7zyAEqoGauBWovvgzAo4bvQhSd0A+GrYNLOrueugWpST8OD+J0eQvuIe6QCXjtDJ9lnIWTmtl8R1sXCcrNEneLXFcuw+PWGABUnqjABGkJW/d7Jf/yNddREwAuI2knqwuWECHs265gLnZ6k7BlI3F7zDdn7YoTJCG7kzcYw+9piMpAhoiVYvsIjp8ebRySO/T/2c42LCqZ0TzH9OXGLMdQ6s/0ihtNDWvDQvmdRW1XGCnZ4wVVEmI1hi+ZPNHwGIkA==)
	

		[오픈소스 전문기업 KT DS](https://adcr.naver.com/adcr?x=L0OrwIWNVA734HblLoH1pv///w==k/AH/aLm/unmjNxRJrf/B9hfeB8R0SPju9Ps2XZYrWnUaoSEILbRyaayvIXINkKC/llUS0Bp5uTFyliiloYWMDFljSOpWSnS6cvHDFGncLGSsSbUziAJ+f1Obk6jsix+5xDimO21RwRYFCN5sQr1J+5ek0bWaLB4dCDB0FGmqilJHdjKZ1envZhQi0CCLbMUGKY7XY1ZlqED+U+td1WkQoxG9tXPFn9bD/xQHpyAOBwLz25eb2N4ZZya5yiYEackUkNrWYl4bzpCArK3+2ryriv37gjAgZEDBfV76mdEoayp4lspR2JuTpmZPSbdQCq5YXc4yAtSWJ8N3Ue+IuWyC4mt+Noz1Ut4QRte1bb6SAZWbD9sbh1+myRGyzl8q0f7cKE1foeYSu6pmKISjymQrmEgUeorsqEeOkBJMTQu9Fv6zBlBeqoCMvgf58k8rg5YUpoCGd6aln084nFLh8rBgKATLO8VLKMucnFyHeXkZIdhEzuszqSqyJ9UXSMWW9SG3fVRfWbfOyU06TkjeIazqOA==) _모바일 지원_
	
	MARIADB 오픈소스유통,설치,기술지원,컴플라이언스,거버넌스,상용-오픈소스SW전...
	
	[http://www.ktds.com](https://adcr.naver.com/adcr?x=L0OrwIWNVA734HblLoH1pv///w==k/AH/aLm/unmjNxRJrf/B9hfeB8R0SPju9Ps2XZYrWnUaoSEILbRyaayvIXINkKC/llUS0Bp5uTFyliiloYWMDFljSOpWSnS6cvHDFGncLGSsSbUziAJ+f1Obk6jsix+5xDimO21RwRYFCN5sQr1J+5ek0bWaLB4dCDB0FGmqilJHdjKZ1envZhQi0CCLbMUGKY7XY1ZlqED+U+td1WkQoxG9tXPFn9bD/xQHpyAOBwLz25eb2N4ZZya5yiYEackUkNrWYl4bzpCArK3+2ryriv37gjAgZEDBfV76mdEoayp4lspR2JuTpmZPSbdQCq5YXc4yAtSWJ8N3Ue+IuWyC4mt+Noz1Ut4QRte1bb6SAZWbD9sbh1+myRGyzl8q0f7cKE1foeYSu6pmKISjymQrmEgUeorsqEeOkBJMTQu9Fv6zBlBeqoCMvgf58k8rg5YUpoCGd6aln084nFLh8rBgKATLO8VLKMucnFyHeXkZIdhEzuszqSqyJ9UXSMWW9SG3fVRfWbfOyU06TkjeIazqOA==)
	
		[알지오 MARIADB](https://adcr.naver.com/adcr?x=h9zbDr3Dnp8PBHtwRxOX+P///w==kUf7XGWTprB1yQh6uqAZ4yl+E6bN84G949YNhhGvzAcNiaiVpylq5UzDaDzlPcB0odfBc/s2BAigEgz9lJ8MXZcRj2AT1AwY3e2YPQclglTymM63akiSKK44NWlJQNVkgHESKHjWFr4okqYRJ/ZC/CWTiplYQEXDkL96HUnGNKtQhe+/9gYTHjYNDUlUJdk2cGGEc1KSqbv38it8PHCUsOV3H5NxphoPhsAbQ1Y3P1w2NTQwyOgyP00QxuGP12rzBuHoxkLNOltWg8CKh1UwBa7lEcbPNeUVNsRjCYTSWTC0dGFPcLzmDc7KDgvrcxSWdZ68cSGgTxS3IS28xkXRoxiz3Qii5RwMxryYooHdoIdGBvv5dfCLC9oNmFWKn91z9x/wOl6fuvrBIyP/ZyINV5SOwRXgxNSuEhNdtpfEmCAjeUkXrmFWYjDQE0kcblgmtFADKdcp+4BbF/ftXdNIOfqpFht/ud/BNFXs4kjjXcHlkuXCB6RuKqcRj4soAnxYo7hikyJd3/zzrl3Qs3GHpc/A7V90t02sK1vERghEjVAsZCCaTsZg45HqW0ONIo1R1RHZNVbpjDdeFtyHIcqX8rQ==) _모바일 지원_
	
	IT전문교육 실무중심 MARIADB, 원격평생교육시설 정식인가.
	
	[http://www.alzio.co.kr/](https://adcr.naver.com/adcr?x=h9zbDr3Dnp8PBHtwRxOX+P///w==kUf7XGWTprB1yQh6uqAZ4yl+E6bN84G949YNhhGvzAcNiaiVpylq5UzDaDzlPcB0odfBc/s2BAigEgz9lJ8MXZcRj2AT1AwY3e2YPQclglTymM63akiSKK44NWlJQNVkgHESKHjWFr4okqYRJ/ZC/CWTiplYQEXDkL96HUnGNKtQhe+/9gYTHjYNDUlUJdk2cGGEc1KSqbv38it8PHCUsOV3H5NxphoPhsAbQ1Y3P1w2NTQwyOgyP00QxuGP12rzBuHoxkLNOltWg8CKh1UwBa7lEcbPNeUVNsRjCYTSWTC0dGFPcLzmDc7KDgvrcxSWdZ68cSGgTxS3IS28xkXRoxiz3Qii5RwMxryYooHdoIdGBvv5dfCLC9oNmFWKn91z9x/wOl6fuvrBIyP/ZyINV5SOwRXgxNSuEhNdtpfEmCAjeUkXrmFWYjDQE0kcblgmtFADKdcp+4BbF/ftXdNIOfqpFht/ud/BNFXs4kjjXcHlkuXCB6RuKqcRj4soAnxYo7hikyJd3/zzrl3Qs3GHpc/A7V90t02sK1vERghEjVAsZCCaTsZg45HqW0ONIo1R1RHZNVbpjDdeFtyHIcqX8rQ==)
