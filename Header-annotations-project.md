Roughly prioritized TODO list of 2022 Codeathon project to add/fix/verify Doxygen-annotated comments in public headers.

Many headers already have annotations, which can provide examples to follow if you're not sure how to do something.
If you find a file which has been marked as "Done" below still needs work, please un-check it here an add a note that it's incomplete.
There are also files which don't appear in this list which might be worth working on, if unsure please ask.

Please edit this Wiki page to "claim" a file by adding your @name to its list item below, then add a link to your. PR and mark "checked" (`[X]`) on completion.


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
- [ ] epicsGuard.h
- [x] epicsStdlib.h @mp49 (Matt Pearson) - done [here](https://github.com/epics-base/epics-base/pull/139)
- [ ] epicsString.h
- [x] epicsEvent.h
- [x] epicsExit.h
- [x] macLib.h
- [x] epicsUnitTest.h
- [ ] testMain.h
- [ ] osiSock.h
- [x] shareLib.h
- [x] epicsExport.h

## Less common libCom

- [ ] logClient.h
- [x] bucketLib.h
- [x] epicsGeneralTime.h
- [x] freeList.h @KathrynBaker - PR [here](https://github.com/epics-base/epics-base/pull/121)
- [ ] osiProcess.h
- [ ] ipAddrToAsciiAsynchronous.h
- [ ] generalTimeSup.h
- [ ] epicsSpin.h
- [ ] epicsStackTrace.h
- [x] envDefs.h
- [ ] epicsAtomic.h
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

- [ ] callback.h
- [x] alarm.h
- [ ] recGbl.h
- [ ] recSup.h
- [ ] dbChannel.h
- [ ] iocsh.h
- [ ] initHooks.h
- [ ] iocInit.h
- [x] dbDefs.h
- [ ] dbAccessDefs.h
- [ ] dbAccess.h
- [ ] dbAddr.h
- [ ] dbBase.h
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
