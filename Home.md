Welcome to the KKMoon808 wiki!

Here i will document all the things i discovered while playing around with the KKMoon808 i got cheap from ebay.

# Technical Specs
* Linux-3.0.8 - gcc version 4.4.1 (Hisilicon_v100(gcc4.4-290+uclibc_0.9.32.1+eabi+linuxpthread)
* Flash: 8MB "W25Q64FV"
* RAM: 64MB?? (34MB for Linux)
* CPU: ARM926EJ-S [41069265] revision 5 (ARMv5TEJ)
* Machine: hi3518   
* CameraSensor: ov9712 (720p) 
* 



## Flash Layout:
`# cat /proc/mtd
dev:    size   erasesize  name
mtd0: 00030000 00010000 "boot"
mtd1: 00150000 00010000 "kernel"
mtd2: 00200000 00010000 "system"
mtd3: 00080000 00010000 "data"
mtd4: 00400000 00010000 "app"`