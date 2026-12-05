# Overriding included tasks

A workspace that [includes](../reference/workspace.md#including-another-workspace)
another, such as a collection of package recipes, can change one of its
tasks without copying or forking it. `override task <task> { ... }` in a
`jolt.build` amends a task of an included workspace, and every task of the
build that requires it gets the amended task.

Say `third_party/joltpkgs` downloads zlib 1.3.2:

```jolt
# third_party/joltpkgs/pkgs/zlib/jolt.build
task zlib.src {
  use rule.http.get
  http.url    = "https://example.org/zlib-1.3.2.tar.gz"
  http.sha256 = "b99a0b86c0ba9360ec7e78c4f1e43b1cbdf1e6936c8fa0f6835c0cd694a495a1"
  http.strip  = 1
}

task zlib {
  requires = [zlib.src]
  use rule.cmake
  cmake.srcdir = zlib.src.download.dir
  cmake.libs   = ["z"]
}
```

To build with zlib 1.3.1 instead, override `zlib.src` in your own
workspace:

```jolt
# jolt.build
override task zlib.src {
  http.url    = "https://example.org/zlib-1.3.1.tar.gz"
  http.sha256 = "9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23"
}
```

`zlib`, and every task that requires it, such as the collection's own
`libpng`, now builds from zlib 1.3.1. `http.strip`, which the override
doesn't set, keeps the task's value.

## What an override amends

An override applies as if its body were written at the end of the task's
own body:

- `name = value` replaces the task's value, and `name += [...]` appends to
  it: `override task zlib { cmake.options += ["ZLIB_COMPAT=ON"] }`.
- `requires = [...]` replaces the task's dependencies, and
  `requires += [...]` adds to them.
- `use preset.<name>` applies a preset where the line stands: after the
  task's own values and the override's lines above it.
- `use rule.<name> { ... }`, for a rule the task uses, applies after the
  task's own use block of that rule, as if its statements were written at
  that block's end:

  ```jolt
  override task zlib.src {
    use rule.http.get { strip = 2 }
  }
  ```

- `resources { ... }` and `resources <kind> { ... }` apply after the
  task's own resources blocks, field by field: `resources { cpus = 4 }`
  changes the CPUs and keeps the task's memory and timeout.
- `switch` applies the case that matches the configuration, as in a task's
  body; its cases hold what an override may hold:

  ```jolt
  override task zlib {
    switch config.os {
      case "linux" { cmake.options += ["ZLIB_LINUX=ON"] }
    }
  }
  ```

The task is named as `requires` names it. Every instance of the task is the
amended task, whichever task requires it and also when it is requested on
the command line, and a task that [inherits](inheritance.md) from it
inherits the amended task.

An override reads names as a task body in its own file does: the presets of
its own workspace, other tasks' results and artifacts by their names, and
relative paths relative to its own directory. The task keeps the rules its
own workspace sees.

An override isn't a task: it can't be requested, required or listed, and it
adds no task name.

## Who may override what

- A workspace overrides tasks of the workspaces it includes, directly or
  through other included workspaces. A task of its own workspace can't be
  overridden: change the task itself.
- A workspace has at most one override of a task, in any of its
  `jolt.build` files.
- When several workspaces override one task, the override of the workspace
  that includes the task's workspace directly applies first, and the
  workspace root's last, so the root has the last word.

## What an override may hold

Values at the task-scope addresses of the params of the task's rules,
`requires`, `use preset` lines, use blocks of the rules the task uses,
`resources` blocks, and `switch` blocks whose cases hold these. Each of
these is an error naming the statement and its location:

- a `use rule.<name>` line without a block: it would change nothing;
- a `use rule.<name>` block of a rule the task doesn't use: an override
  can't add a rule to a task;
- a use block for a rule the task uses more than once in the
  configuration, naming the task's use lines (a use line in a `switch` case
  that doesn't apply doesn't count);
- an assignment at an address no rule of the task declares, as in a task's
  own body;
- a `param`, an `export` or `file` block, `env`, `local`, or `inherit`
  outside a use block.

A task that doesn't exist, a task of the override's own workspace, a task
of a workspace the override's workspace doesn't include, and two overrides
of one task in one workspace are errors too, naming the task and the
override's file and line. `override` must be followed by `task`:
`override zlib.src { ... }` is an error saying that `override task` is what
there is.

## Where a value came from

[`jolt inspect`](../reference/cli.md) names the override as the origin of
a value it gave or last added to, with its file and line, also for a value
of its use block:

```text
    http.url = https://example.org/zlib-1.3.1.tar.gz  from the override of the task "zlib.src" at jolt.build line 2
```

In `--json` its origin's kind is `override`.

## Fingerprints

An override's values reach fingerprints only through the rules that read
them, like a task's own values. The jobs of the overridden task get new
fingerprints where an override changes a value their rules read, and so do
the jobs that depend on their artifacts. An included task that no override
changes keeps the fingerprints it has when its workspace is built on its
own.

Next: [Classes and components](classes.md).
