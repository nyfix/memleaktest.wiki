---
title: Memory and Leak Testing
---
These tools simplify and extend popular memory and leak testing tools such as [valgrind](https://valgrind.org) and [clang's Address Sanitizer](https://github.com/google/sanitizers/wiki/AddressSanitizer) and [clang's UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html). 

The approach taken is to post-process the tools' output to provide additional capabilities.  This also allows reports to be suppressed after the fact, rather than having to be done at the time the test is run.

[Getting Started](Getting_Started.md)
<br>
[Runtime Options](runtime-config.md)
<br>
[Testing with the JVM](jvm.md)
<br>
[Patching valgrind to get wall-clock time](patch-vg.md)
<br>
[Patching clang to get filename suffix](patch-clang.md)

**Tools**

Following is a list of the tools along with a brief description.  For more information, click the appropriate link.

Script | Description
------ | -----------
[vlc.sh](vlc.sh.md) | Produce a summary report of memory leaks from valgrind report files.
[clc.sh](clc.sh.md) | Produce a summary report of memory leaks from  report files produced by clang's AddressSanitizer.
[vmc.sh](vmc.sh.md) | Produce a summary report of memory errors from valgrind report files.
[cmc.sh](cmc.sh.md) | Produce a summary report of memory errors from  report files produced by clang's AddressSanitizer.
[cuc.sh](cuc.sh.md) | Produce a summary report of memory errors from  report files produced by clang's UndefinedBehaviorSanitizer.

