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

## Tool params

A param of the type `tool` makes the program a parameter of the rule, so
that each task chooses it: a host program by default, or the program of a
task.

```jolt
rule idl.gen {
  param idlc: tool = host.idlc
  param idls: list<path>
  job {
    inputs  = idls
    outputs = ["gen/"]
    run     = ["${idlc}", "--out=${out}/gen"] + idls
  }
}
```

```jolt
task api {
  use rule.idl.gen { idls = ["api.idl"] }
  idl.idlc = task idlc@exec        # or, for this use only: idlc = task idlc@exec
}
```

- The value is `host.<name>`, a host program (below), or
  `task <task>[@<config>]`, written as on a `tool` line. Like any param it
  may have a default, and a task sets it in task scope as
  `<family>.<name>` or by its short name in the use block; `inherit`,
  presets and `from` apply to it as to other params.
- `${<name>}` runs the program. A host program works as if the rule had
  `use host.<name>`: `${<name>}` is `${host.<name>}`, resolved on the
  machine that runs the job, and `${<name>.<program>}` is an error. A task
  works as a `tool` line naming it: its `bin` artifact is staged,
  `${<name>.<program>}` runs one of its named programs, and the jobs wait
  for the jobs that produce the artifact. Without `@<config>`, the task is
  built in the configuration of the task that uses the rule.
- A job gets the host programs and tools of the tool params its command
  runs, and no others: a plugin that a job doesn't run isn't needed on the
  machine, and isn't part of its fingerprint.
- The param counts in the job's fingerprint by the program it gives the
  job (the host program's identity, or the tool's fingerprint), not by
  its address.
- Errors: a value of another type, such as the string `"idlc"`, is the
  usual type error with the expected type `tool`; `host.<name>` or `task ...`
  where another type is expected is the same error with the actual type
  `tool`; a host program that isn't defined, and a task that doesn't
  exist, are errors naming them. A tool param's task without a `bin`
  artifact, or without the program a job runs, is an error naming the
  param, the task and where the value was set. `tool` is not a type of a
  task's, component's or class's params, nor an element type of a list or
  map, and a rule can't have a `tool` line and a param of the same name.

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
`dirs = ["../share/cmake-*"]`), `ninja` and `make`; and those of the
protobuf rules: `protoc` (with `dirs = ["../include"]`, its well-known
types), `grpc_cpp_plugin`, `protoc-gen-go` and `protoc-gen-go-grpc`;
and that of the FlatBuffers rules, `flatc`. A
workspace may not define a host program with one of those names.

A host program is a dependency on the machine, not on the workspace: the
machine that runs the job must have it. Prefer a tool built by a task, or
a download, when you can.

## System libraries

Libraries installed on the machine, such as OpenSSL, are declared with
`syslib` in a `*.rules` file and required by tasks. See
[System libraries](../guide/system-libraries.md).

Next: [Resources](resources.md).
