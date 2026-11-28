# Named artifacts and dependencies

A task publishes its results as **named artifacts**. A library built with
`rule.cxx.library` has a `headers` artifact and an `archive` artifact (or
`shared`, for a shared library); an executable has a `bin` artifact; a
download has a `download` artifact. Each named artifact is produced by the
jobs that make it and cached separately, so a task that needs only the
headers of a library never waits for, or downloads, its archive.

An artifact has **fields**. The `headers` artifact of a C/C++ library, for
example, has `files` (the header files), `incpaths` (the include
directories) and `defines`. The [reference](../reference/builtin-rules.md)
lists the artifacts and fields of every builtin rule.

## Adding to an artifact with export

`export <name> { ... }` in a task adds to a named artifact that one of its
rules defines, or defines a new one:

```jolt
task greet {
  use rule.cxx.library
  cxx.sources = glob("src/*.cpp")
  cxx.headers = glob("include/**/*.h")
  export headers {
    incpaths = ["include"]
    defines  = ["GREET_API=1"]
  }
}
```

The values take the types the rule declares for the fields, so
`"include"` becomes the path `greet/include`. A task's export blocks apply
right after the rule's own export block, so the rule sees them: a C/C++
library's own compiles use the include paths of its `headers` export too.

## Reading dependencies in rules: deps

A rule reads the artifacts of its task's dependencies as
`deps.<artifact>.<field>`, collected over all of the task's `requires`
entries in dependency order. `rule.cxx.executable` compiles with
`deps.headers.incpaths` and links `deps.archive.files`; that is how the
task `hello` that requires `greet` gets `-I` for `greet/include` and links
`libgreet.a`. See [Rules and jobs](../rules/writing-rules.md).

A job waits only for the dependency artifacts that its rule reads. A
compile reads `deps.headers` and so waits for the headers of the
dependencies; a link reads `deps.archive` and waits for their archives.

### Transitive artifacts and private dependencies

The `headers`, `archive` and `cmake` artifacts are **transitive**: a task
sees those of its dependencies' dependencies too. If `app` requires `lib`
and `lib` requires `base`, `app` compiles with the include paths of `base`
and links its archive, in the right order.

A **private** dependency isn't passed on:

```jolt
task lib {
  use rule.cxx.library
  requires    = [base, private zlib]
  cxx.sources = glob("src/*.cpp")
}
```

A task that requires `lib` sees the headers of `lib` and `base`, but no
path of `zlib`. Other artifacts, such as `download`, are never transitive:
only tasks that require the producing task directly see them.

## Reading one dependency in a task: `<task>.<artifact>.<field>`

In a task body, `<task>.<artifact>.<field>` reads one field of one named
artifact of a **direct** dependency, with the field's own type, not
collected into a list. The typical use is building a downloaded source
tree:

```jolt
task protobuf_src {
  use rule.http.get
  http.url    = "https://github.com/protocolbuffers/protobuf/releases/download/v21.12/protobuf-cpp-3.21.12.tar.gz"
  http.sha256 = "4eab9b524aa5913c6fffb20b2a8abf5ef7f95a80bc0701f3a6dbb4c607f73460"
  http.strip  = 1
}

task protobuf {
  use rule.cmake
  requires     = [protobuf_src]
  cmake.srcdir = protobuf_src.download.dir
  cmake.libs   = ["protobuf"]
}
```

`protobuf_src.download.dir` is the path of the unpacked tree in the
`download` artifact of `protobuf_src`. The configure job of `protobuf` waits
for that artifact only, and the fingerprint of the job that produced it is
part of its fingerprint.

- A dotted task name is resolved by the longest match: with
  `requires = [jolt, jolt.lib]`, `jolt.lib.headers.incpaths` reads the
  headers of `jolt.lib`.
- A `requires` entry added by a class or component counts as direct.
- Rules can't use this form; a rule reads `deps.<artifact>.<field>`.

Each of these is an error naming its location:

- the task exists but isn't in `requires`;
- the dependency has no artifact of that name (the error lists the
  artifacts it has);
- the artifact has no such field (the error lists its fields);
- the same task is a direct dependency through two `requires` entries.

Because a dependency's name becomes readable in the task body, a
dependency may not be named like something else the body can read: a param
of the task's rules, `deps`, `exports` or `config`, or a name whose first
part is one of those. Such a clash is an error naming the dependency, the
other name and the location of the `requires` entry.

> TODO(docs): with family-prefixed params (`cmake.srcdir`), it is unclear
> which dependency names clash. DSL-009 scenario S11 still uses a task
> named `srcdir` next to `rule.cmake`, from before the prefix; with the
> prefix, a dependency named `cmake` (the first part of `cmake.srcdir`)
> looks like the clash the rule means.

Next: [Switch and configuration reads](switch.md).
