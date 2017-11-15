https://gcc.gnu.org/wiki/DebuggingGCC
https://gcc.gnu.org/install/
http://blog.csdn.net/aquester/article/details/48048081
https://www.douban.com/note/543322671/
https://stackoverflow.com/questions/7412548/error-gnu-stubs-32-h-no-such-file-or-directory-while-compiling-nachos-source

Issues:
gcc4.8 遇到 fatal error: gnu/stubs-32.h: No such file or directory 问题的解决方法
eg. usr/include/gnu/stubs.h:7:27: fatal error: gnu/stubs-32.h: No such file or directory
Fixing:
https://www.douban.com/note/543322671/
https://stackoverflow.com/questions/7412548/error-gnu-stubs-32-h-no-such-file-or-directory-while-compiling-nachos-source
也就是说，在64位系统中GCC/UPC multilib feature可用，但是却没有安装32位的glibc，就会报错（尼玛，为毛要32位的库。。。？）所以解决办法有两个，一个是关闭multilib，一个是安装32位的glibc。
 我选择的是后者。这时候看上面那个图的解决办法，我是Centos 6.5，所以直接把glibc-devel.i686，libstdc++-devel.i686全部安装
 sudo yum install glibc-devel.i686 libstdc++-devel.i686
 然后重新
 ./configure

Steps:
下载解压gcc，我的gcc目录是gcc-4.8.0


进入gcc目录，执行：./contrib/download_prerequisites
这个神奇的脚本文件会帮我们下载那三个依赖的库
configure: error: Building GCC requires GMP 4.2+, MPFR 2.4.0+ and MPC 0.8.0+.

配置、安装那三个依赖的库
由于MPFR依赖GMP，而MPC依赖GMP和MPFR，所以要先安装GMP，其次MPFR，最后才是MPC。
https://gmplib.org/manual/Installing-GMP.html#Installing-GMP
http://www.mpfr.org/mpfr-current/mpfr.html#Installing-MPFR
http://www.multiprecision.org/mpc
http://blog.csdn.net/tianshi0007/article/details/52981360?locationNum=9&fps=1
安装MPC
    tar -zxvf  mpc-1.0.tar.gz  
    cd mpc-1.0                       
    ./configure
    make && make install 


First, we highly recommend that GCC be built into a separate directory from the sources which does not reside within the source tree. This is how we generally build GCC; building where srcdir == gcc-build should still work, but doesn’t get extensive testing; building where gcc-build is a subdirectory of srcdir is unsupported. 
% mkdir gcc-build
% cd gcc-build
% srcdir/configure [options] [target]


../gcc-4.8.5/configure --prefix=/usr/local/gcc-4.8.5 --enable-threads=posix --enable-checking --enable--long-long --enable-languages=c --enable-stage1-languages=c
make STAGE1_CXXFLAGS="-g3 -O0" all-stage1