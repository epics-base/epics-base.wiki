This page is historical, see [RTEMS Installation on epics-docs](https://docs.epics-controls.org/en/latest/getting-started/installation-rtems.html)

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

If you don't have a dhcp-server etc. available, you can also set the network parameters in
_modules/libcom/RTEMS/setBootConfigFromNVRAM.c_ directly:

```
...
#elif defined(EPICS_IS_QEMU)
int
setBootConfigFromNVRAM(void)
{
    printf("This is Qemu (will not use DHCP)!\n");
    printf("Will set fix-adresse...\n");

    rtems_bsdnet_bootp_server_name = "1001.1001@10.0.0.3:/Volumes/Epics";
    rtems_bsdnet_config.gateway = "10.0.0.3";
#ifdef RTEMS_LEGACY_STACK
    rtems_bsdnet_config.ifconfig->ip_netmask = "255.0.0.0";
#else
    rtems_static_ifconfig.ip_netmask = "255.0.0.0";
#endif
    rtems_bsdnet_config.name_server[0] = "10.0.0.3";
    rtems_bsdnet_config.domainname = "MY_NET";
#ifdef RTEMS_LEGACY_STACK
    rtems_bsdnet_config.ifconfig->ip_address = "10.0.0.42";
#else
    rtems_static_ifconfig.ip_address = "10.0.0.42";
#endif
    rtems_bsdnet_config.hostname = "MY_TARGET";
    rtems_bsdnet_bootp_boot_file_name =
                "/bin/RTEMS-xilinx_zynq_a9_qemu/nfsTest.boot";
    rtems_bsdnet_bootp_cmdline = "/iocBoot/iocexampleIOC/st.cmd";
    splitRtemsBsdnetBootpCmdline();
    rtems_bsdnet_config.ntp_server[0] = "10.0.0.3";
    epicsEnvSet("TZ", "MSZ-1");
    return(0);
}
```
A flage must then be set in _configure/os/CONFIG.Common.RTEMS-xilinx_zynq_a9_qemu_:
```
#Do not use dhcp
EPICS_IS_QEMU = YES
```
Now we can start the qemu-system. To do this, switch back to epics-base and then: 
```
qemu-system-arm -M xilinx-zynq-a9 -m 256M -no-reboot -serial null -serial mon:stdio -nographic \
-netdev type=tap,id=net0,ifname=tap0,script=no,downscript=no \
-net nic,model=cadence_gem,netdev=net0 \
-kernel bin/RTEMS-xilinx_zynq_a9_qemu/libComTestHarness
```
The inline file system can of course also be used for an example IOC. Here I just have to 
solve the chicken and egg problem ;-)

To do this, create the IOC with _makeBaseApp.pl -t example exampleIOC_ and _makeBaseApp.pl -i -t example exampleIOC_.
Then extend the exampleIOCApp/src/Makefile by:
```
...
# Build the main IOC entry point where needed
exampleIOC_SRCS_DEFAULT += exampleIOCMain.cpp
exampleIOC_SRCS_DEFAULT += rtemsTestData.c
exampleIOC_SRCS_vxWorks += -nil-
...

#----------------------------------------
#  ADD EXTRA GNUMAKE RULES BELOW HERE

TESTFILES += $(TOP)/dbd/exampleIOC.dbd
TESTFILES +=$(TOP)/db/circle.db
TESTFILES +=$(TOP)/db/dbExample2.db
TESTFILES +=$(TOP)/db/exampleIOCVersion.db
TESTFILES +=$(TOP)/db/dbExample1.db
TESTFILES +=$(TOP)/db/dbSubExample.db
TESTFILES +=$(TOP)/db/user.substitutions

TESTFILES +=$(TOP)/iocBoot/iocexampleIOC/envPaths
TESTFILES +=$(TOP)/iocBoot/iocexampleIOC/st.cmd
rtemsTestData.c : $(TESTFILES) $(TOOLS)/epicsMakeMemFs.pl
        $(PERL) $(TOOLS)/epicsMakeMemFs.pl $@ epicsRtemsFSImage $(TESTFILES)

```
Turn the build order in exampleIOCApp/Makefile to:
```
# Directories to be built, in any order.
# You can replace these wildcards with an explicit list
DIRS += $(wildcard db* *Db*)
DIRS += $(wildcard src* *Src*)
```
Then _make distclean; make_

