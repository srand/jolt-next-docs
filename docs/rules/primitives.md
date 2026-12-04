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
| `go.build`, `go.test`, `go.list`, `go.report` | The jobs of `rule.go.executable` and `rule.go.test`: build a Go program, run Go tests, list the packages with tests and create one `go.test` job per package, and merge their reports without a command. See [Go programs](../guide/go.md). |
| `go.modules` | Fetches the modules a Go module's `go.sum` lists from the module proxy, checks them against `go.sum` and writes them as a module cache, without a command or sandbox. |
| `rust.build`, `rust.test`, `rust.list`, `rust.report` | The jobs of `rule.rust.executable` and `rule.rust.test`: build a Rust binary, run Rust tests, list the workspace's packages and create one `rust.test` job per package, and merge their reports without a command. See [Rust programs](../guide/rust.md). |
| `rust.crates` | Fetches the crates a Cargo workspace's `Cargo.lock` locks from crates.io, checks them against their checksums and writes them in the layout of `cargo vendor`, without a command or sandbox. |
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

## go.modules

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `module` | `path` | | The workspace directory that holds `go.mod` and `go.sum`. |

The client sets the job's field `goproxy` to the `GOPROXY` of its `jolt`
process. Jolt itself fetches, for each line of `go.sum`, the module
version's `.zip` (or, for a `/go.mod` line, only its `.mod`) from the
module proxy: `https://proxy.golang.org` if `goproxy` is empty, and
otherwise the first entry of its list that is an `https://` URL; the
machine that runs the job, a worker too, ignores its own `GOPROXY`. A
`goproxy` without an `https://` entry, such as `direct`, fails the job
without fetching anything. Each file must match its `h1:` hash in `go.sum`. Its
output is `modcache/`, a module cache in the layout of `GOMODCACHE`: the
`.mod`, `.zip` and `.ziphash` files below `cache/download/`, and each
module unpacked in `<module>@<version>/`, with upper-case letters escaped as
`!` and the lower-case letter, as `go` writes them. `go build` reads it with
`GOMODCACHE` set to that directory, `GOFLAGS=-mod=mod`, `GOPROXY=off` and
`GOSUMDB=off`, so no job needs the network.

Its fingerprint covers the contents of `go.mod` and `go.sum` and the
job's proxy URL, not the module sources, which `go.sum` pins: the job is found
in the cache while those don't change.

The job fails, publishing nothing, with an error naming the module, its
version and the reason, when:

- a fetched file doesn't match its hash in `go.sum` (the error names both
  hashes);
- the proxy can't be reached or answers with an error status;
- `go.mod` requires a module version whose `go.mod` line `go.sum` doesn't
  list (the error names `go.mod`'s line and `go.sum`);
- `go.sum` doesn't exist;
- a `replace` directive names a directory outside the module directory, or
  the module has a `vendor/` directory, which aren't supported.

## rust.crates

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `workspace` | `path` | | The workspace directory that holds `Cargo.lock`. |

Jolt itself reads `Cargo.lock` and fetches, for each package whose source
is crates.io, its `.crate` file from
`https://static.crates.io/crates/<name>/<name>-<version>.crate`. Each must
match its checksum in `Cargo.lock`. Its output is `crates/`: each crate
unpacked in `<name>-<version>/` with its `.cargo-checksum.json`, in the
layout of `cargo vendor`. `cargo build` and `cargo test` read it as a
source replacement for crates.io with `--offline --locked`, so no job
needs the network.

Its fingerprint covers the contents of `Cargo.lock`, not the crate
sources, which their checksums pin: the job is found in the cache while
`Cargo.lock` doesn't change.

The job fails, publishing nothing, with an error naming the package, its
version and the reason, when:

- a fetched crate doesn't match its checksum (the error names both);
- crates.io can't be reached or answers with an error status;
- `Cargo.lock` doesn't exist, or a package of crates.io has no checksum;
- a package comes from a git repository or another registry, which
  aren't supported (the error names `Cargo.lock`).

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
