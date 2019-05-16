```
$ export PATH=/opt/toolchain-x86_64_gcc-4.8-linaro_uClibc-0.9.33.2/bin/:$PATH

$ ./configure --host=x86_64-openwrt-linux --with-curses-dir=/opt/target-x86_64_uClibc-0.9.33.2/usr/

$ make

$ x86_64-openwrt-linux-strip dialog

```