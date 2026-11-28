# Command line

```text
jolt [-v...] <command> [options] [arguments]
```

Every command accepts `-v` / `--verbose`, before or after the command's
name, any number of times: once for the verbose level, twice or more
(`-vv`) for the debug level. `jolt --help` and `jolt <command> --help`
print help.

`jolt` with no arguments (or only global flags such as `-v`) builds the
task `default`, exactly as `jolt build` would. If the workspace has no
`default` task, or you're outside a workspace, it prints the help and exits
with 0.

## Build requests

`jolt build`, `jolt inspect` and `jolt clean` take build requests:

```text
<task>[:<param>=<value>...][@<config>][:<output>]
```

| Part | Meaning | Example |
| --- | --- | --- |
| `<task>` | The task's full name. | `jolt.lib` |
| `:<param>=<value>` | Binds a task parameter; repeatable. | `lib:debug=true:backend=epoll` |
| `@<config>` | The configuration; defaults to `default_config`. | `lib@linux-arm64-gcc` |
| `:<output>` | (`jolt build` only) Only the job that declares this output. A part after `:` without `=` is an output. | `jolt.lib@linux-amd64-gcc:src/cli/main.cpp.o` |

## jolt build

```text
jolt build [options] [<request>...]
```

Builds the requested task instances, or the task `default` if none is
given, and what they require.

| Option | Meaning |
| --- | --- |
| `-k`, `--keep-going` | After a job fails, keep building every job that doesn't depend on a failed one. By default, the build stops scheduling: running jobs finish, the rest is cancelled. |
| `-f`, `--force` | Run the jobs of the requested task instances again, whatever the cache holds. Dependencies aren't forced; forced artifacts are never published to the shared cache. |
| `-s <text>`, `--salt <text>` | Mix the text into every job's fingerprint. Builds with the same salt share artifacts; others don't. An empty salt is an error. |
| `-v`, `-vv` | More output, see below. |

What it prints:

- **Default level**: one line per job that ran a command, when it
  finishes, such as
  `succeeded lib@linux-amd64-gcc cxx.compile a.cpp.o (1.2 s)`, followed by
  the job's output if it printed any (always, for a failed job). Output of
  one job is never interleaved with another's. Cache hits print nothing.
  On a terminal, a status line at the bottom counts succeeded, cached,
  running, waiting and failed jobs.
- **Verbose** (`-v`): also a line for each job that discovers, parses,
  instantiates, looks up (ending in `: hit` or `: miss`) or fetches.
- **Debug** (`-vv`): also each lookup's fingerprint and result, and for
  each job about to run, its complete command, environment, working
  directory and the paths its sandbox allows.

If any job ran, the last line gives the total time:
`build succeeded in 4.2 s`, or
`build failed in 42 s: 120 succeeded, 1 failed, 7 cancelled`. A failed
build first lists each failed job with its error.

A single-job request (`:<output>`) runs that job and the jobs it reads
from, prints its line even on a cache hit, and places nothing in
`.jolt/out`.

Interrupting with Ctrl-C stops scheduling and lets running jobs finish; a
second Ctrl-C cancels them too.

Exit codes: `0` succeeded, `1` failed, `2` an error before the build
started (no `jolt.workspace`, invalid command line), `130` interrupted.

`--remote`, which sends the build to a build cluster, is specified but
not available yet.

## jolt list

```text
jolt list
```

Prints the name of every task, one per line, sorted: tasks defined with
`task`, tasks that components generate (including those generated only in
some configurations), and tasks that inherit from another. Presets aren't
listed. It parses every recipe but builds nothing. A syntax error or a
duplicate task name is reported with exit code 1.

## jolt inspect

```text
jolt inspect [options] <request>
```

Shows how a task instance would be built, without running anything or
changing the cache:

- the task's name, documentation (the `#` comments above its `task` line)
  and where it is defined;
- each parameter: name, type, allowed values, default, documentation, and
  the value the request binds. If a parameter without a default isn't
  bound, it stops here and names the parameters to set (exit code 0);
- the configuration and the attributes the task instance read, its
  dependencies (marked private, or with their configuration), tools,
  system libraries, rules in order, and named artifacts with their fields.

| Option | Meaning |
| --- | --- |
| `-v` | Also list each job the task instance declares, by kind and name. |
| `-vv` | Also, for each job: inputs, outputs, command with placeholders, fingerprint, whether the local cache holds it, and every influence as fingerprinted. |
| `-s <text>`, `--salt <text>` | Show fingerprints as `jolt build --salt <text>` would. Implies `-vv`. |
| `--json` | Print one JSON document with everything `-vv` shows (schema: `requirements/contracts/inspect.schema.json` in the Jolt repository). |

See [Caching and fingerprints](../caching.md#debugging-a-rebuild).

## jolt fmt

```text
jolt fmt [--check] [<file>...]
```

Rewrites recipe files in the canonical format: the given files, or every
`jolt.build` of the workspace and every file of its rules directory.

| Option | Meaning |
| --- | --- |
| `--check` | Change nothing; list the files that aren't canonical and exit with 1 if there are any. |

A file with a syntax error is reported and left unchanged, and the exit
code is 1.

## jolt clean

```text
jolt clean [--yes] [<request>...]
```

- With requests: removes, for each task instance, its jobs' artifacts and
  include records from the local cache and its directory in `.jolt/out`.
  Its dependencies' artifacts stay.
- Without: removes `.jolt/out`, `.jolt/log`, and every artifact and include
  record in the local cache, which all your workspaces share. It first
  prints the cache's size and directory and asks for confirmation.

It prints how much space it freed, and never removes an artifact that a
running build holds.

| Option | Meaning |
| --- | --- |
| `-y`, `--yes` | Don't ask. Without it, and with no terminal on stdin, `jolt clean` removes nothing and exits with 2. |

## jolt lsp

```text
jolt lsp
```

Runs the language server on stdin and stdout. See
[Editor support](../editor.md).

## Files Jolt writes

| Path | Holds |
| --- | --- |
| `.jolt/out/<config>/<task>/<artifact>/` | The requested named artifacts of the last build. |
| `.jolt/log/<id>/jolt.log` | Everything the build printed, at the debug level. `<id>` is the start time in UTC, `YYYYMMDDTHHMMSSZ`. |
| `.jolt/log/<id>/<config>/<task>/<kind>-<output>.log` | The complete output of each job that ran. |
| `.jolt/log/latest` | The `<id>` of the newest build. The 10 newest are kept. |
| `~/.cache/jolt` (Linux, or `$XDG_CACHE_HOME/jolt`), `~/Library/Caches/jolt` (macOS), `%LOCALAPPDATA%\jolt` (Windows) | The local cache. |
