# Rules and jobs

A **rule** is reusable recipe logic: it takes params from a task and
declares the **jobs** that do the work. The builtin C/C++, CMake and
download rules are rules like any other. Write your own when you need a
kind of job they don't cover: a code generator, a test run, an archive.

Example: `examples/requests` in the Jolt repository has a workspace rule whose param default reads `deps`; `examples/cxx` one that takes a result.

## Where rules live

Rules are defined in `*.rules` files in the workspace's rules directory,
named by `rules` in `jolt.workspace`:

```jolt
workspace {
  default_config = linux-amd64-gcc
  rules          = "rules"
}
```

`rules` may list several directories, as `rules = ["rules", "tools/rules"]`;
the rules of each are the workspace's, and a name defined in two of them
is an error (see
[Rules directories](../reference/workspace.md#rules-directories)).

A rule `rule proto.cxx { ... }` in `rules/proto.rules` is used by tasks as
`use rule.proto.cxx`. Rule names may be dotted; the first part is the
rule's family (`proto`). A workspace rule may not have the name of a
builtin rule, nor a builtin rule's family (`cxx`, `cmake`, `meson`,
`http`, `googletest`, `oci`).

The same files define host programs (`host`, see
[Tools and host programs](tools-and-hosts.md)), system libraries
(`syslib`, see [System libraries](../guide/system-libraries.md)) and
toolchains (`toolchain`, see
[Named toolchains](../guide/configurations.md#named-toolchains)).

## A first rule

This rule generates a C++ header from a template with a Python script, and
provides it, so that a task can pass it to a C/C++ rule after it:

```jolt
# rules/version.rules

# Python 3, with its standard library, from the machine that runs the job.
host python3 {
  switch config.os {
    case "linux" { dirs = ["/usr/lib/python3.12"] }
    case "macos" { dirs = ["/opt/homebrew/lib/python3.12"] }
  }
}

# Writes gen/version.h, which defines VERSION, and provides it and its
# directory as headers and incpaths.
rule version_header {
  param script: path
  param version: string
  use host.python3
  job {
    inputs  = [script]
    outputs = ["gen/", "gen/version.h"]
    run     = ["${host.python3}", script, version, "${out}/gen/version.h"]
  }
  provides headers += outputs(".h")
  provides incpaths += outputs("gen/")
}
```

```jolt
# app/jolt.build
task app {
  v = use rule.version_header {
    script  = "gen_version.py"
    version = "1.4.0"
  }
  use rule.cxx.executable { use v }
  cxx.sources = ["main.cpp"]
}
```

`main.cpp` can now `#include "version.h"`. The rest of this page goes
through the parts.

## param

```jolt
rule example.gen {
  param protos: list<path>
  param mode: string in ["fast", "small"] = "fast"
  param defines: list<string> from cxx.defines per_file
}
```

A param has a short name (a single identifier, no dots), a
[type](../language/types.md), and then, each optional and in this order,
`from <address>`, `in [...]` with the allowed values, `= <default>` and
`per_file` (see [Per-file values](../language/file-blocks.md)).
The rule's body reads a param by its short name.

A default may read `deps`, the artifacts of the task's dependencies (see
[Named artifacts and dependencies](../language/artifacts.md)):

```jolt
rule pack.bundle {
  param files: list<path> = deps.assets.files
  job {
    inputs  = files
    outputs = ["bundle.tar"]
    run     = ["tar", "cf", "${out}/bundle.tar"] + files
  }
}
```

The default is evaluated for each task instance, once its dependencies are
known, and only when the param gets no value from its use block or task
scope: a task that requires two tasks with an `assets` artifact bundles
the files of both.

A task sets a param in a use block by its short name, and in task scope by
its address `<family>.<name>`, where the family is the first part of the
rule's name: `example.protos` and `example.mode` here. Rules of one family
share their task-scope values; see
[How values reach rules](../language/data-flow.md).

`from <address>` gives a param another task-scope address, of any family,
a builtin one included. Here `defines` is filled from the task's
`cxx.defines`, so the rule gets the same defines as the C/C++ rules
without the task repeating them. The rule's body, use blocks and
`inherit` still name it `defines`. An address must have at least two
parts.

## job

A `job` block declares one job:

| Field | Meaning |
| --- | --- |
| `inputs` | The workspace files the command reads, and files that other jobs produce. |
| `outputs` | The files the command writes, relative to the job's output directory `${out}`. An entry ending in `/` is a directory. |
| `run` | The command, as a list with one argument per element; or Python, `python [<script>, <arg>, ...]` or `python { <code> }`, which gets the rule's values as globals (see [Python jobs](python.md)). |
| `candidates` | Files the command may read, of which it reads only some; see [Candidates and depfile](#candidates-and-depfile). |
| `depfile` | The dependency file, relative to `${out}`, in which the command names the candidates it read. |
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
  Empty directories below it, and the directory itself if it is empty,
  are kept in the artifact as empty directories, and are created empty
  wherever the artifact is put; a link may name one.
- A symbolic link among the outputs is kept as a link, never followed:
  the artifact holds its path and target, and every place the artifact is
  put (`.jolt/out`, a dependent job's sandbox, the shared cache) gets the
  same link. Its target must be relative and name a file or directory of
  the same artifact, an empty directory included; a link to a directory
  is fine. A link whose target is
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

### Candidates and depfile

Some commands read only a few of the files they could read: a protobuf
compiler reads the `.proto` files its source imports, out of every
`.proto` file of the project. Declare those files as `candidates`, and
have the command write a `depfile` that names the ones it read; the job
then reruns only when one of those changes, as a
[compile does with its headers](../caching.md#headers):

```jolt
rule proto {
  param src: path
  param imports: list<path>
  use host.sh
  job {
    inputs     = [src]
    candidates = imports
    depfile    = "gen/deps.d"
    outputs    = ["gen/api.pb.cc"]
    run        = ["${host.sh}", "-c", "..."]
  }
}
```

- `candidates` is a `list<path>`: workspace files and files that other
  jobs produce. They are in the job's sandbox like its inputs, but count in
  its fingerprint only by their paths. Adding, removing or renaming a
  candidate reruns the job.
- `depfile` is a path relative to `${out}`. The command writes it in the
  Makefile format of `gcc -MD`: `target: file file ...`, with a backslash
  at the end of a line to continue it and a backslash before a space in a
  path. A relative path in it is relative to the directory the command
  starts in.
- Once the command succeeds, the candidates the depfile names are the ones
  the job read: their contents give the job's fingerprint, and an
  **include record** of them is kept as for a compile. The next build
  finds the record whose candidates still have the same contents, and
  with it the job's artifact; changing a candidate that the job didn't
  read doesn't rerun it.
- The job's `inputs` still count by their contents, whether the depfile
  names them or not.
- A job declares both `candidates` and `depfile`, or neither: one without
  the other is an error naming the job and the line.
- The job fails, naming it and the depfile, if the depfile is missing
  after the command succeeds or can't be read in that format, or if it
  names a file that is neither a candidate nor an input; the error names
  that file too.
- The depfile isn't part of the job's artifact unless it is also one of
  its `outputs`, or below one of its output directories.

A task that uses the rule gives it every file it may import, for example
with `proto.imports = glob("proto/**/*.proto")`.

### Capabilities

A **capability** is a permission beyond the sandbox that a rule grants its
jobs:

| Capability | What the job gets |
| --- | --- |
| `caps.network` | The network of the machine that runs it instead of the sandbox's private loopback. |
| `caps.kvm` | `/dev/kvm`, read and write, on a machine that has it. |
| `caps.device.<name>` | The device the machine declares as `<name>`, one job at a time. |
| `caps.sandbox` | No violation detection, so that the Jolt sandboxes the job starts detect their own; it stays confined ([Sandbox](sandbox.md#capabilities)). |
| `caps.secret.<name>` | The secret `<name>`, as `$JOLT_SECRET_<NAME>` and the file `secrets/<name>` of its temp directory. |

A rule grants one with `use caps.<name>` in its body, like
`use host.<name>`, and every job the rule declares gets it:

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
component, a class or a preset it is an error. Any other capability is an
error that lists the capabilities there are. A secret's name is in lower
case: `caps.secret.signing_key`.

The names of a job's capabilities are part of its fingerprint, so granting
or removing one runs the job again. Nothing else of them is: not what the
network serves, not a device's path, not a secret's value. A job with
capabilities is cached and shared like any other, so keep its result
reproducible yourself, for example by pinning versions or checking
checksums in its command, and keep secrets out of its outputs. See
[The sandbox](sandbox.md#capabilities) for what such a job can reach and
read.

In a [remote build](../remote-builds.md), a job with `caps.kvm`, a device
or a secret runs only on a worker that offers it (network every worker
has); a job no worker can run fails after the scheduler's wait for a
worker, naming the job and the capability.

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
  provides sources += outputs(".pb.cc")
  provides headers += outputs(".pb.h")
  provides incpaths += outputs("gen/")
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

`provides <name> += <list>` names a value by its short name. When the task
assigns the use to a result (`pb = use rule.proto.cxx`), the value is the
field `pb.<name>` of the result, which the task passes to the rules after
it in their use blocks. Otherwise it is added to the task-scope value
`<family>.<name>` of the rule's own family, for the rules of that family
listed after this one. A rule can't provide into another family's values:
`provides cxx.sources += ...` is an error. See
[How values reach rules](../language/data-flow.md#provides-one-rule-feeds-the-next).

## switch in a rule

A rule may use [switch](../language/switch.md) on its params or on the
configuration, for example to declare a different job for a shared
library. The builtin rules in [the reference](../reference/builtin-rules.md)
do exactly that.

Next: [Tools and host programs](tools-and-hosts.md).
