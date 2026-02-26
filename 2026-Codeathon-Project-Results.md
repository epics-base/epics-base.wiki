# 2026 Codeathon Project Summary

Please provide a project title, your name and affiliation, and some status about progress with links to the PR or Issue(s).
Repeat this for each project that you have worked on during the Codeathon, under the project groupings given below.


## Codeathon Administration

### Project: Codeathon Chair and Mentor

Name, Lab: Andrew Johnson @anjohnson, Argonne

Status: Presenting how to pick and work on projects, technical advice etc.



## EPICS Core Bugs and Development

### Project:

Name, Lab: 

Status:

### Issue #489, caget quits without results if one or more PVs don't exist

Marcio Donadio, SLAC

Status: this is a continuation of the work started in Codeathon 2024. My approach was to have multiple threads reading PVs and printing the results (disconnected or returned value from IOC) to accelerate the run time of caget, instead of waiting `timeout * numbers of disconnected PVs`. After two days of development and discussions with experts, we decided that the best approach would be to use ca callbacks instead of multiple threads with an epicsQueueMessage.

I restarted the development from scratch, and couldn't finish it during Codeathon 2026. 

### Project: EPICS Language Server

Name, Lab: Alex Wells, Diamond Light Source

Status: A language server for the EPICS .cmd file has been created, which can offer syntax highlighting and some Warnings of common issues for this filetype. The language server is IDE-agnostic - it can run with any editor that support the Language Server Protocol. I have demonstrated it working using VSCode.

This project is based on the Tree Sitter written by Remi Nicole, found here: https://github.com/epics-extensions/tree-sitter-epics  , https://github.com/minijackson/tree-sitter-epics-cmd

The Language Server can be found here: https://github.com/AlexanderWells-diamond/epics_language_server_cmd/


## EPICS Core Documentation

### Project:

Name, Lab: 

Status:



## CSS/Phoebus Bugs and Development

### Project: core-pva add support for DBE_MASK

Name, Lab: Sky Brewer

Status: Submitted PR

### Project: Add formatting and linting to recsync-rs

Name, Lab: Sky Brewer

Status: Merged



## CSS/Phoebus Documentation

### Project:

Name, Lab: 

Status:

