Roughly prioritized TODO list of 2021 codeathon project to add/fix/verify doxygen annotated comments in public headers.

Some headers already have some annotations.  These could be verified or expanded if wrong/unclear.

Process in flux, please edit to "claim" by adding your @name and PR# to list items, then mark "checked" (`[X]`) on completion.


## Common libCom

- [ ] errlog.h @mp49 (Matt Pearson) - done [here](https://github.com/epics-base/epics-base/pull/127)
- [ ] ellLib.h - existing annotations seem clear enough to @KathrynBaker
- [ ] epicsTime.h - existing annotations seem clear enough to @KathrynBaker
- [ ] epicsTypes.h @DominicOram - done [here](https://github.com/epics-base/epics-base/pull/122)
- [ ] epicsThread.h - existing annotations seem clear enough to @KathrynBaker
- [ ] epicsAssert.h - existing annotations seem clear enough to @KathrynBaker
- [ ] cantProceed.h - existing annotations seem clear enough to @KathrynBaker
- [ ] epicsStdio.h @KathrynBaker - PR [here](https://github.com/epics-base/epics-base/pull/143)
- [ ] epicsMutex.h - seems to be documented already (checked by Matt Pearson)
- [ ] epicsGuard.h
- [ ] epicsStdlib.h @mp49 (Matt Pearson) - done [here](https://github.com/epics-base/epics-base/pull/139)
- [ ] epicsString.h
- [ ] epicsEvent.h
- [ ] epicsExit.h
- [ ] macLib.h
- [ ] epicsUnitTest.h
- [ ] testMain.h
- [ ] osiSock.h
- [ ] shareLib.h
- [ ] epicsExport.h

## Less common libCom

- [ ] logClient.h
- [ ] bucketLib.h
- [ ] epicsGeneralTime.h
- [ ] freeList.h @KathrynBaker - PR [here](https://github.com/epics-base/epics-base/pull/121)
- [ ] osiProcess.h
- [ ] ipAddrToAsciiAsynchronous.h
- [ ] generalTimeSup.h
- [ ] epicsSpin.h
- [ ] epicsStackTrace.h
- [ ] envDefs.h
- [ ] epicsAtomic.h
- [ ] epicsConvert.h
- [ ] epicsEndian.h
- [ ] epicsTimer.h
- [ ] epicsRingBytes.h
- [ ] epicsRingPointer.h
- [ ] epicsSignal.h
- [ ] epicsInterrupt.h
- [ ] epicsMessageQueue.h
- [ ] epicsFindSymbol.h
- [ ] devLib.h
- [ ] devLibVME.h
- [ ] devLibVMEImpl.h
- [ ] errMdef.h
- [ ] errSymTbl.h
- [ ] postfix.h

## libca

- [ ] cadef.h
- [ ] caerr.h
- [ ] caProto.h
- [ ] net_convert.h
- [ ] db_convert.h
- [ ] db_access_routines.h

## Common dbCore

- [ ] callback.h
- [ ] alarm.h
- [ ] recGbl.h
- [ ] recSup.h
- [ ] dbChannel.h
- [ ] iocsh.h
- [ ] initHooks.h
- [ ] iocInit.h
- [ ] dbDefs.h
- [ ] dbAccessDefs.h
- [ ] dbAccess.h
- [ ] dbAddr.h
- [ ] dbBase.h
- [ ] devSup.h
- [ ] drvSup.h
- [ ] link.h
- [ ] dbAccessDefs.h
- [ ] dbAccess.h
- [ ] dbAddr.h
- [ ] dbBase.h
- [ ] devSup.h
- [ ] drvSup.h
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
- [ ] cvtFast.h @KathrynBaker - PR [here](https://github.com/epics-base/epics-base/pull/121)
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
- [ ] dbLink.h
- [ ] dbmf.h
- [ ] dbState.h
- [ ] dbStaticIocRegister.h
- [ ] dbtoolsIocRegister.h
- [ ] epicsReadline.h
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
