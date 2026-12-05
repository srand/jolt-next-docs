# Rust programs

Jolt builds Rust programs and runs Rust tests with the configuration's
rust toolchain. The crates of `Cargo.lock` are fetched by Jolt itself and
checked against their checksums, so `cargo build` and `cargo test` run in
the job's sandbox with the network off, and are cached like any other job.

Example: `examples/rust` in the Jolt repository builds a Rust program for musl and runs its tests.

## A rust toolchain in the configuration

A configuration names a rust toolchain next to its C/C++ one, either the
builtin `rust` or one you define in a `*.rules` file of the rules
directory, with a version, a Rust target triple, or both:

```jolt
# rules/toolchains.rules
toolchain rust199 : rust { version = "1.99" }
toolchain rust-musl : rust { target = "x86_64-unknown-linux-musl" }
```

```jolt
# jolt.workspace
config linux-amd64 {
  os        = "linux"
  arch      = "amd64"
  toolchain = ["gcc", "rust"]
}
```

The toolchain is the `rustc` and `cargo` on `PATH` (in a workspace with a
[Nix shell](configurations.md), the shell's `PATH`), with the `rustdoc`
beside `rustc`, in its directory once links are followed. `rustc -vV` gives its
version and host triple, and `rustc --print sysroot` its sysroot. When
`rustc` or `cargo` on `PATH` is a proxy of rustup, Jolt runs the sysroot's
own instead, so rustup selects the toolchain once, outside the job. With a
version, a rust of another version fails the build before it starts.

Without `target`, the target follows the configuration's `os` and `arch`:

| `os` | `arch` | Target |
| --- | --- | --- |
| `linux` | `amd64`, `arm64` | `x86_64-unknown-linux-gnu`, `aarch64-unknown-linux-gnu` |
| `macos` | `amd64`, `arm64` | `x86_64-apple-darwin`, `aarch64-apple-darwin` |
| `windows` | `amd64`, `arm64` | `x86_64-pc-windows-msvc`, `aarch64-pc-windows-msvc` |

A toolchain without the target's standard library (no
`lib/rustlib/<target>/lib` in its sysroot) fails the job, naming the
toolchain and the target.

Its identity, which every Rust job's fingerprint covers together with the
target, is its version, its host triple and the content of every file
under the sysroot (and `cargo` and `rustdoc` when they are outside the
sysroot), hashed once and again only when a file changes; for a rust from
the Nix store, the names of the store paths of `rustc`, `rustdoc` and
`cargo`. A Rust job may read
its sysroot in the sandbox.

