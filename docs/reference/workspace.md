# jolt.workspace

`jolt.workspace` marks the workspace root. It holds exactly one
`workspace` block and any number of `config` blocks.

```jolt
workspace {
  default_config = linux-amd64-gcc
  rules          = "build/rules"
  exclude        = [
    "third_party/vendor-checkout",
    "build",
  ]
}

config linux-amd64-gcc {
  os        = "linux"
  arch      = "amd64"
  toolchain = "gcc"
}
```

A file with no `workspace` block, or more than one, is an error naming
the file.

## The workspace block

| Setting | Type | Meaning |
| --- | --- | --- |
| `default_config` | a configuration name | The configuration of build requests without `@<config>`. Without it, the builtin configuration `host` is used. |
| `rules` | string | The directory, relative to the workspace root, that holds the workspace's `*.rules` and `*.classes` files. |
| `exclude` | list of strings | Directories, relative to the workspace root, that recipe discovery doesn't walk. |
| `include` | list of strings | Directories, relative to the workspace root, each holding another project's `jolt.workspace`, whose recipes are part of the build. See [Including another workspace](#including-another-workspace). |
| `cache { url = ... }` | block | The address of the shared cache. Must be `https://`. |
| `scheduler { url = ... }` | block | The address of the build cluster's scheduler. Must be `https://`. |
| `ca` | string | A PEM file, relative to the workspace root, with certificates to trust in addition to the OS's root certificates. |
| `nix { shell = ... }` | block | The Nix shell of the build's Nix environment, a file relative to the workspace root, such as `shell.nix`. See [Building in a Nix shell](../remote-builds.md#building-in-a-nix-shell). |

A `url` that isn't `https://` is an error: Jolt never talks to a cache or
scheduler in clear text. A `url` without a port means port 443.

With `nix { shell = "shell.nix" }`, every build has a Nix environment,
whether or not you run `jolt` inside `nix-shell`: Jolt dumps the shell with
`nix-shell --pure shell.nix --run 'env -0'`, keeps the dump in the local
cache under the shell's derivation path, and resolves host programs,
system libraries and the toolchain through the shell's variables. A `nix`
block without `shell`, or a `shell` that is absolute or points outside the
workspace root, is an error naming the setting `nix.shell` and its line.
Only the `jolt.workspace` at the root of the build counts; an included
workspace's `nix` block is checked but has no effect.

With `cache { url = ... }`, `jolt build` looks up, downloads and uploads
artifacts in that shared cache, over TLS 1.3, verifying its certificate
against the OS's root certificates plus those in `ca`; see
[The shared cache](../shared-cache.md).

> The build cluster is being built; `scheduler` has no effect yet.

## Including another workspace

A third-party project that is itself built with Jolt, such as a git
submodule in `third_party/lib` with its own `jolt.workspace` and
`jolt.build` files, is built from its own recipes by listing it in
`include`:

```jolt
workspace {
  default_config = linux-amd64-gcc
  rules          = "rules"
  include        = ["third_party/lib"]
}
```

`third_party/lib` is then an **included workspace**:

- Its recipes are part of the build. Jolt walks it from its root, with its
  own `exclude` list, and never walks its `.jolt`. An included workspace
  may include others in turn, relative to its own root.
- Its tasks are named, required and requested by their own names:
  `requires = [lib]`, `jolt build lib`. Task names are unique across the
  workspace and every included workspace.
- Its tasks are built in the configuration of the task that requires
  them, or the one the command line requests, from the configurations of
  this `jolt.workspace`. Its own `config` blocks, `default_config`,
  `cache`, `scheduler` and `ca` are checked like any, and otherwise not
  used.
- Its recipes see the rules, classes, host programs and system libraries
  of its own rules directory, and the builtin ones, and no others; your
  recipes don't see its rules either. The same name in two workspaces'
  rules directories isn't an error. Presets are also each workspace's
  own, and so are toolchain definitions: its own `config` blocks name its
  toolchains, and the configurations its tasks are built in name yours.
- Its jobs' fingerprints have their paths relative to its root, so they
  are the same as when the project is built on its own, in a configuration
  with the same attributes and the same toolchain, and share its cache
  entries.
- Its artifacts go to `.jolt/out` of the workspace root; its own `.jolt`
  is neither read nor written.

An include entry is an error, naming its file and line, if the directory
doesn't exist, holds no `jolt.workspace`, lies outside the workspace root
(also through a symbolic link), is excluded by `exclude`, is the workspace
root itself, or is already included by another entry.

## config blocks

```jolt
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

| Attribute | Required | Values |
| --- | --- | --- |
| `os` | yes | `linux`, `macos`, `windows`, `none` |
| `arch` | yes | `amd64`, `arm64`, `armv6m`, `armv7m`, `armv7em`, `armv8m.main`, `riscv32`, `riscv64`, `xtensa` |
| `toolchain` | yes | A builtin toolchain (`gcc`, `clang`, `msvc`, `go`) or one the rules directory defines, or a list of them with at most one C/C++ toolchain and one go toolchain. |
| `sysroot` | no | The sysroot passed to every compile and link. |
| `exec { os, arch }` | when `os = "none"` | The execution platform; defaults to `os` and `arch`. |
| any other name | no | Your own attribute, read as `config.<name>`. |

A toolchain's version, its drivers and the task that provides it are set
in its definition, `toolchain <name> : <base> { ... }` in a `*.rules` file
(see [Named toolchains](../guide/configurations.md#named-toolchains));
`toolchain.version` and `toolchain.task` in a `config` block are errors.

The builtin configuration `host` describes the client's machine; see
[Configurations and toolchains](../guide/configurations.md#choosing-a-configuration).
