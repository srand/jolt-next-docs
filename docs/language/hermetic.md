# No hidden inputs

Jolt caches every job's result under a fingerprint of its influences, and
may hand that result to anyone who shares the cache. That only works if
nothing influences a result without being in its fingerprint. The language
is built so that recipes can't have such hidden inputs:

- **No user-defined functions, no recursion, no `while`.** The only loops
  are `for each` over a list in a rule and comprehensions over a list, so
  evaluation always finishes.
- **No file reads except `glob`.** `glob`'s result is sorted, never follows
  symbolic links, and is an influence of every job of the task that called
  it: a new matching file changes their fingerprints.
- **No network, no clock, no random numbers.**
- **No environment variables.** A recipe can't read the environment; see
  below for how a job gets a variable.
- **The same everywhere.** The same recipe with the same parameters,
  configuration and glob results evaluates to the same result on Linux,
  macOS and Windows.

Configuration attributes are inputs too, and they are recorded:
[a task's jobs are fingerprinted with exactly the attributes it reads](switch.md#reads-decide-what-rebuilds).

What a job does when it runs is confined the same way, by the
[sandbox](../rules/sandbox.md): it reads only what it declares and has no
network, unless its rule grants it the
[network capability](../rules/writing-rules.md#capabilities).

## Environment variables

A job's environment holds only what the sandbox sets (such as `PATH`,
`HOME` and `TMPDIR`) plus the variables its task asks for. A task's `env`
list names variables of the client's environment to pass into its jobs:

```jolt
task lib {
  use rule.cxx.library
  env         = ["CC_LAUNCHER"]
  cxx.sources = glob("src/*.cpp")
}
```

Only the listed variables are passed, and their values are influences:
changing `CC_LAUNCHER` from `ccache` to `sccache` changes the fingerprints
of the jobs of `lib`. Any other variable of your shell, such as a secret,
never reaches a job.

Tasks can also give variables to the jobs of the tasks that require them
with `export env`; see
[Configurations and toolchains](../guide/configurations.md#environment-variables-from-a-task).

Next: [Rules and jobs](../rules/writing-rules.md).
