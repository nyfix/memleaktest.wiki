---
title: Run-time configuration
---
Listed below are some typical options that we use when running tests with valgrind and Address Sanitizer, along with a brief explanation.  

These have been arrived at through a process of trial-and-error, so feel free to modify as needed for your specific needs.  In particular, several of these options appear to help when running code in the JVM, but if that's not something you need to do, you may be able to omit them.

# Common options
Some implementations of the C++ standard library (STL) use pool allocators for allocating and deallocating memory.  This can cause false positives with both valgrind[^forcenew] and Address Sanitizer, so it is best to disable this behavior:

```
# prevent valgrind from reporting leaks in stl code that uses pool allocators
export GLIBCXX_FORCE_NEW=1
```

[^forcenew]: <http://valgrind.org/docs/manual/faq.html#faq.reports>

Recent versions of glibc include certain heap checks by default [^mcheck] -- to ensure that these do not conflict with the tools' checking, you may want to disable them completely:

```
# disable heap checking -- note that MALLOC_CHECK_=3 is default
export  MALLOC_CHECK_=0
```

[^mcheck]: <http://man7.org/linux/man-pages/man3/mallopt.3.html>

# Options for valgrind

> Note that the example below uses the environment variable VALGRIND_LOGDIR as the destination for valgrind report files. This makes it possible to run a full system test under valgrind and collect all the report files in a single location for summary processing.  

Option | Description
-------|-------------
--tool=memcheck                                    | valgrind actually includes several tools -- memcheck does leak and error testing
--log-file=${VALGRIND_LOGDIR}/valgrind-%p.out        | report to separate file (vs. stderr)
--time-stamp=yes                                   | helpful for correlating valgrind output against logs, cores, etc.
--wall-clock=yes                                   | print wall-clock time (as opposed to delta) -- see <https://bugs.kde.org/show_bug.cgi?id=393926>
--verbose                                          | report library loads, etc.
--error-limit=no                                   | required for java, occi which both generate lots of memory errors
--trace-children=yes                               | required for java (?)
--smc-check=all                                    | check for self-modifying code -- required for java (?)
--track-origins=yes                                | for memory errors, report stack trace where block was allocated
--num-callers=50                                   | stack traces in jvm can be very deep (50 is max for VG 3.7.0)
--keep-debuginfo=yes                               | retain symbols after shared libs closed
--leak-check=yes                                   | without this, only memory errors are reported
--leak-resolution=high                             | control which leaks are combined by valgrind
--show-reachable=yes --show-possibly-lost=yes      | these can be filtered by scripts if not desired, so always report

Note that options can be specified either on the command line, or in the `VALGRIND_OPTS` environment variable.


# Options for AddressSanitizer

> Note that the example below uses the environment variable ASAN_LOGDIR as the destination for ASAN report files. This makes it possible to run a full system test under ASAN and collect all the report files in a single location for summary processing.  

Option | Description
-------|-------------
verbosity=0                               | create log always/only if error
debug=0                                   | print less stuff
malloc_context_size=256                   | JVM stack traces can be very long
detect_stack_use_after_return=1           | of course
allow_user_segv_handler=1:handle_segv=0   | JVM needs to handle its own segv's (see <http://jcdav.is/2015/10/06/SIGSEGV-as-control-flow/>)
fast_unwind_on_malloc=0                   | fast_unwind only works if ALL code is built w/-fno-omit-frame-pointer 
check_initialization_order=1              |
detect_odr_violation=1                    | 2 is recommended for C++ code, but for C code it must be 1 (error only if sizes different)
log_path=${ASAN_LOGDIR}/asan              |
log_exe_name=1                            | include executable name in file name
log_suffix=.txt                           | requires a patched version of clang -- see <https://reviews.llvm.org/D46546>
halt_on_error=1                           | stop immediately if error found
check_printf=1                            | of course
sleep_before_dying=60                     | seconds to wait before exit (e.g., to allow gdb attach)

Note that options are specified using the `ASAN_OPTIONS ` environment variable.

# Options for UndefinedBehaviorSanitizer

> Note that the example below uses the environment variable UBSAN_LOGDIR as the destination for UBSAN report files. This makes it possible to run a full system test under UBSAN and collect all the report files in a single location for summary processing.  

Option | Description
-------|-------------
log_path=${UBSAN_LOGDIR}/ubsan            |
log_exe_name=1                            | include executable name in file name
log_suffix=.txt                           | requires a patched version of clang -- see <https://reviews.llvm.org/D46546>
print_stacktrace=1                        | output full stack trace for errors

Note that options are specified using the `UBSAN_OPTIONS ` environment variable.



