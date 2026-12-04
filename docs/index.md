# Jolt

Jolt is a build tool for large, multi-language codebases, with C and C++
first. You describe what to build in **recipes**, files named `jolt.build`
written in a small domain-specific language. Jolt turns them into a stream
of **jobs**: one job per compile, per link, per download, per code
generator run. Every job that runs a command runs in a sandbox, and every
result is cached under a **fingerprint** of everything that influenced it,
so nothing is built twice.

```jolt
task hello {
  use rule.cxx.executable
  requires    = [greet]
  cxx.sources = ["main.cpp"]
}
```

```sh
jolt build hello
```

## Why Jolt is built this way

- **Recipes are data, not programs.** The language has no user-defined
  functions, no unbounded loops and no access to the clock, the network or
  the environment. Recipes evaluate fast, the same way on every machine, and
  Jolt can hash them without running anything.
- **Everything is a job.** Finding recipes, parsing them, evaluating tasks,
  looking up the cache and running compilers are all jobs. A compile of an
  application starts as soon as the headers it needs are available, without
  waiting for the libraries it links to finish.
- **Jobs are sandboxed.** A job can read only what it declares, write only
  its own output directory, and has no network. A job that breaks these
  rules fails, so a cached result can be trusted.
- **Results are cached by fingerprint.** A job whose influences haven't
  changed is never run again, in this workspace, in another checkout, or
  for anyone else who shares the cache.

## Concepts at a glance

| Term | Meaning |
| --- | --- |
| workspace | The directory tree marked by a `jolt.workspace` file at its root. |
| recipe | A file named exactly `jolt.build`, at most one per directory. |
| task | A named, parameterizable unit of work defined in a recipe, such as a library or an executable. |
| task instance | A task with all of its parameters bound, in one configuration. This is what gets built. |
| rule | Reusable recipe logic, such as `rule.cxx.library`, that a task uses. A rule never runs by itself. |
| job | One unit of execution, such as one compile. Rules declare jobs. |
| artifact | The cached output of a job, keyed by its fingerprint. |
| named artifact | One of the artifacts a task publishes, such as `headers`, `archive` or `bin`. |
| configuration | A named set of attributes (OS, architecture, toolchain, ...) in `jolt.workspace`. |
| preset | A named group of values that several tasks apply with `use preset.<name>`. |
| class, component | A class is a reusable set of task definitions; a component applies classes to stamp out tasks. |
| host program | A program installed on the machine, such as `python3`, that a rule's jobs may run. |
| toolchain | A compiler suite: gcc, clang or msvc. |

## Where to go next

- [Getting started](getting-started.md) builds a small library and
  executable and tours the `jolt` commands.
- The [language tutorial](language/files-and-syntax.md) explains recipes
  from the syntax up.
- [Writing rules](rules/writing-rules.md) shows how to teach Jolt a new
  kind of job, such as a code generator.
- The [builtin rules guide](guide/cxx.md) covers C/C++, CMake projects and
  downloads.
- The [reference](reference/builtin-rules.md) lists every builtin rule
  param, workspace setting, keyword, function and command-line option.
- `examples/` in the Jolt repository holds a runnable workspace for each
  area; its `README.md` lists them.

## Status of this documentation

This documentation describes the behavior that Jolt's approved
requirements specify, and leaves out what isn't implemented yet. In the
current development version:

- The `jolt` client and the sandbox run on Linux. macOS and Windows clients
  and the msvc toolchain are specified but not available yet.
- Builds run on your machine. Distributed builds on a build cluster
  (`jolt build --remote`) and the shared cache are being built and are
  only mentioned in passing here.
- C++20 named modules are coming soon.
