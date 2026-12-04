# Downloads

Jobs have no network, so a build can't fetch sources while it runs
(unless a rule grants its jobs the
[network capability](../rules/writing-rules.md#capabilities)). To
use a release tarball or any other file from the web, download it with
`rule.http.get` (or `rule.http.post`), pinned by its SHA-256:

```jolt
task protobuf_src {
  use rule.http.get
  http.url    = "https://github.com/protocolbuffers/protobuf/releases/download/v21.12/protobuf-cpp-3.21.12.tar.gz"
  http.sha256 = "4eab9b524aa5913c6fffb20b2a8abf5ef7f95a80bc0701f3a6dbb4c607f73460"
  http.strip  = 1
}
```

One `http` job sends a GET request, checks the SHA-256 of the response,
and unpacks it into the `download` artifact's `dir`, `tree/`. With
`http.strip = 1` the leading `protobuf-3.21.12/` of each entry is dropped,
so `tree/CMakeLists.txt` is the project's top-level file. The archive's
empty directories stay, empty, and its symbolic links stay links. A link with an absolute target is first
rewritten as the relative target that names the same path counted from
`tree/`: `bin/sh -> /bin/busybox` becomes `bin/sh -> busybox`, and
`lib -> /usr/lib` becomes `lib -> usr/lib`. Every link's target must then
name a file or directory of the tree; a link that leads outside the tree
(such as `../../etc/passwd`, or `/../etc/passwd`, which climbs above
`tree/`) or names nothing in it fails the job. Hard links become copies
of what they name.

The download is cached like any artifact. Its fingerprint covers the
request (url, headers, body, ...) and the SHA-256, but not the
configuration, so one download serves every configuration and later
builds send no request at all.

Example: `examples/downloads` in the Jolt repository downloads, patches and builds zlib, and checks out a git repository.

## Building a downloaded tree

Read the tree from a task that requires the download, with
[`<task>.download.dir`](../language/artifacts.md#reading-one-dependency-in-a-task-taskartifactfield):

```jolt
task protobuf {
  use rule.cmake
  requires       = [protobuf_src]
  cmake.srcdir   = protobuf_src.download.dir
  cmake.options  = ["protobuf_BUILD_TESTS=OFF", "protobuf_WITH_ZLIB=OFF"]
  cmake.libs     = ["protobuf"]
  cmake.programs = ["protoc"]
}
```

The configure job starts once the download has succeeded and configures
the staged tree. C/C++ tasks that require `protobuf` compile against its installed
headers and link `libprotobuf.a`; rules can run its `protoc` as a tool.
The `download` artifact isn't transitive: only tasks that require
`protobuf_src` directly see it. A rule reads it as `deps.download.dir`.

## Patching a downloaded tree

To fix or adapt third-party sources, keep patch files in the workspace and
apply them with `rule.patch`. It copies a directory, here the download's,
and applies the patches to the copy in the order listed; Jolt applies them
itself, so no `patch` program is needed and every machine gets the same
result:

```jolt
task zlib.patched {
  requires = [zlib_src]
  use rule.patch {
    dir     = zlib_src.download.dir
    patches = ["patches/0001-fix.patch", "patches/0002-add.patch"]
  }
}
```

The patched copy is the `patched` artifact's `dir`; build it as you would
the download, with `cmake.srcdir = zlib.patched.patched.dir`. The download
itself stays unchanged. A patch file is what `git diff`, `git format-patch`
or `diff -u` writes: changed lines, new and deleted files, renames and the
executable flag. `patch.strip` (default 1) drops the `a/` and `b/` of git's
file names; set it as you would `patch -p`.

A hunk must match exactly. If the file has moved lines around it, the
hunk applies at the nearest place it matches and the build prints a note
naming the patch, the hunk and the offset, so that you can refresh the
patch. A hunk that matches nowhere fails the job, as do binary patches and
file names that would leave the copy (absolute, with `..`, or through a
symbolic link that leads out). Changing a patch, its order or the
downloaded sources patches again; anything else reuses the cached result.
See [rule.patch](../reference/builtin-rules.md#rulepatch).

One task can also download, patch and build, passing each tree to the
next rule as a [result](../language/data-flow.md#provides-one-rule-feeds-the-next):
`rule.http.get` provides `dir`, the downloaded tree, and `rule.patch`
provides `dir`, the patched one. Each job waits for the one that writes
its tree:

```jolt
task zlib {
  src = use rule.http.get {
    url    = "https://zlib.net/zlib-1.3.1.tar.gz"
    sha256 = "9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23"
    strip  = 1
  }
  p = use rule.patch {
    dir     = src.dir
    patches = ["patches/0001-fix.patch"]
  }
  use rule.cmake {
    srcdir = p.dir
    libs   = ["z"]
  }
}
```

## A file kept as it is

With `http.extract = false` the file isn't unpacked. The artifact's `dir`
is `file/` and its `file` is `file/<filename>`:

```jolt
task license {
  use rule.http.get
  http.url     = "https://files.example/LICENSE"
  http.sha256  = "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
  http.extract = false
}
```

With `http.extract = true` (the default), the file name decides how it is
unpacked, without any host program:

| Extension | Unpacked as |
| --- | --- |
| `.tar` | a tar archive, into `tree/` |
| `.tar.gz`, `.tgz` | a gzip-compressed tar archive |
| `.tar.xz`, `.txz` | an xz-compressed tar archive |
| `.tar.bz2`, `.tbz2`, `.tbz` | a bzip2-compressed tar archive |
| `.tar.zst`, `.tzst` | a zstd-compressed tar archive |
| `.tar.lz4` | an lz4-compressed tar archive (LZ4 frames) |
| `.zip` | a zip archive |
| `.gz`, `.xz`, `.bz2`, `.zst`, `.lz4` | a single compressed file, decompressed to `tree/<name without the extension>` |

The longest matching extension decides: `a.tar.gz` is a compressed tar
archive, not a single file. A single file is decompressed as it is, so
`http.strip` doesn't apply to it. Any other name is an error that lists
these extensions and says to set `http.extract = false`. A file that
isn't in the format of its extension (a gzip file named `lib.tar.xz`)
fails the job, naming the format. `http.filename` names the file when the
last segment of the URL's path (without its query) isn't its name.

## POST requests

`rule.http.post` sends a POST with `http.body` and `http.headers`:

```jolt
task report {
  use rule.http.post
  http.url     = "https://files.example/report.zip"
  http.headers = { "Accept" = "application/zip" }
  http.body    = "{\"week\": 47}"
  http.sha256  = "0000000000000000000000000000000000000000000000000000000000000000"
}
```

The request may be sent on any machine that runs the job, more than once
(retries), or not at all (a cache hit), so don't use POST for anything
that should happen exactly once on the server.

## What is checked

When the recipe is evaluated, before any job runs:

- `http.url` and `http.sha256` must be set; the URL must be an absolute
  `http://` or `https://` URL and the hash 64 lower-case hex characters;
- a credential header (`Authorization`, `Proxy-Authorization`, `Cookie`,
  in any letter case) is an error that never shows its value: jobs get no
  credentials;
- `http.strip` must not be negative, and only works with extraction;
- `http.filename` must be a plain file name.

When the job runs:

- The SHA-256 of the response body must match, for `http://` and
  `https://` alike: the hash, not the transport, guarantees the content. A
  mismatch fails the job, naming the expected and the actual hash.
- A status other than 2xx fails the job, naming it. Up to 10 redirects
  are followed (with `http.redirect = "error"`, a redirect fails the job).
- Connection and TLS failures, 60 s without data, and statuses 429 and
  5xx are retried up to 3 times, after 1, 4 and 10 s.
- Unpacking keeps only each entry's owner execute bit. An entry that would
  land outside `tree/` (an absolute path, a `..` part, a link leading out),
  a device or FIFO entry, or an archive that can't be read fails the job.

A failed download publishes nothing.

## Where the request is sent from

An `http` job runs no command and no sandbox; it and the `git` job
([below](#git-repositories)) are the only kinds of job that reach the network, and only its URL and redirects. It runs where
the task's jobs run, on your machine for a local build, so that machine
needs outbound access to the URL. It uses the proxies in `HTTP_PROXY`,
`HTTPS_PROXY` and `NO_PROXY` of the client's environment, which aren't
part of the fingerprint. It doesn't count toward the CPU limit, and is
shown like other jobs, by its file name:

```text
succeeded protobuf_src@linux-amd64-gcc http protobuf-cpp-3.21.12.tar.gz (3.1 s)
```

## Git repositories

Sources that live in git, with submodules, come from `rule.git`, pinned
by a full commit id:

```jolt
task ryml_src {
  use rule.git
  git.url        = "https://github.com/biojppm/rapidyaml.git"
  git.rev        = "3f7a9c2e4b1d8a6f0c5e9b2d7a4f1c8e6b3d0a95"
  git.submodules = true
}
```

One `git` job fetches `git.rev` from `git.url` and checks it out, with
`git.submodules = true` also each submodule, recursively, at the commit
the superproject records, from the URL its `.gitmodules` gives (a
relative one, such as `../c4core.git`, is resolved against the
superproject's URL). The checked-out tree is the `git` artifact's `dir`,
`tree/`, without any `.git` directory or file, with its symbolic links,
empty directories and executable flags. Another task reads it as
`ryml_src.git.dir`, as with `download.dir` above; it isn't transitive.

The same task can also build the checkout: `rule.git` provides the
tree as `dir` to the use lines after its own, as the field of a result,
or as `git.dir` in task scope without one:

```jolt
task ryml {
  src = use rule.git {
    url        = "https://github.com/biojppm/rapidyaml.git"
    rev        = "3f7a9c2e4b1d8a6f0c5e9b2d7a4f1c8e6b3d0a95"
    submodules = true
  }
  use rule.cmake { srcdir = src.dir }
}
```

The git job runs first, and the rule after it reads the checkout.

> TODO(docs): `rule.cmake` and `rule.meson` take a `srcdir` that a job of
> the same task produces only once CMAKE-001 S26 and MESON-001 S18 are
> implemented; until then, a rule whose job reads `src.dir` as an input
> works as shown.

The commit id pins every file, so the checkout is cached like a download:
its fingerprint covers `git.url`, `git.rev`, `git.submodules`, `git.lfs`
and `git.sparse`, but not the configuration, `git.depth` or
`git.reference`, which only change how the commit is fetched, nor which
`git` the machine has. A later build, or another configuration, finds
it in the cache and runs no git at all.

- `git.depth` (default 1) is how much history to fetch; `0` fetches all
  of it. Servers such as GitHub and GitLab let a shallow fetch name any
  commit; a server that only allows its branches' tips refuses a commit
  that isn't one, and the job fails with git's message.
- `git.reference` names a local repository, such as a mirror, to borrow
  objects from; it is ignored if it doesn't exist.
- `git.sparse = ["src", "ext"]` checks out only those directories and
  what is below them; files at the top of the repository aren't
  included. Submodules outside them aren't checked out.
- `git.lfs = true` fetches Git LFS objects, with the machine's `git-lfs`;
  otherwise LFS files stay pointer files.

When the recipe is evaluated: `git.url` must be an absolute `https://`
URL without a user name or password (an error never shows the password);
`git.rev` must be a full lower-case commit id, so a branch, a tag or an
abbreviated id is an error; `git.depth` can't be negative; and a
`git.sparse` entry can't be empty, absolute or have a `..` part.

When the job runs, the machine's `git` (found on its `PATH`) runs with a
configuration of Jolt's own: no system or user git configuration, no
hooks, no credential helper, no prompts, `core.autocrlf` off, `https://`
as the only transport, and no filters but Git LFS's with `git.lfs =
true`. It gets the proxies (`HTTPS_PROXY`, `NO_PROXY`, ...) and the TLS
certificate settings (`SSL_CERT_FILE`, `SSL_CERT_DIR`) of the client's or
worker's environment, and nothing else of it. A commit the repository
doesn't have, a refused fetch, a checked-out commit other than
`git.rev`, a submodule URL that isn't `https://` (such as
`git@github.com:biojppm/c4core.git`) or holds credentials, a submodule
path that would leave the tree, or any git failure fails the job, naming
the URL, the commit and git's message or the submodule. Jobs get no
credentials, so only repositories that need no authentication can be
fetched. Like an `http` job, a `git` job runs no command of the recipe and
no sandbox, reaches only the repository, its submodules and their LFS
servers, runs where the task's jobs run, and is shown by the repository's
name:

```text
succeeded ryml_src@linux-amd64-gcc git rapidyaml (2.4 s)
```

Next: [Common recipes](recipes.md).
