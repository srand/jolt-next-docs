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

With `http.extract = true` (the default), the file name must end with
`.tar`, `.tar.gz`, `.tgz` or `.zip`; anything else is an error that says
to set `http.extract = false`. `http.filename` names the file when the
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

An `http` job runs no command and no sandbox; it is the only kind of job
that reaches the network, and only its URL and redirects. It runs where
the task's jobs run, on your machine for a local build, so that machine
needs outbound access to the URL. It uses the proxies in `HTTP_PROXY`,
`HTTPS_PROXY` and `NO_PROXY` of the client's environment, which aren't
part of the fingerprint. It doesn't count toward the CPU limit, and is
shown like other jobs, by its file name:

```text
succeeded protobuf_src@linux-amd64-gcc http protobuf-cpp-3.21.12.tar.gz (3.1 s)
```

Archives compressed with xz, bzip2 or zstd aren't supported yet.

Next: [Common recipes](recipes.md).
