This page contains status reports about the projects worked on during the Codeathon at Diamond from February 24-27, 2026.

# Summary & Statistics

## Attendees

<img width="814" height="937" alt="image" src="https://github.com/user-attachments/assets/e2152df1-d08d-4fad-9ad8-dbbfb51fd8b2" />

35 people from 18 different organizations and 9 countries registered for the Codeathon.

Many Pull Requests were filed against these GitHub projects during the event, this is a rough count that is probably inaccurate:

* epics-base - 20
* epics-docs - 4
* pvxs - 1
* asyn - 1
* areaDetector - 3
* caPutLog - 1
* CSS Phoebus - 10


***

# Specific Project Reports

## 1. EPICS Core Bugs and Development

### Project: Add AFTC to bi record

Name, Lab: Edmund Blomley, KIT

Status:
- Issue: https://github.com/epics-base/epics-base/issues/573
- PR: https://github.com/epics-base/epics-base/pull/817


### Issue #489, caget quits without results if one or more PVs don't exist

Marcio Donadio, SLAC

Status: this is a continuation of the work started in Codeathon 2024. My approach was to have multiple threads reading PVs and printing the results (disconnected or returned value from IOC) to accelerate the run time of caget, instead of waiting `timeout * numbers of disconnected PVs`. After two days of development and discussions with experts, we decided that the best approach would be to use ca callbacks instead of multiple threads with an epicsQueueMessage.

I restarted the development from scratch, and couldn't finish it during Codeathon 2026. 

### Project: EPICS Language Server

Name, Lab: Alex Wells, Diamond Light Source

Status: A language server for the EPICS .cmd file has been created, which can offer syntax highlighting and some Warnings of common issues for this filetype. The language server is IDE-agnostic - it can run with any editor that support the Language Server Protocol. I have demonstrated it working using VSCode.

This project is based on the Tree Sitter written by Remi Nicole, found here: https://github.com/epics-extensions/tree-sitter-epics  , https://github.com/minijackson/tree-sitter-epics-cmd

The Language Server can be found here: https://github.com/AlexanderWells-diamond/epics_language_server_cmd/

### Project: Add support for destructible drivers to Area Detector

Name, Lab: Jure Varlec, Cosylab

Status: Support was added to the `asynNDArrayDriver`, `NDPluginDriver`, and `ADGenICam` base classes. The functionality is opt-in, so that drivers can be upgraded gradually. This was done for `NDPluginROI` and `ADAravis`. Instructions on how to write a destructible driver were added to the documentation.

Pull requests:
  - https://github.com/areaDetector/ADCore/pull/572
  - https://github.com/areaDetector/ADGenICam/pull/49
  - https://github.com/areaDetector/ADAravis/pull/39

### Project: Add Configurable Alarm Messages

Name, Lab: Ivan Finch, ISIS / STFC

Status: Experimental code that allow INFO fields to be added to a record which then controls the pvAccess alarm message that appear. Currently works with alarm messages for HIHI, HIGH, LOW, LOLO on an `ai` record.

EPICS Base PR in preparation.

Related to pvxs PR: https://github.com/epics-base/pvxs/pull/153

### Project: Clean up compiler warnings reported during windows builds

Status: number of warnings reduced, but many still present

Freddie Akeroyd, STFC ISIS

https://github.com/epics-base/epics-base/pull/805

### Project: Add TOUT (timeout) field to dbCommon

Name, Lab: Dirk Zimoch, PSI

Status: Under development, still potential deadlock.

https://github.com/epics-base/epics-base/pull/803

### Project: PVXS Driver for Area Detector, on EPICS7.0v

Name, Lab: Famous Alele, Diamond Light Source

Status: In progress

### Project: Delete Solaris target config files, code, docs and comments

