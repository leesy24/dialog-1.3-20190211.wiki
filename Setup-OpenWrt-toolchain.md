```
$ wget https://archive.openwrt.org/chaos_calmer/15.05.1/x86/geode/OpenWrt-SDK-15.05.1-x86-geode_gcc-4.8-linaro_uClibc-0.9.33.2.Linux-x86_64.tar.bz2
$ tar -xvf OpenWrt-SDK-15.05.1-x86-geode_gcc-4.8-linaro_uClibc-0.9.33.2.Linux-x86_64.tar.bz2
$ cd OpenWrt-SDK-15.05.1-x86-geode_gcc-4.8-linaro_uClibc-0.9.33.2.Linux-x86_64/staging_dir
$ sudo cp -aR toolchain-i386_geode_gcc-4.8-linaro_uClibc-0.9.33.2 /opt
$ sudo cp -aR target-i386_geode_uClibc-0.9.33.2 /opt
```
```
$ ./scripts/feeds update -a
$ ./scripts/feeds install -a
$ ln -s ../feeds/base/package/utils package/utils
$ make
```
* https://openwrt.org/docs/guide-developer/using_the_sdk
* https://forum.archive.openwrt.org/viewtopic.php?id=65672
* https://dev.archive.openwrt.org/ticket/18552