# Errors

Jolt's errors say where the problem is and what would fix it.

## Recipe errors

Syntax, format and evaluation errors name the file, the line and the
column:

```text
app/jolt.build:3:24: expected "," or "]", found "}"
app/jolt.build:3:1: not in canonical format: run "jolt fmt"
```

They also name the values involved: the expected and actual types of a
type error; the allowed values of a parameter; the keys a map has; the
artifacts or fields a dependency has; both places of a duplicate
definition; every task instance of a dependency cycle. Errors about a
value never print a credential, such as an `Authorization` header.

Syntax errors of every recipe parsed so far are reported together. An
evaluation error fails the build only if the task is reached from a build
request; a syntax error in any recipe always does.

## Job errors

A job that fails is reported by its name, as the build shows jobs:
its task instance in command-line form, its kind and its first output, for
example `net:debug=false@linux-amd64-gcc cxx.compile src/a.cpp.o`. The
error says why:

- the command exited with an error, followed by its complete output;
- a sandbox violation, with each path and the kind of access (read, list,
  execute, write), or the address it tried to reach;
- a declared output the command didn't write;
- a [depfile](../rules/writing-rules.md#candidates-and-depfile) that is
  missing or can't be read, or that names a file that is neither a
  candidate nor an input, naming the depfile and that file;
- `timed out after 1 h` (or the job's own limit);
- the machine can't run the job, naming the execution platform and
  toolchain it needs and what the machine has;
- a host program or system library that isn't on the machine, naming it
  and the machine;
- for a download, the URL with the status, the hashes that differ, or the
  archive entry at fault.

A failed build ends with a list of the failed jobs and their errors, and a
count of succeeded, failed and cancelled jobs.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success. |
| `1` | The build (or check) failed. |
| `2` | An error before the build started: no `jolt.workspace`, an invalid command line, an empty `--salt`, `jolt clean` with no terminal and no `--yes`, no machine toolchain of the version a requested configuration's toolchain definition sets, an invalid `client.conf`. |
| `130` | Interrupted. |
