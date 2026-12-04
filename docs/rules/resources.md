# Resources

A job declares the CPUs, memory and time it needs with a `resources`
block. Jolt uses them to decide when a job may start and to stop hung jobs.
They are never part of a job's fingerprint: changing them rebuilds nothing.

```jolt
rule lto_link {
  param objects: list<path>
  job {
    inputs  = objects
    outputs = ["app"]
    resources {
      cpus    = 8
      memory  = 12 GiB
      timeout = 30 min
    }
    run = ["g++", "-flto=${cpus}", "-o", "${out}/app"] + objects
  }
}
```

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `cpus` | `int`, at least 1 | `1` | CPUs the job takes from the machine's CPU limit while it runs. |
| `memory` | `size`, more than `0 B` | none reserved | Memory the job reserves. |
| `timeout` | `duration`, more than `0 s` | `1 h` | The job's time limit. |

- `${cpus}` in a command is the number of CPUs the job was given, filled in
  on the machine that runs it. A job that asks for more CPUs than the
  machine's limit gets the whole limit, and `${cpus}` says so.
- A resources block may read params and literals, but not the
  configuration: `cpus = config.cores` is an error.
- Any other field, a value out of range, a decimal size unit (`12 GB`) or
  `m` for minutes is an error naming the field and its location.

## Setting resources from a task

A task can override the resources of the jobs its rules declare, by
[job kind](primitives.md) or for all of its jobs:

```jolt
task app {
  use rule.cxx.executable
  cxx.sources = glob("src/*.cpp")
  resources { memory = 1 GiB }
  resources cxx.link {
    memory = 16 GiB
    cpus   = 4
  }
}
```

The link of `app` gets 4 CPUs and 16 GiB; each compile gets 1 CPU and
1 GiB. For each field, a job takes the value from the first of these that
sets it:

1. the task's `resources <kind>` block for the job's kind;
2. the task's `resources` block without a kind;
3. the job's own `resources` block in the rule;
4. the default.

The kind is a primitive job kind, such as `cxx.compile`, `cxx.link` or
`cmake`, or `job` for a plain job block. An unknown kind (`cxx.lnk`) is an
error; a kind that none of the task's jobs has is allowed and does
nothing. With `cmake.opaque = true`, the builtin `rule.cmake` asks for 4
CPUs for its `cmake` job; a task gives it more with
`resources cmake { cpus = 8 }`.

## How the machine uses them

- **CPU limit.** A machine has a CPU limit, by default its number of
  logical CPUs, shared by every Jolt build and worker on it. A job that
  runs a command starts only when its `cpus` are free. Jobs that only
  parse, evaluate, look up or fetch don't count. Every Jolt process of the
  machine, of every user, counts the limit in one place, whatever its
  `TMPDIR`: `/tmp/jolt-cpu-slots` on Linux and macOS,
  `%ProgramData%\jolt\cpu-slots` on Windows. The machine's logical CPUs
  count, not those of a process's CPU affinity (`taskset`). The first
  process records its limit there and every process uses the recorded
  one; a process configured with another limit (`cpus` in your
  [machine file](sandbox.md#capabilities) or in `worker.conf`) prints a
  warning naming both. A process that starts while no job holds
  a CPU records its own limit, so a changed setting takes effect once the
  machine is idle.
- **Staging.** A job takes its CPUs before its staging directory (its
  sandbox's output, temp and home directories and the dependency
  artifacts it reads) is made in the local cache, so a build stages only
  the jobs that are about to run: with a CPU limit of 1, one at a time.
  Waiting for CPUs doesn't count as staging time in `-v`'s
  "staged in" (a job that waits for a [device](sandbox.md#capabilities)
  waits for it first).
- **Memory.** No new job starts while the machine's available memory is
  below a threshold (by default 10% of its RAM). A job that declares
  `memory` starts only when it fits beside the memory declared by the jobs
  already running; a job that declares more than the machine can ever give
  fails, naming what it asked for and what the machine has.
- **Fairness.** A job that has waited more than 60 s for CPUs or memory
  holds back other jobs until it has started, so big jobs aren't starved.
- **Time limit.** When a job runs longer than its `timeout`, its processes
  are asked to terminate and killed 10 s later. The job fails with
  "timed out after 1 h" (or its own limit), is never retried, and
  publishes no artifact.

> TODO(docs): the CPU limit and the memory threshold are "configurable"
> (ENGINE-005, principles.md), but no requirement says where they are
> configured.

Next: [Primitives](primitives.md).
