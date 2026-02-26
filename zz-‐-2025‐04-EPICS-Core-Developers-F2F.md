# EPICS Core Developers Face-to-face Meeting

    Dates: 3-4 April 2025
    Site: Rutherford Appleton Laboratory, Harwell Campus, Didcot, Oxfordshire, OX11 0QX. UK
    Location: Room CR16, building R80, ISIS Neutron and Muon Source
    Host: Ivan Finch, ISIS Controls

Purpose: Review and merge bug-fixes and enhancements, discuss work currently in progress, and plan future developments for EPICS Core.

This meeting will take place on the 2 business days before the full [EPICS Collaboration Meeting](https://indico.stfc.ac.uk/event/1233/) which is being hosted at ISIS from 7-11 April 2025.

## Attendees

The room can hold at most 22 people, so on-site attendees may have to be limited. Members of the biweekly EPICS Core Group video conference will get priority. If your name isn't listed below you should ensure that Ivan Finch knows you're coming so you'll be able to get on site. This is a separate list to those attending the main EPICS meeting.

+ Andrew Johnson (Argonne) — chair
+ Simon Rose (ESS)
+ Pierrick Hanlet (FermiLab)
+ Timo Korhonen (ESS)
+ Ralph Lange (ITER)
+ Heinz Junkes (Fritz Haber Institut)
+ Dirk Zimoch (Paul Scherer Institut)
+ Michael Davidsaver (Osprey DCS)

### Remote Access

Virtual attendance should be possible for those who can't travel, but we will need to know what topics you're interested in, what timezone you'll be in, and when you'll be available. You can email me (anj) that information if you can't add it to this Wiki page here:

| _Name (Lab)_ | _TZ_ | _Topics_ |
| --- | --- | --- |
| Doug Murray (SLAC) | Pacific | TLS Secure EPICS |

## Timetable

### Thursday

    09:00 Welcome, connect to WiFi etc.
    09:30 Agenda planning, discussion
    12:30 Lunch break
    13:30 Discussion
    17:00 Finish

### Friday

    09:00 Joint Discussion with Security group
    12:30 Lunch break
    13:30 Discussion
    17:00 Finish

## Items for Agenda

### Meeting with Council next week

Who can't attend Friday from 13:45 to 15:15?

### Pull Requests
  + [epics-base](https://github.com/epics-base/epics-base/pulls?q=is%3Apr+is%3Aopen+draft%3Afalse)
  + [pvDataCPP](https://github.com/epics-base/pvDataCPP/pulls)
  + [pvAccessCPP](https://github.com/epics-base/pvAccessCPP/pulls)
  + [normativeTypesCPP](https://github.com/epics-base/normativeTypesCPP/pulls)
  + [pvDatabaseCPP](https://github.com/epics-base/pvDatabaseCPP/pulls)
  + [pva2pva](https://github.com/epics-base/pva2pva/pulls)
  + [pvxs](https://github.com/epics-base/pvxs/pulls)
  + Autosave and PVXS-programatically-generated data

### Other Topics

* Road Map
  + [Wiki: Road map to 7.1](/epics-base/epics-base/wiki/Road%E2%80%90map-for-EPICS-7.1)
  + [7.1 Series Milestone](/epics-base/epics-base/milestone/2)

* Additions to support TLS
  + [PR #618: Add TLS and certificate-based access security features](https://github.com/epics-base/epics-base/pull/618)
  + …

* RTEMS _(with Giles Knap)_
  + [PR #528: Add RTEMS ntpd support](https://github.com/epics-base/epics-base/pull/528)
  + [Issue #595: RTEMS "Init" system](https://github.com/epics-base/epics-base/issues/595)

* EPICS / Containers _(with Giles Knap)_
  + Connectivity/visibility/name resolution (PVA vs. CA)?
  + Run time linking / device support modules as true plugins?
  + Wishlist of container users: features to make their life easier?

* Bidirectional records
  + Findings with bidirectional records in the OPC UA Device Support (apply generally)
  + General conceptual idea for a better support

* CA Nameserver problem with older IOCs, i.e. [Issue #426](/epics-base/epics-base/issues/426) with [PR #425](/epics-base/epics-base/pull/425) and [PR #621](/epics-base/epics-base/pull/621)

## Meeting Notes

Can be found [here on Google Docs](https://docs.google.com/document/d/e/2PACX-1vTUZChfGAkvSHNxJolUT6uhRdzHcBr-FtOB3EcbkUfbd1_LaB3V2U9cm4YclanfBFDnfElfo58VHEdw/pub).
