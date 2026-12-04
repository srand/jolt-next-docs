# Go programs

Jolt builds Go programs and runs Go tests with the configuration's go
toolchain. The modules of `go.mod` are fetched by Jolt itself and checked
against `go.sum`, so `go build` and `go test` run in the job's sandbox
with the network off, and are cached like any other job.

Example: `examples/go` in the Jolt repository builds a Go program and runs its tests.

## A go toolchain in the configuration

A configuration names a go toolchain next to its C/C++ one, either the
builtin `go` or one you define with a version in a `*.rules` file of the
rules directory:

```jolt
# rules/toolchains.rules
toolchain go123 : go { version = "1.23" }
```

```jolt
# jolt.workspace
config linux-amd64 {
  os        = "linux"
  arch      = "amd64"
  toolchain = ["gcc", "go123"]
}
```

The toolchain is the `go` on `PATH` (in a workspace with a
[Nix shell](configurations.md), the shell's `PATH`), with its symbolic
links followed. Its `GOROOT` and version are what `go env GOROOT` and
`go env GOVERSION` print. With a version, a go of another version fails
the build before it starts:

```text
the configuration "linux-amd64" names the toolchain "go123" of version 1.23, but this machine has no go of that version: /usr/lib/go-1.22/bin/go is version 1.22.5
```

Its identity, which every Go job's fingerprint covers, is its version and
the content of every file under `GOROOT`, hashed once and again only when
a file changes; for a go from the Nix store, the names of its store paths.
A Go job may read its `GOROOT` in the sandbox.

## Building a program

```jolt
# svc/jolt.build
task svc {
  use rule.go.executable
}
```

`svc/go.mod` declares the module, and `svc/go.sum` pins its modules (an
empty `go.sum` for a module without any). The task has three jobs:

- `go.modules` fetches the modules `go.sum` lists, see below;
- `go.build` runs `go build -trimpath -buildvcs=false` with `GOOS` and
  `GOARCH` from the configuration's `os` and `arch` (`macos` is
  `darwin`), `CGO_ENABLED=0`, `GOCACHE` in its temp directory and the
  module cache as `GOMODCACHE` with `GOFLAGS=-mod=mod`, `GOPROXY=off` and
  `GOSUMDB=off`;
- the program, named after the package's directory (`svc`, or `server` for
  `package = "./cmd/server"`), is the task's `bin` artifact's program, so
  other tasks can run it as a tool.

`go.build` declares `go.mod` and `go.sum` as inputs; every other file
below the module is a candidate, staged and readable but counted only by
its path. After `go build` succeeds, the job writes a depfile from
`go list -deps` naming the files of the module's packages that the build
read (their Go, cgo, C, header, assembly, `.syso`, embedded and ignored Go
files), and the fingerprint covers exactly those by content. Editing a
`README.md`, or any file no package reads, doesn't build the program again;
editing a file that `//go:embed` names does. Adding or removing a file
below the module changes the paths of the candidates and builds again.

C++ files of cgo packages (and Objective-C, Fortran and SWIG files) aren't
among the files the depfile names: they are staged, but editing one alone
doesn't build the program again. Change a file the depfile names, or the
build's params, to rebuild.

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `module` | `go.module` | `path` | `"."` | The directory that holds `go.mod`: a directory of the workspace, not one a job produces. |
| `package` | `go.package` | `string` | `"."` | The main package, relative to `module`. |
| `name` | `go.name` | `string` | the package's directory | The program's name. |
| `tags` | `go.tags` | `list<string>` | `[]` | `go build -tags`. |
| `ldflags` | `go.ldflags` | `list<string>` | `[]` | `go build -ldflags`, one flag per element. |
| `sources` | `go.sources` | `list<path>` | `[]` | Generated Go files, by their paths below the module, added to their packages through `-overlay`. |
| `cgo` | `go.cgo` | `bool` | `false` | Build with cgo. |

```jolt
task svc {
  use rule.go.executable {
    tags    = ["netgo"]
    ldflags = ["-X", "main.version=1.0"]
  }
}
```

