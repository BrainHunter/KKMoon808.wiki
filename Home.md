Welcome to the KKMoon808 wiki!

Here i will document all the things i discovered while playing around with the KKMoon808 i got cheap from ebay.

# Why:
First of all, its interresting to play around with such devices ;-)
Then there is this cloud/p2p thing, which can not be very secure and we all want to prevent others to see our ip camera video. (In fact there is a plaintext protocol between the App and the camera which is very similar to this: [how-i-hacked-my-ip-camera](https://jumpespjump.blogspot.com/2015/09/how-i-hacked-my-ip-camera-and-found.html). And yes, when configuring your wifi password it is send plaintext to the camera!) 


# Technical Specs
* Linux-3.0.8 - gcc version 4.4.1 (Hisilicon_v100(gcc4.4-290+uclibc_0.9.32.1+eabi+linuxpthread)
* Flash: 8MB "W25Q64FV"
* RAM: 64MB?? (34MB for Linux)
* CPU:   
ARM926EJ-S [41069265] revision 5 (ARMv5TEJ)  
Machine: hi3518   
* CameraSensor: ov9712 (720p) 
* 10/100MB Ethernet
* Wifi
* 2Way Audio (with the App)

# What is known so far
* UBoot password is ****** (yes 6 times "*")
* root access over serial port. auto login.
* root password is "", blank, nothing, just press enter ;-)   
* telnet server can be started from the serial terminal. i have not made a change to the camera yet.
* image streaming:  
720p: rtsp://%ipaddress%/0/   
640x480: rtsp://%ipaddress%/1/  
* snapshot http://%ipaddress%/snapshot/image0.jpg
* pan / tilt and image settings by http get request


## Flash Layout:
```# cat /proc/mtd
dev:    size   erasesize  name
mtd0: 00030000 00010000 "boot"
mtd1: 00150000 00010000 "kernel"
mtd2: 00200000 00010000 "system"
mtd3: 00080000 00010000 "data"
mtd4: 00400000 00010000 "app"
```



