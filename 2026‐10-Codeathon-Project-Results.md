Status reports about the projects worked on during the Codeathon at Brookhaven National Laboratory from 19-23 October, 2026.

## Summary and Statistics

### Attendees

<img width="867" height="569" alt="image" src="https://github.com/user-attachments/assets/350fd821-62a3-4554-aa6c-7af17106b5cb" />

37 attendees from 14 organizations across 7 countries, including one remote participant.


| Full Name | Affiliation / Institution |
| --- | --- |
| Vijay Banerjee | Argonne National Laboratory |
| Andrew Johnson | Argonne National Laboratory |
| Nick Marks | Argonne National Laboratory |
| Suyin Wang | Argonne National Laboratory |
| Lingran Xiao | Argonne National Laboratory |
| Levente Hajdu | Brookhaven National Laboratory |
| Md Latiful Kabir | Brookhaven National Laboratory |
| Weijian Lin | Brookhaven National Laboratory |
| Jennefer Maldonado | Brookhaven National Laboratory |
| Angela Marotta | Brookhaven National Laboratory |
| Seth Nemesure | Brookhaven National Laboratory |
| Alexa Rivera | Brookhaven National Laboratory |
| Kunal Shroff | Brookhaven National Laboratory |
| Jakub Wlodek | Brookhaven National Laboratory |
| Loic Caouen | CEA Paris Saclay |
| Jure Varlec | Cosylab |
| Georg Weiss | European Spallation Source |
| Bhargavi Aasam | Facility for Rare Isotope Beams (Michigan State University) |
| Sri Naga Jyothi Gudu | Facility for Rare Isotope Beams (Michigan State University) |
| Cyril Roy | Facility for Rare Isotope Beams (Michigan State University) |
| Heinz Junkes | Fritz Haber Institute |
| Mauro Giacchini | Istituto Nazionale di Fisica Nucleare |
| Ralph Lange | ITER Organization |
| Tynan Ford | Lawrence Berkeley National Laboratory |
| Gregory Guyotte | Oak Ridge National Laboratory |
| Bhargavi Krishna | Oak Ridge National Laboratory |
| Marnelli Martinez | Oak Ridge National Laboratory |
| Bayan Sobhani | Oak Ridge National Laboratory |
| Steven Webb | Oak Ridge National Laboratory |
| Leo Dalesio | Osprey DCS |
| Michael Davidsaver | Osprey DCS |
| Marcio Donadio | SLAC National Accelerator Laboratory |
| Kuktae Kim | SLAC National Accelerator Laboratory |
| Jeremy Lorelli | SLAC National Accelerator Laboratory |
| Kaushik Malapati | SLAC National Accelerator Laboratory |
| Murali Shankar | SLAC National Accelerator Laboratory |

### Remote Participants

| Full Name | Affiliation / Institution |
| --- | --- |
| Percy Baker | ISIS, United Kingdom |

***

## Specific Project Reports

### EPICS Base Developments

#### Executive Summary

Key projects during the week included extending Base runtime diagnostics, link behaviors, and security configurations; adding record-type tests (`calcout`, `fanout`, `subArray`, `waveform`, and `event` record types); enhancing the Channel Access and PVXS CLI tools; modernizing RTEMS BSP initialization and the code's C23 compliance; and extending continuous integration workflows to several external modules.

#### Core Engine & Record Features