Now you can start the test IOC:
```
rtems@rtems-dev:~/DLS_Codeathlon_ARM_INST/EPICS/IOCTest$ qemu-system-arm -M xilinx-zynq-a9 -m 256M -no-reboot -serial null -serial mon:stdio -nographic -netdev type=tap,id=net0,ifname=tap0,script=no,downscript=no -net nic,model=cadence_gem,netdev=net0 -kernel bin/RTEMS-xilinx_zynq_a9_qemu/exampleIOC
qemu-system-arm: warning: nic cadence_gem.1 has no peer
time set to : 04/14/14 07:30:06.000151609 UTC
Startup.
This is Qemu (will not use DHCP)!
Will set fix-adresse...
epicsThreadSetPriority called by non epics thread

***** RTEMS Version: rtems-6.0.0 (ARM/ARMv4/xilinx_zynq_a9_qemu) *****

***** Initializing network (libbsd) *****
nexus0: <RTEMS Nexus device>
cgem0: <Cadence CGEM Gigabit Ethernet Interface> on nexus0
miibus0: <MII bus> on cgem0
e1000phy0: <Marvell 88E1111 Gigabit PHY> PHY 0 on miibus0
e1000phy0:  none, 10baseT, 10baseT-FDX, 100baseTX, 100baseTX-FDX, 1000baseT-FDX, 1000baseT-FDX-master, auto
e1000phy1: <Marvell 88E1111 Gigabit PHY> PHY 23 on miibus0
e1000phy1:  none, 10baseT, 10baseT-FDX, 100baseTX, 100baseTX-FDX, 1000baseT-FDX, 1000baseT-FDX-master, auto
info: cgem0: Ethernet address: 52:54:00:12:34:56
arasan_sdhci1: <Arasan SDIO> on nexus0
arasan_sdhci1-slot0: Hardware doesn't specify base clock frequency, using 50MHz as default.
arasan_sdhci1-slot0: Hardware doesn't specify timeout clock frequency, setting BROKEN_TIMEOUT quirk.
arasan_sdhci0: <Arasan SDIO> on nexus0
arasan_sdhci0-slot0: Hardware doesn't specify base clock frequency, using 50MHz as default.
arasan_sdhci0-slot0: Hardware doesn't specify timeout clock frequency, setting BROKEN_TIMEOUT quirk.
zy7_slcr0: <Zynq-7000 slcr block> on nexus0

***** ifconfig lo0 *****
info: lo0: link state changed to UP

***** set static ifconfig *****
cgem0: cgem_mediachange: could not set ref clk0 to 25000000.
info: cgem0: link state changed to UP
-------------- IFCONFIG -----------------
cgem0: flags=8843<UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST> metric 0 mtu 1500
        options=80008<VLAN_MTU,LINKSTATE>
        ether 52:54:00:12:34:56
        inet 10.0.0.42 netmask 0xff000000 broadcast 10.255.255.255
        inet6 fe80::5054:ff:fe12:3456%cgem0 prefixlen 64 tentative scopeid 0x1
        nd6 options=21<PERFORMNUD,AUTO_LINKLOCAL>
        media: Ethernet autoselect (100baseTX <full-duplex>)
        status: active
lo0: flags=8049<UP,LOOPBACK,RUNNING,MULTICAST> metric 0 mtu 16384
        options=680003<RXCSUM,TXCSUM,LINKSTATE,RXCSUM_IPV6,TXCSUM_IPV6>
        inet 127.0.0.1 netmask 0xffffff00
        inet6 ::1 prefixlen 128
        inet6 fe80::1%lo0 prefixlen 64 scopeid 0x2
        nd6 options=21<PERFORMNUD,AUTO_LINKLOCAL>
        groups: lo
-------------- NETSTAT ------------------
Routing tables

Internet:
Destination        Gateway            Flags     Netif Expire
10.0.0.0/8         link#1             U         cgem0
10.0.0.42          link#1             UHS         lo0
127.0.0.1          link#2             UH          lo0

Internet6:
Destination                       Gateway                       Flags     Netif Expire
::1                               link#2                        UH          lo0
fe80::%cgem0/64                   link#1                        U         cgem0
fe80::5054:ff:fe12:3456%cgem0     link#1                        UHS         lo0
fe80::%lo0/64                     link#2                        U           lo0
fe80::1%lo0                       link#2                        UHS         lo0

***** Until now no NTP support in RTEMS 5+ with rtems-libbsd *****

***** Ask ntp server once... *****
***** No NTP server ...

***** Setting up remote file system *****
***** Using compiled in file data *****
-> /dbd/exampleIOC.dbd - ok
-> /db/circle.db - ok
-> /db/dbExample2.db - ok
-> /db/exampleIOCVersion.db - ok
-> /db/dbExample1.db - ok
-> /db/dbSubExample.db - ok
-> /db/user.substitutions - ok
-> /iocBoot/iocexampleIOC/envPaths - ok
-> /iocBoot/iocexampleIOC/st.cmd - ok
***** Initializing remote filesystem  *****

***** Setting up remote file system done *****
 osdTimeRegister: not implemented for non RTEMS_LEGACY_STACK
***** Start an rtems shell before main, for debugging RTEMS system issues *****

RTEMS Shell on /dev/console. Use 'help' to list commands.
SHLL [/] #
***** Preparing EPICS application *****
***** Will set Directory to : /iocBoot/iocexampleIOC/st.cmd
chdir("/iocBoot/iocexampleIOC/")
***** Starting EPICS application *****
#< envPaths
epicsEnvSet("IOC","iocexampleIOC")
epicsEnvSet("TOP","/")
cd /
## Register all support components
dbLoadDatabase("dbd/exampleIOC.dbd")
exampleIOC_registerRecordDeviceDriver(pdbbase)
Warning: IOC is booting with TOP = "/"
          but was built with TOP = "/home/rtems/DLS_Codeathlon_ARM_INST/EPICS/IOCTest"
## Load record instances
dbLoadTemplate("db/user.substitutions")
dbLoadRecords("db/exampleIOCVersion.db", "user=rtems")
dbLoadRecords("db/dbSubExample.db", "user=rtems")
iocInit
Starting iocInit
############################################################################
## EPICS R7.0.7.1-DEV
## Rev. R7.0.6.1-325-g3787f69233c1ec60f401-dirty
## Rev. Date Git: 2023-03-09 14:30:49 +0100
############################################################################
iocRun: All initialization complete
## Start any sequence programs
#seq(sncExample, "user=rtems")
> dbl
rtems:aSubExample
rtems:line:b
rtems:aiExample
rtems:aiExample1
rtems:ai1
rtems:aiExample2
rtems:ai2
rtems:aiExample3
rtems:ai3
rtems:circle:step
rtems:circle:period
rtems:circle:angle
rtems:line:a
rtems:circle:x
rtems:circle:y
rtems:calcExample
rtems:calcExample1
rtems:calc1
rtems:calcExample2
rtems:calc2
rtems:calcExample3
rtems:calc3
rtems:circle:tick
rtems:compressExample
rtems:exampleIOC:version
rtems:subExample
rtems:xxxExample
> epicsThreadSetPriority called by non epics thread
epicsThreadSetPriority called by non epics thread
epicsThreadSetPriority called by non epics thread
epicsThreadSetPriority called by non epics thread
epicsThreadSetPriority called by non epics thread
epicsThreadSetPriority called by non epics thread
epicsThreadSetPriority called by non epics thread
epicsThreadSetPriority called by non epics thread
epicsThreadSetPriority called by non epics thread
epicsThreadSetPriority called by non epics thread
epicsThreadSetPriority called by non epics thread
epicsThreadSetPriority called by non epics thread
epicsThreadSetPriority called by non epics thread
epicsThreadSetPriority called by non epics thread
epicsThreadSetPriority called by non epics thread
epicsThreadSetPriority called by non epics thread
epicsThreadSetPriority called by non epics thread
epicsThreadSetPriority called by non epics thread

[ RTEMS shutdown ]
RTEMS version: 6.0.0.3612dc7d61d91e0bc121b2d226a1b3082ff9e333
RTEMS tools: 12.2.1 20230224 (RTEMS 6, RSB bfed51462eafcb6a5102a2d6d80b233f3c6ef635, Newlib 17ac400)
executing thread ID: 0x0b010001
executing thread name:
rtems@rtems-dev:~/DLS_Codeathlon_ARM_INST/EPICS/IOCTest$
```

***
Config file for mvme5500 updated to support RTEMS6, libbsd.

Paul still has to test this on his hardware. With the beatnik-BSP the 'em' - interface at the pcibus of the MVME5500 was not recognized.

A proper release file update is still missing to document the changes in RTEMS.
***

Setup just for MVME6100:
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

Support for MVME2700?
Removing the BSP MVME5500 from den bsp-list of rtems,

readline??
rpc-call in asyn ??

Sebastian is working on vmesupport for mvme2500 ...




