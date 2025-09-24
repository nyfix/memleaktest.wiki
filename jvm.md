---
title: Testing code in the JVM
---
While neither valgrind nor Address Sanitizer is useful for testing Java code, they can be very helpful for testing JNI code running under the JVM.

However, it can be tricky running valgrind or Address Sanitizer on code that is hosted in the JVM.  The [run-time options page](runtime-config.md) lists several options that are required and/or helpful when testing with the JVM -- a few of these are discussed below.

# valgrind
One problem is that the JVM is very "naughty" -- it is full of memory errors (like reading uninitialized memory). It also deliberately triggers (and catches) SEGV errors, rather than checking for NULL pointers (e.g., see <http://jcdav.is/2015/10/06/SIGSEGV-as-control-flow/>).

So the valgrind report for any process hosted in the JVM is going to contain LOTS of "false positives"[^jvmerrs].  These can be filtered using the [scripts](Home.md).

[^jvmerrs]: They may not be "false" positives, but since there's nothing we can do about them, we have little choice but to treat them as false positives.

We've also observed that the `--smc-check=all` flag is necessary for running the JVM under valgrind.

# Address Sanitizer
As with valgrind, a few tweaks are needed to get ASAN-instrumented code to "play nice" with the JVM:  

- You'll want to add `allow_user_segv_handler=1:handle_segv=0` in `ASAN_OPTIONS` to tell ASAN to ignore the games the JVM plays with NULL pointer de-referencing (e.g., see <http://jcdav.is/2015/10/06/SIGSEGV-as-control-flow/>).  

- You may also want to include `malloc_context_size=256` since stack traces from the JVM can be quite deep.

- You will almost certainly need `fast_unwind_on_malloc=0` to let ASAN deal with stack traces that include non-instrumented code.

## Custom launcher
Until recently, Address Sanitizer could only be used in "static linking" mode -- where the executable that defines `main()` is built with Address Sanitizer.

This is a problem for shared-library code that is dynamically linked into a third-party executable that is not built with Address Sanitizer.  The most common example of this is when testing JNI code that is running under the JVM.

To get around this problem, we've built a bare-bones program that simply launches the JVM using JNI calls -- this program is built with Address Sanitizer, and so defines all the required entry points for the shared libraries.

Reproducing the launcher code is beyond the scope of this release, but may be addressed in a later release of the code.  In the meantime, to create your custom launcher, see the documentation for `JNI_CreateJavaVM` in the [JNI docs](https://docs.oracle.com/javase/8/docs/technotes/guides/jni/spec/jniTOC.html).  

## ASAN as shared library

Address Sanitizer has been supported under gcc in the form of a shared library for a while now, with the caveat that the code is less up-to-date than the clang version.  More recently, Address Sanitizer is also supported as a shared library with clang.  For more information, see [here](https://github.com/google/sanitizers/wiki/AddressSanitizerAsDso).