* **Issue [#751](https://github.com/epics-base/epics-base/issues/751) - Add Periodic and Event scan statistics APIs, and Event counters**
  * Marcio Donadio - SLAC
  * Work in progress.
  * Completed so far:
    * Created two functions in addition to scanppl:
      * A function for retrieving a data struct with information from periodic scans.
      * A function to reset the overrun counters. Either one specific counter can be reset or all of them.
    * Changed the periodic scan overrun counter to be accessed with the epicsAtomic library.
    * A counter for how many times a scan event was posted.

- **Issue [#784](https://github.com/epics-base/epics-base/issues/784) - Add synchronous negative-delay link groups to the sequence record**
    - Grass Wang - Argonne National Laboratory
    - Submitted [PR #1016](https://github.com/epics-base/epics-base/pull/1016).
    - Added negative `DLYn` handling to the `seq` record so consecutive link groups retain their lockset and avoid interleaved processing. Added regression tests for zero, positive, and negative delays, and verified the issue example in a soft IOC.

- **Issue [830](https://github.com/epics-base/epics-base/issues/830) - Add and use a C/C++ macro `EPICS_FALLTHROUGH`**
    - Angela Marotta - BNL
    - Submitted PR [1015](https://github.com/epics-base/epics-base/pull/1015)

- **Issue [959](https://github.com/epics-base/epics-base/issues/959) - Make the IOC's Access Security config filename accessible**
    - Angela Marotta - BNL
    - Submitted PR [1024](https://github.com/epics-base/epics-base/pull/1024)

#### Record Testing & Verification

* **calcout Record Unit Test**
  * Marnelli Martinez - ORNL
  * [PR #1021](https://github.com/epics-base/epics-base/pull/1021)
  * Completed:
    * DOPT test
    * Test of all INP links
  * Status:  In progress... 
    * Currently have 205 tests with 7 ‘to-do’ passes
    * Need to redo OOPT tests and utilize both VAL and OVAL
    * Need to complete INP link status test

- **Add tests for fanout and subArray records**
    - Nick Marks - Argonne National Laboratory
    - [#1012](https://github.com/epics-base/epics-base/pull/1012)

- **Add waveform and event record tests to EPICS Base**
    - Grass Wang - Argonne National Laboratory
    - Submitted [PR #1022](https://github.com/epics-base/epics-base/pull/1022) and [PR #1025](https://github.com/epics-base/epics-base/pull/1025).
    - Added focused tests for waveform soft input, array length handling, monitor policies, and metadata; and for event posting, retargeting, Soft Channel input, forward links, and value monitors.

#### Channel Access & CLI Tools

* **Issue [#489](https://github.com/epics-base/epics-base/issues/489) - catools enhancements**
  * Marcio Donadio - SLAC
  * Submitted [PR 1014](https://github.com/epics-base/epics-base/pull/1014).
  * Added a `-i` argument for caget and cainfo so a user can see values from a list of PVs even when one or more PVs are disconnected.

- **Issue [#522](https://github.com/epics-base/epics-base/issues/522) - Add `casmatch` Channel Access client report command**
    - Grass Wang - Argonne National Laboratory
    - Submitted [PR #1013](https://github.com/epics-base/epics-base/pull/1013).
    - Added the `casmatch` IOC-shell command to report connected TCP Channel Access clients whose channel names match a glob pattern. The command shares TCP-client reporting with `casr`, and includes release notes and automated tests.

- **Issue [#625](https://github.com/epics-base/epics-base/issues/625) - Remove obsolete Channel Access client macros**
    - Grass Wang - Argonne National Laboratory
    - Submitted [PR #1018](https://github.com/epics-base/epics-base/pull/1018).
    - Removed six obsolete `cadef.h` macros for string and float get/put operations after verification that EPICS Base has no in-tree users. The full Base build and documentation check passed locally.

#### PVXS & PVA Support

* **Issue epics-base/pvxs#66 - More options and better output formatting for pvxget and pvxmonitor.**
  * Jeremy Lorelli - SLAC 
  * Work in progress (No PR yet).
  * Completed:
    * Improved pvxget and pvxput output for NTScalar, NTScalarArray, NTTable and NTEnum.
    * Added -F <value> option to pvxget and pvxmonitor
  * ToDo:
    * Find and test edge cases with unit tests.
    * Update the spec on the PVXS wiki with further implementation details.

#### RTEMS, BSP & Architecture Support

* **Issue N/A - Support for RTEMS-uC5282 in new RTEMS init system**
  * Jeremy Lorelli - SLAC
  * Work in progress (No PR yet, depends on another PR).
  * Completed:
    * Added support for the RTEMS legacy networking stack in the new RTEMS init system
    * Added support for Till Straumann's "netboot" RTEMS chain loader to configure EPICS base via its provided environment (BP_FILE, BP_PARM, etc.)
  * ToDo:
    * Cleanup and further testing on uC5282, mvme3100 and mvme6100.

* **Issue N/A - C23 compliance and RTEMS 7 fixes on a couple of modules**
  * Jeremy Lorelli - SLAC
  * PRs: [ipac#11](https://github.com/epics-modules/ipac/pull/11) [devBusMapped#1](https://github.com/slac-epics/devBusMapped/pull/1) 
  * Completed:
    * Converted devBusMapped, a16vme to use typed dsets, support C23, and RTEMS 7
    * RTEMS 7 build fix for IPAC driver

- **Issue N/A - Improving RTEMS build support on EPICS base**
   * Vijay Banerjee - Argonne National Laboratory
   * Merged [PR #971](https://github.com/epics-base/epics-base/pull/971) [PR #972](https://github.com/epics-base/epics-base/pull/971).
   * Added dependency tracking for RTEMS and support for setting Clock tick frequency**

- ** Issue N/A - Improving BSP support for RTEMS targets**
   * Vijay Banerjee - Argonne National Laboratory
   * WIP - No PRs yet
   * Added EPICS base support for using VxWorks Boot ROM with a custom parser

- **Issue N/A - Improving BSP support for mvme 5100**
   * Vijay Banerjee - Argonne National Laboratory
   * WIP - No PRs yet
   * Added support for extending usable memory region for high-memory-linked EPICS apps on 5100

- **Issue N/A - Improving RTEMS PowerPC codebase**
   * Vijay Banerjee - Argonne National Laboratory
   * RTEMS MR [MR #1543](https://gitlab.rtems.org/rtems/rtos/rtems/-/merge_requests/1543)
   * Format and modernize shared PowerPC codebase

#### CI & Build Infrastructure

* **Add CI-Scripts for module `ether_ip`**
    * Latif Kabir - BNL
    * Submitted PR:[#36](https://github.com/epics-modules/ether_ip/pull/36)

- **Add CI-scripts for module `quadEM`**
    - Nick Marks - Argonne National Laboratory
    - [#43](https://github.com/epics-modules/quadEM/pull/43)

* **ci-scripts: fix failing Windows-22 MinGW builds**
  * Ralph Lange - ITER
    Sang-Woo Kim - PLS 
  * Issue found, fixed and released as v3.4.4

### CSS/Phoebus Developments

* Next steps towards alignment on handling colors. [Wiki entry](https://github.com/ControlSystemStudio/phoebus/wiki/Defining-colors)

EPICS Archiver Appliance

- **Issue [#428](https://github.com/archiver-appliance/epicsarchiverap/issues/428) - Add the user tag to other data types other than V4GenericBytes**

    - Murali Shankar - SLAC

    - Submitted [PR #559](https://github.com/archiver-appliance/epicsarchiverap/pull/559).

    - Support for PVAccess user tag across all DBR types supported by EAA. The userTag is now returned as part of the RAW/JSON/Matlab/txt response.

- **Issue [#560](https://github.com/archiver-appliance/epicsarchiverap/issues/560) - Improve performance of getCurrentlyDisconnectedPVsForThisAppliance**

    - Murali Shankar - SLAC

    - Submitted [PR #561](https://github.com/archiver-appliance/epicsarchiverap/pull/561).

- **[PR #562](https://github.com/archiver-appliance/epicsarchiverap/pull/562) - Improve cluster startup/split brain handling**

    - Murali Shankar - SLAC

    - Add a cluster-wide database check for the existence of a PVTypeInfo in the archive PV workflow.
- **Issue [#432](https://github.com/archiver-appliance/epicsarchiverap/issues/432) - Add LTTB postprocessor for data downsampling**

    - Lingran Xiao - Argonne National Laboratory

    - Submitted [PR #563](https://github.com/archiver-appliance/epicsarchiverap/pull/563).

    - Add LTTB post processor for data downsampling, which complements the existing algorithms (optimized, mean) by returning real archived samples instead of synthesized ones, while preserving the visual shape of the trace.

- Alarm configuration management

- PVWS project
  - [Spring Boot pvws](https://github.com/ControlSystemStudio/pvws) selected for long term support. At Java25 and Spring Boot 4. Tested by Berkeley during Codathon.

- ChannelFinder ecosystem
  - New REST end points designing for 
     - Batch operations
     - Property/Tag metadata management

  - **Recceiver**
    - Cyril Roy - FRIB
    - [Issue #1](https://github.com/ChannelFinder/recceiver/issues/1) and [Issue #5](https://github.com/ChannelFinder/recceiver/issues/5) - Rework how RecCeiver cleans up its channels in ChannelFinder: [PR #7](https://github.com/ChannelFinder/recceiver/pull/7)


- **Correct Phoebus transalations (only menus at the moment) : https://github.com/ControlSystemStudio/phoebus/pull/3982

    - Loic Caouen - CEA

- **Test removing alarm topics (Ghost alarms) : https://github.com/ControlSystemStudio/phoebus/issues/3978

    - Loic Caouen - CEA


- **PVInfo**
    - [pvinfo](https://github.com/ChannelFinder/pvinfo) - Version 3.0.0 release. Updates to many dependencies (React 19, MUI v5->v7, DataGrid v5->9, Vite v7->v8, …) . Some quality of life improvements (IOC page customization, AND/OR searches, CSV exports, lazy load non-root components, resizable columns)
    - Tynan Ford - LBNL

- **phoebusgen and phoebuslint**
    - [phoebusgen](https://github.com/als-epics/phoebusgen) Preparing v4 to become the new default. Major rewrite by Jakub, also includes reading XML into python objects. Almost all functionality is complete
    - [phoebuslint](https://github.com/NSLS2/phoebuslint) Testing linter on Berkeley phoebus repositories. Many (1000s) of issues found :) 
    - Jakub Wlodek (BNL) & Tynan Ford (LBNL)

- **pyDevSup**
    - [pyDevSup](https://github.com/epics-modules/pyDevSup) Alarm msg handling (Peter Heesterman), 2.2.0 release soon
    - Tynan Ford (LBNL) & Peter Heesterman

- **Alarm**
    - Cyril Roy - FRIB
    - [PR #3977](https://github.com/ControlSystemStudio/phoebus/pull/3977) docker: update Kafka and remove Zookeeper

- **Phoebus**
    - Cyril Roy - FRIB
    - [PR #3971](https://github.com/ControlSystemStudio/phoebus/pull/3971) add pre-commit documentation

### Deployment and Integration Tooling

* **RAPIDS - One-command deployment of a complete EPICS stack, built on the EPICS Training VM**
  * Mauro Giacchini - INFN-LNL
  * Repository: [Jack-at-LNL/rapids](https://github.com/Jack-at-LNL/rapids) (branch `rapids`), a fork of [epics-training/training-vm](https://github.com/epics-training/training-vm) extended for production use.
  * Completed:
    * In preparation for the Codeathon, reorganised RAPIDS from a standalone repository into a public fork of the Training VM, so that it follows upstream development and can contribute back to it more easily.
    * Discussed with Ralph Lange possible improvements to RAPIDS, for example deploying ChannelFinder alongside the latest stable Archiver Appliance release.
    * Discussed with Kunal Shroff the shared Ansible roles he is preparing for the community; offered to contribute to them and to build RAPIDS on top of them, so that the work benefits everyone.
  * ToDo:
    * Upgrade the Archiver Appliance role to the latest upstream release (2.5.0).
    * Help test the shared Ansible roles when they become available.
    * Later: add a ChannelFinder role.
  * Status: in use at INFN-LNL (ANTHEM collaboration with the University of Campania "Luigi Vanvitelli", Nuclei beamline); under validation at SPES.
  * Looking for testers: if your lab, beamline or experiment would like to try RAPIDS on an AlmaLinux machine, feedback of any kind is very welcome. Contact: [mauro.giacchini@lnl.infn.it](mailto:mauro.giacchini@lnl.infn.it)