A distribution's `rustc`, whose sysroot is `/usr` (`/usr/bin/rustc`
installed by the system's package manager), isn't identified by all of
`/usr`: its identity covers `rustc`, `rustdoc`, `cargo`, every file under
`/usr/lib/rustlib/`, the toolchain's shared libraries that `rustc`
loads (`librustc_driver-*.so` and the standard library's `libstd-*.so`),
and the shared libraries that `rustc` and `librustc_driver` name as
needed in their ELF headers (`DT_NEEDED`), where the dynamic loader finds
them, such as Debian's separately packaged `libLLVM`, so that an
unrelated package upgrade doesn't build every Rust job again, while an
upgrade of what `rustc` runs with does.
A Rust job then reads `/usr/lib/rustlib/` and those programs and
libraries in the sandbox, not the rest of `/usr`.

Rust programs link with a C linker. A Rust job runs with the
configuration's C/C++ toolchain, if it names one, as the target's linker
(`CARGO_TARGET_<TARGET>_LINKER`), whether or not the task sets `rust.cc`,
and its fingerprint then covers that toolchain's identity too. Name a
C/C++ toolchain for the target: a glibc gcc for
`x86_64-unknown-linux-gnu`, and one for musl, or any gcc, for
`x86_64-unknown-linux-musl`.

### Cross-compiling

Build scripts (`build.rs`) and procedural macros are host code: cargo
builds them for `rustc`'s host triple, and they run on the machine that
runs the job. A job cross-compiles when its target isn't the host triple
of the `rustc` of its execution platform: locally, of the `rustc` it
runs; with `--remote`, of the rust toolchain the scheduler chose among
the workers of that platform, as they report it, whatever `rustc` your
machine has, if any. Jolt then links the build scripts and procedural
macros with the C driver of the C/C++ toolchain of the builtin
configuration `host`, as cargo's linker for the host triple, and the
program with the configuration's toolchain; the job's fingerprint covers
both toolchains' identities:

```jolt
config linux-arm64 {
  os        = "linux"
  arch      = "arm64"
  toolchain = ["gcc-aarch64", "rust"]   # gcc-aarch64 links the program
  exec { os = "linux"  arch = "amd64" }
}
```

`host`'s toolchain is the one `cc` on `PATH` belongs to, unless
`jolt.workspace` names one with `host_toolchain`. It must build for
`rustc`'s host triple: its target, the `Target` line of `gcc -v` or
`clang -v`, must match the host triple, whatever their vendors
(`x86_64-linux-gnu` matches `x86_64-unknown-linux-gnu`;
`x86_64-unknown-linux-musl` doesn't). Otherwise the build fails before
the job runs, naming the job, the toolchain, its target and the host
triple. A musl target built by a glibc-hosted `rustc` is such a case:
the configuration's gcc for musl links the program, and a glibc gcc
must link the build scripts, which link with the glibc standard library:

```jolt
# jolt.workspace
workspace {
  host_toolchain = "gcc-gnu"
  rules          = "rules"
}

config linux-amd64 {
  os        = "linux"
  arch      = "amd64"
  toolchain = ["gcc", "rust-musl"]   # gcc targets musl
}
```

```jolt
# rules/toolchains.rules
toolchain rust-musl : rust { target = "x86_64-unknown-linux-musl" }
toolchain gcc-gnu : gcc {
  cc  = "x86_64-unknown-linux-gnu-gcc"
  cxx = "x86_64-unknown-linux-gnu-g++"
}
```

That toolchain is `host`'s for the job's execution platform: with
`--remote`, a toolchain of the same kind and version as `host`'s that the
workers of the job's execution platform report, with the target they
report for it, not your machine's.

When the target is the host triple, the configuration's toolchain links
everything. Inside an image (a configuration with `root`), the image's
own toolchain links: the configuration's C/C++ toolchain found in the
image links the program, and when cross-compiling, `cc` on the image's
`PATH`, cargo's default, links the build scripts. The toolchain of
`host` doesn't apply there, and the image's digest, which the job's
fingerprint covers, stands for its `cc`.

## Building a program

```jolt
# tool/jolt.build
task tool {
  use rule.rust.executable
}
```

`tool/Cargo.toml` declares the package (or a workspace) and
`tool/Cargo.lock` locks its crates. The task has two jobs:

- `rust.crates` fetches the crates `Cargo.lock` locks, see below;
- `rust.build` runs `cargo build --offline --locked --release --target
  <target> --bin <bin>` (`--profile <profile>` for another profile, with
  `-p <package>` and `--features` when set), with `CARGO_HOME` and
  `CARGO_TARGET_DIR` in its temp directory, the crates as a source
  replacement for crates.io, `--remap-path-prefix` in `RUSTFLAGS`, so
  that paths of the job's stage don't reach the binary, and `RUSTDOC`
  set to the toolchain's `rustdoc`;
- the binary is the task's `bin` artifact's program, so other tasks can
  run it as a tool.

`rust.build` declares `Cargo.toml` and `Cargo.lock` of the workspace and
every file below the directories of its packages as its inputs: the root
package, the `[workspace]` members (glob patterns, without those of
`exclude`) and the path dependencies inside the workspace directory.
Files below `target/`, cargo's own output directory, aren't inputs. Build
scripts (`build.rs`) and procedural macros run inside the job's sandbox,
without network.

The workspace's `.cargo/config.toml`, if it has one, is an input of every
job that runs cargo, which gets it with `--config <path>`, so settings
such as `[env]` or `[profile]` apply. No other cargo configuration is
read: not your `~/.cargo/config.toml` nor that of a directory above the
workspace.

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `workspace` | `rust.workspace` | `path` | `"."` | The directory of the Cargo workspace: `Cargo.toml` and `Cargo.lock`; a directory of the workspace, not one a job produces. |
| `package` | `rust.package` | `string` | `""` | The package to build when the workspace has several. |
| `bin` | `rust.bin` | `string` | the package's single binary | The binary target. |
| `features` | `rust.features` | `list<string>` | `[]` | `cargo build --features`. |
| `profile` | `rust.profile` | `string` | `"release"` | The cargo profile. |
| `generated` | `rust.generated` | `list<path>` | `[]` | A directory of generated sources (at most one), such as the `dir` of [`rule.protobuf.rust`](protobuf.md#rust) (`generated = [pb.dir]`): read-only to the job, named by `JOLT_GENERATED_DIR` in cargo's environment, its files in the job's fingerprint. |
| `cc` | `rust.cc` | `bool` | `false` | Build scripts compile C/C++ against the task's dependencies. |

Without `bin`, the package's binaries are its `[[bin]]` targets and, unless
`autobins = false`, `src/main.rs` and `src/bin/`; with more than one, set
`bin`.

### C and C++ in build scripts

With `rust.cc = true`, `cargo build` also runs with `CC`, `CXX` and `AR`
of the configuration's C/C++ toolchain, `CFLAGS` and `CXXFLAGS` with `-I`
and `-D` of the task's dependencies' `headers` artifacts, and `RUSTFLAGS`
with `-L` for the directories of their archives and shared libraries and
the libraries themselves, their libs and the system libraries the task
sees as link arguments (`-C link-arg=`), which the linker gets after the
native libraries of the crates and their build scripts. So a build script
that compiles C with the `cc` crate builds against them, and its library
links with theirs:

```jolt
task tool {
  requires = [crc]   # rule.cxx.library, exporting its headers
  use rule.rust.executable
  rust.cc = true
}
```

A configuration without a C/C++ toolchain can't build with `cc`.

## Testing

```jolt
task tool.test {
  param filter: string = ""
  param parallel: bool = false
  use rule.rust.test { filter = filter  parallel = parallel }
}
```

By default one `rust.test` job runs `cargo test --offline --locked
--workspace --no-fail-fast` (`-p <package>` with `package` set), with the
filter after `--`, and Jolt converts libtest's output into
`tool.test.xml` in the task's `report` artifact, a JUnit XML report like
`rule.googletest.run`'s: each `test <name> ... ok`, `FAILED` or `ignored`
line is a test case of its package, named `<crate>::<name>`
(documentation tests keep libtest's name, which names their source; they
run with the `rustdoc` beside `rustc`, which has the target's standard
library, not another `rustdoc` on `PATH`), a
failed test's section of the output is its failure message, and a test
binary with a custom harness (`harness = false`) is one test case named
after the binary.

With `parallel = true` (`jolt build tool.test:parallel=true`), a
`rust.list` job lists the workspace's packages (`cargo metadata`) and
creates one `rust.test` job per package with tests, named by the package.
Each one's inputs are the files of its package and of the workspace
packages it depends on, and every `Cargo.toml`; the other packages' files
are staged, because cargo loads the whole workspace, but count only by
their paths. So a passing package whose files didn't change is found in
the cache when you edit another package. A `rust.report` job merges their
reports.

A failed test fails its job, whose line is followed by `cargo test`'s
output; the build's error names the task, the package and the tests:

```text
tool.test@linux-amd64 rust.test parse: cargo test failed: parse: parse::tests::escape
```

| Param | Task-scope address | Type | Default | Meaning |
| --- | --- | --- | --- | --- |
| `workspace` | `rust.workspace` | `path` | `"."` | As for `rule.rust.executable`. |
| `package` | `rust.package` | `string` | `""` | The package to test; every package of the workspace by default. |
| `filter` | `rust.filter` | `string` | `""` | libtest's test name filter. |
| `features` | `rust.features` | `list<string>` | `[]` | `cargo test --features`. |
| `profile` | `rust.profile` | `string` | `"test"` | The cargo profile. |
| `parallel` | `rust.parallel` | `bool` | `false` | One job per package. |
| `generated` | `rust.generated` | `list<path>` | `[]` | As for `rule.rust.executable`. |
| `cc` | `rust.cc` | `bool` | `false` | As for `rule.rust.executable`. |

Both rules provide, as a result for the task's later use lines, `cache`,
the directory of the crates; `rule.rust.executable` also `program`, and
`rule.rust.test` `report`, the path of `<task>.xml`.

## Crates

The `rust.crates` job reads `Cargo.lock` and fetches the `.crate` file of
every package whose source is crates.io from
`https://static.crates.io/crates/<name>/<name>-<version>.crate`, checks it
against its checksum in `Cargo.lock`, and unpacks it in the layout of
`cargo vendor`, with its `.cargo-checksum.json`. The job runs no command
and no job gets network access.

The job is found in the cache, local or shared, while `Cargo.lock`
doesn't change, and publishes the `crates` artifact, whose `dir` is the
vendored crates. It fails, publishing nothing and naming the package and
its version, when a crate doesn't match its checksum (with both
checksums), when crates.io can't be reached or answers with an error, and
when `Cargo.lock` doesn't exist or a package has no checksum. Packages
from git repositories, alternative registries and path dependencies
outside the workspace directory aren't supported: each is an error naming
the package and `Cargo.lock`.
