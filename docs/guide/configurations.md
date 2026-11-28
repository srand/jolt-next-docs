# Configurations and toolchains

## Configurations

A **configuration** is a named set of attributes in `jolt.workspace` that
says what to build for: target OS, architecture and toolchain, optionally
a toolchain version and a sysroot, any attributes of your own, and the
execution platform its jobs run on.

```jolt
workspace {
  default_config = linux-amd64-gcc
}

config linux-amd64-gcc {
  os                = "linux"
  arch              = "amd64"
  toolchain         = "gcc"
  toolchain.version = "14"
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

| Attribute | Required | Meaning |
| --- | --- | --- |
| `os` | yes | `linux`, `macos`, `windows` or `none` (bare metal). |
| `arch` | yes | `amd64`, `arm64`, `armv6m`, `armv7m`, `armv7em`, `armv8m.main`, `riscv32`, `riscv64` or `xtensa`. |
| `toolchain` | yes | `gcc`, `clang` or `msvc`. |
| `toolchain.version` | no | The toolchain version a machine must have to run the jobs. |
| `toolchain.task` | no | A task that provides the toolchain; see [below](#a-toolchain-from-a-task). |
| `sysroot` | no | The sysroot every compile and link passes with `--sysroot`. |
| `exec { os, arch }` | for `os = "none"` | The execution platform: the OS and architecture the configuration's jobs run on. Defaults to the configuration's own. |
| anything else | no | Your own attributes, such as `board`, read as `config.board`. |

The values of `os`, `arch` and `toolchain` must come from the lists above;
anything else is an error naming the configuration, the attribute and the
value. A configuration missing one of them is an error too.

> TODO(docs): DSL-005 doesn't say whether `sysroot` is a workspace path
> or a path on the machine, or relative to what. The example above assumes
> a path relative to `jolt.workspace`.

### Choosing a configuration

`jolt build app@linux-arm64-clang` builds in that configuration;
`jolt build app` uses `default_config`. One build may ask for several,
which build in parallel as separate task instances:

```sh
jolt build app@linux-amd64-gcc app@linux-arm64-clang
```

Without `default_config`, a build uses the builtin configuration `host`,
which describes your machine: its OS and architecture, and on Linux and
macOS the toolchain that `cc` on your `PATH` belongs to (or else gcc, then
clang). The build prints the toolchain it chose. If none is found, the
error suggests setting `default_config`.

Naming a configuration that isn't defined is an error naming it.

### Running jobs

A job runs on your machine only if the machine's OS and architecture are
the job's execution platform and it has the job's toolchain (with
`toolchain.version`, if set). Otherwise the job fails with an error naming
what it needs and what the machine has. A
[toolchain from a task](#a-toolchain-from-a-task) needs no installed
toolchain, only the execution platform.

Dependencies inherit the configuration of the task that requires them.
A `requires` entry or a tool can switch it, with `[config = <name>]` or
`[config = exec]`; see [Tasks](../language/tasks.md#dependencies-requires)
and [Tools](../rules/tools-and-hosts.md#tools).

### What a configuration change rebuilds

The fingerprint of every job includes the configuration's OS,
architecture and toolchain identity, and the other attributes its task
reads, not the configuration's name. See
[Switch and configuration reads](../language/switch.md#reads-decide-what-rebuilds).

## Toolchains installed on the machine

By default a configuration uses a toolchain installed on the machine that
runs the job. Its **identity**, which is part of every compile and link
fingerprint, covers the toolchain kind and version, the content of the
driver and the programs it runs (such as `cc1plus`, `as` and `ld`), the
files of its default include directories and of the sysroot, and its C
and C++ runtime files. Upgrading the compiler therefore rebuilds what it
compiled; your checkout path or user name never does.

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
saying so.

## A toolchain from a task

A configuration can use a toolchain that a task provides, such as an SDK
downloaded or unpacked by a job, instead of one installed on the machine.
The task exports a `toolchain` artifact:

```jolt
task arm-sdk {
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

```jolt
config linux-arm64-sdk {
  os             = "linux"
  arch           = "arm64"
  toolchain      = "gcc"
  toolchain.task = "arm-sdk"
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
- The configuration's `toolchain` must equal the export's `kind`.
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
task poky-sdk {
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
