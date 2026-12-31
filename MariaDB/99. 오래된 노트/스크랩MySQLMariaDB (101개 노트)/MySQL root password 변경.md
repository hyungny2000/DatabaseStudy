---
source: https://cjh5414.github.io/change-mysql-root-password-mac/
---
# [MySQL root password 변경](https://cjh5414.github.io/change-mysql-root-password-mac/)

## March 18, 2017

__ Reading time ~3 minutes

> mysql의 root 비밀번호를 변경할 때 `update user set password=password('1234') where user='root';` 명령을 입력했는데 `ERROR 1054 (42S22): Unknown column 'password' in 'field list'` 오류가 발생했다면 user table에 `password` 필드가 존재하지 않기 때문이다. `password` 대신 `authentication_string` 필드가 존재할 것이므로 `update user set authentication_string=password('1234') where user='root';` 을 이용하면 된다.

### mysql 접속

    $ mysql -u root -p
    Enter password:
    

### mysql database 선택

    mysql> use mysql;
    Reading table information for completion of table and column names
    You can turn off this feature to get a quicker startup with -A
    
    Database changed
    

### 비밀번호 변경

검색을 해보면 `update user set password=password('1234') where user='root';` 명령을 이용하면 된다고 나와있다.
그대로 복사해서 입력해보면

    mysql>  update user set password=password('1111') where user='root';
    ERROR 1054 (42S22): Unknown column 'password' in 'field list'
    

`password` field 를 찾을 수 없다는 에러 메세지가 출력된다.

확인해보기 위해 user table의 field 들을 출력해봤더니

    mysql> describe user;
    +------------------------+------------------------+------+-----+---------+-------+
    | Field                  | Type                   | Null | Key | Default | Extra |
    +------------------------+------------------------+------+-----+---------+-------+
    | Host                   | char(60)               | NO   | PRI |         |       |
    | User                   | char(32)               | NO   | PRI |         |       |
    | ...                                                                            |
    | authentication_string  | text                   | YES  |     | NULL    |       |
    | password_expired       | enum('N','Y')          | NO   |     | N       |       |
    | password_last_changed  | timestamp              | YES  |     | NULL    |       |
    | password_lifetime      | smallint(5) unsigned   | YES  |     | NULL    |       |
    | account_locked         | enum('N','Y')          | NO   |     | N       |       |
    +------------------------+------------------------+------+-----+---------+-------+
    45 rows in set (0.00 sec)
    

`password` field를 찾을 수 없었다. 대신 `authentication_string` 이라는 field가 존재한다.
위의 명령에서 `password` 대신 `authentication_string`을 업데이트하는 것으로 수정하여 실행하면 제대로 동작한다.

    mysql> update user set authentication_string=password('1234') where user='root';
    Query OK, 1 row affected, 1 warning (0.00 sec)
    Rows matched: 1  Changed: 1  Warnings: 1
    

변경사항을 적용하기 위해 아래 명령을 실행한 후에 종료하면 비밀번호 변경이 완료된다.

    mysql> flush privileges;
    mysql> quit
    Bye
    

