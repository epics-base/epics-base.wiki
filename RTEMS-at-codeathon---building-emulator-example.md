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
