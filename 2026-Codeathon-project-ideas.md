# 2026 Codeathon Project Ideas

A collection of projects and development ideas for EPICS Codeathon sessions.
They are not presented in any particular order.

## Test/Review and possibly adopt existing Pull Requests

* [EPICS Base Pull Requests](https://github.com/epics-base/epics-base/pulls)
* [EPICS PVXS Pull Requests](https://github.com/epics-base/pvxs/pulls)
* [EPICS Documentation Pull Requests](https://github.com/epics-docs/epics-docs/pulls)
* [EPICS pvData Pull Requests](https://github.com/epics-base/pvDataCPP/pulls)
* [EPICS pvAccess Pull Requests](https://github.com/epics-base/pvAccessCPP/pulls)
* [EPICS pva2pva Pull Requests](https://github.com/epics-base/pva2pva/pulls)

Check the existing discussions and when there was last any activity to judge whether a particular PR is in need of further review or adoption.
Concentrate on reviewing PRs from this Codeathon, but if you see an older PR for an area that you have experience with we'd be happy for any additional insight that you might have about it.


********

## Fix issues labelled 'Codeathon'

* [EPICS Base](https://github.com/epics-base/epics-base/labels/Codeathon)
* [EPICS Documentation](https://github.com/epics-docs/epics-docs/labels/Codeathon)
* [EPICS CI-Scripts](https://github.com/epics-base/ci-scripts/pulls)

Some issues suitable for more experienced developers might not have had the label added, so check the other issues too by clicking the "Clear Filter" `×` at the right of the search box on those pages.

********

## Work needed for the EPICS Base 7.1 branch

There is significant overlap between these links:
* Issues tagged for the [7.1 Series Milestone](https://github.com/epics-base/epics-base/milestone/2)
* The [7.1 super-issue #722](https://github.com/epics-base/epics-base/issues/722)
* Other ideas from the older [7.1 Roadmap Wiki page](https://github.com/epics-base/epics-base/wiki/Road%E2%80%90map-for-EPICS-7.1)

Some of the issues linked from there already have incomplete PRs that implemented some of the work.
Adopting and finishing off those PRs would be appropriate and helpful, e.g.:

> ### Finish Removing Cygwin
> * Added by: [Andrew Johnson](https://github.com/anjohnson)
> * Claimed by: 
> * Difficulty: low
> 
> There is no indication that Cygwin is still used at any EPICS site.
> All remnants of it (except for Release Notes entries) will be removed for the 7.1 branch of Base.
> [Pierrick Hanlet](https://github.com/hanlet) worked on this in February (see [issue #818](https://github.com/epics-base/epics-base/issues/818) and [PR #819](https://github.com/epics-base/epics-base/pull/819)) but some comments in the PR remain unresolved.
> Please review his work, pull his branch into your own fork, fix any remaining issues and add an entry to the Release Notes to document the removal.

A similar [incomplete PR](https://github.com/epics-base/epics-base/pull/802) exists for [removing Solaris](https://github.com/epics-base/epics-base/issues/705).

********

## Create tests for functionality of the Base record types and device support

* Added by: [Andrew Johnson](https://github.com/anjohnson)
* Difficulty: medium-low
* Claiming: Edit this wiki page, add your name to the record type in the lists below, and link to your PR once you have created one.

The self-tests in Base (`make runtests` or `make tapfiles test-results`) don't cover the behavior of many of the built-in record types 
and soft device support layers.
Some do have tests that might only cover more recently-added functionality.
New tests that demonstrate the documented operation of these record types would be welcome.
The descriptions in the Record's reference documentation (`…Record.dbd.pod` file) may also be out of date, so please check and update that text first and ask if you're not sure — in general the code should be definitive.
A first step would be to examine what tests would be worth adding for the record type.

The following record types have incomplete PRs from older Codeathons that added test code:
- calcout: [PR #659](https://github.com/epics-base/epics-base/pull/659) - New PR [#1021](https://github.com/epics-base/epics-base/pull/1021)
- stringout: [PR #658](https://github.com/epics-base/epics-base/pull/658)

For the above, please examine the work done so far in those PRs, add a PR comment about your intent, and either pull and continue the work in your own GitHub fork or reimplement tests from scratch.

The following record types do not currently have comprehensive tests in EPICS base, although some aspects of their behavior may be checked in tests of other functionality:
- aai
- aao
- ao
- aSub
- calc (Marnelli Martinez)
- calcout (Marnelli Martinez [#1021](https://github.com/epics-base/epics-base/pull/1021))
- event (Grass Wang [#1025](https://github.com/epics-base/epics-base/pull/1025))
- fanout (Nick Marks [#1012](https://github.com/epics-base/epics-base/pull/1012))
- histogram
- int64in
- int64out
- longin (Matthew Pearson)
- lsi
- lso
- mbbo
- permissive (deprecated)
- sel
- state
- stringin
- subArray (Nick Marks [#1012](https://github.com/epics-base/epics-base/pull/1012))
- waveform (Grass Wang [#1022](https://github.com/epics-base/epics-base/pull/1022))

********

## Language Server for DSLs

* Added by: [Michael Davidsaver](https://github.com/mdavidsaver)
* Claimed by:
* Difficulty: high

Create [Language Server](https://microsoft.github.io/language-server-protocol/)s for some of the Domain Specific Languages (DSLs) of the EPICS world.
The most useful, and most difficult, would be the DB/DBD/DBD+POD language (`.db`, `.dbd`, `.dbd.pod`).
Other possibilities include IOC shell scripts (`.cmd`, `.iocsh`) and Access Security Configurations (`.acf`)
The Language Server Protocol (LSP) is an editor agnostic means for UIs to be made aware of language specific context.
Supported by [many](https://microsoft.github.io/language-server-protocol/implementors/tools/) programming IDEs and advanced editors.
Some aspects of this were prototyped by [Alexander Wells](https://github.com/AlexanderWells-diamond) in February, but not completed.
[Rémi NICOLE](https://github.com/minijackson) and colleagues at CEA have used tree-sitter to parse some of the languages.

********

## Add/Update CI-Scripts for modules

* Added by Core Group
* Difficulty: low-medium

Check the EPICS module repositories in the [epics-modules organization](https://github.com/epics-modules) for modules with no CI script integration, or with broken or outdated configurations.
Use the instructions in the EPICS [CI-Scripts module](https://github.com/epics-base/ci-scripts) to add CI configuration files to the module.
For GitHub to run the CI you will have to work in the main branch of your fork and enable the Actions process.

How to Claim: Add the module(s) you are working on below:

- ether_ip: Latif Kabir ([PR#36](https://github.com/epics-modules/ether_ip/pull/36))
- quadEM: Nick Marks ([#43](https://github.com/epics-modules/quadEM/pull/43))

********

## Make INFO items available across the network

* Added by: [Ralph Lange](https://github.com/ralphlange)
* Claimed by: 
* Difficulty: medium

Look at and resurrect the work [started by Dirk Zimoch](/dirk-zimoch/epics-base/tree/FilterForInfoFields) to make INFO item strings readable across the network.
Explicit opt-in by only publishing items whose name matches a specific pattern is important. Discuss details with Core developers before implementing.

********

## *Add more work packages here, like this*

* Added by: …me…
* Claimed by: (filled during the event)
* Difficulty: low/medium/high

Add/expand the xyz module to allow things that have never been done before.
