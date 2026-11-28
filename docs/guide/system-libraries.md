# System libraries

A **system library** is a library installed on the machine, such as
OpenSSL or zlib from your distribution, that C/C++ tasks link with
`-l<name>`. Declare it once with `syslib` in a `*.rules` file in the rules
directory:

```jolt
# rules/system.rules
syslib openssl { libs = ["ssl", "crypto"] }

syslib zlib { libs = ["z"] }
```

`libs` is a non-empty list of library names, as the linker's `-l` takes
them. Tasks require a system library like a task, with `syslib.<name>`:

```jolt
task net {
  use rule.cxx.library
  requires    = [syslib.openssl]
  cxx.sources = glob("src/*.cpp")
}

task app {
  use rule.cxx.executable
  requires    = [net]
  cxx.sources = ["main.cpp"]
}
```

The link of `app` passes `-lssl -lcrypto` after the archive of `net`. A
system library has one artifact, `archive`, whose `libs` field holds its
names and which holds no files. Like every archive artifact it is
transitive (except through a private dependency), so executables and
shared libraries link it even through static libraries.

- **Headers.** A system library's headers are those in the toolchain's
  default include directories, which the toolchain's identity already
  covers.
- **Resolution.** On the machine that runs a link, each name resolves to
  the file the linker would use: `lib<name>.so`, or `lib<name>.a` if there
  is no shared library, in the toolchain's default library directories.
  With a [Nix toolchain](configurations.md#nix-toolchains), names also
  resolve in the `-L` directories of `NIX_LDFLAGS`. A name that resolves to
  no file fails the link, naming the library, the name and the machine.
- **Fingerprints.** Each link that sees a system library includes the name
  and the content hash of the file each of its names resolves to. Updating
  `libssl.so` relinks, and only relinks: no compile runs again.

Requiring a system library that isn't defined is an error naming it, and
two definitions of one system library are an error naming both.

`cxx.libs = ["pthread"]` on a task also links a library by name. Use
`syslib` for libraries installed on the machine whose updates should
relink what uses them.

> TODO(docs): no requirement says whether a link's fingerprint covers the
> files that `cxx.libs` names resolve to; DSL-018 specifies this only for
> system libraries.

Next: [Configurations and toolchains](configurations.md).
