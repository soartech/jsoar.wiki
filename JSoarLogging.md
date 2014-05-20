h1. Introduction

JSoar provides a `log` command (and a RHS function) for writing information (strings, WMEs) to the trace and, optionally, to an SLF4J-compatible logging implementation. The `log` command is meant to improve and combine  the `echo` command and the `write` RHS function.

h1. Usage

h2. Differences between `log` as a RHS function and as a command.

`log` can be called either as a Soar command or as a RHS function. The syntax is the same for both. Their behavior is nearly identical, the differences being:
* When used as a RHS function, Soar will parse the arguments to `log`, whereas it will not do this for commands. This means that arguments to `log`, when used as a command, will be treated as string literals, and no pattern-matching / string-replacement will occur.
* If logging has been turned off entirely (using the `log --disable`), it cannot be turned back on using the RHS function--the `log` command must be used instead. This is done for performance reasons (specifically, the RHS function is never even called if logging is turned off).