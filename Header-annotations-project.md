# Codeathon projects to add/fix/verify Doxygen-annotated comments in public headers.

You can find the Doxygen HTML output from the EPICS 7.0.10 release
[here](https://epics.anl.gov/base/R7-0/10-docs/doxygen/files.html).
The EPICS release process passes Doxygen's XML output through Sphinx,
to generate the API Documentation that for the EPICS 7.0.10 release was
published [here](https://docs.epics-controls.org/projects/base/en/b7.0.10/)
in the "C++ Headers" section.

Doxygen only adds files to its `files.html` page that include an `@file` keyword
(or `\file`, see below).
Sphinx only publishes annotated output to that "C++ Headers" for header files
that are listed in the file `documentation/Makefile.headers`.
Modifications to the latter file will generate merge conflicts when multiple
pull requests are merged.
As a result we may hold off merging these projects to avoid the conflicts until most
annotation PRs have been completed, to reduce this interference between them.

Many of the headers in Base already have annotations, which can be good
examples to follow if you're not sure how to format something.
If you find annotations in a file that could use some additional work,
feel free to add that below with a note that you're working on it.
There are header files without annotations that don't appear in the lists here,
they might be APIs that we are deprecating; if unsure about one please ask.

Some header files have multiple versions that are specific to a particular OS
(e.g. in subdirectories under `modules/libcom/src/osi/os`),
or to a particular compiler
(under `modules/libcom/src/osi/compiler`).
Doxygen only parses annotations from the files that were installed into the
top-level `include` directory tree for the host OS and compiler(s) used.
It gets confused when multiple files with the same name appear in that tree.
We have been concentrating on the Linux and GCC header files,
but if you're building on a different compiler or OS you can annotate others as well
(the Linux/GCC version might already have annotations, so copy any appropriate
comments from there if they exist before writing new ones).

Doxygen annotations keywords can start with either an `@` or `\` character,
and the files in epics-base have used both.
We find that it's much easier to grep for keywords starting with `@`,
but either are acceptable.

## How to claim projects

Please edit this Wiki page to "claim" a file by adding your name to it in the appropriate list below,
then once you've finished add a link to your PR as well.
The check-box will be marked as completed after your PR has been merged.

***

## How to check out Base-7.0, install headers and run Doxygen

These steps should be sufficient to get started, assuming you have all the necessary programs installed:

```
$ git clone git@github.com:epics-base/epics-base.git base-7.0
…
$ cd base-7.0
$ make inc
$ cd documentation
$ make doxygen
```
The `make inc` command performs the minimal necessary build steps to install the header
files and generate and install some HTML files that Doxygen depends on or will link to.
Running `make doxygen` in the `documentation` directory runs Doxygen against the header
files in the `include` directories and generates output files in an `html` directory
inside your `documentation/O.$(EPICS_HOST_ARCH)' build directory.

Some of these APIs were documented in the old
[Application Developers Guide](https://epics.anl.gov/base/R3-16/2-docs/AppDevGuide/AppDevGuide.html),
looking for the header filename or routine names on the
[Index page](https://epics.anl.gov/base/R3-16/2-docs/AppDevGuide/indexname.html)
is a quick way to find out.

Add your annotations by editing the header files in their original source directory,
not in the `include` install tree.
If you find yourself trying to edit a read-only file you are editing the installed copy,
not the original.
To look at the results, run `make inc` in the nearest parent of your source directory
that contains an `O.Common` subdirectory,
then go up to the `documentation` directory again and run `make doxygen` there.

Once you're happy the Doxygen output from your additions to a header file,
you should also add the filename (omitting the path and `.h` extension) to the
`documentation/Makefile.headers` file.
This will tell Sphinx to publish the API descriptions from that header.

We aren't suggesting that you install Sphinx and run that processing locally as this requires
specific older versions of several Python packages.
When you create an epics-base Pull Request or push additional commits to one,
the full publication chain will be run automatically,
including the Sphinx processing,
as one of the Continuous Integration checks that all epics-base PRs trigger.
You can view the result by clicking on the link labelled
"docs/readthedocs.org:epics-base" within the CI checks area of your PR page:

<img width="864" height="198" alt="image" src="https://github.com/user-attachments/assets/0b876641-5cce-4eca-b62e-052219a014bd" />

If you don't have experience using GitHub to create Pull Requests,
ask other Codeathon participants who do for help.

***

## Header Files to Annotate

*This list is currently being updated*
