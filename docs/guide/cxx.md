# C and C++

Jolt's builtin C/C++ rules are `rule.cxx.library`, for static and shared
libraries, and `rule.cxx.executable`, for programs. They compile each
source with one `cxx.compile` job, so compiles run in parallel across
tasks and each object is cached on its own. All their params start with
`cxx.`; the [reference](../reference/builtin-rules.md#rulecxxlibrary)
lists every one with its type and default.

Example: `examples/cxx` in the Jolt repository builds a shared library with a private dependency, its tests and a program.

## A static library

```jolt
task net {
  use rule.cxx.library
  cxx.sources = glob("src/*.cpp")
  cxx.headers = glob("include/**/*.h")
  export headers {
    incpaths = ["include"]
    defines  = ["NET_API=1"]
  }
}
```

This builds `libnet.a` (`net.lib` with msvc) in the task's `archive`
artifact. `cxx.name` names the files apart from the task:
`cxx.name = "jolt"` in a task `jolt.lib` builds `libjolt.a`.

- **Headers.** `cxx.headers` lists the library's headers. They become the
  `files` of its `headers` artifact, and they are the candidate headers
  that decide which compiles rerun when a header changes (see
  [Caching](../caching.md#headers)). List every header your sources or
  your dependents include.
- **Include paths and defines for dependents.** `export headers` adds
  include directories and defines to the `headers` artifact. Every task
  that requires `net`, directly or through other tasks, compiles with them.
  `net`'s own compiles get the exported include directories but not the
  exported defines: a define the library itself needs goes in
  `cxx.defines` too.
- **Include paths and defines for this task only.** `cxx.incpaths` and
  `cxx.defines` apply to the task's own compiles and aren't passed on.

Each compile gets, in this order: the task's `cxx.incpaths`, the include
paths of its own `headers` export, and those of its dependencies' `headers`
artifacts in dependency order; and the task's `cxx.defines` followed by
the defines of its dependencies' `headers`.

## An executable

```jolt
task app {
  use rule.cxx.executable
  requires    = [net]
  cxx.sources = ["main.cpp"]
  cxx.libs    = ["m"]
}
```

This links `app` (`app.exe` on Windows) into the task's `bin` artifact,
whose `program` is the executable, so the task can also be used as a
[tool](../rules/tools-and-hosts.md#tools). After `jolt build app`, run it
from `.jolt/out/<config>/app/bin/app`.

The link uses, in this order:

1. the task's objects;
2. the archives of its dependencies, in dependency order, which is the
   order that resolves static libraries: a library before the libraries it
   requires;
3. the shared libraries of its dependencies;
4. the `cxx.libs` of the task and of its dependencies, each named once,
   in first-seen order;
5. the task's `cxx.ldflags`.

For `app` requiring `util`, which requires `base` and sets
`cxx.libs = ["pthread"]`, the link is `main.cpp.o libutil.a libbase.a
-lpthread`.

`rule.cxx.executable` has the params of `rule.cxx.library` except
`cxx.shared` and `cxx.visibility`.

## A shared library

```jolt
task util {
  use rule.cxx.library
  requires       = [base]
  cxx.sources    = glob("src/*.cpp")
  cxx.headers    = glob("include/**/*.h")
  cxx.shared     = true
  cxx.visibility = "hidden"
  export headers { incpaths = ["include"] }
}
```

With `cxx.shared = true` the library is linked by one `cxx.link` job into
the `shared` artifact: `libutil.so` on Linux, `libutil.dylib` on macOS,
`util.dll` and its import library `util.lib` on Windows. Every compile is
position-independent.

- **Exports.** With `cxx.visibility = "default"` every global symbol is
  exported, on Windows too. With `"hidden"`, only symbols your code marks
  for export are.
- **Names.** The soname is `libutil.so` on Linux; the install name is
  `@rpath/libutil.dylib` on macOS.
- **Linking.** A shared library is linked with the archives and shared
  libraries of its dependencies, its `cxx.libs` and its `cxx.ldflags`. The
  archives it absorbs are not passed on: a task that requires `util` sees
  its `shared` artifact, not the archive of `base`.
- **Runtime.** Its `shared` artifact's `runtime` field lists the shared
  libraries it needs at run time, those of its own shared dependencies.

### Shared libraries beside executables

An executable's `bin` artifact holds the executable together with every
shared library it needs, directly or through other shared libraries,
placed beside it. On Linux it is linked with the rpath `$ORIGIN`, and on
macOS with `@loader_path`; on Windows, DLLs beside the `.exe` are found
anyway. So `.jolt/out/<config>/app/bin/app`, or a copy staged in a job's
sandbox as a tool, runs without `LD_LIBRARY_PATH` or any other setting.

## Sources and languages

A source's language follows its extension: `.c` is C; `.cc`, `.cpp`,
`.cxx` and `.c++` are C++; `.S` and `.s` are assembly. Any other extension
is an error naming the file, unless a file block sets `cxx.language`:

```jolt
task lib {
  use rule.cxx.library
  cxx.sources = glob("src/*.c") + ["src/table.inc"]
  cxx.c_std   = "c11"
  file "src/table.inc" { cxx.language = "c++" }
}
```

C sources get `cxx.c_std` and `cxx.cflags`; C++ sources get `cxx.std` and
`cxx.flags`; assembly gets neither. Every compile gets the task's
`cxx.optimize`, `cxx.debug_info` and `cxx.warnings`. Assembly with msvc is
an error. See [Per-file values](../language/file-blocks.md) for setting
defines, include paths and flags for some files only.

## What the settings become

The rules translate toolchain-neutral settings into each toolchain's
arguments:

| Setting | gcc and clang | msvc |
| --- | --- | --- |
| `cxx.std = "c++20"` | `-std=c++20` | `/std:c++20` (`/std:c++latest` for c++23 and c++26) |
| `cxx.c_std = "c17"` | `-std=c17` | `/std:c17` (c23 is an error) |
| `cxx.optimize`: none, debug, speed, size | `-O0`, `-Og`, `-O2`, `-Os` | `/Od`, `/Od`, `/O2`, `/O1` |
| `cxx.debug_info = true` | `-g` | `/Z7`, and `/DEBUG` at link |
| `cxx.warnings`: default, all, error | nothing, `-Wall -Wextra`, `-Wall -Wextra -Werror` | nothing, `/W4`, `/W4 /WX` |
| shared library | `-fPIC` (Linux) | |
| `cxx.visibility = "hidden"` | `-fvisibility=hidden` | |
| `cxx.defines` | `-D<value>` | `/D<value>` |
| include paths | `-I<path>` | `/I<path>` |
| `cxx.libs` | `-l<name>` | `<name>.lib` |

A compile's arguments come in this order: language and standard, optimize,
debug info, warnings, PIC and visibility, defines, include paths, and the
raw `cxx.flags` (or `cxx.cflags`) last, so that a raw flag can override
the rest: `cxx.flags = ["-O3"]` wins over the `-O2` of `"speed"`.
`cxx.ldflags` are passed last at link.

The compiler is `gcc` for C and `g++` for C++ with gcc, `clang` and
`clang++` with clang, and `cl.exe` with msvc. A link uses the C++ driver if
any of its objects is C++. Archives are built in deterministic mode, and
the same inputs and toolchain give byte-identical objects, archives and
programs on any machine.

`jolt inspect -vv <task>` shows each job's exact command.

## What waits for what

A compile waits only for the `headers` artifacts of the task's
dependencies, and a link only for their `archive` and `shared` artifacts.
In a clean build of `app` requiring `util`, the compile of `main.cpp`
starts while `util` is still compiling; only the link waits for
`libutil.a`.

## C++20 modules

With `cxx.modules = true`, a task's sources can be C++20 named modules:
interface units (`export module net;`, usually `.cppm`), partitions and
implementation units. You don't list which source provides or imports which
module:

```
task net {
  use rule.cxx.library
  cxx.modules = true
  cxx.sources = ["net.cppm", "socket.cpp", "util.cpp"]
}
```

Jolt scans each C++ source with the compiler's dependency scanner (one
`cxx.scan` job each, cached like any job), then compiles each source after
the compiles of the modules it imports, and of nothing else; a task that
requires `net` and imports it waits for the compile of `net.cppm`, not for
`libnet.a`. Modules need `cxx.std` = `c++20` or later and gcc 14 or later,
or clang 17 or later with `clang-scan-deps` beside `clang++`. Header units
(`import <vector>;`) and `import std;` aren't supported yet.

See also: [System libraries](system-libraries.md),
[Configurations and toolchains](configurations.md),
[Common recipes](recipes.md).
