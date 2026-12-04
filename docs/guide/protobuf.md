# Protocol buffers

The builtin rules `rule.protobuf.cxx`, `rule.protobuf.go` and
`rule.protobuf.rust` run protoc for a task's `.proto` files, with gRPC services if you ask for them. They
only generate code: a task assigns the use to a
[result](../language/data-flow.md) and passes what it generates to a rule
of the language, which compiles it. Nothing generated is checked in.

Example: `examples/protobuf-rules` in the Jolt repository generates C++ and Go with gRPC, with an import served by a dependency.

## C++

```jolt
# api/jolt.build
task api {
  pb = use rule.protobuf.cxx { protos = ["api.proto"] }
  use rule.cxx.library { use pb }
  requires = [syslib.protobuf]
  export headers { incpaths += pb.incpaths }
}
```

- One `protobuf.generate` job runs `protoc --cpp_out` for all of
  `protos`, and writes `api.pb.cc` and `api.pb.h` into the directory
  `cpp/` of its output.
- Its result `pb` has `sources` (the `.pb.cc` files), `headers` (the
  `.pb.h` files) and `incpaths` (their directory). `use pb` in the
  library's use block passes every field the library declares;
  `sources = pb.sources` passes one.
- `export headers { incpaths += pb.incpaths }` lets the tasks that
  require `api` include `api.pb.h`.
- The protobuf runtime is a dependency the task declares itself, as a
  [system library](system-libraries.md), for example described by its
  pkg-config module: `syslib protobuf { pkgconfig = "protobuf" }`. Its
  version must be protoc's.

### gRPC

With `grpc = true`, protoc also runs `grpc_cpp_plugin`, which writes
`api.grpc.pb.cc` and `api.grpc.pb.h` beside the others, in the same
result fields, for each `.proto` file that declares a `service`. The task
then also requires gRPC's library
(`syslib grpc { pkgconfig = "grpc++" }`):

```jolt
task api {
  pb = use rule.protobuf.cxx {
    protos = ["api.proto"]
    grpc   = true
  }
  use rule.cxx.library { use pb }
  requires = [syslib.protobuf, syslib.grpc]
  export headers { incpaths += pb.incpaths }
}
```

Without `grpc = true` the plugin doesn't run, so the machine needn't
have it.

