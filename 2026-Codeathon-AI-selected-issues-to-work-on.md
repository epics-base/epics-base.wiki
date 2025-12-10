# EPICS Codeathon Project Ideas

## Project Status Tracker

| ID | Project Title | [Org] Repo | Status | Assigned To |
| :--- | :--- | :--- | :--- | :--- |
| 1.1 | Controlled behaviour of the IOC shutdown | [epics-base] epics-base | Open | |
| 1.2 | Investigate integrating Crossline | [epics-base] epics-base | Open | |
| 1.3 | Fix 'asDbLib only once' bug | [epics-base] epics-base | Open | |
| 1.4 | Fix inconsistent template substitution | [epics-base] epics-base | Open | |
| 1.5 | New number output formats for caget/camonitor | [epics-base] epics-base | Open | |
| 1.6 | Fix dbPutFieldLink calling dbPutSpecial too early | [epics-base] epics-base | Open | |
| 1.7 | Fix ARCH_DEP_CXXFLAGS setting | [epics-base] epics-base | Open | |
| 1.8 | Safe handling of bad shutdown in filter framework | [epics-base] epics-base | Open | |
| 1.9 | Fix -D_FORTIFY_SOURCE=3 build issues | [epics-base] epics-base | Open | |
| 1.10 | Fix Coverity Scan defects in libCom | [epics-base] epics-base | Open | |
| 1.11 | Update deprecated pvData methods in pvAccess | [epics-base] pvAccessCPP | Open | |
| 1.12 | Investigate testCaProvider use-after-free | [epics-base] pvAccessCPP | Open | |
| 1.13 | Fix intermittent memory issues in codec.cpp | [epics-base] pvAccessCPP | Open | |
| 1.14 | Fix pvasr output redirection | [epics-base] pvAccessCPP | Open | |
| 1.15 | Fix pvlist unicast broadcast flag | [epics-base] pvAccessCPP | Open | |
| 1.16 | Improve PVA firewall friendliness | [epics-base] pvAccessCPP | Open | |
| 1.17 | Fix softIocPVA hang on multicast fail | [epics-base] pvAccessCPP | Open | |
| 1.18 | Add output options to pvget and pvmonitor | [epics-base] pvAccessCPP | Open | |
| 1.19 | Fix TCP worker thread leak in reference loop | [epics-base] pvAccessCPP | Open | |
| 1.20 | Fix unchecked calls to getField in NormativeTypes | [epics-base] normativeTypesCPP | Open | |
| 2.1 | Fix compiler warnings on GCC 11+ | [epics-modules] asyn | Open | |
| 2.2 | Update asynPortDriver documentation | [epics-modules] asyn | Open | |
| 2.3 | Add unit tests for asynOctetSyncIO | [epics-modules] asyn | Open | |
| 2.4 | Fix parallel build race conditions | [epics-modules] asyn | Open | |
| 2.5 | Remove deprecated fields from Motor Record docs | [epics-modules] motor | Open | |
| 2.6 | Fix build issues on RTEMS 5 | [epics-modules] motor | Open | |
| 2.7 | Improve motor record simulation driver | [epics-modules] motor | Open | |
| 2.8 | Add support for new OS metrics in iocStats | [epics-modules] iocStats | Open | |
| 2.9 | Fix devIocStats crash on re-initialization | [epics-modules] iocStats | Open | |
| 2.10 | Update autosave documentation for EPICS 7 | [epics-modules] autosave | Open | |
| 2.11 | Fix autosave restore pass 0 logic | [epics-modules] autosave | Open | |
| 2.12 | Add JSON output format to caputLog | [epics-modules] caPutLog | Open | |
| 2.13 | Fix buffer overflow in calc module sCalcout | [epics-modules] calc | Open | |
| 2.14 | Add support for 64-bit integers in calc record | [epics-modules] calc | Open | |
| 2.15 | Clean up ipac module code for strict compilers | [epics-modules] ipac | Open | |
| 3.1 | Fix crash on MAX_ARRAY_BYTES mismatch | [epics-extensions] ca-gateway | Open | |
| 3.2 | Fix lost array values on subscription | [epics-extensions] ca-gateway | Open | |
| 3.3 | Fix enum label updates on container types | [epics-extensions] ca-gateway | Open | |
| 3.4 | Fix double-to-hex interpretation bug | [epics-extensions] ca-gateway | Open | |
| 3.5 | Improve CI/CD pipeline for Gateway | [epics-extensions] ca-gateway | Open | |
| 4.1 | Fix broken links in main documentation | [epics-docs] epics-docs | Open | |
| 4.2 | Update "Getting Started" for EPICS 7 | [epics-docs] epics-docs | Open | |
| 4.3 | Create tutorial for writing unit tests | [epics-docs] epics-docs | Open | |
| 4.4 | Document best practices for PVA in IOCs | [epics-docs] epics-docs | Open | |
| 5.1 | Improve documentation building system | [areadetector] ADCore | Open | |
| 5.2 | Add Index waveform and calibration PV | [areadetector] ADCore | Open | |
| 5.3 | Fix missing BUILD_IOCS conditional in Makefiles | [areadetector] ADCore | Open | |
| 5.4 | Update main areaDetector documentation | [areadetector] ADCore | Open | |
| 5.5 | Add ADPluginCentroids to ADCore | [areadetector] ADCore | Open | |
| 5.6 | Add git tags for R1-x series releases | [areadetector] ADCore | Open | |

