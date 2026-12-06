# Command line

```text
jolt [-v...] <command> [options] [arguments]
```

Every command accepts `-v` / `--verbose`, before or after the command's
name, any number of times: once for the verbose level, twice or more
(`-vv`) for the debug level. `jolt --help` and `jolt <command> --help`
print help.

`jolt` with no arguments (or only global flags such as `-v`) builds the
task `default`, exactly as `jolt build` would. If the workspace has no
`default` task, or you're outside a workspace, it prints the help and exits
with 0.

## Build requests

`jolt build`, `jolt inspect` and `jolt clean` take build requests:

```text
<task>[:<param>=<value>[,<param>=<value>...]][@<config>][:<output>]
```

| Part | Meaning | Example |
| --- | --- | --- |
| `<task>` | The task's full name. | `jolt.lib` |
| `:<param>=<value>,...` | Binds task parameters, separated by commas after one `:`. A value ends at `,`, `@` or `:` unless it is quoted with `'` or `"` inside the request; one `:` per parameter is an error. | `lib:debug=true,backend=epoll`, `"unittests:filter='A*:B*'"` |
| `@<config>` | The configuration; defaults to `default_config`. | `lib@linux-arm64-gcc` |
| `:<output>` | (`jolt build` only) Only the job that declares this output. A part after `:` without `=` is an output. | `jolt.lib@linux-amd64-gcc:src/cli/main.cpp.o` |

Example: `examples/requests` in the Jolt repository shows each part of a request, and `jolt inspect`.

## jolt build

```text
jolt build [options] [<request>...]
```

Builds the requested task instances, or the task `default` if none is
given, and what they require.

