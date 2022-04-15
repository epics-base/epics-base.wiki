# Code-a-thon project ideas

Collection of projected ideas for codeathon sessions.

## Bugs tagged 'codeathon'

* [On Launchpad](https://bugs.launchpad.net/epics-base/+bugs?field.tag=codeathon)
* [On GitHub](https://github.com/epics-base/epics-base/labels/Codeathon)


## Periodic SCAN tasks use `clock_nanosleep()`

* Added by: @mdavidsaver
* Claimed by: till-s
* Difficulty: high

Currently `periodicTask()` in dbScan.c uses relative sleeps coupled with measurement logic which attempts to provide accurate rates.
Recommended practice favors deadline sleeps.  eg. POSIX 2011 adds `clock_nanosleep(CLOCK_MONOTONIC, TIMER_ABSTIME, ...)`.

Explore the possibility and benefits of changing some/all targets to use a deadline sleep.
If portability proves impossible, I think it would still be worthwhile to have a special
case for POSIX targets using `clock_nanosleep()`.

The difficulty of this task is first in investigating portability, and second in measuring effects.
May be a good task for someone with an interest in RT Linux.


## Add help for iocsh commands

* Added by: @mdavidsaver
* Claimed by: ?
* Difficulty: low

Add/expand the `iocshFuncDef::usage` messages for the builtin IOC shell commands.
This string is printed by `help <cmd>`.
Most of these commands were documented in the [Application Developers Guide](https://epics.anl.gov/base/R3-16/2-docs/AppDevGuide/AppDevGuide.html) – look in the IOC Test Facilities chapter, or in the index.


## Cleanup compiler warnings

* Added by: @mdavidsaver
* Claimed by: ?
* Difficulty: low/moderate

Build Base with a recent compiler(s): GCC (eg. `>= 8`), clang, and/or msvc.  Triage the various warnings.  Identify any actual issues, and quiet false positives.

A task for multiple people working together.  eg. could be partitioned by module and/or compiler.
Check the LGTM.com scanner output for other similar kinds of issues.


## MSVC `printf()` spec. validation

* Added by: @mdavidsaver
* Claimed by: ?
* Difficulty: low/moderate

See about applying [`_Printf_format_string_`](https://docs.microsoft.com/en-us/cpp/code-quality/annotating-function-parameters-and-return-values) and the `-analysis` compiler pass to various printf wrapper functions in Base.

This feature works ~like `__attribute__((format, ...` with GCC/clang, but is expressed differently.  So the existing `EPICS_PRINTF_STYLE()` macro won't be enough.


## Improve the CAS error message generated when an IOC gets port-scanned

* Added by: @anjohnson
* Claimed by: ?
* Difficulty: moderate

cf. previous work https://github.com/epics-base/epics-base/pull/141

Read [this tech-talk thread](https://epics.anl.gov/tech-talk/2021/msg00064.php).

The code that needs changing is in [camessage.c::camessage()](https://github.com/epics-base/epics-base/blob/7050bded319cafcb92b14ff82a95716aa44dffcd/modules/database/src/ioc/rsrv/camessage.c#L2453).
In the case described in tech-talk above, checking the condition `msg.m_cmmd < NELEMENTS(tcpJumpTable)` would have indicated that the TCP socket was not opened by a real CA client. There may be better ways to distinguish the first message received over TCP from a pre-3.12.0-beta1 client, but the IOC should attempt to detect non-CA clients and report them as such.

Github issue: https://github.com/epics-base/epics-base/issues/128


## Improve the compress record to work while buffers are partially filled

* Added by: @ralphlange
* Claimed by: ?
* Difficulty: moderate

Read [this tech-talk thread](https://epics.anl.gov/tech-talk/2021/msg00239.php).

As described in the tech-talk thread, after adding a field to the record to switch on this option, the compress record would not wait until the input buffers are filled before starting to execute its algorithm, but provide best effort on a partial buffer before that.

A compress record e.g. showing the average of a signal over the last hour would benefit from showing the average of all samples it has until the ring buffer is full (i.e., during the first hour after reboot). The record should signal the "incomplete buffer" mode by setting STAT/SEVR - with the severity being configurable, probably.


## Add CI builds for Linux/ARM and/or aarch64

* Added by: @mdavidsaver
* Claimed by: ?
* Difficulty: moderate

Add builds for `linux-arm` and `linux-aarch64` for one of the CI builder services.
One option is cross-compiling from an ubuntu VM w/ github actions.
A native ARM builder would be nice, but atm. I don't think any of the free services offer this.

cf. https://github.com/epics-base/ci-scripts/issues/67


## Create set of container images with different EPICS Base releases for testing 

* Added by: @ralphlange
* Claimed by: ?
* Difficulty: low/moderate

Invent the recipe for creating Linux container images with EPICS Base of a variety of released versions, to facilitate easier interoperability and regression testing (e.g., Channel Access across versions and changes in the database parser).

Ideally, these images would be available on DockerHub for easy access by all kinds of CI and manual testing.


## Update .gitignore db match for case insensitive filesystems  

* Added by: @freddieakeroyd
* Claimed by: ?
* Difficulty: low

EPICS has a toplevel `db` generated directory (for installs) and a `yyyApp/Db` directory for original source. If a `.gitignore` file contains the pattern `db` or `db/` this will work fine on Linux to exclude the generated top level directory, but on systems with case insensitive file systems (such as windows) it will also match `yyyApp/Db` and so newly created db files could get initially missed. This issue is most likely to happen if you are working on a vendor branch workflow where you unpack a new tar files onto your own vendor branch before merging to your own master, newly added db files in the tar file would get excluded from a subsequent simple `git add`. 

The task would involve checking `.gitignore` files for repositories in https://github.com/epics-modules/ and submitting PRs changing `db` or `db/` to `/db/` where necessary.


## Add Doxygen annotations to C/C++ header files

* Added by: @anjohnson
* Difficulty: low
* Claiming: List the name(s) of the header file(s) you work on in a GitHub Discussions message.

https://github.com/epics-base/epics-base/wiki/Header-annotations-project

At the previous Codeathon we started annotating the C/C++ API header files for the libCom library that get installed into the `base/include` directory so they can be parsed by the [Doxygen](http://www.doxygen.nl/manual/docblocks.html) to generate reference documentation. The task then was to take the API descriptions from the libCom and libCom OSI chapters of the Application Developers Guide and add them to the relevant header files as Doxygen annotations. Many of those annotations were completed, but there are still others including all the APIs for the IOC code.

This task requires you to checkout and build the EPICS 7.0 development branch, and to have installed the Doxygen program and any tools which it needs (the tool `dot` is used to generate diagrams for instance). To run Doxygen: `cd documentation; make`. To view the results in your browser, use File Open and navigate to the `base/documentation/O.linux-x86_64/html` directory (or its equivalent for your `$EPICS_HOST_ARCH` setting) and open the `index.html` file to see the main page.

Many of the APIs in the include files are described detail in the [EPICS Application Developers Guide](https://epics.anl.gov/base/R3-16/2.php) &mdash; that link goes to the last version we published, for Base-3.16.2. Chapters 19 and 20 document the libCom APIs, about half of which were annotated at the last Codeathon so we recommend continuing to work on these first. Note that the header files get installed into the `base/include` directory when you build EPICS so don't edit them there (your editor might not let you anyway since they should be installed read-only); find them inside the `base/modules/libcom/src` area, edit them there and run `make` in that directory before running `make` in the `base/documentation` directory to run Doxygen.


## Create tests for functionality of the Base record types and device support
* Added by: @anjohnson
* Difficulty: medium-low
* Claiming: TBD

The self-tests in Base (`make runtests` or `make tapfiles test-results`) don't cover the behavior of many of the built-in record types 
and soft device support included. New tests that demonstrate the documented operation of these would be welcome. A first project might be to examine what tests would be worth adding.


## Generated Base Documentation: Provide versioned content on ReadTheDocs
* Added by: @ralphlange
* Difficulty: medium
* Claiming: @ralphlange & Timo

The generated documentation from EPICS Base (Doxygen and static HTML) should be prepared for Read-The-Docs in a way that allows browsing it by release version.

RTD provides the necessary tools and configurations, the modularized structure of Base is making this more complicated than usual.