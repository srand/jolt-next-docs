# CMake projects

Third-party code often comes with a CMake build. Jolt builds it with the
builtin rule `rule.cmake`, and C/C++ tasks then use what it installs like
any library. Its param `cmake.opaque` chooses how the project is built:

- **`cmake.opaque = false`**, the default, configures the project with
  Ninja, reads the Ninja graph, and runs **one job per edge** of it, each
  cached and scheduled on its own. A change rebuilds only what it affects,
  and a remote build spreads the project over the cluster.
- **`cmake.opaque = true`** configures, builds and installs the project
  in **one opaque job**: Jolt can't see or cache its parts. Use it for a project whose build doesn't import, such as
  one with custom commands that run programs Jolt can't provide, or that
  needs the `Unix Makefiles` generator.

Both modes build with the configuration's toolchain (not msvc, which is an
error), run in the sandbox, and export the same artifacts. All params
start with `cmake.`; see the
[reference](../reference/builtin-rules.md#rulecmake).

## Building a project

```jolt
task zlib {
  use rule.cmake
  cmake.srcdir  = "src"
  cmake.options = ["ZLIB_BUILD_EXAMPLES=OFF"]
  cmake.libs    = ["z"]
}

task app {
  use rule.cxx.executable
  requires    = [zlib]
  cxx.sources = ["main.c"]
}
```

`zlib` builds and installs the project in `src/`. `app` compiles with
`-I` for the installed `include/` and links the installed `libz.a`, as it
would a `rule.cxx.library` task.

- **`cmake.srcdir`** is the directory with the top-level `CMakeLists.txt`,
  in the workspace (default: the recipe's directory) or in a direct
  dependency's artifact, such as a download:
  `cmake.srcdir = protobuf_src.download.dir`. Every file below a workspace
  `srcdir` is an input, so a change to one of them can rebuild the
  project, and a change outside it doesn't.
- **`cmake.libs`** names the libraries the project installs, as `-l` takes
  them. They become the `archive` artifact
  (`install/lib/lib<name>.a`), or with `cmake.shared = true` the `shared`
  artifact. A library listed here that the install doesn't produce fails
  the build, naming the missing file.
- **`cmake.pkgconfig`**, in place of `cmake.libs`, names pkg-config modules
  the project installs; the task's libraries and their link order come
  from them (see [Libraries from pkg-config modules](#libraries-from-pkg-config-modules)).
- **`cmake.programs`** names programs the project installs in `bin`. They
  become a `bin` artifact, so the task can be a
  [tool](../rules/tools-and-hosts.md#tools): `${protoc}` runs
  `install/bin/protoc`. A program installed as a link, as a target with
  `VERSION` installs `protoc` as a link to `protoc-3.21.12.0`, is staged
  with what it names.
- **`cmake.options`** are cache entries, `NAME=VALUE` or
  `NAME:TYPE=VALUE`, passed after the rule's own entries so they can
  override them.
- `cmake.build_type` (default `Release`), `cmake.targets` (default: the
  project's default target) and `cmake.shared` (`BUILD_SHARED_LIBS`)
  complete the settings.

Configure passes these cache entries, in order: `CMAKE_BUILD_TYPE`;
`CMAKE_INSTALL_PREFIX=/install`; `CMAKE_INSTALL_LIBDIR=lib`;
`BUILD_SHARED_LIBS`; the toolchain's C and C++ compilers and archiver;
`CMAKE_SYSROOT` if the toolchain has a sysroot; `CMAKE_PREFIX_PATH`; the
generator's program; deterministic archive commands;
`CMAKE_PLATFORM_NO_VERSIONED_SONAME=ON`; and then your `cmake.options`.

A project whose `CMakeLists.txt` isn't at the top of a download names its
directory with the [path operator](../language/types.md#the-path-operator):
`cmake.srcdir = blake3_src.download.dir / "c"`.

### Directories of the install tree

`rule.cmake` provides `install`, the job's `install/` directory, as a
[result](../language/data-flow.md). With the path operator, a task reaches
any directory of its installed tree, for example an include directory that
isn't `install/include` itself:

```jolt
task eigen {
  r = use rule.cmake
  export headers { incpaths = [r.install / "include/eigen3"] }
}

task app {
  use rule.cxx.executable
  requires    = [eigen]
  cxx.sources = ["main.cpp"]
}
```

`app` compiles with `-I` for eigen's staged `install/include/eigen3`, so
`#include <Eigen/Dense>` finds `install/include/eigen3/Eigen/Dense`. The
path is a path into eigen's own artifact, not one relative to its recipe.
Without an assigned result, `install` is provided into the family as
`cmake.install`, for the task's later use lines.

## One job per edge (the default)

A build of `zlib` above runs:

- a **`cmake.configure`** job, which writes `build.ninja`, at fixed paths
  that are the same on every machine;
- a **`cmake.import`** job, which reads `build.ninja` and creates one
  `cmake.edge` job per edge that the targets (or `all`) and the install
  need. It runs no command;
- one **`cmake.edge`** job per edge, such as `adler32.c.o` and `libz.a`,
  each running the edge's command with `/bin/sh -c`. The edge that makes a
  target's versioned links (`cmake -E cmake_symlink_library` or
  `cmake_symlink_executable`, for a target with `VERSION` or `SOVERSION`:
  `libz.so` and `libz.so.1` to `libz.so.1.3.1`) runs in the job that links
  the target, after its command, so that the links and their target are in
  one artifact;
- a **`cmake.install`** job, which installs what the edges built into
  `install/`.

What reruns after a change:

- A changed source reruns only the edges that compile it and link or
  archive its object, and the install.
- A changed header reruns only the compiles that read it: edges with a
  depfile are fingerprinted by the headers they actually read, like
  `cxx.compile` jobs.
- Configuring again, for example after a new `cmake.options` entry that no
  command uses, reruns the configure job but no edge: unchanged edges keep
  their fingerprints and hit the cache.

The project is always generated for Ninja: setting `cmake.generator` to
anything but `Ninja` is an error that names the task, the param and where
it is set, and asks for `cmake.opaque = true`.

### Limits

The import job fails, naming the edge and the problem, for an edge that
names an absolute path outside the source and build directories, the
dependencies' installed trees, the toolchain and its host programs (such
as `/opt/tools/data.txt`); an edge
with an output outside the build directory; an edge with `dyndep`, which
isn't supported yet (C++20 modules use it); and a `build.ninja` it can't
parse. Phony edges aren't jobs, and CMake's rerun edge isn't imported.

## One job: cmake.opaque = true

```jolt
task zlib {
  use rule.cmake
  cmake.opaque  = true
  cmake.srcdir  = "src"
  cmake.options = ["ZLIB_BUILD_EXAMPLES=OFF"]
  cmake.libs    = ["z"]
}
```

`zlib` now has one `cmake` job, whose command has three steps:

1. **Configure**: `cmake` with a fresh build directory in the job's temp
   directory, the generator, and the cache entries above, with compiler
   flags that hold the prefix maps that make builds identical on every
   machine.
2. **Build**: `cmake --build` with as many parallel jobs as CPUs the job
   was given. The job asks for 4; give it more with
   `resources cmake { cpus = 8 }`, which doesn't change its fingerprint.
3. **Install**: `cmake --install` into `install/` in the job's output
   directory. `install/` is the job's artifact; the build directory isn't.

There are no incremental builds: every run starts from an empty build
directory, and a change to any file below `srcdir` rebuilds the whole
project. A failing step fails the job, naming the step, with CMake's
output shown.

`cmake.generator` chooses `Ninja` (the default) or `Unix Makefiles`; the
job needs `ninja` or `make` on the machine accordingly.

## Dependencies between CMake projects

When a `rule.cmake` task requires another, `CMAKE_PREFIX_PATH` lists the
installed trees of its dependencies, so `find_package` finds them:

```jolt
task png {
  use rule.cmake
  requires     = [zlib]
  cmake.srcdir = "src"
  cmake.libs   = ["png"]
}
```

If the project calls `find_package(ZLIB CONFIG REQUIRED)`, it finds the
package `zlib` installed. Configure waits for its dependencies' `cmake`
artifacts, and nothing else of theirs. The `cmake` artifact is transitive,
like `headers` and `archive`: if `png` requires a task that requires
`zlib`, `CMAKE_PREFIX_PATH` lists `zlib`'s installed tree too, unless that
task requires `zlib` privately (see
[Artifacts](../language/artifacts.md)).

With one job per edge, the configure job sees its dependencies' installed
trees at fixed paths, the same on every machine
(`/jolt/deps/<config>/<task>/cmake/install/`). An `-I` or `-L` into one of
them in an edge, as `find_package` gives, makes that edge read the
dependency's artifact: the edge job waits for the job that installs it,
and its fingerprint covers that job's fingerprint rather than where a
machine staged it, so the edge hits the cache on every machine.

### pkg-config

`pkg_check_modules(ZLIB REQUIRED zlib)` finds the pkg-config files that the
task's `rule.cmake` and `rule.meson` dependencies installed, through Jolt's
own pkg-config, which every job that runs the project's commands (the
opaque job, the configure job and the imported jobs) finds first on its
`PATH`; the machine's `pkg-config` is never run and needn't be installed.
`ZLIB_INCLUDE_DIRS` then names the staged dependency's `install/include`
(`/jolt/deps/<config>/zlib/cmake/install/include` with one job per edge).
It searches the dependencies' files, in dependency order, then the modules
of the [system libraries](system-libraries.md#libraries-described-by-pkg-config)
the task requires, and nothing of the machine. See
[Meson projects](meson.md#pkg-config) for how it relocates `prefix`,
resolves `Requires` and which options it answers.

### Libraries from pkg-config modules

A project such as abseil installs dozens of static libraries whose link
order only its pkg-config modules know. Instead of listing them in
`cmake.libs`, name the modules the task's users need:

```jolt
task abseil {
  use rule.cmake {
    pkgconfig = ["absl_log", "absl_strings"]
  }
}

task protobuf.lib {
  requires = [abseil]
  use rule.cmake {
    pkgconfig = ["protobuf"]
  }
}
```

After the install step, Jolt's pkg-config resolves the modules together,
as `pkg-config --static --libs absl_log absl_strings` would: in the
task's own `install/lib/pkgconfig` and `install/share/pkgconfig` first,
then in its dependencies' install trees and the modules of its system
libraries, so that `Requires` and `Requires.private` are followed across
tasks. Of the libraries it names, in its order:

- one the task installed is one of the task's libraries;
- one in a dependency's install tree, such as the absl libraries that
  `protobuf.pc` requires, is left to that dependency, whose own artifact
  links it;
- any other, such as `pthread`, is linked by its `-l` name after the
  task's libraries, with the modules' other link flags.

A task that requires `protobuf.lib` and links statically links
`libprotobuf.a`, then abseil's libraries in pkg-config's order, then
`-lpthread`. A module that isn't installed fails the `cmake.install` job
(or the `cmake` job), naming the module. `cmake.pkgconfig` can't be set
together with `cmake.libs`, nor with `cmake.shared = true`: a task's shared
libraries can't be taken from its modules, and such a task sets
`cmake.libs` instead. Either is an evaluation error naming the task and
both params.

The job writes the libraries it resolved to `jolt-pkgconfig.libs` at the
top of its output, and the `archive` artifact names that file in place of
the archives; a link that reads the artifact expands it, when it runs,
into the libraries it lists, in their order. So `jolt inspect abseil`
shows `jolt-pkgconfig.libs` as the archive artifact's file, not the
libraries.

## Custom commands

Commands run in the sandbox with the toolchain, `cmake`, the generator's
program (`ninja`, or `make`) and `/bin/sh`. A custom command that runs
another program needs the task to grant it with `use host.<name>` in its
use block, by the name of a host program defined in the workspace, in
either mode:

```jolt
task mini {
  use rule.cmake { use host.python3 }
  cmake.srcdir = "src"
  cmake.libs   = ["mini"]
}
```

Without it, the job that runs the command fails with the sandbox's error.

## What CMake projects may do

Every job runs in the sandbox like any job:

- `cmake`, `ninja` and `make` are builtin
  [host programs](../rules/tools-and-hosts.md#host-programs) and must be
  on the machine's `PATH` when a job needs them. Jobs may also run
  `/bin/sh`. Their executables are part of the fingerprint.
- A project that downloads during configure or build (`FetchContent`,
  `ExternalProject`) fails, naming the host it tried to reach. Download
  the sources with [rule.http.get](downloads.md) and build them from
  there, or grant the rule's jobs the network with
  `use rule.cmake { use caps.network }`
  ([capabilities](../rules/writing-rules.md#capabilities)).
- A project that writes into its source directory fails, naming the path.
- A project may find libraries in the toolchain's default library
  directories; only the [system libraries](system-libraries.md) the task
  requires count in its fingerprint.
- Cross-compiling settings such as `CMAKE_SYSTEM_NAME` aren't derived from
  the configuration; pass them in `cmake.options`.

## Which mode to use

| | `cmake.opaque = false` (default) | `cmake.opaque = true` |
| --- | --- | --- |
| Jobs | Configure, import, one per edge, install | One |
| A one-file change | Recompiles that file, relinks, reinstalls | Rebuilds the whole project |
| Generators | Ninja | Ninja or Unix Makefiles |
| Resources | One command per edge job | `resources cmake { cpus = ... }`, 4 CPUs by default |
| Good for | Most projects, and large projects you work on | Projects whose Ninja graph doesn't import |

Example: `examples/cmake-meson` in the Jolt repository builds a small CMake project and uses it from a C++ program.

Next: [Meson projects](meson.md).
