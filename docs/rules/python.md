# Python jobs

A job's `run` can be Python instead of a command line: a script file,
`python [<script>, <arg>, ...]`, or code written in the rule,
`python { <code> }`. The code gets the rule's values as Python globals, so
a code generator doesn't need every value passed on a command line
(DSL-025).

```jolt
# rules/gen.rules
rule gen.version {
  param version: string

  job {
    outputs = ["gen/version.h"]
    run     = python {
        (out / "gen/version.h").write_text(f'#define VERSION "{version}"\n')
    }
  }
  export headers { files = outputs(".h") }
}
```

```jolt
# app/jolt.build
task app {
  use rule.gen.version { version = "1.2" }
}
```

## A script file

`python [...]` runs a script, a path relative to the rule file like any
path written there, with the other elements as its arguments
(`sys.argv[1:]`):

```jolt
job {
  outputs = ["gen/version.h"]
  run     = python ["gen_version.py", "--upper"]
}
```

```python
# rules/gen_version.py
import sys

(out / "gen/version.h").write_text(version.upper() if sys.argv[1] == "--upper" else version)
```

The script is an input of the job: changing it runs the job again. Each
argument is a string or a path, as in a `run` list, and may hold
placeholders such as `${out}`.

## Inline code

The code of `python { ... }` is Python, not the language of the recipe: it
ends at the `}` that closes the block, counting braces outside Python's
strings (single, double and triple quoted, with any prefix such as `f`,
`r` or `b`, and the replacement fields of f-strings) and comments. Braces
in dicts, sets, f-strings and strings don't end it:

```jolt
run = python { d = {"brace": "{"}; print(f"{d['brace']} and }}") }   # prints { and }
```

The code's common indentation is removed, so it is indented like the rule
around it. A block that isn't closed is an error naming the rules file and
the line where the block starts. `jolt fmt` leaves the code as you wrote
it, and the editor extension highlights it as Python.

A traceback names the block as `<python block of rule.gen.version>` and
shows its lines.

## The globals

| Global | Value |
| --- | --- |
| each param, by its short name | Its value for this job. |
| `inputs` | The job's `inputs`, as paths. |
| `outputs` | The job's `outputs`, as paths below `out`. |
| `out` | The job's output directory. |
| `cpus` | The number of CPUs the job holds (see [Resources](resources.md)). |
| `deps` | The rule's whole view of the dependencies' artifacts: `deps.headers.incpaths`. The job waits for every job that produces an artifact of a dependency, whichever fields the code reads. |
| `config` | The configuration attributes the task reads: `config.os`. |
| `task` | The task instance's full name, as errors name it, with its parameters and configuration: `app:level=2@linux-amd64-gcc`. |

The same values are attributes of the module `jolt`, for code that doesn't
use globals, such as a module the script imports:

```python
import jolt

for p in jolt.inputs:
    print(p, jolt.params.version, jolt.out)
```

`jolt.params` holds the params by short name. Values are Python values:

| Recipe type | Python |
| --- | --- |
| `string` | `str` |
| `bool` | `bool` |
| `int`, `size` | `int` (a size in bytes) |
| `duration` | `float` (seconds) |
| `path` | `pathlib.Path`, on the machine that runs the job |
| `list<T>` | `list` |
| `map<string, T>` | `dict` |

Paths are those of the machine that runs the job, also on a
[worker](../workers.md): a workspace file where the job reads it, a
dependency's file where it is staged, `out` in the job's staging
directory. `deps`, its artifacts, `config` and `jolt.params` are dicts
whose keys are also attributes.

## What the job may read

The job runs `python3`, a [host program](tools-and-hosts.md#host-programs),
without a `use host.python3` line: the workspace's own `host python3`
definition if it has one, with its `dirs`, else Jolt's fallback: `python3`
on the `PATH` of the machine that runs the job, with the standard library
beside it (`../lib/python3*`) readable. The fallback is used only for
python jobs and isn't a builtin host program, so a workspace may define
`host python3` without the error of redefining a builtin one.

`python3` runs with `-I -S -B`: `PYTHON*` variables and the user's site
directory are ignored, the `site` module isn't imported, so no site
directory of the machine or of the host program is on `sys.path`, and no
bytecode is written.

As for any job, only its inputs are readable of the workspace (see
[The sandbox](sandbox.md)). A module the script imports from the
workspace must be one of the job's inputs; the directory of the script
and the directories of the inputs that are `.py` files are on `sys.path`:

```jolt
job {
  inputs  = ["templates.py", "version.h.in"]
  outputs = ["gen/version.h"]
  run     = python ["gen_version.py"]   # import templates works
}
```

## Fingerprint and failure

The job's fingerprint includes the script's content or the inline code
(comments too), the arguments, the value of every global (`task`, and so
the task instance's parameters and configuration, and the whole of `deps`
included), and the identity of `python3`. Changing any of them runs the job again.

An exception or a non-zero exit (`sys.exit(3)`) fails the job like any
command; its output and the traceback are in the job's log.
