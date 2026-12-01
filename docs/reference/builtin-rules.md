# Builtin rules

A builtin rule declares its params by short names, such as `sources`. Its
family is the first part of its name: `cxx`, `cmake`, `meson`, `http`,
`patch`, `git`, `googletest` or `oci`. A task sets a param in task scope by its task-scope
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
| `archive` | `files`: `install/lib/lib<name>.a` for each of `cmake.libs`, in order; `libs = []` | `cmake.shared = false`; transitive |
| `shared` | `files`: `lib<name>.so` for each of `cmake.libs`, copied to the top of the artifact; `runtime`: those of its shared dependencies | `cmake.shared = true` |
| `bin` | `program`: `install/bin/<first of cmake.programs>`; `programs`: a map from each name to `install/bin/<name>`; `files`: each `install/bin/<name>` | `cmake.programs` isn't empty |

It also provides `install`, the job's `install/` directory, as a result:
with `r = use rule.cmake`, `r.install / "include/eigen3"` names a directory
of the installed tree ([path operator](../language/types.md#the-path-operator)).
Without an assigned result, it is `cmake.install` for the task's later use
lines.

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
| `archive` | `files`: `install/lib/lib<name>.a` for each of `meson.libs`, in order; `libs = []` | `meson.shared = false`; transitive |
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
| `extract` | `http.extract` | `bool` | `true` | Unpack the file (`.tar`, `.tar.gz`, `.tgz`, `.zip`). |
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

Runs the googletest program of each task in the task's `requires` whose
`bin` artifact has a `program` (`rule.cxx.executable` sets it); required
tasks without one, such as libraries, aren't run. Requiring no task with a
program is an error naming the task. Guide:
[googletest programs](../guide/googletest.md).

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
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

## rule.go.executable and rule.go.test

Build a Go program and run Go tests with the configuration's go
toolchain, over the jobs `go.modules`, `go.build`, `go.test`, `go.list`
and `go.report`. Guide, with the params: [Go programs](../guide/go.md).

| Rule | Artifact | Fields | Transitive |
| --- | --- | --- | --- |
| `rule.go.executable` | `bin` | `program`: the program | no |
| `rule.go.executable`, `rule.go.test` | `modules` | `dir = modcache/`: the module cache | no |
| `rule.go.test` | `report` | `files`: `<task>.xml` | no |

`rule.go.executable` also provides `program` as a result for the later
use lines of the task.

## rule.oci.pull

Fetches an image pinned by its digest with one `oci.pull` job, which
Jolt runs itself, without a command or sandbox, and publishes it as an OCI
image archive. Guide: [Container images](../guide/containers.md).

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `image` | `oci.image` | `string` | required | The repository with its registry: `<registry>/<repository>`, such as `docker.io/library/busybox`. |
| `digest` | `oci.digest` | `string` | required | The digest of the image manifest or index: `sha256:` and 64 lower-case hex characters. |
| `name` | `oci.name` | `string` | `""`, which is `oci.image` | The name Dockerfiles of other tasks use in `FROM`, such as `busybox:1.36`. |
| `platform` | `oci.platform` | `string` | `""`, which is the configuration's `<os>/<arch>` | The platform picked from an index: `<os>/<arch>[/<variant>]`. |

| Artifact | Fields | Transitive |
| --- | --- | --- |
| `image` | `archive`: `[<task>.oci.tar]`; `digest`: `[<task>.digest]`, a file holding the digest of the image manifest; `name`; `platform` | no |

The fingerprint covers `oci.image`, `oci.digest` and
`oci.platform`, not `oci.name`.

## rule.oci.build

Assembles an image from a Dockerfile, without a container runtime: one
`oci.build` job per stage the target stage needs, which Jolt runs itself.
`RUN` isn't supported. Guide: [Container images](../guide/containers.md).

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `source` | `oci.source` | `string` | `"Dockerfile"` | The Dockerfile's path, relative to the recipe, or its text if it has a newline. |
| `context` | `oci.context` | `path` | `"."` | The directory `COPY` and `ADD` read. |
| `buildargs` | `oci.buildargs` | `map<string, string>` | `{}` | Values of the Dockerfile's `ARG`s. |
| `labels` | `oci.labels` | `map<string, string>` | `{}` | Labels added to the image's configuration. |
| `annotations` | `oci.annotations` | `map<string, string>` | `{}` | Annotations added to the image's manifest. |
| `target` | `oci.target` | `string` | `""`, the last stage | The stage to build. |
| `platform` | `oci.platform` | `string` | `""`, which is the configuration's `<os>/<arch>` | The image's platform. |
| `tags` | `oci.tags` | `list<string>` | `[]`, which is `[<task name>]` | The image's tags; an empty list set by the task is an error. |
| `compression` | `oci.compression` | `string` in `none`, `gz`, `bz2`, `xz` | `"none"` | `gz` writes `<task>.oci.tar.gz`; `bz2` and `xz` aren't supported yet. |
| `extract` | `oci.extract` | `bool` | `false` | Publish the root file system `rootfs/` instead of an archive. |

| Artifact | Fields | Transitive |
| --- | --- | --- |
| `image` | `archive`: `[<task>.oci.tar]` (or `.oci.tar.gz`), or with `oci.extract`, `rootfs`: `[rootfs/]`; `digest`: `[<task>.digest]`; `tags`; `platform` | no |

## rule.oci.push

Uploads the image of each `image` artifact of the task's `requires` with
one `oci.push` job per image, which Jolt runs itself. A push job is
never looked up in a cache and publishes nothing: it runs in every build
that requests the task. Requiring no task with an image artifact is an
error naming the task. Guide: [Container images](../guide/containers.md).

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `refs` | `oci.refs` | `list<string>` | `[]`, which is the tags of each image | The references to push to: `<registry>/<repository>:<tag>`. |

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

## Artifacts any task can export

Besides adding to its rules' artifacts, a task can export these, which
Jolt gives a meaning:

| Artifact | Fields | See |
| --- | --- | --- |
| `bin` | `program` (one file), `programs` (a map from name to one file), `files` | [Tools](../rules/tools-and-hosts.md#tools) |
| `toolchain` | `kind` (`gcc`, `clang`, `msvc`); gcc and clang: `cc`, `cxx`, `ar`, optional `sysroot`; msvc: `cl`, `link`, `lib`, `incpaths`, `libpaths` | [A toolchain from a task](../guide/configurations.md#a-toolchain-from-a-task) |
| `env` | `NAME = "value"` and `LIST += [...]` entries | [Environment variables from a task](../guide/configurations.md#environment-variables-from-a-task) |
