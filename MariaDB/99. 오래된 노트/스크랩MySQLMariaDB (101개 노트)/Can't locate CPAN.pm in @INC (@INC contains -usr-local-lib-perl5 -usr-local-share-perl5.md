---
source: https://stackoverflow.com/questions/16321197/cant-locate-cpan-pm-in-inc-inc-contains-usr-local-lib-perl5-usr-local-sha
---
11

I tried to install some modules to a new server (fedora core 18) but I'm betting this error:

`Can't locate CPAN.pm in @INC (@INC contains: /usr/local/lib/perl5 /usr/local/share/perl5 /usr/lib/perl5/vendor_perl /usr/share/perl5/vendor_perl /usr/lib/perl5 /usr/share/perl5 .). BEGIN failed--compilation aborted.`

The module I need to install is : XML/Writer.pm

because I'm getting this error:

`Can't locate XML/Writer.pm in @INC (@INC contains: /usr/local/lib/perl5 /usr/local/share/perl5 /usr/lib/perl5/vendor_perl /usr/share/perl5/vendor_perl /usr/lib/perl5 /usr/share/perl5 .`

Any of you knows why or how can I fix this errors?

[linux](https://stackoverflow.com/questions/tagged/linux) [perl](https://stackoverflow.com/questions/tagged/perl) [perl5](https://stackoverflow.com/questions/tagged/perl5) [fedora-core](https://stackoverflow.com/questions/tagged/fedora-core)

[share](https://stackoverflow.com/q/16321197)|[improve this question](https://stackoverflow.com/posts/16321197/edit)

asked May 1 '13 at 15:30
[![[b69fe2c4b16b4fd837fe29f498c5d727.png|32x32]]](https://stackoverflow.com/users/2079795/helenam)
[HelenaM](https://stackoverflow.com/users/2079795/helenam)
**713**42238

## 1 Answer

[active](https://stackoverflow.com/questions/16321197/cant-locate-cpan-pm-in-inc-inc-contains-usr-local-lib-perl5-usr-local-sha?answertab=active#tab-top) [oldest](https://stackoverflow.com/questions/16321197/cant-locate-cpan-pm-in-inc-inc-contains-usr-local-lib-perl5-usr-local-sha?answertab=oldest#tab-top) [votes](https://stackoverflow.com/questions/16321197/cant-locate-cpan-pm-in-inc-inc-contains-usr-local-lib-perl5-usr-local-sha?answertab=votes#tab-top)

27
![[embedded 14.svg]]

Some OS distributions cut out pieces of the core Perl distributions. In this case, it appears that the very tool to install modules was gutted out, so you need to get the OS to install it.

Try to install CPAN using

`yum -y install perl-CPAN`

and then use `cpan` command to install the required modules

`cpan XML::Writer`

[share](https://stackoverflow.com/a/16321351)|[improve this answer](https://stackoverflow.com/posts/16321351/edit)

[edited May 1 '13 at 15:45](https://stackoverflow.com/posts/16321351/revisions)
[![[b2cf53d5a3d25f95c0db4e025aed4153.png|32x32]]](https://stackoverflow.com/users/589924/ikegami)
[ikegami](https://stackoverflow.com/users/589924/ikegami)
**268k**11181407

answered May 1 '13 at 15:38
[![[5d7dd187ae1f4400664cbc0e66c8a2ce.jpeg|32x32]]](https://stackoverflow.com/users/546205/miguel-prz)
[Miguel Prz](https://stackoverflow.com/users/546205/miguel-prz)
**12.1k**2132

		1
	
	Fedora is famous for chopping core `perl` into many different RPMs. That's why I like to always use perlbrew. – [friedo](https://stackoverflow.com/users/20745/friedo) [May 1 '13 at 17:10](https://stackoverflow.com/questions/16321197/cant-locate-cpan-pm-in-inc-inc-contains-usr-local-lib-perl5-usr-local-sha#comment23374636_16321351)
	

## Your Answer

### Sign up or [log in](https://stackoverflow.com/users/login?ssrc=question_page&returnurl=https%3a%2f%2fstackoverflow.com%2fquestions%2f16321197%2fcant-locate-cpan-pm-in-inc-inc-contains-usr-local-lib-perl5-usr-local-sha%23new-answer)

![[embedded 15.svg]] Sign up using Google
![[embedded 16.svg]] Sign up using Facebook
![[embedded 17.svg]] Sign up using Email and Password

### Post as a guest

Name

Email

Required, but never shown

By clicking "Post Your Answer", you agree to our [terms of service](https://stackoverflow.com/legal/terms-of-service/public), [privacy policy](https://stackoverflow.com/legal/privacy-policy) and [cookie policy](https://stackoverflow.com/legal/cookie-policy)

## Not the answer you're looking for? Browse other questions tagged [linux](https://stackoverflow.com/questions/tagged/linux) [perl](https://stackoverflow.com/questions/tagged/perl) [perl5](https://stackoverflow.com/questions/tagged/perl5) [fedora-core](https://stackoverflow.com/questions/tagged/fedora-core) or [ask your own question](https://stackoverflow.com/questions/ask).
