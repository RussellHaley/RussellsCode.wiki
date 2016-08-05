You said you have been over the crossbuild and sd card image pages already though. The basic steps I use to build my image are:


## 1. Build everything. 

Set up a Projects directory under our home folder. 
mkdir -p ~/Projects/hummingboard/src

I have a core i7 and an SSD so I load up the jobs with -j10

svn checkout https://svn0.us-west.FreeBSD.org/base/head .../src
OR
svn up .../src

cd .../src

The buildworld target creates all the compilers and the userland utilities
    make TARGET=arm TARGET_ARCH=armv6 -j10 buildworld 

buildkernel creates the kernel and all the loadable modules. The specific kernel for the platform
can be customized through the files under src/sys/arm/conf

    make -DNO_CLEAN TARGET=arm TARGET_ARCH=armv6 KERNCONF=IMX6 -j10 buildkernel 

## 2. Format the sd card:

1 - 10 mb at the front of the sd card unpartitioned
MBR partition Scheme
  10 - 100 mb fat32 partition for ubldr and uEnv.txt u-boot configuration file
  
Note: first use gpart to destroy everything that may already exist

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
