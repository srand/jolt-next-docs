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
  use rule.cppcheck.run
  cxx.defines += ["CPPCHECK"]
}
```

Here `rule.cppcheck.run` stands for a workspace rule that reads the C/C++
values of the task, with `param sources: list<path> from cxx.sources` and
`param defines: list<string> from cxx.defines` (see
[Rules and jobs](../rules/writing-rules.md#param)).

## What the new task gets

- It gets the base task's params, assignments, `requires` entries, file
  blocks and `env` lines, as if they were written first in its own body.
- It doesn't get the base task's `use` lines or `export` blocks: it uses
  only the rules it names and exports only what those rules and its own
  export blocks define. `jolt.cli.cppcheck` above runs no link and has no
  `bin` artifact.
- It doesn't get the values inside the base task's use blocks, such as
  `defines += ["MAIN"]` in `use rule.cxx.executable { ... }`: they belong
  to that use line, not to task scope. Values meant for derived tasks
  belong in task scope.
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

Next: [Overriding included tasks](overrides.md).
