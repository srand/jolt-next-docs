# Primitives

A **primitive** is a job kind implemented inside Jolt, which rules use
like a job block with typed fields instead of a command:

```jolt
rule my.compile {
  param sources: list<path>
  for each s in sources {
    job cxx.compile {
      source   = s
      std      = "c++20"
      optimize = "speed"
      warnings = "all"
      defines  = ["NDEBUG"]
    }
  }
  export objects { files = outputs(".o") }
}
```

The fields are type-checked like params, and a field the primitive doesn't
know is an error naming it. A primitive knows how to drive each toolchain,
so a rule written with primitives works with gcc, clang and msvc alike.

The **job kind** of a job is the primitive it uses, or `job` for a plain
`job { ... }` block. Job kinds appear in the build's output
(`succeeded app@linux-amd64-gcc cxx.link app (0.1 s)`), in
`jolt inspect -v`, and in a task's [`resources <kind>`](resources.md)
blocks.

Most rules don't need primitives directly: use
[rule.cxx.library and rule.cxx.executable](../guide/cxx.md), which are
built from them.

## Job kinds

| Kind | What it does |
| --- | --- |
| `job` | Runs the command in `run`, in the sandbox. See [Rules and jobs](writing-rules.md). |
| `cxx.compile` | Compiles one C, C++ or assembly source into one object. |
| `cxx.archive` | Builds a static library from objects. |
| `cxx.link` | Links an executable or a shared library. |
| `cmake` | Configures, builds and installs a CMake project in one job (`rule.cmake` with `cmake.opaque = true`). |
| `cmake.configure`, `cmake.import`, `cmake.edge`, `cmake.install` | The jobs of `rule.cmake` with `cmake.opaque = false`, its default: configure, read the Ninja graph, one job per edge, install. |
| `meson` | Configures, builds and installs a Meson project in one job (`rule.meson` with `meson.opaque = true`). |
| `meson.configure`, `meson.import`, `meson.edge`, `meson.install` | The jobs of `rule.meson` with `meson.opaque = false`, its default, as for `rule.cmake`. |
| `http` | Downloads one file pinned by its SHA-256, without a command or sandbox. |
| `patch` | Copies a directory into `tree/` and applies patch files to the copy, without a command or sandbox (`rule.patch`). |
| `git` | Checks out a git repository at a pinned commit with the machine's `git`, without a command of the recipe or a sandbox. |
| `googletest.run` | Runs a googletest program and writes its JUnit XML report (`rule.googletest.run`). |
| `googletest.list`, `googletest.suite`, `googletest.report` | The jobs of `rule.googletest.run` with `googletest.parallel = true`: list the program's test cases and create one `googletest.suite` job per test suite, which runs the suite's listed test cases, and merge their reports, without a command. |
| `oci.pull` | Fetches a container image pinned by its digest and writes it as an OCI image archive, without a command or sandbox. |
| `oci.build` | Assembles one stage of a Dockerfile's image, without a command, a container runtime or a sandbox. |
| `oci.push` | Uploads an image archive to a registry, without a command or sandbox; never looked up in a cache and publishes nothing. |

## cxx.compile

| Field | Meaning |
| --- | --- |
| `source` | The source file. |
| `language` | `"c"`, `"c++"` or `"asm"`; by default from the extension. |
| `std` | The language standard, such as `"c17"` or `"c++20"`. |
| `optimize` | `"none"`, `"debug"`, `"speed"` or `"size"`. |
| `debug_info` | `true` to keep debug information. |
| `warnings` | `"default"`, `"all"` or `"error"`. |
| `pic` | `true` for position-independent code. |
| `visibility` | `"default"` or `"hidden"`. |
| `defines` | Preprocessor definitions, `NAME` or `NAME=VALUE`. |
| `incpaths` | Include directories. |
| `flags` | Raw compiler flags, passed last so that they can override the rest. |

The object is named after the source's path relative to the task's
directory, with `.o` appended (`.obj` with msvc), so `src/net/util.cpp`
and `src/io/util.cpp` don't collide: `src/net/util.cpp.o`,
`src/io/util.cpp.o`. How each field becomes compiler arguments is in the
[C and C++ guide](../guide/cxx.md#what-the-settings-become).

## cxx.archive and cxx.link

> TODO(docs): CXX-004 doesn't list the fields of `cxx.archive` and
> `cxx.link`. The builtin rules (src/builtin/cxx.rules) use, for
> `cxx.archive`: `objects` and `name`; for `cxx.link`: `type` (`"shared"`
> for a shared library), `name`, `objects`, `archives`, `shared_libs`,
> `runtime`, `libs`, `ldflags` and `debug_info`. Document them once a
> requirement fixes them.

## http

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `method` | `string`, `"GET"` or `"POST"` | | The request method. |
| `url` | `string` | | An absolute `http://` or `https://` URL. |
| `sha256` | `string` | | The SHA-256 of the response body, 64 lower-case hex characters. |
| `headers` | `map<string, string>` | `{}` | Request headers. |
| `body` | `string` | `""` | The request body; only with POST. |
| `redirect` | `"follow"` or `"error"` | `"follow"` | Whether to follow redirects. |
| `extract` | `bool` | `true` | Unpack the file into `tree/`. |
| `strip` | `int` | `0` | Leading path parts to drop from each archive entry. |
| `filename` | `string` | last segment of the URL's path | The name the file is stored and recognized under. |

Any rule may declare `http` jobs, with the same checks as the builtin
download rules. See [Downloads](../guide/downloads.md) for what an `http`
job does.

## patch

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `dir` | `path` | | The directory to copy: a workspace directory or a directory of another job's output. |
| `patches` | `list<path>` | | The patch files, applied in order; not empty. |
| `strip` | `int` | `1` | Leading path parts to drop from each file name in a patch. |

Its output is `tree/`. See [rule.patch](../reference/builtin-rules.md#rulepatch)
for what a `patch` job applies and checks.

## git

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `url` | `string` | | The repository's absolute `https://` URL, without credentials. |
| `rev` | `string` | | The commit's full id, 40 or 64 lower-case hex characters. |
| `submodules` | `bool` | `false` | Check out the submodules too, recursively. |
| `depth` | `int` | `1` | How much history to fetch; `0` for all of it. |
| `reference` | `string` | `""` | A local repository to borrow objects from, if it exists. |
| `lfs` | `bool` | `false` | Fetch Git LFS objects. |
| `sparse` | `list<string>` | `[]` | Directories to check out instead of the whole tree. |

Any rule may declare `git` jobs, with the same checks as `rule.git`. Its
output is `tree/`. See [Git repositories](../guide/downloads.md#git-repositories).

## oci.pull and oci.push

| Kind | Field | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `oci.pull` | `image` | `string` | | `<registry>/<repository>`. |
| `oci.pull` | `digest` | `string` | | The digest of the manifest or index. |
| `oci.pull` | `name` | `string` | `""` | Not part of the fingerprint. |
| `oci.pull` | `platform` | `string` | `""`, the configuration's `<os>/<arch>` | The platform picked from an index. |
| `oci.push` | `archive` | `path` | | An OCI image archive another job wrote. |
| `oci.push` | `refs` | `list<string>` | `[]`, the image's tags | `<registry>/<repository>:<tag>` references. |

A `oci.pull` job writes `<task>.oci.tar` and `<task>.digest`. See
[Container images](../guide/containers.md).

Next: [The sandbox](sandbox.md).
