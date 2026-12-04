# Builtin rules

A builtin rule declares its params by short names, such as `sources`. Its
family is the first part of its name: `cxx`, `cmake`, `meson`, `http`,
`patch`, `git`, `googletest`, `oci`, `go`, `rust`, `protobuf` or `flatbuffers`. A task sets a param in task scope by its task-scope
address `<family>.<name>` (`cxx.sources`), which every rule of the family
the task uses receives, and in a `use rule.<name> { ... }` block by its
short name (`sources`), for that rule only. The tables list both. See
[How values reach rules](../language/data-flow.md).

"Required" means the param has no default and must be set. Paths are
relative to the file that sets them.

## rule.cxx.library

Compiles each source with one `cxx.compile` job and builds a static
library with one `cxx.archive` job, or a shared library with one
`cxx.link` job. Guide: [C and C++](../guide/cxx.md).

| Param | Task-scope address | Type | Default | per_file | Meaning |
| --- | --- | --- | --- | --- | --- |
| `sources` | `cxx.sources` | `list<path>` | required | | The sources to compile. |
| `headers` | `cxx.headers` | `list<path>` | `[]` | | The task's headers: the `files` of its `headers` artifact, and candidate headers of its compiles. |
| `incpaths` | `cxx.incpaths` | `list<path>` | `[]` | yes | Include directories for this task's compiles. |
| `defines` | `cxx.defines` | `list<string>` | `[]` | yes | Definitions for this task's compiles, `NAME` or `NAME=VALUE`. |
| `cflags` | `cxx.cflags` | `list<string>` | `[]` | yes | Raw flags for C sources, passed last. |
| `flags` | `cxx.flags` | `list<string>` | `[]` | yes | Raw flags for C++ sources, passed last. |
| `language` | `cxx.language` | `string` in `c`, `c++`, `asm` | from the extension | yes | The source's language. |
| `c_std` | `cxx.c_std` | `string` in `c11`, `c17`, `c23` | `c17` | | The C standard. |
| `std` | `cxx.std` | `string` in `c++17`, `c++20`, `c++23`, `c++26` | `c++20` | | The C++ standard. |
| `optimize` | `cxx.optimize` | `string` in `none`, `debug`, `speed`, `size` | `debug` | | Optimization level. |
| `debug_info` | `cxx.debug_info` | `bool` | `true` | | Keep debug information. |
| `warnings` | `cxx.warnings` | `string` in `default`, `all`, `error` | `default` | | Warning level. |
| `shared` | `cxx.shared` | `bool` | `false` | | Build a shared library instead of a static one. |
| `visibility` | `cxx.visibility` | `string` in `default`, `hidden` | `default` | | Which symbols a shared library exports. |
| `ldflags` | `cxx.ldflags` | `list<string>` | `[]` | | Raw flags for the link of a shared library, passed last. |
| `libs` | `cxx.libs` | `list<string>` | `[]` | | Libraries to link, by `-l` name. Passed on to dependents in the `archive` or `shared` artifact. |
| `name` | `cxx.name` | `string` | the task's name | | Names the files: `lib<name>.a`, `lib<name>.so`, ... |
| `modules` | `cxx.modules` | `bool` | `false` | | C++20 named modules: each C++ source (also `.cppm`) gets a `cxx.scan` job, and its compile is ordered by what the scan finds it imports. Needs `cxx.std` = `c++20` or later and gcc or clang. |

| Artifact | Fields | Transitive | Produced by |
| --- | --- | --- | --- |
| `headers` | `files` (`list<path>`): `cxx.headers`; `incpaths` (`list<path>`); `defines` (`list<string>`). A task's `export headers` adds `incpaths` and `defines`. | yes | the task's files |
| `archive` (static) | `files`: `lib<name>.a` (`<name>.lib` with msvc); `libs`: `cxx.libs` | yes | `cxx.archive` |
| `modules` (with `cxx.modules`) | `scans` (`list<path>`): the scan results of its sources, from which Jolt knows each module's BMI; `std`: `cxx.std`; `toolchain`: the configuration's toolchain | yes | `cxx.scan` |
| `shared` (shared) | `files`: `lib<name>.so` (Linux), `lib<name>.dylib` (macOS), `<name>.dll` and `<name>.lib` (Windows); `libs`: `cxx.libs`; `runtime`: the shared libraries it needs at run time | no | `cxx.link` |

It also provides `library` as a result for the later use lines of its
task: the `files` of its `archive` artifact, or with `cxx.shared = true`
those of its `shared` artifact, a list (`lib.library[0]`), or without an
assigned result `cxx.library`. On Windows a shared library's `library` is
the DLL and its import library, `[<name>.dll, <name>.lib]`, in that order.

## rule.cxx.executable

