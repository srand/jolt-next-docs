# Tools and host programs

A job's command runs programs. Besides the toolchain, which the C/C++
primitives use for you, a rule can run two kinds of programs:

- a **tool**: a program built by a task of the workspace, such as `protoc`
  built from source;
- a **host program**: a program installed on the machine that runs the
  job, such as `python3`, `cmake` or `sh`.

## Tools

`tool <name> = task <task>` makes the program of another task available to
the rule's commands as `${<name>}`:

```jolt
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

- The tool task needs a `bin` artifact. `rule.cxx.executable` defines one
  whose `program` is the executable; `rule.cmake` defines one when you set
  `cmake.programs`; other tasks can add one with `export bin { ... }`.
- `${protoc}` is the tool's `program`. A tool can also have several named
  programs, in the `programs` field of its `bin` artifact, a map from name
  to file; `${binutils.objcopy}` runs the program named `objcopy` of the
  tool `binutils`.
- The tool task's whole `bin` artifact is staged, read-only, in the sandbox
  of every job of the rule. Shared libraries placed beside the program,
  as `rule.cxx.executable` does, are found.
- `@exec` builds the tool for the execution platform of the jobs
  that run it, which matters when cross-compiling: the generator must run
  on the build machine, not on the target. Without it, the tool is built in
  the task's own configuration.
- A job of the rule waits only for the jobs that produce the tool's `bin`
  artifact, and their fingerprints are part of its fingerprint: a new
  `protoc` regenerates the code.

When the task using the rule is evaluated, these are errors naming the
tool, the tool task and the location of the `tool` line: the tool task has
no `bin` artifact; a job uses `${<name>}` and the artifact has no
`program`; a job uses `${<name>.<program>}` and there is no such named
program (the error lists the ones there are); a program names no file or
more than one.

A tool task built with `rule.cmake`:

```jolt
task protobuf {
  use rule.cmake
  requires       = [protobuf_src]
  cmake.srcdir   = protobuf_src.download.dir
  cmake.libs     = ["protobuf"]
  cmake.programs = ["protoc"]
}
```

## Host programs

A host program is defined once, in a `*.rules` file in the rules
directory, and used by rules with `use host.<name>`:

```jolt
host sh

host python3 {
  switch config.os {
    case "linux" { dirs = ["/usr/lib/python3.12"] }
    case "macos" { dirs = ["/opt/homebrew/lib/python3.12"] }
  }
}

rule codegen {
  param script: path
  use host.python3
  job {
    inputs  = [script]
    outputs = ["gen.h"]
    run     = ["${host.python3}", script, "${out}/gen.h"]
  }
  export generated { files = outputs(".h") }
}
```

- `${host.<name>}` is the program's executable. When the job is staging,
  `<name>` is looked up on the `PATH` of the client (or worker) process on
  the machine that runs the job. If it isn't found, the job fails naming
  the program and the machine.
- `dirs` lists directories that jobs using the program may also read, such
  as its standard library. An entry is absolute, or starts with `./` or
  `../` and is relative to the directory of the resolved executable, after
  symbolic links are followed. The last part of an entry may hold `*`:
  `dirs = ["../share/cmake-*"]` finds the data directory of a cmake
  installed in a Nix store path. A listed directory that doesn't exist on
  the machine fails the job, naming it.
- A definition can choose its `dirs` with a switch on the configuration,
  as above. The attributes it reads count as reads of the task instance.
- The fingerprint of each job of the rule includes the name and the content
  hash of the executable of every host program the rule uses. Replacing
  `/usr/bin/python3` with a different executable reruns the job; the same
  executable at another path on another machine gives the same
  fingerprint. The contents of `dirs` are not hashed. In a Nix shell, a
  host program whose executable lies in a store path of the shell's closure
  is identified by that store path's name and its path in it instead (see
  [Building in a Nix shell](../remote-builds.md#building-in-a-nix-shell)).
- `use host.<name>` belongs in rules, and in a task's use blocks (below);
  anywhere else in a task, or in a component, a class or a preset, it is an
  error naming its location. Using a host program that isn't defined is an
  error naming it and the use line. Two definitions of one host program
  are an error naming both.

A task grants a host program to the jobs of one rule it uses, builtin
rules included, with `use host.<name>` in that rule's use block, as it
grants [capabilities](writing-rules.md#capabilities). The task's other
rules don't get it:

```jolt
task unittests {
  requires = [lib.tests]
  use rule.googletest.run { use host.sh }
}
```

The jobs of the rule may run the program: it is on their `PATH`, its
`dirs` are readable, and its identity is part of their fingerprints.

Jolt ships builtin host programs that `rule.cmake` uses: `cmake` (with
`dirs = ["../share/cmake-*"]`), `ninja` and `make`. A workspace may not
define a host program with one of those names.

A host program is a dependency on the machine, not on the workspace: the
machine that runs the job must have it. Prefer a tool built by a task, or
a download, when you can.

## System libraries

Libraries installed on the machine, such as OpenSSL, are declared with
`syslib` in a `*.rules` file and required by tasks. See
[System libraries](../guide/system-libraries.md).

Next: [Resources](resources.md).
