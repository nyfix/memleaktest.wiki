# vmc.sh - valgrind memory check

Format & filter valgrind memory error reports

## Usage
    vmc.sh [-f] [-m] [-i] [-r] [-p] [-t] [-d] {files}


|Parameter | Description|------- | -------
|-f | Filter output to contain only relevant stack traces.  Default is to include all stack frames.
|-d | Output debug messages.
|-v | Verbose output.  (Report even if all leaks suppressed). NOTE: "definitely lost" blocks are always included.
|-t | Process input files in sorted order based on timestamp. Default is to assume input files are named in the form xxxxxxx-\<pid>.* and to sort files numerically by the value of \<pid>, which is typically the order in which processes are started,  and should therefore facilitate comparing different runs.


## Example

```
vmc.sh -f valgrind*.out
```


