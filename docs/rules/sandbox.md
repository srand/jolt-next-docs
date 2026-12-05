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
  default include and library directories (for a clang with which
  `-stdlib=libc++` works, also libc++'s include directories, such as
  `/usr/lib/llvm-21/include/c++/v1`, whatever `-stdlib` the job uses),
  the configuration's sysroot,
  and the loader and shared libraries of the toolchain's programs (for a
  toolchain from a task or from Nix, see
  [Configurations and toolchains](../guide/configurations.md)). Of the
  machine's system library directories, though, only the toolchain's
  runtime files ([below](#system-library-directories));
- its declared [host programs](tools-and-hosts.md#host-programs) and their
  `dirs`;
- for a link, the [system libraries](../guide/system-libraries.md) it
  links;
- its own output, temp and home directories;
- the system files and devices that ordinary programs need (below).

Everything else looks to the job as if it doesn't exist. Some attempts to
reach it fail the job, even if its command exits with 0, with an error
naming the job, each path and the kind of access (read, list, execute or
write):

- reading, listing or checking a path that exists below the workspace
  root, the local cache's directory or your home directory, where the job
  would see your files;
- running a program that exists anywhere on the machine, such as
  `/usr/bin/git` when the rule doesn't use `host.git`;
- writing anywhere outside what the job may write (below).

Anything else is fine: a program that looks for `/etc/ssl`, `/dev/tty`,
locale files or a name in each directory of `PATH` just sees that they
don't exist.

### System library directories

`/lib`, `/lib32`, `/lib64`, `/libx32`, `/usr/lib`, `/usr/lib32`,
`/usr/lib64`, `/usr/libx32`, `/usr/local/lib` and `/usr/local/lib64`; a
cross toolchain's `/usr/<triple>/lib`, `lib32`, `lib64` and `libx32`, and
those of `/usr/local/<triple>`, such as Debian's
`/usr/aarch64-linux-gnu/lib`; and the directories directly in them, such
as the multiarch directory `/usr/lib/x86_64-linux-gnu`, are the machine's
**system library directories**, where every library the machine has
installed lives. When
the compiler reports one of them among its default library directories, a
job reads of it only the toolchain's **runtime files**, the files that its
toolchain's identity covers:

- what the C and C++ drivers read when they link a minimal program, as an
  executable, as a shared library and as a static executable (`-static`),
  as their `-v` output and the linker's `--trace` name them, following
  linker scripts. With Ubuntu's gcc 15 and clang 21 that is, from the
  system library directories, `Scrt1.o`, `crti.o`, `crtn.o`, `libc.so` and
  the files it names (`libc.so.6`, `libc_nonshared.a` and the loader
  `ld-linux-x86-64.so.2`), `libm.so` and the files it names (`libm.so.6`,
  `libmvec.so.1`) and `libgcc_s.so.1`, and for the static link `crt1.o`,
  `libc.a`, and `libm.a` and the files it names (`libm-2.43.a`,
  `libmvec.a`). A toolchain that can't link statically, without `libc.a`,
  goes without these: only a job's `-static` link then fails;
- for a clang with which `-stdlib=libc++` works, what its C++ driver reads
  when it links a minimal program with `-stdlib=libc++`: with Ubuntu's
  clang 21, `libc++.so` and the files it names (`libc++.so.1`,
  `libc++abi.so`);
- and, where the library directories hold them, `crt1.o`, `rcrt1.o`,
  `crti.o`, `crtn.o`, `libc.so`, `libc.a`, `libm.so`, `libm.a`,
  `libpthread`, `libdl`, `librt`,
  `libutil`, `libresolv` and `libatomic` (`.so` and `.a`), `libstdc++.so`,
  `libstdc++.a`, `libsupc++.a`, `libc++.so`, `libgcc.a`, `libgcc_s.so` and
  `libgcc_eh.a`, each the first the compiler's `-print-file-name` finds.

The compiler's own directories below them, such as gcc's
`/usr/lib/gcc/x86_64-linux-gnu/16` or clang's `/usr/lib/llvm-21/lib`, it
reads whole: that is where clang finds the GCC installation whose
libstdc++ it uses. Any other library of a system library directory, such
as `libz.so` of `/usr/lib/x86_64-linux-gnu` or of
`/usr/aarch64-linux-gnu/lib`, a job links only as a
[system library](../guide/system-libraries.md) it requires: a link with
`cxx.libs = ["z"]` doesn't find it.

## What a job can write

Only its output directory (`${out}`), its temp directory and its home
directory, plus devices such as `/dev/null`. On Linux the job sees them at
`/jolt/out`, `/jolt/tmp` and `/jolt/home`, and the dependency artifacts it
reads below `/jolt/deps`, the same paths on every machine, whatever the
local cache's path and your user name. The home and temp directories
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

## Capabilities

Besides the network, a rule can grant its jobs `/dev/kvm`, a named device
or a secret ([capabilities](writing-rules.md#capabilities)). They come from
the machine that runs the job: on your machine from your **machine file**,
`$XDG_CONFIG_HOME/jolt/machine.conf` (by default
`~/.config/jolt/machine.conf`), and on a worker from
[`worker.conf`](../reference/cli.md#jolt-worker):

```text
machine {
  cpus        = 8                                # the machine's CPU limit (default: logical CPUs)
  devices {
    board1 = "/dev/ttyUSB0"
  }
  secrets_dir = "/home/me/.config/jolt/secrets"  # chmod 700, its files chmod 600
}
```

A `cpus` that isn't an integer of at least 1 is an error naming the file,
its line and the value, and no build starts.

- **`caps.kvm`**: the job can read and write `/dev/kvm`, on a machine where
  it exists and your user can read and write it; any number of jobs may
  use it at once. On a machine without it, the job fails before its command
  runs, saying the machine has no usable `/dev/kvm`.
- **`caps.device.<name>`**: the job can read and write the path the machine
  declares as `<name>`, and no other device beyond those below. One job at
  a time uses a device, across every Jolt build and worker of the machine:
  another job that needs it waits, without holding CPUs. A machine that
  doesn't declare the device, or whose path for it doesn't exist, fails
  the job, naming it.
- **`caps.secret.<name>`**: the job gets the secret's value as
  `JOLT_SECRET_<NAME>` and as the file `secrets/<name>` in its temp
  directory, readable only by it; no other secret of the machine. The
  value comes from `JOLT_SECRET_<NAME>` in the environment of `jolt`, or
  else the file `<name>` of `secrets_dir`; a directory or file that others
  can read or write is refused, saying to run `chmod 700` or `chmod 600`.
  A build that would run such a job on your machine without the secret
  fails before it starts, naming the secret and where it was looked for.
  Every occurrence of the value in the job's output and log is shown as
  `****`, and the value never appears in Jolt's output, logs,
  fingerprints, `jolt inspect` or anything sent to the scheduler or the
  shared cache. Changing it doesn't run the job again.
- **`caps.sandbox`**: for jobs that start Jolt sandboxes of their own, such
  as Jolt's own tests. On Linux the job runs without violation detection:
  Linux allows one seccomp listener per process, so the job gets none and
  the sandboxes it starts install theirs and detect their own jobs'
  violations. The job itself is confined as any other: what it can't see
  still looks as if it doesn't exist, its writes outside its directories
  are refused and its connections fail, but none of that is reported or
  fails the job; it fails only when its command does. Any machine offers
  it. On macOS and Windows it changes nothing but the fingerprint.

## Environment

A job's environment holds only:

| Variable | Value |
| --- | --- |
| `PATH` | The directories of its toolchain's programs, not of its runtime files or libraries, and of its host programs. A gcc or clang of the machine finds `as`, `ld` and `ar` there in its own directories, never in those of your shell's `PATH` ([Configurations and toolchains](../guide/configurations.md#toolchains-installed-on-the-machine)). |
| `HOME` | Its private home directory. |
| `TMPDIR`, `TEMP`, `TMP` | Its private temp directory. |
| `LANG` | `C.UTF-8` |
| `TZ` | `UTC` |
| `USER`, `LOGNAME` | `jolt` |
| | The variables its task lists in `env` ([No hidden inputs](../language/hermetic.md#environment-variables)). |
| | The variables its dependencies export with `export env`, whose `PATH` entries come first ([Configurations and toolchains](../guide/configurations.md#environment-variables-from-a-task)). |
| `JOLT_SECRET_<NAME>` | Each secret its rule grants it ([capabilities](#capabilities)). |

## System files and devices

On Linux, a job also gets:

- `/dev/null`, `/dev/zero`, `/dev/random`, `/dev/urandom`, `/dev/fd/*`,
  `/dev/stdin`, `/dev/stdout`, `/dev/stderr`, and a private, empty
  `/dev/shm`. There is no terminal: `/dev/tty` doesn't exist. Other
  devices only through [capabilities](#capabilities).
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

## Dependency artifacts

A job reads the artifacts of its dependencies where its command names
them, below its own staging directory (`deps/<fingerprint>/` and
`deps/<config>/<task>/<artifact>/`). On Linux these are read-only views of
the local cache's own copy, mounted in the job's sandbox: staging an
artifact costs the same however many files it holds, writes nothing per
file, and many jobs share one copy. A job that tries to write into one
gets a read-only file system error, and the cache's copy stays as it was.
On macOS and Windows each job gets its own copy instead, cloned where the
file system can.

## Paths in the artifacts

Jobs see the real paths of the workspace, the toolchain and host
programs, and on Linux their own directories at fixed paths (above). The
C/C++ compiles and links write fixed paths into what they produce: the workspace
root is `/jolt/ws`, the job's output directory `/jolt/out`, a staged
dependency artifact `/jolt/deps/<config>/<task>/<artifact>`, the temp
directory `/jolt/tmp` and the home directory `/jolt/home` (`J:\ws` and so
on, on Windows). Debug information and `__FILE__` therefore name
`/jolt/ws/lib/a.cpp`, whoever built the object, and two machines with
different checkout paths build byte-identical objects. Paths in job output
and logs are shown with your real workspace root.

## What the machine needs

On Linux the sandbox is made of unprivileged user namespaces, which need
Linux 5.10 or newer with user namespaces enabled. Before the first job,
`jolt` tries in a short-lived process what the sandbox does (create the
namespaces, map your user, mount a tmpfs); if something fails, the job
fails with an error naming the step and how to enable it:

- `user.max_user_namespaces` must be positive, and on Debian
  `kernel.unprivileged_userns_clone` must be 1.
- Ubuntu 23.10 and newer restrict unprivileged user namespaces with AppArmor
  (`kernel.apparmor_restrict_unprivileged_userns=1`) to programs whose
  AppArmor profile allows them. Jolt's profile is `packaging/apparmor/jolt`
  in Jolt's sources. It allows user namespaces for the `jolt` binary and
  confines nothing else. Its name is the binary's real path,
  `/usr/local/bin/jolt`; if yours is elsewhere, change it, then install it
  once:

  ```sh
  sed "s|^profile [^ ]*|profile $(readlink -f "$(command -v jolt)")|" packaging/apparmor/jolt > jolt
  sudo install -m 644 jolt /etc/apparmor.d/jolt
  sudo apparmor_parser -r /etc/apparmor.d/jolt
  ```

  The profile follows the path, not the file: replacing the binary at the
  same path keeps it. Setting `kernel.apparmor_restrict_unprivileged_userns=0`
  also works, for every program on the machine.

## Other platforms

macOS and Windows sandboxes are specified with documented exceptions, such
as denying access with a permission error instead of hiding paths, and are
not available yet. See [Status](../index.md#status-of-this-documentation).

Next: [C and C++](../guide/cxx.md).
