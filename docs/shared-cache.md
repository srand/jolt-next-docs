# The shared cache

The shared cache lets developers and CI get each other's artifacts as
cache hits. CI builds a commit once and uploads its artifacts; a developer
who builds the same commit downloads them instead of compiling.

It is one server, `jolt cache serve`, that every client reaches over
TLS 1.3 with a token. Only tokens that may write (roles `ci` and `worker`)
add artifacts; developers' tokens (role `developer`) only read, so one
developer's machine can never put a bad artifact in front of everyone.

## Running the server

On the server's host, give it a certificate and key, for example from your
company's CA, in `/etc/jolt/cache.conf`:

```text
cache {
  listen      = ":9090"
  storage     = "/var/lib/jolt/cache"
  certificate = "/etc/jolt/tls/cache.pem"
  key         = "/etc/jolt/tls/cache.key"
}
```

```sh
jolt cache serve
```

It logs `ready on :9090 with storage /var/lib/jolt/cache` once it serves.
See [`jolt cache serve`](reference/cli.md#jolt-cache-serve) for every
setting.

Then create a token for each person and CI pipeline, on the same host:

```sh
jolt token create --role ci          # for CI: read and write
jolt token create --role developer   # for a developer: read only
```

Each prints the token once. `jolt token list` shows the tokens' ids and
roles, and `jolt token revoke t-3` revokes one; a revoked token is refused
on its next request.

## Pointing a workspace at it

In `jolt.workspace`:

```text
workspace {
  ca = "certs/company-ca.pem"
  cache { url = "https://cache.example:9090" }
}
```

`ca` names a PEM file, relative to the workspace root, with the CA that
issued the server's certificate. Clients trust it in addition to the OS's
root certificates; it isn't needed if the certificate comes from a public
CA. A certificate that doesn't verify is never sent a token.

To use another shared cache, such as a test server, in every checkout
without editing `jolt.workspace`, set `cache` and `ca` in your own
[`client.conf`](reference/workspace.md#clientconf-your-own-cluster),
`~/.config/jolt/client.conf`; they replace the workspace's.
`jolt build -v` names the file each one came from.

## Giving the client its token

A developer stores their token once:

```sh
jolt login        # paste the token; it isn't echoed
```

It goes to `~/.config/jolt/token` (or `$XDG_CONFIG_HOME/jolt/token`), with
mode 0600. A token file that others can read is refused, with a message
saying to run `chmod 600` on it.

CI sets the environment variable `JOLT_TOKEN` instead, from its secret
store. `JOLT_TOKEN` wins over the token file. A token never appears in
Jolt's output, logs, fingerprints or artifacts.

## What a build does with it

- A lookup checks the local cache first, then the shared cache. A hit there
  is downloaded into the local cache, every file checked against its
  BLAKE3 hash, and used from there.
- While the build counts on a hit, it holds it in the shared cache, so that
  it isn't evicted, and renews the hold every 30 s. Holds are released once
  the artifact is downloaded, and all of them when the build ends.
- With a `ci` or `worker` token, the artifact of every job the build ran is
  uploaded as soon as the job succeeds, in the background, without slowing
  the jobs that depend on it. Before it exits, the build waits for its
  uploads. A failed upload, such as the server being out of space, prints
  a warning naming the job and the reason, and changes neither the build's
  result nor its exit code. Artifacts of `jolt build --force` are never
  uploaded.
- With a `developer` token, nothing is uploaded: artifacts stay in the
  local cache.
- With `--remote` in a workspace that names a Nix shell, a `ci` or `worker`
  token also uploads the shell's *local* store paths, those no Nix binary
  cache has, before the build is submitted, for workers to import (see
  [Building in a Nix shell](remote-builds.md#building-in-a-nix-shell)):
  each one's NAR as an object, and a record of its name, NAR hash, size and
  references. The server checks every NAR against its record's NAR hash
  (`sha256:` in Nix's base-32), size and digest, and refuses the whole
  upload if one differs. A `developer` token can read the records but not
  add them. Store paths count toward the size limit and are evicted least
  recently used, like artifacts; one is used when a client uploads or
  finds it, or a worker imports it.

An upload lists each symbolic link of the artifact with its path and
target, beside its files; the server checks the links as it checks files
and refuses the whole upload if one has an absolute target, leads outside
the artifact or names nothing in it. A download recreates them as links.
Each empty directory of the artifact is listed by its path alone; the
server refuses the whole upload if one has a size, hash, executable flag
or link target, shares its path with another entry, or has another entry
of the upload below it. A download creates them, empty.

## When the shared cache can't be reached

A shared cache only ever costs speed, never a build. It counts as
unreachable when a connection or TLS handshake fails, a request gets no
answer within 10 s (for a download or upload, no data for 10 s), the server
answers with a server error, or it refuses the token. Then:

- lookups count as misses, so the jobs run locally;
- nothing is uploaded or held;
- the build prints one warning naming the cache's url, for example
  `warning: the shared cache https://cache.example:9090 is unreachable (...)`,
  or `... refused the token (...)`;
- after 30 s it tries again, and prints
  `the shared cache https://cache.example:9090 is reachable again` if it is.

Without any token (no `JOLT_TOKEN` and no token file), the build prints a
warning that no token is configured and runs without the shared cache.

## Trying it with two workspaces

On one machine, with a test CA, a server and two checkouts of the same
workspace that share the server but each have their own local cache:

```sh
# The server, with its certificate issued by ca.pem for localhost.
jolt cache serve --config cache.conf &

# Tokens.
CI_TOKEN=$(jolt token create --role ci --config cache.conf)
DEV_TOKEN=$(jolt token create --role developer --config cache.conf)

# CI builds and uploads (its own local cache).
cd ws-ci && JOLT_TOKEN=$CI_TOKEN XDG_CACHE_HOME=/tmp/ci-cache jolt build app

# A developer's build of the same sources downloads everything.
cd ../ws-dev && JOLT_TOKEN=$DEV_TOKEN XDG_CACHE_HOME=/tmp/dev-cache jolt build -v app
```

The second build runs no command: every lookup ends in `: hit`.
