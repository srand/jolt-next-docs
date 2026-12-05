# Language reference

A compact reference. The [language tutorial](../language/files-and-syntax.md)
explains each part with examples.

## Lexical elements

| Element | Form |
| --- | --- |
| Comment | `#` to the end of the line. |
| Identifier | Letters, digits and `_`, not starting with a digit; a `-` between two such characters is part of the identifier (`linux-amd64-gcc`). |
| Dotted name | Identifiers joined by `.`: `jolt.lib`, `cxx.sources`, `rule.cxx.library`. |
| Definition name | The name of a task, preset, rule, class or component, and each task name a class generates from `${name}`: parts joined by `.`, each starting with an ASCII letter or `_` and holding only ASCII letters, digits and `_` (`gopp.protoc_gen_gopp`). No `-` and no empty part. A configuration's name may also hold `-` (`linux-amd64-gcc`). A name that breaks the rule is an error naming it, the part that breaks it and where it is defined. |
| String | `"..."` on one line, with `${expression}` interpolation. |
| Int | Decimal digits: `0`, `42`. |
| Bool | `true`, `false`. |
| Size | An int, a space and `B`, `KiB`, `MiB`, `GiB` or `TiB`: `512 MiB`. |
| Duration | An int, a space and `s`, `min` or `h`: `90 s`. |
| List | `[a, b]`, optionally one element per line with trailing commas. |
| Map | `{ key = value }`, keys as names or strings. |

> TODO(docs): string escapes aren't specified by a requirement. The parser
> accepts `\"`, `\\`, `\n`, `\t` and `\$` (src/dsl/parser.cpp), and the
> DOWNLOAD-001 scenarios use `\"`.

## Statements by file

| File | Top-level blocks |
| --- | --- |
| `jolt.workspace` | `workspace { ... }` (exactly one), `config <name> { ... }` |
| `jolt.build` | `task`, `component`, `preset`, `override task` |
| `*.rules` | `rule`, `host`, `syslib`, `toolchain` |
| `*.classes` | `class` |

## Statement forms

| Form | Where | Meaning |
| --- | --- | --- |
| `task <name> { ... }` | `jolt.build`, class, component | Defines a task. In a class the name may use `${name}`; in a component it names a generated task to adjust. |
| `task <name> : <base> { ... }` | `jolt.build` | Defines a task that inherits from `<base>`. |
| `preset <name> { ... }` | `jolt.build` | Defines a preset. |
| `override task <task> { ... }` | `jolt.build` | Amends a task of an included workspace, after its own body: values, `requires`, `use preset` lines, use blocks of the task's rules, `resources` and `switch` blocks ([Overriding included tasks](../language/overrides.md)). |
| `component <name> { ... }` | `jolt.build` | Defines a component. |
| `rule <name> { ... }` | `*.rules` | Defines a rule, used as `rule.<name>`. |
| `class <name> { ... }` | `*.classes` | Defines a class, used as `class.<name>`. |
| `host <name>`, `host <name> { dirs = [...] }` | `*.rules` | Defines a host program, used as `host.<name>`. |
| `syslib <name> { libs = [...] }`, `syslib <name> { pkgconfig = "<module>" }` | `*.rules` | Defines a system library, required as `syslib.<name>`: linked by its `libs`, or with the flags and libraries of a pkg-config module. |
| `toolchain <name> : <base> { version = "..."  cc = "..."  cxx = "..."  cl = "..."  task = <task> }` | `*.rules` | Defines a toolchain based on a builtin one (`gcc`, `clang`, `msvc`, `go`) or another definition, named in a configuration's `toolchain`. See [Named toolchains](../guide/configurations.md#named-toolchains). |
| `<name> = <expr>`, `<name> += <list>` | most blocks | Sets or appends to a value. |
| `param <name>: <type> [from <address>] [in [...]] [= <default>] [per_file]` | task, rule, class | Declares a parameter. In a rule, `<name>` is a single identifier, read in task scope at `<family>.<name>` or at the `from` address; `from` and `per_file` only in rules. |
| `use rule.<name> [{ ... }]` | task, switch case, override (with a block) | Applies a rule, optionally with values for it only, set by the rule's short param names. |
| `<result> = use rule.<name> [{ ... }]` | task, switch case | Applies a rule and assigns it to a result: what the rule provides becomes the fields `<result>.<name>`, not task-scope values. |
| `inherit none`, `inherit [<param>, ...]` | use block of `use rule.<name>` | Limits which task-scope values of the rule's family the block inherits; at most one per block. |
| `use <result>` | use block of `use rule.<name>` | Appends each field of the result to the rule's param of the same name. |
| `use preset.<name>` | task, preset, component, class task block, override, use block of `use rule.<name>` | Applies a preset; in a use block, to that rule only. |
| `use class.<name> [{ ... }]` | component, class | Applies a class. |
| `use config.<name>` | task (at most one, not in a switch) | Pins the task's configuration: its instances are always built in `<name>`. |
| `use host.<name>` | rule, use block of `use rule.<name>` | Makes a host program available to the rule's jobs ([host programs](../rules/tools-and-hosts.md#host-programs)). |
| `use caps.<name>` | rule, use block of `use rule.<name>` | Grants the rule's jobs a [capability](../rules/writing-rules.md#capabilities): `caps.network`, `caps.kvm`, `caps.device.<name>`, `caps.secret.<name>` or `caps.sandbox`. |
| `requires = [...]`, `requires += [...]` | task (not a preset) | Declares dependencies. Entries: `t`, `t { p = v }`, `t@c`, `t@c { p = v }`, `t@exec`, `private t`, `syslib.<name>`. |
| `local = true` | task, class task block, component task block | With `--remote`, the task's jobs run on the client, never on the cluster. A bool, `false` by default; inherited from a base task; not part of any fingerprint. |
| `env = [...]` | task | Environment variables passed into the task's jobs. |
| `export <artifact> { ... }` | task, rule | Defines or adds to a named artifact. In a rule, fields may be typed: `files: list<path> = ...`. |
| `file "<pattern>" { ... }` | task, component | Per-file values. |
| `switch <expr> { case <v>[, <v>...] { ... } ... [default { ... }] }` | anywhere statements are allowed | Chooses statements. |
| `for each <x> in <list> { ... }` | rule | Repeats its body for each element. |
| `job [<kind>] { ... }` | rule | Declares a job: plain (`inputs`, `outputs`, `run`, and optionally `candidates` and `depfile`) or a primitive kind such as `cxx.compile`. |
| `run = python [<script>, <arg>, ...]`, `run = python { <code> }` | plain job | The job's command as a Python script or inline Python code, with the rule's values as globals and module `jolt` ([Python jobs](../rules/python.md)). The inline code ends at the `}` that closes it outside Python's strings and comments. |
| `resources [<kind>] { ... }` | job, task, override | `cpus`, `memory`, `timeout`. In a task, optionally for one job kind. |
| `tool <name> = task <task>[@<config>]` | rule | Makes a task's program available as `${<name>}`. |
| `provides <name> += <list>` | rule | Provides a value by short name: the field `<result>.<name>` of an assigned use, or else added to the task-scope value `<family>.<name>` of the rule's own family for the use lines that follow. |
| `exec { os = ..., arch = ... }` | config | The execution platform. |

