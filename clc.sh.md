---
title: clc.sh - clang leak check
---

Format & filter leak reports from clang's LeakSanitizer

## Usage
    clc.sh [-f] [-m] [-i] [-g] [-v] [-t] [-k keepFile] [-d discardFile] {files}


|Parameter | Description
|------- | -------
|-f | Filter output to contain only relevant stack traces.  Default is to include all leak reports.
|-m | Only report multiple leaks (count > 1).  Default is to include single leaks as well.
|-i | Include indirect leaks.
|-g | Output debug messages.
|-v | Verbose output.  (Report even if all leaks suppressed). NOTE: "definitely lost" blocks are always included.
|-t | Process input files in sorted order based on timestamp. Default is to assume input files are named in the form xxxxxxx-\<pid>.* and to sort files numerically by the value of \<pid>, which is typically the order in which processes are started,  and should therefore facilitate comparing different runs.
|-k | File containing regex's and/or md5 hashes of stacks that should be kept.  If specified, a stack entry must match in order to be included in the report.<br>You can also use the `CLC_KEEP` environment variable to specify the file.<br>If not specified, the script will search for a file named "clc.keep" in the current directory, and the directory from which the script was loaded.<br>If no keep entries are specified, all stack entries are potentially included in the report.  (See below for more).
|-d | File containing regex's and/or md5 hashes of stacks that should be discarded.<br>You can also use the `CLC_DISC` environment variable to specify the file.<br>If not specified, the script will search for a file named "clc.disc" in the current directory, and the directory from which the script was loaded.<br>A stack entry that matches a discard specification is discarded, even if matches any "keep" entries.<br>If no discard entries are specified, no stack entries are discarded.

## Example

```
clc.sh -f lsan.*
```