[MYSQL](https://cjh5414.github.io/tags/#MYSQL)

- [__ Like](https://www.facebook.com/sharer/sharer.php?u=https://cjh5414.github.io/change-mysql-root-password-mac/)

- [__ Tweet](https://twitter.com/intent/tweet?text=https://cjh5414.github.io/change-mysql-root-password-mac/)
- [__ +1](https://plus.google.com/share?url=https://cjh5414.github.io/change-mysql-root-password-mac/)

- 

- [**jihun's development blog**](https://disqus.com/home/forums/jihuns-development-blog/)
- [로그인](https://disqus.com/embed/comments/?base=default&f=jihuns-development-blog&t_u=https%3A%2F%2Fcjh5414.github.io%2Fchange-mysql-root-password-mac%2F&t_d=MySQL%20root%20password%20%EB%B3%80%EA%B2%BD%20%E2%80%93%20Jihun%27s%20Development%20Blog&t_t=MySQL%20root%20password%20%EB%B3%80%EA%B2%BD%20%E2%80%93%20Jihun%27s%20Development%20Blog&s_o=default#)
- [1](https://disqus.com/home/inbox/)

	[ 추천](https://disqus.com/embed/comments/?base=default&f=jihuns-development-blog&t_u=https%3A%2F%2Fcjh5414.github.io%2Fchange-mysql-root-password-mac%2F&t_d=MySQL%20root%20password%20%EB%B3%80%EA%B2%BD%20%E2%80%93%20Jihun%27s%20Development%20Blog&t_t=MySQL%20root%20password%20%EB%B3%80%EA%B2%BD%20%E2%80%93%20Jihun%27s%20Development%20Blog&s_o=default#)
	
- [⤤ 공유](https://disqus.com/embed/comments/?base=default&f=jihuns-development-blog&t_u=https%3A%2F%2Fcjh5414.github.io%2Fchange-mysql-root-password-mac%2F&t_d=MySQL%20root%20password%20%EB%B3%80%EA%B2%BD%20%E2%80%93%20Jihun%27s%20Development%20Blog&t_t=MySQL%20root%20password%20%EB%B3%80%EA%B2%BD%20%E2%80%93%20Jihun%27s%20Development%20Blog&s_o=default#)

- [인기순](https://disqus.com/embed/comments/?base=default&f=jihuns-development-blog&t_u=https%3A%2F%2Fcjh5414.github.io%2Fchange-mysql-root-password-mac%2F&t_d=MySQL%20root%20password%20%EB%B3%80%EA%B2%BD%20%E2%80%93%20Jihun%27s%20Development%20Blog&t_t=MySQL%20root%20password%20%EB%B3%80%EA%B2%BD%20%E2%80%93%20Jihun%27s%20Development%20Blog&s_o=default#)

토론 시작

- [첨부](https://disqus.com/embed/comments/?base=default&f=jihuns-development-blog&t_u=https%3A%2F%2Fcjh5414.github.io%2Fchange-mysql-root-password-mac%2F&t_d=MySQL%20root%20password%20%EB%B3%80%EA%B2%BD%20%E2%80%93%20Jihun%27s%20Development%20Blog&t_t=MySQL%20root%20password%20%EB%B3%80%EA%B2%BD%20%E2%80%93%20Jihun%27s%20Development%20Blog&s_o=default#)

###### 다음으로 로그인

###### 또는 디스커스에 가입하세요.

?

### Disqus는 토론 네트워크입니다.

- 디스커스는 댓글 내용을 관리하거나 검열하지 않습니다. 이 커뮤니티의 규정은 사이트 자체에서 정한 것입니다.

- 악플러가 되거나 불법 행위를 저지르지 마세요. 그럼 모두가 편해집니다.

[모든 이용약관을 읽으세요](https://docs.disqus.com/kb/terms-and-policies/)

1등으로 댓글 달기

## **jihun's development blog**의 다른 댓글.

- ### [jekyll 블로그에 Disqus 붙이기](https://disq.us/?url=https%3A%2F%2Fcjh5414.github.io&key=NzKZMbBnYgStLapL1tHDOQ)
[* 일년 전](https://disq.us/?url=https%3A%2F%2Fcjh5414.github.io&key=NzKZMbBnYgStLapL1tHDOQ)

[최혜선 — ㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋ 친절하게 번역 ㅋㅋㅋ 감사합니다](https://disq.us/?url=https%3A%2F%2Fcjh5414.github.io&key=NzKZMbBnYgStLapL1tHDOQ)
- ### [Django REST framework 시작하기 – Jihun's Development Blog](https://disq.us/?url=https%3A%2F%2Fcjh5414.github.io%2Fdjango-rest-framework%2F&key=KKMPiMe2E16CWkMLAq3s9Q)
[* 9달 전](https://disq.us/?url=https%3A%2F%2Fcjh5414.github.io%2Fdjango-rest-framework%2F&key=KKMPiMe2E16CWkMLAq3s9Q)

[![[avatar92.jpg|30x30]]

DongHee Kim — 아.. manage.py의 위치에서 경로를 인식해서군요.. pycharm editor창에서는 from myapp import views만 썼을 …](https://disq.us/?url=https%3A%2F%2Fcjh5414.github.io%2Fdjango-rest-framework%2F&key=KKMPiMe2E16CWkMLAq3s9Q)* ### [Python with 구문과 context manager 이해하기 – Jihun's Development Blog](https://disq.us/?url=https%3A%2F%2Fcjh5414.github.io%2Fpython-with%2F&key=Nn_FTn1sudS61-sor90oaQ)
[* 10달 전](https://disq.us/?url=https%3A%2F%2Fcjh5414.github.io%2Fpython-with%2F&key=Nn_FTn1sudS61-sor90oaQ)[최지훈 — file 같은 경우 사용한 뒤에 close 작업을 항상 해줘야하므로 '__exit__()'에 넣어서 사용하기 좋습니다. 그래서 예시로 …](https://disq.us/?url=https%3A%2F%2Fcjh5414.github.io%2Fpython-with%2F&key=Nn_FTn1sudS61-sor90oaQ)* ### [Pipenv으로 Python 프로젝트 관리하기 – Jihun's Development Blog](https://disq.us/?url=https%3A%2F%2Fcjh5414.github.io%2Fhow-to-manage-python-project-with-pipenv%2F&key=ETTU-3yY-3_2RwWecl_2SA)
[* 10달 전](https://disq.us/?url=https%3A%2F%2Fcjh5414.github.io%2Fhow-to-manage-python-project-with-pipenv%2F&key=ETTU-3yY-3_2RwWecl_2SA)[Taewoo Lee — 잘 보고 갑니다~](https://disq.us/?url=https%3A%2F%2Fcjh5414.github.io%2Fhow-to-manage-python-project-with-pipenv%2F&key=ETTU-3yY-3_2RwWecl_2SA)

- [Powered by Disqus](https://disqus.com/)

- [_✉_구독_✔_](https://disqus.com/embed/comments/?base=default&f=jihuns-development-blog&t_u=https%3A%2F%2Fcjh5414.github.io%2Fchange-mysql-root-password-mac%2F&t_d=MySQL%20root%20password%20%EB%B3%80%EA%B2%BD%20%E2%80%93%20Jihun%27s%20Development%20Blog&t_t=MySQL%20root%20password%20%EB%B3%80%EA%B2%BD%20%E2%80%93%20Jihun%27s%20Development%20Blog&s_o=default#)
- [_d_당신의 사이트에 Disqus 추가하기](https://publishers.disqus.com/engage?utm_source=jihuns-development-blog&utm_medium=Disqus-Footer)
- [_🔒_개인정보 처리방침](https://help.disqus.com/customer/portal/articles/466259-privacy-policy)

[Next Post](https://cjh5414.github.io/test-react-onclick-with-jest/)

### [Jest로 React onClick function 테스트 하기](https://cjh5414.github.io/test-react-onclick-with-jest/)

Jest, Enzyme, Sinon.js를 이용하여 React에서 특정 component의 onClick 기능이 잘 동작 하는지를 테스트하는 방법에 대해서 알아보았다.Enzyme의 Full DOM Rendering 테스트 코드의 예시 중 하나...… [Continue reading](https://cjh5414.github.io/test-react-onclick-with-jest/)

#### [Previous Post](https://cjh5414.github.io/django-rest-framework-imagefield/)
[Django REST Framework ImageField 이용하기](https://cjh5414.github.io/django-rest-framework-imagefield/)

Published on March 21, 2017

[All Posts](https://cjh5414.github.io/posts/)
[All Tags](https://cjh5414.github.io/tags/)
