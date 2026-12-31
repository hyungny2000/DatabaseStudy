altibase의 경우 라이센스가 만료되면 재기동이 되지 않기 때문에, sptcrisdb01 라이센스 교체 방법을 공유하려 합니다.
1\. 라이센스 파일 위치 ($ALTIBASE_HOME/conf/license)

(NBSS-PRD)\[altibase@sptcrisdb03 ~\]$ cd $ALTIBASE_HOME
(NBSS-PRD)\[altibase@sptcrisdb03 altibase_home\]$ ls
admin   arch_logs  bin   conf_org  global   install  logs  README      sample      trc
APatch  audit      conf  dbs       include  lib      msg   report.txt  thirdparty  Uninstall ALTIBASE HDB Server 6.3.1.8.1.desktop
(NBSS-PRD)\[altibase@sptcrisdb03 altibase_home\]$ cd conf
(NBSS-PRD)\[altibase@sptcrisdb03 conf\]$ pwd
/dbms/altibase_home/conf
(NBSS-PRD)\[altibase@sptcrisdb03 conf\]$ ls
aexport.properties         altibase.properties           altibase.properties_org     altibase_user.env   license
aexport.properties.sample  altibase.properties_20160819  altibase.properties.sample  dblink.conf.sample  syspassword
(NBSS-PRD)\[altibase@sptcrisdb03 conf\]$ cat license
#BA65AB43AD0B8A1B60D4B5E668DF4A936D320ED5F715CDB6146BE6371A290DE2
#BA65AB43AD0B8A1B60D4B5E668DF4A93328F23B468CD4C6AB8401F1DE4E7EFD5
#BA65AB43AD0B8A1B60D4B5E668DF4A938745B67C16249BB931C9BC80FAA67929
#006DC6FD186CD8ACF6E3823B9DA8E664FF5E319589651DA5F61C464B0555B316
006DC6FD186CD8ACDE8F4429CA8B222FE89AD9F7A96651E0AD0691AF339990B8
006DC6FD186CD8ACDE8F4429CA8B222FE89AD9F7A96651E0AD0691AF339990B8
숫자와 영문이 뒤섞여 있는 이 한줄짜리가 라이센스 코드입니다. 새 코드를 발급받아 기존의 것은 #으로 주석처리하고
맨 마지막 줄에 덧붙이면 라이센스 교체는 끝입니다. 다음은 발급 방법입니다. 인터넷이 되어야 합니다.
2\. 발급방법
1) [support.altibase.com](http://support.altibase.com/)으로 접속 후 로그인합니다.
2) 홈페이지 상단의 \[다운로드\]-\[라이센스 발급\]을 클릭합니다.
3) Altibase Version, OS Type, OS Bit를 정확히 입력합니다. 인벤토리를 참고하거나 담당자 분께 문의해야 합니다.
4) Mac Address를 입력합니다. 홈페이지에 Mac Address 확인 방법을 클릭하면 볼 수 있으며, 저 같은 경우 eth0의 Mac Address를 입력했습니다.
5) 입력 완료 후 Submit 버튼을 클릭하면 라이센스 코드를 받을 수 있습니다.
3\. 라이센스 관련 특이사항
1) DB구동 중에도 라이센스 코드 교체가 가능합니다. DB기동시 한 번만 읽기 때문입니다.
감사합니다.
오현근 드림
