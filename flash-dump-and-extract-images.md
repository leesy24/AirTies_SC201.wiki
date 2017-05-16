## Install and configure tftp server on Linux host

@ ex. 192.168.10.22

```
$ sudo apt-get install tfpt-hpa
```

참고: https://help.ubuntu.com/community/TFTP


## Connect Serial terminal

## Dump flash images
@ SC201
```
# cat /proc/mtd 
dev:    size   erasesize  name
mtd0: 00020000 00010000 "cfe"
mtd1: 00020000 00010000 "nvram"
mtd2: 00010000 00010000 "Config"
mtd3: 00010000 00010000 "ASD"
mtd4: 002e2540 00010000 "RootFS"
mtd5: 00800000 00010000 "FlashAll"
# dmesg
Linux version 2.6.22 (buildbot@tiny03) (gcc version 4.2.3) #1 Fri Jul 13 10:20:08 EEST 2012
CPU revision is: 00019749
Found an ST compatible serial flash with 128 64KB blocks; total size 8MB
Determined physical RAM map:
 memory: 02000000 @ 00000000 (usable)
...
4 cmdlinepart partitions found on MTD device sflash
Found 4  partitions
Creating 4 MTD partitions on "sflash":
0x00000000-0x00020000 : "cfe"
0x00020000-0x00040000 : "nvram"
0x00040000-0x00050000 : "Config"
0x00050000-0x00060000 : "ASD"
MK: rootfs at: 0x0014DAC0, size: 0x002E2540, end: 0x00430000
Creating 1 MTD partitions on "sflash":
0x0014dac0-0x00430000 : "RootFS"
mtd: partition "RootFS" doesn't start on an erase block boundary -- force read-only
Creating 1 MTD partitions on "sflash":
0x00000000-0x00800000 : "FlashAll"
...
VFS: Mounted root (squashfs filesystem) readonly.
...
# cd /tmp
# cp /dev/mtdblock5 FlashAll.bin
# tftp -p -l FlashAll.bin 192.168.10.22

```

## Install binwalk on Linux host
https://github.com/devttys0/binwalk/wiki/Quick-Start-Guide
deps.sh 실행중 설치할 수 없는 패키지가 있어 실행이 중단되면 deps.sh의 내용 중 해당 패키지를 삭제하고 deps.sh를 다시 실행한다.

## Extract images on Linux host
```
$ cd /tftpboot
$ binwalk -e FlashAll.bin

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
43076         0xA844          LZMA compressed data, properties: 0x5D, dictionary size: 8388608 bytes, uncompressed size: 227392 bytes
393216        0x60000         LZMA compressed data, properties: 0x5D, dictionary size: 65536 bytes, uncompressed size: 2781364 bytes
1366592       0x14DA40        uImage header, header size: 64 bytes, header CRC: 0xDC1B224B, created: 2012-07-13 07:24:04, image size: 973330 bytes, Data Address: 0x80060000, Entry Point: 0x80060000, data CRC: 0x6D9D4E4A, OS: Linux, CPU: MIPS, image type: OS Kernel Image, compression type: gzip, image name: "Linux Kernel Image"
1366656       0x14DA80        uImage header, header size: 64 bytes, header CRC: 0x801E08C5, created: 2012-07-13 07:24:04, image size: 2723840 bytes, Data Address: 0x0, Entry Point: 0x0, data CRC: 0xD54AC53, OS: Linux, CPU: MIPS, image type: Filesystem Image, compression type: lzma, image name: "SC201 RootFS"
1366720       0x14DAC0        Squashfs filesystem, little endian, non-standard signature, version 3.0, size: 2722513 bytes, 279 inodes, blocksize: 65536 bytes, created: 2012-07-13 07:24:03
4390912       0x430000        LZMA compressed data, properties: 0x5D, dictionary size: 65536 bytes, uncompressed size: 2781364 bytes
5364288       0x51DA40        uImage header, header size: 64 bytes, header CRC: 0xDC1B224B, created: 2012-07-13 07:24:04, image size: 973330 bytes, Data Address: 0x80060000, Entry Point: 0x80060000, data CRC: 0x6D9D4E4A, OS: Linux, CPU: MIPS, image type: OS Kernel Image, compression type: gzip, image name: "Linux Kernel Image"
5364352       0x51DA80        uImage header, header size: 64 bytes, header CRC: 0x801E08C5, created: 2012-07-13 07:24:04, image size: 2723840 bytes, Data Address: 0x0, Entry Point: 0x0, data CRC: 0xD54AC53, OS: Linux, CPU: MIPS, image type: Filesystem Image, compression type: lzma, image name: "SC201 RootFS"
5364416       0x51DAC0        Squashfs filesystem, little endian, non-standard signature, version 3.0, size: 2722513 bytes, 279 inodes, blocksize: 65536 bytes, created: 2012-07-13 07:24:03

$ ls -al _FlashAll.bin.extracted/
total 30864
drwxrwxr-x  4 leesy leesy    4096 May 16 15:11 .
drwxrwxrwx  4 root  root     4096 May 16 15:11 ..
-rw-rw-r--  1 leesy leesy 2722513 May 16 15:11 14DAC0.squashfs
-rw-rw-r--  1 leesy leesy 2781364 May 16 15:11 430000
-rw-rw-r--  1 leesy leesy 3997696 May 16 15:11 430000.7z
-rw-rw-r--  1 leesy leesy 2722513 May 16 15:11 51DAC0.squashfs
-rw-rw-r--  1 leesy leesy 2781364 May 16 15:11 60000
-rw-rw-r--  1 leesy leesy 7995392 May 16 15:11 60000.7z
-rw-rw-r--  1 leesy leesy  227392 May 16 15:11 A844
-rw-rw-r--  1 leesy leesy 8345532 May 16 15:11 A844.7z
drwxr-xr-x 12 leesy leesy    4096 Jul 13  2012 squashfs-root
drwxr-xr-x 12 leesy leesy    4096 Jul 13  2012 squashfs-root-0

```