Name, Lab: Irie Railton, CLF \
Status: Making changes after reviews \
PR: [#802](https://github.com/epics-base/epics-base/pull/802)

### Project: Expose dbCreateRecord as an ioc shell command

Name, Lab: Irie Railton, CLF \
Status: Ready for re-review \
PR: [#812](https://github.com/epics-base/epics-base/pull/812)

***

## 2. EPICS Core Documentation

### Project: Prepare to Release the caPutLog module

Name, Lab: Latif Kabir, Brookhaven National Lab (EIC) and P. Hanlet, Fermilab 

Status: Performed self-tests and ensured it passed. Verified that the current version works for PV Access put operations for IOCs using both QSRV and QSRV2 (PVXS ) staring from EPICS 7.0.7. Updated documentation and release notes to prepare for a new release R4-2 after following the instructions [here](https://github.com/epics-base/epics-base/wiki/2026-Codeathon-project-ideas#prepare-to-release-the-caputlog-module).

Open PR: https://github.com/epics-modules/caPutLog/pull/52

### Project: [Add Doxygen annotations to C/C++ header files](https://github.com/epics-base/epics-base/wiki/Header-annotations-project)

Name, Lab: Ronaldo Mercado (Diamond) , Rebecca Barsotti (HZB), Irie Rialton (STFC)

Open pull requests:

* [797](https://github.com/epics-base/epics-base/pull/797)

* [811](https://github.com/epics-base/epics-base/pull/811)

* [800](https://github.com/epics-base/epics-base/pull/800)

* [815](https://github.com/epics-base/epics-base/pull/815)

* [809](https://github.com/epics-base/epics-base/pull/809)

* [804](https://github.com/epics-base/epics-base/pull/804)

* [821](https://github.com/epics-base/epics-base/pull/821)

* [822](https://github.com/epics-base/epics-base/pull/822)
 
### Project: establish a consensus for migrating EPICS core's documentation into the `epics-base` repository

- Create a new documentation team in the `epics-base` GitHub organization
- Create a [`CODEOWNERS` file](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) so that the documentation is automatically notified on documentation-related pull requests
- Make it so that pull requests that are only documentation-related have a shorter review process

Name, Lab: Rémi NICOLE (CEA)

Status: Verbal consensus with the core team on how to proceed, and an open pull request for the `CODEOWNERS` file here: https://github.com/epics-base/epics-base/pull/810

### Project: fix building the epics-base documentation with a recent version of Doxygen

Name, Lab: Edmund Blomley (KIT), Rémi NICOLE (CEA)

Status: Open PRs:
- https://github.com/epics-base/epics-base/pull/808
- https://github.com/epics-base/epics-base/pull/814

Closed PRs:
- https://github.com/epics-base/epics-base/pull/798

### Project: Improve database records documentation

Name, Lab: Edmund Blomley, KIT

Status:
- Issue: https://github.com/epics-docs/epics-docs/issues/142
- PR: https://github.com/epics-docs/epics-docs/pull/171

### Project: Bugs labelled 'Codeathon'

Name, Lab: Ronaldo Mercado, Diamond

Status: Open PRs:
- https://github.com/epics-base/epics-base/pull/806 to address bug #791 https://github.com/epics-base/epics-base/issues/791

## 3. Improving the Training-VM Setup

### Finish the work of splitting the CI setup (minimize GHA job time)

Name, Lab: Ralph Lange (ITER), Simon Rose (ESS)

Status: CI is split into two stages of workflows. Stage 1 builds container images for the four Linux flavors, with EPICS Base installed. Stage 2 installs Training-VM roles into these containers, currently 3 parallel jobs: EPICS Modules, oac-tree, Phoebus & Archiver Appliance.
Branch works, needs to be cleaned up for a proper PR.

### Update oac-tree in preparation for the next Training (April, Saclay)

Name, Lab: Ralph Lange (ITER)

Status: PR reviewed by Walter VanHerck, next iteration pending.

### Start using Molecule tests for the Ansible roles

Name, Lab: Simon Rose (ESS)

Status: A first PR shows how to do that.

***

## 4. CSS/Phoebus Bugs and Development

### Project: core-pva add support for DBE_MASK

Should mean that the Archiver Appliance will then support the ADEL field when using pvAccess. As well as the Alarm server can support only receiving alarm updates, rather than every event when using pvAccess.

https://github.com/ControlSystemStudio/phoebus/pull/3710 

Name, Lab: Sky Brewer, ESS

Status: Submitted PR

### Project: Add formatting and linting to recsync-rs

Follows standard linting and formatting for rust/python projects.

https://github.com/ChannelFinder/recsync-rs/pull/7 

Name, Lab: Sky Brewer

Status: Merged

### Project: Turn on sonarcloud for all projects

Added to phoebus 
https://sonarcloud.io/project/overview?id=ControlSystemStudio_phoebus 

Added to olog
https://sonarcloud.io/project/overview?id=Olog_phoebus-olog

Name, Lab: Sky Brewer

Status: Merged


### Project: Fix swagger ui for ChannelFinderService

https://github.com/ChannelFinder/ChannelFinderService/pull/203

Name, Lab: Sky Brewer

Status: Merged

### Project: Analytics Graphing and Heatmapping

Name, Lab: Evan Daykin, FRIB

Status: 
  - Rebased on 5.0.3 
  - fixed deadlocking
  - created docker environment for backend
  - deferred network IO on application thread
  - deferral broke test assumptions, need to fix them 

### Project: Merge contribution from CSNS (Data Browser enhancements)

Pull request https://github.com/ControlSystemStudio/phoebus/pull/3462 has been tested. A few quirks need attention, but works as described.

Name, Lab: Georg Weiss (ESS)

***

### Project: Refactor how colors are used in Phoebus codebase

Name, Lab: Urban Bobek, Cosylab

Status: Started migrating the widget color service to `core/ui` and started compiling a list of all places where colors are either hard-coded or implemented in a non-standard way. This project is meant to lay the groundwork for the possibility of having the option to theme Phoebus. 

Pull requests: https://github.com/ControlSystemStudio/phoebus/pull/3716
***

### Project: Migrate Olog's documentation to the new structure

Name, Lab: Rémi NICOLE (CEA), Georg Weiss (ESS)

Status: the new documentation structure has been merged, and the results can be seen here: https://olog.readthedocs.io/en/latest/
***

### Project: Default Email Address Preferences

Name, Lab: Martin Gaughran (DLS)

Status: PR has been opened: https://github.com/ControlSystemStudio/phoebus/pull/3717


## 5. Phoebus Middle Layer Services

### Project: Add health endpoints to Phoebus Services

Implemented health check endpoints for Phoebus services to improve service observability and operational monitoring. These endpoints provide standardized health status reporting to support deployment environments, container orchestration systems, and automated monitoring tools.

The work ensures services can expose readiness and liveness information, improving reliability and maintainability of the Phoebus ecosystem.

https://github.com/ControlSystemStudio/phoebus/pull/3714  
https://github.com/Olog/phoebus-olog/pull/256  

Name, Lab: Kunal Shroff

### Project: Test the PR "Make the alarm logging and the alarm config logging services more resilient"

Name, Lab: Loic Caouen (CEA)

Status: Tested / Merged

### Project: Remove State topic from the delete_alarm_topics.sh script

Name, Lab: Loic Caouen (CEA)

Status: Merged

### Project: Allow customization of Kafka topics partition count and replication factor

https://github.com/ControlSystemStudio/phoebus/pull/3715

Name, Lab: Georg Weiss (ESS)

***

## 6. CSS/Phoebus Documentation

### Project: Establish common user roles and articles for ChannelFinder, Olog, Alarm services, and Archiver Appliance

Name, Lab: Everyone on the Phoebus table!

Status: A list of common roles, and a list of wanted documentation articles for them can be found here: 
https://docs.google.com/document/d/10oipk7mUnPIMryraRGQpPgFCsdGvfIuPCNlf4ueU-sc/edit?usp=sharing

### Project: Creating a Sphinx template for Phoebus projects

The goal was to create a Sphinx documentation project that Phoebus developers can integrate into their own project, with an already existing architecture with roles, and article types, common Sphinx configurations and extensions, etc.

Name, Lab: Rémi NICOLE (CEA)

Status: the template and its instructions can be found here: https://github.com/ControlSystemStudio/phoebus-codeathon/tree/master/documentation-tasks/template

### Project: Migrate Olog's documentation to the new structure

Name, Lab: Rémi NICOLE (CEA), Georg Weiss (ESS)

Status: the new documentation structure has been merged, and the results can be seen here: https://olog.readthedocs.io/en/latest/

### Project: Improve Olog User/operator documentation

Following the new Olog structure, rework the user-level information.

Status: PR: https://github.com/Olog/phoebus-olog/pull/257


### Project: add swagger documentation

Add Swagger documentation to read_the_docs and off line documentation

Olog : in progress

Channel Finder : in progress

Name, Lab: Loic Caouen (CEA)

Status: In progress


### Project DOC-STRUCT-004: Improve Phoebus.org Website

Name, Lab: Anna Ziegler (HZB)

Status: 70% https://github.com/ControlSystemStudio/phoebus-codeathon/tree/master/documentation-tasks

Updated all Links and References, Added Missing Information, Proofread and improved all Texts, Added "Quickstart Guide" in Download section, Added upcoming Events section, Contribute overhaul

### Project: Migrate ChannelFinder documentation to new structure

Name, Lab: Kacper Potoczny, ELI Beamlines

Status: 30%, merged old documents into new structure, and working on completing missing information.


### Project: PVXS Driver for EPICS4.0v

Name, Lab: Famous Alele, Diamond Light Source

Status: In progress


***

## 7. Codeathon Administration

### Codeathon Master of Ceremonies, Technical Advisor & Mentor

Name, Lab: Andrew Johnson @anjohnson, Argonne

Status: Presented how to pick and work on projects, technical advice etc.
