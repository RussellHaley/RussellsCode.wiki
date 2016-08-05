1. Would love to read your notes on Hummingboard. I am using Wandboard and Wandboard Dual for testing purposes and have been able to get FreeBSD binary image (from the website) loaded and functioning albeit it's way too slow even for rudimentary tasks such as vi (on the Solo). I suspect 512MB is not sufficient. Ultimately, I would like to be able to make a smaller image ourselves but have been having a hell of a time with Crochet

Okay, well I have had overall good success with the dual core pro version of the Solid-Run SOM paired with the "hummingboard" development board with 1 GB of RAM. I don't share your concern about performance as I have run a number of applications and build C applications and run Lua and some other scripts without issue. I would however say that loading anything from SD card is painfully slow (as they are very slow), especially as it turns out FreeBSD reads and writes much slower to an SD card than GNU/Linux does; about 30% slower if I remember correctly (Did anyone ever write a problem report for that?). However, running pkg and even building ports is acceptable for most things. 

My notes are really a list of build steps to create an image myself instead of using crochet. 

You said you have been over the crossbuild and sd card image pages already though. The basic steps I use to build my image are:


1) Build everything. I have a core i7 and an SSD so I load up the jobs with -j10

svn checkout https://svn0.us-west.FreeBSD.org/base/head .../src
OR
svn up .../src

cd /usr/src
make TARGET=arm TARGET_ARCH=armv6 -j10 buildworld 

make -DNO_CLEAN TARGET=arm TARGET_ARCH=armv6 KERNCONF=IMX6 -j10 buildkernel 

2)Format the sd card:

1 - 10 mb at the front of the sd card unpartitioned
MBR partition Scheme
  10 - 100 mb fat32 partition for ubldr and uEnv.txt u-boot configuration file
  
#Note: first use gpart to destroy everything that may already exist

sudo mkdir /mnt/fatpart
sudo mkdir /mnt/bsdpart

gpart create -s mbr da4
gpart add -t fat32 -b 1M -s 50M da4

sudo newfs_msdos -F32 /dev/da4s1

#I believe my notes here differ from the crochet install. It's been a long time since I've built the image myself so I don't remeber if this is correct. Also, does this create a daXs1 or a daXp1?

gpart add -t freebsd-ufs da4
sudo newfs /dev/da4s2

sudo mount /dev/da4s1 /mnt/fatpart
sudo mount /dev/da4s2 /mnt/bsdpart

3) build u-boot from ports: 

for the hummingboard, we can use the sysutil/u-boot-cubox-hummingboard port:

cd /usr/ports/sysutils/u-boot-cubox-hummingboard/
sudo make

the output can be found in a folder such as:
/usr/ports/sysutils/u-boot-cubox-hummingboard/work/stage/usr/local/share/u-boot/u-boot-cubox-hummingboard

4) copy ubldr into the msdos partition
#TODO

5) Install the userland

make -DNO_CLEAN TARGET=arm TARGET_ARCH=armv6 DESTDIR=/mnt/bsdpart installworld distribution 


6) install the kernel

make TARGET=arm TARGET_ARCH=armv6 KERNCONF=IMX6 installkernel DESTDIR=/mnt/bsdpart



Configuration can be adapted by modifying specifying an src.conf file using SRCCONF variable. See the rather awkwardly documented src.conf(5) man page here:

https://www.freebsd.org/cgi/man.cgi?query=src.conf&apropos=0&sektion=0&manpath=FreeBSD+11-current&arch=default&format=html

and the "main" make configuration file here: 

https://www.freebsd.org/cgi/man.cgi?query=make.conf&apropos=0&sektion=0&manpath=FreeBSD+11-current&arch=default&format=html

and the main build page is:

https://www.freebsd.org/cgi/man.cgi?query=build&apropos=0&sektion=0&manpath=FreeBSD+11-current&arch=default&format=html



Creating a minimalist installation can also be achieved using NANOBSD, which is currently under construction by Warner Losh, but I don't know too much more than this. a

https://bsdrp.net/documentation/technical_docs/nanobsd

https://www.freebsd.org/doc/en/articles/nanobsd/howto.html



More Info: 

- Writing the installworld to sd card takes FOREVER. I've tried to get fancy and speed up the installation by creating a memorydisk image first and then copying everything into that. 
