# FlatBuffers

The builtin rules `rule.flatbuffers.cxx`, `rule.flatbuffers.go` and
`rule.flatbuffers.rust` run flatc for a task's `.fbs` schemas, with gRPC
services if you ask for them. Like the [protobuf rules](protobuf.md), they
only generate code: a task assigns the use to a
[result](../language/data-flow.md) and passes what it generates to a rule
of the language, which compiles it. Nothing generated is checked in.

Example: `examples/flatbuffers` in the Jolt repository generates C++ and Go from one schema.

## C++

```jolt
# msg/jolt.build
task msg {
  fb = use rule.flatbuffers.cxx { schemas = ["monster.fbs"] }
  use rule.cxx.library { use fb }
  requires = [syslib.flatbuffers]
  export headers { incpaths += fb.incpaths }
}
```

- One `flatbuffers.generate` job runs `flatc --cpp` for all of `schemas`,
  and writes `monster_generated.h` into the directory `cpp/` of its
  output.
- Its result `fb` has `sources` (the generated `.cc` files: none without
  gRPC), `headers` (the `_generated.h` files) and `incpaths` (their
  directory). `use fb` in the library's use block passes every field the
  library declares.
- `export headers { incpaths += fb.incpaths }` lets the tasks that
  require `msg` include `monster_generated.h`.
- The FlatBuffers headers are a dependency the task declares itself, as a
  [system library](system-libraries.md), for example described by a
  pkg-config module: `syslib flatbuffers { pkgconfig = "flatbuffers" }`.
  Their version must be flatc's: the generated header checks it.
- flatc runs without `--gen-object-api` and its other code options; `flags`
  passes them: `flags = ["--gen-object-api"]`.

### gRPC

