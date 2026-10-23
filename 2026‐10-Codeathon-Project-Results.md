Status reports about the projects worked on during the Codeathon at Brookhaven National Laboratory from 19-23 October, 2023.

## Summary and Statistics

### Attendees

_Insert photo here_

_Insert #attendees from #organizations and #countries here_


### Projects

_Insert project stat's here_



***

## Specific Project Reports

### EPICS Base Developments

* **Issue [#489](https://github.com/epics-base/epics-base/issues/489) - catools enhancements**

  * Marcio Donadio - SLAC

  * Submitted [PR 1014](https://github.com/epics-base/epics-base/pull/1014).

  * Added a `-i` argument for caget and cainfo so a user can see values from a list of PVs even when one or more PVs are disconnected.


* **Issue [#751](https://github.com/epics-base/epics-base/issues/751) - Add Periodic and Event scan statistics APIs, and Event counters**

  * Marcio Donadio - SLAC

  * Work in progress.

  * Completed so far:
    * Created two functions in addition to scanppl:
    * A function for retrieving a data struct with information from periodic scans.
    * A function to reset the overrun counters. Either one specific counter can be reset or all of them.
    * Changed the periodic scan overrun counter to be accessed with the epicsAtomic library.
    * A counter for how many times a scan event was posted.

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


* **Add/Update CI-Scripts for module `ether_ip`**
    * Latif Kabir - BNL
    * Submitted PR:[#36](https://github.com/epics-modules/ether_ip/pull/36)


### CSS/Phoebus Developments



### Other ...
#### Add/update CI scripts for modules
quadEM: [#43](https://github.com/epics-modules/quadEM/pull/43)
