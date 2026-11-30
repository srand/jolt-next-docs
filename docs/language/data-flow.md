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

A rule declares its inputs with `param`. The builtin
`rule.cxx.library`, for example, declares `cxx.sources`, `cxx.defines`,
`cxx.optimize` and more (see the [reference](../reference/builtin-rules.md)).
A task that uses the rule sets them by their full names:

```jolt
task net {
  use rule.cxx.library
  cxx.sources  = glob("src/*.cpp")
  cxx.defines  = ["NET_STATIC"]
  cxx.optimize = "speed"
}
```

- Every param of a builtin rule is prefixed with its family: `cxx.` for the
  C/C++ rules, `cmake.` for the CMake rules, `http.` for the download
  rules and `googletest.` for the googletest rule. Rules of different families used by one task never share a value
  by accident.
- A param with a default may be left out. A param without one must be set:
  leaving it out is an error naming the rule, the param and the task.
- Assigning a name that no rule used by the task declares is an error
  naming the name and its location. This catches typos such as `cxx.sorces`.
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

When several rules declare the same param, each gets the task's value. The
rules of one family share their params on purpose: a task's `cxx.defines`
reaches every C/C++ rule it uses, including a workspace rule that declares
`cxx.defines` itself, such as a static analysis rule. Two rules that
declare the same param with different types are an error naming both.

## Values for one rule only

`use rule.<name> { ... }` sets (`=`) or adds to (`+=`) values for that
rule only. Other rules in the task don't see them:

```jolt
task api {
  use rule.cxx.library { cxx.defines += ["EXTRA"] }
  use rule.clang_tidy
  cxx.sources = glob("src/*.cpp")
  cxx.defines = ["API"]
}
```

Here `rule.cxx.library` gets `cxx.defines = ["API", "EXTRA"]` and
`rule.clang_tidy` (a workspace rule that declares `cxx.defines`) gets
`["API"]`.

Inside a use block you may leave out the family prefix. A name without a
dot sets the rule's `<prefix>.<name>`, where the prefix is the first part
of the rule's name (`cxx` for `rule.cxx.library`), unless the rule declares
a param with exactly that name:

```jolt
task lib {
  use rule.cxx.library {
    sources  = ["a.cpp"]
    defines += ["LIB"]
  }
  cxx.defines = ["API"]
}
```

`rule.cxx.library` receives `cxx.sources = ["lib/a.cpp"]` and
`cxx.defines = ["API", "LIB"]`. Short names work only inside a use block:
`sources = ["a.cpp"]` directly in the task body is an unknown name.

## Provides: one rule feeds the next

A rule can add to the values that the rules after it receive, with
`provides`. This is how a code generator hands its output to a C++ rule.
The rule `proto.cxx` from the Jolt repository's protobuf example runs
`protoc` on each `.proto` file:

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

A task lists it before the C++ rule:

```jolt
task greeting {
  requires = [protobuf]
  use rule.proto.cxx
  protos = ["proto/greeting.proto"]
  use rule.cxx.library
  cxx.sources = ["src/greeting.cpp"]
  cxx.headers = ["include/greeting/greeting.h"]
  cxx.libs    = ["pthread"]
  export headers { incpaths = ["include"] }
}
```

`rule.cxx.library` compiles `src/greeting.cpp` and the generated
`greeting.pb.cc`, with the generated directory on its include path. The
compile of `greeting.pb.cc` waits for the `protoc` job that writes it, and
nothing else. `provides` names the param by its full name, and the
generated files are matched by later [file blocks](file-blocks.md) like any
source.

## What comes out

Each rule declares jobs from its params, and defines named artifacts, such
as `headers` and `archive`, from its jobs' outputs. Other tasks read those
artifacts: see [Named artifacts and dependencies](artifacts.md).

Next: [Named artifacts and dependencies](artifacts.md).
