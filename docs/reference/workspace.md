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
| `cache { url = ... }` | block | The address of the shared cache. Must be `https://`. |
| `scheduler { url = ... }` | block | The address of the build cluster's scheduler. Must be `https://`. |
| `ca` | string | A PEM file, relative to the workspace root, with certificates to trust in addition to the OS's root certificates. |

A `url` that isn't `https://` is an error: Jolt never talks to a cache or
scheduler in clear text.

> The shared cache and the build cluster are being built; `cache`,
> `scheduler` and `ca` have no effect on local builds yet.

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
| `toolchain` | yes | `gcc`, `clang`, `msvc` |
| `toolchain.version` | no | The version of the installed toolchain a machine must have. |
| `toolchain.task` | no | The name of a task that exports the toolchain. |
| `sysroot` | no | The sysroot passed to every compile and link. |
| `exec { os, arch }` | when `os = "none"` | The execution platform; defaults to `os` and `arch`. |
| any other name | no | Your own attribute, read as `config.<name>`. |

The builtin configuration `host` describes the client's machine; see
[Configurations and toolchains](../guide/configurations.md#choosing-a-configuration).
