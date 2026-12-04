# Container images

Jolt builds container images itself, without Docker, a daemon or any
container runtime, in three builtin rules:

- `rule.oci.pull` fetches an image pinned by its digest and publishes it
  as an OCI image archive;
- `rule.oci.build` assembles an image from a Dockerfile, on base images
  that other tasks pull or build, and files of the workspace;
- `rule.oci.push` uploads the images of the tasks a task requires.

Jolt talks to registries with the OCI distribution API over HTTPS; no job
gets network access.

Example: `examples/oci` in the Jolt repository pulls, builds and pushes an image, and runs a program inside it.

## Pulling an image

```jolt
task busybox {
  use rule.oci.pull {
    image  = "docker.io/library/busybox"
    digest = "sha256:7b3ccabffc97de872a30dfd234fd972a66d247c8cfc69b0550f276481852627c"
    name   = "busybox:1.36"
  }
}
```

One `oci.pull` job fetches the manifest or index that `digest` names
and checks that its digest is `digest`. For an index it picks the image of
`platform` (by default the configuration's `<os>/<arch>`, such as
`linux/amd64`), then fetches the image's config and layers, checking each
one's digest. The image artifact holds the archive `busybox.oci.tar`, which
holds the image of that one platform.

The pull is cached like any artifact. Its fingerprint covers `image`,
`digest` and `platform`, not `name`, so a later build, or another machine
with the shared cache, sends no request to the registry.

The job fails, and publishes nothing, when the registry can't be reached
or answers with an error, when it serves content with another digest (the
error names both), when an index has no image for the platform (the error
lists the platforms it has), or when a config or layer has another digest
than its manifest says.

`image` must name its registry (`docker.io/library/busybox`, not
`busybox`) and `digest` must be `sha256:` followed by 64 lower-case
hexadecimal characters; anything else is an error where the task sets it.

## Building an image from a Dockerfile

```jolt
task app.image {
  requires = [busybox, app]
  use rule.oci.build {
    tags = ["registry.example/app:1.0"]
  }
}
```

with `Dockerfile` next to the recipe:

```dockerfile
FROM busybox:1.36
COPY hello.sh /hello.sh
CMD ["/hello.sh"]
```

