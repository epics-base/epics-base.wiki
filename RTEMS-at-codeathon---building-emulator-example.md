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
  building: dtc-1.6.1-x86_64-linux-gnu-1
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

Next step - look for docbook2X for this RHEL7 system

- I cant find docbook2X for RHEL7
Heinz mentioned that the build for powerpc does not have gdb support and expat is used for the gdb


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
13:42
Trying out a solution by installing python3-devel
```
sudo yum install python3-devel
```
14:11
build in progress...
The previous step makes sense as per the instructions of the rtems manual <https://docs.rtems.org/branches/master/user/start/preparation.html>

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