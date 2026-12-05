# Common recipes

## A library, its tests and an application

```text
ws/
├── jolt.workspace
├── jolt.build              # preset and default task
├── rules/
│   └── system.rules        # googletest, from the machine
├── net/
│   ├── jolt.build          # net, net.tests, net.check
│   ├── include/net/*.h
│   ├── src/*.cpp
│   └── tests/*.cpp
└── app/
    ├── jolt.build          # app
    └── src/*.cpp
```

```jolt
# jolt.workspace
workspace {
  default_config = linux-amd64-gcc
  rules          = "rules"
}

config linux-amd64-gcc {
  os        = "linux"
  arch      = "amd64"
  toolchain = "gcc"
}
```

```jolt
# jolt.build
# The C++ settings of our own code.
preset project.cxx {
  cxx.std      = "c++23"
  cxx.warnings = "error"
}

task default {
  requires = [app, net.check]
}
```

```jolt
# rules/system.rules
syslib googletest { libs = ["gtest"] }
```

```jolt
# net/jolt.build
# The networking library.
task net {
  use rule.cxx.library
  use preset.project.cxx
  cxx.sources = glob("src/*.cpp")
  cxx.headers = glob("include/**/*.h")
  export headers { incpaths = ["include"] }
}

# The unit tests of net, a googletest program with its own main().
task net.tests {
  use rule.cxx.executable
  use preset.project.cxx
  requires    = [net, syslib.googletest]
  cxx.sources = glob("tests/*.cpp")
}

# Runs the unit tests: jolt build net.check, or a subset with
# jolt build net.check:filter='Socket*'.
task net.check {
  param filter: string = "*"
  requires = [net.tests]
  use rule.googletest.run { filter = filter }
}
```

```jolt
# app/jolt.build
task app {
  use rule.cxx.executable
  use preset.project.cxx
  requires    = [net]
  cxx.sources = glob("src/*.cpp")
}
```

`jolt build` builds the application and runs the tests. The test run is
cached like any job: it runs again only when the test program, or the
filter, changes. A failing test fails the build, which names it, and its
output is shown. See [googletest programs](googletest.md).

## Code generated from .proto files

The `examples/protobuf` workspace of the Jolt repository downloads
protobuf, builds it with its CMake build, and generates C++ from a
`.proto` file with the resulting `protoc`:

```jolt
# third_party/protobuf/jolt.build
# protobuf 3.21.12, downloaded pinned by its SHA-256 and built with its own
# CMake build.
task protobuf_src {
  use rule.http.get
  http.url    = "https://github.com/protocolbuffers/protobuf/releases/download/v21.12/protobuf-cpp-3.21.12.tar.gz"
  http.sha256 = "4eab9b524aa5913c6fffb20b2a8abf5ef7f95a80bc0701f3a6dbb4c607f73460"
  http.strip  = 1
}

task protobuf {
  use rule.cmake
  requires       = [protobuf_src]
  cmake.srcdir   = protobuf_src.download.dir
  cmake.options  = ["protobuf_BUILD_TESTS=OFF", "protobuf_WITH_ZLIB=OFF"]
  cmake.libs     = ["protobuf"]
  cmake.programs = ["protoc"]
}
```

```jolt
# rules/proto.rules
# C++ code generated from .proto files with protoc, the program of the
# protobuf task. It provides the generated sources, headers and their
# directory as sources, headers and incpaths.
rule proto.cxx {
  param protos: list<path>
  tool protoc = task protobuf@exec

  for each p in protos {
    job {
      inputs  = [p]
      outputs = ["gen/", "gen/${p.stem}.pb.cc", "gen/${p.stem}.pb.h"]
      run     = ["${protoc}", "--cpp_out=${out}/gen", "-I", p.dir, p]
    }
  }
  provides sources += outputs(".pb.cc")
  provides headers += outputs(".pb.h")
  provides incpaths += outputs("gen/")
}
```

```jolt
# greeting/jolt.build
# A library that keeps a greeting in a protobuf message. Its API,
# greeting/greeting.h, doesn't expose the generated code.
task greeting {
  requires = [protobuf]
  pb = use rule.proto.cxx { protos = ["proto/greeting.proto"] }
  use rule.cxx.library { use pb }
  cxx.sources = ["src/greeting.cpp"]
  cxx.headers = ["include/greeting/greeting.h"]
  cxx.libs    = ["pthread"]

  export headers {
    incpaths = ["include"]
  }
}
```

