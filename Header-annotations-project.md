Roughly prioritized TODO list of 2023 Codeathon projects to add/fix/verify Doxygen-annotated comments in public headers.

You can find the published Doxygen output from the EPICS 7.0.7 release [here](https://epics.anl.gov/base/R7-0/7-docs/doxygen/index.html).

Many of the headers in Base already have annotations, which can be good examples to follow if you're not sure how to do something.
If you find a file marked as "Done" below which still needs work, please un-check it here an add a note that it's incomplete.
There are also files which don't appear in this list which might be worth working on, if unsure about them please ask.

Some header files come in different versions that are specific to a particular OS (in subdirectories under `modules/libcom/src/osi/os`), or to a particular compiler (in subdirectories under `modules/libcom/src/osi/compiler`). Doxygen only extracts annotations from the files that were installed in the top-level include directory tree for the host OS and compiler used. For now we've been concentrating on the Linux and GCC versions, but if you're using a different compiler or OS you can annotate those one as well (the Linux/GCC version might already have been done, so copy the annotation comments from there if it has).

Please edit this Wiki page to "claim" a file by adding your @name to it in the list below, then once you've finished you can add a link to your PR. The check-box will be marked as completed after your PR has been merged.

## How to check out Base-7.0, install headers and run Doxygen

These steps should be sufficient to get started, assuming you have all the necessary programs installed:

```
$ git clone git@github.com:epics-base/epics-base.git base-7.0
...
$ cd base-7.0
$ make inc
$ cd documentation
$ make
```
The `make` command will run Doxygen against the header files in the `include` directories and generating output files in an `html` directory inside your `documentation/O.$(EPICS_HOST_ARCH)' build directory.

Add your annotations by editing the header files in their original source directory (not in the `include` install directories). To look at the results, run `make inc` in the nearest parent of your source directory that contains an `O.Common` subdirectory, then go up to the `documentation` directory again and run `make` there to re-run Doxygen.

If you don't have experience using GitHub to create a Pull Request, ask other participants if they can help you.

***

## Common libCom

- [x] errlog.h @mp49 (Matt Pearson) - done [here](https://github.com/epics-base/epics-base/pull/127)
- [x] ellLib.h - existing annotations seem clear enough to @KathrynBaker
- [x] epicsTime.h - existing annotations seem clear enough to @KathrynBaker
- [x] epicsTypes.h @DominicOram - done [here](https://github.com/epics-base/epics-base/pull/122)
- [x] epicsThread.h - existing annotations seem clear enough to @KathrynBaker
- [x] epicsAssert.h - existing annotations seem clear enough to @KathrynBaker
- [x] cantProceed.h - existing annotations seem clear enough to @KathrynBaker
- [x] epicsStdio.h @KathrynBaker - PR [here](https://github.com/epics-base/epics-base/pull/143)
- [x] epicsMutex.h - seems to be documented already (checked by Matt Pearson)
- [ ] epicsGuard.h @brendanchandler PR [here](https://github.com/epics-base/epics-base/pull/247)
- [x] epicsStdlib.h @mp49 (Matt Pearson) - done [here](https://github.com/epics-base/epics-base/pull/139)
- [ ] epicsString.h @echandler-anl PR [here](https://github.com/epics-base/epics-base/pull/244)
- [x] epicsEvent.h
- [x] epicsExit.h
- [x] macLib.h
- [x] epicsUnitTest.h
- [ ] testMain.h @brendanchandler PR [here](https://github.com/epics-base/epics-base/pull/247)
- [ ] osiSock.h @brendanchandler PR [here](https://github.com/epics-base/epics-base/pull/247)
- [x] shareLib.h
- [x] epicsExport.h

## Less common libCom

- [ ] logClient.h @echandler-anl PR [here](https://github.com/epics-base/epics-base/pull/244)
- [x] bucketLib.h
- [x] epicsGeneralTime.h
- [x] freeList.h @KathrynBaker - PR [here](https://github.com/epics-base/epics-base/pull/121)
- [ ] osiProcess.h @echandler-anl PR [here](https://github.com/epics-base/epics-base/pull/244)
- [ ] ipAddrToAsciiAsynchronous.h @brendanchandler
- [ ] generalTimeSup.h @brendanchandler
- [ ] epicsSpin.h @echandler-anl PR [here](https://github.com/epics-base/epics-base/pull/244)
- [ ] epicsStackTrace.h @echandler-anl PR [here](https://github.com/epics-base/epics-base/pull/244)
- [x] envDefs.h
- [ ] epicsAtomic.h @echandler-anl [here](https://github.com/epics-base/epics-base/pull/259)
- [ ] epicsConvert.h
- [ ] epicsEndian.h
- [ ] epicsTimer.h
- [x] epicsRingBytes.h
- [x] epicsRingPointer.h
- [x] epicsSignal.h
- [ ] epicsInterrupt.h
- [x] epicsMessageQueue.h
- [ ] epicsFindSymbol.h
- [x] devLib.h
- [x] devLibVME.h
- [x] devLibVMEImpl.h
- [ ] errMdef.h
- [ ] errSymTbl.h
- [x] postfix.h

## libca

- [ ] cadef.h
- [ ] caerr.h
- [ ] caProto.h
- [ ] net_convert.h
- [ ] db_convert.h
- [ ] db_access_routines.h

## Common dbCore

- [ ] callback.h @oksanagit
- [x] alarm.h
- [ ] recGbl.h @oksanagit
- [ ] recSup.h
- [ ] dbChannel.h @oksanagit
- [ ] iocsh.h @roehrig
- [ ] initHooks.h @oksanagit
- [ ] iocInit.h
- [x] dbDefs.h
- [ ] dbAccessDefs.h
- [ ] dbAccess.h
- [ ] dbAddr.h
- [ ] dbBase.h @KuktaeKim PR [here](https://github.com/epics-base/epics-base/pull/271)
- [x] devSup.h
- [x] drvSup.h
- [ ] link.h
- [ ] dbEvent.h
- [ ] dbLock.h
- [ ] dbStaticLib.h
- [ ] dbScan.h
- [ ] dbUnitTest.h

## Less common dbCore

- [ ] asLib.h
- [ ] special.h
- [ ] gpHash.h
- [ ] guigroup.h
- [ ] dbNotify.h
- [ ] dbServer.h
- [ ] dbLoadTemplate.h
- [ ] dbExtractArray.h
- [ ] db_field_log.h

## Unclassified

- [ ] addrList.h
- [ ] adjustment.h
- [ ] alarmString.h
- [ ] asCa.h
- [ ] asDbLib.h
- [ ] asIocRegister.h
- [ ] asTrapWrite.h
- [ ] cacIO.h
- [ ] caDiagnostics.h
- [ ] caeventmask.h
- [ ] chfPlugin.h
- [ ] compilerDependencies.h
- [x] cvtFast.h @KathrynBaker - PR [here](https://github.com/epics-base/epics-base/pull/121)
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
- [ ] dbIocRegister.h
- [ ] dbJLink.h
- [x] dbLink.h
- [ ] dbmf.h
- [x] dbState.h
- [ ] dbStaticIocRegister.h
- [ ] dbtoolsIocRegister.h
- [x] epicsReadline.h
- [ ] epicsTempFile.h
- [ ] iocLog.h
- [ ] iocshRegisterCommon.h
- [ ] libComRegister.h
- [ ] miscIocRegister.h
- [ ] registryCommon.h
- [ ] registryDeviceSupport.h
- [ ] registryDriverSupport.h
- [ ] registryFunction.h
- [ ] registry.h
- [ ] registryIocRegister.h
- [ ] registryJLinks.h
- [ ] registryRecordType.h
- [ ] taskwd.h

## Ignore.  Internal, obscure...

- [ ] osiClockTime.h
- [ ] epicsSingleton.h
- [ ] epicsMemFs.h
- [ ] osiPoolStatus.h
- [ ] osiWireFormat.h
- [ ] epicsThreadPool.h
- [ ] resourceLib.h
- [ ] rsrv.h
- [ ] fdManager.h
- [ ] fdmgr.h
- [ ] tsDLList.h
- [ ] tsFreeList.h
- [ ] tsMinMax.h
- [ ] tsSLList.h
- [ ] locationException.h
