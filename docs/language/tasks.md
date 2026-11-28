# Tasks, parameters and dependencies

## Tasks

A **task** is a named, parameterizable unit of work, defined in a
`jolt.build` with `task <name> { ... }`. Most tasks apply one or more
[rules](data-flow.md), which declare the jobs that do the work:

```jolt
task net {
  use rule.cxx.library
  cxx.sources = glob("src/*.cpp")
}
```

A task name is one or more identifiers joined by `.`, such as `jolt.lib`.
A dotted name is still one name: you always refer to the task by its full
name, and the parts don't group tasks or change how names are looked up.

Task names are unique across the workspace. Two definitions of one name are
an error naming both files and lines.

A task that uses no rule is useful too. It builds the tasks it requires,
and building it delivers their artifacts:

```jolt
# Everything a release needs.
task release {
  requires = [app, docs, tools.cli]
}
```

The task named `default` is what `jolt build` (and a bare `jolt`) builds
when no task is named. It is an ordinary task, usually one like `release`
above.

## Parameters

A task declares **parameters** with `param`:

```jolt
# The networking library.
task net {
  # Build without optimization, for debugging.
  param debug: bool = false
  # The event loop to build in.
  param backend: string in ["epoll", "io_uring"] = "epoll"
  use rule.cxx.library
  cxx.sources = glob("src/*.cpp") + ["backend/${backend}.cpp"]
  switch debug {
    case true { cxx.optimize = "none" }
    case false { cxx.optimize = "speed" }
  }
}
```

The form is `param <name>: <type>`, then optionally `in [...]` with the
allowed values, then optionally `= <default>`. A parameter without a
default must be bound; building the task without binding it is an error
naming the task and the parameter. A value outside the allowed values is
an error naming the parameter, the value and the allowed values.

The task's body reads a parameter by its name, in expressions, in
interpolation (`${backend}`) and as the subject of a
[switch](switch.md). A parameter is the task's own input; it is bound only
on the command line or by a `requires` entry, never assigned in the body.

### Binding parameters on the command line

A **build request** names a task, binds parameters with `:<param>=<value>`
and picks a configuration with `@<config>`:

```sh
jolt build net                                   # defaults: debug=false, backend=epoll
jolt build net:debug=true
jolt build net:backend=io_uring:debug=true
jolt build net:debug=true@linux-arm64-gcc        # in another configuration
jolt build net@linux-amd64-gcc net@linux-arm64-gcc   # both, in parallel
```

Binding a parameter the task doesn't declare is an error listing the
parameters it does declare. Quote values that your shell would expand:
`jolt build jolt.verify:filter='DSL001*'`.

### Task instances

A **task instance** is a task with every parameter bound, in one
configuration. It is what Jolt builds and caches. Two requests for the same
task with the same parameter values, in configurations that agree on every
attribute the task reads, are one task instance, built once, however many
paths lead to it.

In messages, a task instance is written in the command-line form, with
every parameter: `net:debug=true:backend=epoll@linux-amd64-gcc`. Its named
artifacts land in `.jolt/out/<config>/<task>/<artifact>/`, where the task
part gets `_<param>_<value>` for each parameter bound to a value other than
its default, as in `.jolt/out/linux-amd64-gcc/net_debug_true/archive/`.

## Dependencies: requires

`requires` lists the tasks a task depends on:

```jolt
task app {
  use rule.cxx.executable
  requires    = [net, util]
  cxx.sources = ["main.cpp"]
}
```

What a dependency gives the task depends on the rules: `rule.cxx.executable`
compiles against the dependencies' headers and links their libraries. See
[Named artifacts and dependencies](artifacts.md). A dependency never makes
a job wait for more than the artifacts its rules actually read: the compile
of `main.cpp` waits for the headers of `net`, not for its library.

A `requires` entry can do more than name a task:

| Entry | Meaning |
| --- | --- |
| `net` | The task `net`, with its defaults, in this task's configuration. |
| `net { debug = true }` | `net` with parameters bound. |
| `firmware [config = cortex-m4-gcc]` | `firmware`, built in another configuration. |
| `codegen [config = exec]` | Built for the execution platform of the jobs that use it, such as a generator that runs during a cross build. |
| `private zlib` | Visible to this task, but not passed on to the tasks that require this one. |
| `syslib.openssl` | A library installed on the machine. See [System libraries](../guide/system-libraries.md). |

```jolt
task net {
  use rule.cxx.library
  requires    = [util { debug = true }, private zlib, syslib.openssl]
  cxx.sources = glob("src/*.cpp")
}

# The board image: firmware for the microcontroller, and the companion
# program for the configuration the image is built in.
task image {
  requires = [firmware [config = cortex-m4-gcc], companion]
}
```

A dependency is built in the configuration of the task that requires it
unless its entry switches it. `jolt build image@linux-amd64-gcc` builds
`companion@linux-amd64-gcc` and `firmware@cortex-m4-gcc`.

Requiring a task that doesn't exist is an error naming the task and the
location of the entry. A task instance that requires itself, directly or
through others, is an error naming every task instance in the cycle.

## Environment variables

A recipe can't read the environment. A task's `env` list names the
variables of the client's environment that are passed into its jobs; see
[No hidden inputs](hermetic.md#environment-variables).

Next: [How values reach rules](data-flow.md).
