# Rules and jobs

A **rule** is reusable recipe logic: it takes params from a task and
declares the **jobs** that do the work. The builtin C/C++, CMake and
download rules are rules like any other. Write your own when you need a
kind of job they don't cover: a code generator, a test run, an archive.

## Where rules live

Rules are defined in `*.rules` files in the workspace's rules directory,
named by `rules` in `jolt.workspace`:

```jolt
workspace {
  default_config = linux-amd64-gcc
  rules          = "rules"
}
```

A rule `rule proto.cxx { ... }` in `rules/proto.rules` is used by tasks as
`use rule.proto.cxx`. Rule names may be dotted. A workspace rule may not
have the name of a builtin rule.

The same files define host programs (`host`, see
[Tools and host programs](tools-and-hosts.md)), system libraries
(`syslib`, see [System libraries](../guide/system-libraries.md)) and
toolchains (`toolchain`, see
[Named toolchains](../guide/configurations.md#named-toolchains)).

## A first rule

This rule generates a C++ header from a template with a Python script, and
provides it to the C/C++ rule that comes after it in the task:

```jolt
# rules/version.rules

# Python 3, with its standard library, from the machine that runs the job.
host python3 {
  switch config.os {
    case "linux" { dirs = ["/usr/lib/python3.12"] }
    case "macos" { dirs = ["/opt/homebrew/lib/python3.12"] }
  }
}

# Writes gen/version.h, which defines VERSION, for the C/C++ rule listed
# after this one.
rule version_header {
  param script: path
  param version: string
  use host.python3
  job {
    inputs  = [script]
    outputs = ["gen/", "gen/version.h"]
    run     = ["${host.python3}", script, version, "${out}/gen/version.h"]
  }
  provides cxx.headers += outputs(".h")
  provides cxx.incpaths += outputs("gen/")
}
```

```jolt
# app/jolt.build
task app {
  use rule.version_header {
    script  = "gen_version.py"
    version = "1.4.0"
  }
  use rule.cxx.executable
  cxx.sources = ["main.cpp"]
}
```

`main.cpp` can now `#include "version.h"`. The rest of this page goes
through the parts.

## param

```jolt
rule example {
  param protos: list<path>
  param mode: string in ["fast", "small"] = "fast"
  param cxx.defines: list<string> = [] per_file
}
```

A param has a name, a [type](../language/types.md), optionally `in [...]`
with the allowed values, optionally `= <default>`, and optionally
`per_file` (see [Per-file values](../language/file-blocks.md)). Names may
be dotted; the rule's body reads a param by its full name. A rule that
declares a param of a builtin family, such as `cxx.defines`, receives the
same task value as the builtin C/C++ rules.

## job

A `job` block declares one job:

| Field | Meaning |
| --- | --- |
| `inputs` | The workspace files the command reads, and files that other jobs produce. |
| `outputs` | The files the command writes, relative to the job's output directory `${out}`. An entry ending in `/` is a directory. |
| `run` | The command, as a list with one argument per element. |
| `resources` | A block with the job's CPUs, memory and time limit; see [Resources](resources.md). |

- `run` is executed directly, **without a shell**:
  `run = ["echo", "a b", "$HOME"]` passes exactly the two arguments
  `a b` and `$HOME`. To use shell syntax, run a shell as a
  [host program](tools-and-hosts.md#host-programs).
- The command starts in the directory of the recipe that defines the task,
  in the real workspace on the machine that runs it.
- After the command succeeds, each declared output must exist; a missing
  one fails the job, naming it. Files the command writes that aren't
  declared outputs are left out of the artifact.
- An output that ends with `/`, such as `"sdk/"`, is a directory: every
  file the command writes below it is part of the artifact. It must exist
  after the command (it may be empty), and other jobs read it as one path.
- A symbolic link among the outputs is kept as a link, never followed:
  the artifact holds its path and target, and every place the artifact is
  put (`.jolt/out`, a dependent job's sandbox, the shared cache) gets the
  same link. Its target must be relative and name a file or directory of
  the same artifact; a link to a directory is fine. A link whose target is
  absolute (`/bin/busybox`), leads outside the artifact (`../../busybox`)
  or names nothing in it, including a cycle of links, fails the job with
  an error naming the job, the link and its target.
- Jolt creates the parent directory of each declared output before the
  command starts; the command creates an output directory itself.

> TODO(docs): creating the parents of declared outputs is what the code
> does today (src/engine/execute.cpp), but no requirement states it.

The job runs in a [sandbox](sandbox.md): it can read only its inputs, the
dependency artifacts and tools its rule reads, its toolchain and its host
programs; it can write only its own directories; and it has no network,
unless its rule grants it the [network capability](#capabilities).

### Capabilities

A **capability** is a permission beyond the sandbox that a rule grants its
jobs. The only one is `caps.network`: the job uses the network of the
machine that runs it instead of the sandbox's private loopback. A rule
grants it with `use caps.network` in its body, like `use host.<name>`, and
every job the rule declares gets it:

```jolt
rule fetch.npm {
  use host.npm
  use caps.network
  job {
    outputs = ["node_modules/"]
    run     = ["${host.npm}", "ci"]
  }
}
```

A task grants a capability to the jobs of one rule it uses, builtin rules
included, in that rule's use block; its other rules don't get it:

```jolt
task app.image {
  use rule.oci.build {
    use caps.network
  }
}
```

`use caps.<name>` belongs in a rule or a use block only: in a task body, a
component, a class or a preset it is an error. A capability other than
`caps.network` is an error that lists the capabilities there are.

The names of a job's capabilities are part of its fingerprint, so granting
or removing one runs the job again. What the network serves isn't: a job
with network access is cached and shared like any other, so keep its
result reproducible yourself, for example by pinning versions or checking
checksums in its command. See [The sandbox](sandbox.md#network) for what
such a job can reach and read.

### for each

`for each <x> in <list> { ... }` repeats its body for each element; each
`job` block inside declares one job. One job per file means one cached
result per file:

```jolt
rule proto.cxx {
  param protos: list<path>
  tool protoc = task protobuf

  for each p in protos {
    job {
      inputs  = [p]
      outputs = ["gen/", "gen/${p.stem}.pb.cc", "gen/${p.stem}.pb.h"]
      run     = ["${protoc}", "--cpp_out=${out}/gen", "-I", p.dir, p]
    }
  }
  provides cxx.sources += outputs(".pb.cc")
  provides cxx.headers += outputs(".pb.h")
  provides cxx.incpaths += outputs("gen/")
}
```

## Placeholders

Locations that differ from machine to machine are written as placeholders.
They stay symbolic in the job and in its fingerprint, and are filled in on
the machine that runs the job, so the same job has the same fingerprint
everywhere.

| Placeholder | Is |
| --- | --- |
| `${out}` | The job's output directory. |
| `${cpus}` | The number of CPUs the job was given (see [Resources](resources.md)). |
| `${host.<name>}` | The executable of a host program the rule uses. |
| `${<tool>}` | The program of a tool task (see [Tools](tools-and-hosts.md#tools)). |
| `${<tool>.<program>}` | One of a tool task's named programs. |
| `${root}` | In `export env` only: the directory where the outputs of all of a task's jobs are staged together. |

Input paths, such as `p` above, and outputs of other jobs stay symbolic
too: they become real paths on the machine that runs the job.

## outputs

`outputs(suffix)` returns the outputs of the jobs that this rule has
declared so far whose path ends with `suffix`, usually an extension:
`outputs(".pb.cc")`. Use it to provide outputs to the next rule, to define
artifacts, or as inputs of a later job of the same rule, which then waits
for the jobs that produce them.

## Artifacts: export

A rule defines named artifacts with `export`. A field may declare its type,
as a param does; a task's export block for that artifact is then converted
to that type:

```jolt
host pandoc

rule docs.html {
  param pages: list<path>
  use host.pandoc
  for each p in pages {
    job {
      inputs  = [p]
      outputs = ["${p.stem}.html"]
      run     = ["${host.pandoc}", "-o", "${out}/${p.stem}.html", p]
    }
  }
  export html {
    files: list<path> = outputs(".html")
  }
}
```

A rule reads its own task's artifacts, including what the task's export
blocks added, as `exports.<artifact>.<field>`, and its task's dependencies'
artifacts as `deps.<artifact>.<field>` (see
[Named artifacts and dependencies](../language/artifacts.md)).

### Only needed jobs run

A job runs only when it is **needed**: when it produces part of an artifact
that the build asked for, or when a job that runs reads one of its outputs.
A job whose outputs end up in no artifact and that no other job reads is
never run. If you write a rule whose job does something useful, such as
running tests, give its output to an artifact:

```jolt
rule unittests {
  param filter: string = "*"
  tool tests = task app.tests
  job {
    outputs = ["report.xml"]
    run     = ["${tests}", "--gtest_filter=${filter}", "--gtest_output=xml:${out}/report.xml"]
  }
  # The report is the artifact the build asks for, so the job runs.
  export report { files = outputs(".xml") }
}
```

## provides

`provides <param> += <list>` adds to the task's value of a param for the
rules listed after this one in the task. It names the param by its full
name. See [How values reach rules](../language/data-flow.md#provides-one-rule-feeds-the-next).

## switch in a rule

A rule may use [switch](../language/switch.md) on its params or on the
configuration, for example to declare a different job for a shared
library. The builtin rules in [the reference](../reference/builtin-rules.md)
do exactly that.

Next: [Tools and host programs](tools-and-hosts.md).
