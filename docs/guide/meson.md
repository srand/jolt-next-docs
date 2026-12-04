# Meson projects

Third-party code such as libdrm, pixman or GLib comes with a Meson build.
Jolt builds it with the builtin rule `rule.meson`, and C/C++ tasks then use
what it installs like any library. Like [rule.cmake](cmake.md), its param
`meson.opaque` chooses how the project is built:

- **`meson.opaque = false`**, the default, configures the project, reads
  the Ninja graph Meson writes, and runs **one job per edge** of it, each
  cached and scheduled on its own.
- **`meson.opaque = true`** configures, builds and installs the project in
  **one opaque job**, whose parts Jolt can't see or cache.

Both modes build with the configuration's toolchain, run in the sandbox
and export the same artifacts. msvc toolchains, and configurations that
cross-compile (whose `os` or `arch` differs from their execution
platform's), are an evaluation error. All params start with `meson.`; see
the [reference](../reference/builtin-rules.md#rulemeson).

## Building a project

```jolt
task pix {
  use rule.meson {
    use host.rm  # see "What Meson projects may do"
    srcdir   = "src"
    libs     = ["pix"]
    programs = ["pixtool"]
  }
}

task app {
  use rule.cxx.executable
  requires    = [pix]
  cxx.sources = ["main.cpp"]
}
```

`pix` builds and installs the project in `src/`. `app` compiles against the
installed `include/` and links the installed `libpix.a`, as it would a
`rule.cxx.library` task.

- **`srcdir`** is the directory with the top-level `meson.build`, in the
  workspace (default: the recipe's directory) or in a direct dependency's
  artifact, such as a [download](downloads.md). Every file below a
  workspace `srcdir` is an input. A `srcdir` without a `meson.build` is an
  error.
- **`libs`** names the libraries the project installs, as `-l` takes them:
  the `archive` artifact (`install/lib/lib<name>.a`), or with
  `shared = true` the `shared` artifact, `lib<name>.so` copied beside the
  executables that link it. A library listed here that the install doesn't
  produce fails the build, naming the missing file.
- **`pkgconfig`**, in place of `libs`, names pkg-config modules the project
  installs; the task's libraries and their link order come from them, as
  for [CMake projects](cmake.md#libraries-from-pkg-config-modules):
  `use rule.meson { pkgconfig = ["glib-2.0"] }`. Setting it together with
  `libs`, or with `shared = true`, is an evaluation error naming the task
  and both params (`meson.pkgconfig` and `meson.shared`): shared libraries
  aren't taken from modules. `jolt inspect` shows the file
  `jolt-pkgconfig.libs` as the `archive` artifact's file, which a link
  expands into the libraries it lists when it runs.
- **`programs`** names programs the project installs in `bin`. They become
  a `bin` artifact, so the task can be a
  [tool](../rules/tools-and-hosts.md#tools).
- **`options`** are Meson options, `NAME=VALUE`, passed as `-D<entry>`.
- **`use host.<name>`** grants a host program that the project's custom
  targets and generators may run, such as `python3`.
- `buildtype` (default `release`), `targets` (default: the project's
  default targets) and `shared` (`default_library=shared` or `static`)
  complete the settings.

Configure passes, in order: `buildtype`; `prefix=/install`; `libdir=lib`;
`default_library`; `wrap_mode=nodownload`; a native file with the
toolchain's C and C++ compilers and archiver, and its sysroot if it has
one; `cmake_prefix_path`; with `meson.opaque = true`, `c_args` and
`cpp_args` with the prefix maps that make builds identical on every
machine; and then your `options`. An entry of `options` for one of these
settings, such as `buildtype=debug`, replaces the rule's value instead of
adding to it, since Meson rejects an option given twice.

### Directories of the install tree

`rule.meson` provides `install`, the job's `install/` directory, as a
[result](../language/data-flow.md). With the
[path operator](../language/types.md#the-path-operator), a task reaches any
directory of its installed tree:

```jolt
task eigen {
  r = use rule.meson
  export headers { incpaths = [r.install / "include/eigen3"] }
}
```

A task that requires `eigen` compiles with `-I` for eigen's staged
`install/include/eigen3`, so `#include <Eigen/Dense>` finds
`install/include/eigen3/Eigen/Dense`. Without an assigned result,
`install` is provided into the family as `meson.install`, for the task's
later use lines.

## One job per edge (the default)

A build of `pix` runs a **`meson.configure`** job, which writes
`build.ninja` at fixed paths that are the same on every machine; a
**`meson.import`** job, which reads it and creates one `meson.edge` job
per edge that the targets and the install need; one **`meson.edge`** job
per edge, such as `libpix.a.p/a.c.o` and `libpix.a`; and a
**`meson.install`** job, which runs `meson install` on what they built.
Edges that run `meson --internal`, as for a shared library's symbols, run
the `meson` of the machine that runs the job. `meson setup` writes a shared
library's versioned names, for `version` or `soversion` (`libfoo.so` and
`libfoo.so.1` to `libfoo.so.1.2.3`), as links in the build directory before
the library exists; they aren't part of the configure job's artifact, which
only records them, and the job that links the library makes them after its
command, so that the links and the library are in one artifact.

A changed source reruns only the edges that compile and link it; a changed
header only the compiles that read it. The import job fails, naming the
edge, for an edge that names an absolute path outside the source and build
directories, the dependencies' installed trees, the toolchain, `meson`
and the host programs; for an edge with `dyndep`; and for a `build.ninja`
it can't parse. Meson's regenerate edge isn't imported.

## One job: meson.opaque = true

The `meson` job runs `meson setup`, `meson compile` with as many parallel
jobs as CPUs it was given (4 unless `resources meson { cpus = ... }` says
otherwise), and `meson install` into `install/`. Every run starts from an
empty build directory. A failing step fails the job, naming the step.

## Dependencies

`cmake_prefix_path` lists the installed trees of the task's `rule.cmake`
and `rule.meson` dependencies, so that `dependency('ZLIB', method :
'cmake')` finds the CMake packages they installed. Meson's `cmake` method
runs `cmake`, which the task then grants with `use host.cmake`:

```jolt
task pix {
  requires = [zlib]
  use rule.meson {
    use host.cmake
    use host.rm
    srcdir = "src"
    libs   = ["pix"]
  }
}
```

The configure job sees those trees at fixed paths, and an edge that
compiles with their headers or links their libraries reads them from the
dependency's artifact, so it hits the cache on every machine.

### pkg-config

`dependency('zlib')` finds the pkg-config files that the task's
`rule.cmake` and `rule.meson` dependencies installed (in
`install/lib/pkgconfig` and `install/share/pkgconfig`), through Jolt's own
pkg-config: every job that runs the project's commands (the opaque job,
the configure job and the imported jobs) finds a `pkg-config` that Jolt
provides first on its `PATH`, so the machine's `pkg-config` or `pkgconf` is
never run and needn't be installed.

```jolt
task pix {
  requires = [zlib]
  use rule.meson {
    use host.rm
    srcdir = "src"
    libs   = ["pix"]
  }
}
```

```meson
zdep = dependency('zlib', version : '>= 1.2')
```

- **Relocated.** In a dependency's `.pc` file, `prefix` is where the job
  sees that dependency's `install/`, whatever the file says, as
  `pkg-config --define-prefix` gives it; `includedir`, `libdir` and other
  variables that start with the prefix follow. So `--cflags` names the
  staged dependency's `include/`, at the fixed path
  `/jolt/deps/<config>/<task>/<artifact>/install/include` with one job per
  edge, and an edge that compiles with it reads the dependency's artifact.
- **Only the dependencies.** It searches the dependencies' `.pc` files in
  dependency order, then the modules of the
  [system libraries](system-libraries.md#libraries-described-by-pkg-config)
  the task requires, and nothing else: not the machine's `.pc` files, and
  not `PKG_CONFIG_PATH`. A module it doesn't find gives pkg-config's
  message "Package png was not found in the pkg-config search path", and
  Meson's own fallback or error applies.
- **Requires.** `Requires`, and with `--static` `Requires.private`, are
  resolved through the same search path, transitively.
- **Options.** It answers `--exists`, `--modversion`, `--cflags`,
  `--cflags-only-I`, `--cflags-only-other`, `--libs`, `--libs-only-l`,
  `--libs-only-L`, `--libs-only-other`, `--static`, `--variable=<name>`,
  `--print-errors`, `--short-errors`, `--atleast-pkgconfig-version`,
  `--atleast-version`, `--exact-version` and `--max-version`, with modules
  given as names or with a version constraint such as `"zlib >= 1.2"`. Any
  other option fails with a message naming it.

> TODO(docs): it also answers `--version`, which Meson and CMake run to
> detect pkg-config and which PKGCONFIG-001 doesn't list yet.

Subprojects whose sources are in `srcdir/subprojects` are built; one that
Meson would have to download fails configure with Meson's message (Jolt
passes `wrap_mode=nodownload`). Download its sources with
[rule.http.get](downloads.md) instead.

## What Meson projects may do

- `meson` and `ninja` are builtin
  [host programs](../rules/tools-and-hosts.md#host-programs). A `meson`
  that is a Python script runs with the interpreter its `#!` line names,
  which jobs may read and run with its library directories; its
  executable is part of the fingerprint like the host programs'. Jobs may
  also run `/bin/sh`.
- A project that writes into its source directory, or reaches the network,
  fails, naming the path or the host.
- Meson's rule for static libraries runs `rm -f` before `ar`, and `rm` is
  none of the programs above: a project that builds static libraries needs
  a host program `rm` defined in the workspace (`host rm`) and granted
  with `use host.rm` in the task's use block.

Example: `examples/cmake-meson` in the Jolt repository builds a small Meson project and uses it from a C++ program.

Next: [Downloads](downloads.md).
