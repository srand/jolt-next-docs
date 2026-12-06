# Caching and fingerprints

Jolt never runs a job whose result it already has. This page explains what
decides that, so you can predict what a change rebuilds, and how to find
out why something did.

## Fingerprints

Every job that produces an artifact has a **fingerprint**: a BLAKE3 hash
of everything that can influence its result. Its artifact is stored and
looked up under that fingerprint. A job's influences are:

- the fingerprint format version (changes only when a Jolt release changes
  how fingerprints are computed) and the job's kind;
- its task, parameters, and the configuration attributes the task read,
  plus the target OS and architecture;
- the toolchain's identity (see
  [Configurations and toolchains](guide/configurations.md#toolchains-installed-on-the-machine));
- each workspace input, by path and content hash, and whether it is
  executable; a symbolic link by its path and target, never followed;
- each input produced by another job, by that job's fingerprint;
- its command, with placeholders such as `${out}` left symbolic, and its
  outputs;
- the environment variables its task passes in, with their values;
- host programs and system libraries, by the hash of their files;
- its tools, by the fingerprints of the jobs that built them;
- the names of the [capabilities](rules/writing-rules.md#capabilities) its
  rule grants it, such as `network` (what the network serves isn't an
  influence);
- the salt of the build, if any (see below).

Not influences: timestamps, file owners and permissions other than the
executable bit, your checkout path, your user name, the machine's name,
and a job's [resources](rules/resources.md). Two machines with the same
inputs and toolchain compute the same fingerprints, on any OS.

## How a build uses the cache

For every job a build needs, Jolt looks up its fingerprint, first in your
**local cache** and then, when one is configured, in the **shared cache**.

- A hit on an artifact you asked for is fetched into `.jolt/out`. A hit on
  any other artifact costs nothing; it isn't even downloaded unless a job
  that runs needs it.
- A miss runs the job. When it succeeds, its artifact is stored in the
  local cache.

A build where everything hits runs no command at all, and prints nothing
at the default level.

The local cache is per user and machine (`~/.cache/jolt` on Linux, or
`$XDG_CACHE_HOME/jolt`) and is shared by all your workspaces and
checkouts: a branch you built in one checkout is a hit in another. It
evicts the least recently used artifacts when it grows past its limit (by
default 10% of its file system, at most 100 GiB), and drops corrupt
artifacts. The images that jobs run in (`root = task <image>`), which it
also holds unpacked, count toward the limit and are evicted the same way,
except while a job runs in one.

Each job that runs has a staging directory in the local cache's `jobs/`
(a worker's in `worker/jobs/`), which it removes when it ends. A build that
is killed (`kill -9`, the out-of-memory killer, a CI job's time
limit) can't, so every job holds a lock on its staging directory that the
system releases when the process ends. Opening the local cache, which
every `jolt` command and worker does, and making room in it remove the
staging directories that no process holds; those of jobs running in other
builds stay.

Each file's content hash is checked once, when it is stored (a file from
the shared cache is also checked as it arrives), and the result is
recorded with the file's inode number, size, modification time and change
time. Whenever the file is read again, staged into a job or copied to
`.jolt/out`, only those are compared, and the file is hashed again only if
one of them changed: staging an unchanged 40,000-file toolchain reads none
of its files. Any write to a file changes its times, so a file changed in
place, by a job or anyone else, is found the next time it is read, and the
artifact is removed with a warning naming its fingerprint. What isn't
found is a change that leaves all four as recorded, such as silent
corruption of the disk itself; `jolt clean` removes the cache's
artifacts if you suspect that.

The files of the local cache's artifacts have no write permission, and a
requested artifact's files aren't copied into `.jolt/out` where they don't
have to be: on a file system that can clone files (Btrfs, XFS), each is a
clone that shares the cache file's blocks until either is written; else,
if `.jolt/out` and the local cache are on the same file system, each is a
hard link to the cache's own file, read-only like it; otherwise a copy.
A large program in `.jolt/out` then costs no time or space to place. A
hard-linked file is the cache's file: if you give it write permission and
change it, the next build finds the artifact corrupt, warns, and builds or
fetches it again. Copy a file out of `.jolt/out` before you edit it.

Jolt also keeps what it learns about each toolchain by running its drivers
(its version, search directories, `as`, `ld` and `ar`, runtime files),
so that a build starts without running them again. That is checked before
each build against the drivers, the programs they run, the directories
they search and the environment variables they read, PATH included; any
change discovers the toolchain again. `jolt build --probe-toolchains`
discovers every toolchain again regardless, and evaluates the Nix shell
the workspace names again (see
[Building in a Nix shell](remote-builds.md#building-in-a-nix-shell)).

An artifact holds files and **symbolic links**. A link is stored by its
path and target string, with no content, so a tree such as a root file
system with hundreds of links to one program holds one copy of it, and a
link counts zero bytes toward the cache's limit. Links are recreated as
links wherever the artifact goes: in the local and shared caches, in
`.jolt/out`, and in the sandbox of a job that reads it. Since a job that
reads an artifact depends on the fingerprint of the job that wrote it,
changing only a link's target rebuilds the readers. A named artifact may
name just a link, as `rule.cmake`'s `bin` artifact names
`install/bin/protoc`, a link to `protoc-3.21.12.0`: wherever such a link
is placed by name, as a tool's program, a dependency's file or in
`.jolt/out`, what it names in the same job's artifact is placed beside it
too, with every link of a chain. On Windows, where a
worker may not be allowed to create links, a link is placed as a copy of
what it names; fingerprints stay the same on every OS. See
[Writing rules](rules/writing-rules.md) for what a link's target may be.
Unpacking an archive (`http.extract`) or an image (`oci.extract`)
rewrites a link's absolute target as the relative target that names the
same path in the unpacked tree, so `bin/sh -> /bin/busybox` is kept as
`bin/sh -> busybox`; an absolute link that a job writes fails the job.
The shared cache's server checks every link of an upload: a path and a
target and nothing else, a path that no other file, link or directory of
the upload has, and a target that names a file or directory of the same
artifact. One bad link refuses the whole upload.

An artifact also keeps its **empty directories**, so that a root file
system keeps the `tmp/`, `proc/` or empty `usr/lib/` that programs expect,
and a link may name an empty directory. An empty directory below a
declared output directory, or a declared output directory that is empty
itself, is stored by its path alone, with no content, and counts zero
bytes toward the cache's limit; `${out}` itself never is. A directory that
holds anything isn't stored on its own. Unpacking an archive
(`http.extract`) or an image (`oci.extract`) keeps their empty
directories in `tree/` or `rootfs/`. Empty directories are created
wherever the artifact goes: in the local and shared caches, in
`.jolt/out` and in the sandbox of a job that reads it, and a reader sees
them by their paths, so adding or removing one rebuilds it. The shared
cache's server checks every empty directory of an upload: a path and
nothing else, a path no other entry has, and nothing of the upload below
it. One bad entry refuses the whole upload.

The **shared cache**, named in `jolt.workspace`, lets a team and CI share
artifacts: a hit there is downloaded into your local cache, and a client
whose token may write uploads the artifact of every job it runs. If it is
unreachable, a build only loses speed. See
[The shared cache](shared-cache.md).

## The workspace index

Content hashes come from the **workspace index**, which spares a build
from reading every file again. When a build starts, the walk that finds
your recipes also lists every file, symbolic link and directory of the
directories it walks (not hidden or excluded directories, nor nested
workspaces you don't include; the files of included workspaces, local or
remote, are in it). A file whose size and modification time are those it
had when it was last hashed keeps its hash; every other file is hashed
again, in parallel. Files that no longer exist leave the index.

The index is a snapshot, taken once at the start of a build: every
fingerprint of the build uses it. If you edit a file the build reads while
it runs, the job that reads it fails with an error naming the file and
saying it changed during the build, and stores no artifact, so that no
result is cached under a fingerprint of content it wasn't built from. The
next build indexes the new content.

Each checkout or worktree has its own index, in the local cache:
`~/.cache/jolt/indexes/<hash of the workspace root's path>`, a binary
file that a build rewrites only when something changed. The workspace
itself holds none. The same file keeps the hashes of files outside the
workspace that fingerprints read, such as the toolchain's programs, host
programs and system libraries, by absolute path, so that they are hashed
again only when their size or modification time changes. A file modified
less than 2 seconds before it was hashed is hashed again by the next
build, as a change in the same tick of the clock wouldn't show in its
time. A damaged or truncated index file is ignored and rebuilt: the first
build after it hashes every file once. `jolt inspect` reads the index but
never writes it.

Hashing takes CPUs of the machine's CPU limit and of the build's `-j`, one
per hashing thread, but never waits for them: it always hashes on at least
one thread, and adds one for each CPU that is free. Walking the tree takes
none. `jolt build -vv` prints each file the build hashed and a summary
line, such as `index: 104211 entries, 3 hashed on at most 3 threads, in
0.31 s`.

## What rebuilds, and why

Because a job's inputs include the fingerprints of the jobs it reads from,
a change ripples exactly as far as it matters:

- Change a `.cpp` file: its compile reruns, then the archive or link that
  uses the object. Other compiles hit.
- Change a define in a [file block](language/file-blocks.md): only the
  compiles of the matching files rerun.
- Change a configuration attribute: only tasks that
  [read it](language/switch.md#reads-decide-what-rebuilds) rebuild.
- Change a [preset](language/presets.md) value: only the jobs whose rules
  read it.
- Upgrade the compiler: every compile and link rebuilds; a download
  doesn't.
- Change a job's `resources`: nothing rebuilds.

### Headers

A compile is fingerprinted by the headers it **actually read**, not by
every header it could have read. A compile's **candidate headers** are the
headers the task lists in `cxx.headers` and those in the `headers`
artifacts of its dependencies. Jolt computes a **base fingerprint** with
the candidates' paths only, and after the compile has run, records which
candidates the compiler reported reading, with their content hashes, as an
**include record** under the base fingerprint. The next build finds the
record whose headers still have the same contents, and from it the
compile's fingerprint.

So:

- Changing a header that a compile didn't include doesn't rerun it.
- Changing one it did include reruns it.
- Adding, removing or renaming a candidate header changes the base
  fingerprint, so every compile of the task is looked up afresh. This
  also catches a new header that shadows another one.

Headers in the toolchain's default include directories and sysroot are
covered by the toolchain's identity instead. This is also why every header
your code includes from the workspace must be listed in `cxx.headers` (or
exported by a dependency): an unlisted header can't be read in the
sandbox.

Any job of your own rules can work the same way: declare the files it may
read as `candidates` and have its command name the ones it read in a
`depfile` ([Candidates and depfile](rules/writing-rules.md#candidates-and-depfile)).

## Forcing and salting

- `jolt build --force app` (`-f`) runs every job of the requested task
  instances again, whatever the cache holds. Their dependencies aren't
  forced, and the forced results are kept locally but never shared.
- `jolt build --salt <text>` (`-s`) mixes the text into every fingerprint
  of the build, dependencies and tools included. Builds with the same salt
  share artifacts; builds with different salts, or none, never do. Use it
  to quarantine a build, for example to rule out a bad cache entry or to
  check that a build is reproducible from scratch.

These are the only ways to bypass cache hits.

## Debugging a rebuild

`jolt inspect -vv <request>` shows, for each job of a task instance, its
fingerprint, whether the local cache holds it, and every influence as it
is fingerprinted. Save the output before and after a change and compare
them to see which influence changed:

```console
$ jolt inspect -vv greet > before.txt
$ # ... change something ...
$ jolt inspect -vv greet > after.txt
$ diff before.txt after.txt
```

An excerpt:

```text
Jobs
  greet@linux-amd64-gcc cxx.compile src/greet.cpp.o
      fingerprint  df196171...29501a7 (in the local cache)
      inputs       greet/src/greet.cpp, greet/include/greet/greet.h
      outputs      src/greet.cpp.o
      command      ${toolchain.cxx} -x c++ -std=c++20 -Og -g -Wall -Wextra -Igreet/include ...
      influences
        format version  1
        kind            cxx.compile
        task            greet
        target          linux/amd64
        toolchain       eda7476d...85f3e7b8
        input           greet/src/greet.cpp 12305931...6d61c1cd
        candidate       greet/include/greet/greet.h
        argument        ...
        output          src/greet.cpp.o
        base            3b51848c...1d6e28d3
        read            greet/include/greet/greet.h d5b30190...efe3a0e8c6
```

When the command line itself isn't what you expected, `jolt inspect
<request>` (without `-vv`) shows, under each rule, every param's value
and where it came from: the task, a preset, a class or component, a base
task, a use block, a rule that provided it, or the param's default, with
file and line. It also lists the per-file values of the sources that
`file` blocks change. `jolt inspect rule.<name>` shows a rule's params
and their defaults, and `jolt inspect preset.<name>` a preset's values.

`jolt inspect` never runs a job and never changes the cache. With
`--salt <text>` it shows the fingerprints that a salted build would
compute, and `--json` prints the same information as one JSON document.
`jolt build -vv` prints, for each lookup, the fingerprint and whether it
hit, and the include record that matched for compiles; the build's
`.jolt/log/<id>/jolt.log` always holds that level of detail.

## Removing results

`jolt clean <request>` removes the artifacts and include records of the
requested task instances from the local cache, and their directories in
`.jolt/out`; their dependencies stay. `jolt clean` alone removes `.jolt/out`,
`.jolt/log` and the whole local cache, which all your workspaces share, so
it asks first (`--yes` skips the question), including the unpacked images
that jobs run in. Artifacts that a running build holds, and images that a
running job uses, are never removed. Either form also removes the staging
directories that killed builds left, and counts them in the space it says
it freed.
