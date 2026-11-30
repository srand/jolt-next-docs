# Expressions and functions

The right-hand side of an assignment is an expression. Expressions are
small on purpose: there are no user-defined functions and no loops other
than over a list, so evaluation always finishes and always gives the same
result (see [No hidden inputs](hermetic.md)).

## String interpolation

`${expression}` inside a string inserts the expression's value. Strings,
ints, bools and paths can be inserted; lists and maps can't.

```jolt
task firmware {
  use rule.cxx.executable
  cxx.sources = glob("src/*.c")
  cxx.defines = ["BOARD_${config.board}", "VERSION=3"]
}
```

In a rule, `${...}` also writes [placeholders](../rules/writing-rules.md#placeholders)
such as `${out}`, which stay symbolic until the job runs.

## Lists and maps

```jolt
task lib {
  use rule.cxx.library
  cxx.sources = ["main.cpp"] + glob("src/*.cpp")
  cxx.defines = ["A", "B=2"]
}
```

`+` joins two lists. A map is written `{ key = value }`, with keys as names
or quoted strings: `{ LEVEL = "2" }`, `{ "Accept" = "application/zip" }`.

## Operators

| Operator | Meaning |
| --- | --- |
| `p / s` | The path below the path `p` that the relative string `s` names, as `src.dir / "c"`; binds tighter than `+`. See [the path operator](types.md#the-path-operator). |
| `a + b` | Concatenation of two lists. |
| `x in xs` | `true` if the list `xs` holds `x`. |
| `a == b`, `a != b` | Equality of two values of one type. |
| `a && b`, `a \|\| b`, `!a` | Boolean and, or, not. |
| `cond ? a : b` | `a` if `cond` is `true`, otherwise `b`. |
| `a.b` | Member access: a path's `stem`, `ext`, `dir` or `name`, a configuration attribute `config.os`, a dependency's artifact field `lib.headers.incpaths`. |
| `xs[i]`, `m[k]` | Indexing. |
| `f(a, b)` | A call of a built-in function. |
| `( ... )` | Grouping. |

## Indexing

`xs[i]` is the element of list `xs` at the int `i`, counting from 0. `m[k]`
is the value of map `m` at the string `k`. With
`programs = ["protoc", "protoc-gen-cpp"]` and `counts = { a = 1, b = 2 }`:

| Expression | Value |
| --- | --- |
| `programs[0]` | `"protoc"` |
| `programs[1]` | `"protoc-gen-cpp"` |
| `counts["b"]` | `2` |
| `programs[2]` | error: the index 2 is outside the list, whose length is 2 |
| `counts["c"]` | error: the map has no key `"c"`; its keys are `"a"`, `"b"` |

An index binds tighter than every operator and applies left to right with
member access and calls, as in `deps.cmake.prefix[0]` and
`outputs(".a")[0]`.

## Comprehensions

A **list comprehension** `[for x in xs if cond: expr]` maps and filters a
list. A **map comprehension** `{for x in xs if cond: key = value}` builds a
map; its key is an expression that must give a string, and its entries are
ordered by key. The `if` part may be left out of both.

| Expression | Value |
| --- | --- |
| `[for f in ["a.cpp", "b.h", "c.cpp"] if ends_with(f, ".cpp"): replace(f, ".cpp", ".o")]` | `["a.o", "c.o"]` |
| `{for p in ["protoc", "protoc-gen-cpp", "README"] if p != "README": p = "bin/${p}"}` | `{ protoc = "bin/protoc", "protoc-gen-cpp" = "bin/protoc-gen-cpp" }` |

Two elements that give the same key are an error naming the key. The
builtin CMake rule, for example, maps each program a project installs to
its file with `{for p in programs: p = outputs("install/bin/${p}")}`.

## Built-in functions

| Function | Returns |
| --- | --- |
| `glob(pattern, ...)` | The files below the workspace that match any of the patterns, as a sorted `list<path>`. |
| `join(list, sep)` | The strings of `list` joined with `sep`. |
| `replace(s, from, to)` | `s` with every occurrence of `from` replaced by `to`. |
| `split(s, sep)` | The parts of `s` between occurrences of `sep`, as a `list<string>`. |
| `starts_with(s, prefix)` | `true` if `s` starts with `prefix`. |
| `ends_with(s, suffix)` | `true` if `s` ends with `suffix`. |
| `filter_ext(list, ext)` | The strings or paths of `list` whose name ends with `ext`. |
| `unique(list)` | `list` without repeated elements, keeping the first of each. |
| `sorted(list)` | A list of strings, paths or ints of one type, sorted. |

In a rule, `outputs(suffix)` also returns the outputs of the rule's jobs
declared so far that end with `suffix`. See
[Rules and jobs](../rules/writing-rules.md#outputs).

### glob

```jolt
task lib {
  use rule.cxx.library
  cxx.sources = glob("src/**/*.cpp", "gen/*.cc")
  cxx.headers = glob("include/**/*.h")
}
```

- Patterns are relative to the directory of the file, like any path, and
  can't leave the workspace.
- `*` matches any run of characters and `?` one character, within one path
  part. `**` matches any number of directories, including none.
- Only files match, never directories. Symbolic links are never followed.
- The result is sorted, so it is the same on every machine.
- The result is an influence of every job of the task that called `glob`:
  adding a file that matches, such as `src/c.cpp`, changes those jobs'
  fingerprints.

`glob` is the only way a recipe reads the file system.

Next: [Tasks, parameters and dependencies](tasks.md).
