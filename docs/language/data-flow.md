# How values reach rules

A task doesn't run anything itself. It collects values, and the **rules**
it uses turn those values into **jobs**:

```text
task values ──> rule params ──> jobs ──> artifacts ──> dependent tasks' rules
```

This page covers the first arrow. [Named artifacts and dependencies](artifacts.md)
covers the last one, and [Rules and jobs](../rules/writing-rules.md) shows
how a rule declares jobs.

## Rules declare params, tasks set them

A rule declares its inputs with `param`, by short names. The builtin
`rule.cxx.library`, for example, declares `sources`, `defines`, `optimize`
and more (see the [reference](../reference/builtin-rules.md)). A rule's
**family** is the first part of its name: `cxx` for `rule.cxx.library` and
`rule.cxx.executable`, `proto` for `rule.proto.cxx`. In the task body, a
param is set by its **task-scope address**, `<family>.<name>`:

```jolt
task net {
  use rule.cxx.library
  cxx.sources  = glob("src/*.cpp")
  cxx.defines  = ["NET_STATIC"]
  cxx.optimize = "speed"
}
```

- The families of the builtin rules are `cxx`, `cmake`, `meson`, `http`,
  `googletest` and `oci`. A workspace rule can't use one of them as its
  family (`rule cxx.tidy` is an error); it has a family of its own, such
  as `rule tidy.run`.
- A param with a default may be left out. A param without one must be set:
  leaving it out is an error naming the rule, the param and the task.
- Assigning a name in the task body that isn't the address of a param of
  a rule the task uses is an error naming the name and its location. This
  catches typos such as `cxx.sorces`, and short names such as
  `sources = ["a.cpp"]`, which belong in a use block.
- A value is converted to the param's type, as described in
  [Types and values](types.md). A string in a `list<path>` param becomes a
  path relative to the file the string is written in.

## A task body is declarative

All the assignments of a task are collected before any rule runs. Where an
assignment appears relative to the `use` lines doesn't matter; these two
tasks are the same:

```jolt
task a {
  use rule.cxx.library
  cxx.sources = ["a.cpp"]
}

task b {
  cxx.sources = ["a.cpp"]
  use rule.cxx.library
}
```

