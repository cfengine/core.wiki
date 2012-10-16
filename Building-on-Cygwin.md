Requirements:
* make
* gcc
* libdb4.5
* libdb4.5-devel
* openssl-devel
* libpcrew-devel
* bison
* flex
* Tokyo Cabinet or QDBM and use ./autgen.sh --with-qdbm=/usr/local/include
* libpq3 (See note 2)

Notes during my attempt:
* As of 10/12/12 you have to pull or use [zzamboni:fix/cygwin_compile](https://github.com/zzamboni/core/tree/fix/cygwin_compile)

* I got an error message when running the execubles: Unable to load library: ? (Literally a question mark). [Running strace](http://cygwin.com/ml/cygwin/2010-10/msg00139.html) (cf-keys.exe for example) I got the message: unable to load cygpq.dll. So I got that from cygwin and it worked.

Steps:
* ./autogen.sh
* make; (If you get an error when it starts building the docs, just keeping 'make'ing, it may bypass it and complete the build- related to note 2 above)
* make install