### cgo

With `go.cgo = true`, `go build` runs with `CGO_ENABLED=1`, `CC` and `CXX`
of the configuration's C/C++ toolchain, `CGO_CFLAGS` with `-I` and `-D` of
the task's dependencies' `headers` artifacts, and `CGO_LDFLAGS` with their
archives, shared libraries and libs, and the system libraries the task
sees:

```jolt
task svc {
  requires = [crc]   # rule.cxx.library, exporting its headers
  use rule.go.executable
  go.cgo = true
}
```

A configuration without a C/C++ toolchain can't build with cgo.

## Testing

```jolt
task svc.test {
  param run: string = ""
  param parallel: bool = false
  use rule.go.test { run = run  parallel = parallel }
}
```

By default one `go.test` job runs `go test -json` for `./...` and its
report becomes `svc.test.xml` in the task's `report` artifact, a JUnit XML
report like `rule.googletest.run`'s. Like `go.build`, it counts the files
`go list -deps -test` names, so a file no package reads doesn't run the
tests again.

With `parallel = true` (`jolt build svc.test:parallel=true`), a `go.list`
job lists the packages and creates one `go.test` job per package with
tests, named by its import path. Each one's inputs are exactly the files
of its package, its tests and the module's packages they import, so a
passing package whose files didn't change is found in the cache. A
`go.report` job merges their reports.

A failed test fails its job, whose line is followed by `go test`'s
output; the build's error names the task, the package and the tests:

```text
svc.test@linux-amd64 go.test example.com/svc/parse: go test failed: example.com/svc/parse: TestEscape
```

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `module` | `go.module` | `path` | `"."` | The directory that holds `go.mod`. |
| `packages` | `go.packages` | `string` | `"./..."` | The packages to test, relative to `module`. |
| `run` | `go.run` | `string` | `""` | `go test -run`. |
| `count` | `go.count` | `int`, at least 1 | `1` | `go test -count`. |
| `short` | `go.short` | `bool` | `false` | `go test -short`. |
| `timeout` | `go.timeout` | `string`, a positive Go duration | `"10m"` | `go test -timeout`. |
| `race` | `go.race` | `bool` | `false` | `go test -race`; needs `cgo = true`. |
| `tags` | `go.tags` | `list<string>` | `[]` | `-tags`. |
| `parallel` | `go.parallel` | `bool` | `false` | One job per package. |
| `sources` | `go.sources` | `list<path>` | `[]` | As for `rule.go.executable`. |
| `cgo` | `go.cgo` | `bool` | `false` | As for `rule.go.executable`. |

Both rules provide, as a result for the task's later use lines, `cache`,
the directory of the module cache; `rule.go.executable` also `program`,
and `rule.go.test` `report`, the path of `<task>.xml`.

## Modules

The `go.modules` job reads `go.mod` and `go.sum` and fetches each module
version `go.sum` lists (its `.zip`, or for a `/go.mod` line its `.mod`)
from the module proxy, and checks each against its `h1:` hash. The proxy
is the client's: `https://proxy.golang.org`, or the first `https://` entry
of `GOPROXY` in the environment of `jolt` (`GOPROXY=https://goproxy.example,direct`
uses `https://goproxy.example`). A worker that runs the job uses the
client's proxy, never its own `GOPROXY`. A `GOPROXY` without an `https://`
entry, such as `direct` or `off`, fails the job without fetching
anything.

The job is found in the cache while `go.mod`, `go.sum` and the proxy's URL
don't change, and publishes the `modules` artifact, whose `dir` is the
module cache. The job fails, naming the module and its version, when a
file doesn't match `go.sum` (with both hashes), when the proxy can't be
reached or answers with an error, when `go.mod` requires a module whose
`go.mod` line `go.sum` doesn't list, and when `go.sum` doesn't exist.
Private modules, `replace` directives naming a directory outside the
module and `vendor/` directories aren't supported.
