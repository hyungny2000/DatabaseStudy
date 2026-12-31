\---------------------------------------------
\--  고객명
\---------------------------------------------

create or replace function BSSDBA.scf1(p_src in varchar2)
return varchar2
as
    -- 특수문자 33개(공백->공백, '->' "->'). 숫자 10개. 영대문자 : 26개. 영소문자 : 26개. 한글 : 2350자.
    str varchar2(10000) := '''''  $\]%(\*;<~+,-).#:=>/?@\[!\\^{\_&\`|}/FPZGQHRISJTAKUBLVCMWDNXEOYKdnxeoyfpzgqhrisjtkualvbmwct가나다라마바사아차타카하귀니디리미비시이치티키히고노도로모보소오초토코호거너더러머버서어처꺄커허겨녀뎌려며벼셔여쳐텨켜혀게네데레메베세에체테케헤구누두루무부쇼우추투쿠후그느드르므브스으츠트크흐갸냐댜랴먀뱌샤야챠탸캬햐규뉴듀류뮤뷰슈유츄튜큐휴개내대래매배새애채태재해쵸교챠채체초처차치추츠츄권원뭔훤훤퀀긴닌딘린민빈신인친가간갈감강개견경계고곡공곽교구국군궁궉근금기길김나난남낭내노뇌누단담당대도돈동두마만매맹명모목묘묵문미민박반방배백범변봉부비빈빙사삼상서석선설섭성소손송수순승시신심십아안애야양어엄여연염영예오옥온옹왕요용우운원위유육윤은음이인임자장저전점정제조종좌주준지진차창채천초최추춘탁탄태판팽편평포표풍피필하학한함해허현형호홍화환황후흥절독보';
    v_cck varchar2(10);
    v_cn  number;
    v_out varchar2(1000);
    v_src varchar2(1000);

begin

\---------------------- 문자별 분류 -----------------------------------------------

\------------------------- scrambling logic --------------------------------------------------
\--    v_out := substr(str,sys.dbms_random.value(1,2300), length(p_src));

        v_out := TRANSLATE(p_src,'''''  $\]%(\*;<~+,-).#:=>/?@\[!\\^{\_&\`|}/FPZGQHRISJTAKUBLVCMWDNXEOYKdnxeoyfpzgqhrisjtkualvbmwct가나다라마바사아차타카하귀니디리미비시이림치티키히고노도로모보소오초토코호거너더러머버서어처꺄커허겨녀뎌려며벼셔여쳐텨켜혀게네데레메베세에체테케헤구누두루무부쇼우추투쿠후그느드르므브스으츠트크흐갸냐댜랴먀뱌샤야챠탸캬햐규뉴듀류뮤뷰슈유츄튜큐휴개내대래매배새애채태재해쵸교챠채체초처차치추츠츄권원뭔훤훤퀀긴닌딘린민빈신인친가간갈감강개견경계고곡공곽교구국군궁궉근금기길김나난남낭내노뇌누단담당대도돈동두마만매맹명모목묘묵문미민박반방배백범변봉부비빈빙사삼상서석선설섭성소손송수순승시신심십아안애야양어엄여연염영예오옥온옹왕요용우운원위유육윤은음이인임자장저전점정제조종좌주준지진차창채천초최추춘탁탄태판팽편평포표풍피필하학한함해허현형호홍화환황후흥절독보'
                                ,'''''  .#:=>/$\]%(\*;|}/<~+,-)?@\[!\\^{\_&\`OYKFPZVCMWGQHRISJTAKUBLDNXEwctdnxeokualyfpzgqhrisjtvbm환황후흥절독보가나다라마전점정제조종좌주이준지진차바사아차타카하귀니디리미비시이치티키히고노도로모보소오초토코호거너더러머버서어처꺄커허겨녀뎌려며벼셔여쳐텨켜혀게네데레메베세에체테케헤구누두루무부쇼우추투쿠후그느드르므브스으츠트크흐갸냐댜랴먀뱌샤야챠탸캬햐규뉴듀류뮤뷰슈유츄튜큐휴개내대래매배새애채태재해쵸교챠채체초처차치추츠츄권원뭔훤훤퀀긴닌딘린민빈신인친가간갈감강개견경계고곡공곽교구국군궁궉근금기길김나난남낭내노뇌누단담당대도돈동두마만매맹명모목묘묵문미민박반방배백범변봉부비빈빙사삼상서석선설섭성소손송수순승시신심십아안애야양어엄여연염영예오옥온옹왕요용우운원위유육윤은음이인임자장저창채천초최추춘탁탄태판팽편평포표풍피필하학한함해허현형호홍화');

    return v_out;

exception
when others then
    return null;
\--    return sqlerrm;

end;
/

\---------------------------------------------
\--  서비스 식별 번호
\---------------------------------------------

\--drop function BSSDBA.scf2;
create or replace function BSSDBA.scf2(p_src in varchar2)
return varchar2
as
    srclen number;
    v_out varchar2(100);
    v_cck number;

begin

    srclen := length(p_src);
    v_cck := instr(p_src,'-');
    if p_src is null then
        v_out := '';
    else
        if v_cck=0 then
            v_out := CASE WHEN srclen < 5 THEN p_src
                     ELSE SUBSTR(p_src,1,4)||TRANSLATE(SUBSTR(p_src,5),'1234567890abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ','0471826935ONyzABCDEFGHQRSWwXYZghijUVtklmnopqrsaTuvxIJKLbcdefMP') END;

        else
            v_out := CASE WHEN srclen < 5 THEN p_src
                     ELSE SUBSTR(p_src,1,4)||TRANSLATE(SUBSTR(p_src,5),'1234567890abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ-','0471826935ONyzABCDEFGHQRSWwXYZghijUVtklmnopqrsaTuvxIJKLbcdefMP-') END;

        end if;
    end if;
\--    dbms_output.put_line(v_out);
    return v_out;

exception
when others then
\--    dbms_output.put_line(sqlerrm);
    return sqlerrm;

end;
/
