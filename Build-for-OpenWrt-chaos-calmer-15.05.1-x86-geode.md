```
$ export PATH=/opt/toolchain-i386_geode_gcc-4.8-linaro_uClibc-0.9.33.2/bin/:$PATH

$ ./configure --host=i486-openwrt-linux --with-curses-dir=/home/leesy/OpenWrt-org/chaos_calmer_15.05.1/OpenWrt-SDK-15.05.1-x86-geode_gcc-4.8-linaro_uClibc-0.9.33.2.Linux-x86_64/staging_dir/target-i386_geode_uClibc-0.9.33.2/usr/

$ make

$ i486-openwrt-linux-strip dialog

```
