# Per-file values

Sometimes one source file needs a different define or flag than the rest.
A `file` block sets values for the files that match its pattern:

```jolt
task net {
  use rule.cxx.library
  cxx.sources = glob("src/**/*.cpp")
  cxx.defines = ["NET_STATIC"]
  file "src/fast_path.cpp" {
    cxx.defines += ["NET_FAST"]
    cxx.flags   += ["-O3"]
  }
  file "src/legacy/*.cpp" { cxx.defines += ["LEGACY_API"] }
}
```

The compile of `src/fast_path.cpp` gets the defines `NET_STATIC` and
`NET_FAST` and the extra flag `-O3`; the files below `src/legacy/` get
`LEGACY_API`; every other file gets just `NET_STATIC`.

- The pattern is relative to the task's recipe directory and is matched
  against the sources the task's rules receive (`sources` for the builtin
  C/C++ rules), whether from task scope, a use block or a result. Glob
  patterns are allowed.
- Inside a file block, a param is set by its task-scope address, as in the
  task body (`cxx.defines`); a short name such as `defines` is an error.
- `+=` extends the task-wide value for the matching files; `=` replaces it
  for them.
- When several file blocks match a file, they apply in the order they are
  written, so a later `=` wins:

  ```jolt
  task net {
    use rule.cxx.library
    cxx.sources = glob("src/**/*.cpp")
    cxx.defines = ["NET_STATIC"]
    file "src/legacy/*.cpp" { cxx.defines += ["LEGACY_API"] }
    file "src/legacy/old.cpp" { cxx.defines = ["ONLY_OLD"] }
  }
  ```

- A pattern that matches none of the task's sources is an error naming the
  pattern, so a renamed file can't silently lose its settings.
- Patterns also match generated sources that a rule receives from an
  earlier rule, through task scope or a
  [result](data-flow.md#provides-one-rule-feeds-the-next)
  (`sources = pb.sources`), by the generated file's path relative to its
  job's output directory. With the `proto.cxx` rule,
  `file "gen/*.pb.cc" { cxx.flags += ["-Wno-unused"] }` applies to the
  generated sources.
- A file block in a [component](classes.md) applies to every task the
  component generates whose sources contain a matching file.

## Which params can vary per file

Only params that a rule marks `per_file` can be set in a file block. The
builtin C/C++ rules mark `cxx.defines`, `cxx.incpaths`, `cxx.flags`,
`cxx.cflags` and `cxx.language`. Setting any other param in a file block,
such as `cxx.ldflags`, is an error saying it can't vary per file.

`cxx.language` per file compiles a source with an unusual extension:

```jolt
task lib {
  use rule.cxx.library
  cxx.sources = glob("src/*.c") + ["src/gen.inc"]
  file "src/gen.inc" { cxx.language = "c++" }
}
```

A rule marks its own params with `per_file`, as in
`param defines: list<string> per_file`, set per file at its task-scope
address. A `per_file` param of a rule of another family that receives an
address in its use block (`defines = cxx.defines`) receives each source's
per-file value of it too.

> TODO(docs): DSL-012 says the pattern is matched against "the sources
> the task's rules receive (sources for the builtin C/C++ rules)". It doesn't say which
> param holds the sources for a workspace rule, or how a rule's job is tied
> to "its" file, so per-file params in workspace rules aren't documented
> further here.

## Fingerprints

A per-file value influences only the jobs of the matching files. Changing
`NET_FAST` above rebuilds the compile of `src/fast_path.cpp` (and the
archive and links that use it), and no other compile.

Next: [Presets](presets.md).
