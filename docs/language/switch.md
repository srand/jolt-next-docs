# Switch and configuration reads

## Reading the configuration

A task is built in a **configuration**, defined in `jolt.workspace` (see
[Configurations and toolchains](../guide/configurations.md)). Recipes and
rules read its attributes as `config.<name>`:

```jolt
task firmware {
  use rule.cxx.executable
  cxx.sources = glob("src/*.c")
  cxx.defines = ["BOARD_${config.board}"]
}
```

`os`, `arch` and `toolchain` always exist. Any other attribute, such as
`board`, exists only in the configurations that define it; reading an
attribute the configuration doesn't define is an error naming the
attribute and the configuration.

### Reads decide what rebuilds

While evaluating a task instance, Jolt records every configuration
attribute it reads, including the reads of the rules and classes it uses.
The fingerprint of each of its jobs includes exactly those attributes, plus
the OS, the architecture and the toolchain, always. So:

- changing `board` in a configuration rebuilds `firmware`, which reads it,
  and nothing that doesn't;
- two configurations that differ only in attributes a task doesn't read
  build the same task instance once.

## switch

`switch` chooses statements by a value:

```jolt
task nng {
  param tls: bool = false
  use rule.cmake
  switch tls {
    case true {
      requires      += [mbedtls]
      cmake.options += ["NNG_ENABLE_TLS=ON"]
    }
    case false { cmake.options += ["NNG_ENABLE_TLS=OFF"] }
  }
  switch config.os {
    case "windows" { cmake.libs += ["ws2_32"] }
    case "linux", "macos" { cmake.libs += ["pthread"] }
    default { cmake.libs += ["c"] }
  }
}
```

- Case values are literals. A case may list several, separated by commas.
- The first case whose values include the subject's value applies; there
  is no fall-through. `default` applies when no case does.
- With no matching case and no `default`, the switch adds nothing. That
  isn't an error, and cases don't have to cover every value.
- A case may hold anything the surrounding block allows: assignments,
  `use` lines, `requires`, file blocks, `export`, nested switches, and in
  a class, task blocks.
- `switch` works in tasks, components, file blocks, rules, classes and host
  program definitions.

### Checked case values

When the subject's possible values are known, a case value outside them is
an error naming the value, the subject and the location. This catches
`case "widnows"`. The possible values are known for:

- a parameter with allowed values, and a `bool`;
- `config.os`: `linux`, `macos`, `windows`, `none`;
- `config.toolchain`: `gcc`, `clang`, `msvc`;
- `config.arch`: `amd64`, `arm64`, `armv6m`, `armv7m`, `armv7em`,
  `armv8m.main`, `riscv32`, `riscv64`, `xtensa`.

These lists are built into Jolt and are the same in every workspace, so a
case for a toolchain your workspace doesn't configure yet is fine. The
same value in two cases of one switch is an error naming both.

### Switches and reads

A switch on `config.<attr>` counts as reading that attribute. Attributes
read only inside cases that didn't apply are not recorded:

```jolt
task fw {
  use rule.cxx.executable
  cxx.sources = glob("src/*.c")
  switch config.os {
    case "none" { cxx.defines += ["BOARD_${config.board}"] }
    default { cxx.defines += ["HOSTED"] }
  }
}
```

In a configuration with `os = "linux"`, `fw` reads `os` but not `board`,
so changing `board` there doesn't rebuild it.

A task that a class generates inside a case exists only in the
configurations where the case applies; see
[Classes and components](classes.md).

Next: [Per-file values](file-blocks.md).
