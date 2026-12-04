# Protocol buffers

The builtin rules `rule.protobuf.cxx`, `rule.protobuf.go` and
`rule.protobuf.rust` run protoc for a task's `.proto` files, with gRPC services if you ask for them. They
only generate code: a task assigns the use to a
[result](../language/data-flow.md) and passes what it generates to a rule
of the language, which compiles it. Nothing generated is checked in.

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
result fields. The task then also requires gRPC's library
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
- `package` is the directory of the Go module that the generated files
  belong to, written relative to the recipe's directory, which holds
  `go.mod` by default. The result's `sources` holds `api/api.pb.go` (and
  `api/api_grpc.pb.go`), by their paths below the module.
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

The `proto` artifact isn't transitive: a task imports the `.proto` files
of the tasks it requires directly.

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
