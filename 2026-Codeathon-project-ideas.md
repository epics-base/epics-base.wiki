# 2026 Codeathon Project Ideas

A collection of projects and development ideas for EPICS Codeathon sessions. They are not presented in any particular order.

## Review and/or Test Pull Requests

* [EPICS Base Pull Requests](https://github.com/epics-base/epics-base/pulls?q=is%3Apr+is%3Aopen+draft%3Afalse)
* [EPICS Documentation Pull Requests](https://github.com/epics-docs/epics-docs/pulls?q=is%3Apr+is%3Aopen+draft%3Afalse)

Check the existing discussions and when there was last any activity to judge whether a particular PR is in need of review. Concentrate on PRs from this Codeathon, but if you see an older PR in an area that you have experience in we'd be happy for any additional insight that you might have in that area.

********

## Bugs labelled 'Codeathon'

* [EPICS Base](https://github.com/epics-base/epics-base/issues?q=is%3Aissue%20state%3Aopen%20label%3ACodeathon)
* [EPICS Documentation](https://github.com/epics-docs/epics-docs/labels/Codeathon)
* [EPICS Archiver Appliance](https://github.com/archiver-appliance/epicsarchiverap/labels/Codeathon)

********

## Add Doxygen annotations to C/C++ header files

* Added by: @anjohnson
* Difficulty: low
* Claiming: Edit the wiki page linked below

https://github.com/epics-base/epics-base/wiki/Header-annotations-project

At previous Codeathons we have been annotating the public C/C++ API header files that get installed into the `base/include` directory so they can be parsed by [Doxygen](http://www.doxygen.nl/manual/docblocks.html) to generate reference documentation. The task then was to take the API descriptions from the libCom and libCom OSI chapters of the Application Developers Guide and add them to the relevant header files as Doxygen annotations. Many of those annotations have now been completed, but there are still many remaining, including those for the IOC and Channel Access APIs.

This task requires you to checkout and build the EPICS 7.0 development branch, and to have installed the Doxygen program and any tools which it needs (the tool `dot` is used to generate diagrams for instance, that may be installed as part of GraphicsMagick). Before you can run Doxygen you must have configured and built Base for your host architecture, or at least run `make inc` at the top level. Run that again after you've edited any header files (don't edit files directly in the `include` directory, it's easy to lose all your work if you do that). Then to have Doxygen process the annotations `cd documentation; make`. To view the results in your browser, use File Open and navigate to the `base/documentation/O.linux-x86_64/html` directory (or its equivalent for your `$EPICS_HOST_ARCH` setting) and open the `index.html` file to see the main page.

Many of the APIs in the include files are described detail in the [EPICS Application Developers Guide](https://epics.anl.gov/base/R3-16/2.php) &mdash; that link goes to the last version we published, for Base-3.16.2. There's a useful Index at the end of that which can help you find documentation about specific functions or commands.

********

## Create tests for functionality of the Base record types and device support
* Added by: @anjohnson
* Difficulty: medium-low
* Claiming: Edit this wiki page, add your name/handle to the record type in the list below:

The following records have PRs adding tests:
- calcout: https://github.com/epics-base/epics-base/pull/659
- stringout: https://github.com/epics-base/epics-base/pull/658

The following records do not appear to have tests in EPICS base:
- aai
- aao
- ao
- aSub
- calc
- event
- fanout
- histogram
- int64in
- int64out
- longin
- lsi
- lso
- mbbi
- mbbo
- permissive
- sel
- state
- stringin
- subArray
- waveform

0. xxRecord your-name

The self-tests in Base (`make runtests` or `make tapfiles test-results`) don't cover the behavior of many of the built-in record types 
and soft device support included. Some do have tests, although they might only cover some more recently-added functionality. New tests that demonstrate the documented operation of these would be welcome. The descriptions in the Record's reference page might also be out of date, so please check and update the text first and ask if you're not sure — in general the code should be definitive. A first project might be to examine what tests would be worth adding.

********

## Language Server for DSLs

Create [Language Server](https://microsoft.github.io/language-server-protocol/)s for some of the Domain Specific Languages (DSLs) of the EPICS world.  The most useful, and most difficult, being the DB/DBD language.  Other possibilities include IOCsh or ACF.  The Language Server Protocol (LSP) is an editor agnostic means for UIs to be made aware of language specific context.  Supported by [many](https://microsoft.github.io/language-server-protocol/implementors/tools/) programming IDEs and advanced editors.

* Added by: @mdavidsaver
* Claimed by: @AlexanderWells-diamond 
* Difficulty: high

********

## Add/Update CI-Scripts for modules

* Added by Core Group
* Difficulty: low-medium

Check the EPICS module repositories in the [epics-modules organization](https://github.com/epics-modules) for modules with no CI script integration, or with broken or outdated configurations. Using the instructions in the EPICS [CI-Scripts module](https://github.com/epics-base/ci-scripts) to add CI configuration files to the module. At GitHub you will have work in the main branch and enable the Actions process for it to run the scripts.

How to Claim: Add the module(s) you are working on to this list:

- 

********

## Check C23 (gcc-15) compatibility of modules

* Added by @dirk-zimoch
* Claimed by:
* Difficulty: medium

With gcc-15, several EPICS modules fail to compile, because gcc switched from C17 to the C23 standard which has stricter type checks for function pointers. In particular device support tables and maybe record support tables and callback functions may now cause compiler errors where earlier compiler versions issued just warnings. Other obsolete C coding style may cause errors as well, such as functions without prototypes.

Check the EPICS module repositories in the [epics-modules organization](https://github.com/epics-modules) for gcc-15/C23 compatibility. List the modules which have problems to compile, the modules which have pending (and working) pull requests to make them compile, and create pull requests for modules that don't have one yet.

This task requires that you have gcc-15 installed, of course.

********

## Prepare to Release the caPutLog module

* Added by: @anjohnson
* Claimed by: @LatifKabir
* Difficulty: low

[Several commits](https://github.com/epics-modules/caPutLog/compare/R4.1...master) have been merged into the
[caPutLog module](https://github.com/epics-modules/caPutLog) since the last release, but the
[documentation](https://github.com/epics-modules/caPutLog/blob/master/docs/index.rst) and
[Release Notes](https://github.com/epics-modules/caPutLog/blob/master/docs/releasenotes.rst) files have not been updated to cover those changes. Create a Pull Request updating those documents.

Optional but encouraged:
- Build the module and run its self-tests, and check that the changes documented work as claimed.
- Confirm [this issue comment](https://github.com/epics-modules/caPutLog/issues/21#issuecomment-1927022728) that PVA puts to IOCs running the QSRV pvAccess server from EPICS 7.0.10 get logged.
- Build an IOC that includes QSRV2 from the PVXS module and test PVA puts to this as well.

********

## Investigate Codacy Unused Code issues

* Added by: @anjohnson
* Claimed by: @hanlet
* Difficulty: low

[This page](https://app.codacy.com/gh/epics-base/epics-base/issues/current?languages=C%2CCPP&categories=UnusedCode)
is a report from Codacy about C and C++ code in EPICS Base that may be superfluous.
The task is to investigate these individual reports (don't believe everything that it says), and create one or more
pull requests to remove any code that isn't actually needed.
Please look for and run any self-tests that relate to any code you remove, to confirm that it isn't needed.

********

## Remove Cygwin
* Added by: @anjohnson
* Claimed by: @hanlet
* Difficulty: low

There is no indication that Cygwin is still used.  It, and "all" references, have been removed - apart from release notes and VxWorks (which will be removed wholesale with v7.1). PR #818

********

## *Add more work packages here, like this*

* Added by: @me
* Claimed by: (filled during the event, probably @dev and @otherdev)
* Difficulty: low

Add/expand the xyz module to allow things that have never been done before.
