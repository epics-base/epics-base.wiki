# 2026 Codeathon Project Ideas

A collection of projects and development ideas for EPICS Codeathon sessions. They are not presented in any particular order.

## Test and Review Pull Requests

* [EPICS Base Pull Requests](https://github.com/epics-base/epics-base/pulls)
* [EPICS PVXS Pull Requests](https://github.com/epics-base/pvxs/pulls)
* [EPICS Documentation Pull Requests](https://github.com/epics-docs/epics-docs/pulls)
* [EPICS pvData Pull Requests](https://github.com/epics-base/pvDataCPP/pulls)
* [EPICS pvAccess Pull Requests](https://github.com/epics-base/pvAccessCPP/pulls)
* [EPICS pva2pva Pull Requests](https://github.com/epics-base/pva2pva/pulls)

Check the existing discussions and when there was last any activity to judge whether a particular PR is in need of review. Concentrate on PRs from this Codeathon, but if you see an older PR for an area that you have experience with we'd be happy for any additional insight that you might have about it.

********

## Triage and/or Fix Bugs Labelled 'Codeathon'

* [EPICS Base](https://github.com/epics-base/epics-base/labels/Codeathon)
* [EPICS Documentation](https://github.com/epics-docs/epics-docs/labels/Codeathon)

********

## Create tests for functionality of the Base record types and device support
* Added by: @anjohnson
* Difficulty: medium-low
* Claiming: Edit this wiki page, add your name/handle to the record type in the list below:

The following records have PRs adding tests:
- calcout: [PR #659](https://github.com/epics-base/epics-base/pull/659)
- stringout: [PR #658](https://github.com/epics-base/epics-base/pull/658)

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
- mbbo
- permissive (deprecated)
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

## Make INFO items available across the network

* Added by: @ralphlange
* Claimed by: 
* Difficulty: medium

Resurrect the existing attempt to make INFO items available across the network.

********

## *Add more work packages here, like this*

* Added by: @me
* Claimed by: (filled during the event)
* Difficulty: low

Add/expand the xyz module to allow things that have never been done before.
