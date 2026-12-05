# Files and syntax

## The four kinds of files

| File | Where | Holds |
| --- | --- | --- |
| `jolt.workspace` | The workspace root, exactly one | One `workspace` block and any number of `config` blocks. See [jolt.workspace](../reference/workspace.md). |
| `jolt.build` | Any directory, at most one per directory | `task`, `component`, `preset` and `override task` blocks. These files are the **recipes**. |
| `*.rules` | The workspace's rules directory | `rule`, `host`, `syslib` and `toolchain` definitions. See [Writing rules](../rules/writing-rules.md) and [Named toolchains](../guide/configurations.md#named-toolchains). |
| `*.classes` | The workspace's rules directory | `class` definitions. See [Classes and components](classes.md). |

The rules directory is named by `rules` in the `workspace` block:

```jolt
workspace {
  default_config = linux-amd64-gcc
  rules          = "build/rules"
}
```

`rules` may also list several directories, as
`rules = ["build/rules", "tools/rules"]`; each holds rules of the
workspace (see
[Rules directories](../reference/workspace.md#rules-directories)). Only
the files directly in a rules directory are read, not those of its
subdirectories.

A rule defined in `build/rules/pb.rules` is then used as
`rule.pb`, a class in `build/rules/cxx.classes` as `class.<name>`, and
a host program as `host.<name>`. Builtin rules shipped with Jolt, such as
`rule.cxx.library`, are referenced the same way. A workspace definition
with the same name as a builtin one is an error.

A `rule` or `class` block in a `jolt.build` is an error: rules and classes
belong in the rules directory.

### What Jolt discovers

On every build, Jolt walks the workspace from its root and finds every file
named exactly `jolt.build`. It skips:

- the output directory `.jolt`, and every directory whose name starts with
  `.`;
- directories listed in `exclude` in the `workspace` block;
- a subdirectory that has its own `jolt.workspace` (it is another
  workspace), unless `include` in the `workspace` block lists it: then it
  is walked from its root with its own `exclude` list, and its recipes
  see its own rules directory (see
  [Including another workspace](../reference/workspace.md#including-another-workspace));
- symbolic links to directories, and a `jolt.build` that is a symbolic
  link.

A directory Jolt can't read fails the build; it is never silently skipped.

## Blocks and statements

Every file uses one syntax. A **block** is a keyword, usually a name, and
a body in braces:

```jolt
task greet {
  use rule.cxx.library
  cxx.sources = glob("src/*.cpp")
}
```

Inside a body, each **statement** starts on its own line; there are no
semicolons. A block that holds a single statement may be written on one
line:

```jolt
task greet {
  use rule.cxx.library
  cxx.sources = glob("src/*.cpp")
  export headers { incpaths = ["include"] }
}
```

Two statements on one line are a syntax error that says each statement
needs its own line.

## Assignments: = and +=

`name = expression` sets a value. `name += list` appends to a list that
came from elsewhere, here from the preset `strict`:

```jolt
preset strict {
  cxx.warnings = "error"
  cxx.flags    = ["-pedantic"]
}

task net {
  use rule.cxx.library
  use preset.strict
  cxx.sources = glob("src/*.cpp")
  cxx.flags  += ["-fno-exceptions"]
}
```

A name may be dotted, as in `cxx.sources`: the dotted name is one name,
the task-scope address of a param of a rule the task uses (the param
`sources` of the rules of the family `cxx`; see
[How values reach rules](data-flow.md)). Where `+=` appends
matters when values come from several places, such as a
[preset](presets.md), a [use block](data-flow.md#values-for-one-rule-only),
a [file block](file-blocks.md) or a [base task](inheritance.md): `=`
replaces what came before, `+=` adds to it.

## Comments

A comment starts with `#` and runs to the end of the line. The comment
lines directly above a `task` or `param` line are its documentation:
`jolt inspect` and the editor's hover show them.

```jolt
# The networking library. Static by default.
task net {
  # Build with TLS support.
  param tls: bool = false
  use rule.cxx.library
  cxx.sources = glob("src/*.cpp") # every source of the library
}
```

## The canonical format

Every recipe file has exactly one canonical format, and the build enforces
it: a file that isn't in canonical format fails the build, like a syntax
error, naming the first line that differs and telling you to run
`jolt fmt`. `jolt fmt` rewrites files into the format; `jolt fmt --check`
lists the files that aren't in it and exits with code 1.

The rules are few:

- Indent by 2 spaces per level. A closing brace is on its own line, at the
  indentation of the line that opened the block. A one-statement block
  written on one line stays on one line, as `name { statement }`.
- **Alignment runs.** Consecutive assignment lines in one block, with no
  blank line, comment line or other statement between them, form a run.
  In a run, names are padded so that the `=` of every `=` and `+=` is in
  the same column, one space after the longest name and its operator:

  ```jolt
  task lib {
    use rule.cxx.library
    cxx.sources  = glob("src/*.cpp")
    cxx.incpaths = ["include"]
    cxx.defines += ["X"]
  }
  ```

  A blank line, a comment line or any other statement (such as `use ...`)
  ends the run, and the next run is aligned on its own.
- Everything else has single spaces between its parts:
  `use rule.cxx.library`, `param debug: bool = false`,
  `tool protoc = task protoc@exec`, `for each p in protos {`,
  `case "linux", "macos" {`.
- In expressions, binary operators (`+`, `==`, `!=`, `&&`, `||`, `in`) and
  the `?` and `:` of a condition have a space on each side, and `!` has
  none after it. Lists are written `[a, b]`, calls `f(a, b)`, maps and
  bindings `{ k = v }`, attributes `[k = v]`, indexes `xs[0]` and
  quantities `12 GiB` and `30 min`.
- A list or map that you wrote with a line break after its opening bracket
  is kept with one element per line, each followed by a comma:

  ```jolt
  task lib {
    use rule.cxx.library
    cxx.sources = ["a.cpp", "b.cpp"]
    cxx.headers = [
      "a.h",
      "b.h",
    ]
  }
  ```

  Otherwise it is written on one line, without a trailing comma. There is
  no line-length limit.
- Comments are kept. A comment after a statement is separated from it by
  one space. String literals are kept exactly as written.
- At most one blank line between statements, none right after an opening
  brace or before a closing brace, none at the start of the file, no
  trailing white space, and exactly one newline at the end.

Formatting never changes what a file means, and formatting a formatted
file changes nothing.

## Syntax errors

A syntax error names the file, line and column, and what was expected
there:

```text
app/jolt.build:3:24: expected "," or "]", found "}"
```

The syntax errors of every recipe parsed so far are reported together, so
one build shows all of them.

Next: [Types and values](types.md).
