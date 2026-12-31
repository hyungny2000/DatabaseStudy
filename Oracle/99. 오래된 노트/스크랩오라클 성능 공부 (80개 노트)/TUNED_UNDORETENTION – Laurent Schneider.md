---
source: https://laurentschneider.com/wordpress/2006/08/tuned_undoretention.html
---
Posted on [August 30, 2006](https://laurentschneider.com/wordpress/2006/08/tuned_undoretention.html) by [Laurent Schneider](https://laurentschneider.com/wordpress/author/admin)

# TUNED_UNDORETENTION

How often I did meet _ORA-01555: snapshot too old: rollback segment too small_ ?
I cannot count. On one of the database I am currently administrating it is about once a day.

Back to Oracle 7 and 8, the solution was usually to size the rollback segments _properly_. Using big rollback segments for big jobs, and many small segments for OLTP.

Oracle 9i introduced the automatic undo management. When you meet ORA-01555, just increase the UNDO tablespace (or/and set it autoextensible). Well, how did I read complains from users which used to have tiny rollback segments, and did not understand why the undo tablespace grows to gigabytes in 9i. There is also a parameter, called UNDO_RETENTION, which prevents Oracle from rewritting old extents before it _really_ needs them.

In 10g, you can also force oracle to keep old undo extents up to the UNDO_RETENTION by using

    
    alter tablespace UNDOTBS1 retention guarantee;
    

What I learned today is the TUNED_UNDORETENTION mechanism. By setting UNDO_RETENTION to 0, you enable auto tuned retention. That is, as long as your tablespace can autoextend, you will less probably get an ORA-01555. A recommended lecture is Metalink [Note 240746.1](https://metalink.oracle.com/metalink/plsql/ml2_documents.showDocument?p_database_id=NOT&p_id=240746.1)

Back to my 9i database with ORA-01555, I will try to increase undo_retention to something bigger than

    
    SQL&gt; select max(maxquerylen) from v$undostat; 
     
    MAX(MAXQUERYLEN)
    ----------------
              105047
    

And see how long I will survive until the next ORA-01555…

Categories[Blogroll](https://laurentschneider.com/wordpress/category/blogroll), [dba](https://laurentschneider.com/wordpress/category/dba)

## 10 Replies to “TUNED_UNDORETENTION”

1. **[Laurent Schneider](http://www.blogger.com/profile/9249547)**
	[August 30, 2006 at 15:34](https://laurentschneider.com/wordpress/2006/08/tuned_undoretention.html#comment-306)
	
	I have posted feedback to metalink because the document contains errors.
	
	One of them is :
	_undo_retention = 0 Which is default value in 10g_
	
	Of course the default is 900
	
	select NAME,VALUE,ISDEFAULT
	from v$parameter2
	where name=’undo_retention’;
	
	NAME VALUE ISDEFAULT
	————– —– ———
	undo_retention 900 TRUE
	
2. **[Laurent Schneider](http://www.blogger.com/profile/9249547)**
	[August 31, 2006 at 13:43](https://laurentschneider.com/wordpress/2006/08/tuned_undoretention.html#comment-307)
	
	the document has been removed from metalink yet.
	
3. **[Laurent Schneider](http://www.blogger.com/profile/9249547)**
	[September 1, 2006 at 14:23](https://laurentschneider.com/wordpress/2006/08/tuned_undoretention.html#comment-308)
	
	the document has been editted
	
4. **[yas](http://www.blogger.com/profile/8861892)**
	[September 5, 2006 at 14:41](https://laurentschneider.com/wordpress/2006/08/tuned_undoretention.html#comment-309)
	
	_By setting UNDO_RETENTION to 0, you enable auto tuned retention_
	
	As far as I know tuned undo retention is enabled by default. Setting the undo_retention acts as a minimal threshold.
	
	There is a difference in the tuned undo retention value between fixed size undo tablespaces and autoextend enabled tablespaces. From the 10G Release 2 Administrator’s Guide:
	
	_If the undo tablespace is
	configured with the AUTOEXTEND option, undo retention tuning is slightly different. In
	this case, the database tunes the undo retention period to be slightly longer than the
	longest-running query on the system at that time._
	
	_Undo Retention Tuning and Alert Thresholds For a fixed size undo tablespace, the
	database calculates the maximum undo retention period based on database statistics
	and on the size of the undo tablespace. For optimal undo management, rather than
	tuning based on 100% of the tablespace size, the database tunes the undo retention
	period based on 85% of the tablespace size, or on the warning alert threshold
	percentage for space used, whichever is lower. (The warning alert threshold defaults to
	85%, but can be changed.) Therefore, if you set the warning alert threshold of the undo
	tablespace below 85%, this may reduce the tuned length of the undo retention period._
	
5. **lutz_hartmann**
	[September 6, 2006 at 18:59](https://laurentschneider.com/wordpress/2006/08/tuned_undoretention.html#comment-310)
	
	Hi Laurent,
	I would like to point out a brilliant presentation from Oracle Open World by Munghees Minhas (principle product manager) on UNDO MANAGEMENT amoung other topics on OTN:
	<http://www.oracle.com/technology/products/manageability/database/pdf/ow04/1241_minhas_pres.pdf>
	
	\=;-)
	Lutz
	
6. **lutz_hartmann**
	[September 6, 2006 at 19:02](https://laurentschneider.com/wordpress/2006/08/tuned_undoretention.html#comment-311)
	
	uups, sorry for the cutted link,
	here it is in three parts, you must reassemble it!:
	
	<http://www.oracle.com/technology/>
	products/manageability/database/
	pdf/ow04/1241_minhas_pres.pdf
	
	LUTZ
	
7. **lutz_hartmann**
	[September 6, 2006 at 19:05](https://laurentschneider.com/wordpress/2006/08/tuned_undoretention.html#comment-312)
	
	… and here is the white paper which I like even better:
	<http://www.oracle.com/technology/>
	products/manageability/database/pdf/
	ow04/1241_minhas.pdf
	
	\=;-)
	LUTZ
	
8. **[yas](http://www.blogger.com/profile/8861892)**
	[September 8, 2006 at 12:21](https://laurentschneider.com/wordpress/2006/08/tuned_undoretention.html#comment-313)
	
	_here it is in three parts, you must reassemble it!_
	Lutz, you can use tinyurl.com to shorten long urls. You can even use its bookmarklet for Firefox to shorten the url with a single click.
	
9. **[Laurent Schneider](http://www.blogger.com/profile/9249547)**
	[September 8, 2006 at 13:06](https://laurentschneider.com/wordpress/2006/08/tuned_undoretention.html#comment-314)
	
	thanks all for the comments. apart from tinyurl, notice lutz that the link is just “apparently” truncated, that is, if you select it for copy-paste, it will be selected full.
	
	you can also use <a> tags on my blog !
	
10. **lutz_hartmann**
	[September 14, 2006 at 07:55](https://laurentschneider.com/wordpress/2006/08/tuned_undoretention.html#comment-315)
	
	hope you like the papers anyway,
	\=;-)
	

### Leave a Reply

Your email address will not be published.

Comment

Name

Email

Website

![[unknown_filename 6.png|132]]
[![[unknown_filename 5.png|22]]](https://laurentschneider.com/wordpress/2006/08/tuned_undoretention.html#)

CAPTCHA Code\*

## Post navigation

[Previous PostPrevious Linux 9.2.0.8 is out](https://laurentschneider.com/wordpress/2006/08/linux-9208-is-out.html)
[Next PostNext Tom Kyte in France, Switzerland and Austria](https://laurentschneider.com/wordpress/2006/09/tom-kyte-in-france-switzerland-and-austria.html)
