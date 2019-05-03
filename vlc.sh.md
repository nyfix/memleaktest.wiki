# vlc.sh - valgrind leak check

Format & filter valgrind leak reports

## Usage
    vlc.sh [-f] [-m] [-i] [-r] [-p] [-t] [-d] {files}


|Parameter | Description|------- | -------
|-f | Filter output to contain only relevant stack traces.  Default is to include all stack frames.
|-m | Only report multiple leaks (count > 1).  Default is to include single leaks as well.
|-i | Include "indirectly lost" blocks.
|-r | Include "still reachable" blocks.
|-p | Include "possibly lost" blocks.
|-d | Output debug messages.
|-v | Verbose output.  (Report even if all leaks suppressed). NOTE: "definitely lost" blocks are always included.
|-t | Process input files in sorted order based on timestamp. Default is to assume input files are named in the form xxxxxxx-\<pid>.* and to sort files numerically by the value of \<pid>, which is typically the order in which processes are started,  and should therefore facilitate comparing different runs.


## Example

```
vlc.sh -f valgrind*.out
```


## Notes
- Requires gawk 4.1 or later
- For Mac, need to install gnu awk (gawk) -- e.g.:

    brew install gawk
