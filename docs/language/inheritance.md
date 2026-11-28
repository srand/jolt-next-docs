# Task inheritance

`task <name> : <base> { ... }` defines a task from another task. Use it to
run a different rule over the same sources, such as a static analyzer over
an executable's code:

```jolt
task jolt.cli {
  use rule.cxx.executable
  requires    = [jolt.lib]
  cxx.sources = glob("src/*.cpp")
  cxx.defines = ["JOLT_CLI"]
}

task jolt.cli.cppcheck : jolt.cli {
  use rule.cxx.cppcheck
  cxx.defines += ["CPPCHECK"]
}
```

Here `rule.cxx.cppcheck` stands for a workspace rule that declares
`cxx.sources` and `cxx.defines`.

## What the new task gets

- It gets the base task's params, assignments, `requires` entries, file
  blocks and `env` lines, as if they were written first in its own body.
- It doesn't get the base task's `use` lines or `export` blocks: it uses
  only the rules it names and exports only what those rules and its own
  export blocks define. `jolt.cli.cppcheck` above runs no link and has no
  `bin` artifact.
- In its body, `name = value` replaces an inherited value and
  `name += [...]` appends to it. `requires += [...]` adds dependencies;
  `requires = [...]` replaces them.
- An inherited value that none of its rules declares is ignored. Only the
  names assigned in its own body must be declared by one of its rules.
- Inherited values keep the file they were written in, so an inherited
  relative path stays relative to the base task's directory. The base may
  be defined in any `jolt.build`.

The base task may itself inherit from another task; the chain applies from
the first base. A cycle is an error naming the tasks in it, and a base that
doesn't exist is an error naming it.

The new task is separate from the base task: it is requested and required
by its own name, and its params are bound like any task's.

> Note: a workspace rule may declare a family-prefixed param such as
> `cxx.sources` to share the C/C++ values of a task; only Jolt's builtin
> rules are required to use prefixes.

Next: [Classes and components](classes.md).
