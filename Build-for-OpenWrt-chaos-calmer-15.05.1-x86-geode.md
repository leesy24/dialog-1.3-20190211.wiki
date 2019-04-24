```
$ export PATH=/opt/toolchain-i386_geode_gcc-4.8-linaro_uClibc-0.9.33.2/bin/:$PATH

$ ./configure --host=i486-openwrt-linux --with-curses-dir=/opt/target-i386_geode_uClibc-0.9.33.2/usr/

$ make

$ i486-openwrt-linux-strip dialog

```
