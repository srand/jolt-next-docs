# Builtin rules

Every param of a builtin rule is prefixed with its family: `cxx.`,
`cmake.` or `http.`. A task sets params by their full names; inside a
`use rule.<name> { ... }` block the prefix may be left out
(`sources` for `cxx.sources`). See
[How values reach rules](../language/data-flow.md).

"Required" means the param has no default and must be set. Paths are
relative to the file that sets them.

## rule.cxx.library

Compiles each source with one `cxx.compile` job and builds a static
library with one `cxx.archive` job, or a shared library with one
`cxx.link` job. Guide: [C and C++](../guide/cxx.md).

| Param | Type | Default | per_file | Meaning |
| --- | --- | --- | --- | --- |
| `cxx.sources` | `list<path>` | required | | The sources to compile. |
| `cxx.headers` | `list<path>` | `[]` | | The task's headers: the `files` of its `headers` artifact, and candidate headers of its compiles. |
| `cxx.incpaths` | `list<path>` | `[]` | yes | Include directories for this task's compiles. |
| `cxx.defines` | `list<string>` | `[]` | yes | Definitions for this task's compiles, `NAME` or `NAME=VALUE`. |
| `cxx.cflags` | `list<string>` | `[]` | yes | Raw flags for C sources, passed last. |
| `cxx.flags` | `list<string>` | `[]` | yes | Raw flags for C++ sources, passed last. |
| `cxx.language` | `string` in `c`, `c++`, `asm` | from the extension | yes | The source's language. |
| `cxx.c_std` | `string` in `c11`, `c17`, `c23` | `c17` | | The C standard. |
| `cxx.std` | `string` in `c++17`, `c++20`, `c++23`, `c++26` | `c++20` | | The C++ standard. |
| `cxx.optimize` | `string` in `none`, `debug`, `speed`, `size` | `debug` | | Optimization level. |
| `cxx.debug_info` | `bool` | `true` | | Keep debug information. |
| `cxx.warnings` | `string` in `default`, `all`, `error` | `default` | | Warning level. |
| `cxx.shared` | `bool` | `false` | | Build a shared library instead of a static one. |
| `cxx.visibility` | `string` in `default`, `hidden` | `default` | | Which symbols a shared library exports. |
| `cxx.ldflags` | `list<string>` | `[]` | | Raw flags for the link of a shared library, passed last. |
| `cxx.libs` | `list<string>` | `[]` | | Libraries to link, by `-l` name. Passed on to dependents in the `archive` or `shared` artifact. |
| `cxx.name` | `string` | the task's name | | Names the files: `lib<name>.a`, `lib<name>.so`, ... |
| `cxx.modules` | `bool` | `false` | | C++20 named modules: each C++ source (also `.cppm`) gets a `cxx.scan` job, and its compile is ordered by what the scan finds it imports. Needs `cxx.std` = `c++20` or later and gcc or clang. |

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

| Param | Type | Default | Meaning |
| --- | --- | --- | --- |
| `cmake.opaque` | `bool` | `false` | One job per Ninja edge (`false`), or one opaque `cmake` job (`true`). |
| `cmake.srcdir` | `path` | `"."` (the recipe's directory) | The directory with the top-level `CMakeLists.txt`: in the workspace, or in a direct dependency's artifact (`protobuf_src.download.dir`). |
| `cmake.options` | `list<string>` | `[]` | Cache entries, `NAME=VALUE` or `NAME:TYPE=VALUE`, passed last. |
| `cmake.build_type` | `string` in `Debug`, `Release`, `RelWithDebInfo`, `MinSizeRel` | `Release` | `CMAKE_BUILD_TYPE`. |
| `cmake.generator` | `string` in `Ninja`, `Unix Makefiles` | `Ninja` | The CMake generator. Only with `cmake.opaque = true`: with `false`, anything but `Ninja` is an error. |
| `cmake.targets` | `list<string>` | `[]` (the default target) | The targets to build. |
| `cmake.shared` | `bool` | `false` | `BUILD_SHARED_LIBS`, and whether `cmake.libs` are shared libraries. |
| `cmake.libs` | `list<string>` | `[]` | The libraries the project installs, by `-l` name. |
| `cmake.programs` | `list<string>` | `[]` | The programs the project installs in `bin`. |
| `cmake.hosts` | `list<string>` | `[]` | Host programs, by name, that the project's custom commands may run. |

With `cmake.opaque = true`, the `cmake` job asks for 4 CPUs
(`resources cmake { cpus = ... }` in the task changes that). With
`cmake.opaque = false`, each `cmake.edge` job runs one command.

The artifacts are the same in both modes, produced by the `cmake` job or
the `cmake.install` job:

| Artifact | Fields | When |
| --- | --- | --- |
| `cmake` | `prefix`: `install/` | always; transitive |
| `headers` | `incpaths = [install/include]`, `defines = []`; a task's `export headers` adds to them | always; transitive |
| `archive` | `files`: `install/lib/lib<name>.a` for each of `cmake.libs`, in order; `libs = []` | `cmake.shared = false`; transitive |
| `shared` | `files`: `lib<name>.so` for each of `cmake.libs`, copied to the top of the artifact; `runtime`: those of its shared dependencies | `cmake.shared = true` |
| `bin` | `program`: `install/bin/<first of cmake.programs>`; `programs`: a map from each name to `install/bin/<name>`; `files`: each `install/bin/<name>` | `cmake.programs` isn't empty |

## rule.http.get and rule.http.post

Download one file with one `http` job, check its SHA-256 and optionally
unpack it. Guide: [Downloads](../guide/downloads.md).

| Param | Type | Default | Meaning |
| --- | --- | --- | --- |
| `http.url` | `string` | required | An absolute `http://` or `https://` URL. |
| `http.sha256` | `string` | required | The SHA-256 of the response body, 64 lower-case hex characters. |
| `http.headers` | `map<string, string>` | `{}` | Request headers. No credential headers. |
| `http.body` | `string` | `""` | The request body. `rule.http.post` only. |
| `http.redirect` | `string` in `follow`, `error` | `follow` | Follow up to 10 redirects, or fail on one. |
| `http.extract` | `bool` | `true` | Unpack the file (`.tar`, `.tar.gz`, `.tgz`, `.zip`). |
| `http.strip` | `int` | `0` | Leading path parts to drop from each archive entry. |
| `http.filename` | `string` | the last segment of the URL's path, without its query | The name the file is stored and recognized under. |

| Artifact | Fields | Transitive |
| --- | --- | --- |
| `download` | with `http.extract = true`: `dir = tree/`; with `false`: `dir = file/`, `file = file/<filename>` | no |

## Builtin host programs

| Name | Definition |
| --- | --- |
| `cmake` | `host cmake { dirs = ["../share/cmake-*"] }` |
| `ninja` | `host ninja` |
| `make` | `host make` |

## Artifacts any task can export

Besides adding to its rules' artifacts, a task can export these, which
Jolt gives a meaning:

| Artifact | Fields | See |
| --- | --- | --- |
| `bin` | `program` (one file), `programs` (a map from name to one file), `files` | [Tools](../rules/tools-and-hosts.md#tools) |
| `toolchain` | `kind` (`gcc`, `clang`, `msvc`); gcc and clang: `cc`, `cxx`, `ar`, optional `sysroot`; msvc: `cl`, `link`, `lib`, `incpaths`, `libpaths` | [A toolchain from a task](../guide/configurations.md#a-toolchain-from-a-task) |
| `env` | `NAME = "value"` and `LIST += [...]` entries | [Environment variables from a task](../guide/configurations.md#environment-variables-from-a-task) |
