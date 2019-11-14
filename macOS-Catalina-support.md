問題: 32bitアプリの実行ができなくなったため、gocc1などが動かない。
```
$ ../z_tools/gocc1
-bash: ../z_tools/gocc1: Bad CPU type in executable
```

```
$ brew info gcc
gcc: stable 9.2.0 (bottled), HEAD
GNU compiler collection
https://gcc.gnu.org/
/usr/local/Cellar/gcc/9.1.0 (1,461 files, 287MB) *
  Poured from bottle on 2019-05-20 at 13:58:56
From: https://github.com/Homebrew/homebrew-core/blob/master/Formula/gcc.rb
==> Dependencies
Required: gmp ✔, isl ✔, libmpc ✔, mpfr ✔
==> Options
--HEAD
        Install HEAD version
==> Analytics
install: 99,802 (30 days), 296,433 (90 days), 1,002,075 (365 days)
install_on_request: 54,982 (30 days), 148,277 (90 days), 482,844 (365 days)
build_error: 0 (30 days)
```

```
$ brew --prefix gcc
/usr/local/opt/gcc
```

```
$ /usr/local/opt/gcc/bin/gcc-9 --version
gcc-9 (Homebrew GCC 9.1.0) 9.1.0
Copyright (C) 2019 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

```
make GCC=/usr/local/opt/gcc/bin/gcc-9
```

```
make -C ../drv_stdc
make -r cpp0main.obj cc1main.obj cc1pmain.obj drv_stdc.obj
/usr/local/opt/gcc/bin/gcc-9 -c -Os -m32 -o cpp0main.obj cpp0main.c
In file included from /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/usr/include/sys/wait.h:110,
                 from /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/usr/include/stdlib.h:66,
                 from cc1drv.c:1,
                 from cpp0main.c:8:
/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/usr/include/sys/resource.h: In function 'getiopolicy_np':
/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/usr/include/sys/resource.h:443:34: error: expected declaration specifiers before '__OSX_AVAILABLE_STARTING'
  443 | int     getiopolicy_np(int, int) __OSX_AVAILABLE_STARTING(__MAC_10_5, __IPHONE_2_0);
      |                                  ^~~~~~~~~~~~~~~~~~~~~~~~
/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/usr/include/sys/resource.h:449:39: error: expected '=', ',', ';', 'asm' or '__attribute__' before '__OSX_AVAILABLE_STAR
TING'
  449 | int     setiopolicy_np(int, int, int) __OSX_AVAILABLE_STARTING(__MAC_10_5, __IPHONE_2_0);
      |                                       ^~~~~~~~~~~~~~~~~~~~~~~~

```

```
[local] hikalium@t03.z01.hikalium.com: ~/t03/repos/chnos/tolsrc/go_0023s  
$ make GCC=/usr/local/opt/gcc/bin/gcc-9 -C drv_stdc
```