```jolt
# app/jolt.build
task app {
  use rule.cxx.executable
  requires    = [greeting]
  cxx.sources = ["main.cpp"]
}

task default {
  requires = [app]
}
```

- `greeting` requires `protobuf`, so its compiles see protobuf's installed
  headers and `app` links `libgreeting.a` and then `libprotobuf.a`, which
  `greeting` passes on.
- `rule.proto.cxx` runs before `rule.cxx.library`. Its use is assigned to
  the result `pb`, and `use pb` in the use block of `rule.cxx.library`
  appends the generated sources, headers and include directory to that
  rule's `sources`, `headers` and `incpaths`.
- A changed `.proto` file reruns `protoc`, the compiles of `greeting`, its
  archive and the link, but not protobuf's CMake build. The download runs
  once and is reused by every later build and configuration.
- It needs `cmake` and `ninja` on the machine.

## A generator for a cross build

When you build for another target, a code generator must still run on the
build machine. `@exec` on the `tool` line, as in `proto.cxx`
above, builds the tool for the execution platform of the jobs that run
it. With a configuration for an ARM board whose `exec` is `linux`/`amd64`,
`protoc` is built for `linux`/`amd64` while `greeting` is compiled for
the board. A `requires` entry can switch configuration the same way:
`requires = [codegen@exec]`.

## Package recipes from a pinned archive

Instead of copying recipes for zlib or OpenSSL into every workspace,
name one archive of package recipes in `jolt.workspace`, pinned by its
SHA-256:

```jolt
# jolt.workspace
workspace {
  default_config = linux-amd64-gcc
  include        = [{ url = "https://example.com/pkgs/rev1.tar.gz", sha256 = "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08" }]
}
```

```jolt
# app/jolt.build
task app {
  use rule.cxx.executable
  requires    = [zlib]
  cxx.sources = ["main.cpp"]
}
```

- The archive is a workspace of its own, with a `jolt.workspace` at its
  root or in its one top-level directory. Its tasks are required by their
  own names.
- The first build fetches it and keeps it in the local cache; later
  builds, also of other checkouts, work without network access.
- To move to a new revision, change `url` and `sha256`. Only the jobs
  whose recipes or sources changed are built again.
- To change one package, define a task of the same name in your own
  workspace: `zlib/jolt.build` with `task zlib` replaces the archive's
  `zlib` for every task that requires it, the archive's own included, and
  Jolt prints a note naming both definitions.

See [Remote includes](../reference/workspace.md#remote-includes) for
every rule.

### Another version of an included package

To keep the collection's recipe and change only what it downloads,
override its task instead of replacing it:

```jolt
# jolt.build
override task zlib.src {
  http.url    = "https://example.org/zlib-1.3.1.tar.gz"
  http.sha256 = "9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23"
}
```

Every task that requires `zlib.src`, the collection's own included,
builds from zlib 1.3.1; the task's other values stay as the collection
wrote them. `override task zlib { cmake.options += ["ZLIB_COMPAT=ON"] }`
adds a CMake option the same way. See
[Overriding included tasks](../language/overrides.md).

## Debug and release builds

Give a task a parameter and switch on it:

```jolt
task app {
  param debug: bool = false
  use rule.cxx.executable
  cxx.sources = glob("src/*.cpp")
  switch debug {
    case true {
      cxx.optimize = "none"
      cxx.defines  = ["APP_DEBUG"]
    }
    case false { cxx.optimize = "speed" }
  }
}
```

`jolt build app:debug=true` puts the result in
`.jolt/out/<config>/app+debug=true/`, next to the default build's
`app/`; both stay cached.

A parameter applies to its task only. To build a dependency differently
too, bind it in the `requires` entry (`requires = [net { debug = debug }]`)
or use a configuration attribute that every task reads.

> TODO(docs): binding a dependency's parameter from the requiring task's
> own parameter, as in `net { debug = debug }`, isn't shown by any
> scenario of DSL-007; confirm that a `requires` binding may read the
> task's parameters.
