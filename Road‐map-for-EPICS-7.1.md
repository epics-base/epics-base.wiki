This page is somewhere to collect functionality and other changes that we know we want to develop for the EPICS Base-7.1.x release series.
The format is this page could (should?) change over time.

Adding something here doesn't mean you're promising to do all the development work yourself, but who does it should be a consideration for anything which will require significant development effort.

See issue [#722](https://github.com/epics-base/epics-base/issues/722) for a super-issue collecting work needed for 7.1

Please include a point of contact for any suggestions

## Prerequisites and target support

+ C++ Compilers must support C++11 or higher
  - Drop support for VxWorks 6.x. Users will have to switch to RTEMS or other targets
  - Drop support for RTEMS-4? Ok by APS, SLAC
    - RTEMS-4.10.2 official GCC is 4.6, but SLAC has a 4.8.5 GCC that builds RTEMS-4.10.2 and supports C++11.
    - SLAC doesn't need RTEMS-4 (now on RTEMS-7), but is still using uC5282, so can't use libbsd (too large).
    - If the new Init system can work with the legacy network stack and the Posix APIs they won't need the SCORE API.
  - Drop support for RTEMS-5? Ok by APS, SLAC, FHI.
    - ALS hopefully ok? Any other sites?
  - Which Microsoft VS compilers does that affect?
    - MSVC 2017 only supports C++14 or later. Docs for older MSVC versions have been removed from MS websites.

+ PVXS relies on libevent for network handling, tested on Linux, Windows, Mac, libBSD on RTEMS.
  - Agree to unbundle and make libevent a prerequisite for building the PVXS module in EPICS.

## PVA Submodules

+ Add pvxs as a git submodule (Michael)
  - Initially the older PVA submodules (pvData, pvAccess, pva2pva, normativeTypes, pvaClient, pvDatabase) will still be included
  - At some point (how to decide when?) the older modules will be unbundled
  - Command-line utilities are named differently and do different things, `softIocPVX` etc.
    + Consider a built-time switch to install these with the original names?
  - Secure PVA PRs haven't been merged into pvxs or Base yet.

## Desired Functionality

+ Proper support for UTF-8 strings (Dirk)
+ Macro features: calculations `${${N}-1}`, defaults that set the macro if unset, string manipulations `${name[1:5]}` (Dirk)
+ Change array sizes (maybe with the exception of CA) from (signed) `long` (32bits on Windows) to `size_t` (Dirk)
