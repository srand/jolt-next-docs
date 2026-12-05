# Configurations and toolchains

Example: `examples/configs` in the Jolt repository builds one program in two configurations that differ in an attribute of their own.

## Configurations

A **configuration** is a named set of attributes in `jolt.workspace` that
says what to build for: target OS, architecture and toolchain, optionally
a sysroot, any attributes of your own, and the execution platform its jobs
run on.

```jolt
workspace {
  default_config = linux-amd64-gcc
  rules          = "rules"
}

config linux-amd64-gcc {
  os        = "linux"
  arch      = "amd64"
  toolchain = "gcc14"
}

config linux-arm64-clang {
  os        = "linux"
  arch      = "arm64"
  toolchain = "clang"
  sysroot   = "sysroots/arm64"
}

config cortex-m4-gcc {
  os        = "none"
  arch      = "armv7em"
  toolchain = "gcc"
  board     = "stm32f4"
  exec {
    os   = "linux"
    arch = "amd64"
  }
}
```

where `rules/toolchains.rules` defines the toolchain `gcc14` (see
[Named toolchains](#named-toolchains)):

```jolt
toolchain gcc14 : gcc { version = "14" }
```

| Attribute | Required | Meaning |
| --- | --- | --- |
| `os` | yes | `linux`, `macos`, `windows` or `none` (bare metal). |
| `arch` | yes | `amd64`, `arm64`, `armv6m`, `armv7m`, `armv7em`, `armv8m.main`, `riscv32`, `riscv64` or `xtensa`. |
| `toolchain` | yes | A toolchain: builtin (`gcc`, `clang`, `msvc`, `go` or `rust`) or [defined](#named-toolchains), or a list of them, at most one of each language, as `["gcc14", "go", "rust"]`. |
| `sysroot` | no | The sysroot every compile and link passes with `--sysroot`. |
| `exec { os, arch }` | for `os = "none"` | The execution platform: the OS and architecture the configuration's jobs run on. Defaults to the configuration's own. |
| anything else | no | Your own attributes, such as `board`, read as `config.board`. |

The values of `os` and `arch` must come from the lists above; anything
else is an error naming the configuration, the attribute and the value.
A `toolchain` that isn't builtin or defined is an error naming it and the
toolchains there are; a list with two C/C++ toolchains (or two go or two rust ones),
or an empty list, is an error naming the configuration. A configuration
missing `os`, `arch` or `toolchain` is an error too.

`config.toolchain` reads the kind of the configuration's C/C++ toolchain:
`gcc`, `clang` or `msvc`, also for a defined toolchain such as `gcc14`.

A toolchain's version, drivers and providing task belong to its
definition: `toolchain.version` and `toolchain.task` in a configuration
are errors that say to define a toolchain instead.

> TODO(docs): DSL-005 doesn't say whether `sysroot` is a workspace path
> or a path on the machine, or relative to what. The example above assumes
> a path relative to `jolt.workspace`.

### Build variants: presets for a configuration

A configuration can set rule params for every task built in it with
`use preset.<name>` lines in its block. That is how debug and release
builds are written without each task naming the variant:

```jolt
config linux-amd64-gcc-debug {
  os        = "linux"
  arch      = "amd64"
  toolchain = "gcc"
  use preset.debug
}

config linux-amd64-gcc-release {
  os        = "linux"
  arch      = "amd64"
  toolchain = "gcc"
  use preset.release
}
```

where a `jolt.build` of the workspace defines the
[presets](../language/presets.md):

```jolt
preset debug {
  cxx.optimize   = "debug"
  cxx.debug_info = true
}

preset release {
  cxx.optimize   = "speed"
  cxx.debug_info = false
  cxx.defines   += ["NDEBUG"]
}
```

`jolt build app@linux-amd64-gcc-release` compiles with `-O2 -DNDEBUG` and
without `-g`, and so does every task `app` requires, including the tasks
of [included workspaces](../reference/workspace.md#including-another-workspace).

- The presets apply in the order of the `use preset` lines, before
  everything else a task gets: the values it inherits from a base task,
  the presets of its own `use preset` lines and its own assignments. In
  each of these, `name = value` replaces the configuration's value and
  `name += [...]` appends to it, so a task can still override what it
  needs.
- They are the presets of the `jolt.build` files of the workspace whose
  `jolt.workspace` holds the config block. A name that isn't one of them
  is an error naming the preset, the configuration and the `use` line.
- A value at an address that no rule of a task declares is ignored for
  that task: `cxx.optimize` doesn't concern a task built only with
  `rule.go.executable`. An address that no rule declares at all, builtin
  or of the rules directories of the workspace and the workspaces it
  includes, and that no use block of a task reads (as `${app.level}` in
  `use rule.cxx.executable { defines += ["LEVEL=${app.level}"] }`), is an
  error naming the address, the preset's line and the configuration: it
  catches a typo such as `cxx.optimise`.
- The `use preset` lines of every config block and `exec` block are
  checked once the recipes are discovered, whichever configuration the
  build uses: a typo in the release configuration's presets fails a debug
  build too, and `jolt list`, `jolt inspect` and the editor's diagnostics
  report it, as for an unknown toolchain.
- A `use preset` line isn't an attribute: it defines no `config.<name>`.
  The presets' values reach fingerprints only through the rules that read
  them, so a job whose rules read none of them, such as the job of a rule
  of your own that declares none of their addresses, has the same
  fingerprint in both configurations and is built once.
- The execution platform `<name>.exec` doesn't get the configuration's
  presets. Its `exec` block may have `use preset` lines of its own, which
  apply to the tools built for it:

  ```jolt
  config linux-amd64-gcc-debug {
    os        = "linux"
    arch      = "amd64"
    toolchain = "gcc"
    use preset.debug
    exec {
      os   = "linux"
      arch = "amd64"
      use preset.release
    }
  }
  ```

  Here a code generator required with `@exec` is built optimized, while
  the program is built for debugging. When the execution platform has the
  configuration's own OS and architecture and either block has `use
  preset` lines, `<name>.exec` is a configuration of its own: the tools
  built in it get only the `exec` block's presets, and the builtin
  toolchain of the kind of a toolchain that a task provides.

### Choosing a configuration

`jolt build app@linux-arm64-clang` builds in that configuration;
`jolt build app` uses `default_config`. One build may ask for several,
which build in parallel as separate task instances:

```sh
jolt build app@linux-amd64-gcc app@linux-arm64-clang
```

Without `default_config`, a build uses the builtin configuration `host`,
which describes your machine: its OS and architecture, and the C/C++
toolchain that `host_toolchain` in the workspace block names, or else, on
Linux and macOS, the toolchain that `cc` on your `PATH` belongs to (or
else gcc, then clang). The build prints the toolchain it chose. If none is found, the
error suggests setting `default_config`.

Naming a configuration that isn't defined is an error naming it.

### Running jobs

A job runs on your machine only if the machine's OS and architecture are
the job's execution platform and it has the job's toolchain (of its
definition's version, if it sets one). Otherwise the job fails with an
error naming what it needs and what the machine has. A
[toolchain from a task](#a-toolchain-from-a-task) needs no installed
toolchain, only the execution platform. Nor does a configuration with
`root = task <image>`, whose jobs run inside the image and find their
toolchain there; see
[Running jobs inside an image](containers.md#running-jobs-inside-an-image).

Dependencies inherit the configuration of the task that requires them.
A `requires` entry or a tool can switch it, with `@<name>` or `@exec`,
as on the command line, and a task can pin its own configuration with
`use config.<name>`; see [Tasks](../language/tasks.md#dependencies-requires)
and [Tools](../rules/tools-and-hosts.md#tools). `exec` is reserved and
can't name a configuration.

### What a configuration change rebuilds

The fingerprint of every job includes the configuration's OS,
architecture and toolchain identity, and the other attributes its task
reads, not the configuration's name. See
[Switch and configuration reads](../language/switch.md#reads-decide-what-rebuilds).

## Named toolchains

Jolt has the builtin toolchains `gcc`, `clang` and `msvc` (C/C++), `go` and `rust`.
Define your own in a `*.rules` file of the workspace's rules directory,
based on a builtin toolchain or on another definition, and name it in
configurations:

```jolt
toolchain gcc13 : gcc { version = "13" }
toolchain gcc13x : gcc13 { cxx = "/opt/gcc-13/bin/g++" }
toolchain go123 : go { version = "1.23" }
toolchain rust-musl : rust { target = "x86_64-unknown-linux-musl" }
toolchain poky : gcc { task = poky_sdk }
```

| Setting | Kinds | Meaning |
| --- | --- | --- |
| `version` | all | The version the machine's toolchain must have: equal to the version the driver reports, or a prefix of it that ends before a dot, so `"13"` matches 13 and 13.2.0 but not 130.1. |
| `cc`, `cxx` | gcc, clang | The C and C++ drivers, by path, instead of `gcc`/`g++` or `clang`/`clang++` on `PATH`. Without `cc`, the C driver is the one beside the C++ driver. |
| `cl` | msvc | The compiler driver, by path. |
| `task` | gcc, clang, msvc | The task whose `export toolchain` provides the toolchain; see [A toolchain from a task](#a-toolchain-from-a-task). It decides the drivers, so it can't go with `version`, `cc`, `cxx` or `cl`. |
| `target` | rust | The Rust target triple its jobs build for, instead of the one of the configuration's `os` and `arch`; see [Rust programs](rust.md). |

- A definition's kind is that of the builtin toolchain it is ultimately
  based on; settings it doesn't set come from its base. `gcc13x` above is
  a gcc toolchain of version 13 with the C++ driver `/opt/gcc-13/bin/g++`.
- Without `cxx`, a toolchain with a version is looked for as `g++` on
  `PATH` and, if that one has another version, as `g++-13` (or
  `clang++-13`).
- If no toolchain of the machine matches, the build fails before it
  starts, with an error naming the toolchain, its version and the version
  found. With `jolt build --remote`, the scheduler chooses among the
  workers' toolchains of the definition's version instead.
- Errors name the definition and its file and line: an unknown base (with
  the toolchains there are), a cycle of bases, a name that is already
  builtin or defined, a setting other than those above or one that
  doesn't apply to the kind (a go toolchain sets only `version`, a rust
  toolchain `version` and `target`), and an
  empty version.
- The toolchains an
  [included workspace](../reference/workspace.md#including-another-workspace)
  defines are its own: configurations of the workspace root name the
  root's.

Naming a toolchain by a definition doesn't change its identity: a build
of `gcc13` uses the same toolchain identity, and hits the same cache
entries, as the machine's gcc 13 named any other way.

## Toolchains installed on the machine

By default a configuration uses a toolchain installed on the machine that
runs the job. Its **identity**, which is part of every compile and link
fingerprint, covers the toolchain kind and version, the content of the
driver and the programs it runs (such as `cc1plus`, `as` and `ld`), the
files of its default include directories and of the sysroot, and its C
and C++ runtime files, those its minimal dynamic, shared and static links
read. For clang, when `-stdlib=libc++` works with it, it also covers
libc++'s include directories and runtime files, whatever `-stdlib` a task
uses. Upgrading the compiler therefore rebuilds what it compiled; your
checkout path or user name never does.

The `as` and `ld` that a gcc or clang of the machine runs by name, and
the archiver `ar` that `cxx.archive` runs (and CMake and Meson are given),
each also with the target as a prefix (`x86_64-linux-gnu-ar`), are those
of its program directories (`-print-search-dirs`) and of its drivers'
directories, both as named or found on `PATH` (`/usr/bin` for
`/usr/bin/clang++`) and as their links resolve (`/usr/lib/llvm-21/bin`),
never those of your shell's `PATH`: in a `nix-shell`, where `ld` on `PATH`
is Nix's wrapper script and `ar` Nix's, the machine's clang still links
with `/usr/bin/ld` and archives with `/usr/bin/ar`, and the toolchain's
identity is the same as outside it. Ubuntu's gcc, whose target is
`x86_64-linux-gnu`, archives with `/usr/bin/x86_64-linux-gnu-ar`.

### Nix toolchains

When the C++ driver found on `PATH` is a file in `/nix/store`, as in a
`nix-shell` with Nix's cc-wrapper, the toolchain is a **Nix toolchain**:

- Its store paths are the closures (as `nix-store --query --requisites`
  reports them) of its drivers, its archiver and every store path its Nix
  variables name. Every job of the configuration can read them, read-only;
  no other path of `/nix/store` is readable.
- Its Nix variables, those that cc-wrapper and bintools-wrapper read
  (`NIX_CFLAGS_COMPILE`, `NIX_LDFLAGS`, `NIX_HARDENING_ENABLE`, the
  `NIX_CC_WRAPPER_*` variables and so on), are passed into every job.
- Its identity is its kind, version, the names of its store paths and its
  Nix variables. Two machines in the same `nix-shell` compute the same
  fingerprints; a `shell.nix` that pins another library gives another
  identity and rebuilds.
- [System libraries](system-libraries.md) also resolve in the `-L`
  directories of `NIX_LDFLAGS`, so `syslib openssl` finds the shell's
  OpenSSL.

`nix-store` must be on `PATH`; if it isn't, the jobs fail with an error
saying so. With `jolt build --remote`, the client computes a Nix
toolchain's identity itself and its jobs run on workers with Nix (see
[Building in a Nix shell](../remote-builds.md#building-in-a-nix-shell)).

## A toolchain from a task

A configuration can use a toolchain that a task provides, such as an SDK
downloaded or unpacked by a job, instead of one installed on the machine.
The task exports a `toolchain` artifact:

```jolt
task arm_sdk {
  use rule.http.get
  http.url    = "https://downloads.example.com/arm-sdk-13.2.tar.gz"
  http.sha256 = "0000000000000000000000000000000000000000000000000000000000000000"
  http.strip  = 1
  export toolchain {
    kind    = "gcc"
    cc      = "tree/bin/aarch64-linux-gnu-gcc"
    cxx     = "tree/bin/aarch64-linux-gnu-g++"
    ar      = "tree/bin/aarch64-linux-gnu-ar"
    sysroot = "tree/aarch64-linux-gnu/libc"
  }
}
```

A toolchain defined with `task` in the rules directory names it, and the
configuration names the toolchain:

```jolt
toolchain arm : gcc { task = arm_sdk }
```

```jolt
config linux-arm64-sdk {
  os        = "linux"
  arch      = "arm64"
  toolchain = "arm"
  exec {
    os   = "linux"
    arch = "amd64"
  }
}
```

(Replace the URL and the SHA-256 with your SDK's.)

- `kind` is `gcc`, `clang` or `msvc`. For gcc and clang the export names
  `cc`, `cxx` and `ar`, and optionally `sysroot`; for msvc, `cl`, `link`,
  `lib`, `incpaths` and `libpaths`. A missing field is an error.
- Paths are relative to the outputs of the task's jobs, here the `tree/`
  that the download unpacks.
- The kind of the toolchain definition, here gcc, must equal the export's
  `kind`.
- The toolchain task is built for the execution platform. Every compile,
  archive and link of the configuration waits for its `toolchain` artifact
  only, runs the drivers it names, with `--sysroot` if it names a sysroot,
  and can read it in its sandbox.
- The toolchain's identity is its kind and the fingerprints of the jobs
  that produce the artifact, so it is known without downloading anything.
  A new SDK tarball changes it and rebuilds. Any machine with the execution
  platform can run the jobs, with no compiler installed.

> TODO(docs): DSL-016's scenarios unpack the SDK with a job of a workspace
> rule; that `export toolchain` paths may point into the `tree/` of
> `rule.http.get`, as above, follows from "relative to the outputs of the
> task's jobs" but no scenario covers it.

## Environment variables from a task

A task can give environment variables to the jobs of every task that
requires it, directly or through others (except through a private
dependency), with `export env`:

```jolt
task poky_sdk {
  use rule.http.get
  http.url    = "https://downloads.example.com/poky-sdk.tar.gz"
  http.sha256 = "0000000000000000000000000000000000000000000000000000000000000000"
  export env {
    PATH                  += ["${root}/tree/bin"]
    PKG_CONFIG_SYSROOT_DIR = "${root}/tree/sysroots/cortexa53-poky-linux"
  }
}
```

- `NAME = "value"` sets a variable; `LIST += [...]` adds entries, joined
  with the OS's path separator and placed before the variable's other
  value. Entries of earlier dependencies come first, and all exported
  `PATH` entries come before the `PATH` the sandbox sets.
- `${root}` is the directory where the outputs of all the exporting task's
  jobs are staged together, filled in on the machine that runs the job.
- Two dependencies that set one variable with `=` to different values are
  an error naming both. Exporting a variable the sandbox sets itself
  (`HOME`, `TMPDIR`, `LANG`, `TZ`, `USER`, ...) or setting `PATH` with `=`
  is an error.
- The variables are part of the exporting task's artifact, so changing
  them rebuilds the jobs that get them.

The variables that a configuration's toolchain task exports apply to every
job of every task in that configuration, without a `requires` entry.

Next: [CMake projects](cmake.md).
