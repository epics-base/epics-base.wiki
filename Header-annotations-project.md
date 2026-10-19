# This Project is Currently Suspended

There have been many contributions of Doxygen annotations to EPICS at previous Codeathons that have not yet been merged.
I have been working on updating them for merging as I get time, so may existing PRs have already been worked on in private.
I have also experimented with having AI do the (somewhat boring) work to annotate headers, with encouraging results.
Thus I believe Codeathon effort is better spent on other tasks.

Please talk to me if you are interested in helping with this though.

- Andrew Johnson


## Codeathon projects to add/fix/verify Doxygen-annotated comments in public headers.

You can find the Doxygen HTML output from the EPICS 7.0.10 release
[here](https://epics.anl.gov/base/R7-0/10-docs/doxygen/files.html).
The EPICS release process passes Doxygen's XML output through Sphinx,
to generate the API Documentation that for the EPICS 7.0.10 release was
published [here](https://docs.epics-controls.org/projects/base/en/b7.0.10/)
in the "C++ Headers" section.

Doxygen only indexes and links to annotations from its `files.html` page that
include the `@file` keyword (or `\file`, see below).
Make sure you include that keyword in the file.
The EPICS Sphinx configuration only publishes annotated output to the "C++ Headers"
page for headers that are listed in `documentation/Makefile.headers`.
Parallel modifications to that file will generate merge conflicts when multiple
pull requests are merged.
As a result we may not merge these annotation projects until the end of the week
when most PRs will have been completed, to reduce conflicts between PRs.

Many of the headers in Base already have annotations, which can be good
examples to follow if you're not sure how to format something.
If you find annotations in a file that could use some additional work,
feel free to add that below with a note that you're working on it.

There are header files in Base without annotations that don't appear in the lists here,
they might be APIs that we are deprecating; if unsure about one please ask.
If you are working from a full recursive checkout of epics-base, be aware that headers
from the PVA sub-modules are not parsed for annotations by this process;
they have their own module-specific Doxygen configuration.

Some header files have multiple copies that are specific to a particular OS
(e.g. in subdirectories under `modules/libcom/src/osi/os`),
or to a particular compiler
(under `modules/libcom/src/osi/compiler`).
Doxygen is configured to only parse annotations from files installed into the
top-level `include` directory tree,
which will only contain files for the host OS and compiler you build for.
It can also get confused by multiple files with the same filename,
so we avoid processing documentation in a build that compiles multiple targets.
We have been concentrating on the Linux and GCC header files,
but if you're building on a different compiler or OS you can annotate others as well
(the Linux/GCC version might already have annotations, so copy any appropriate
comments from there if they exist before writing new ones).

Doxygen annotations keywords can start with either an `@` or `\` character,
and the files in epics-base have used both.
We find that it's much easier to grep for keywords starting with `@`,
but either are acceptable.

## How to claim projects

Please edit this Wiki page to "claim" a file by adding your name to it in the appropriate list below,
then once you've submitted your changes, add a link to your PR as well.

***

## How to check out Base-7.0, install headers and run Doxygen

These steps should be sufficient to get started, assuming you have all the dependencies installed:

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
inside your `documentation/O.$(EPICS_HOST_ARCH)` build directory.
In a browser File :: Open dialog, bring up `files.html` inside that `html` directory to
quickly navigate to a specific header's annotations.

Some of these APIs were previously documented in the original
[Application Developers Guide](https://epics.anl.gov/base/R3-16/2-docs/AppDevGuide/AppDevGuide.html).
Looking for the header filename or routine names on that document's
[Index page](https://epics.anl.gov/base/R3-16/2-docs/AppDevGuide/indexname.html)
is a quick way to find them.

Please start a new branch from the `origin/7.0` branch for
each file you annotate, then push and create a separate PR for each branch.
Separate branches and PRs requires a little more work,
but reviewing the result is easier and quicker then when multiple files are
annotated in the same branch and PR.

Add annotations by editing the header files in their original source directory,
not in the `include` install tree.
If you find yourself editing a read-only file you have opened an installed copy,
not the original.
Don't change that file, your edits to it could easily be lost.
Close that file and find the original to work on instead.

To look at the results, run `make inc` in the nearest parent of your source directory
that contains an `O.Common` subdirectory to install the modified header,
then go up to the `documentation` directory and run `make doxygen` there.
If you're remembered to include the `@file` keyword,
a link to the processed header should appear when you reload the `files.html` document.

Once you're happy the Doxygen output from your additions to a header file,
you should also add the filename (omitting the path and `.h` extension) to the
`documentation/Makefile.headers` file.
This will tell Sphinx to publish and link to the API descriptions from that header
in appropriate section of the "C++ Headers" page.

We aren't suggesting that you install Sphinx and run that processing locally though,
as this requires specific older versions of several Python packages.
When you create your epics-base Pull Requests or push additional commits to them,
the full publication chain including the Sphinx processing will be run automatically,
as one of the Continuous Integration checks that all epics-base PRs trigger.
You can view the result by clicking on the link labelled
"docs/readthedocs.org:epics-base" within the CI checks area of your PR page:

<img width="864" height="198" alt="image" src="https://github.com/user-attachments/assets/0b876641-5cce-4eca-b62e-052219a014bd" />

If you don't have experience using GitHub to create Pull Requests,
ask other Codeathon participants for help.

***

## Header Files to be Annotated

The header files listed below are for major public APIs that don't
already have Doxygen annotations in the 7.0 branch or in a PR.

### `modules/database/src/ioc/*`

- [ ] dbAccess.h @irierr https://github.com/epics-base/epics-base/pull/797
- [ ] dbAccessDefs.h @ronaldomercado https://github.com/epics-base/epics-base/pull/811
- [ ] dbAddr.h @ReBarsotti-HZB https://github.com/epics-base/epics-base/pull/800
- [ ] dbBase.h @ronaldomercado https://github.com/epics-base/epics-base/pull/815
- [x] dbConvertFast.h
- [ ] dbConvert.h
- [ ] dbEvent.h - already annotated (?)
- [ ] dbExtractArray.h @ReBarsotti-HZB (already annotated) https://github.com/epics-base/epics-base/pull/822
- [ ] dbFldTypes.h @ReBarsotti-HZB https://github.com/epics-base/epics-base/pull/809
- [ ] dbJLink.h
- [ ] dbLoadTemplate.h
- [ ] dbLock.h @ReBarsotti-HZB https://github.com/epics-base/epics-base/pull/821
- [ ] dbNotify.h
- [ ] dbScan.h
- [x] dbServer.h
- [x] dbStaticLib.h - Claude AI
- [ ] db_field_log.h
- [ ] guigroup.h
- [ ] iocInit.h @ReBarsotti-HZB https://github.com/epics-base/epics-base/pull/804
- [ ] link.h
- [ ] recGbl.h
- [ ] recSup.h
- [ ] special.h

## Lower Priority

### `modules/libcom/src/*`

- [ ] registry.h
- [x] taskwd - Claude AI

### `modules/database/src/ioc/*`

- [ ] cvtTable.h
- [ ] dbBkpt.h
- [ ] dbCa.h
- [ ] dbCaTest.h
- [ ] dbConstLink.h
- [ ] dbConvertJSON.h
- [ ] dbDbLink.h
- [ ] db_access_routines.h
- [ ] db_convert.h
- [ ] registryCommon.h
- [ ] registryDeviceSupport.h
- [ ] registryDriverSupport.h
- [ ] registryFunction.h
- [ ] registryJLinks.h
- [ ] rsrv.h

***

## Header Files to be Reviewed and Fixed

The header files below had Doxygen annotations added
at a previous Codeathon in [pull-request #349](https://github.com/epics-base/epics-base/pull/349),
but the review comments in that PR haven't been acted on since.
Changes on the 7.0 branch since then have also created
conflicts with some of the PR's annotations,
which must be resolved by hand.

Unless [Martin Stegler](https://github.com/SteglerFMB)
is attending this Codeathon his changes can be adopted,
fixed and resubmitted in a new PR.
Please credit Martin if you included any of his changes;
maybe cherry-pick his commit(s) for the file you work on into
your branch, then commit your modifications after that.

Some conflicting files check-marked below have had annotations
added to the 7.0 branch already. These conflicts should be
reviewed carefully to decide how best to proceed.

### `modules/libcom/src/*`

- [ ] epicsConvert.h
- [ ] epicsEndian.h
- [ ] epicsFindSymbol.h
- [ ] epicsInterrupt.h
- [ ] epicsTimer.h
- [ ] generalTimeSup.h
- [ ] gpHash.h
- [ ] iocLog.h
- [ ] taskwd.h

- [ ] asLib.h - Conflict
- [ ] errMdef.h - Conflict
- [ ] errSymTbl.h - Conflict

### `modules/ca/src/client`

- [ ] addrList.h

- [x] cadef.h - Conflict
- [x] caerr.h - Conflict
- [x] caeventmask.h - Conflict
- [x] db_access.h - Conflict

### `modules/database/src/ioc/*`

- [x] callback.h - Conflict

***

## Header Files with Broken Annotations.

Several headers are provided with the epicsAtomic APIs,
included by different targets depending on the compiler and OS
that builds them.
The 7.0 branch has annotations in the main header file
(check-marked below),
but they don't currently appear in the Doxygen HTML file.
The other headers may not need annotating as they provide
implementations for the API on different targets.

### `modules/libcom/src/*`

- [x] epicsAtomic.h - Incomplete/broken
- [ ] epicsAtomicCD.h
- [ ] epicsAtomicDefault.h
- [ ] epicsAtomicGCC.h
- [ ] epicsAtomicOSD.h

***

## Do not annotate

The headers listed below are intended for internal use,
or cover APIs that are not recommended for new code.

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