With `grpc = true`, Jolt reads the `service` declarations of each of
`protos` when it evaluates the task, to know which files the plugin
writes: one use of the rule can mix `.proto` files with and without
services, and only those with one get `.grpc.pb.cc` and `.grpc.pb.h` in
the result (for Go, `_grpc.pb.go`). So with `grpc = true`, `protos` are
files of the workspace: a `.proto` file that a job produces, the task's
own or a dependency's, is an evaluation error naming it and `grpc`.
Without `grpc`, such a file is compiled as any other: the default
`import_paths`, the `dir` of each of `protos`, is then the directory that
holds it in the output of the job that produces it
([paths](../language/types.md#paths)).

## Go

```jolt
# svc/jolt.build
task svc {
  pb = use rule.protobuf.go {
    protos  = ["api/api.proto"]
    package = "api"
  }
  use rule.go.executable { sources = pb.sources }
}
```

- The job runs protoc with `--go_out` through `protoc-gen-go`, with
  `paths=source_relative`, and with `grpc = true` also `--go-grpc_out`
  through `protoc-gen-go-grpc`.
- `package` is the directory of the Go package that the generated files
  belong to, written relative to the recipe's directory: the module, the
  directory that holds `go.mod`, or a directory below it. The result's
  `sources` holds `api/api.pb.go` (and, with `grpc = true`,
  `api/api_grpc.pb.go` if `api.proto` declares a service), by their paths
  below the module.
- `module` is the directory that holds `go.mod`, by default the recipe's
  directory. It is declared `from go.module`, so the task-scope
  `go.module` that sets the module of `rule.go.executable` and
  `rule.go.test` sets it too. With the module in `svc/go`:

  ```jolt
  task svc {
    go.module = "go"
    pb = use rule.protobuf.go {
      protos  = ["api/api.proto"]
      package = "go/api"
    }
    use rule.go.executable { sources = pb.sources }
  }
  ```

  `pb.sources` holds `api/api.pb.go`, its path below the module `svc/go`,
  which go build adds to `svc/go/api`. A `package` that isn't the module
  or below it is an evaluation error naming the task, the package and the
  module. `module` is a directory of the workspace, not one a job
  produces.
- `rule.go.executable` and `rule.go.test` add their `sources` to their
  packages through `go build -overlay`, as if they were files of the
  directory `svc/api`. A source with the path of a file of the workspace
  is an error naming both. See [Go programs](go.md).
- The `.proto` files name their Go import path with
  `option go_package = "example.com/svc/api";`, as protoc-gen-go
  requires.
- The Go protobuf runtime, `google.golang.org/protobuf` (and
  `google.golang.org/grpc` with gRPC), comes from the module's `go.mod`
  and `go.sum`, like any module: without it, the generated code doesn't
  build, with go build's error.

## Rust

```jolt
# tool/jolt.build
task tool {
  pb = use rule.protobuf.rust { protos = ["proto/api.proto"] }
  use rule.rust.executable { generated = [pb.dir] }
}
```

```rust
// tool/src/main.rs
mod api {
    include!(concat!(env!("JOLT_GENERATED_DIR"), "/api.rs"));
}
```

- The job runs protoc with `--prost_out` through `protoc-gen-prost`, and
  with `grpc = true` also `--tonic_out` through `protoc-gen-tonic`, into
  one directory, `rust/` of its output.
- prost writes one file per protobuf package, named after the package:
  `package api;` gives `api.rs`, `package foo.bar;` gives `foo.bar.rs`.
  With gRPC, tonic writes the package's services to `api.tonic.rs`, which
  `api.rs` includes, so the crate includes `api.rs` alone.
- The result's `dir` is that directory. `rule.rust.executable` and
  `rule.rust.test` take it as `generated`, a list of at most one
  directory: their job sees it read-only, and cargo, build scripts and
  rustc see it as `JOLT_GENERATED_DIR`. Its files count in the job's
  fingerprint, so a changed `.proto` file rebuilds the crate. See
  [Rust programs](rust.md).
- The Rust protobuf runtime, the crate `prost` (and `tonic` with gRPC),
  comes from the workspace's `Cargo.lock`, like any crate: without it, the
  generated code doesn't build, with cargo's error. Its version must be
  one the plugins generate code for (prost 0.14 for protoc-gen-prost
  0.5).

## Imports between tasks

Each protobuf rule publishes the artifact `proto`, with the `.proto` files
of `protos` and its import paths. A task that requires another task's
`proto` artifact gets that task's import paths added to its own, and may
import its `.proto` files; its job generates code only for its own
`protos`:

```jolt
# proto/jolt.build: proto/common/types.proto, imported as "common/types.proto"
task common {
  pb = use rule.protobuf.cxx {
    protos       = ["common/types.proto"]
    import_paths = ["."]
  }
  use rule.cxx.library { use pb }
  requires = [syslib.protobuf]
  export headers { incpaths += pb.incpaths }
}
```

```jolt
# api/jolt.build: api.proto has import "common/types.proto";
task api {
  pb = use rule.protobuf.cxx { protos = ["api.proto"] }
  use rule.cxx.library { use pb }
  requires = [syslib.protobuf, common]
  export headers { incpaths += pb.incpaths }
}
```

`import_paths` are protoc's `-I` directories, by default the directories
of `protos`. A `.proto` file's generated files are named after its path
below the first import path that holds it: `common/types.pb.h` above.
A `.proto` file that is below none of them is an error naming it.
Keep a task's import paths in its recipe's directory or below it: a task
that requires it sees its `.proto` files at their paths below its
directory (see [Artifacts](../language/artifacts.md)).

The `proto` artifact is transitive, like `headers`: a task sees the
`proto` artifacts of its dependencies' dependencies too, except through a
private dependency. If `a.proto` imports `b.proto` of the task `b`, which
imports `c.proto` of the task `c`, the task `a` requires only `b`, and
its job runs protoc with `-I` for the `.proto` files of both `b` and `c`.

A `.proto` file's imports resolve only against the task's own import
paths and those of the `proto` artifacts it sees. A `.proto` file of
another task's directory that no such artifact publishes isn't readable
by the job, even if the task requires that task: importing it fails the
job with protoc's error, which names the import as not found. A wide
import path doesn't change that: of the `.proto` files below its import
paths, the job reads only those in the task's directory, so
`import_paths = [".."]` reaches the files of other directories only
through the `proto` artifacts the task sees.

## protoc and the plugins

protoc and each plugin are [tool params](../rules/tools-and-hosts.md#tool-params):
`protoc`, `grpc_cpp_plugin`, `protoc-gen-go`, `protoc-gen-go-grpc`,
`protoc-gen-prost` and `protoc-gen-tonic`.
By default each is the builtin host program of that name, found on the
`PATH` of the machine that runs the job. A task can use a program its
workspace builds instead, in its use block or in task scope:

```jolt
task api {
  pb = use rule.protobuf.cxx {
    protos = ["api.proto"]
    protoc = task protobuf.protoc@exec
  }
  protobuf.grpc_cpp_plugin = task grpc.plugin@exec
}
```

The job then waits for the jobs that produce the `bin` artifact of that
task, and runs its staged program.

## Errors and caching

- A `.proto` file that doesn't compile fails the job with protoc's
  messages, which name the file by its workspace path and the line:
  `api/api.proto:3:31: Expected field number.`
- An empty `protos` is an error naming the task.
- A host program that isn't on the machine fails the job, naming it.
- The job's fingerprint covers its `.proto` files, those of its
  dependencies' `proto` artifacts and every `.proto` file below its import
  paths, which it may import, the params, and the identities of protoc and
  of the plugins it runs.
