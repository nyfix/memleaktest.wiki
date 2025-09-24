---
title: Patching clang to get filename suffixes
---

One of the annoying little problems with ASAN is that by default report files are created with names like "log_path.exe_name.pid" (or even just "log_path.pid").  Double-clicking on a report file from a "desktop" OS like Windows or MacOS then triggers a prompt for the program to open the file.  

It would be much simpler if that all "just worked", so we've created a patch to clang that allows a suffix to be appended to the report filename -- the patch can be found [here](<https://reviews.llvm.org/D46546>).  With the patch you can add a setting like `log_suffix=.txt` to force ASAN to create report files with the specified suffix.

> NOTE: As of clang 13, the above is no longer needed -- the change was accepted upstream and is now included in the standard build.