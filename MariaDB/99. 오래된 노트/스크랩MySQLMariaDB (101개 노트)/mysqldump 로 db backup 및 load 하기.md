---
source: https://www.lesstif.com/pages/viewpage.action?pageId=17105804
---
- [용법](https://www.lesstif.com/pages/viewpage.action?pageId=17105804#mysqldump로dbbackup및load하기-용법)

- [주요 옵션](https://www.lesstif.com/pages/viewpage.action?pageId=17105804#mysqldump로dbbackup및load하기-주요옵션)

- [모든 db 및  stored procedure/function 도 백업](https://www.lesstif.com/pages/viewpage.action?pageId=17105804#mysqldump로dbbackup및load하기-모든db및storedprocedure/function도백업)

- [db1, db2 만 백업](https://www.lesstif.com/pages/viewpage.action?pageId=17105804#mysqldump로dbbackup및load하기-db1,db2만백업)
- [db1만 포함하고 db내 table1, table2만 제외](https://www.lesstif.com/pages/viewpage.action?pageId=17105804#mysqldump로dbbackup및load하기-db1만포함하고db내table1,table2만제외)

- [dump 파일 복구](https://www.lesstif.com/pages/viewpage.action?pageId=17105804#mysqldump로dbbackup및load하기-dump파일복구)
- [cron 으로 자동 백업](https://www.lesstif.com/pages/viewpage.action?pageId=17105804#mysqldump로dbbackup및load하기-cron으로자동백업)
- [같이 보기](https://www.lesstif.com/pages/viewpage.action?pageId=17105804#mysqldump로dbbackup및load하기-같이보기)
- [Ref](https://www.lesstif.com/pages/viewpage.action?pageId=17105804#mysqldump로dbbackup및load하기-Ref)

간단한 mysql 백업 솔루션인 mysqldump 주요 옵션과 사용 예제를 정리

## 용법

Dumping structure and contents of MySQL databases and tables.

Usage: mysqldump \[OPTIONS\] database \[tables\]
OR mysqldump \[OPTIONS\] --databases \[OPTIONS\] DB1 \[DB2 DB3...\]
OR mysqldump \[OPTIONS\] --all-databases \[OPTIONS\]

## 주요 옵션

| 옵션  | 의미  | Default | 비고  |
| :--- | :--- | :--- | :--- |
| \-A, --all-databases | 모든 db dump |     |     |
| \--databases | dump 할 db 명 기술하면 해당 db 만 dump |     |     |
| \--add-drop-database | DROP DATABASE 구문 추가하여 create database 전에 기존 database 삭제 | ![[unknown_filename 48.png\|16x16]] | 기존 데이타가 삭제되니 주의 |
| \--add-drop-table | DROP TABLE 구문 추가하여 table 생성전 기존 table 삭제 | ![[unknown_filename 47.png\|16x16]] | drop table 을 제외하려면 --skip-add-drop-table 옵션 사용 |
| \-l, --lock-tables | Lock all tables for read. | ![[unknown_filename 47.png\|16x16]] | \--skip-lock-tables 로 제외가능. 이 옵션보다는 아래의 \--single-transaction 사용 추천 |
| \--single-transaction | lock 을 걸지 않고도 dump 파일의 정합성 보장 | ![[unknown_filename 48.png\|16x16]] | InnoDB 일때만 사용 가능 |
| \--ignore-table | 제외할 테이블명을 주면 dump에서 제외 | ![[unknown_filename 48.png\|16x16]] | 여러개의 테이블을 제외할 경우 테이블명마다 앞에 \--ignore-table 옵션을 주어야 함. , 로 여러개의 테이블을 주어도 한 테이블만 처리 |
| \--no-create-db | CREATE DATABASE 구문 제외 | ![[unknown_filename 48.png\|16x16]] | dump한 파일을 load 하려는 환경의 database 명이 다를 경우 유용함 |
| \--max_allowed_packet | 서버와 주고 받을 최대 패킷 사이즈 설정 | 1M  | 첨부파일등이 DB 에 있을 경우 이 값을 크게 해야 한다. [mysqldump: ‘max_allowed_packet’ 에러 처리](https://www.lesstif.com/pages/viewpage.action?pageId=12451879) 참고 |
| \--triggers | trigger 도 dump | ![[unknown_filename 47.png\|16x16]] | \--skip-triggers 로 제외할 수 있음 |
| \--routines | stored procedure 와 function 도 dump | ![[unknown_filename 48.png\|16x16]] | MySQL 5 는 trigger는 기본적으로 덤프하나 function, procedure는 덤프하지 않음 |

## 사용예

### 모든 db 및  stored procedure/function 도 백업

`mysqldump --single-transaction –-routines --all-databases -h localhost -u root -pmypwd > mydump.sql`

### db1, db2 만 백업

`mysqldump  --single-transaction --databases db1 db2 -h localhost -u root -pmypwd > mydump.sql`

### db1만 포함하고 db내 table1, table2만 제외

`mysqldump  --single-transaction --databases db1 --ignore-table=db1.table1  --ignore-table=db1.table2 -h localhost -u root -pmypwd > mydump.sql`

## dump 파일 복구

db2 에 복구

`mysql -h dbhost2 -u root -pmypwd db2 <  mydump.sql`

## cron 으로 자동 백업

**mysql_backup.sh**

`#!/bin/sh`

`## yyyy-mm-dd_hh:mm format`
`TIME=$(``date` `"+%Y-%m-%d_%H:%M"``)`

`mysqldump  --single-transaction –-routines --all-databases -h localhost -u root -pmypwd > ${TIME}-dump.sql`

_crontab -e_ 명령어로 스케줄러 등록

`##` `9``시부터 저녁` `7``시까지 매시 정각에 백업 수행`
`0` `9``-``19` `* * *  ${HOME}/mysql_dump.sh`

## 같이 보기

- [mysqldump: Error 2020: Got packet bigger than ‘max_allowed_packet’ bytes when dumping table](https://www.lesstif.com/pages/viewpage.action?pageId=12451879)

## Ref

- [Run MySQLDump without Locking Tables - http://stackoverflow.com/questions/104612/run-mysqldump-without-locking-tables/104628#104628](http://stackoverflow.com/questions/104612/run-mysqldump-without-locking-tables/104628#104628)

- <https://dev.mysql.com/doc/refman/5.5/en/mysqldump.html>

_This page has no comments._

- 

- [**lesstif's Confluence**](https://disqus.com/home/forums/lesstif/)
- [로그인](https://disqus.com/embed/comments/?base=default&f=lesstif&t_u=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D17105804&t_d=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&t_t=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&s_o=default#)
- [1](https://disqus.com/home/inbox/)

	[ 추천](https://disqus.com/embed/comments/?base=default&f=lesstif&t_u=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D17105804&t_d=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&t_t=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&s_o=default#)
	
- [⤤ 공유](https://disqus.com/embed/comments/?base=default&f=lesstif&t_u=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D17105804&t_d=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&t_t=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&s_o=default#)

- [인기순](https://disqus.com/embed/comments/?base=default&f=lesstif&t_u=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D17105804&t_d=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&t_t=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&s_o=default#)

토론 참여하기

- [첨부](https://disqus.com/embed/comments/?base=default&f=lesstif&t_u=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D17105804&t_d=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&t_t=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&s_o=default#)

###### 다음으로 로그인

###### 또는 디스커스에 가입하세요.

?

### Disqus는 토론 네트워크입니다.

- 디스커스는 댓글 내용을 관리하거나 검열하지 않습니다. 이 커뮤니티의 규정은 사이트 자체에서 정한 것입니다.

- 악플러가 되거나 불법 행위를 저지르지 마세요. 그럼 모두가 편해집니다.

[모든 이용약관을 읽으세요](https://docs.disqus.com/kb/terms-and-policies/)

		[![[avatar92 3.jpg|48x48]]](https://disqus.com/by/wan2land/)
	
	[wan2land](https://disqus.com/by/wan2land/) • [2달 전](https://www.lesstif.com/pages/viewpage.action?pageId=17105804#comment-3502438243)
	
	\--single-transaction 옵션이 정말 중요한거였네요. 항상 배워갑니다. 감사합니다.
	
	- [−](https://disqus.com/embed/comments/?base=default&f=lesstif&t_u=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D17105804&t_d=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&t_t=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&s_o=default#)
	
- [_⚑_](https://disqus.com/embed/comments/?base=default&f=lesstif&t_u=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D17105804&t_d=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&t_t=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&s_o=default#)

		[![[avatar92 1.jpg|36x36]]](https://disqus.com/by/KwangSeobJeong/)
	
	[KwangSeob Jeong](https://disqus.com/by/KwangSeobJeong/) 관리자 [_>_ wan2land](https://www.lesstif.com/pages/viewpage.action?pageId=17105804#comment-3502438243) • [2달 전](https://www.lesstif.com/pages/viewpage.action?pageId=17105804#comment-3504645194)
	
	아시겠지만 mysqldump 는 덤프와 로드가 너무 느려서 production 에서는 그리 유용하지 않은데 완두님은 어떤 제품 사용하시나요.
	혹시 Percona XtraBackup 쓰시나요.?
	
	- [−](https://disqus.com/embed/comments/?base=default&f=lesstif&t_u=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D17105804&t_d=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&t_t=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&s_o=default#)
	
- [_⚑_](https://disqus.com/embed/comments/?base=default&f=lesstif&t_u=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D17105804&t_d=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&t_t=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&s_o=default#)

		[![[avatar92 3.jpg|36x36]]](https://disqus.com/by/wan2land/)
	
	[wan2land](https://disqus.com/by/wan2land/) [_>_ KwangSeob Jeong](https://www.lesstif.com/pages/viewpage.action?pageId=17105804#comment-3504645194) • [2달 전](https://www.lesstif.com/pages/viewpage.action?pageId=17105804#comment-3504657630)
	
	그런 도구가 있는지 지금 처음 알았습니다. 하하하;; 큰 서비스가 아닌지라 많이 고민해본적이 없었습니다.
	현재는 AWS RDS를 사용하고 있는지라 자체 스냅샷 기능으로 해결하고 있습니다. :-)
	
	- [−](https://disqus.com/embed/comments/?base=default&f=lesstif&t_u=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D17105804&t_d=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&t_t=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&s_o=default#)
	
- [_⚑_](https://disqus.com/embed/comments/?base=default&f=lesstif&t_u=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D17105804&t_d=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&t_t=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&s_o=default#)

		[![[avatar92 1.jpg|36x36]]](https://disqus.com/by/KwangSeobJeong/)
	
	[KwangSeob Jeong](https://disqus.com/by/KwangSeobJeong/) 관리자 [_>_ wan2land](https://www.lesstif.com/pages/viewpage.action?pageId=17105804#comment-3504657630) • [2달 전](https://www.lesstif.com/pages/viewpage.action?pageId=17105804#comment-3505728048)
	
	아 RDS 쓰고 계심 mysql 백업같은거 신경 안 쓰고 서비스와 app 에만 집중할 수 있겠네요.
	mysql 디비 백업만 해도 mysqldump 나 pXtraBackup, MySQL Enterprise 에 포함된 백업등 여러 제품가운데 규모와 중요도, 예산에 맞게 적절한 제품을 선택하고 노하우를 쌓는게 꼭 필요한 건지 의문이 듭니다.
	
	진짜 중요한 건 데이타와 서비스, app 인데 특정 제품 사용법을 익히고 운영하는데 드는 시간과 비용이 너무 과해서 정작 중요한 것에 집중 못하고 있는 것 같습니다.
	
	클라우드 시대에 맞게 제품 개발에 필요한 거의 대부분을 SaaS 와 외부 컴포넌트로 사용하고 완두님처럼 비즈니스와 제품에만 집중하는게 맞을거 같습니다.
	
	- [−](https://disqus.com/embed/comments/?base=default&f=lesstif&t_u=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D17105804&t_d=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&t_t=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&s_o=default#)
	
- [_⚑_](https://disqus.com/embed/comments/?base=default&f=lesstif&t_u=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D17105804&t_d=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&t_t=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&s_o=default#)

## **lesstif's Confluence**의 다른 댓글.

- ### [Tortoisesvn 의diff viewer 와Merge Tool 에Beyond Compare 연계하기 Tortoisesvn 의 diff viewer 와 Merge Tool 에 Beyond Compare 연계 하기](https://disq.us/?url=https%3A%2F%2Ftranslate.googleusercontent.com%2Ftranslate_c%3Fdepth%3D1%26hl%3Dtr%26ie%3DUTF8%26prev%3D_t%26rurl%3Dtranslate.google.com%26sl%3Dzh-CN%26sp%3Dnmt4%26tl%3Den%26u%3Dhttps%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%253FpageId%253D8912904%26usg%3DALkJrhhVeGDa2e2a3gxp3Rr-HCtEhgQ4Eg&key=yW2GAcDnm0zO6zZXK4VEFg)
[* 8달 전](https://disq.us/?url=https%3A%2F%2Ftranslate.googleusercontent.com%2Ftranslate_c%3Fdepth%3D1%26hl%3Dtr%26ie%3DUTF8%26prev%3D_t%26rurl%3Dtranslate.google.com%26sl%3Dzh-CN%26sp%3Dnmt4%26tl%3Den%26u%3Dhttps%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%253FpageId%253D8912904%26usg%3DALkJrhhVeGDa2e2a3gxp3Rr-HCtEhgQ4Eg&key=yW2GAcDnm0zO6zZXK4VEFg)

[![[avatar92 2.jpg|30x30]]

ahmetbey — Consider doing this in english as google translate fails to translate your chinese.When I try withC:Program Files (x86)Beyond Compare 3TortoiseMerge appears.](https://disq.us/?url=https%3A%2F%2Ftranslate.googleusercontent.com%2Ftranslate_c%3Fdepth%3D1%26hl%3Dtr%26ie%3DUTF8%26prev%3D_t%26rurl%3Dtranslate.google.com%26sl%3Dzh-CN%26sp%3Dnmt4%26tl%3Den%26u%3Dhttps%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%253FpageId%253D8912904%26usg%3DALkJrhhVeGDa2e2a3gxp3Rr-HCtEhgQ4Eg&key=yW2GAcDnm0zO6zZXK4VEFg)
- ### [DB 스키마 설계 - laravel 5 프로그래밍 - 기록은 기억을 지배한다.](https://disq.us/?url=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D24445290&key=K2svCjnxByke1rhVoF94lw)
[* 2년 전](https://disq.us/?url=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D24445290&key=K2svCjnxByke1rhVoF94lw)

[![[avatar92 1.jpg|30x30]]

KwangSeob Jeong — 5.1 에서는 seed만 쳐도 됐는데 5.2에서는 seeder 까지 입력해야 하네요. 반영했습니다.](https://disq.us/?url=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D24445290&key=K2svCjnxByke1rhVoF94lw)* ### [.gitignore 를 생성해 주는 gitignore.io - Software Architect - 기록은 기억을 지배한다.](https://disq.us/?url=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D18220154&key=qcGslPU-FutpeZo1noJO9w)
[* 2년 전](https://disq.us/?url=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D18220154&key=qcGslPU-FutpeZo1noJO9w)[![[avatar92 1.jpg|30x30]]

KwangSeob Jeong — 작성한지 오래된 페이지라 https 로 변경된지 몰랐는데 알려주셔서 수정했습니다.](https://disq.us/?url=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D18220154&key=qcGslPU-FutpeZo1noJO9w)* ### [모노로그(monolog) - PHP 용 로깅 프레임워크(logging framework)](https://disq.us/?url=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D23757072&key=TTTqxRWzW_rRg4qEttyeVw)
[* 2년 전](https://disq.us/?url=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D23757072&key=TTTqxRWzW_rRg4qEttyeVw)[![[avatar92 1.jpg|30x30]]

KwangSeob Jeong — java의 log4j 가 로깅 프레임워크라 주장했었고 오랫동안 사용해서 아무 생각없이 제목에 프레임워크를 썼네요. 말씀대로 라이브러리가 더 적당한 것 같습니다.](https://disq.us/?url=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D23757072&key=TTTqxRWzW_rRg4qEttyeVw)

- [Powered by Disqus](https://disqus.com/)

- [_✉_구독_✔_](https://disqus.com/embed/comments/?base=default&f=lesstif&t_u=https%3A%2F%2Fwww.lesstif.com%2Fpages%2Fviewpage.action%3FpageId%3D17105804&t_d=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&t_t=%0A%09%20%20%20%20%09%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20mysqldump%20%EB%A1%9C%20db%20backup%20%EB%B0%8F%20load%20%ED%95%98%EA%B8%B0%0A%20%20%20%20%09%20%20%20%20%09&s_o=default#)
- [_d_당신의 사이트에 Disqus 추가하기](https://publishers.disqus.com/engage?utm_source=lesstif&utm_medium=Disqus-Footer)
- [_🔒_개인정보 처리방침](https://help.disqus.com/customer/portal/articles/466259-privacy-policy)
