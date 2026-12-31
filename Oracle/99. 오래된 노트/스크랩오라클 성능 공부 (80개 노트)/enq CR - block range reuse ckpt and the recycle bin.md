---
source: http://bryangrenn.blogspot.com/2012/09/enq-cr-block-range-reuse-ckpt-and.html
---
### "enq: CR - block range reuse ckpt" and the recycle bin

I decided to write this blog entry because we ran into an issue over the weekend.  The process that normally runs fine, was running slow.. "like molasses" was the comment from one of the folks.  After digging into an AWR report I found one of the top waits for the sql was
enq: CR - block range reuse ckpt
OK.. what is that, and why ?   I didn't find a whole lot except that it indiciated contention on blocks from multiple processes trying to update blocks.. hmmm..
I looked further in the AWR and saw the top Segment for Logical reads was "RECYCLEBIN$"
and one of the top queries was.
"delete from RecycleBin$ where bo=:1"
Well since the process was finished I did my own test.. I created a tablespace and created an object in it.. dropped the object, added the to table, then dropped the table.. over and over again, until the number of objects in  the tablespace remained constant.  I then created the table again, and started to let it grow (so it would have to free up the recycle bin to get space)... And what I saw in the top 5 wait events was again.....
enq: CR - block range reuse ckpt
I wanted to document this for others that may hit this.. If a search for this wait event brought you to my blog, Please check your recycle bin and make sure that it isn't cleaning itself out to make room causing this wait event ...

Posted by [Bryan Grenn](https://www.blogger.com/profile/04007049262897217651) at [6:21 PM](http://bryangrenn.blogspot.kr/2012/09/enq-cr-block-range-reuse-ckpt-and.html)<https://www.blogger.com/email-post.g?blogID=8368044018734009738&postID=1516805157140940450>
[Email This](https://www.blogger.com/share-post.g?blogID=8368044018734009738&postID=1516805157140940450&target=email)[BlogThis!](https://www.blogger.com/share-post.g?blogID=8368044018734009738&postID=1516805157140940450&target=blog)[Share to Twitter](https://www.blogger.com/share-post.g?blogID=8368044018734009738&postID=1516805157140940450&target=twitter)[Share to Facebook](https://www.blogger.com/share-post.g?blogID=8368044018734009738&postID=1516805157140940450&target=facebook)[Share to Pinterest](https://www.blogger.com/share-post.g?blogID=8368044018734009738&postID=1516805157140940450&target=pinterest)

<https://plus.google.com/share?app=110&url=http%3A%2F%2Fbryangrenn.blogspot.com%2F2012%2F09%2Fenq-cr-block-range-reuse-ckpt-and.html>

|     |     |
| --- | --- |
| Reactions: | [[#\|helful (2)]] [[#\|seen this myself (0)]] [[#\|done before (0)]] |
