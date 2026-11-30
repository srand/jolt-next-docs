# The sandbox

Every job that runs a command runs in a **sandbox**. The sandbox is what
makes a cached result trustworthy: a job can't read something that isn't
in its fingerprint, and can't leave anything behind. There is no option to
turn it off; a job whose sandbox can't be set up fails.

## What a job can read

- its declared `inputs`;
- the dependency artifacts its rule reads, including the programs of its
  [tools](tools-and-hosts.md#tools);
- its toolchain: the toolchain's installation directory, the compiler's
  default include and library directories, the configuration's sysroot,
  and the loader and shared libraries of the toolchain's programs (for a
  toolchain from a task or from Nix, see
  [Configurations and toolchains](../guide/configurations.md));
- its declared [host programs](tools-and-hosts.md#host-programs) and their
  `dirs`;
- for a link, the [system libraries](../guide/system-libraries.md) it
  links;
- its own output, temp and home directories;
- the system files and devices that ordinary programs need (below).

Everything else looks to the job as if it doesn't exist. Trying to read,
list, run or write a path that exists outside what the job may access
fails the job, even if its command exits with 0, with an error naming the
job, each path and the kind of access (read, list, execute or write).
Probing a path that doesn't exist at all is fine: the job just sees that
it doesn't exist.

## What a job can write

Only its output directory (`${out}`), its temp directory and its home
directory, plus devices such as `/dev/null`. The home and temp directories
are empty when the command starts and removed when the job ends. After the
command ends, every process it started is killed.

## Network

A job has a private loopback interface (`127.0.0.1` and `::1`) that only
its own processes can reach, so tests can run local servers. Any other
connection, including a DNS lookup, fails the job with an error naming the
address or host it tried to reach. A CMake project that downloads with
`FetchContent` during its build fails this way; download sources with
[rule.http.get](../guide/downloads.md) instead.

A job whose rule grants it the [network capability](writing-rules.md#capabilities),
`use caps.network`, uses the network of the machine that runs it instead,
on your machine or on a [worker](../workers.md): it can resolve host names
and connect to any address. On Linux it can also read what name resolution
and TLS trust need: `/etc/resolv.conf`, `/etc/hosts` (the machine's, not
the one with only `localhost`), `/etc/nsswitch.conf`, `/etc/ssl/certs`,
and the files their symbolic links name. Everything else in this page
applies to it unchanged.

## Environment

A job's environment holds only:

| Variable | Value |
| --- | --- |
| `PATH` | The directories of its toolchain's programs and of its host programs. |
| `HOME` | Its private home directory. |
| `TMPDIR`, `TEMP`, `TMP` | Its private temp directory. |
| `LANG` | `C.UTF-8` |
| `TZ` | `UTC` |
| `USER`, `LOGNAME` | `jolt` |
| | The variables its task lists in `env` ([No hidden inputs](../language/hermetic.md#environment-variables)). |
| | The variables its dependencies export with `export env`, whose `PATH` entries come first ([Configurations and toolchains](../guide/configurations.md#environment-variables-from-a-task)). |

## System files and devices

On Linux, a job also gets:

- `/dev/null`, `/dev/zero`, `/dev/random`, `/dev/urandom`, `/dev/fd/*`,
  `/dev/stdin`, `/dev/stdout`, `/dev/stderr`, and a private, empty
  `/dev/shm`. There is no terminal: `/dev/tty` doesn't exist.
- a `/proc` that shows only the job's own processes, and of `/sys` only
  `/sys/devices/system/cpu`;
- as many CPUs, through `nproc` and similar, as the job was given;
- a user and group named `jolt` (uid and gid 1000), the only entries of
  `/etc/passwd` and `/etc/group`. Your own user name never appears in the
  job or its fingerprint;
- `/tmp` and `/var/tmp` as its private temp directory;
- an `/etc/hosts` with only `localhost`, unless it has the network
  capability (above).

None of this is part of a job's fingerprint.

## Paths in the artifacts

Jobs see the real paths of the machine that runs them, but the C/C++
compiles and links write fixed paths into what they produce: the workspace
root is `/jolt/ws`, the job's output directory `/jolt/out`, a staged
dependency artifact `/jolt/deps/<config>/<task>/<artifact>`, the temp
directory `/jolt/tmp` and the home directory `/jolt/home` (`J:\ws` and so
on, on Windows). Debug information and `__FILE__` therefore name
`/jolt/ws/lib/a.cpp`, whoever built the object, and two machines with
different checkout paths build byte-identical objects. Paths in job output
and logs are shown with your real workspace root.

## Other platforms

macOS and Windows sandboxes are specified with documented exceptions, such
as denying access with a permission error instead of hiding paths, and are
not available yet. See [Status](../index.md#status-of-this-documentation).

Next: [C and C++](../guide/cxx.md).
