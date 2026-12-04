# Types and values

Every value in a recipe has one of these types:

| Type | Literals | Notes |
| --- | --- | --- |
| `string` | `"text"`, `"lib${name}"` | Double-quoted, with [interpolation](expressions.md#string-interpolation). |
| `bool` | `true`, `false` | |
| `int` | `0`, `42` | |
| `size` | `512 MiB`, `12 GiB` | Units `B`, `KiB`, `MiB`, `GiB`, `TiB`, each 1024 times the previous. |
| `duration` | `90 s`, `30 min`, `2 h` | Units `s`, `min`, `h`. |
| `path` | written as a string | See [Paths](#paths). |
| `list<T>` | `["a.cpp", "b.cpp"]`, `[]` | All elements of one type `T`. |
| `map<string, T>` | `{ LEVEL = "2" }`, `{ "Accept" = "application/zip" }`, `{}` | Keys are strings; entries are ordered by key. |

A rule's param may also have the type `tool`, whose value is a program
for the rule's commands: `host.<name>` or `task <task>[@<config>]`. It is a
type of rule params only, not of task params or list elements; see
[Tool params](../rules/tools-and-hosts.md#tool-params).

There is no null value: a param either has a default or must be set.

Decimal size units are an error that suggests the binary unit
(`12 GB: use 12 GiB`), and so is `m` for minutes (`30 m: use 30 min`).

## Type checking

Values are checked when a recipe is evaluated. A value whose type differs
from the type a param or operation expects is an error naming the file,
line and column, the expected type and the actual type. For example,
`cxx.sources = true` is reported with the expected type `list<path>` and
the actual type `bool`.

Operators are strict too: `+` joins two lists, and strings are joined by
interpolation, not with `+`.

## Paths

You write a path as a string. Where a `path` (or `list<path>`) is expected,
such as a rule's `cxx.sources` param, the string becomes a path:

- **relative to the directory of the file it is written in**, so
  `"src/a.cpp"` in `lib/jolt.build` is the workspace path `lib/src/a.cpp`;
- **normalized**, so `"src/../a.cpp"` is `lib/a.cpp`;
- **inside the workspace**: a path that leaves the workspace once
  normalized, such as `"../../outside.cpp"` in a recipe one level below the
  root, is an error naming the path and its location.

Because a value keeps the file it was written in, a path set in a
[preset](presets.md) or a [base task](inheritance.md) stays relative to
that file's directory, wherever it is used.

A path has these members:

| Member | For `src/net/socket.cpp` |
| --- | --- |
| `stem` | `socket` |
| `ext` | `.cpp` |
| `name` | `socket.cpp` |
| `dir` | `src/net` |

Rules use them to name outputs after inputs, as in
`outputs = ["${p.stem}.pb.cc", "${p.stem}.pb.h"]` for a file `p`.

A trailing `/`, as a directory a job produces is named, is ignored by
these members: for `tree/`, `name` and `stem` are `tree` and `ext` is
empty; for `out/pkg.d/`, they are `pkg.d`, `pkg` and `.d`, and `dir` is
`out`. The `dir` of a directory at the top of a job's output, such as
`tree/`, is that job's whole output (below).

Paths can also name files that a job produces, such as the generated
sources a code generator provides to a C++ rule; those stay symbolic until
the job runs. See [Rules and jobs](../rules/writing-rules.md).

`dir` keeps the kind of its path. The `dir` of a file a job produces, a
file of a dependency's artifact or one a job of the same task produces, is
the directory that holds it in that job's output, still produced by that
job; for a file at the top of the output, it is the job's whole output. A
job that reads it waits for that job and reads it as that job's output.
That is how the default `import_paths` of the protobuf rules,
`[for p in protos: p.dir]`, finds a `.proto` file a job generates:

```
task api {
  pg = use rule.gen.proto      # a rule of the workspace whose job writes gen/api.proto
  pb = use rule.protobuf.cxx { protos = pg.protos }
}
```

Here `pb`'s import path is the directory `gen` of `pg`'s job's output, not
a directory `api/gen` of the workspace.

### The path operator

`p / s` is the path below the path `p` that the string `s` names. `s` is
relative and `/`-separated, and may hold several parts:

```
task blake3 {
  use rule.cmake
  requires     = [blake3_src]
  cmake.srcdir = blake3_src.download.dir / "c"
}
```

The result keeps the kind of `p`. Below a directory of a dependency's
artifact, such as `blake3_src.download.dir`, or of a job's output, such as
`r.install` of `r = use rule.cmake`, it is a directory or file inside that
artifact; below a workspace path, it is a workspace path:
`dir / "build/cmake"`.

`/` applies left to right, so `p / "a" / "b"` is `p / "a/b"`, and it binds
tighter than `+`, the comparisons and `&&` and `||`:
`[p / "a"] + [p / "b"]` needs no parentheses. `jolt fmt` writes it with one
space on each side.

Each of these is an evaluation error naming the location of the `/`:

| Written | Why |
| --- | --- |
| `p / "/usr/include"` | The right side is absolute. |
| `p / ""`, `p / "a//b"`, `p / "a/"` | The right side is empty or has an empty part. |
| `p / "../c"` | The right side has a `..` part: `/` names a path below `p`. |
| `p / p`, `p / 1` | The right side isn't a string (`expected string, found path`). |
| `"src" / "a"` | The left side isn't a path. |

Evaluation reads no files, so it doesn't check that `p / s` exists. A job
whose input names a path that doesn't exist fails, with an error naming the
job, the path and, for a path into a dependency's artifact, the dependency
and its artifact:

```
blake3@linux-amd64-gcc cmake.configure: the artifact "download" of the dependency "blake3_src" has no "tree/cc/"
```

Next: [Expressions and functions](expressions.md).
