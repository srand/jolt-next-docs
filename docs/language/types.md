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

Paths can also name files that a job produces, such as the generated
sources a code generator provides to a C++ rule; those stay symbolic until
the job runs. See [Rules and jobs](../rules/writing-rules.md).

Next: [Expressions and functions](expressions.md).
