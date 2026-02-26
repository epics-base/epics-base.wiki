This page is historical, see
[RTEMS Installation on epics-docs](https://docs.epics-controls.org/en/latest/getting-started/installation-rtems.html)

Testing Heinz's script on a Diamond system

As of 12:10 I have to troubleshoot this on the system I am testing the script on

```
  2023-Mar-07 12:07[rjq35657@diamtr527 rtems]$ ../source-builder/sb-set-builder --jobs=20 --prefix=${RTEMS_ROOT}   ${RTEMS_VERSION}/rtems-${RTEMS_ARCH}
  RTEMS Source Builder - Set Builder, 6 (bfed51462eaf)
  Build Set: 6/rtems-arm
  Build Set: tools/rtems-default-tools.bset
  Build Set: textproc/gsed-internal.bset
  config: textproc/gsed.cfg
  Build Set: Time 0:00:00.012975
  config: devel/dtc-1.6.1-1.cfg
  package: dtc-1.6.1-x86_64-linux-gnu-1
  Creating source directory: sources
  download: https://www.kernel.org/pub/software/utils/dtc/dtc-1.6.1.tar.gz -> sources/dtc-1.6.1.tar.gz
   redirect: https://mirrors.edge.kernel.org/pub/software/utils/dtc/dtc-1.6.1.tar.gz
  downloading: sources/dtc-1.6.1.tar.gz - 199.0kB of 199.0kB (100%) 
  Creating source directory: patches
  download: https://devel.rtems.org/raw-attachment/ticket/4783/0001-checks.c-Ensure-argument-is-an...<see log> -> patches/0001-checks.c-  Ensure-argument-is-an-integer-v2.patch
  downloading: patches/0001-checks.c-Ensure-argument-is-an-integer-v2.patch - 773.0 bytes of 773.0 bytes (100%) 
  building: dtc-1.6.1-x86_64-linux-gnu-12023-Mar-08 15:46[rjq35657@pc0122 epics-base]$ git diff modules/libcom/RTEMS/setBootConfigFromNVRAM.c
diff --git a/modules/libcom/RTEMS/setBootConfigFromNVRAM.c b/modules/libcom/RTEMS/setBootConfigFromNVRAM.c
index ee7249f59..7f35a2160 100644
--- a/modules/libcom/RTEMS/setBootConfigFromNVRAM.c
+++ b/modules/libcom/RTEMS/setBootConfigFromNVRAM.c
@@ -426,9 +426,9 @@ setBootConfigFromNVRAM(void)
     rtems_bsdnet_config.gateway = "10.0.0.1"; 
 
 #ifdef RTEMS_LEGACY_STACK
-    rtems_bsdnet_config.ifconfig->ip_netmask = "255.0.0.0"; 
+    rtems_bsdnet_config.ifconfig->ip_netmask = "255.255.240.0"; 
 #else
-    rtems_static_ifconfig.ip_netmask = "255.0.0.0";
+    rtems_static_ifconfig.ip_netmask = "255.255.240.0";
 #endif
     rtems_bsdnet_config.name_server[0] = "10.0.0.1";
     if (rtems_bsdnet_config.name_server[0] == NULL)
@@ -437,9 +437,9 @@ setBootConfigFromNVRAM(void)
     rtems_bsdnet_config.domainname = "MY_NET";
 
 #ifdef RTEMS_LEGACY_STACK
-    rtems_bsdnet_config.ifconfig->ip_address = "10.0.0.42"; 
+    rtems_bsdnet_config.ifconfig->ip_address = "172.23.245.122"; 
 #else
-    rtems_static_ifconfig.ip_address = "10.0.0.42"; 
+    rtems_static_ifconfig.ip_address = "172.23.245.122"; 2023-Mar-08 15:46[rjq35657@pc0122 epics-base]$ git diff modules/libcom/RTEMS/setBootConfigFromNVRAM.c
diff --git a/modules/libcom/RTEMS/setBootConfigFromNVRAM.c b/modules/libcom/RTEMS/setBootConfigFromNVRAM.c
index ee7249f59..7f35a2160 100644
--- a/modules/libcom/RTEMS/setBootConfigFromNVRAM.c
+++ b/modules/libcom/RTEMS/setBootConfigFromNVRAM.c
@@ -426,9 +426,9 @@ setBootConfigFromNVRAM(void)
     rtems_bsdnet_config.gateway = "10.0.0.1"; 
 
 #ifdef RTEMS_LEGACY_STACK
-    rtems_bsdnet_config.ifconfig->ip_netmask = "255.0.0.0"; 
+    rtems_bsdnet_config.ifconfig->ip_netmask = "255.255.240.0"; 
 #else
-    rtems_static_ifconfig.ip_netmask = "255.0.0.0";
+    rtems_static_ifconfig.ip_netmask = "255.255.240.0";
 #endif
     rtems_bsdnet_config.name_server[0] = "10.0.0.1";
     if (rtems_bsdnet_config.name_server[0] == NULL)
@@ -437,9 +437,9 @@ setBootConfigFromNVRAM(void)
     rtems_bsdnet_config.domainname = "MY_NET";
 
 #ifdef RTEMS_LEGACY_STACK
-    rtems_bsdnet_config.ifconfig->ip_address = "10.0.0.42"; 
+    rtems_bsdnet_config.ifconfig->ip_address = "172.23.245.122"; 
 #else
-    rtems_static_ifconfig.ip_address = "10.0.0.42"; 
+    rtems_static_ifconfig.ip_address = "172.23.245.122"; 
 #endif
 
     rtems_bsdnet_config.hostname = "MY_TARGET";

 #endif
 
     rtems_bsdnet_config.hostname = "MY_TARGET";

  sizes: dtc-1.6.1-x86_64-linux-gnu-1: 4.280MB (installed: 1.098MB)
  cleaning: dtc-1.6.1-x86_64-linux-gnu-1
  reporting: devel/dtc-1.6.1-1.cfg -> dtc-1.6.1-x86_64-linux-gnu-1.txt
  reporting: devel/dtc-1.6.1-1.cfg -> dtc-1.6.1-x86_64-linux-gnu-1.xml
  config: devel/expat-2.4.8-1.cfg
  package: expat-2.4.8-x86_64-linux-gnu-1
  download: https://github.com/libexpat/libexpat/releases/download/R_2_4_8/expat-2.4.8.tar.gz -> sources/expat-2.4.8.tar.gz
   redirect: https://objects.githubusercontent.com/github-production-release-asset-2e65be/80314213/...<see log>
  downloading: sources/expat-2.4.8.tar.gz - 694.2kB of 694.2kB (100%) 
  building: expat-2.4.8-x86_64-linux-gnu-1
  error: building expat-2.4.8-x86_64-linux-gnu-1
  Build FAILED
     See error report: rsb-report-expat-2.4.8-x86_64-linux-gnu-1.txt
    Note: In some cases the error appears only in
    the complete build log (see --log option)
  error: building expat-2.4.8-x86_64-linux-gnu-1
  Build Set: Time 0:00:10.304472
  error: building expat-2.4.8-x86_64-linux-gnu-1
  Build Set: Time 0:00:10.309879
  Build FAILED
```

The error comes from
```
checking for docbook2man... docbook2man
configure: error: Your local docbook2man was found to work with SGML rather
  than XML. Please install docbook2X and use variable DOCBOOK_TO_MAN to point
  configure to command docbook2x-man of docbook2X.
  Or use DOCBOOK_TO_MAN="xmlto man --skip-validation" if you have xmlto around.
  You can also configure using --without-docbook if you can do without a man
  page for xmlwf.
shell cmd failed: /bin/sh -ex  /scratch/ronaldo/DLS_Codeathlon_ARM_INST/rsb/rtems/build/expat-2.4.8-x86_64-linux\
-gnu-1/do-build
error: building expat-2.4.8-x86_64-linux-gnu-1

```

Next step - look for docbook2X for this RHEL7 systemRTEMS_NETWORK_CONFIG_DNS_DOMAINNAME
  961  git clone https://github.com/RTEMS/rtems-libbsd.git
  962  cd rtems-libbsd/
  963  git checkout 6-freebsd-12
  964  git submodule init
  965  git submodule update rtems_waf
  966  env | grep RTEM
  967  ./waf configure --prefix=${RTEMS_ROOT} --rtems-bsps=${RTEMS_ARCH}/${RTEMS_BSP} --buildset=buildset/default.ini
  968  ./waf
  969  ./waf install

- I cant find docbook2X for RHEL7
Heinz mentioned that the build for powerpc does not have gdb support and expat is used for the gdb

# sourcebuilder patch for rhel7 system

I was able to overcome the expat problem with this patch
```
2023-Mar-07 13:29[rjq35657@diamtr527 rsb]$ git diff source-builder/config/expat-2-1.cfg
diff --git a/source-builder/config/expat-2-1.cfg b/source-builder/config/expat-2-1.cfg
index 5bd2c07..d95a6f6 100644
--- a/source-builder/config/expat-2-1.cfg
+++ b/source-builder/config/expat-2-1.cfg
@@ -44,7 +44,8 @@ URL:     http://expat.sourceforge.net/
     --exec-prefix=%{_exec_prefix} \
     --includedir=%{_includedir} --libdir=%{_libdir} \
     --mandir=%{_mandir} --infodir=%{_infodir} \
-    --disable-shared
+    --disable-shared \
+    --without-docbook
 
   %{__make} %{?_smp_mflags} all
```
The build continues and there is now a different error

```
copy: /scratch/ronaldo/DLS_Codeathlon_ARM_INST/rsb/rtems/build/tmp/gmp-6.2.1-x86_64-linux-gnu-1-1006783 => /scratch/ronaldo/DLS_Codeathlon_ARM_INST/rsb/rtems/build/tmp/sb-1006783/tools/rtems-default-tools
reporting: devel/gmp-6.2.1.cfg -> gmp-6.2.1-x86_64-linux-gnu-1.txt
making dir: /scratch/ronaldo/DLS_Codeathlon_ARM_INST/rsb/rtems/build/tmp/gmp-6.2.1-x86_64-linux-gnu-1-1006783/scratch/ronaldo/DLS_Codeathlon_ARM_RUN/rtems/6/share/rtems/rsb
reporting: devel/gmp-6.2.1.cfg -> gmp-6.2.1-x86_64-linux-gnu-1.xml
making dir: /scratch/ronaldo/DLS_Codeathlon_ARM_INST/rsb/rtems/build/tmp/gmp-6.2.1-x86_64-linux-gnu-1-1006783/scratch/ronaldo/DLS_Codeathlon_ARM_RUN/rtems/6/share/rtems/rsb
config: tools/rtems-gdb-13.1.cfg
error: config error: gdb-common-1.cfg:101: "gdb: python: header file not found: python3.6/Python.h, please install"

```
13:42RTEMS_NETWORK_CONFIG_DNS_DOMAINNAME
Trying out a solution by installing python3-devel
```
sudo yum install python3-devel
```
14:11
build in progress...
The previous step makes sense as per the instructions of the rtems manual <https://docs.rtems.org/branches/master/user/start/preparation.html>splitRtemsBsdnetBootpCmdline

14:30
```
Staging Size: 2.301GB
Build Set: Time 0:45:31.796496
```
Next, find the equivalent of 
```
sudo apt install qemu-system-arm
```
for a rhel7 system

14:58
Found that EPEL includes the qemu packages needed

installation was done so:
```
sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm

sudo yum install qemu-system-arm

```
# emulator test
The test works so:
```
2023-Mar-07 14:58[rjq35657@diamtr527 kernel]$ qemu-system-arm -M xilinx-zynq-a9 -m 256M -no-reboot -serial \
> null -serial mon:stdio -nographic \
> -net nic,model=cadence_gem \
> -kernel build/arm/xilinx_zynq_a9_qemu/testsuites/samples/ticker.exe

(process:17668): GLib-WARNING **: 14:58:06.972: gmem.c:489: custom memory allocation vtable not supported
Warning: vlan 0 is not connected to host network
Warning: nic cadence_gem.1 has no peer


*** BEGIN OF TEST CLOCK TICK ***
*** TEST VERSION: 6.0.0.3612dc7d61d91e0bc121b2d226a1b3082ff9e333
*** TEST STATE: EXPECTED_PASS
*** TEST BUILD: RTEMS_POSIX_API
*** TEST TOOLS: 12.2.1 20230224 (RTEMS 6, RSB 6dc462d2849990814d285105dd2881da065e254e, Newlib 17ac400)
TA1  - rtems_clock_get_tod - 09:00:00   12/31/1988
TA2  - rtems_clock_get_tod - 09:00:00   12/31/1988
TA3  - rtems_clock_get_tod - 09:00:00   12/31/1988
TA1  - rtems_clock_get_tod - 09:00:04   12/31/1988
TA2  - rtems_clock_get_tod - 09:00:09   12/31/1988
TA1  - rtems_clock_get_tod - 09:00:09   12/31/1988
TA3  - rtems_clock_get_tod - 09:00:14   12/31/1988
TA1  - rtems_clock_get_tod - 09:00:14   12/31/1988
TA2  - rtems_clock_get_tod - 09:00:19   12/31/1988
TA1  - rtems_clock_get_tod - 09:00:19   12/31/1988
TA1  - rtems_clock_get_tod - 09:00:24   12/31/1988
TA3  - rtems_clock_get_tod - 09:00:29   12/31/1988
TA2  - rtems_clock_get_tod - 09:00:29   12/31/1988
TA1  - rtems_clock_get_tod - 09:00:29   12/31/1988
TA1  - rtems_clock_get_tod - 09:00:34   12/31/1988

*** END OF TEST CLOCK TICK ***


[ RTEMS shutdown ]
RTEMS version: 6.0.0.3612dc7d61d91e0bc121b2d226a1b3082ff9e333
RTEMS tools: 12.2.1 20230224 (RTEMS 6, RSB 6dc462d2849990814d285105dd2881da065e254e, Newlib 17ac400)
executing thread ID: 0x0a010003
executing thread name: TA2 

```

And the paranoia test seems to pass
```
2023-Mar-07 14:58[rjq35657@diamtr527 kernel]$ qemu-system-arm -M xilinx-zynq-a9 -m 256M -no-reboot -serial null \
> -serial mon:stdio -nographic -net nic,model=cadence_gem \
> -kernel build/arm/xilinx_zynq_a9_qemu/testsuites/samples/paranoia.exe

(process:17933): GLib-WARNING **: 15:00:20.591: gmem.c:489: custom memory allocation vtable not supported
Warning: vlan 0 is not connected to host network
Warning: nic cadence_gem.1 has no peer


*** BEGIN OF TEST PARANOIA ***
*** TEST VERSION: 6.0.0.3612dc7d61d91e0bc121b2d226a1b3082ff9e333
*** TEST STATE: EXPECTED_PASS
*** TEST BUILD: RTEMS_POSIX_API
*** TEST TOOLS: 12.2.1 20230224 (RTEMS 6, RSB 6dc462d2849990814d285105dd2881da065e254e, Newlib 17ac400)
paranoia version 1.1 [cygnus]
Program is now RUNNING tests on small integers:
TEST: 0+0 != 0, 1-1 != 0, 1 <= 0, or 1+1 != 2
PASS: 0+0 != 0, 1-1 != 0, 1 <= 0, or 1+1 != 2
TEST: 3 != 2+1, 4 != 3+1, 4+2*(-2) != 0, or 4-3-1 != 0
PASS: 3 != 2+1, 4 != 3+1, 4+2*(-2) != 0, or 4-3-1 != 0
TEST: -1+1 != 0, (-1)+abs(1) != 0, or -1+(-1)*(-1) != 0
PASS: -1+1 != 0, (-1)+abs(1) != 0, or -1+(-1)*(-1) != 0
TEST: 1/2 + (-1) + 1/2 != 0
PASS: 1/2 + (-1) + 1/2 != 0
TEST: 9 != 3*3, 27 != 9*3, 32 != 8*4, or 32-27-4-1 != 0
PASS: 9 != 3*3, 27 != 9*3, 32 != 8*4, or 32-27-4-1 != 0
TEST: 5 != 4+1, 240/3 != 80, 240/4 != 60, or 240/5 != 48
PASS: 5 != 4+1, 240/3 != 80, 240/4 != 60, or 240/5 != 48
-1, 0, 1/2, 1, 2, 3, 4, 5, 9, 27, 32 & 240 are O.K.

Searching for Radix and Precision.
Radix = 2.000000 .
Closest relative separation found is U1 = 1.1102230e-16 .

Recalculating radix and precision
 confirms closest relative separation U1 .
Radix confirmed.
TEST: Radix is too big: roundoff problems
PASS: Radix is too big: roundoff problems
TEST: Radix is not as good as 2 or 10
PASS: Radix is not as good as 2 or 10
TEST: (1-U1)-1/2 < 1/2 is FALSE, prog. fails?
PASS: (1-U1)-1/2 < 1/2 is FALSE, prog. fails?
TEST: Comparison is fuzzy,X=1 but X-1/2-1/2 != 0
PASS: Comparison is fuzzy,X=1 but X-1/2-1/2 != 0
The number of significant digits of the Radix is 53.000000 .
TEST: Precision worse than 5 decimal figures  
PASS: Precision worse than 5 decimal figures  
TEST: Subtraction is not normalized X=Y,X+Z != Y+Z!
PASS: Subtraction is not normalized X=Y,X+Z != Y+Z!
Subtraction appears to be normalized, as it should be.
Checking for guard digit in *, /, and -.
TEST: * gets too many final digits wrong.

PASS: * gets too many final digits wrong.

TEST: Division lacks a Guard Digit, so error can exceed 1 ulp
or  1/3  and  3/9  and  9/27 may disagree
PASS: Division lacks a Guard Digit, so error can exceed 1 ulp
or  1/3  and  3/9  and  9/27 may disagree
TEST: Computed value of 1/1.000..1 >= 1
PASS: Computed value of 1/1.000..1 >= 1
TEST: * and/or / gets too many last digits wrong
PASS: * and/or / gets too many last digits wrong
     *, /, and - appear to have guard digits, as they should.
Checking rounding on multiply, divide and add/subtract.
TEST: X * (1/X) differs from 1
PASS: X * (1/X) differs from 1
Multiplication appears to round correctly.
Division appears to round correctly.
TEST: Radix * ( 1 / Radix ) differs from 1
PASS: Radix * ( 1 / Radix ) differs from 1
TEST: Incomplete carry-propagation in Addition
PASS: Incomplete carry-propagation in Addition
Addition/Subtraction appears to round correctly.
Checking for sticky bit.
Sticky bit apparently used correctly.
TEST: lack(s) of guard digits or failure(s) to correctly round or chop
(noted above) count as one flaw in the final tally below
PASS: lack(s) of guard digits or failure(s) to correctly round or chop
(noted above) count as one flaw in the final tally below

Does Multiplication commute?  Testing on 20 random pairs.
     No failures found in 20 integer pairs.

Running test of square root(x).
TEST: Square root of 0.0, -0.0 or 1.0 wrong
PASS: Square root of 0.0, -0.0 or 1.0 wrong
Testing if sqrt(X * X) == X for 20 Integers X.
Test for sqrt monotonicity.
sqrt has passed a test for Monotonicity.
Testing whether sqrt is rounded or chopped.
Square root appears to be correctly rounded.
Testing powers Z^i for small Integers Z and i.
... no discrepancies found.

Seeking Underflow thresholds UfThold and E0.
Smallest strictly positive number found is E0 = 4.94066e-324 .
Since comparison denies Z = 0, evaluating (Z + Z) / Z should be safe.
What the machine gets for (Z + Z) / Z is  2.00000000000000000e+00 .
This is O.K., provided Over/Underflow has NOT just been signaled.
Underflow is gradual; it incurs Absolute Error =
(roundoff in UfThold) < E0.
The Underflow threshold is 2.22507385850720188e-308,  below which
calculation may suffer larger Relative error than merely roundoff.
Since underflow occurs below the threshold
UfThold = (2.00000000000000000e+00) ^ (-1.02200000000000000e+03)
only underflow should afflict the expression
	(2.00000000000000000e+00) ^ (-2.04400000000000000e+03);
actually calculating yields: 0.00000000000000000e+00 .
This computed value is O.K.

Testing X^((X + 1) / (X - 1)) vs. exp(2) = 7.38905609893065218e+00 as X -> 1.
Accuracy seems adequate.
Testing powers Z^Q at four nearly extreme values.
 ... no discrepancies found.

Searching for Overflow threshold:
This may generate an error.
Can `Z = -Y' overflow?
Trying it on Y = -inf .
Seems O.K.
Overflow threshold is V  = 1.79769313486231571e+308 .
Overflow saturates at V0 = inf .
No Overflow should be signaled for V * 1 = 1.79769313486231571e+308
                           nor for V / 1 = 1.79769313486231571e+308 .
Any overflow signal separating this * from the one
above is a DEFECT.


What message and/or values does Division by Zero produce?
    Trying to compute 1 / 0 produces ...  inf .

    Trying to compute 0 / 0 produces ...  nan .


No failures, defects nor flaws have been discovered.
Rounding appears to conform to the proposed IEEE standard P754.
The arithmetic diagnosed appears to be Excellent!
END OF TEST.

*** END OF TEST PARANOIA ***


[ RTEMS shutdown ]
RTEMS version: 6.0.0.3612dc7d61d91e0bc121b2d226a1b3082ff9e333
RTEMS tools: 12.2.1 20230224 (RTEMS 6, RSB 6dc462d2849990814d285105dd2881da065e254e, Newlib 17ac400)
executing thread ID: 0x0a010001
executing thread name: UI1 

```

# libbsd steps
```
  961  git clone https://github.com/RTEMS/rtems-libbsd.git
  962  cd rtems-libbsd/
  963  git checkout 6-freebsd-12
  964  git submodule init
  965  git submodule update rtems_waf
  966  env | grep RTEM
  967  ./waf configure --prefix=${RTEMS_ROOT} --rtems-bsps=${RTEMS_ARCH}/${RTEMS_BSP} --buildset=buildset/default.ini
  968  ./waf
  969  ./waf install
```

# Notes on 8 March 2023
At DLS I am able to test in both a RHEL7 and a RHEL8 system
The notes from yesterday were for a RHEL7 system.
I was able to install qemu from the EPEL7 repositories for the tests.
It is qemu version 2

The packages that I ended up installing for the RHEL7 tests were
```
python3-devel-3.6.8-18.el7.x86_64  -> This allows the RTEMS build
epel-release-7-14.noarch  -> This enables the EPEL7 repo
qemu-common-2.0.0-1.el7.6.x86_64
qemu-system-arm-2.0.0-1.el7.6.x86_64 -> These two are the epel7 qemu packages used in tests
```
On RHEL8 it turns out that EPEL8 does not yet have a qemu package.

However qemu could be built on rhel8

11:34 Continue building EPICS on the rhel8 system

I can't find the ftp test in the rhel8 system

This command fails
```
qemu-system-arm -M xilinx-zynq-a9 -m 256M -no-reboot -serial null \
-serial mon:stdio -nographic -net nic,model=cadence_gem \
-kernel build/arm-rtems6-xilinx_zynq_a9_qemu-default/ftpd02.exe
```
It turns out that I had not yet done the steps to build libbsd

## Tests of epics-base on rhel8 build

```
2023-Mar-08 12:56[rjq35657@pc0122 epics-base]$ qemu-system-arm -M xilinx-zynq-a9 -m 256M -no-reboot -serial null -serial mon:stdio -nographic -net nic,model=cadence_gem -kernel bin/RTEMS-xilinx_zynq_a9_qemu/libC
omTestHarness                                                
qemu-system-arm: warning: hub 0 is not connected to host network
qemu-system-arm: warning: nic cadence_gem.1 has no peer               
time set to : 04/14/14 07:30:06.000180659 UTC
Startup.                                
SYSTEM HAS NO NON-VOLATILE RAM!                                
YOU MUST USE SOME OTHER METHOD TO OBTAIN NETWORK CONFIGURATION 
epicsThreadSetPriority called by non epics thread              
                                               
***** RTEMS Version: rtems-6.0.0 (ARM/ARMv4/xilinx_zynq_a9_qemu) *****
                                                             
***** Initializing network (libbsd) *****
nexus0: <RTEMS Nexus device>               
cgem0: <Cadence CGEM Gigabit Ethernet Interface> on nexus0
miibus0: <MII bus> on cgem0                             
e1000phy0: <Marvell 88E1111 Gigabit PHY> PHY 7 on miibus0
e1000phy0:  none, 10baseT, 10baseT-FDX, 100baseTX, 100baseTX-FDX, 1000baseT-FDX, 1000baseT-FDX-master, auto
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

***** add dhcpcd hook *****

***** Start default network dhcpcd *****

 ---- Waiting for DHCP ...
info: version 6.2.1 starting
cgem0: cgem_mediachange: could not set ref clk0 to 25000000.
info: cgem0: link state changed to UP
debug: cgem0: executing `ioc boot' PREINIT
debug: cgem0: executing `ioc boot' CARRIER
debug: cgem0: using ClientID 00:45:50:49:43:53:20:62:6f:6f:74
info: cgem0: soliciting a DHCP lease
debug: cgem0: sending DISCOVER (xid 0xda7b5e61), next in %0.1f seconds
info: cgem0: probing for an IPv4LL address
debug: cgem0: checking for 169.254.11.91
debug: cgem0: sending ARP probe (1 of 3), next in %0.1f seconds
info: cgem0: carrier lost
debug: cgem0: executing `ioc boot' NOCARRIER
info: cgem0: carrier acquired
debug: cgem0: executing `ioc boot' CARRIER
debug: cgem0: using ClientID 00:45:50:49:43:53:20:62:6f:6f:74
info: cgem0: soliciting a DHCP lease
debug: cgem0: sending DISCOVER (xid 0x89c3d721), next in %0.1f seconds
info: cgem0: probing for an IPv4LL address
debug: cgem0: checking for 169.254.50.52
debug: cgem0: sending ARP probe (1 of 3), next in %0.1f seconds
debug: cgem0: sending ARP probe (2 of 3), next in %0.1f seconds
debug: cgem0: sending ARP probe (3 of 3), next in %0.1f seconds
info: cgem0: using IPv4LL address 169.254.50.52
debug: cgem0: adding IP address 169.254.50.52/16
info: cgem0: adding host route to 169.254.50.52 via 127.0.0.1
err: cgem0: ipv4_addroute: File exists
info: cgem0: adding route to 169.254.0.0/16
err: cgem0: ipv4_addroute: File exists
debug: cgem0: writing lease `/var/db/dhcpcd-cgem0.lease'
debug: cgem0: executing `ioc boot' IPV4LL
debug: cgem0: sending ARP announce (1 of 2), next in 2.0 seconds
debug: cgem0: sending ARP announce (2 of 2)
info: cgem0: soliciting a DHCP lease
debug: cgem0: sending DISCOVER (xid 0x34eceaf7), next in %0.1f seconds
debug: cgem0: sending DISCOVER (xid 0x34eceaf7), next in %0.1f seconds
debug: cgem0: sending DISCOVER (xid 0x34eceaf7), next in %0.1f seconds
qemu-system-arm: terminating on signal 15 from pid 2338550 (-bash)
```
# Booting up emulator
The method described in the boot procedure of the epics applications developers' guide is motload.
https://docs.epics-controls.org/en/latest/appdevguide/gettingStarted.html#rtems-boot-procedure

The matching section of code in epics-base is in modules/libcom/RTEMS/setBootConfigFromNVRAM.c

## progress using hardcoded startup
Using commit 2634b6ecbf12c2 from https://github.com/hjunkes/epics-base.git (branch rtems6)
the emulator advances beyond dhcp

This is the configuration directly in the source of epics-base
```
2023-Mar-08 15:46[rjq35657@pc0122 epics-base]$ git diff modules/libcom/RTEMS/setBootConfigFromNVRAM.c
diff --git a/modules/libcom/RTEMS/setBootConfigFromNVRAM.c b/modules/libcom/RTEMS/setBootConfigFromNVRAM.c
index ee7249f59..7f35a2160 100644
--- a/modules/libcom/RTEMS/setBootConfigFromNVRAM.c
+++ b/modules/libcom/RTEMS/setBootConfigFromNVRAM.c
@@ -426,9 +426,9 @@ setBootConfigFromNVRAM(void)
     rtems_bsdnet_config.gateway = "10.0.0.1"; 
 
 #ifdef RTEMS_LEGACY_STACK
-    rtems_bsdnet_config.ifconfig->ip_netmask = "255.0.0.0"; 
+    rtems_bsdnet_config.ifconfig->ip_netmask = "255.255.240.0"; 
 #else
-    rtems_static_ifconfig.ip_netmask = "255.0.0.0";
+    rtems_static_ifconfig.ip_netmask = "255.255.240.0";
 #endif
     rtems_bsdnet_config.name_server[0] = "10.0.0.1";
     if (rtems_bsdnet_config.name_server[0] == NULL)
@@ -437,9 +437,9 @@ setBootConfigFromNVRAM(void)
     rtems_bsdnet_config.domainname = "MY_NET";
 
 #ifdef RTEMS_LEGACY_STACK
-    rtems_bsdnet_config.ifconfig->ip_address = "10.0.0.42"; 
+    rtems_bsdnet_config.ifconfig->ip_address = "172.23.245.122"; 
 #else
-    rtems_static_ifconfig.ip_address = "10.0.0.42"; 
+    rtems_static_ifconfig.ip_address = "172.23.245.122"; 
 #endif
 
     rtems_bsdnet_config.hostname = "MY_TARGET";

```
## Errors setting up nfs

I see some errors that sound familiar and I recall Paul had the same and fixed them using a different path for the nfs mount
```
***** Setting up remote file system *****
***** Using compiled in file data *****
-> /iocshTestBadArgIndirect.cmd - ok
-> /iocshTestBadArg.cmd - ok
-> /iocshTestSuccessIndirect.cmd - ok
-> /iocshTestSuccess.cmd - ok
***** Initializing remote filesystem  *****
 env_nfsServer string -> 0x0***** Initializing NFS *****
nfsMount("1001.1001@10.0.0.1", "/Volumes/Epics", "/Volumes/Epics")
mount: 1001.1001@10.0.0.1:/Volumes/Epics -> /Volumes/Epics options:nfsv4,minorversion=1
nfs: mount: nfs -> 1001.1001@10.0.0.1:/Volumes/Epics (nfsv4,minorversion=1)
nfs: mount: user/group name in path not supported
mount: 22: Invalid argument
nfs: mount: nfs -> 1001.1001@10.0.0.1:/Volumes/Epics (nfsv4,minorversion=1)
nfs: mount: user/group name in path not supported
mount: 22: Invalid argument
nfs: mount: nfs -> 1001.1001@10.0.0.1:/Volumes/Epics (nfsv4,minorversion=1)
nfs: mount: user/group name in path not supported
mount: 22: Invalid argument
nfs: mount: nfs -> 1001.1001@10.0.0.1:/Volumes/Epics (nfsv4,minorversion=1)
nfs: mount: user/group name in path not supported
mount: 22: Invalid argument
nfs: mount: nfs -> 1001.1001@10.0.0.1:/Volumes/Epics (nfsv4,minorversion=1)
nfs: mount: user/group name in path not supported
mount: 22: Invalid argument
nfs: mount: nfs -> 1001.1001@10.0.0.1:/Volumes/Epics (nfsv4,minorversion=1)
nfs: mount: user/group name in path not supported
mount: 22: Invalid argument
mount failed: Invalid argument

```
# tap interface
These are not possible w/o sudo access
```
sudo ip tuntap add tap0 mode tap user root
sudo ip addr add dev tap0 10.1.2.3/8
sudo ip link set tap0 up
```