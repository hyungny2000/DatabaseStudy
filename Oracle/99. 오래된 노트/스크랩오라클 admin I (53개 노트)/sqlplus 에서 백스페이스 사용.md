---
source: http://cleanurmind.tistory.com/82
---
- [Home](http://cleanurmind.tistory.com/)

- [Tag](http://cleanurmind.tistory.com/tag)
- [MediaLog](http://cleanurmind.tistory.com/media)
- [LocationLog](http://cleanurmind.tistory.com/location)
- [Guestbook](http://cleanurmind.tistory.com/guestbook)
- [Admin](http://cleanurmind.tistory.com/admin)
- [Write](http://cleanurmind.tistory.com/admin/entry/post)

[Oracle/SQL](http://cleanurmind.tistory.com/category/Oracle/SQL)

## [sqlplus 에서 백스페이스 사용](http://cleanurmind.tistory.com/82)

출처 : <http://blog.naver.com/juner84?Redirect=Log&logNo=100129462472>

|     |     |
| --- | --- |
|     | sqlplus에서 백스페이스 먹게 하는법<br><br>이걸 정리하려다가 다른거만 정리하고 저장해 버렸다는;;;;<br><br>sqlplus 사용하다가 backspace가 안먹어 화면상아 ^H,  ^?등으로 나오는 경우가 있다. <br><br>대략 난감하다.<br><br>그래서 정리한다. 그리고 환경설정 파일도 정리함<br><br>**\# sqlplus에서 backspace사용법**<br><br>두가지 방법이 이다. <br><br>1) 쉘 환경변수에서(.bash_profile, .profile, .bashrc)에 다음 명령어 추가<br><br>    **stty erase ^H**   <br><br>    -- 여기서 ^H는  키보드로 따로따로 입력하는것이 아니고 쉘상에서 백스페이스를 누르는 것임 ^?도 마찬가지<br><br>        이렇게 하면 세션이 종료되고 다시 시작해도 적용됨, 걍 커맨드 상에서만 입력하면 현재 새션에서만 적용됨<br><br>2) sqlplus에서 **host stty erase ^H**  입력   --이것도 ^H는 마찬가지<br><br>**\# sqlplus의 환경설정 파일 보기**<br><br>sqlplus 환경설정 파일 위치 : **$ORACLE_HOME/sqlplus/admin/glogin.sql**<br><br>sqlplus 의 설정변수 보기 : **SQL> show all**    -- all 위치에 각각의 변수 명을 입력해도 볼수 있음<br><br>ed명령시 에디터 설정하기 : **SQL> define_editor=vi**   --개인적으로 vi가 제일 편함<br><br>**# 오라클 에러 메시지 혹은 기타 메시지의 한글이 깨져보이는 경우**<br><br>  로그인쉘의 **NLS_LANG** 환경변수값을 확인한다. |

<http://cleanurmind.tistory.com/toolbar/popup/abuseReport/?entryId=82>

#### '[Oracle](http://cleanurmind.tistory.com/category/Oracle) > [SQL](http://cleanurmind.tistory.com/category/Oracle/SQL)' 카테고리의 다른 글

|     |     |
| :--- | ---: |
| [SQL*Net 대기 이벤트에 대한 오해](http://cleanurmind.tistory.com/87)  (0) | 2011.08.08 |
| [my_sess_event, show_param, system_event, sesstat, undosize](http://cleanurmind.tistory.com/86)  (0) | 2011.08.08 |
| [sqlplus 에서 백스페이스 사용](http://cleanurmind.tistory.com/82)  (0) | 2011.08.03 |
| [alter 로 Primary key 변경하기](http://cleanurmind.tistory.com/80)  (0) | 2011.08.03 |
| [ORACLE Execution Plan](http://cleanurmind.tistory.com/79)  (0) | 2011.08.03 |
| [DB instance name, sid 확인](http://cleanurmind.tistory.com/68)  (0) | 2011.04.01 |

Posted by NOOPY117
[****1****](http://cleanurmind.tistory.com/82#tb) [****0****](http://cleanurmind.tistory.com/82#rp)

Name Password Homepage

Not signed in

[![[iconPrev.png|72x21]]](http://cleanurmind.tistory.com/83) **[**1**](http://cleanurmind.tistory.com/154) **...** [**60**](http://cleanurmind.tistory.com/86) [**61**](http://cleanurmind.tistory.com/85) [**62**](http://cleanurmind.tistory.com/84) [**63**](http://cleanurmind.tistory.com/83)  [**65**](http://cleanurmind.tistory.com/81) [**66**](http://cleanurmind.tistory.com/80) [**67**](http://cleanurmind.tistory.com/79) [**68**](http://cleanurmind.tistory.com/78) **...** [**139**](http://cleanurmind.tistory.com/2)** [![[iconNext.png|70x23]]](http://cleanurmind.tistory.com/81)

[home](http://cleanurmind.tistory.com/) | [tag](http://cleanurmind.tistory.com/tag) | [media log](http://cleanurmind.tistory.com/media) | [location log](http://cleanurmind.tistory.com/location) | [guestbook](http://cleanurmind.tistory.com/guestbook) | [admin](http://cleanurmind.tistory.com/admin) | [write](http://cleanurmind.tistory.com/admin/entry/post)
[NOOPY117](http://cleanurmind.tistory.com/)'s Blog is powered by [Daum](http://daum.net/)/designed by [Tistory](http://www.tistory.com/)
