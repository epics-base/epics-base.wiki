## Use Case: st.cmd

By definition, the st.cmd file is a single file instance per IOC.

However, any EPICS installation has many IOCs, and many st.cmd files follow the same schema, with the same ordered set of sections. Some sections will be identical for the installation or parts of it, some sections will be individual by IOC or group of IOCs.

When parts of the IOC configuration are being generated (usually from a centralized configuration management system), there often is a need for additional lines or sections to be added to the st.cmd at defined places. These manual additions must survive re-generation of the parts under central control.

## Generalized Core Concept

A single output file is generated from snippet files in specified directories. The snippet files names start with numbers and are used in alphabetical order when snippets are concatenated. (This mechanism is conceptually similar to the Linux convention of collecting configuration file snippets in *.d directories.)

The specified source directories are scanned in the order they appear on the command line. "Commands" (tags in the snippet name) can be used to control the treatment of snippets with the same number.

## Requirements Specification
### Functional
  - **R01** Ordering of snippets shall be well-defined and comprehensive.
  - **R02** There shall be no assumptions being made on the output file (st.cmd) name, schema, sections and content.
  - **R03** The mechanism shall be deterministic, so that the same inputs always generate the same output.
  - **R11** Files that are recognizable as backup files shall be ignored.
  - **R12** There shall be a way to mark a snippet as "don't use" without removing it.
  - **R13** There shall be a way to restrict the input files to those having a specified extension (suffix).
  - **R21** Macro expansion shall be done on snippet content.
  - **R31** Multiple ordered source directories shall be supported, to allow global/local scopes.
  - **R32** The contents (snippets) of all source directories shall be merged, using a global snippet ordering.
  - **R33** It shall be possible to mark a snippet to remove all existing snippets (from source directories earlier on the command line) with the same number ("replace" command).
  - **R34** It shall be possible to mark a snippet to be replaced by any other snippet with the same number ("default" command).

### External
  - **R91** The st.cmd file shall be created at compile time.
  - **R92** The mechanism shall be supported on all existing host-type platforms.
  - **R93** The mechanism shall not require additional tools or frameworks to be added to EPICS Base.

## Design Specification
### Snippet Naming
  - **D01** Snippet names start with a non-negative integer number that determines the order they appear in the output. Snippets starting with the same number are ordered alphabetically.<br/>
    (R01, R02, R03)
  - **D02** Snippet names may have a single capital letter as prefix that allows to control how snippets with the same number are treated:<br/>
    A - Add: snippet is added to existing snippets with the same number (default, may be omitted).<br/>
    R - Replace: snippet replaces all existing snippets (from source directories earlier on the command line) with the same number.<br/>
    D - Default: snippet is being replaced by any non-default snippet with the same number. (Defaults from directories later on the command line overwrite defaults from directories scanned earlier.)<br/>
    (R33, R34)
  - **D03** Snippet names starting with a dot ('.') or ending with a tilde ('~') result in the snippet being ignored.<br/>
    (R11, R12)
  - **D04** By command line option, names can be restricted to match a specific pattern, taking precedence over D03.<br/>
    (R13)

### Multiple Source Directories
  - **D11** Script takes arbitrary number of directories as arguments, which are evaluated in the order they appear on the command line. Evaluation of a directory puts snippets into a global sorted list of snippets, honoring command tags in snippet names.<br/>
    (R31, R32, R33, R34)

### Macros
  - **D21** Script takes a replacement list (key value pairs) as argument and performs textual replacement of keys inside snippets when creating the output.<br/>
    (R21)

### General Implementation
  - **D91** The implementation uses a perl script.<br/>
    (R92, R93)
  - **D92** For st.cmd generation, the script is run from the Makefile in the IOC startup directory.<br/>
    (R91)
  - **D93** The output file name is set on the command line.<br/>
    (R02)

## Example
Given the following directories and snippets:

    /global/st.cmd.d:   (G=GLOBAL)
        D10_init
        20_environment
        30_drivers
        D40_settings
        70_start-ioc

    /my/ioc/st.cmd.d:   (L=LOCAL)
        D10_init
        40_settings
        40_settings~
        30_another-driver
        R70_start-my-ioc

`"script -o st.cmd /global/st.cmd.d /my/ioc/st.cmd.d"` uses the following snippets for creating the output:

    L  10_init             (L default resets the G default)
    G  20_environment
    L  30_another-driver   (implicit addition, alphabetical sorting)
    G  30_drivers
    L  40_settings         (replacing a default, ignoring backup file)
    L  70_start-my-ioc     (explicit replace)