Compiles like `rule.cxx.library` and links one executable with one
`cxx.link` job.

Params: those of `rule.cxx.library` except `cxx.shared` and
`cxx.visibility`. `cxx.ldflags` applies to the link of the executable;
`cxx.name` names it (`<name>`, or `<name>.exe` on Windows).

| Artifact | Fields | Produced by |
| --- | --- | --- |
| `bin` | `program`: the executable; `files`: the shared libraries it needs, placed beside it | `cxx.link` |

## rule.cmake

Builds and installs a CMake project. Guide:
[CMake projects](../guide/cmake.md). `cmake.opaque` chooses the jobs:

- `false` (the default): a `cmake.configure` job, a `cmake.import` job,
  one `cmake.edge` job per edge of the project's Ninja graph that the
  build needs, and a `cmake.install` job.
- `true`: one opaque `cmake` job that configures, builds and installs,
  whose parts Jolt can't see or cache.

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `opaque` | `cmake.opaque` | `bool` | `false` | One job per Ninja edge (`false`), or one opaque `cmake` job (`true`). |
| `srcdir` | `cmake.srcdir` | `path` | `"."` (the recipe's directory) | The directory with the top-level `CMakeLists.txt`: in the workspace, or in a direct dependency's artifact (`protobuf_src.download.dir`). |
| `options` | `cmake.options` | `list<string>` | `[]` | Cache entries, `NAME=VALUE` or `NAME:TYPE=VALUE`, passed last. |
| `build_type` | `cmake.build_type` | `string` in `Debug`, `Release`, `RelWithDebInfo`, `MinSizeRel` | `Release` | `CMAKE_BUILD_TYPE`. |
| `generator` | `cmake.generator` | `string` in `Ninja`, `Unix Makefiles` | `Ninja` | The CMake generator. Only with `cmake.opaque = true`: with `false`, anything but `Ninja` is an error. |
| `targets` | `cmake.targets` | `list<string>` | `[]` (the default target) | The targets to build. |
| `shared` | `cmake.shared` | `bool` | `false` | `BUILD_SHARED_LIBS`, and whether `cmake.libs` are shared libraries. |
| `libs` | `cmake.libs` | `list<string>` | `[]` | The libraries the project installs, by `-l` name. |
| `pkgconfig` | `cmake.pkgconfig` | `list<string>` | `[]` | pkg-config modules the project installs that name its libraries, in place of `cmake.libs` (see below). Not with `cmake.libs` or `cmake.shared = true`. |
| `programs` | `cmake.programs` | `list<string>` | `[]` | The programs the project installs in `bin`. |

With `cmake.opaque = true`, the `cmake` job asks for 4 CPUs
(`resources cmake { cpus = ... }` in the task changes that). With
`cmake.opaque = false`, each `cmake.edge` job runs one command.
The project's custom commands may run the host programs that the task
grants with `use host.<name>` in its use block, as
`use rule.cmake { use host.python3 }`, in either mode.

The artifacts are the same in both modes, produced by the `cmake` job or
the `cmake.install` job:

| Artifact | Fields | When |
| --- | --- | --- |
| `cmake` | `prefix`: `install/` | always; transitive |
| `headers` | `incpaths = [install/include]`, `defines = []`; a task's `export headers` adds to them | always; transitive |
| `archive` | `files`: `install/lib/lib<name>.a` for each of `cmake.libs`, in order, or, with `cmake.pkgconfig`, `jolt-pkgconfig.libs` (below); `libs = []` | `cmake.shared = false`; transitive |
| `shared` | `files`: `lib<name>.so` for each of `cmake.libs`, copied to the top of the artifact; `runtime`: those of its shared dependencies | `cmake.shared = true` |
| `bin` | `program`: `install/bin/<first of cmake.programs>`; `programs`: a map from each name to `install/bin/<name>`; `files`: each `install/bin/<name>` | `cmake.programs` isn't empty |

It also provides `install`, the job's `install/` directory, as a result:
with `r = use rule.cmake`, `r.install / "include/eigen3"` names a directory
of the installed tree ([path operator](../language/types.md#the-path-operator)).
Without an assigned result, it is `cmake.install` for the task's later use
lines.

With `cmake.pkgconfig`, the task's libraries and their link order come
from the pkg-config modules the project installs. After the install step,
the `cmake` or `cmake.install` job resolves them together as
`pkg-config --static --libs` would, with Jolt's own pkg-config: in its own
`install/lib/pkgconfig` and `install/share/pkgconfig` first, then in those
of its `rule.cmake` and `rule.meson` dependencies and the modules of its
system libraries, so that `Requires` and `Requires.private` are followed
across dependencies. Of the `-l` names it gives, in its order, a library in
the task's own `install/` is one of the task's libraries; one in a
dependency's install tree is left to that dependency's artifact; any other,
such as `pthread`, is linked by its `-l` name after them, with the task's
other link flags. The job writes the list to `jolt-pkgconfig.libs`, which
the `archive` artifact names, and a link that reads it links those
libraries in its place, expanding the file when it runs; so `jolt inspect`
shows `jolt-pkgconfig.libs` as the archive's file, not the libraries it
lists. A module it doesn't find fails the job, naming the module.
`cmake.pkgconfig` with `cmake.shared = true` is an evaluation error: set
`cmake.libs` for shared libraries.

## rule.meson

Builds and installs a Meson project. Guide:
[Meson projects](../guide/meson.md). `meson.opaque` chooses the jobs:

- `false` (the default): a `meson.configure` job, a `meson.import` job,
  one `meson.edge` job per edge of the project's Ninja graph that the
  build needs, and a `meson.install` job.
- `true`: one opaque `meson` job that configures, builds and installs.

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `opaque` | `meson.opaque` | `bool` | `false` | One job per Ninja edge (`false`), or one opaque `meson` job (`true`). |
| `srcdir` | `meson.srcdir` | `path` | `"."` (the recipe's directory) | The directory with the top-level `meson.build`: in the workspace, or in a direct dependency's artifact. |
| `options` | `meson.options` | `list<string>` | `[]` | Meson options, `NAME=VALUE`, passed as `-D<entry>`; one that names a setting of the rule replaces it. |
| `buildtype` | `meson.buildtype` | `string` in `plain`, `debug`, `debugoptimized`, `release`, `minsize` | `release` | Meson's `buildtype`. |
| `targets` | `meson.targets` | `list<string>` | `[]` (the default targets) | The targets to build. |
| `shared` | `meson.shared` | `bool` | `false` | `default_library=shared` or `static`, and whether `meson.libs` are shared libraries. |
| `libs` | `meson.libs` | `list<string>` | `[]` | The libraries the project installs, by `-l` name. |
| `pkgconfig` | `meson.pkgconfig` | `list<string>` | `[]` | pkg-config modules the project installs that name its libraries, in place of `meson.libs`, as for [rule.cmake](#rulecmake). Not with `meson.libs` or `meson.shared = true`. |
| `programs` | `meson.programs` | `list<string>` | `[]` | The programs the project installs in `bin`. |

With `meson.opaque = true`, the `meson` job asks for 4 CPUs
(`resources meson { cpus = ... }` in the task changes that).
The project's custom targets and generators may run the host programs
that the task grants with `use host.<name>` in its use block, as
`use rule.meson { use host.python3 }`.

| Artifact | Fields | When |
| --- | --- | --- |
| `meson` | `prefix`: `install/` | always; transitive |
| `headers` | `incpaths`: `install/include/`; `defines = []` | always; transitive |
| `archive` | `files`: `install/lib/lib<name>.a` for each of `meson.libs`, in order, or, with `meson.pkgconfig`, `jolt-pkgconfig.libs`, as for rule.cmake; `libs = []` | `meson.shared = false`; transitive |
| `shared` | `files`: `lib<name>.so` for each of `meson.libs`, copied to the top of the artifact; `runtime`: those of its shared dependencies | `meson.shared = true` |
| `bin` | `program`: `install/bin/<first of meson.programs>`; `programs`: a map from each name to `install/bin/<name>`; `files`: each `install/bin/<name>` | `meson.programs` isn't empty |

It also provides `install`, the job's `install/` directory, as a result:
with `r = use rule.meson`, `r.install / "include/eigen3"` names a directory
of the installed tree ([path operator](../language/types.md#the-path-operator)).
Without an assigned result, it is `meson.install` for the task's later use
lines.

## rule.http.get and rule.http.post

Download one file with one `http` job, check its SHA-256 and optionally
unpack it. Guide: [Downloads](../guide/downloads.md).

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `url` | `http.url` | `string` | required | An absolute `http://` or `https://` URL. |
| `sha256` | `http.sha256` | `string` | required | The SHA-256 of the response body, 64 lower-case hex characters. |
| `headers` | `http.headers` | `map<string, string>` | `{}` | Request headers. No credential headers. |
| `body` | `http.body` | `string` | `""` | The request body. `rule.http.post` only. |
| `redirect` | `http.redirect` | `string` in `follow`, `error` | `follow` | Follow up to 10 redirects, or fail on one. |
| `extract` | `http.extract` | `bool` | `true` | Unpack the file: a tar archive (`.tar`, `.tar.gz`, `.tgz`, `.tar.xz`, `.txz`, `.tar.bz2`, `.tbz2`, `.tbz`, `.tar.zst`, `.tzst`, `.tar.lz4`) or `.zip` into `tree/`; a single `.gz`, `.xz`, `.bz2`, `.zst` or `.lz4` file to `tree/<name without the extension>`. |
| `strip` | `http.strip` | `int` | `0` | Leading path parts to drop from each archive entry. |
| `filename` | `http.filename` | `string` | the last segment of the URL's path, without its query | The name the file is stored and recognized under. |

| Artifact | Fields | Transitive |
| --- | --- | --- |
| `download` | with `http.extract = true`: `dir = tree/`; with `false`: `dir = file/`, `file = file/<filename>` | no |

They also provide `dir` (and, with `http.extract = false`, `file`), the
same paths, as a result for the later use lines of the task
(`src = use rule.http.get { ... }`, then `srcdir = src.dir`).

## rule.patch

Copies a directory and applies patch files to the copy with one `patch`
job, which Jolt runs itself: no `patch` program is needed. Guide:
[Patching a downloaded tree](../guide/downloads.md#patching-a-downloaded-tree).

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `dir` | `patch.dir` | `path` | required | The directory to patch: a workspace directory or one of a dependency's artifact, as `zlib_src.download.dir`. It is never changed. |
| `patches` | `patch.patches` | `list<path>` | required | The patch files, applied in this order. Each must exist; the list can't be empty. |
| `strip` | `patch.strip` | `int`, at least 0 | `1` | Leading path parts dropped from each file name in a patch, as `patch -p` drops them. |

| Artifact | Fields | Transitive |
| --- | --- | --- |
| `patched` | `dir = tree/`: the patched copy | no |

It also provides `dir`, the patched copy, as a result for the later use
lines of the task (`p = use rule.patch { ... }`, then `srcdir = p.dir`).
`patch.dir` may itself be such a result, as `src.dir` of
`src = use rule.http.get`: the `patch` job then waits for the job that
writes it.

A patch file is a unified diff, as `diff -u` and `git diff` write it, of
one or more files. git's headers for a new file, a deleted file, a rename
(with or without changes) and a change of the executable flag are
applied; a binary patch, a copy, a change to a symbolic link or a
submodule, a context diff and a file that holds no diff fail the job,
naming the patch file and its line. Text before and between the files,
such as the mail of `git format-patch`, is skipped.

Each hunk applies where its context and removed lines match the file
exactly, byte for byte (a CRLF line matches only a CRLF line). If they
don't match at the line the hunk states, it applies at the nearest line
where they do, and the job prints a note:

```text
note: zlib/patches/0001-fix.patch:12: hunk #1 of zutil.c applied at an offset of 3 lines
```

There is no fuzz: a hunk that matches nowhere fails the job, naming the
patch file, the hunk's line and the file. The job also fails on a file
name that is absolute, has a `..` part or leads through a symbolic link
outside the copy, on a change to a symbolic link, a change to a file that
doesn't exist, a new file that already exists and a rename onto a file
that exists. A failed job publishes nothing.

Its fingerprint covers the content of each patch file and their order,
`patch.strip`, and the files of `patch.dir`; not the task, the
configuration or the patch files' names.

## rule.git

Check out a git repository at a pinned commit, with its submodules, with
one `git` job that runs the machine's `git`. Guide:
[Git repositories](../guide/downloads.md#git-repositories).

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `url` | `git.url` | `string` | required | The repository's absolute `https://` URL, without a user name or password. |
| `rev` | `git.rev` | `string` | required | The commit to check out, as its full id: 40 (SHA-1) or 64 (SHA-256) lower-case hex characters. Not a branch, a tag or an abbreviated id. |
| `submodules` | `git.submodules` | `bool` | `false` | Also check out the submodules, recursively, at the commits `rev` records. |
| `depth` | `git.depth` | `int` | `1` | How much history to fetch; `0` fetches all of it. Not part of the fingerprint. |
| `reference` | `git.reference` | `string` | `""` | A local repository to borrow objects from, used only if it exists (git's `--reference-if-able`). Not part of the fingerprint. |
| `lfs` | `git.lfs` | `bool` | `false` | Fetch the Git LFS objects (needs `git-lfs` on the machine). |
| `sparse` | `git.sparse` | `list<string>` | `[]` | Directories to check out instead of the whole tree; relative, without `..`. |

| Artifact | Fields | Transitive |
| --- | --- | --- |
| `git` | `dir = tree/`: the checked-out tree, without `.git` directories or files | no |

It also provides `dir`, the checked-out `tree/`, to the later use lines
of its task: the field `dir` of an assigned result (`src = use rule.git
{ ... }`, then `srcdir = src.dir`), or else `git.dir` in task scope.

## rule.googletest.run

Runs each googletest program of `program`: by default the program of
each task in the task's `requires` whose `bin` artifact has a `program`
(`rule.cxx.executable` sets it); required tasks without one, such as
libraries, aren't run. A task runs a program it builds itself by setting
`program` from the result of an earlier use line, as
`exe = use rule.cxx.executable` and
`use rule.googletest.run { program = [exe.program] }`: its jobs wait for
the link. Having no program to run, because the task requires no task
with a program and doesn't set `program`, is an error naming the task.
Guide: [googletest programs](../guide/googletest.md).

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `program` | `googletest.program` | `list<path>` | the programs of the `bin` artifacts of the task's `requires` | The programs to run. |
| `filter` | `googletest.filter` | `string` | `"*"` | `--gtest_filter`: the tests to run. |
| `repeat` | `googletest.repeat` | `int`, at least 1 | `1` | `--gtest_repeat`. |
| `shuffle` | `googletest.shuffle` | `bool` | `false` | `--gtest_shuffle`. |
| `seed` | `googletest.seed` | `int`, 0 to 99999 | `0` | `--gtest_random_seed`. |
| `brief` | `googletest.brief` | `bool` | `false` | `--gtest_brief`. |
| `disabled` | `googletest.disabled` | `bool` | `false` | `--gtest_also_run_disabled_tests`. |
| `fail_fast` | `googletest.fail_fast` | `bool` | `false` | `--gtest_fail_fast`. |
| `parallel` | `googletest.parallel` | `bool` | `false` | Each test suite in a job of its own (`true`), or each program in one job (`false`). |

With `googletest.parallel = false`, each program runs in one
`googletest.run` job. With `true`, a `googletest.list` job lists the
program's test cases (`--gtest_list_tests`, with `googletest.filter` and
`googletest.disabled`) and creates one `googletest.suite` job per test suite
with at least one listed test case, named `<task of the program> <Suite>`,
which runs the program once with `--gtest_filter` set to exactly the
suite's listed test cases (`Suite.Name`, joined with `:`); a test case
whose suite or name starts with `DISABLED_` is listed only with
`googletest.disabled = true`. A `googletest.report` job merges their
reports, with a test count equal to the number of listed test cases. `googletest.shuffle`, a
`googletest.seed` other than 0 and `googletest.fail_fast` are errors with
`googletest.parallel = true`. Each of these jobs needs 1 CPU by default
(`resources googletest.suite { ... }` in the task changes that). Every job
that runs a program (`googletest.run`, `googletest.list` and
`googletest.suite`) may use the host programs that the task grants with
`use host.<name>` in its use block, which must be defined in the task's
workspace.

The params can't be set on the command line directly: a task declares a
param of its own and forwards it, as `use rule.googletest.run { filter =
filter }`.

| Artifact | Fields | Produced by |
| --- | --- | --- |
| `report` | `files` (`list<path>`): one JUnit XML report per program, `<task of the program>.xml` | `googletest.run`, or `googletest.report` with `googletest.parallel = true` |

It also provides `report`, those report files, as a result for the later
use lines of its task.

## rule.go.executable and rule.go.test

Build a Go program and run Go tests with the configuration's go
toolchain, over the jobs `go.modules`, `go.build`, `go.test`, `go.list`
and `go.report`. Guide, with the params: [Go programs](../guide/go.md).

| Rule | Artifact | Fields | Transitive |
| --- | --- | --- | --- |
| `rule.go.executable` | `bin` | `program`: the program | no |
| `rule.go.executable`, `rule.go.test` | `modules` | `dir = modcache/`: the module cache | no |
| `rule.go.test` | `report` | `files`: `<task>.xml` | no |

`rule.go.executable` also provides `program` and `cache`, the module
cache's directory, as a result for the later use lines of the task, and
`rule.go.test` provides `cache` and `report`, the path of `<task>.xml`.
`go.module` names the module's root and takes workspace paths only: a
directory that a job produces is an error naming the rule, the param and
the line.

## rule.rust.executable and rule.rust.test

Build a Rust program and run Rust tests with the configuration's rust
toolchain, over the jobs `rust.crates`, `rust.build`, `rust.test`,
`rust.list` and `rust.report`. Guide, with the params:
[Rust programs](../guide/rust.md).

| Rule | Artifact | Fields | Transitive |
| --- | --- | --- | --- |
| `rule.rust.executable` | `bin` | `program`: the binary | no |
| `rule.rust.executable`, `rule.rust.test` | `crates` | `dir = crates/`: the crates of `Cargo.lock`, vendored | no |
| `rule.rust.test` | `report` | `files`: `<task>.xml` | no |

`rule.rust.executable` also provides `program` and `cache`, the
directory of the crates, as a result for the later use lines of the task,
and `rule.rust.test` provides `cache` and `report`, the path of
`<task>.xml`. `rust.workspace` names the Cargo workspace's root and takes
workspace paths only: a directory that a job produces is an error naming
the rule, the param and the line.

## rule.protobuf.cxx, rule.protobuf.go and rule.protobuf.rust

Generate C++, Go or Rust from `.proto` files with one `protobuf.generate` job
that runs protoc for all of `protos`; they compile nothing. A task assigns
the use to a result and passes it to a rule of the language. Guide, with
an example: [Protocol buffers](../guide/protobuf.md).

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `protos` | `protobuf.protos` | `list<path>` | required | The `.proto` files to generate code for; empty is an error naming the task. |
| `import_paths` | `protobuf.import_paths` | `list<path>` | the directories of `protos` (`p.dir`; for a `.proto` file a job produces, the directory that holds it in that job's output) | protoc's `-I` directories, to which the `incpaths` of the dependencies' `proto` artifacts are added. |
| `grpc` | `protobuf.grpc` | `bool` | `false` | Also generate gRPC services, for C++ and Go for each `.proto` file that declares a `service`. For C++ and Go, a `.proto` file a job produces is then an evaluation error naming the file and `grpc`. |
| `protoc` | `protobuf.protoc` | `tool` | `host.protoc` | The protoc that runs. |
| `grpc_cpp_plugin` | `protobuf.grpc_cpp_plugin` | `tool` | `host.grpc_cpp_plugin` | `rule.protobuf.cxx`: the gRPC plugin, run with `grpc = true`. |
| `module` | `go.module` (declared `from go.module`) | `path` | `"."`, the recipe's directory | `rule.protobuf.go`: the directory that holds `go.mod`, as for `rule.go.executable`; a directory of the workspace. |
| `package` | `protobuf.package` | `path` | required | `rule.protobuf.go`: the directory of the Go package the generated files belong to, relative to the recipe: `module` or a directory below it, else an evaluation error naming the task, the package and the module. |
| `protoc-gen-go` | `protobuf.protoc-gen-go` | `tool` | `host.protoc-gen-go` | `rule.protobuf.go`: Go's plugin. |
| `protoc-gen-go-grpc` | `protobuf.protoc-gen-go-grpc` | `tool` | `host.protoc-gen-go-grpc` | `rule.protobuf.go`: Go gRPC's plugin, run with `grpc = true`. |
| `protoc-gen-prost` | `protobuf.protoc-gen-prost` | `tool` | `host.protoc-gen-prost` | `rule.protobuf.rust`: prost's plugin. |
| `protoc-gen-tonic` | `protobuf.protoc-gen-tonic` | `tool` | `host.protoc-gen-tonic` | `rule.protobuf.rust`: tonic's gRPC plugin, run with `grpc = true`. |

| Rule | Result fields |
| --- | --- |
| `rule.protobuf.cxx` | `sources`: the `.pb.cc` (and, with gRPC, the `.grpc.pb.cc` of each `.proto` file with a service) files; `headers`: the `.pb.h` (and `.grpc.pb.h`) files; `incpaths`: their directory |
| `rule.protobuf.go` | `sources`: `<package>/<name>.pb.go` (and, with gRPC, `<name>_grpc.pb.go` for each `.proto` file with a service), by their paths below the module |
| `rule.protobuf.rust` | `dir`: the directory `rust/` of the generated `.rs` files, one per protobuf package (`<package>.rs`, and `<package>.tonic.rs` with gRPC), for `rule.rust.executable`'s and `rule.rust.test`'s `generated` |

| Artifact | Fields | Transitive |
| --- | --- | --- |
| `proto` | `files`: `protos`; `incpaths`: `import_paths` | yes, except through a private dependency |

A `.proto` file's imports resolve only against the task's own import paths
and the `incpaths` of the `proto` artifacts it sees; importing a `.proto`
file of another task that no such artifact publishes fails the job with
protoc's error naming the import.

The fingerprint of a `protobuf.generate` job covers its `.proto` files,
those of its dependencies' `proto` artifacts and those below its import
paths, which it may import, the params, and the identities of protoc and
of the plugins it runs.

## rule.flatbuffers.cxx, rule.flatbuffers.go and rule.flatbuffers.rust

Generate C++, Go or Rust from FlatBuffers schemas with one
`flatbuffers.generate` job that runs flatc for all of `schemas`; they
compile nothing. A task assigns the use to a result and passes it to a rule
of the language. Guide, with an example: [FlatBuffers](../guide/flatbuffers.md).

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `schemas` | `flatbuffers.schemas` | `list<path>` | required | The `.fbs` files to generate code for; empty is an error naming the task. |
| `include_paths` | `flatbuffers.include_paths` | `list<path>` | the directories of `schemas` (`s.dir`; for a schema a job produces, the directory that holds it in that job's output) | flatc's `-I` directories, to which the `incpaths` of the dependencies' `flatbuffers` artifacts are added. |
| `grpc` | `flatbuffers.grpc` | `bool` | `false` | Also generate gRPC services (`--grpc`; flatc writes none for Rust). For C++ and Go, a schema a job produces is then an evaluation error naming the schema and `grpc`; for Go, so is a schema whose namespace's last element isn't the Go package's name. |
| `flags` | `flatbuffers.flags` | `list<string>` | `[]` | More flatc options, after Jolt's, as `--gen-object-api`. |
| `flatc` | `flatbuffers.flatc` | `tool` | `host.flatc` | The flatc that runs. |
| `package` | `flatbuffers.package` | `path` | required | `rule.flatbuffers.go`: the directory of the Go module the generated files belong to, relative to the recipe; the generated Go, one file per schema (`--gen-onefile`), is in the package named after its last element (`--go-namespace`), which `flags` can override. |

| Rule | Result fields |
| --- | --- |
| `rule.flatbuffers.cxx` | `sources`: the `.grpc.fb.cc` files with gRPC (none without); `headers`: the `<name>_generated.h` (and `.grpc.fb.h`) files; `incpaths`: their directory |
| `rule.flatbuffers.go` | `sources`: `<package>/<name>_generated.go` (and `<service>_grpc.go` for each `rpc_service` with gRPC), by their paths below the module |
| `rule.flatbuffers.rust` | `dir`: the directory `rust/` of the generated `<name>_generated.rs` files, for `rule.rust.executable`'s and `rule.rust.test`'s `generated` |

| Artifact | Fields | Transitive |
| --- | --- | --- |
| `flatbuffers` | `files`: `schemas`; `incpaths`: `include_paths` | yes, except through a private dependency |

The fingerprint of a `flatbuffers.generate` job covers its schemas, those
of its dependencies' `flatbuffers` artifacts and the `.fbs` files below
its include paths, which they may include, the params, and the identity of
flatc.

## rule.oci.pull

Fetches an image pinned by its digest with one `oci.pull` job, which
Jolt runs itself, without a command or sandbox, and publishes it as an OCI
image archive. Guide: [Container images](../guide/containers.md).

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `image` | `oci.image` | `string` | required | The repository with its registry: `<registry>/<repository>`, such as `docker.io/library/busybox`. |
| `digest` | use block only | `string` | required | The digest of the image manifest or index: `sha256:` and 64 lower-case hex characters. |
| `name` | use block only | `string` | `""`, which is `image` | The name Dockerfiles of other tasks use in `FROM`, such as `busybox:1.36`. |
| `platform` | use block only | `string` | `""`, which is the configuration's `<os>/<arch>` | The platform picked from an index: `<os>/<arch>[/<variant>]`. |

`name`, `digest` and `platform` identify the image the use pulls, so they
come only from its own use block and their defaults: neither a task-scope
`oci.name`, `oci.digest` or `oci.platform` nor what an earlier unassigned
`rule.oci.pull` provided there reaches them.

| Artifact | Fields | Transitive |
| --- | --- | --- |
| `image` | `archive`: `[<task>.oci.tar]`; `digest`: `[<task>.digest]`, a file holding the digest of the image manifest; `name`; `platform` | no |

The fingerprint covers `image`, `digest` and `platform`, not `name`.

It also provides the image's fields as a result for the later use lines
of its task: `archive` (the path of `<task>.oci.tar`), `name`, `digest`
(the path of `<task>.digest`) and `platform`. Without an assigned result
they are `oci.archive`, `oci.name`, `oci.digest` and `oci.platform`, which
a later `rule.oci.build` receives: it gets the pulled image's platform,
while a later `rule.oci.pull` gets none of them. A later
`rule.oci.build` of the task finds the pulled image under its name in
`FROM` either way, and its job waits for the pull's. Two pulls of one task
under one name are an error naming both use lines. A task has one `image`
artifact: a second unassigned pull replaces the first's image with its
own, so the first pull's job runs only if a job that runs reads its image.

## rule.oci.build

Assembles an image from a Dockerfile, without a container runtime: one
`oci.build` job per stage the target stage needs, which Jolt runs itself.
`RUN` isn't supported. Guide: [Container images](../guide/containers.md).

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `source` | `oci.source` | `string` | `"Dockerfile"` | The Dockerfile's path, relative to the recipe, or its text if it has a newline; a workspace path only. |
| `context` | `oci.context` | `path` | `"."` | The directory `COPY` and `ADD` read; a workspace path only. |
| `buildargs` | `oci.buildargs` | `map<string, string>` | `{}` | Values of the Dockerfile's `ARG`s. |
| `labels` | `oci.labels` | `map<string, string>` | `{}` | Labels added to the image's configuration. |
| `annotations` | `oci.annotations` | `map<string, string>` | `{}` | Annotations added to the image's manifest. |
| `target` | `oci.target` | `string` | `""`, the last stage | The stage to build. |
| `platform` | `oci.platform` | `string` | `""`, which is the configuration's `<os>/<arch>` | The image's platform. |
| `tags` | `oci.tags` | `list<string>` | `[]`, which is `[<task name>]` | The image's tags; an empty list set by the task is an error. |
| `compression` | `oci.compression` | `string` in `none`, `gz`, `bz2`, `xz`, `zst`, `lz4` | `"none"` | Compresses the whole archive with gzip, bzip2, xz, zstd or lz4: `<task>.oci.tar.<compression>`. |
| `extract` | `oci.extract` | `bool` | `false` | Publish the root file system `rootfs/` instead of an archive. |

| Artifact | Fields | Transitive |
| --- | --- | --- |
| `image` | `archive`: `[<task>.oci.tar]` (or `.oci.tar.<compression>`), or with `oci.extract`, `rootfs`: `[rootfs/]`; `digest`: `[<task>.digest]`; `tags`; `platform` | no |

`FROM` names `scratch`, an earlier stage, an image of a direct
dependency (the `name` of a pulled image or a tag of a built one), or the
name of an image a `rule.oci.pull` on an earlier use line of the same
task pulls. Two direct dependencies that publish images under the same
name are an error naming the image and both tasks. A task that pulls an
image and builds one publishes the built image, whichever use line comes
first: its image artifact is the build's, without a `name`. `context` and
`source` take workspace paths only: a path that a job produces is an
error naming the rule, the param and the line.

## rule.oci.push

Uploads each image archive of `archive`, by default those of the `image`
artifacts of the task's `requires`, with one `oci.push` job per image,
which Jolt runs itself. A task pushes an image it builds itself by setting
`archive` from the result of an earlier use line, as
`img = use rule.oci.build` and `use rule.oci.push { archive = [img.archive] }`:
the push job waits for the build. After an unassigned `rule.oci.pull` or
`rule.oci.build` of the same task, which provides `oci.archive`, `archive`
defaults to the task's own image instead, the one its `image` artifact
holds, and doesn't receive that `oci.archive`. A push job is never looked
up in a cache and publishes nothing: it runs in every build that requests
the task. Having no image to push, because the task requires no task with
an image artifact, doesn't set `archive` and pulls or builds no image of
its own before the push, is an error naming the task. Guide:
[Container images](../guide/containers.md).

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `refs` | `oci.refs` | `list<string>` | `[]`, which is the tags of each image | The references to push to: `<registry>/<repository>:<tag>`. |
| `archive` | `oci.archive` | `list<path>` | the task's own image after an unassigned pull or build of the task; otherwise the archives of the `image` artifacts of the task's `requires` | The OCI image archives to push. |

Credentials come from the registry's `auths` entry (`auth` or
`identitytoken`) in `$DOCKER_CONFIG/config.json`, or else
`~/.docker/config.json`; credential helpers aren't run. It exports no
artifact.

## Builtin host programs

| Name | Definition |
| --- | --- |
| `cmake` | `host cmake { dirs = ["../share/cmake-*"] }` |
| `ninja` | `host ninja` |
| `make` | `host make` |
| `meson` | `host meson { dirs = ["../lib/python*"] }`; its jobs may also read and run the interpreter its `#!` line names, with that interpreter's `lib/<name>*` directories |
| `protoc` | `host protoc { dirs = ["../include"] }`, with the well-known types |
| `grpc_cpp_plugin` | `host grpc_cpp_plugin` |
| `protoc-gen-go` | `host protoc-gen-go` |
| `protoc-gen-go-grpc` | `host protoc-gen-go-grpc` |

## Artifacts any task can export

Besides adding to its rules' artifacts, a task can export these, which
Jolt gives a meaning:

| Artifact | Fields | See |
| --- | --- | --- |
| `bin` | `program` (one file), `programs` (a map from name to one file), `files` | [Tools](../rules/tools-and-hosts.md#tools) |
| `toolchain` | `kind` (`gcc`, `clang`, `msvc`); gcc and clang: `cc`, `cxx`, `ar`, optional `sysroot`; msvc: `cl`, `link`, `lib`, `incpaths`, `libpaths` | [A toolchain from a task](../guide/configurations.md#a-toolchain-from-a-task) |
| `env` | `NAME = "value"` and `LIST += [...]` entries | [Environment variables from a task](../guide/configurations.md#environment-variables-from-a-task) |