| Option | Meaning |
| --- | --- |
| `-k`, `--keep-going` | After a job fails, keep building every job that doesn't depend on a failed one. By default, the build stops scheduling: running jobs finish, the rest is cancelled. |
| `-f`, `--force` | Run the jobs of the requested task instances again, whatever the cache holds. Dependencies aren't forced; forced artifacts are never published to the shared cache. |
| `-s <text>`, `--salt <text>` | Mix the text into every job's fingerprint. Builds with the same salt share artifacts; others don't. An empty salt is an error. |
| `--probe-toolchains` | Discover every toolchain the build uses again, by running its drivers, rather than use what the local cache keeps of an earlier discovery, and keep the new result. Jolt discovers a toolchain again by itself when its drivers, the `as`, `ld` and `ar` they run, the directories it searched for those, or the environment variables the drivers read (PATH included) change; this option is for a change those don't show. It also evaluates the Nix shell `jolt.workspace` names again with `nix-instantiate`, which on Linux Jolt otherwise skips while nothing the evaluation read has changed (see [Building in a Nix shell](../remote-builds.md#building-in-a-nix-shell)). It doesn't change any fingerprint. |
| `-j <n>`, `--jobs <n>` | Use at most `n` CPUs for this build's jobs that run commands on this machine, counted as for the machine's CPU limit: a job takes its `cpus`. A job that declares more than `n` gets `n`, and `${cpus}` gives `n`. The machine's CPU limit, shared by every build and worker on it, still applies. Without `-j`, only the CPU limit applies. `n` is at least `1`; `0`, a negative number or a non-number is an error (exit code `2`). With `--remote`, jobs sent to the cluster don't count. Hashing files for the [workspace index](../caching.md#the-workspace-index) counts too, one CPU per hashing thread, but never waits: it always hashes on at least one thread. `-j` doesn't change any fingerprint. `-j` overrides a jobserver: with it, neither `--jobserver` nor `MAKEFLAGS`'s jobserver is used or passed into jobs. |
| `--jobserver <path>` | Take job slots from an external jobserver, as GNU make and ninja do: `<path>` is a FIFO, or a character device that behaves like one (such as `/dev/steve`), holding one byte per free slot. Jolt has one implicit slot of its own, which one running job uses; every other job that runs a command takes one slot per CPU it needs (its `cpus`) and gives them back when it ends. A job that can't get all its slots runs once no other job of the build runs, on those it holds, and `${cpus}` gives their number. The machine's CPU limit still applies. Jobs get `MAKEFLAGS=--jobserver-auth=fifo:<path>` and can read and write `<path>`, so `make` inside them takes slots from the same pool; neither changes a fingerprint. Without `--jobserver`, Jolt uses the jobserver of `MAKEFLAGS`'s `--jobserver-auth=fifo:<path>`, so a build started by `make` shares its slots; the older `--jobserver-auth=<r>,<w>` form, or a jobserver that can't be opened, is ignored with a warning. A path that doesn't exist or isn't a FIFO or character device is an error (exit code `2`). Every slot is given back before Jolt exits, also on Ctrl-C. |
| `-v`, `-vv` | More output, see below. |
| `--remote` | Run the jobs that execute on the build cluster of the scheduler that `jolt.workspace` names, see below. |
| `--priority <n>` | The priority of a `--remote` build, from `-10` to `10`, `0` by default. A developer token allows at most `0`, a ci token `10`. |

What it prints:

- **Default level**: one line per job that ran a command, when it
  finishes, such as
  `succeeded lib@linux-amd64-gcc cxx.compile a.cpp.o (1.2 s)`, followed by
  the job's output if it printed any (always, for a failed job). Output of
  one job is never interleaved with another's. Cache hits print nothing.
  On a terminal, a status line at the bottom counts succeeded, cached,
  running, waiting and failed jobs. Work of the client itself that takes
  longer than a second is named while it runs and again with its time when
  it ends, such as `indexing the workspace...` and
  `indexing the workspace: done in 3.2 s`: indexing the workspace,
  preparing the Nix environment, discovering a toolchain, staging a job
  (placing and checking its dependency artifacts), and looking up,
  fetching or uploading artifacts in the shared cache.
- **Verbose** (`-v`): each job that ran a command also says how long it
  was staging, on the machine that ran it, such as
  `succeeded lib@linux-amd64-gcc cxx.compile a.cpp.o (1.0 s, staged in 3.2 s)`;
  also a line for each job that discovers, parses,
  instantiates, looks up (ending in `: hit` or `: miss`) or fetches, and,
  when the build starts, the scheduler, shared cache and `ca` it uses, each
  with the file that set it, `jolt.workspace` or your
  [`client.conf`](workspace.md#clientconf-your-own-cluster), such as
  `cache https://10.200.0.100:9190 from /home/me/.config/jolt/client.conf`.
- **Debug** (`-vv`): also each lookup's fingerprint and result, and for
  each job about to run, its complete command, environment, working
  directory and the paths its sandbox allows.

If any job ran, the last line gives the total time:
`build succeeded in 4.2 s`, or
`build failed in 42 s: 120 succeeded, 1 failed, 7 cancelled`. A failed
build first lists each failed job with its error.

A single-job request (`:<output>`) runs that job and the jobs it reads
from, prints its line even on a cache hit, and places nothing in
`.jolt/out`.

With a shared cache in `jolt.workspace`, a lookup that misses the local
cache asks the shared cache, and a hit is downloaded into the local cache.
If the token may write (a ci or worker token), the artifact of every job
that ran is uploaded in the background, and the build waits for its
uploads before it exits; a failed upload is a warning, never a failure. A
shared cache that is unreachable, refuses the token, or has no token to
use is a single warning; the build goes on without it and tries it again
after 30 s. See [The shared cache](../shared-cache.md).

Interrupting with Ctrl-C stops scheduling and lets running jobs finish; a
second Ctrl-C cancels them too.

Exit codes: `0` succeeded, `1` failed, `2` an error before the build
started (no `jolt.workspace`, invalid command line), `130` interrupted.

With `--remote`, the client still discovers, parses and looks up every job
itself, and sends each job that has to execute to the scheduler as soon as
its lookup misses, while it pushes the workspace files the job declares to
the shared cache. A lookup counts only the shared cache: an artifact that
only the local cache holds is built again on the cluster. Workers' output
is shown as a local job's, and requested artifacts are fetched from the
shared cache into `.jolt/out`. Jobs that create jobs from an artifact
(`cmake.import`, `meson.import`) still run on the client. If the
connection drops, the client attaches to its build again, and resubmits
it if the scheduler restarted; an unreachable scheduler is tried 8 times
over about 150 s. `--remote` exits with `2` before the build starts when
`jolt.workspace` has no scheduler (`--remote needs a scheduler in
jolt.workspace`) or no shared cache, when no token is configured or the
token file can be read by others, when the scheduler refuses the build
(a priority the token doesn't allow, another fingerprint format version)
or stays unreachable. See [Remote builds](../remote-builds.md).

## jolt list

```text
jolt list
```

Prints the name of every task, one per line, sorted: tasks defined with
`task`, tasks that components generate (including those generated only in
some configurations), and tasks that inherit from another. Presets aren't
listed. It parses every recipe but builds nothing. A syntax error or a
duplicate task name is reported with exit code 1.

## jolt inspect

```text
jolt inspect [options] <request>
```

Shows how a task instance would be built, without running anything or
changing the cache:

- the task's name, documentation (the `#` comments above its `task` line)
  and where it is defined;
- each parameter: name, type, allowed values, default, documentation, and
  the value the request binds. If a parameter without a default isn't
  bound, it stops here and names the parameters to set (exit code 0);
- the configuration and the attributes the task instance read, its
  dependencies (marked private, or with their configuration), tools,
  system libraries, rules in order, and named artifacts with their fields;
- under each rule, each of its params with its final value and where that
  value came from, with file and line: the rule's use block, the task, a
  preset, a class, a component, a base task, an
  [override](../language/overrides.md) of the task, a value an earlier rule
  provided, or the param's default. A value several contributions built,
  such as a list appended to with `+=`, names the last one and says so;
- for each source that a `file` block matches, the per-file params whose
  value differs from the task-wide one, with the last file block that
  changed each.

```text
Rules
  cxx.library
    cxx.sources = [lib/a.cpp]  from the task "lib" at lib/jolt.build line 8
    cxx.flags = [-Wshadow, -DNDEBUG]  from the task "lib" at lib/jolt.build line 11, and other contributions
    cxx.std = c++20  from the param's default at <builtin>/cxx.rules line 17
    cxx.warnings = error  from the preset "strict" at lib/jolt.build line 14
```

`jolt inspect rule.<name>`, `preset.<name>`, `host.<name>` or
`syslib.<name>` shows that definition instead, without evaluating any
task: where it is defined (or that it is builtin) and its documentation;
for a rule, its params with type, allowed values, default, `per_file` and
documentation, and the names it provides; for a preset, its values in
order and the presets it uses; for a host program, its dirs as written;
for a system library, its libs or pkg-config module. A request with one of
these prefixes always names a definition. If the workspace and the
workspaces it includes define the name more than once, each definition is
shown with the included workspace's directory. A name nothing defines is an
error, with exit code 2.

```text
$ jolt inspect rule.cxx.library
rule.cxx.library  (builtin)

Parameters
  cxx.sources: list<path>
  cxx.headers: list<path> = []
  cxx.incpaths: list<path> = [] per_file
  ...
```

| Option | Meaning |
| --- | --- |
| `-v` | Also list each job the task instance declares, by kind and name, and, under `Cluster`, the scheduler, shared cache and `ca` the build uses, each with the file that set it: `jolt.workspace` or your [`client.conf`](workspace.md#clientconf-your-own-cluster). A job that creates jobs when it runs (`googletest.list`, `go.list`, `rust.list`, `cmake.import`, `meson.import`, `cxx.scan`) is followed by the jobs it creates, if the local cache holds its result, each marked `(created by <job>)`; otherwise by `(created when <job> runs)`. A `cxx.scan` job is followed by its source's compile once the local cache holds the results of all the task's scans (and of the scans of the dependencies whose modules it imports). No job runs. |
| `-vv` | Also, for each job: inputs, outputs, command with placeholders, fingerprint, whether the local cache holds it, and every influence as fingerprinted. |
| `-s <text>`, `--salt <text>` | Show fingerprints as `jolt build --salt <text>` would. Implies `-vv`. |
| `--json` | Print one JSON document with everything `-vv` shows, the rule params with their origins, the per-file values, or the definitions (schema: `requirements/contracts/inspect.schema.json` in the Jolt repository). |

See [Caching and fingerprints](../caching.md#debugging-a-rebuild).

## jolt fmt

```text
jolt fmt [--check] [<file>...]
```

Rewrites recipe files in the canonical format: the given files, or every
`jolt.build` of the workspace and every file of each of its rules
directories.

| Option | Meaning |
| --- | --- |
| `--check` | Change nothing; list the files that aren't canonical and exit with 1 if there are any. |

A file with a syntax error is reported and left unchanged, and the exit
code is 1.

## jolt clean

```text
jolt clean [--yes] [<request>...]
```

- With requests: removes, for each task instance, its jobs' artifacts and
  include records from the local cache and its directory in `.jolt/out`.
  Its dependencies' artifacts stay.
- Without: removes `.jolt/out`, `.jolt/log`, and every artifact, include
  record and unpacked image (`root = task <image>`) in the local cache,
  which all your workspaces share. It first prints the cache's size and
  directory and asks for confirmation.

Both also remove the staging directories in the local cache that killed
builds left, which no running job holds.

It prints how much space it freed, and never removes an artifact that a
running build holds, an unpacked image that a running job uses, or the
staging directory of a running job.

| Option | Meaning |
| --- | --- |
| `-y`, `--yes` | Don't ask. Without it, and with no terminal on stdin, `jolt clean` removes nothing and exits with 2. |

## jolt lsp

```text
jolt lsp
```

Runs the language server on stdin and stdout. See
[Editor support](../editor.md).

## jolt cache serve

```text
jolt cache serve [--config <file>] [--listen <addr>] [--storage <dir>]
                 [--certificate <pem>] [--key <pem>] [--token-store <file>]
                 [--size-limit <size>]
```

Runs the shared cache server: the services of `contracts/cache.proto` over
gRPC, on one TLS 1.3 listener with HTTP/2. There is no clear-text listener.
It reads `/etc/jolt/cache.conf`, or the file named with `--config`, and the
command-line options override the file's settings of the same name:

```text
cache {
  listen      = ":9090"                    # default
  storage     = "/var/lib/jolt/cache"      # default; created with mode 0700
  certificate = "/etc/jolt/tls/cache.pem"  # required: the certificate chain
  key         = "/etc/jolt/tls/cache.key"  # required: the private key
  token_store = "/var/lib/jolt/cache/token-store"  # default: token-store in storage
  size_limit  = 2 TiB                      # default: 80% of storage's file system
}
```

Relative paths are relative to the file's directory. An unknown setting, a
missing certificate or key, or a storage directory it can't write stops it
before it listens. Once it listens it logs `ready on <listen> with storage
<dir>`; its log, on standard error, also has each refused call (method,
status, token id and peer address), each published artifact, each eviction
and each reload of the certificate or token store, and never a token or key.
It rereads the certificate, key and token store when they change: new
connections get the new certificate, and a certificate and key that don't
load together (a certificate replaced before its key) are logged and the
last good ones stay in use. SIGTERM or SIGINT stops it: calls in progress
may finish for up to 30 s and it exits with 0; a second signal stops it at
once with 1.

## jolt cache check

```text
jolt cache check [--config <file>]
```

The shared cache's health check. It connects to the `listen` address of
`/etc/jolt/cache.conf`, or of the file named with `--config`, and completes
a TLS 1.3 handshake that succeeds only if the server presents the leaf
certificate of the configuration's `certificate` file, and so holds its
key. No CA and no host name are checked: the check runs beside the server,
with its configuration. It sends no token and no request, and exits with 0
if the handshake completes and 1 otherwise, with an error naming the address
and the reason.

## jolt scheduler

```text
jolt scheduler [--config <file>] [--listen <addr>] [--certificate <pem>]
               [--key <pem>] [--token-store <file>] [--retention <duration>]
               [--worker-timeout <duration>] [--no-worker-wait <duration>]
               [--max-returns <n>] [--heartbeat <duration>] [-v]
```

Runs the scheduler (Linux only; elsewhere it exits with 2): the services of
`contracts/scheduler.proto` over gRPC, on one TLS 1.3 listener with HTTP/2.
There is no clear-text listener. It reads `/etc/jolt/scheduler.conf`, or the
file named with `--config`, and the command-line options override the
file's settings of the same name:

```text
scheduler {
  listen         = ":9091"                    # default
  certificate    = "/etc/jolt/tls/sched.pem"  # required: the certificate chain
  key            = "/etc/jolt/tls/sched.key"  # required: the private key
  token_store    = "/var/lib/jolt/scheduler/token-store"  # default
  retention      = 180 s  # default: how long a build whose client disconnected is kept
  worker_timeout = 60 s   # default: how long a worker may send nothing before it is lost
  no_worker_wait = 60 s   # default: how long a job no registered worker can run stays ready
  max_returns    = 3      # default: how many times a job may return to ready
  heartbeat      = 10 s   # default: the heartbeat interval sent to workers
}
```

Durations are written as in recipes (`180 s`, `3 min`, `1 h`), on the
command line too. Relative paths are relative to the file's directory. An
unknown setting, a value of the wrong type, a missing certificate or key,
or an address it can't bind stops it with an error naming the file and the
setting, or the address. Once it listens it logs `Jolt <version> scheduler
listening on <listen>: ready`. Its log, on standard error, one line per
event starting with the UTC time, has builds, workers, refused calls (with
the token's id, never the token) and certificate reloads, and with `-v` each
change of a job's state. It reloads the certificate as `jolt cache serve`
does. SIGTERM or SIGINT ends every open call as unavailable and exits at
once with 0.

## jolt scheduler check

```text
jolt scheduler check [--config <file>]
```

The scheduler's liveness probe, as `jolt cache check`: a TLS 1.3 handshake
with the `listen` address of `/etc/jolt/scheduler.conf` (or `--config`) that
succeeds only if the scheduler presents the leaf certificate of the
configuration's `certificate` file. No token and no request; exits with 0 if
it completes and 1 otherwise.

## jolt worker

```text
jolt worker [--config <file>] [--scheduler <url>] [--cache <url>] [--ca <pem>]
            [--token-file <file>] [--cache-dir <dir>] [--cache-size <size>]
            [--cpus <n>] [--memory-threshold <size>] [--id <id>]
            [--nix-store-size <size>]
```

Runs a worker of the build cluster (see [Running workers](../workers.md)).
It reads `/etc/jolt/worker.conf` (`%ProgramData%\jolt\worker.conf` on
Windows), or the file named with `--config`, and the command-line options
override the file's settings of the same name:

```text
worker {
  scheduler        = "https://sched.example:9091"  # required, https only
  cache            = "https://cache.example:9092"  # required, https only
  ca               = "/etc/jolt/ca.pem"            # certificates trusted besides the OS's
  token_file       = "/etc/jolt/worker.token"      # required unless JOLT_TOKEN is set
  cache_dir        = "/var/cache/jolt"             # the local cache
  cache_size       = 50 GiB                        # its size limit
  cpus             = 8                             # the CPU limit (default: logical CPUs)
  memory_threshold = 4 GiB                         # default: 10% of total RAM
  id               = "gpu-a"                       # default: the host name
  toolchain {                                      # repeatable; replaces detection
    kind   = "gcc"
    driver = "/opt/gcc-14/bin/gcc"
  }
  nix_caches       = ["https://nixcache.example"]  # Nix binary caches (DIST-005)
  nix_store_size   = 50 GiB                        # Nix store size limit (DIST-005)
  devices {                                        # devices it offers jobs (caps.device.<name>)
    board1 = "/dev/ttyUSB0"
  }
  secrets_dir      = "/etc/jolt/secrets"           # secrets it offers jobs (caps.secret.<name>)
}
```

Relative paths are relative to the file's directory. A missing or invalid
file, an unknown setting, a url that isn't https or no token stops it with
an error naming the file and the setting. So does a machine whose sandbox
can't be set up, before it registers. Without `toolchain` blocks it detects
each `gcc`/`g++` and `clang`/`clang++` pair on `PATH`, also with a version
suffix such as `gcc-14`, and prints the kind, version and path of each one
it offers. A scheduler that refuses it (another fingerprint format version,
another protocol version, or its token) stops it with exit code 1 and an
error naming the scheduler. A lost connection is retried after 1, 4, 10,
15, 20, 25, 35 and then every 40 s, while its jobs keep running.

It registers with the names of the
[capabilities](../rules/writing-rules.md#capabilities) it offers besides
network: `kvm` if `/dev/kvm` exists and its user can read and write it,
`device.<name>` for each entry of `devices`, and `secret.<name>` for each
`JOLT_SECRET_<NAME>` of its environment and each file of `secrets_dir`;
never a secret's value. A secrets directory or file that others than its
owner can read or write stops it, saying to run `chmod 700` or `chmod 600`.

With a store at `/nix/store` and `nix-store` on `PATH` it has Nix: it takes
the jobs of builds that export a Nix environment, realises their store paths
from `nix_caches` (which replace the substituters of the Nix configuration;
those of the Nix configuration without it), and keeps them rooted in
`<cache_dir>/worker/nix-roots` up to `nix_store_size` (default: 10% of the
file system of `/nix/store`, at most 100 GiB), least recently used first out
(see [Running workers](../workers.md#nix)).

The first SIGTERM or SIGINT makes it take no new jobs, let its running jobs
finish and upload their artifacts, deregister and exit with 0. A second one
stops its running jobs at once: they publish nothing, return to ready on
the scheduler, and it exits with 1.

## jolt token

```text
jolt token create --role developer|ci|worker [--config <file>]
jolt token import --role developer|ci|worker [--config <file>] < token
jolt token list [--config <file>]
jolt token revoke <id> [--config <file>]
```

Manages the token store that a server configuration file names, on the
server's host: `--config`, or `/etc/jolt/scheduler.conf` if it exists, and
`/etc/jolt/cache.conf` otherwise. `create` prints the new token once, on
stdout; `import` reads an existing token from stdin, so that one token can
be valid on both servers; `list` shows each token's id, role, creation time
and last use, never the token; `revoke` takes effect on the server's next
request, without a restart. Developer tokens may read the shared cache; ci
and worker tokens may also write to it. On the scheduler, developer and ci
tokens may submit builds and only worker tokens may register workers.

## jolt login

```text
jolt login < token
```

Reads a token from stdin, without echoing it on a terminal, and writes it
to the token file, which only you can read and write (mode 0600):
`~/.config/jolt/token` on Linux and macOS (`$XDG_CONFIG_HOME/jolt/token` if
set), `%APPDATA%\jolt\token` on Windows. A token is never accepted as an
argument. The client uses `JOLT_TOKEN` instead of the file when it is set,
which suits CI. A token file that others can read or write is refused, with
an error saying to run `chmod 600` on it.

## Files Jolt writes

| Path | Holds |
| --- | --- |
| `.jolt/out/<config>/<task>/<artifact>/` | The requested named artifacts of the last build. |
| `.jolt/log/<id>/jolt.log` | Everything the build printed, at the debug level. `<id>` is the start time in UTC, `YYYYMMDDTHHMMSSZ`. |
| `.jolt/log/<id>/<config>/<task>/<kind>-<output>.log` | The complete output of each job that ran. |
| `.jolt/log/latest` | The `<id>` of the newest build. The 10 newest are kept. |
| `~/.cache/jolt` (Linux, or `$XDG_CACHE_HOME/jolt`), `~/Library/Caches/jolt` (macOS), `%LOCALAPPDATA%\jolt` (Windows) | The local cache. |
| `~/.config/jolt/token` (Linux and macOS, or `$XDG_CONFIG_HOME/jolt/token`), `%APPDATA%\jolt\token` (Windows) | The token `jolt login` stores, mode 0600. |
| `~/.config/jolt/client.conf` (Linux and macOS, or `$XDG_CONFIG_HOME/jolt/client.conf`), `%APPDATA%\jolt\client.conf` (Windows) | Read, never written: your own scheduler, shared cache and `ca` for every workspace; see [client.conf](workspace.md#clientconf-your-own-cluster). |
