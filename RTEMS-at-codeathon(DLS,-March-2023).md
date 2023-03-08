# What is being done in terms of RTEMS:

## First day 7.3.2023

**For Ronaldo:**
/etc/exports on NFS v4 Server:
```
/srv/nfsv4	141.14.128.0/20(rw,sync,no_subtree_check,crossmnt,fsid=0)
#rizzo MVME6100 Test
/srv/nfsv4/Volumes 141.14.139.12(rw,sync,no_subtree_check)
```

### Installing RTEMS6 with Epics7 for xilinx_zynq_a9_qemu, and test it on qemu
```
mkdir DLS_Codeathlon_ARM_INST
mkdir DLS_Codeathlon_ARM_RUN
```
I give the individual steps to install here. I recommend to store them in a script so that the steps are reproducible.

***

[INSTALLING_6_ARM_xilinx_zynq_a9_qemu](https://github.com/epics-base/epics-base/wiki/INSTALLING_6_ARM_xilinx_zynq_a9_qemu)

[INSTALLING_6_PPC_beatnik](https://github.com/epics-base/epics-base/wiki/INSTALLING_6_PPC_beatnik)

***

```
cd DLS_Codeathlon_ARM_INST

export RTEMS_VERSION=6
export RTEMS_ARCH=arm
export RTEMS_BSP=xilinx_zynq_a9_qemu
export RTEMS_ROOT=/home/rtems/DLS_Codeathlon_ARM_RUN/rtems/${RTEMS_VERSION}

#install rsb and rtems arm tools
git clone https://github.com/RTEMS/rtems-source-builder.git rsb
cd rsb
cd rtems
../source-builder/sb-set-builder --jobs=20 --prefix=${RTEMS_ROOT} ${RTEMS_VERSION}/rtems-${RTEMS_ARCH}

export PATH=${RTEMS_ROOT}/bin:${PATH}
cd ../..
git clone git://git.rtems.org/rtems.git kernel
cd kernel
( list of all available bsps: ./waf bsplist )
./waf bspdefaults --rtems-bsps=${RTEMS_ARCH}/${RTEMS_BSP} > config.ini
sed -i \
-e "s|RTEMS_POSIX_API = False|RTEMS_POSIX_API = True|" \
-e "s|BUILD_TESTS = False|BUILD_TESTS = True|" \
config.ini
./waf configure --prefix=${RTEMS_ROOT}
./waf
./waf install
```
**Now it is time to install qemu-server for this architecture:**

I'm using a linux Server-System Debian GNU/Linux 10

```
sudo apt install qemu-system-arm
```
Run some testfiles within the emulator:
```
qemu-system-arm -M xilinx-zynq-a9 -m 256M -no-reboot -serial \
null -serial mon:stdio -nographic \
-net nic,model=cadence_gem \
-kernel build/arm/xilinx_zynq_a9_qemu/testsuites/samples/ticker.exe

qemu-system-arm -M xilinx-zynq-a9 -m 256M -no-reboot -serial null \
-serial mon:stdio -nographic -net nic,model=cadence_gem \
-kernel build/arm/xilinx_zynq_a9_qemu/testsuites/samples/paranoia.exe
...
```
Now we install the libbsd:
```
cd ..
# Add freebsd network
git clone https://github.com/RTEMS/rtems-libbsd.git
cd rtems-libbsd/
git checkout 6-freebsd-12
git submodule init
git submodule update rtems_waf
./waf configure --prefix=${RTEMS_ROOT} --rtems-bsps=${RTEMS_ARCH}/${RTEMS_BSP} --buildset=buildset/default.ini
./waf
./waf install
```
And again some tests with the qemu:
```
qemu-system-arm -M xilinx-zynq-a9 -m 256M -no-reboot -serial null \
-serial mon:stdio -nographic -net nic,model=cadence_gem \
-kernel build/arm-rtems6-xilinx_zynq_a9_qemu-default/ftpd02.exe

cd ..
```
So, now to EPICS:
```
mkdir EPICS; cd EPICS
git clone --recursive https://github.com/hjunkes/epics-base.git
cd epics-base
git checkout rtems6
```
_git log_ shows:
```
rtems@rtems-dev:~/DLS_Codeathlon_ARM_INST/EPICS/epics-base$ git log
commit ec6ad3cb8ebfe3ba0355eaf867f2dac62a7ecd52 (HEAD -> rtems6, origin/rtems6)
Author: Heinz Junkes <junkes@fhi-berlin.mpg.de>
Date:   Mon Mar 6 17:47:22 2023 +0100

    Add -isystems to CONFIG due to conflict with rtems dblink.h

commit ae1112ea86cc8cdccb676d724b18048c74476894
Merge: f860532fe fa0057278
Author: Heinz Junkes <junkes@fhi-berlin.mpg.de>
Date:   Mon Mar 6 17:41:18 2023 +0100

    Merge branch '7.0' into rtems6
...
```
In the configure/os/CONFIG_SITE.Common.RTEMS file, the location of the RTEMS toolkit must be specified.
In our case:
```
RTEMS_VERSION = 6
RTEMS_BASE = /home/rtems/DLS_Codeathlon_ARM_RUN/rtems/$(RTEMS_VERSION)
```
The configure/CONFIG_SITE.local file must be created with the following content:
```
CROSS_COMPILER_TARGET_ARCHS=RTEMS-xilinx_zynq_a9_qemu
```

Then:
```
make distclean
make -j17
...
rtems@rtems-dev:~/DLS_Codeathlon_ARM_INST/EPICS/epics-base$ ls -l bin/RTEMS-xilinx_zynq_a9_qemu/
total 532912
-r-xr-xr-x 1 rtems rtems 69261192 Mar  7 14:47 caTestHarness
-r-xr-xr-x 1 rtems rtems 34599088 Mar  7 14:38 dbTestHarness
-r-xr-xr-x 1 rtems rtems 34271000 Mar  7 14:39 filterTestHarness
-r-xr-xr-x 1 rtems rtems 35040500 Mar  7 14:35 libComTestHarness
-r-xr-xr-x 1 rtems rtems 34164100 Mar  7 14:39 linkTestHarness
-r-xr-xr-x 1 rtems rtems 64560320 Mar  7 14:47 pvaTestHarness
-r-xr-xr-x 1 rtems rtems 66447056 Mar  7 14:52 pvDbTestHarness
-r-xr-xr-x 1 rtems rtems 54206612 Mar  7 14:42 pvdTestHarness
-r-xr-xr-x 1 rtems rtems 39258280 Mar  7 14:39 recordTestHarness
-r-xr-xr-x 1 rtems rtems 39096936 Mar  7 14:38 softIoc
-r-xr-xr-x 1 rtems rtems 74769608 Mar  7 14:53 softIocPVA

```
If no motload-environment-variables are set, DHCP is now used for starting EPICS. In order to be able to test this meaningfully, a DHCP server must also be able to assign addresses to the qemu system on the computer on which qemu is used.
To do this, you can create a so-called tap interface and let a DHCP server listen to it.
```
sudo ip tuntap add tap0 mode tap user root
sudo ip addr add dev tap0 10.1.2.3/8
sudo ip link set tap0 up
```
This can be checked with _ip addr_

To set up a DHCP server that listens to the tap0 interface you can do the following:
```
sudo apt install -y isc-dhcp-server
sudo cat >/etc/dhcp/dhcpd.conf << EOF
subnet 10.0.0.0 netmask 255.0.0.0 {
        authoritative;
        range 10.1.3.0 10.1.3.80;
        default-lease-time 3600;
        max-lease-time 3600;
        option subnet-mask 255.0.0.0;
        option broadcast-address 10.255.255.255;
        option routers 10.1.2.3;
        option domain-name-servers 8.8.8.8;
        option domain-name "bastel.com";
}

#host your-client {
#   hardware ethernet <your mac address>;
#   #fixed-address 192.10.0.100;
#   option host-name "your-client";
#}

EOF

sudo cat > /etc/default/isc-dhcp-server << EOF
INTERFACESv4="tap0"

EOF

sudo systemctl restart isc-dhcp-server.service
```
To check if it is working : _sudo systemctl status isc-dhcp-server.service_

Now we can start the qemu-system. To do this, switch back to epics-base and then: 
```
qemu-system-arm -M xilinx-zynq-a9 -m 256M -no-reboot -serial null -serial mon:stdio -nographic \
-netdev type=tap,id=net0,ifname=tap0,script=no,downscript=no \
-net nic,model=cadence_gem,netdev=net0 \
-kernel bin/RTEMS-xilinx_zynq_a9_qemu/libComTestHarness
```
15:45: And now I get a core-dump unfortunately. Now I still have to find the error :-(

16:49: Ok, I found it. It has something to do that environments are not set correctly. Probably missing info from the DHCP server.
21:40: Ok, fixed. Without NVRAM boot_cmdline argument from dhcp-server must be set. I have to do this tomorrow.
```
*** FATAL ***
fatal source: 9 (RTEMS_FATAL_SOURCE_EXCEPTION)

R0   = 0x00000000 R8  = 0xffffffff
R1   = 0x003ae89c R9  = 0x0065b14c
R2   = 0x00000010 R10 = 0x00000000
R3   = 0x003ae89c R11 = 0x00000000
R4   = 0x00000000 R12 = 0x00000000
R5   = 0x0065b608 SP  = 0x0065b10c
R6   = 0x00000000 LR  = 0x001744ed
R7   = 0x00616168 PC  = 0x0037e098
CPSR = 0x200f0173 VEC = 0x00000004
FPEXC = 0x40000000
FPSCR = 0x00000010
D00 = 0x0a0a0a0a0a0a0a0a
D01 = 0x0a0a0a0a0a0a0a0a
D02 = 0x0000000000000000
D03 = 0x0000000000000000
D04 = 0x0000000000000000
D05 = 0x0000000000000000
D06 = 0x8040201008040201
D07 = 0x8040201008040201
D08 = 0x0000000000000000
D09 = 0x0000000000000000
D10 = 0x0000000000000000
D11 = 0x0000000000000000
D12 = 0x0000000000000000
D13 = 0x0000000000000000
D14 = 0x0000000000000000
D15 = 0x0000000000000000
D16 = 0x0000000000000000
D17 = 0x0000000000000000
D18 = 0x0000001100000004
D19 = 0x0000000000000000
D20 = 0x0000000000001000
D21 = 0x0000000000001000
D22 = 0x0000001100000010
D23 = 0x0000001300000012
D24 = 0x0063197800631978
D25 = 0x0063197800631978
D26 = 0x0000000000000000
D27 = 0x0000000000000000
D28 = 0x0000000400000004
D29 = 0x0000000400000004
D30 = 0x0045678800456788
D31 = 0x0044b1640044b158
RTEMS version: 6.0.0.3612dc7d61d91e0bc121b2d226a1b3082ff9e333
RTEMS tools: 12.2.1 20230224 (RTEMS 6, RSB bfed51462eafcb6a5102a2d6d80b233f3c6ef635, Newlib 17ac400)
executing thread ID: 0x0b010001
executing thread name:
```
8.3. 9:39 : Review of modules/libcom/RTEMS/posix/rtems_init.c
```
...
static void
initialize_remote_filesystem(char **argv, int hasLocalFilesystem)
{
...
```
***



Just for tomorrow, MVME6100, setup:
```
MVME6100> gevShow
mot-script-boot
tftpGet -a04000000 -c141.14.139.12 -s141.14.131.192 -m255.255.240.0 -g141.14.128.128 -fnfsTest.boot
waitProbe
netShut
go -a04000000

mot_script_boot=tftpGet -a04000000 -c141.14.139.12 -s141.14.131.192 -m255.255.240.0 -g141.14.128.128 -fnfsTest.boot
mot-/dev/enet0-cipa=141.14.139.12
mot-/dev/enet0-sipa=141.14.131.192
mot-/dev/enet0-snma=255.255.240.0
mot-/dev/enet0-gipa=141.14.128.128
mot-/dev/enet0-file=/Volumes/Epics/MVME6100/nfsTest/bin/RTEMS-beatnik/nfsTest.boot
rtems-client-name=rizzo
rtems-dns-server=141.14.128.1
rtems-dns-domainname=rz-berlin.mpg.de
epics-script=/Volumes/Epics/MVME6100/nfsTest/iocBoot/iocnfsTest/st.cmd
Total Number of GE Variables =11, Bytes Utilized =649, Bytes Free =2943
```



# Issues
expat can not be build for arm on redhat 7
Ronaldo fixed it. Changed the sourcebuilder config file --nodoc??

./waf building tests for xilinx_zynq_a9_qemu:
...
/home/rtems/DLS_Codeathlon_ARM_RUN/rtems/6/bin/../lib/gcc/arm-rtems6/12.2.1/../../../../arm-rtems6/bin/ld: warning: /home/rtems/DLS_Codeathlon_ARM_INST/kernel/build/arm/xilinx_zynq_a9_qemu/testsuites/validation/ts-validation-no-clock-0.exe has a LOAD segment with RWX permissions
...

in EPics the same messages:

ld: warning: softIoc has a LOAD segment with RWX permissions

What does this means?


ntp for RTEMS6 and libbsd?

To run in memory filesystem the following gets set:
```
       extern char _edata[];
        size_t flashIndex = _edata - _DownloadLocation;
        char *header = _FlashBase + flashIndex;
...
```
@Chris: ??? With rtems6 there is no _edata[] anymore. What to use?

Support for MVME2700?
Removing the BSP MVME5500 from den bsp-list of rtems,
Use of beatnik also for MVME5500 board, wird diese Woche bei DLS getestet.

readline??
rpc-call in asyn ??

Sebastian is working on vmesupport for mvme2500 ...




