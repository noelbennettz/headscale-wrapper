# Security policy and limitations

`hs` is a small wrapper: it runs the local `headscale` CLI and formats its JSON.
It has no daemon, opens no socket, keeps no state, has no authentication of its
own and adds no privileges. Almost everything below follows from that.

## Reporting a problem

Open a **private security advisory** on this repository (Security → Advisories →
"Report a vulnerability"). Please do not open a public issue for anything that
would let someone run commands or read data they should not. There is no other
private channel and no bug bounty.

## It is a root tool, on purpose

`headscale` itself needs root, or membership of the group that owns its socket,
so `hs` is meant to run as root on the headscale server. Consequences:

- **No privilege separation.** `hs` does not drop privileges, does not re-exec
  through `sudo`, and does not restrict what the wrapped `headscale` binary may
  do. Whatever headscale can do to the network, `hs` can do: `hs rm` deletes
  nodes, `hs user rm` destroys a user and its preauthkeys, and `hs key rm`
  revokes a preauthkey.
- **The prompts are not an access-control boundary.** `hs rm` and `hs user rm`
  ask before they act and refuse to run in a non-interactive shell without
  `--force`; `hs key rm` and `hs key expire` do not ask at all and run
  anywhere. All of this protects against a slip in an interactive shell, not
  against someone who wants the capability. There is no read-only mode, no
  `sudoers` entry and no setuid wrapper, so do not hand `hs` to unprivileged
  users.
- **Environment variables are input.** `HS_HEADSCALE_BIN` decides which binary
  is executed, and `HS_DEFAULT_USER` picks the user a new preauthkey is issued
  for. If `hs` runs as root from `sudo`, a script or a CI job, do not pass
  either variable through from an untrusted source (`env_keep`, a
  user-controlled unit file, an inherited shell).
- **`--dry-run` output is text, not a command to evaluate.** It is shell-quoted
  so you can read and copy it, but feed it to a shell yourself, from arguments
  you control.
- **`hs key new` prints a credential.** The preauthkey goes to stdout alone so it
  can be captured; do not pipe it into a log, a shell history file or a bug
  report. `hs` does not mask it and has no side channel for it.

## Coupled to one headscale minor

`hs` parses headscale's `--output json` by field name (`given_name`,
`approved_routes`, `ip_addresses`, `expiration.seconds`, ...) and builds
headscale's command line. CI runs the integration test against two patch
releases of the single headscale minor pinned in
`.github/workflows/test.yml`; no other version is tested.

A headscale upgrade that renames or reshapes a field does not fail loudly: the
column it fed prints `-`, or a filter stops matching. Nothing in `hs` detects
the server version at runtime, so treat a new headscale minor as unverified
until the CI matrix gains a row and the JSON has been re-checked.

## Other limits worth knowing

- Node, user and tag arguments reach `headscale` as separate `argv` entries and
  are never evaluated by a shell inside `hs`; the one place values are
  interpolated is `jq --arg`. A name that begins with `-` is passed through
  without an inserted `--`, so headscale may read it as a flag: use the ID.
- CIDRs, tags and expiry timestamps are **not validated** except for the RFC3339
  *shape* of `hs expire --at`; headscale decides what they mean.
- `hs` writes nothing but whatever headscale writes. It does create one
  temporary file (`mktemp` under `TMPDIR`) per `nodes list` call to hold that
  command's stderr; it contains headscale's error text, no credentials, and is
  deleted immediately.
- The release workflow's build-provenance attestation covers the release assets,
  not a copy you edited yourself. `SHA256SUMS` covers the three scripts.
- The documentation describes the default single-server setup: root on the
  headscale host, the `headscale` CLI on `PATH`, `jq` installed. Pointing
  `HS_HEADSCALE_BIN` at a wrapper that reaches a remote server works in
  principle but is untested here; the CLI still has to authenticate to that
  server, which is outside what `hs` knows about.
