# General Idea

## Use Case

By definition, the st.cmd file is a single file instance per IOC.

However, any EPICS installation has many IOCs, and many st.cmd files will follow the same schema, with the same ordered set of sections. Some sections will be identical for the installation or parts of it, some sections will be individual by IOC or group of IOCs.

When parts of the IOC configuration are being generated (usually from a centralized configuration management system), there often is a need for additional lines or sections to be added to the st.cmd at defined places. These manual additions should survive the central parts being regenerated.

## Core Concept

The st.cmd is generated at compile time, from snippet files in specified directories. The snippet files names start with numbers and are read in alphabetical order. This mechanism is conceptually similar to the Linux convention of collecting configuration file snippets in *.d directories.

## Requirements

R - The st.cmd file shall be created at compile time.
R - Ordering of snippets shall be well-defined and comprehensive.
R - Files that are recognizable as backup files shall be ignored.
R - There shall be an easy way to mark a snippet as "don't use" without removing it.
R - Multiple ordered source directories shall be supported.
R - The contents (snippets) of all directories shall be merged, using a global snippet ordering.
R - Macro expansion shall be done on snippet content.
R - It shall be possible to mark a snippet to remove all pre-existing snippets with the same number ("replace").
R - It shall be possible to mark a snippet to be replaced by any other snippet with the same number ("default").
R - The mechanism shall be supported on all existing host-type platforms.
R - The mechanism shall not require additional tools or frameworks to be added to EPICS Base.

## Specification

S - 

