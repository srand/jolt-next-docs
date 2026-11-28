# Classes and components

When many directories follow the same pattern, such as "a library, its
test program and a static analysis task", write the pattern once as a
**class** and stamp it out with a **component**.

## A class

A class is defined in a `*.classes` file in the workspace's rules
directory. It declares `param` entries and contains task blocks whose names
may use `${name}`, the name of the component that applies it:

```jolt
# build/rules/cxx.classes
class cxx_component {
  param sources: list<path>
  param defines: list<string> = []

  task ${name} {
    use rule.cxx.library
    cxx.sources = sources
    cxx.defines = defines
  }

  task ${name}.test {
    use rule.cxx.executable
    requires    = [${name}]
    cxx.sources = sources
  }
}

class clang_tidy {
  param sources: list<path>
  param defines: list<string> = []

  task ${name}.tidy {
    use rule.tidy
    tidy.sources = sources
    tidy.defines = defines
  }
}
```

Here `rule.tidy` stands for a workspace rule that declares `tidy.sources`
and `tidy.defines`. A class's params are its own names (`sources`, not
`cxx.sources`): the class decides which rule params they feed.

A class may use other classes with `use class.<name>`. A cycle between
classes is an error naming them. A class declares its params outside any
switch.

## A component

A component is defined in a `jolt.build`. It applies classes with
`use class.<name>` and holds the values they share:

```jolt
# net/jolt.build
component net {
  use class.cxx_component
  use class.clang_tidy { defines += ["TIDY"] }
  sources = glob("src/*.cpp")
  defines = ["NET_STATIC"]
}
```

This generates the tasks `net`, `net.test` and `net.tidy`, which you build,
require and list like any task.

- A component's values form one shared set: each class receives the
  component's value for each param it declares. `net` and `net.tidy` get
  the same sources.
- `use class.<name> { ... }` sets or adds values for that class, and the
  classes it uses, only. `net.tidy` gets `["NET_STATIC", "TIDY"]`; `net`
  gets `["NET_STATIC"]`. A value in a use block must be declared by that
  class or a class it uses.
- A value no class declares is an error, and so are two classes declaring
  one param with different types.
- The order of the `use class` lines doesn't change the result. A class
  sees only the component's values and its own use block, never another
  class's tasks.
- A generated task name that clashes with another task is an error naming
  the component and the other task.

### Adjusting a generated task

Inside a component, `task <generated name> { ... }` adds to or sets the
values that the rules of a generated task read:

```jolt
component net {
  use class.cxx_component
  sources = glob("src/*.cpp")
  task net.test {
    env += ["NET_TEST_PORT"]
  }
}
```

It can't remove a generated task, and it can't assign the generated task's
own params, which only requests and `requires` entries bind.

A component may also hold [file blocks](file-blocks.md), which apply to
every generated task with a matching source, and `use preset.<name>`
lines, which apply the [preset](presets.md) to every generated task.

## Tasks that exist only in some configurations

A class can generate a task inside a `switch` case:

```jolt
class cxx_checks {
  switch config.os {
    case "linux" {
      task ${name}.valgrind {
        use rule.valgrind
      }
    }
  }
}
```

`net.valgrind` exists only in configurations with `os = "linux"`.
Requesting or requiring it in another configuration is an error naming the
task and the configuration. `jolt list`, which reads no configuration,
lists every task that any case can generate. Task names must be unique
across all cases, even cases that can never apply together.

Next: [No hidden inputs](hermetic.md).
