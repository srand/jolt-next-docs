# Getting started

This page builds a small C++ library and an executable that uses it, then
tours the `jolt` commands you will use every day.

## Before you start

You need the `jolt` executable on your `PATH` and a C/C++ toolchain (gcc or
clang) installed on the machine. Jobs run in a sandbox made of user
namespaces; on Ubuntu 23.10 and newer, install Jolt's AppArmor profile once
(see [What the machine needs](rules/sandbox.md#what-the-machine-needs)).

> TODO(docs): installation instructions. There is no release yet;
> today `jolt` is built from this repository (see `AGENTS.md`).

## The workspace

A **workspace** is a directory tree with a `jolt.workspace` file at its
root. Jolt finds the workspace by walking up from the current directory to
the nearest `jolt.workspace`, so you can run `jolt` from any subdirectory.

Below the root, every directory may hold one **recipe**, a file named
exactly `jolt.build`. Jolt discovers every recipe in the tree on each
build; there is no list of recipes to maintain.

```text
hello-ws/
├── jolt.workspace          # marks the workspace root, holds configurations
├── greet/
│   ├── jolt.build          # the task greet: a static library
│   ├── include/greet/greet.h
│   └── src/greet.cpp
├── hello/
│   ├── jolt.build          # the task hello: an executable, and the task default
│   └── main.cpp
└── .jolt/                  # Jolt's output directory (created by Jolt)
```

This is the `examples/hello` workspace of the Jolt repository.

### jolt.workspace

```jolt
workspace {
  default_config = linux-amd64-gcc
}

config linux-amd64-gcc {
  os        = "linux"
  arch      = "amd64"
  toolchain = "gcc"
}
```

The `workspace` block holds workspace-wide settings. Each `config` block
defines a **configuration**: the OS, architecture and toolchain to build
for. `default_config` names the configuration a build uses when you don't
choose one. Without `default_config`, Jolt uses the builtin configuration
`host`, which describes your machine and the toolchain `cc` on your `PATH`
belongs to. See [Configurations and toolchains](guide/configurations.md).

### greet/jolt.build

```jolt
# A static C++ library. Its headers export makes include/ visible to the
# tasks that require it.
task greet {
  use rule.cxx.library
  cxx.sources  = glob("src/*.cpp")
  cxx.headers  = glob("include/**/*.h")
  cxx.warnings = "all"
  export headers { incpaths = ["include"] }
}
```

- `task greet { ... }` defines a **task** named `greet`.
- `use rule.cxx.library` applies the builtin rule that compiles C/C++
  sources into a library.
- `cxx.sources`, `cxx.headers` and `cxx.warnings` set params of that rule.
  Paths are relative to the recipe's directory, and `glob` returns the
  matching files, sorted.
- `export headers { incpaths = ["include"] }` adds `greet/include` to the
  task's `headers` artifact, so `greet` itself and every task that requires
  it compile with `greet/include` on the include path.

### hello/jolt.build

```jolt
# An executable that links the greet library.
task hello {
  use rule.cxx.executable
  requires     = [greet]
  cxx.sources  = ["main.cpp"]
  cxx.warnings = "all"
}

# What a bare "jolt build" builds.
task default {
  requires = [hello]
}
```

`requires = [greet]` makes `greet` a dependency: `hello` compiles against
its headers and links its archive. The task named `default` is what
`jolt build` builds when you name no task. It uses no rule; it only
requires other tasks.

The sources are ordinary C++:

```cpp
// greet/include/greet/greet.h
#pragma once
#include <string>
namespace greet {
std::string Hello(const std::string& name);
}

// greet/src/greet.cpp
#include "greet/greet.h"
namespace greet {
std::string Hello(const std::string& name) { return "Hello, " + name + "!"; }
}

// hello/main.cpp
#include <iostream>
#include "greet/greet.h"
int main(int argc, char** argv) {
    std::cout << greet::Hello(argc > 1 ? argv[1] : "world") << "\n";
}
```

## Build it

```console
$ jolt build
succeeded greet@linux-amd64-gcc cxx.compile src/greet.cpp.o (0.2 s)
succeeded hello@linux-amd64-gcc cxx.compile main.cpp.o (0.3 s)
succeeded greet@linux-amd64-gcc cxx.archive libgreet.a (0.0 s)
succeeded hello@linux-amd64-gcc cxx.link hello (0.1 s)
build succeeded in 0.5 s
$ .jolt/out/linux-amd64-gcc/hello/bin/hello Jolt
Hello, Jolt!
```

Each line is one **job** that ran: its final state, the task instance it
belongs to (`hello@linux-amd64-gcc`), its kind (`cxx.compile`) and its
first output. Notice that `hello`'s compile ran before `greet`'s archive
was built: a compile waits only for the headers it needs, never for a
whole dependency.

Run `jolt build` again and it prints nothing: every job's artifact is
already in the cache, so nothing runs. Change `greet/src/greet.cpp` and
only its compile, the archive and the link run again.

You can name tasks, bind their parameters and pick a configuration on the
command line:

```sh
jolt build hello                       # one task (and what it requires)
jolt build greet hello                 # several tasks
jolt build hello@linux-amd64-gcc       # in a given configuration
jolt build lib:debug=true              # binding a task parameter
jolt build hello:main.cpp.o            # only the job that outputs main.cpp.o
```

## Where results go

Jolt writes its output below `.jolt/` at the workspace root:

- `.jolt/out/<config>/<task>/<artifact>/` holds the **named artifacts** of
  the tasks you asked for, for example
  `.jolt/out/linux-amd64-gcc/hello/bin/hello`. A task parameter bound to a
  value other than its default is part of the directory name:
  `lib:debug=true` lands in `.jolt/out/linux-amd64-gcc/lib+debug=true/`.
- `.jolt/log/<id>/` holds the log of each of the last 10 builds:
  `jolt.log`, with everything at the most detailed level, and one log per
  job that ran. `.jolt/log/latest` names the newest.

`.jolt/out` is emptied at the start of every build and then holds exactly
what that build asked for. Add `.jolt/` to your `.gitignore`.

## Caching in one paragraph

Every job has a **fingerprint**: a hash of everything that can influence
its result, such as its command, the contents of its input files, the
toolchain's identity and the fingerprints of the jobs it reads from. Its
artifact is stored in your local cache under that fingerprint, and the next
time a job with the same fingerprint is needed, Jolt takes the artifact
from the cache instead of running the job. The local cache is shared by
all your checkouts. See [Caching and fingerprints](caching.md).

## A tour of the commands

| Command | What it does |
| --- | --- |
| `jolt build [request...]` | Builds the requested tasks, or the task `default`. A bare `jolt` does the same when the workspace has a `default` task, and prints the help otherwise. |
| `jolt list` | Prints the name of every task in the workspace, one per line. |
| `jolt inspect <request>` | Shows a task's documentation, parameters, dependencies, rules and artifacts. `-v` adds its jobs; `-vv` adds each job's command, fingerprint and influences. |
| `jolt fmt [file...]` | Rewrites recipe files in the canonical format. `--check` only lists files that aren't. |
| `jolt clean [request...]` | Removes build results: of the requested tasks, or everything, including your local cache (it asks first). |
| `jolt lsp` | Runs the language server that the VS Code extension uses. |

For example:

```console
$ jolt list
default
greet
hello
$ jolt inspect hello
hello  (hello/jolt.build line 2)
  An executable that links the greet library.

Parameters
  none

Instance
  hello@linux-amd64-gcc

Configuration
  linux-amd64-gcc

Dependencies
  greet@linux-amd64-gcc

Rules
  cxx.executable

Artifacts
  bin
    ...
```

The comment lines directly above a `task` line are its documentation, which
`jolt inspect` and the editor show.

Recipes must be in the canonical format: a recipe that isn't fails the
build with an error naming the first line that differs. Run `jolt fmt`
before you commit, or let your editor format on save
([Editor support](editor.md)).

The [command-line reference](reference/cli.md) lists every option.

## Next steps

- [Files and syntax](language/files-and-syntax.md) starts the language
  tutorial.
- [C and C++](guide/cxx.md) covers the builtin C/C++ rules in depth.
- `examples/` in the Jolt repository holds a runnable workspace for each area,
  from C++ libraries and googletest to Go, Rust, protobuf and container
  images; its `README.md` lists them.