The rules themselves run in the order of the `use` lines, which matters
when one rule [provides](#provides-one-rule-feeds-the-next) values to the
next.

The rules of one family share their task-scope values on purpose: a task's
`cxx.defines` reaches both `rule.cxx.library` and `rule.cxx.executable`.
Rules of different families never share one. Two rules used by one task
that declare params with the same address and different types are an
error naming both.

## Values for one rule only

`use rule.<name> { ... }` sets (`=`) or adds to (`+=`) the rule's params
for that rule only, by their short names. Other rules in the task don't
see them:

```jolt
task lib {
  use rule.cxx.library {
    sources  = ["a.cpp"]
    defines += ["LIB"]
  }
  use rule.cxx.executable { sources = ["main.cpp"] }
  cxx.defines = ["API"]
}
```

`rule.cxx.library` receives the sources `["lib/a.cpp"]` and the defines
`["API", "LIB"]`; `rule.cxx.executable` receives `["API"]`. `+=` appends
to the value the block inherits from task scope, or to the param's
default if it inherits none. A name the rule doesn't declare is an error
naming it.

A param gets its value from, in this order: the use block's own
assignments and the presets applied in it, then task scope, then its
default.

### Reading other values

The right side of an assignment in a use block reads the task body like
any value in the task: the task's params, [results](#provides-one-rule-feeds-the-next)
and task-scope values of any family, by their address. This is how a rule
of one family receives another family's values. A static analysis rule
`rule tidy.run` that declares `sources` and `defines` gets the C/C++
values of the task like this:

```jolt
task net {
  use rule.cxx.library
  use rule.tidy.run {
    sources = cxx.sources
    defines = cxx.defines
  }
  cxx.sources = glob("src/*.cpp")
  cxx.defines = ["NET_STATIC"]
}
```

A task param is forwarded the same way: `use rule.googletest.run { filter
= filter }`. An address read in a use block counts as declared, so the
task may set it even when no rule of its family is used. When the
receiving param is `per_file`, each source's [per-file value](file-blocks.md)
of the address flows into it.

An address that a rule of the task declares but the task never sets has
no value: read on its own (`defines = cxx.defines`), the param keeps the
value it inherits or its default; inside an expression
(`cxx.defines + ["X"]`), the address reads as the receiving param's
default. A param without a default then gets the error that the rule needs
a value. Reading an address that no rule of the task declares, such as
`cxx.defins`, is an error naming it.

A rule can also declare where in task scope a param comes from, with
`from` (see [Rules and jobs](../rules/writing-rules.md#param)): with
`param defines: list<string> from cxx.defines per_file` in `rule tidy.run`,
`use rule.tidy.run` receives the task's `cxx.defines` without a block.

### inherit

By default a use block inherits every task-scope value of its rule's
family. `inherit none` in the block makes it inherit none of them, and
`inherit [std, warnings]` only those params', by short name:

```jolt
task boot {
  use rule.cxx.library {
    inherit [std, warnings]
    sources = ["start.s"]
    defines = ["BOOT"]
  }
  use rule.cxx.executable
  cxx.sources  = ["main.cpp"]
  cxx.defines  = ["APP"]
  cxx.std      = "c++26"
  cxx.warnings = "error"
}
```

The library gets the task's `cxx.std` and `cxx.warnings`, but not its
sources or defines. With `inherit none`, `defines += ["BOOT"]` appends to
the param's default. A block has at most one `inherit` statement, and
naming a param the rule doesn't declare is an error. `inherit` is a
statement, not an assignment, so a param named `inherit` is still set with
`inherit = ...`.

### Presets in a use block

`use preset.<name>` in a use block applies a [preset](presets.md) to that
rule only: the preset's values at the addresses of the rule's params set
those params, before the block's own assignments. Its other values are
ignored, and task scope doesn't change.

## Provides: one rule feeds the next

A rule hands values to the rules after it with `provides`. This is how a
code generator hands its output to a C++ rule. The rule `proto.cxx` from
the Jolt repository's protobuf example runs `protoc` on each `.proto`
file:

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

A rule provides values by short names, into its own family only: a rule
of the family `proto` can't write `cxx.sources`. A task assigns the use to
a result, whose fields are what the rule provides, and passes them to the
C++ rule in its use block, field by field (`sources = pb.sources`) or all
the fields the C++ rule declares at once with `use pb`:

```jolt
task greeting {
  requires = [protobuf]
  pb = use rule.proto.cxx { protos = ["proto/greeting.proto"] }
  use rule.cxx.library { use pb }
  cxx.sources = ["src/greeting.cpp"]
  cxx.headers = ["include/greeting/greeting.h"]
  cxx.libs    = ["pthread"]
  export headers { incpaths = ["include"] }
}
```

`rule.cxx.library` compiles `src/greeting.cpp` and the generated
`greeting.pb.cc`, with the generated directory on its include path. The
compile of `greeting.pb.cc` waits for the `protoc` job that writes it, and
nothing else. The generated files are matched by
[file blocks](file-blocks.md) like any source. A result is read only in the
use lines after its own, and in the task's export blocks
(`export headers { incpaths += pb.incpaths }`) and file blocks.

Without a result, `use rule.proto.cxx` provides into the task-scope values
of its own family, `proto.sources` and so on, which only the later rules of
the family `proto` receive.

The builtin rules compose the same way: each provides the files and
directories its jobs produce, named like the fields of the artifacts it
exports.

| Rule | Provides |
| --- | --- |
| `rule.http.get`, `rule.http.post` | `dir`, and with `extract = false` also `file` |
| `rule.git`, `rule.patch` | `dir` |
| `rule.cmake`, `rule.meson` | `install` |
| `rule.oci.pull` | `archive`, `name`, `digest`, `platform` |
| `rule.oci.build` | `archive` (or `rootfs` with `extract = true`), `digest` |
| `rule.cxx.library` | `library`: the files of its `archive` artifact, or with `shared = true` of its `shared` artifact |
| `rule.cxx.executable` | `program` |
| `rule.go.executable`, `rule.rust.executable` | `program`, `cache` (the module cache, or the crates) |
| `rule.go.test`, `rule.rust.test` | `report` (the merged JUnit report), `cache` |
| `rule.googletest.run` | `report`: its JUnit reports, one per program |
| `rule.protobuf.cxx` | `sources`, `headers`, `incpaths` |
| `rule.protobuf.go` | `sources` |
| `rule.protobuf.rust` | `dir` |
| `rule.flatbuffers.cxx` | `sources`, `headers`, `incpaths` |
| `rule.flatbuffers.go` | `sources` |
| `rule.flatbuffers.rust` | `dir` |

A later use line passes such a field to a path param, and its jobs wait for
the job that produces it. The params that name the root of a project,
rather than a file or directory to read, take workspace paths only:
`module` of `rule.go.executable`, `rule.go.test` and `rule.protobuf.go`,
`workspace` of `rule.rust.executable` and `rule.rust.test`, and `context`
and `source` of `rule.oci.build`. Giving one of them a path that a job
produces is an error naming the rule, the param and the line.

```jolt
task zlib {
  src = use rule.http.get {
    url    = "https://zlib.net/zlib-1.3.1.tar.gz"
    sha256 = "9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23"
    strip  = 1
  }
  p = use rule.patch {
    dir     = src.dir
    patches = ["patches/0001-fix.patch"]
  }
  r = use rule.cmake { srcdir = p.dir }
  use rule.cxx.library {
    sources  = ["extra.c"]
    incpaths = [r.install / "include"]
  }
}
```

Without a result, a builtin rule's fields go into its family's task scope
like any provided value, and a later rule of the family whose param has
the same name receives them: after an unassigned `use rule.oci.pull`, a
`rule.oci.build` gets `oci.platform`, the pulled image's platform. A
provided value that isn't of the type of the param it would reach is an
error naming the param and the use line that provided it. The one
exception is `rule.oci.pull` itself: its `name`, `digest` and `platform`
identify the image it pulls and come only from its own use block, never
from task scope, so a second unassigned `rule.oci.pull` pulls the image
its own block names. Assign the use to a result to keep its fields out of
task scope:

```jolt
task app.image {
  base = use rule.oci.pull {
    image  = "docker.io/library/busybox"
    digest = "sha256:7b3ccabffc97de872a30dfd234fd972a66d247c8cfc69b0550f276481852627c"
    name   = "busybox:1.36"
  }
  use rule.oci.build {
    tags = ["registry.example/app:1.0"]
  }
}
```

There, a `FROM busybox:1.36` of the Dockerfile names the pulled image, and
the build's job waits for the pull's.

## What comes out

Each rule declares jobs from its params, and defines named artifacts, such
as `headers` and `archive`, from its jobs' outputs. Other tasks read those
artifacts: see [Named artifacts and dependencies](artifacts.md).

Next: [Named artifacts and dependencies](artifacts.md).
