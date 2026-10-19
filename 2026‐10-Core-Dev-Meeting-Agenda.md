## Core Developers Meeting Agenda

### Topics With CSS Developers

- 7.1 planning
- New CA Client name resolution mechanism 
- PVAccess security status
- AI co-generated code in Base policies
- EPICS & CSS Packaging collaboration

### Topics Without CSS Developers

- RTEMS status
- 7.0.11 Release
- Keep Codacy?
- cagw3 (RSRV-based reimplementation)
- long string representation in PVA (QSRV1/2)
- Review hardening PRs


### RTEMS Topics

- Final approval to drop RTEMS-4 and -5 via tech-talk.
- New RTEMS_Init #905:
  - Some of Chris' changes are not guarded by the Makefile switch, we need to check that the old init code still builds with this merged.
  - Add CI target(s) with `RTEMS_INIT=NEW` (as well as NO).
- Create tool-sets for use in the Base CI jobs, including some targets that have QEMU so we can run unit tests.
  - Heinz offering hardware to run tests from GitHub.
  - Not needed for 7.0.11
- NTP (#528)
  - NTPD needs the separate RTEMS-net-services repo (not sure if libbsd is needed), SLAC might not be able to use it for their uC5282 systems depending on how large the code is.
  - ANJ wants keep the old time-sync available (currently only works on SCORE), so NTPD needs to be optional.
  - How this currently works is less clear.
- PRs "RTEMS"
