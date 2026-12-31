---
source: https://support.oracle.com/epmos/faces/SearchDocDisplay?_adf.ctrl-state=127pkjt1x5_9&_afrLoop=1915623136873
---
<div class="joplin-table-wrapper"><table style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;overflow:hidden;"><tbody><tr><td style="overflow:hidden;vertical-align:top;"><div style="overflow:auto;"><div><span style="font-size:small;color:Black;"><h2><u><font color="#330099" style="font-family:inherit;">"V$OPEN_CURSOR" Reference Note</font></u></h2><ul><li>The information here contains the view description from the Oracle9<i>i</i> documentation along with any additional <a href="https://support.oracle.com/epmos/faces/SearchDocDisplay?_adf.ctrl-state=127pkjt1x5_9&amp;_afrLoop=1915623136873#SUPPORT">Support / Historical Notes</a> related to this view.</li><li>Earlier versions of Oracle may not include all columns.</li></ul><h3><u><i>Oracle9i Information</i></u></h3><ul><li><a name="989042"></a><p>This view lists cursors that each user session currently has opened and parsed.</p><a name="989086"><p></p><table border="1" width="100%" cellpadding="3" cellspacing="0" dir="ltr" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;"><thead><tr><th align="left" valign="bottom"><a name="989045"></a><font face="Arial, Helvetica, sans-serif" style="font-family:inherit;"><strong>Column</strong></font>&nbsp;</th><th align="left" valign="bottom"><a name="989047"></a><font face="Arial, Helvetica, sans-serif" style="font-family:inherit;"><strong>Datatype</strong></font>&nbsp;</th><th align="left" valign="bottom"><a name="989049"></a><font face="Arial, Helvetica, sans-serif" style="font-family:inherit;"><strong>Description</strong></font>&nbsp;</th></tr></thead><tbody><tr align="LEFT" valign="TOP"><td><a name="989051"></a><p><code>SADDR</code>&nbsp;</p></td><td><a name="989053"></a><p><code>RAW</code>&nbsp;</p></td><td><a name="989055"></a><p>Session address&nbsp;</p></td></tr><tr align="LEFT" valign="TOP"><td><a name="989057"></a><p><code>SID</code>&nbsp;</p></td><td><a name="989059"></a><p><code>NUMBER</code>&nbsp;</p></td><td><a name="989061"></a><p>Session identifier&nbsp;</p></td></tr><tr align="LEFT" valign="TOP"><td><a name="989063"></a><p><code>USER_NAME</code>&nbsp;</p></td><td><a name="989065"></a><p><code>VARCHAR2(30)</code>&nbsp;</p></td><td><a name="989067"></a><p>User that is logged in to the session&nbsp;</p></td></tr><tr align="LEFT" valign="TOP"><td><a name="989069"></a><p><code>ADDRESS </code>&nbsp;</p></td><td><a name="989071"></a><p><code>RAW</code>&nbsp;</p></td><td><a name="989073"></a><p>Used with <code>HASH_VALUE</code> to identify uniquely the SQL statement being executed in the session&nbsp;</p></td></tr><tr align="LEFT" valign="TOP"><td><a name="989075"></a><p><code>HASH_VALUE </code>&nbsp;</p></td><td><a name="989077"></a><p><code>NUMBER</code>&nbsp;</p></td><td><a name="989079"></a><p>Used with <code>ADDRESS</code> to identify uniquely the SQL statement being executed in the session&nbsp;</p></td></tr><tr align="LEFT" valign="TOP"><td><a name="989081"></a><p><code>SQL_TEXT</code>&nbsp;</p></td><td><a name="989083"></a><p><code>VARCHAR2(60)</code>&nbsp;</p></td><td><a name="989085"></a><p>First 60 characters of the SQL statement that is parsed into the open cursor&nbsp;</p></td></tr></tbody></table><table width="100%" cellpadding="3" cellspacing="0" dir="ltr" style="font-size:inherit;font-weight:inherit;font-style:inherit;font-variant:inherit;"><tbody><tr align="LEFT" valign="TOP"><td></td></tr></tbody></table></a></li></ul><hr align="center" width="30%"><a name="SUPPORT"><h3><u><i>Support and Historical Notes for "V$OPEN_CURSOR"</i></u></h3><pre>  <b>View Definition:</b>
    Use the following SQL to see the view definition of the related GV$ view:

      <code>SELECT view_definition FROM v$fixed_view_definition
       WHERE view_name='GV$OPEN_CURSOR';</code>

  <b>Useful Join Columns:</b>
    SID    - Join to <b>&lt;&lt;View:V$SESSION&gt;&gt; . SID</b>
    SADDR  - Join to <b>&lt;&lt;View:V$SESSION&gt;&gt; . SADDR</b>
    ( ADDRESS,HASH_VALUE ) - Join to <b>&lt;&lt;View:V$SQL&gt;&gt; . ( ADDRESS,HASH_VALUE )</b>
    ( ADDRESS,HASH_VALUE ) - Join to <b>&lt;&lt;View:V$SQLTEXT&gt;&gt; . ( ADDRESS,HASH_VALUE )</b>
    

  <b>Support Notes:</b>


  <b>Known Issues:</b>


  <b>Articles:</b>
</pre></a></span></div></div></td></tr></tbody></table></div>
