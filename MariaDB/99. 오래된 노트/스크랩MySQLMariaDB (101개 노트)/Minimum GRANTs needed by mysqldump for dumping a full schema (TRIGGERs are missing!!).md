---
source: https://stackoverflow.com/questions/8658996/minimum-grants-needed-by-mysqldump-for-dumping-a-full-schema-triggers-are-miss
---
# [Minimum GRANTs needed by mysqldump for dumping a full schema? (TRIGGERs are missing!!)](https://stackoverflow.com/questions/8658996/minimum-grants-needed-by-mysqldump-for-dumping-a-full-schema-triggers-are-miss)

[Ask Question](https://stackoverflow.com/questions/ask)

 61  [favorite](https://stackoverflow.com/questions/8658996/minimum-grants-needed-by-mysqldump-for-dumping-a-full-schema-triggers-are-miss#)
**14**

I have a MySQL user called _dump_ with the following perms:

``GRANT USAGE ON *.* TO 'dump'@'%' IDENTIFIED BY ... GRANT SELECT, LOCK TABLES ON `mysql`.* TO 'dump'@'%' GRANT SELECT, LOCK TABLES ON `myschema`.* TO 'dump'@'%'``

I want to dump all data (included triggers and procedures) using the _dump_ user. I call mysqldump in the following way:

`mysqldump -u dump -p --routines --triggers --quote-names --opt \     --add-drop-database --databases myschema > myschema.sql`

Everything is OK with the dumped file except for the **triggers, they are missing**!!

The triggers are dumped correctly if I try mysqldump with _root_ MySQL user:

`mysqldump -u root -p --routines --triggers --quote-names --opt \     --add-drop-database --databases myschema > myschema.sql`

So, I guess it is a perms issue... what are the **extra grants my _dump_ MySQL user needs for doing the full dump correctly?**

[mysql](https://stackoverflow.com/questions/tagged/mysql) [database](https://stackoverflow.com/questions/tagged/database) [mysqldump](https://stackoverflow.com/questions/tagged/mysqldump) [database-backups](https://stackoverflow.com/questions/tagged/database-backups) [grant](https://stackoverflow.com/questions/tagged/grant)

[share](https://stackoverflow.com/q/8658996)|[improve this question](https://stackoverflow.com/posts/8658996/edit)

[edited Oct 20 '15 at 17:27](https://stackoverflow.com/posts/8658996/revisions)

asked Dec 28 '11 at 17:10
[![[4170b2c8f0a8c6596b2bd04f2a3ee06d.jpeg|32x32]]](https://stackoverflow.com/users/799519/emilio-nicol%c3%a1s)
[Emilio Nicolás](https://stackoverflow.com/users/799519/emilio-nicol%c3%a1s)
**1,054**21326

## 3 Answers

[active](https://stackoverflow.com/questions/8658996/minimum-grants-needed-by-mysqldump-for-dumping-a-full-schema-triggers-are-miss?answertab=active#tab-top) [oldest](https://stackoverflow.com/questions/8658996/minimum-grants-needed-by-mysqldump-for-dumping-a-full-schema-triggers-are-miss?answertab=oldest#tab-top) [votes](https://stackoverflow.com/questions/8658996/minimum-grants-needed-by-mysqldump-for-dumping-a-full-schema-triggers-are-miss?answertab=votes#tab-top)

 85  accepted

Assuming by full dump you also mean the `VIEW`s and the `EVENT`s, you would need:

``GRANT USAGE ON *.* TO 'dump'@'%' IDENTIFIED BY ...; GRANT SELECT, LOCK TABLES ON `mysql`.* TO 'dump'@'%'; GRANT SELECT, LOCK TABLES, SHOW VIEW, EVENT, TRIGGER ON `myschema`.* TO 'dump'@'%';``

and if you have `VIEW`s that execute a function, then unfortunately you also need `EXECUTE`.

My own problem is: why do I need `SELECT` if I only want to make a no-data dump?

[share](https://stackoverflow.com/a/18352339)|[improve this answer](https://stackoverflow.com/posts/18352339/edit)

[edited Jul 27 '15 at 16:37](https://stackoverflow.com/posts/18352339/revisions)
[![[035467770d62d867f62487dc025f043d.png|32x32]]](https://stackoverflow.com/users/2357837/chronotrigger)
[ChronoTrigger](https://stackoverflow.com/users/2357837/chronotrigger)
**5,508**2241

answered Aug 21 '13 at 8:22
[![[adba0c88151c266923dc729dd3af6207.jpeg|32x32]]](https://stackoverflow.com/users/535229/jannes)
[Jannes](https://stackoverflow.com/users/535229/jannes)
**1,212**1218

		1
	
	For 5.5 and above, you actually don't need TRIGGER privilege to dump trigger code. – [bluecollarcoder](https://stackoverflow.com/users/1553725/bluecollarcoder) [Dec 17 '13 at 23:57](https://stackoverflow.com/questions/8658996/minimum-grants-needed-by-mysqldump-for-dumping-a-full-schema-triggers-are-miss#comment30908978_18352339)
	

		1
	
	I'm using 5.5 and needed the TRIGGER privilege to dump the trigger code. – [heuri](https://stackoverflow.com/users/505675/heuri) [Jul 21 '14 at 11:35](https://stackoverflow.com/questions/8658996/minimum-grants-needed-by-mysqldump-for-dumping-a-full-schema-triggers-are-miss#comment38613785_18352339)
	
		In my case it appears I also need `LOCK TABLES` on the database I am trying to dump itself ... using `5.5.49-MariaDB` – [0xC0000022L](https://stackoverflow.com/users/476371/0xc0000022l) [Sep 15 '16 at 10:15](https://stackoverflow.com/questions/8658996/minimum-grants-needed-by-mysqldump-for-dumping-a-full-schema-triggers-are-miss#comment66333379_18352339)
	

 8 

I found the extra GRANT I needed!!

  ``GRANT TRIGGER ON `myschema`.* TO 'dump'@'%'``

Here you have the reference on the official doc: <http://dev.mysql.com/doc/refman/5.5/en/privileges-provided.html#priv_trigger>

> The TRIGGER privilege enables trigger operations. You must have this privilege for a table to create, drop, or execute triggers for that table.

[share](https://stackoverflow.com/a/8667774)|[improve this answer](https://stackoverflow.com/posts/8667774/edit)

[edited Jul 24 '13 at 23:58](https://stackoverflow.com/posts/8667774/revisions)
[![[fd3f657177633f92c2959e3fe84a6bb0.jpeg|32x32]]](https://stackoverflow.com/users/353985/redochka)
[redochka](https://stackoverflow.com/users/353985/redochka)
**5,487**54054

answered Dec 29 '11 at 12:15
[![[4170b2c8f0a8c6596b2bd04f2a3ee06d.jpeg|32x32]]](https://stackoverflow.com/users/799519/emilio-nicol%c3%a1s)
[Emilio Nicolás](https://stackoverflow.com/users/799519/emilio-nicol%c3%a1s)
**1,054**21326

		3
	
	The name is actually TRIGGER, not TRIGGERS – [thenickdude](https://stackoverflow.com/users/14431/thenickdude) [Jul 6 '12 at 1:10](https://stackoverflow.com/questions/8658996/minimum-grants-needed-by-mysqldump-for-dumping-a-full-schema-triggers-are-miss#comment14955345_8667774)
	

		Even though this may an answer to the author problem, it does not answer the question: "what are the minimum GRANT requirements to do a full dump". For one: EVENT and SHOW VIEW are missing. – [Jannes](https://stackoverflow.com/users/535229/jannes) [Aug 21 '13 at 7:43](https://stackoverflow.com/questions/8658996/minimum-grants-needed-by-mysqldump-for-dumping-a-full-schema-triggers-are-miss#comment26940463_8667774)
	
		For 5.5 and above, you actually don't need `TRIGGER` privilege to dump trigger code. – [bluecollarcoder](https://stackoverflow.com/users/1553725/bluecollarcoder) [Dec 17 '13 at 23:56](https://stackoverflow.com/questions/8658996/minimum-grants-needed-by-mysqldump-for-dumping-a-full-schema-triggers-are-miss#comment30908957_8667774)
	
		5
	
	I use 5.5 and I actually needed it – [Emilio Nicolás](https://stackoverflow.com/users/799519/emilio-nicol%c3%a1s) [Jan 7 '14 at 12:22](https://stackoverflow.com/questions/8658996/minimum-grants-needed-by-mysqldump-for-dumping-a-full-schema-triggers-are-miss#comment31505577_8667774)
	

 1 

I found, that sometime if VIEW DEFINER user does not exist, dump fails.

Change it, as described [there](https://stackoverflow.com/a/19707173/5215544)

[share](https://stackoverflow.com/a/38219099)|[improve this answer](https://stackoverflow.com/posts/38219099/edit)

[edited May 23 '17 at 11:54](https://stackoverflow.com/posts/38219099/revisions)
<https://stackoverflow.com/users/-1/community>
[Community](https://stackoverflow.com/users/-1/community)**♦**
**1**1

answered Jul 6 '16 at 8:06
[![[701302c64731284bda7726a924103ae6.png|32x32]]](https://stackoverflow.com/users/5215544/bazzilio)
[BaZZiliO](https://stackoverflow.com/users/5215544/bazzilio)
**112**5

		Not sure why this was down voted, solved my problem. I had specified definer as `person` instead of `person@localhost`. Thanks! – [stianlik](https://stackoverflow.com/users/1758682/stianlik) [Aug 12 '17 at 10:31](https://stackoverflow.com/questions/8658996/minimum-grants-needed-by-mysqldump-for-dumping-a-full-schema-triggers-are-miss#comment78257018_38219099)
	

## Your Answer

### Sign up or [log in](https://stackoverflow.com/users/login?ssrc=question_page&returnurl=https%3a%2f%2fstackoverflow.com%2fquestions%2f8658996%2fminimum-grants-needed-by-mysqldump-for-dumping-a-full-schema-triggers-are-miss%23new-answer)

Sign up using Google
Sign up using Facebook
Sign up using Email and Password

### Post as a guest

**Name**
**Email**

By posting your answer, you agree to the [privacy policy](https://stackexchange.com/legal/privacy-policy) and [terms of service](https://stackexchange.com/legal/terms-of-service/public).

## Not the answer you're looking for? Browse other questions tagged [mysql](https://stackoverflow.com/questions/tagged/mysql) [database](https://stackoverflow.com/questions/tagged/database) [mysqldump](https://stackoverflow.com/questions/tagged/mysqldump) [database-backups](https://stackoverflow.com/questions/tagged/database-backups) [grant](https://stackoverflow.com/questions/tagged/grant) or [ask your own question](https://stackoverflow.com/questions/ask).

|     |     |
| --- | --- |
| asked | **6 years, 4 months ago** |
| viewed | **46,060 times** |
| active | **[1 year, 10 months ago](https://stackoverflow.com/questions/8658996/minimum-grants-needed-by-mysqldump-for-dumping-a-full-schema-triggers-are-miss?lastactivity)** |

[Looking for a job?](https://stackoverflow.com/jobs)

	[소프트웨어 엔지니어 - 데이터 (신입/경력)
	**DEVSISTERS Corp.**_Seoul, South Korea_
	sqlpython](https://stackoverflow.com/jobs/149365/%EC%86%8C%ED%94%84%ED%8A%B8%EC%9B%A8%EC%96%B4-%EC%97%94%EC%A7%80%EB%8B%88%EC%96%B4-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%8B%A0%EC%9E%85-%EA%B2%BD%EB%A0%A5-devsisters-corp)
	

	[Full Stack Software Engineer
	**PopResearch**_No office location_
	**$55k - $65k**Remote
	sqlamazon-web-services](https://stackoverflow.com/jobs/174172/full-stack-software-engineer-popresearch)
	

#### [70 People Chatting](http://chat.stackoverflow.com/)

### [JavaScript](http://chat.stackoverflow.com/rooms/17)

1 hour ago - [David Kamer](http://chat.stackoverflow.com/users/9260060)
[![[ISj3q.png|23x23]]](http://chat.stackoverflow.com/users/9260060)[![[17f5502f74c9d40b40cc238c9d0ca171.jpeg|23x23]]](http://chat.stackoverflow.com/users/2172566)[![[afc1068910df4dd83c2fc3af0255af11.png|23x23]]](http://chat.stackoverflow.com/users/400654)[![[W45EW.png|23x23]]](http://chat.stackoverflow.com/users/1641685)[![[f9fc3249a341a64ee2721637915cd301.png|23x23]]](http://chat.stackoverflow.com/users/785745)[![[photo.jpg|23x23]]](http://chat.stackoverflow.com/users/5473170)[![[a7a50a9492be737b0c012a839338272a.png|23x23]]](http://chat.stackoverflow.com/users/871050)

### [Python](http://chat.stackoverflow.com/rooms/6)

1 hour ago - [Code-Apprentice](http://chat.stackoverflow.com/users/1440565)
[![[ec430cc01ef4cf4ae63ebbe9e8596f72.png|23x23]]](http://chat.stackoverflow.com/users/1440565)[![[qjltV.png|23x23]]](http://chat.stackoverflow.com/users/5067311)[![[CGNiv.png|23x23]]](http://chat.stackoverflow.com/users/855760)[![[photo 1.jpg|23x23]]](http://chat.stackoverflow.com/users/4099287)[![[72UbV.png|23x23]]](http://chat.stackoverflow.com/users/8372104)[![[GdqQJ.jpg|23x23]]](http://chat.stackoverflow.com/users/4014959)[![[a7fddcdb3bbcaa60147ebe56231c22c1.png|23x23]]](http://chat.stackoverflow.com/users/3781180)

#### Linked

[221](https://stackoverflow.com/q/10169960?lq=1)[MySQL error 1449: The user specified as a definer does not exist](https://stackoverflow.com/questions/10169960/mysql-error-1449-the-user-specified-as-a-definer-does-not-exist?noredirect=1&lq=1)
[16](https://stackoverflow.com/q/33270703?lq=1)[Error (1142) SELECT command denied on session_variables table with mysqldump](https://stackoverflow.com/questions/33270703/error-1142-select-command-denied-on-session-variables-table-with-mysqldump?noredirect=1&lq=1)
[0](https://stackoverflow.com/q/25506662?lq=1)[1045 error when running mysqldump](https://stackoverflow.com/questions/25506662/1045-error-when-running-mysqldump?noredirect=1&lq=1)
[0](https://stackoverflow.com/q/44205149?lq=1)[mysqldump says invalid db and results Got error: 1045:](https://stackoverflow.com/questions/44205149/mysqldump-says-invalid-db-and-results-got-error-1045?noredirect=1&lq=1)
[1](https://stackoverflow.com/q/48216904?lq=1)[which mysql Privileges should I be using for these users?](https://stackoverflow.com/questions/48216904/which-mysql-privileges-should-i-be-using-for-these-users?noredirect=1&lq=1)

#### Related

[395](https://stackoverflow.com/q/105776?rq=1)[How do I restore a dump file from mysqldump?](https://stackoverflow.com/questions/105776/how-do-i-restore-a-dump-file-from-mysqldump?rq=1)
[3](https://stackoverflow.com/q/3999797?rq=1)[How to Exclude Data for Specific Tables](https://stackoverflow.com/questions/3999797/how-to-exclude-data-for-specific-tables?rq=1)
[1025](https://stackoverflow.com/q/4048151?rq=1)[What are the options for storing hierarchical data in a relational database?](https://stackoverflow.com/questions/4048151/what-are-the-options-for-storing-hierarchical-data-in-a-relational-database?rq=1)
[0](https://stackoverflow.com/q/7526957?rq=1)[mysqldump stops before dumping structure](https://stackoverflow.com/questions/7526957/mysqldump-stops-before-dumping-structure?rq=1)
[57](https://stackoverflow.com/q/10352695?rq=1)[Grant all on a specific schema in the db to a group role in PostgreSQL](https://stackoverflow.com/questions/10352695/grant-all-on-a-specific-schema-in-the-db-to-a-group-role-in-postgresql?rq=1)
[0](https://stackoverflow.com/q/15189726?rq=1)[mysqldump, all data including users and permissions](https://stackoverflow.com/questions/15189726/mysqldump-all-data-including-users-and-permissions?rq=1)
[0](https://stackoverflow.com/q/16763342?rq=1)[How to get dump of database if I only have select privileges on it](https://stackoverflow.com/questions/16763342/how-to-get-dump-of-database-if-i-only-have-select-privileges-on-it?rq=1)
[1](https://stackoverflow.com/q/17041538?rq=1)[Mysqldump not working after upgrading to MySQL v5.5, many fixes tried, nothing working](https://stackoverflow.com/questions/17041538/mysqldump-not-working-after-upgrading-to-mysql-v5-5-many-fixes-tried-nothing-w?rq=1)
[2](https://stackoverflow.com/q/27197574?rq=1)[how can I dump mysql table without using mysqldump?](https://stackoverflow.com/questions/27197574/how-can-i-dump-mysql-table-without-using-mysqldump?rq=1)
[0](https://stackoverflow.com/q/41281474?rq=1)[Mysqldump without triggers](https://stackoverflow.com/questions/41281474/mysqldump-without-triggers?rq=1)

#### [Hot Network Questions](https://stackexchange.com/questions?tab=hot)

		[My partner's pregnant with her second child (my first) and shows no emotions. How can I help bring that excitement out of her?](https://parenting.stackexchange.com/questions/33906/my-partners-pregnant-with-her-second-child-my-first-and-shows-no-emotions-ho)

		[How to politely tell my professor that I don't understand anything of her class and that I want a lot of office hours?](https://interpersonal.stackexchange.com/questions/14339/how-to-politely-tell-my-professor-that-i-dont-understand-anything-of-her-class)
		[What do I do when a player doesn't want to listen to me as the DM?](https://rpg.stackexchange.com/questions/122344/what-do-i-do-when-a-player-doesnt-want-to-listen-to-me-as-the-dm)
		[How can I protect my website against bitsquatting?](https://security.stackexchange.com/questions/185435/how-can-i-protect-my-website-against-bitsquatting)
		[Does Congress not have to approve the US withdrawal from the Iran deal?](https://politics.stackexchange.com/questions/30874/does-congress-not-have-to-approve-the-us-withdrawal-from-the-iran-deal)
		[A program that prints the longest substring of s in which the letters occur in alphabetical order](https://codereview.stackexchange.com/questions/194169/a-program-that-prints-the-longest-substring-of-s-in-which-the-letters-occur-in-a)
		[What is special about this electrical outlet?](https://diy.stackexchange.com/questions/138779/what-is-special-about-this-electrical-outlet)
		[Remote desktop connection error after updating Windows 2018/05/08 - CredSSP updates for CVE-2018-0886](https://superuser.com/questions/1321418/remote-desktop-connection-error-after-updating-windows-2018-05-08-credssp-upda)
		[Does kicking a tire off your car from underneath it while it's held up by a stable jack pose safety threats?](https://mechanics.stackexchange.com/questions/54202/does-kicking-a-tire-off-your-car-from-underneath-it-while-its-held-up-by-a-stab)
		[If the Black Sea was disconnected from the Mediterranean, how long would it take to become freshwater?](https://worldbuilding.stackexchange.com/questions/111907/if-the-black-sea-was-disconnected-from-the-mediterranean-how-long-would-it-take)
		[How to address a someone who is constantly offended on my behalf](https://interpersonal.stackexchange.com/questions/14377/how-to-address-a-someone-who-is-constantly-offended-on-my-behalf)
		[Not having to explain my reasons for wanting to keep my last name](https://interpersonal.stackexchange.com/questions/14277/not-having-to-explain-my-reasons-for-wanting-to-keep-my-last-name)
		[Metamagic Distant Spell and AoE spells](https://rpg.stackexchange.com/questions/122372/metamagic-distant-spell-and-aoe-spells)
		[Can baby momma keep father off of birth certificate and deny his name?](https://law.stackexchange.com/questions/28421/can-baby-momma-keep-father-off-of-birth-certificate-and-deny-his-name)
		[PCs want to hire help for fighting a dragon. Will it cheapen the fight if I let them?](https://rpg.stackexchange.com/questions/122215/pcs-want-to-hire-help-for-fighting-a-dragon-will-it-cheapen-the-fight-if-i-let)
		[How did Banner know Dr.Strange?](https://movies.stackexchange.com/questions/88933/how-did-banner-know-dr-strange)
		[DISTINCT clause not working](https://dba.stackexchange.com/questions/206501/distinct-clause-not-working)
		[Where is the lock for a std::atomic?](https://stackoverflow.com/questions/50298358/where-is-the-lock-for-a-stdatomic)
		[Could we see the surface of Venus after the explosion of a H-bomb in its atmosphere?](https://space.stackexchange.com/questions/27193/could-we-see-the-surface-of-venus-after-the-explosion-of-a-h-bomb-in-its-atmosph)
		[Shattering Swords: Aye or Nay?](https://worldbuilding.stackexchange.com/questions/111874/shattering-swords-aye-or-nay)
		[What if government raises kids without parents?](https://philosophy.stackexchange.com/questions/52051/what-if-government-raises-kids-without-parents)
		[Could winged humanoids perch on public transits?](https://worldbuilding.stackexchange.com/questions/112002/could-winged-humanoids-perch-on-public-transits)
		[What is the purpose of "~" in the command "sed 's~ ~~g'"?](https://unix.stackexchange.com/questions/443146/what-is-the-purpose-of-in-the-command-sed-s-g)
		[Spaces around command with empty output](https://tex.stackexchange.com/questions/431168/spaces-around-command-with-empty-output)
[question feed](https://stackoverflow.com/feeds/question/8658996)