With `grpc = true`, flatc runs with `--grpc`, and writes
`monster.grpc.fb.cc` and `monster.grpc.fb.h` beside the header for a
schema that declares an `rpc_service` (and none for one that doesn't), in
the same result fields. The task then also requires gRPC's library
(`syslib grpc { pkgconfig = "grpc++" }`) and protobuf
(`syslib protobuf { pkgconfig = "protobuf" }`), which the generated gRPC
code uses:

```jolt
task msg {
  fb = use rule.flatbuffers.cxx {
    schemas = ["monster.fbs"]
    grpc    = true
  }
  use rule.cxx.library { use fb }
  requires = [syslib.flatbuffers, syslib.grpc, syslib.protobuf]
  export headers { incpaths += fb.incpaths }
}
```

Jolt reads the `rpc_service` declarations of the schemas when it evaluates
the task, to know which files flatc writes, so with `grpc = true` the
schemas are files of the workspace: a schema that a job produces, of the
task itself, such as one of `rule.gen.fbs`'s outputs, or of a dependency,
as a file of its artifact, is an evaluation error naming the schema and
the param `grpc`. The same holds for `rule.flatbuffers.go`.

## Go

```jolt
# svc/jolt.build
task svc {
  fb = use rule.flatbuffers.go {
    schemas = ["msg/monster.fbs"]
    package = "msg"
  }
  use rule.go.executable { sources = fb.sources }
}
```

- The job runs `flatc --go --gen-onefile --go-namespace msg`: one file per
  schema, `monster_generated.go`, in the Go package named after the last
  element of `package`, whatever the schema's namespace. `flags` can name
  another: `flags = ["--go-namespace", "main"]`.
- `package` is the directory of the Go package that the generated files
  belong to, written relative to the recipe's directory: the module, the
  directory that holds `go.mod`, or a directory below it. The result's
  `sources` holds `msg/monster_generated.go`, by its path below the module.
- `module` is the directory that holds `go.mod`, by default the recipe's
  directory, as for [rule.protobuf.go](protobuf.md#go). It is declared
  `from go.module`, so the task-scope `go.module` that sets the module of
  `rule.go.executable` and `rule.go.test` sets it too. With the module in
  `svc/go`, `go.module = "go"` and `package = "go/msg"`, `fb.sources`
  holds `msg/monster_generated.go`, its path below the module `svc/go`. A
  `package` that isn't the module or below it is an evaluation error
  naming the task, the package and the module.
- With `grpc = true`, flatc also writes `<service>_grpc.go` for each
  `rpc_service`, as `msg/Greeter_grpc.go`. flatc names that file's package
  after the last element of the schema's namespace, so with `grpc = true`
  each schema that declares an `rpc_service` must have a namespace whose
  last element is the Go package's name: the one `--go-namespace` in
  `flags` gives, else the last element of `package` (`namespace game.msg;`
  or `namespace msg;` for the package `msg`). One whose namespace ends
  otherwise, such as `game.data`, is an evaluation error naming the
  schema, the namespace and the package, and one that declares no
  namespace is an evaluation error naming the schema. Schemas without an
  `rpc_service` have no gRPC code, and their namespace isn't checked.
- `rule.go.executable` and `rule.go.test` add their `sources` to their
  packages through `go build -overlay`, as if they were files of the
  directory `svc/msg`. See [Go programs](go.md).
- The Go FlatBuffers runtime, `github.com/google/flatbuffers` (and
  `google.golang.org/grpc` with gRPC), comes from the module's `go.mod` and
  `go.sum`, like any module:
  `require github.com/google/flatbuffers v25.12.19+incompatible`.
  Without it, the generated code doesn't build, with go build's error.

## Rust

```jolt
# tool/jolt.build
task tool {
  fb = use rule.flatbuffers.rust { schemas = ["msg/monster.fbs"] }
  use rule.rust.executable { generated = [fb.dir] }
}
```

```rust
// tool/src/main.rs
include!(concat!(env!("JOLT_GENERATED_DIR"), "/monster_generated.rs"));
```

- The job runs `flatc --rust` into one directory, `rust/` of its output,
  which holds `monster_generated.rs`. flatc writes no gRPC code for Rust:
  with `grpc = true` it only warns.
- The result's `dir` is that directory. `rule.rust.executable` and
  `rule.rust.test` take it as `generated`: their job sees it read-only, and
  cargo, build scripts and rustc see it as `JOLT_GENERATED_DIR`. See
  [Rust programs](rust.md).
- The Rust FlatBuffers runtime, the crate `flatbuffers`, comes from the
  workspace's `Cargo.lock`, like any crate. Its version must be flatc's.

## Includes between tasks

Each FlatBuffers rule publishes the artifact `flatbuffers`, with the
schemas and their include paths. A task that requires another task's
`flatbuffers` artifact gets that task's include paths added to its own,
and may include its schemas; its job generates code only for its own
`schemas`:

```jolt
# fbs/jolt.build: fbs/common/vec.fbs, included as "common/vec.fbs"
task common {
  fb = use rule.flatbuffers.cxx {
    schemas       = ["common/vec.fbs"]
    include_paths = ["."]
  }
  use rule.cxx.library { use fb }
  requires = [syslib.flatbuffers]
  export headers { incpaths += fb.incpaths }
}
```

```jolt
# msg/jolt.build: monster.fbs has include "common/vec.fbs";
task msg {
  fb = use rule.flatbuffers.cxx { schemas = ["monster.fbs"] }
  use rule.cxx.library { use fb }
  requires = [syslib.flatbuffers, common]
  export headers { incpaths += fb.incpaths }
}
```

`include_paths` are flatc's `-I` directories, by default the directories
of `schemas`. flatc names a schema's generated files after its file name
alone: `monster_generated.h` includes `vec_generated.h`, which `common`'s
exported `incpaths` provide.

The `flatbuffers` artifact is transitive, like `headers`: a task sees the
`flatbuffers` artifacts of its dependencies' dependencies too, except
through a private dependency. If `a.fbs` includes `b.fbs` of the task `b`,
which includes `c.fbs` of the task `c`, the task `a` requires only `b`,
and its job runs flatc with `-I` for the schemas of both `b` and `c`.

Of the `.fbs` files below its include paths, the job reads only those in
the task's directory. An include path outside it, such as `".."`, reaches
only the schemas of the `flatbuffers` artifacts the task sees: another
task's schemas that no such artifact publishes aren't readable, and
including one fails the job with flatc's error.

## flatc

flatc is a [tool param](../rules/tools-and-hosts.md#tool-params), `flatc`.
By default it is the builtin host program `flatc`, found on the `PATH` of
the machine that runs the job. A task can use a flatc its workspace builds
instead, in its use block or in task scope:

```jolt
task msg {
  fb = use rule.flatbuffers.cxx { schemas = ["monster.fbs"] }
  flatbuffers.flatc = task flatbuffers.flatc@exec
}
```

## Errors and caching

- A schema that doesn't compile fails the job with flatc's messages,
  which name the file by its workspace path and the line:
  `msg/monster.fbs:3: 31: error: expecting: ; instead got: hp`.
- An empty `schemas` is an error naming the task.
- With `grpc = true`, a generated schema, or for Go a schema with an
  `rpc_service` whose namespace doesn't end in the package's name or that
  has no namespace, is an evaluation error (see above).
- A host program that isn't on the machine fails the job, naming it.
- The job's fingerprint covers its schemas, those of its dependencies'
  `flatbuffers` artifacts and every `.fbs` file of the task's directory
  below its include paths, which they may include, the params, and the
  identity of flatc.