## Names a task body can read

| Name | Is |
| --- | --- |
| a parameter of the task | its bound value |
| `config.<attribute>` | a configuration attribute (recorded as a read) |
| `<task>.<artifact>.<field>` | a field of a direct dependency's named artifact |
| `<family>.<name>` | in a use block's right side: the task-scope value at that address |
| `<result>.<name>` | in later use blocks, export blocks and file blocks: a field of a result |

## Names a rule body can read

| Name | Is |
| --- | --- |
| a param of the rule | the value the task gave it, or its default |
| `config.<attribute>` | a configuration attribute |
| `deps.<artifact>.<field>` | a field collected over the task's dependencies |
| `exports.<artifact>.<field>` | a field of the task's own named artifact |
| `outputs(<suffix>)` | outputs of this rule's jobs so far that end with the suffix |

## Placeholders in commands

| Placeholder | Is |
| --- | --- |
| `${out}` | The job's output directory. |
| `${cpus}` | The CPUs the job was given. |
| `${host.<name>}` | A host program's executable. |
| `${<tool>}`, `${<tool>.<program>}` | A tool's program, or one of its named programs. |
| `${root}` | In `export env`: the staged outputs of the exporting task's jobs. |

## Types

`string`, `bool`, `int`, `size`, `duration`, `path`, `list<T>`,
`map<string, T>`. No null. Path members: `stem`, `ext`, `name`, `dir`,
which ignore a trailing `/` (`tree/`.name is `tree`). See [Types and values](../language/types.md).

## Operators

From tightest: indexing `xs[i]` and `m[k]`, member access `a.b` and calls
`f(...)` (left to right); `!`; the path operator `/` (left to right); `+`;
`in`; `==`, `!=`; `&&`; `||`; `cond ? a : b`. Parentheses group.

`p / s` is the path below the path `p` that the string `s` names: `s` is
relative and `/`-separated, and may hold several parts, so
`p / "a" / "b"` is `p / "a/b"`. A path into a dependency's artifact or a
job's output stays one; a workspace path stays a workspace path. `s` that
is absolute, empty, or has an empty or `..` part, a right side that isn't
a string, and a left side that isn't a path are evaluation errors at the
`/`. The path needn't exist when the recipe is evaluated: a job whose input
doesn't exist fails. `jolt fmt` writes one space on each side. See
[Types and values](../language/types.md#the-path-operator).

> TODO(docs): DSL-003 fixes that indexing binds tightest and DSL-002 that
> `/` binds tighter than `+`, the comparisons and the logical operators.
> The order of the others is the parser's (src/dsl/parser.cpp), not a
> requirement's.

## Built-in functions

| Function | Arguments | Returns |
| --- | --- | --- |
| `glob` | one or more patterns | sorted `list<path>` of matching files (`*`, `?`, `**`) |
| `join` | `list<string>`, separator | `string` |
| `replace` | string, from, to | `string` with every `from` replaced |
| `split` | string, separator | `list<string>` |
| `starts_with` | string, prefix | `bool` |
| `ends_with` | string, suffix | `bool` |
| `filter_ext` | list of strings or paths, extension | the elements whose name ends with it |
| `unique` | list | the list without repeats, first kept |
| `sorted` | list of strings, paths or ints | the sorted list |
| `outputs` | suffix (rules only) | outputs of the rule's jobs so far |

Comprehensions: `[for x in xs if cond: expr]` and
`{for x in xs if cond: key = value}`.

## Fixed value lists

| Subject | Values |
| --- | --- |
| `config.os` | `linux`, `macos`, `windows`, `none` |
| `config.arch` | `amd64`, `arm64`, `armv6m`, `armv7m`, `armv7em`, `armv8m.main`, `riscv32`, `riscv64`, `xtensa` |
| `config.toolchain` | `gcc`, `clang`, `msvc`: the kind of the configuration's C/C++ toolchain, also when it names a defined toolchain |