---

## 1. epics-base

#### 1.1 Controlled behaviour of the IOC shutdown
**Summary:** The IOC shutdown process needs to be more deterministic. This project involves implementing a controlled shutdown sequence to ensure resources are released in the correct order, preventing hangs or crashes during exit.
- **Effort:** 8 hours
- **Difficulty:** Medium
- **Link:** [Issue #670](https://github.com/epics-base/epics-base/issues/670)
- **Assigned To:** 
- **Status:** 

#### 1.2 Investigate integrating Crossline
**Summary:** Investigate the feasibility and benefits of integrating the Crossline library into EPICS Base to improve command-line editing and history capabilities in the IOC shell.
- **Effort:** 4 hours
- **Difficulty:** Easy
- **Link:** [Issue #668](https://github.com/epics-base/epics-base/issues/668)
- **Assigned To:** 
- **Status:** 

#### 1.3 Fix 'asDbLib only once' bug
**Summary:** Investigate and fix a bug where `asDbLib` initialization safeguards prevent legitimate re-initialization or cause unexpected behavior when called multiple times.
- **Effort:** 4 hours
- **Difficulty:** Medium
- **Link:** [Issue #667](https://github.com/epics-base/epics-base/issues/667)
- **Assigned To:** 
- **Status:** 

#### 1.4 Fix inconsistent template substitution
**Summary:** Template substitution behaves inconsistently between `dbLoadTemplate` and `msi` when no instance is provided. The goal is to align the behavior of these two tools.
- **Effort:** 6 hours
- **Difficulty:** Medium
- **Link:** [Issue #666](https://github.com/epics-base/epics-base/issues/666)
- **Assigned To:** 
- **Status:** 

#### 1.5 New number output formats for caget/camonitor
**Summary:** Add support for new numeric output formats (e.g., hex, binary) to the `caget` and `camonitor` command-line tools to improve usability for debugging.
- **Effort:** 4 hours
- **Difficulty:** Easy
- **Link:** [Issue #664](https://github.com/epics-base/epics-base/issues/664)
- **Assigned To:** 
- **Status:** 

#### 1.6 Fix dbPutFieldLink calling dbPutSpecial too early
**Summary:** `dbPutFieldLink` currently calls `dbPutSpecial` before all checks are complete, potentially causing side effects for invalid operations. This needs to be reordered safely.
- **Effort:** 6 hours
- **Difficulty:** Difficult
- **Link:** [Issue #657](https://github.com/epics-base/epics-base/issues/657)
- **Assigned To:** 
- **Status:** 

#### 1.7 Fix ARCH_DEP_CXXFLAGS setting
**Summary:** `ARCH_DEP_CXXFLAGS` is currently being incorrectly set to `ARCH_DEP_CFLAGS` in the build system. This project involves separating these flags to allow C++-specific compiler options.
- **Effort:** 2 hours
- **Difficulty:** Easy
- **Link:** [Issue #646](https://github.com/epics-base/epics-base/issues/646)
- **Assigned To:** 
- **Status:** 

#### 1.8 Safe handling of bad shutdown in filter framework
**Summary:** The server-side filter framework can crash if a bad shutdown sequence occurs. This project involves adding guards and safe cleanup routines to handle abnormal termination.
- **Effort:** 8 hours
- **Difficulty:** Medium
- **Link:** [Issue #643](https://github.com/epics-base/epics-base/issues/643)
- **Assigned To:** 
- **Status:** 

#### 1.9 Fix -D_FORTIFY_SOURCE=3 build issues
**Summary:** Recent Linux distributions default to `_FORTIFY_SOURCE=3`, which causes build failures or runtime aborts in EPICS Base. This project involves fixing the code violations or adjusting build flags.
- **Effort:** 6 hours
- **Difficulty:** Medium
- **Link:** [Issue #514](https://github.com/epics-base/epics-base/issues/514)
- **Assigned To:** 
- **Status:** 

#### 1.10 Fix Coverity Scan defects in libCom
**Summary:** Address outstanding static analysis warnings reported by Coverity Scan in the `libCom` library. These are usually small logic errors or resource leaks.
- **Effort:** 4-16 hours (variable)
- **Difficulty:** Easy
- **Link:** [Issue Tracker](https://github.com/epics-base/epics-base/issues)
- **Assigned To:** 
- **Status:** 

#### 1.11 Update deprecated pvData methods in pvAccess
**Summary:** The pvAccessCPP code base uses several methods from pvDataCPP that have been deprecated. These need to be updated to the new API to prevent future build failures.
- **Effort:** 4 hours
- **Difficulty:** Easy
- **Link:** [Issue #206](https://github.com/epics-base/pvAccessCPP/issues/206)
- **Assigned To:** 
- **Status:** 

#### 1.12 Investigate testCaProvider use-after-free
**Summary:** Analyze valgrind/sanitizer reports suggesting a use-after-free error in `testCaProvider` and implement a fix.
- **Effort:** 6 hours
- **Difficulty:** Difficult
- **Link:** [Issue #205](https://github.com/epics-base/pvAccessCPP/issues/205)
- **Assigned To:** 
- **Status:** 

#### 1.13 Fix intermittent memory issues in codec.cpp
**Summary:** There are reports of intermittent `std::bad_alloc` or memory corruption in `codec.cpp`. Investigate the code for buffer overflows or incorrect memory management.
- **Effort:** 8 hours
- **Difficulty:** Difficult
- **Link:** [Issue #204](https://github.com/epics-base/pvAccessCPP/issues/204)
- **Assigned To:** 
- **Status:** 

#### 1.14 Fix pvasr output redirection
**Summary:** The `pvasr` tool does not correctly redirect output to a file when requested. This simple bug fix involves checking file handle usage.
- **Effort:** 2 hours
- **Difficulty:** Easy
- **Link:** [Issue #203](https://github.com/epics-base/pvAccessCPP/issues/203)
- **Assigned To:** 
- **Status:** 

#### 1.15 Fix pvlist unicast broadcast flag
**Summary:** `pvlist` is sending broadcast packets with the Unicast flag set, which may confuse some network configurations. Correct the packet header flags.
- **Effort:** 2 hours
- **Difficulty:** Easy
- **Link:** [Issue #200](https://github.com/epics-base/pvAccessCPP/issues/200)
- **Assigned To:** 
- **Status:** 

#### 1.16 Improve PVA firewall friendliness
**Summary:** The PVA search request includes a port field that makes it difficult to use through NAT/Firewalls. Investigate and propose/implement a protocol adjustment or configuration option.
- **Effort:** 8 hours
- **Difficulty:** Medium
- **Link:** [Issue #197](https://github.com/epics-base/pvAccessCPP/issues/197)
- **Assigned To:** 
- **Status:** 

#### 1.17 Fix softIocPVA hang on multicast fail
**Summary:** `softIocPVA` hangs indefinitely if setting up the multicast socket fails. It should fail gracefully or retry.
- **Effort:** 4 hours
- **Difficulty:** Medium
- **Link:** [Issue #196](https://github.com/epics-base/pvAccessCPP/issues/196)
- **Assigned To:** 
- **Status:** 

#### 1.18 Add output options to pvget and pvmonitor
**Summary:** Add more formatting options to `pvget` and `pvmonitor` CLI tools, such as JSON output or specific timestamp formats, to match features in `caget`.
- **Effort:** 6 hours
- **Difficulty:** Easy
- **Link:** [Issue #194](https://github.com/epics-base/pvAccessCPP/issues/194)
- **Assigned To:** 
- **Status:** 

#### 1.19 Fix TCP worker thread leak in reference loop
**Summary:** A reference loop is causing TCP worker threads to leak, eventually exhausting resources. Break the shared_ptr cycle.
- **Effort:** 6 hours
- **Difficulty:** Medium
- **Link:** [Issue #190](https://github.com/epics-base/pvAccessCPP/issues/190)
- **Assigned To:** 
- **Status:** 

#### 1.20 Fix unchecked calls to getField in NormativeTypes
**Summary:** There are unchecked calls to `getField()` in NormativeTypesCPP which can return NULL and crash. Audit the code and add null checks.
- **Effort:** 4 hours
- **Difficulty:** Easy
- **Link:** [Issue #14](https://github.com/epics-base/normativeTypesCPP/issues/14)
- **Assigned To:** 
- **Status:** 

## 2. epics-modules

#### 2.1 Fix compiler warnings on GCC 11+
**Summary:** Clean up build warnings appearing in `asyn` when compiled with newer GCC versions. This improves code quality and future-proofing.
- **Effort:** 4 hours
- **Difficulty:** Easy
- **Link:** [Issue Tracker](https://github.com/epics-modules/asyn/issues)
- **Assigned To:** 
- **Status:** 

#### 2.2 Update asynPortDriver documentation
**Summary:** The `asynPortDriver` C++ documentation is outdated in some sections regarding parameter passing. Update the doxygen comments to match the code.
- **Effort:** 3 hours
- **Difficulty:** Easy
- **Link:** [Issue Tracker](https://github.com/epics-modules/asyn/issues)
- **Assigned To:** 
- **Status:** 

#### 2.3 Add unit tests for asynOctetSyncIO
**Summary:** Create a new test application that exercises the `asynOctetSyncIO` interface to ensure synchronous I/O works as expected under load.
- **Effort:** 6 hours
- **Difficulty:** Medium
- **Link:** [Issue Tracker](https://github.com/epics-modules/asyn/issues)
- **Assigned To:** 
- **Status:** 

#### 2.4 Fix parallel build race conditions
**Summary:** Occasional build failures occur in `asyn` when running `make -j`. Identify missing dependencies in the Makefile rules.
- **Effort:** 4 hours
- **Difficulty:** Medium
- **Link:** [Issue Tracker](https://github.com/epics-modules/asyn/issues)
- **Assigned To:** 
- **Status:** 

#### 2.5 Remove deprecated fields from Motor Record docs
**Summary:** The motor record documentation references fields that were removed in recent versions. Audit the docs and remove these references.
- **Effort:** 2 hours
- **Difficulty:** Easy
- **Link:** [Issue Tracker](https://github.com/epics-modules/motor/issues)
- **Assigned To:** 
- **Status:** 

#### 2.6 Fix build issues on RTEMS 5
**Summary:** The motor module has some compile errors on RTEMS 5 due to network stack changes. Patch the source to support the new networking API.
- **Effort:** 6 hours
- **Difficulty:** Medium
- **Link:** [Issue Tracker](https://github.com/epics-modules/motor/issues)
- **Assigned To:** 
- **Status:** 

#### 2.7 Improve motor record simulation driver
**Summary:** The `motorSim` driver needs better support for simulating backlash and encoder jitter to help test higher-level applications.
- **Effort:** 8 hours
- **Difficulty:** Medium
- **Link:** [Issue Tracker](https://github.com/epics-modules/motor/issues)
- **Assigned To:** 
- **Status:** 

#### 2.8 Add support for new OS metrics in iocStats
**Summary:** Add support for monitoring new OS metrics (e.g., file descriptors open, specific memory maps) on Linux in the `iocStats` module.
- **Effort:** 6 hours
- **Difficulty:** Medium
- **Link:** [Issue Tracker](https://github.com/epics-modules/iocStats/issues)
- **Assigned To:** 
- **Status:** 

#### 2.9 Fix devIocStats crash on re-initialization
**Summary:** `iocStats` crashes if `iocInit` is called a second time in the same process. Fix the cleanup/init logic to allow restarts.
- **Effort:** 6 hours
- **Difficulty:** Medium
- **Link:** [Issue Tracker](https://github.com/epics-modules/iocStats/issues)
- **Assigned To:** 
- **Status:** 

#### 2.10 Update autosave documentation for EPICS 7
**Summary:** Ensure the `autosave` documentation accurately reflects usage with EPICS 7, particularly regarding build configuration.
- **Effort:** 2 hours
- **Difficulty:** Easy
- **Link:** [Issue Tracker](https://github.com/epics-modules/autosave/issues)
- **Assigned To:** 
- **Status:** 

#### 2.11 Fix autosave restore pass 0 logic
**Summary:** There is a reported edge case where autosave restore pass 0 does not correctly set values if the record is disabled. Investigate and fix.
- **Effort:** 6 hours
- **Difficulty:** Medium
- **Link:** [Issue Tracker](https://github.com/epics-modules/autosave/issues)
- **Assigned To:** 
- **Status:** 

#### 2.12 Add JSON output format to caputLog
**Summary:** Modify `caPutLog` to optionally log messages in JSON format, making them easier to ingest into modern log aggregation systems (Splunk/ELK).
- **Effort:** 8 hours
- **Difficulty:** Medium
- **Link:** [Issue Tracker](https://github.com/epics-modules/caPutLog/issues)
- **Assigned To:** 
- **Status:** 

#### 2.13 Fix buffer overflow in calc module sCalcout
**Summary:** The `sCalcout` record has a potential buffer overflow when handling very long string calculations. Add bounds checking.
- **Effort:** 4 hours
- **Difficulty:** Medium
- **Link:** [Issue Tracker](https://github.com/epics-modules/calc/issues)
- **Assigned To:** 
- **Status:** 

#### 2.14 Add support for 64-bit integers in calc record
**Summary:** EPICS 7 supports 64-bit integers. Update the `calc` module to support these types in expressions.
- **Effort:** 12 hours
- **Difficulty:** Difficult
- **Link:** [Issue Tracker](https://github.com/epics-modules/calc/issues)
- **Assigned To:** 
- **Status:** 

#### 2.15 Clean up ipac module code for strict compilers
**Summary:** The `ipac` module triggers many warnings on modern strict compilers. Perform a code cleanup to resolve these.
- **Effort:** 6 hours
- **Difficulty:** Easy
- **Link:** [Issue Tracker](https://github.com/epics-modules/ipac/issues)
- **Assigned To:** 
- **Status:** 

## 3. epics-extensions

#### 3.1 Fix crash on MAX_ARRAY_BYTES mismatch
**Summary:** The Gateway crashes if the client and server have mismatched `MAX_ARRAY_BYTES` settings during large array transfers. Add handling to reject or truncate safely.
- **Effort:** 8 hours
- **Difficulty:** Medium
- **Link:** [Issue Tracker](https://github.com/epics-extensions/ca-gateway/issues)
- **Assigned To:** 
- **Status:** 

#### 3.2 Fix lost array values on subscription
**Summary:** Fix a bug where only the first element of an array is updated on subscriptions after a read request for container types.
- **Effort:** 8 hours
- **Difficulty:** Difficult
- **Link:** [Issue #33](https://github.com/epics-extensions/ca-gateway/issues)
- **Assigned To:** 
- **Status:** 

#### 3.3 Fix enum label updates on container types
**Summary:** Enum labels are not correctly updated on active subscriptions when using container types. Investigate the DBR type handling.
- **Effort:** 6 hours
- **Difficulty:** Medium
- **Link:** [Issue Tracker](https://github.com/epics-extensions/ca-gateway/issues)
- **Assigned To:** 
- **Status:** 

#### 3.4 Fix double-to-hex interpretation bug
**Summary:** Doubles written as strings are sometimes interpreted as hex numbers. Ensure strict parsing logic is applied.
- **Effort:** 4 hours
- **Difficulty:** Easy
- **Link:** [Issue #37](https://github.com/epics-extensions/ca-gateway/issues)
- **Assigned To:** 
- **Status:** 

#### 3.5 Improve CI/CD pipeline for Gateway
**Summary:** The current CI pipeline is aging. Update the GitHub Actions configuration to test against multiple EPICS Base versions and OSs.
- **Effort:** 4 hours
- **Difficulty:** Easy
- **Link:** [Issue Tracker](https://github.com/epics-extensions/ca-gateway/issues)
- **Assigned To:** 
- **Status:** 

## 4. epics-docs

#### 4.1 Fix broken links in main documentation
**Summary:** Run a link checker across the `epics-docs` repository and fix 404 errors pointing to old Argonne or SourceForge pages.
- **Effort:** 4 hours
- **Difficulty:** Easy
- **Link:** [Issue Tracker](https://github.com/epics-docs/epics-docs/issues)
- **Assigned To:** 
- **Status:** 

#### 4.2 Update "Getting Started" for EPICS 7
**Summary:** The "Getting Started" guide often references EPICS 3.14/3.15. Update the commands and examples to reflect EPICS 7 conventions.
- **Effort:** 8 hours
- **Difficulty:** Easy
- **Link:** [Issue Tracker](https://github.com/epics-docs/epics-docs/issues)
- **Assigned To:** 
- **Status:** 

#### 4.3 Create tutorial for writing unit tests
**Summary:** Create a new documentation page explaining how to write and run unit tests using the `epicsUnitTest` framework in Base.
- **Effort:** 6 hours
- **Difficulty:** Medium
- **Link:** [Issue Tracker](https://github.com/epics-docs/epics-docs/issues)
- **Assigned To:** 
- **Status:** 

#### 4.4 Document best practices for PVA in IOCs
**Summary:** Write a guide on how to properly configure pvAccess in an IOC, including `QSRV` configuration and access security.
- **Effort:** 8 hours
- **Difficulty:** Medium
- **Link:** [Issue Tracker](https://github.com/epics-docs/epics-docs/issues)
- **Assigned To:** 
- **Status:** 

## 5. areadetector

#### 5.1 Improve documentation building system
**Summary:** The documentation build system for areaDetector is fragile. Improve the Makefile or Sphinx config to make generating docs locally easier.
- **Effort:** 4 hours
- **Difficulty:** Easy
- **Link:** [Issue #94](https://github.com/areaDetector/ADCore/issues/94)
- **Assigned To:** 
- **Status:** 

#### 5.2 Add Index waveform and calibration PV
**Summary:** Add a new waveform PV to support index and calibration data, facilitating better integration with data analysis tools.
- **Effort:** 6 hours
- **Difficulty:** Medium
- **Link:** [Issue #93](https://github.com/areaDetector/ADCore/issues/93)
- **Assigned To:** 
- **Status:** 

#### 5.3 Fix missing BUILD_IOCS conditional in Makefiles
**Summary:** Submodule top-level Makefiles are missing the `BUILD_IOCS` conditional, causing IOCs to build even when disabled. Add the check.
- **Effort:** 2 hours
- **Difficulty:** Easy
- **Link:** [Issue #80](https://github.com/areaDetector/ADCore/issues/80)
- **Assigned To:** 
- **Status:** 

#### 5.4 Update main areaDetector documentation
**Summary:** General cleanup of the top-level areaDetector documentation to remove stale information and improve layout.
- **Effort:** 6 hours
- **Difficulty:** Easy
- **Link:** [Issue #74](https://github.com/areaDetector/ADCore/issues/74)
- **Assigned To:** 
- **Status:** 

#### 5.5 Add ADPluginCentroids to ADCore
**Summary:** `ADPluginCentroids` is a useful plugin currently outside the core. Review and merge it into `ADCore` or standard plugins.
- **Effort:** 12 hours
- **Difficulty:** Medium
- **Link:** [Issue #70](https://github.com/areaDetector/ADCore/issues/70)
- **Assigned To:** 
- **Status:** 

#### 5.6 Add git tags for R1-x series releases
**Summary:** Older R1-x series releases are missing git tags in the repository. Identify the commits and tag them for historical accuracy.
- **Effort:** 2 hours
- **Difficulty:** Easy
- **Link:** [Issue #25](https://github.com/areaDetector/ADCore/issues/25)
- **Assigned To:** 
- **Status:**

Source: Gemini 3

Prompt:
```
Generate a list of 50 project ideas for the next EPICS Codeathon, a coding and documentation sprint of the EPICS software project.

The projects in the list should be small, so that they can be executed by one or two developers within 8 hours (16 hours maximum).

Projects in the list should be related to existing open GitHub issues (not pull requests) under the following GitHub organizations:
- epics-base
- epics-modules
- epics-extensions (only in the ca-gateway repository)
- epics-docs
- areadetector

Within each organization, chose a mixture of projects across all repositories.

Output format:
The list should be in markdown format. Each project should have a short, concise title, followed by a topical summary of the project/issue. Next is a list containing an estimate of the effort needed, a categorization of its difficulty and complexity as easy/medium/difficult, a link to the original issue and empty "assigned to" and "status" elements to add a name once the project has been assigned.

Organizations should be level 2 headings; project titles should be level 4 headings. Number them in an "x.y" format, with "x" enumerating the organization and "y" the project within.

Sort the projects within each organization by repository, then estimated effort.

At the top of the page, add a table of all projects so that it can be used to track the progress during the sprint. Make the columns "ID", "Project Title", "[Org] Repo", "Status" and "Assigned To", showing the original status as "open"
```