Jolt reads the Dockerfile and writes the image's layers and configuration
directly. Each `COPY` and `ADD` adds one layer whose entries are sorted by
path, owned by 0:0 unless `--chown` says otherwise, with every time 0, and
the image's config has time 0 too: the same inputs give an image of the
same digest on any machine. The image artifact holds the archive
`app.image.oci.tar`, tagged with `tags` (by default the task's name).

Supported instructions:

| Instruction | What it does |
| --- | --- |
| `FROM` | `scratch`, an earlier stage (`AS <name>`), an image a task in `requires` provides (the `name` of a `rule.oci.pull` image or a tag of a `rule.oci.build` image), or the `name` of an image a `rule.oci.pull` on an earlier use line of the same task pulls. Nothing is pulled. |
| `COPY`, `ADD` | Files and directories of the context (`oci.context`, by default the recipe's directory), or of an earlier stage with `COPY --from=<stage>`; `--chown=<uid>:<gid>` as numbers and `--chmod=<octal>`. `ADD` also unpacks a local tar archive (plain or gzip); it fetches nothing. |
| `ENV`, `ARG`, `LABEL`, `WORKDIR`, `USER`, `ENTRYPOINT`, `CMD`, `EXPOSE`, `VOLUME`, `STOPSIGNAL` | Set the image's configuration. `ARG`s take `oci.buildargs`. |

`RUN` isn't supported yet: a Dockerfile with `RUN` in a stage that is
built is an error naming its line. So are `HEALTHCHECK`, `ONBUILD`,
`SHELL` and flags such as `COPY --link`. What an image needs comes from
its base image or from files other tasks build: copy a program another
task links, rather than compiling it in the image.

A `FROM` that names an image no task in `requires` provides, and that the
task doesn't pull on an earlier use line, is an error naming the
Dockerfile's line, before anything runs.

### Pulling and building in one task

A task can pull its base image itself:

```jolt
task app.image {
  base = use rule.oci.pull {
    image  = "docker.io/library/busybox"
    digest = "sha256:7b3ccabffc97de872a30dfd234fd972a66d247c8cfc69b0550f276481852627c"
    name   = "busybox:1.36"
  }
  use rule.oci.build {
    tags = ["registry.example/app:1.0"]
  }
}
```

The `FROM busybox:1.36` of the Dockerfile names the pulled image: the
build's job waits for the pull's and reads its archive, and pulls
nothing. The task's image artifact is the built image, without the pulled
image's `name`.

`rule.oci.pull` provides the image's `archive`, `name`, `digest` and
`platform` as the fields of its result, `base.name` and so on, for the
task's later use lines. Without a result they go into task scope as
`oci.archive`, `oci.name`, `oci.digest` and `oci.platform`, where a later
`rule.oci.build` receives them: it then builds for the pulled image's
platform. A pull's own `name`, `digest` and `platform` come only from its
use block, never from task scope, so two unassigned pulls in one task each
pull the image their own block names, for their own platform. The task
has one image artifact, which the second pull's image replaces: the first
pull's job runs only if a job that runs reads its image, as a
`rule.oci.build` between the two does.

A task that pulls an image and builds one publishes the built image,
whichever use line comes first. Two pulls of one task under one name, or
two dependencies that publish images under the same name, are errors
naming both: a `FROM` naming it would be ambiguous.

`oci.context` and `oci.source` take workspace paths only: a directory
that a job of the task produces, such as the `dir` of a
`rule.http.get`, is an error naming the param and its line.

### Stages

Each stage that the target stage (`oci.target`, by default the last)
needs gets an `oci.build` job of its own, named by the stage's name or
position, such as `app.image oci.build docs`. A stage's job waits only
for the stages it names in `FROM` and `COPY --from`, so independent
stages are built in parallel, and a stage whose inputs didn't change is
found in the cache while the others are built again. A stage the target
doesn't need gets no job.

### Other settings

- `oci.source`: the Dockerfile's path, or its text if it has a newline.
- `oci.platform`: the image's platform, by default the configuration's
  `<os>/<arch>`.
- `oci.labels` and `oci.annotations`: added to the image's configuration
  and manifest.
- `oci.compression`: `gz`, `bz2`, `xz`, `zst` or `lz4` compresses the
  whole archive with gzip, bzip2, xz, zstd or lz4 (LZ4 frames); the
  archive is then `<task>.oci.tar.<compression>`, for example
  `app.oci.tar.zst`, which the `zstd` tool decompresses.
- `oci.extract = true`: the artifact holds the image's root file system,
  `rootfs/`, instead of an archive. Its empty directories stay, empty,
  and its symbolic links stay links. A
  link with an absolute target is rewritten as the relative target that
  names the same path counted from `rootfs/`: `bin/sh -> /bin/busybox`
  becomes `bin/sh -> busybox`, and `lib -> /usr/lib` becomes
  `lib -> usr/lib`. Every link must then name a file or directory of
  `rootfs/`, or the job fails, naming the link. Hard links become copies.

  The layers are applied within `rootfs/`, as a container runtime applies
  them. A layer entry, a whiteout or a hard link's target below a
  symbolic link that an earlier entry or layer made goes through the link
  when the link names a directory inside `rootfs/`: `lib/x.so` after
  `lib -> usr/lib` lands in `usr/lib/x.so`, and `lib` stays a link. An
  absolute target counts from `rootfs/`, never from the machine's root. A
  link on the way that leads outside `rootfs/` (`../../outside`, or a
  chain of links or `..` that climbs out) or names nothing (including a
  cycle of links) fails the job, naming the job, the layer's digest, the
  entry and the link; nothing is written or removed outside `rootfs/`. A
  directory entry replaces a link at its path. The same applies to the
  stages that `COPY --from` reads, whose links keep their targets as the
  layers give them.

Symbolic links in the build context are copied as links, with their
targets, and never followed.

The job's fingerprint covers the Dockerfile, the path, content and mode
of each file its `COPY` and `ADD` read, the params and the base images.
Editing one of them builds the image again; nothing else does.

## Pushing images

```jolt
task app.push {
  requires = [app.image]
  use rule.oci.push
}
```

For each image artifact of the tasks in `requires`, one `oci.push` job
uploads the blobs the registry doesn't have yet, then the manifest, under
each reference: the image's tags, or `refs` if the task sets them:

```jolt
task busybox.mirror {
  requires = [busybox]
  use rule.oci.push {
    refs = ["registry.example/mirror/busybox:1.36"]
  }
}
```

A push job is never looked up in a cache and publishes nothing: it runs in
every build that requests its task, after the image it pushes, even when
that image was found in the cache. Its line names each reference and the
image's digest:

```text
succeeded app.push@linux-amd64-gcc oci.push app.oci.tar registry.example/app:1.0@sha256:3f1c... (0.4 s)
```

A pulled image has no tags, so pushing one needs `refs`. A task pushes
an image it builds itself by giving `archive` the result of its build:

```jolt
task app.release {
  requires = [busybox]
  img = use rule.oci.build { tags = ["registry.example/app:2.0"] }
  use rule.oci.push { archive = [img.archive] }
}
```

The push job waits for the build's. Without a result it works too: after
an unassigned `rule.oci.build` or `rule.oci.pull` of the same task,
`archive` defaults to the task's own image, not to the images of the tasks
it requires:

```jolt
task app.release {
  requires = [busybox]
  use rule.oci.build { tags = ["registry.example/app:2.0"] }
  use rule.oci.push
}
```

A task that uses `rule.oci.push` with no image to push, because it
requires no task with an image artifact, doesn't set `archive` and pulls
or builds no image of its own before the push, is an error, as is a ref
that isn't `<registry>/<repository>:<tag>`.

With `--remote`, push jobs run on the client.

## Credentials

Requests are anonymous until a registry asks for authentication. Then
Jolt uses the registry's entry in the Docker config file of the machine
that runs the job: `$DOCKER_CONFIG/config.json`, or else
`~/.docker/config.json`. An entry's `auth` (base64 of `user:password`) or
`identitytoken` is used; credential helpers (`credsStore`, `credHelpers`)
aren't run. `docker login` writes such an entry when no credential helper
is configured.

Credentials never appear in fingerprints, logs, artifacts or Jolt's
output. A registry that refuses them fails the job with an error naming
the reference.

## The image artifact

| Field | Holds |
| --- | --- |
| `archive` | `[<task>.oci.tar]`: the OCI image archive |
| `digest` | `[<task>.digest]`: a file holding the digest of the image manifest in the archive |
| `name` | `rule.oci.pull` only: the name Dockerfiles use, `name` or else `image` |
| `tags` | `rule.oci.build` only: the image's tags |
| `rootfs` | `rule.oci.build` with `oci.extract = true`, instead of `archive`: `[rootfs/]` |
| `platform` | the image's platform |

`archive` and `digest` are lists of one path, so that a rule reads the
archives of every required task as `deps.image.archive`. The digest of
the image manifest is a file because, for an index, it is known only once
the job has run.

## Running jobs inside an image

A configuration can run its jobs with an image's root file system as `/`,
so that the tools a test or a build needs come from the image on every
machine and worker, with nothing installed on them. Name the task that
publishes the image with `root`:

```jolt
config py-env {
  os        = "linux"
  arch      = "amd64"
  toolchain = "gcc"
  root      = task py.env
}
```

```jolt
# images/jolt.build
task py.env {
  use rule.oci.pull
  oci.image  = "docker.io/library/python"
  oci.digest = "sha256:..."
}
```

```jolt
# tests/jolt.build
task test {
  use config.py-env
  requires = [app@linux-amd64-gcc]
  use rule.py.test
}
```

The root task is built in the builtin configuration `host`, or in the
configuration that `@<config>` names after it, `root = task
py.env@linux-amd64-gcc`; never inside the image itself. Its image must be
for the configuration's execution platform, and published as an OCI image
archive: an image built with `oci.extract = true`, published as `rootfs/`,
can't be a root; drop `extract` to make it one.

Every job of a task instance in the configuration that runs a command then
runs inside the image:

- The image is `/`, read-only. Jolt unpacks its layers itself, once per
  image digest, into the local cache, checking each layer's digest. The
  unpacked image counts toward the cache's size limit and is evicted, least
  recently used first, like an artifact, but never while a job runs in it,
  in this build or another. `jolt clean` without a request removes it,
  except one that a running job uses, which it keeps and names; `jolt clean
  <request>` removes no image, which serves every job of its digest. A job
  that needs it again unpacks it again.
- The job's inputs, the dependency artifacts it reads, `${out}` and its
  temp and home directories are mounted on top at their usual paths; the
  temp directory is `/tmp`. Nothing else of the machine is visible. The job
  sees the image's own `/etc/passwd` and `/etc/group`, as the image has
  them.
- Its environment starts from the image's `ENV`, its `PATH` included, then
  gets `HOME`, `TMPDIR` and `USER` as every job does, and the variables the
  recipe declares and its dependencies export. `LANG` and `TZ` come from
  the image's `ENV`; only when it sets none are they `C.UTF-8` and `UTC`.
- Host programs (`${host.python3}`, and the `python3` of a `python { ... }`
  job), system libraries and the configuration's toolchains are found
  inside the image, on its `PATH` and its compiler's library directories:
  - C/C++: the kind's drivers on the image's `PATH`, or a toolchain
    definition's drivers (`cxx = "/usr/bin/g++-13"`), which are paths inside
    the image. Its `version` is checked against the image's compiler.
  - go: `go` on the image's `PATH`, asked inside the image for its `GOROOT`
    and version (`go env GOROOT GOVERSION`).
  - rust: `rustc` and `cargo` on the image's `PATH` (for rustup's proxies,
    those of the sysroot), `rustc` asked inside the image for its version,
    host and sysroot. The sysroot must have the target's standard library,
    `lib/rustlib/<target>/lib`.
  - A system library with `pkgconfig = "<module>"`: Jolt's own pkg-config
    reads the image's `.pc` files, searching the image's `PKG_CONFIG_PATH`
    (from its `ENV`), the `pkgconfig/` directories of the image's compiler's
    library directories and `<prefix>/share/pkgconfig` for their prefixes,
    then pkg-config's default directories `/usr/local/lib/<target>/pkgconfig`,
    `/usr/local/lib/pkgconfig`, `/usr/local/share/pkgconfig`,
    `/usr/lib/<target>/pkgconfig`, `/usr/lib64/pkgconfig`,
    `/usr/lib/pkgconfig` and `/usr/share/pkgconfig`, where `<target>` is
    the compiler's, as `x86_64-linux-gnu`. The paths its flags give are
    paths inside the image. The machine's pkg-config is never run.
- Their identities are the image's digest and their paths inside it, with
  a toolchain's version (and go's `GOROOT`, rust's sysroot and host); Jolt
  doesn't hash their contents, nor a go toolchain's `GOROOT` or a rust
  toolchain's sysroot. Every such job's fingerprint includes the image's
  digest: another image runs the jobs again, and the same image gives the
  same fingerprints on every machine.

A task of another configuration that the test requires, such as `app`
above, is built outside the image as usual, and the job reads its program
like any dependency's artifact. A program that runs inside the image must
work there: link it statically, or build it in the image's configuration.

Jobs that Jolt runs itself, without a command in a sandbox (downloads with
`rule.http.get` and `rule.git.checkout`, patches, the fetches of Go
modules and Rust crates, `oci.pull`, `oci.build` and `oci.push`, the import
jobs of CMake and Meson, and the jobs that merge test reports), run as Jolt
on the machine, as in any configuration, not in the image.

With `--remote`, such a job needs no toolchain of the workers: the
scheduler places it by its execution platform only, and the worker fetches
the image from the shared cache and unpacks it as the client would. The
client sends the paths of the C/C++ drivers it found inside the image with
the job, so the worker runs the same drivers whatever a toolchain
definition names; go and rust are found on the image's `PATH` there as on
the client. A worker given a job in an image that uses a C/C++ toolchain
but whose description names none, as a client of another Jolt version
sends it, fails the job, naming it and the image's digest: clients and
workers of different Jolt versions aren't supported together.

Errors:

```
test@py-env: the configuration "py-env" has root = task app, but the task "app" publishes no image: a root task publishes an image artifact, as rule.oci.pull and rule.oci.build do
test@py-env: the configuration "py-env" runs its jobs on linux/amd64, but the image of its root task "py.env" is for linux/arm64
jolt.workspace:5:3: the root tasks of the configurations form a cycle: "a", whose root task is built in "b", whose root task is built in "a"; a root task is built outside the configurations whose jobs run in its image
```
