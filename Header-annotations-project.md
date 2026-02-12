# Roughly prioritized list of Codeathon projects to add/fix/verify Doxygen-annotated comments in public headers.

You can find the Doxygen output from the EPICS 7.0.10 release
[here](https://epics.anl.gov/base/R7-0/10-docs/doxygen/files.html).
The EPICS release process subsequently passes that output through Sphinx,
to generate the API Documentation that for the EPICS 7.0.10 release was
published [here](https://docs.epics-controls.org/projects/base/en/b7.0.10/)
in the "C++ Headers" section.

Many of the headers in Base already have annotations, which can be good
examples to follow if you're not sure how to format something.
If you find a file marked as "Done" below which still needs work,
please un-check it here an add a note that it's incomplete.
There are other header files that don't appear in this list which might be
worth working on, if unsure about them please ask.

Some header files come in different versions that are specific to a particular OS
(in subdirectories under `modules/libcom/src/osi/os`),
or to a particular compiler
(in subdirectories under `modules/libcom/src/osi/compiler`).
Doxygen only extracts annotations from the files that were installed in the
top-level include directory tree for the host OS and compiler used.
For now we've been concentrating on the Linux and GCC versions,
but if you're using a different compiler or OS you can annotate those one as well
(the Linux/GCC version might already have been done, so copy any appropriate
annotation comments from there if they exist before writing new ones).

Please edit this Wiki page to "claim" a file by adding your name to it in the appropriate list below,
then once you've finished you can add a link to your PR as well.
The check-box will be marked as completed after your PR has been merged.

***

## How to check out Base-7.0, install headers and run Doxygen

These steps should be sufficient to get started, assuming you have all the necessary programs installed:

```
$ git clone git@github.com:epics-base/epics-base.git base-7.0
…
$ cd base-7.0
$ make inc
$ cd documentation
$ make doxygen
```
The `make inc` command performs the minimal necessary build steps to install the header
files and generate and install some HTML files that Doxygen depends on or will link to.
Running `make doxygen` in the `documentation` directory runs Doxygen against the header
files in the `include` directories and generates output files in an `html` directory
inside your `documentation/O.$(EPICS_HOST_ARCH)' build directory.

Some of these APIs were documented in the old
[Application Developers Guide](https://epics.anl.gov/base/R3-16/2-docs/AppDevGuide/AppDevGuide.html),
looking for the header filename or routine names on the
[Index page](https://epics.anl.gov/base/R3-16/2-docs/AppDevGuide/indexname.html)
is a quick way to find out.

Add your annotations by editing the header files in their original source directory,
not in the `include` install directories.
If you find yourself trying to edit a read-only file you are editing the installed copy,
not the original.
To look at the results, run `make inc` in the nearest parent of your source directory
that contains an `O.Common` subdirectory,
then go up to the `documentation` directory again and run `make doxygen` there.

Once you're happy the Doxygen output from your additions to a header file,
you should also add the filename (omitting the path and `.h` extension) to the
`documentation/Makefile.headers` file. This will tell Sphinx to publish the
Doxygen generated from that header.

When you create an epics-base Rull Request or push additional commits to it,
the full publication chain will be run automatically, including the Sphinx
processing, as one of the Continuous Integration checks that all epics-base PRs
trigger. You can view the result by clicking on the link labelled
"docs/readthedocs.org:epics-base" within the CI checks area of your PR page:

<img width="864" height="198" alt="image" src="https://github.com/user-attachments/assets/0b876641-5cce-4eca-b62e-052219a014bd" />


If you don't have experience using GitHub to create Pull Requests,
ask other Codeathon participants if they would help you.

***

The unchecked files listed below are for the public APIs that do not yet have Doxygen annotations.

## `modules/libcom/src/*`

- [x] asLib.h - Martin Stegler
- [x] epicsConvert.h - Martin Stegler
- [x] epicsEndian.h - Martin Stegler
- [x] epicsFindSymbol.h - Martin Stegler
- [x] epicsInterrupt.h - Martin Stegler
- [x] epicsTimer.h - Martin Stegler
- [x] errMdef.h - Martin Stegler
- [x] errSymTbl.h - Martin Stegler
- [x] generalTimeSup.h - Martin Stegler
- [x] gpHash.h - Martin Stegler
- [x] iocLog.h - Martin Stegler
- [x] taskwd.h - Martin Stegler


## `modules/ca/src/client`

These APIs are documented in the Channel Access Reference Manual
(`html/CAref.html` in your Base tree after the `make inc` step above).

- [x] addrList.h - Martin Stegler
- [x] cadef.h - Martin Stegler
- [x] caerr.h - Martin Stegler
- [x] caeventmask.h - Martin Stegler
- [x] db_access.h - Martin Stegler


## `modules/database/src/ioc/*`

- [x] callback.h - Martin Stegler
- [x] dbAccess.h - Klemen Vodopivec
- [x] dbAccessDefs.h - Klemen Vodopivec
- [x] dbAddr.h - Klemen Vodopivec
- [x] dbBase.h - Klemen Vodopivec
- [x] dbEvent.h - Klemen Vodopivec
- [x] dbExtractArray.h - Klemen Vodopivec
- [x] dbLoadTemplate.h - Klemen Vodopivec
- [x] dbLock.h - Klemen Vodopivec
- [x] dbNotify.h - Klemen Vodopivec
- [x] dbScan.h - Klemen Vodopivec
- [ ] dbServer.h
- [ ] dbStaticLib.h
- [ ] db_access_routines.h
- [ ] db_convert.h
- [ ] db_field_log.h
- [ ] guigroup.h
- [ ] iocInit.h
- [ ] link.h
- [ ] recGbl.h
- [ ] recSup.h
- [ ] special.h

## Lower priority `modules/database/src/ioc/*`

- [ ] cvtTable.h
- [ ] dbBkpt.h
- [ ] dbCa.h
- [ ] dbCaTest.h
- [ ] dbConstLink.h
- [ ] dbConvertFast.h
- [ ] dbConvert.h
- [ ] dbConvertJSON.h
- [ ] dbDbLink.h
- [ ] dbFldTypes.h
- [ ] dbJLink.h
- [ ] registryCommon.h
- [ ] registryDeviceSupport.h
- [ ] registryDriverSupport.h
- [ ] registryFunction.h
- [ ] registry.h
- [ ] registryJLinks.h
- [ ] rsrv.h

## Do not annotate

The headers listed below are for internal use,
or are less common APIs that may be deprecated.

### `modules/libcom/RTEMS`

- [ ] epicsMemFs.h
- [ ] epicsNtp.h
- [ ] epicsRtemsInitHooks.h

### `modules/libcom/src/*`

- [ ] epicsSingleton.h
- [ ] epicsThreadPool.h
- [ ] fdManager.h
- [ ] fdmgr.h
- [ ] libComRegister.h
- [ ] locationException.h
- [ ] osiClockTime.h
- [ ] osiPoolStatus.h
- [ ] osiWireFormat.h
- [ ] resourceLib.h
- [ ] tsDLList.h
- [ ] tsFreeList.h
- [ ] tsMinMax.h
- [ ] tsSLList.h

### `modules/ca/src/client`

- [ ] caDiagnostics.h
- [ ] caProto.h
- [ ] caVersion.h
- [ ] cacIO.h
- [ ] net_convert.h

### `modules/database/src/ioc/*`

- [ ] asCa.h
- [ ] asDbLib.h
- [ ] asIocRegister.h
- [ ] dbIocRegister.h
- [ ] dbStaticIocRegister.h
- [ ] dbtoolsIocRegister.h
- [ ] iocshRegisterCommon.h
- [ ] miscIocRegister.h
- [ ] registryIocRegister.h
- [ ] registryRecordType.h
