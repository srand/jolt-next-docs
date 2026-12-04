# googletest programs

`rule.googletest.run` runs the googletest programs that other tasks build,
as a task of its own. A failing test fails the build, and every run leaves
a JUnit XML report.

Example: `examples/cxx` in the Jolt repository runs a googletest program with a `filter` param bound in the request.

```jolt
# lib/jolt.build
task lib.tests {
  use rule.cxx.executable
  requires    = [lib, syslib.googletest]
  cxx.sources = glob("tests/*.cpp")
}

# tests/jolt.build
task unittests {
  param filter: string = "*"
  requires = [lib, lib.tests]
  use rule.googletest.run { filter = filter }
}
```

`jolt build unittests` runs the program of each task in `requires` whose
`bin` artifact has a program: here `lib.tests`, and not `lib`, a library.
Each program runs in one `googletest.run` job, in the job's sandbox, with
its whole `bin` artifact staged, so the shared libraries beside it are
found.

A task can also run a program it builds itself, by setting `program`
from the result of the use line that links it:

```jolt
task selftest {
  exe = use rule.cxx.executable { sources = ["test.cpp"] }
  use rule.googletest.run { program = [exe.program] }
  requires = [syslib.googletest]
}
```

The `googletest.run` job waits for the link and leaves `selftest.xml`.
A task with no program to run, because it requires no task with a program
and doesn't set `program`, is an error. The rule provides `report`, its
report files, as a result for the task's later use lines.

## Choosing tests and options

The rule's params are googletest's options, with googletest's defaults:
`googletest.filter`, `googletest.repeat`, `googletest.shuffle`,
`googletest.seed`, `googletest.brief`, `googletest.disabled` and
`googletest.fail_fast` (see the
[reference](../reference/builtin-rules.md#rulegoogletestrun)). A recipe
sets them in the use block:

```jolt
use rule.googletest.run {
  shuffle = true
  seed    = 42
  repeat  = 3
}
```

`googletest.repeat` must be at least 1 and `googletest.seed` between 0 and
99999; other values are errors.

The params can't be set on the command line directly. A task that offers
one there declares a param of its own and forwards it, as `filter` above:

```sh
jolt build unittests:filter='Parser*'
```

## Programs that run host programs

A program runs in the sandbox with nothing of the machine but its `bin`
artifact. A test that runs another program, such as `sh`, needs the task
to grant it with `use host.<name>` in its use block, by the name of a
[host program](../rules/tools-and-hosts.md#host-programs) defined in the
workspace:

```jolt
# build/rules/hosts.rules
host sh

# tests/jolt.build
task unittests {
  requires = [lib, lib.tests]
  use rule.googletest.run { use host.sh }
}
```

The host programs are on the jobs' `PATH`, the directories their
definitions list are readable, and their identities are part of the jobs'
fingerprints. A name that isn't a host program defined in the workspace is
an error naming it and the use line. Without it, a test that runs `sh`
fails: `sh` isn't in its sandbox. All jobs that run a program get them,
also with `googletest.parallel = true`; the task's other rules don't.

## Reports and failures

The task's `report` artifact holds one report per program,
`<task of the program>.xml`, so `jolt build unittests` leaves
`.jolt/out/<config>/unittests/report/lib.tests.xml`.

A program that exits with a non-zero status fails its job. The job's line
is followed by the program's output, and the build's error names the task,
the program's task and the tests that failed, read from the report:

```text
unittests@linux-amd64-gcc googletest.run lib.tests.xml: a test of "lib.tests" failed: Parser.Nested
```

A program that ends without a report, for example because it crashed, is
reported with its exit status or signal: `the program of "lib.tests" wrote
no report: it was killed by SIGSEGV`.

## Caching

A run's fingerprint covers its program and the values of the
`googletest.` params, so a run that succeeded with the same program and
values is found in the cache and doesn't run again. Changing a value, or
the program, runs it again; `jolt build --force` runs it regardless. A
failed run isn't stored in the cache.

## Each test case as its own job

With `googletest.parallel = true`, each test suite runs in a job of its own,
side by side as CPUs allow, and on the cluster's workers in a distributed
build:

```jolt
task unittests {
  param parallel: bool = false
  requires = [lib.tests]
  use rule.googletest.run { parallel = parallel }
}
```

```sh
jolt build unittests:parallel=true
```

For each program, a `googletest.list` job runs it with
`--gtest_list_tests` and creates one `googletest.suite` job per test suite
with at least one listed test case, named by the program's task and the
suite as googletest prints it (with the prefix and `/<n>` of typed and
parameterized suites):

```text
succeeded unittests:parallel=true@linux-amd64-gcc googletest.suite lib.tests Parser (0.9 s)
```

Each suite job runs the program once with `--gtest_filter` set to exactly
its suite's listed test cases, as `--gtest_filter=Parser.Empty:Parser.Nested`,
so they run one after the other in that job. A test case whose suite or
name starts with `DISABLED_` is listed only with
`googletest.disabled = true`. A `googletest.report` job then merges the
suite jobs' reports into `<task of the program>.xml`, with a test count
equal to the number of listed test cases, so the `report` artifact has the
same files as with one job per program. A filter that matches no test case
creates no suite job, and the merged report holds no test case; a filter
across suites, as `*.Empty:*.Numbers`, gives each suite job only its
matching test cases.

A failed suite job names its suite and each failed test case; by default
the build stops, and the report artifact isn't published. A listing is
cached by the program, `googletest.filter` and `googletest.disabled`, and
each suite job by the program, its suite, its test cases,
`googletest.repeat`, `googletest.brief` and `googletest.disabled`: when a
build in which one test case failed is repeated, only that test case's
suite runs again.

`googletest.shuffle`, a `googletest.seed` other than 0 and
`googletest.fail_fast` are errors with `googletest.parallel = true`: the
suites run as separate jobs in no fixed order, and the build already stops
at the first failed job.

Each job needs 1 CPU by default. A task changes that for a kind:

```jolt
resources googletest.suite {
  cpus = 2
}
```
