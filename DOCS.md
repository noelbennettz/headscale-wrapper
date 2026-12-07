# hs documentation

> This tree documents `main`. The headscale release it is verified against is
> the one pinned in `.github/workflows/test.yml`; a release keeps the `README.md`
> and `DOCS.md` it shipped with at its own tag.

`hs` has one job: put a name where headscale wants an ID. This document covers
the rest of the surface — every command and flag, the exact output, exit codes,
environment variables, the tag and timestamp rules, the tests, the mapping to
the native CLI, and the parsing assumptions a maintainer needs.

## Contents

- [What it does](#what-it-does)
- [Install and update](#install-and-update)
- [Removing it](#removing-it)
- [Command reference](#command-reference)
- [Naming nodes](#naming-nodes)
- [Errors and exit codes](#errors-and-exit-codes)
- [Dates, durations and numbers](#dates-durations-and-numbers)
- [Tags](#tags)
- [Sample output](#sample-output)
- [JSON output](#json-output)
- [Dry runs](#dry-runs)
- [Environment variables](#environment-variables)
- [FAQ](#faq)
- [Tests](#tests)
- [Releases and how to verify them](#releases-and-how-to-verify-them)
- [Mapping to the native CLI](#mapping-to-the-native-cli)
- [Implementation notes](#implementation-notes)

## What it does

- **Names instead of IDs.** A node is matched on an exact `given_name`, then an
  exact `hostname`, then a unique prefix. Several matches are an error that
  lists the candidates; `hs` never picks one for you.
- **One table per question.** `hs ls` lists nodes, `hs show` prints one node
  field by field, `hs route` lists the nodes that carry routes, and `hs key ls`
  and `hs user ls` cover keys and users.
- **The native spelling works too.** `hs node rm gw-fmt-1` is `hs rm gw-fmt-1`,
  so muscle memory from `headscale nodes …` still lands.
- **Prompts before deleting.** `hs rm` and `hs user rm` ask first and refuse to
  run in a non-interactive shell without `--force`. `hs key rm` and
  `hs key expire` are the exception — they never prompt, and the
  [FAQ](#can-i-use-it-from-a-script-or-cron) says why that matters.
- **`--json` for reads, `--dry-run` for writes.** A read command can print
  headscale's own JSON; a write command can print the `headscale` call it would
  make and stop there.
- **Output that survives a pipe.** Columns are aligned by `column` when it is
  installed and by `awk` when it is not, timestamps are UTC, empty values are
  `-`, and no line carries trailing whitespace.

Everything below is the detail behind those six lines.

## Install and update

Two things are required at runtime and checked before anything else runs: `jq`
and the `headscale` binary (`HS_HEADSCALE_BIN`, default `headscale` from
`PATH`). A missing one is a single line on stderr and exit 1, not a
half-finished command:

```
hs: jq not found. Install it first (Debian/Ubuntu: apt-get install -y jq, RHEL family: dnf install -y jq)
```

`column` from util-linux is optional.

Install as root for the default path, or name the path you want:

```sh
./install.sh                    # /usr/local/bin/hs
./install.sh /usr/bin/hs        # exactly there
./install.sh --prefix /opt/hs   # /opt/hs/bin/hs
```

You can also run it straight from the checkout, without installing anything:

```sh
HS_HEADSCALE_BIN=/usr/local/bin/headscale ./hs ls
```

Without root, install under a directory you own. `--prefix` is the same knob for
`install.sh` and `uninstall.sh`, and it is the only form that creates a
directory (`PREFIX/bin`):

```sh
./install.sh --prefix "$HOME/.local"   # ~/.local/bin/hs
./uninstall.sh --prefix "$HOME/.local"
export PATH="$HOME/.local/bin:$PATH"   # if that directory is not searched yet
```

The installer checks that the destination directory exists and is writable
before it touches anything, and each failure message names the way out: run it
with `sudo`, create the missing directory, or use `--prefix`. It warns, without
failing, when `jq` or `headscale` is missing. Apart from `PREFIX/bin` it creates
no directories, does not look at what is already at the destination, and
replaces that one file.

Then confirm it:

```console
$ command -v hs
/usr/local/bin/hs
$ hs help          # the command list; exits 0 and never calls headscale
$ hs ls            # the node table; only the header on a server with no nodes
```

A `command not found` after installing to a custom path means that directory is
not in `PATH`: the installer printed `note: <dir> is not in PATH`, and warned
when another `hs` would be found first.

To update, pull and run the installer again with the same argument. It replaces
the script in place, so there is no state to migrate and nothing else on the
machine changes:

```sh
git pull
./install.sh
```

`hs version` prints the version of the headscale binary it talks to. That is the
number that matters for JSON parsing, not `hs`'s own release.

## Removing it

`uninstall.sh` removes one file:

```sh
./uninstall.sh                        # /usr/local/bin/hs
./uninstall.sh /usr/bin/hs            # if you installed it somewhere else
./uninstall.sh --prefix "$HOME/.local"
```

It refuses to delete a file that does not carry the `hs` header line (the
`name-based wrapper around the headscale` comment near the top); `--force` or
`-f` deletes such a file anyway, with a warning on stderr. A second run prints
`not installed (nothing to do)` and exits 0, and after a removal it says so when
another `hs` is still on `PATH`.

What is left afterwards:

- `headscale`, `jq` and anything else you installed: untouched.
- `HS_HEADSCALE_BIN`, `HS_DEFAULT_USER` and `HS_SKIP_ROOT_CHECK` were variables
  you exported. This project writes no configuration file, so nothing is left
  behind except the shell that set them.
- Preauthkeys created with `hs key new` live in headscale, not in `hs`; removing
  `hs` revokes nothing. Expire or delete them by ID (`hs key expire <id>`,
  `hs key rm <id>`).
- There is no daemon, service unit, timer, socket, state file or firewall rule to
  stop or clean up: every command reads headscale and exits.

## Command reference

| Command | Does |
| --- | --- |
| `hs` / `hs ls [user]` | List nodes: ID, name, user, addresses, online, last seen, expiry, tags |
| `hs node <verb> …` | The same commands in headscale spelling: `hs node rm gw` = `hs rm gw` |
| `hs show <node>` | One node, field by field, with its approved, available and served routes |
| `hs rm <node…> [--force]` | Delete nodes; one confirmation per node |
| `hs rename <node> <new-name>` | Rename a node |
| `hs tag <node> <tag…>` | Replace the node's tags ([Tags](#tags)) |
| `hs expire <node>` | Log out: the record stays, the node must re-authenticate |
| `hs expire <node> --at <time>` | Set an expiry ([Dates, durations and numbers](#dates-durations-and-numbers)) |
| `hs expire <node> --disable` | Remove the expiry entirely |
| `hs route [node]` | List the nodes that carry routes |
| `hs route add <node> <cidr…>` | Approve routes, merged with the ones already approved |
| `hs route rm <node> [cidr…]` | Withdraw routes; without a CIDR, withdraw all |
| `hs key new [-u user] [-e 24h] [-r] [-E] [-t tag]` | Create a preauthkey; stdout is the key alone (`-e` defaults to `1h`) |
| `hs key ls` / `hs key rm <id…>` / `hs key expire <id…>` | List, delete, expire keys — no prompt |
| `hs user ls` / `hs user new <name>` / `hs user rm <name\|id> [--force]` | Users |
| `hs version` / `hs help` | headscale's version / this list |

`hs expire` also takes `-d` for `--disable` and `-e` as an older spelling of
`--at`. `hs key new` takes `--user`, `--expiration`, `--reusable`, `--ephemeral`
and `--tag`, and sends one `--tags` flag per `-t`. `-f` is `--force`. The node,
key, route and user groups accept the usual verb aliases (`rm`/`del`/`delete`,
`ls`/`list`, `expire`/`revoke`, …), as do the top-level names (`nodes`, `info`,
`mv`, `tags`, `logout`, `routes`, `keys`/`preauthkey`/`authkey`, `users`).
`--json` and `--dry-run` may appear before or after the command
(`hs --json ls` = `hs ls --json`). `hs help`, `hs -h` and `hs --help` run before
the dependency check, so they work without `jq` or `headscale`.

Every write command prints one line when it has finished, which is what a script
reads: `deleted phone (ID 2)`, `renamed to phone2`, `tags set to: tag:mobile`,
`expiry set to 2026-02-01T00:00:00Z (phone)`, `approved routes: 192.168.1.0/24`,
`key 3: expired`, `created user carol`. A declined prompt prints `hs: cancelled`
and exits 0.

### `hs node <verb>` — the headscale spelling

`hs node ls`, `show`, `rm`, `rename`, `tag`, `expire` and `route` run the
matching `hs` command; bare `hs node` lists nodes. An unknown verb is an error
instead of being read as a user filter, so `hs node rm gw` cannot silently
become `hs ls rm`:

```console
$ hs node frobnicate gw
hs: unknown node subcommand: frobnicate (available: ls, show, rm, rename, tag, expire, route; to filter by user use: hs ls <user>)
```

## Naming nodes

`<node>` is an ID or a name. Names are tried in one order — exact `given_name`,
exact `hostname`, then a unique prefix — so `hs show top` does not land on
`laptop`. Several matches list their IDs and stop:

```console
$ hs show lap
hs: ambiguous node name: lap matches several (1:laptop, 3:laptop2), use the ID instead
```

IDs are unsigned integers from 1 and `0` is never valid. `hs key rm` and
`hs key expire` take digits only (`key ID must be numeric: pk-…`,
`key ID must be 1 or greater: 0`). `hs rm`, `show`, `rename`, `tag`, `expire`
and the three `hs route` forms take an ID or a name. `hs user rm` treats an
all-digit argument as an ID, always: a user whose name is a number can only be
removed by its real ID. Node queries are looser — an all-digit query that
matches no ID falls through to the name match, so a node named `7` is shadowed
only by the node whose ID is 7.

## Errors and exit codes

`hs` keeps headscale's own explanation and drops the gRPC noise around it, so a
wrong user or a stopped server says what went wrong:

```console
$ hs ls rm
hs: failed to list nodes (user: rm): user not found (hs user ls lists the users)
```

| Exit code | Meaning |
| --- | --- |
| 0 | Success, or a confirmation prompt that was declined |
| 1 | Anything `hs` detects itself: missing `jq` or `headscale`, an unknown command, node or user, an ambiguous name, a failed `nodes`/`users`/`preauthkeys` list, a bad flag, a rejected ID, or the refusal to prompt in a non-interactive shell |
| *n* | Whatever `headscale` or `jq` returned, when the failing command's status is passed straight through: `hs version`, `hs rm --force`, `hs key rm`, `hs rename` and the other one-shot writes |

## Dates, durations and numbers

`hs` passes dates, durations and IDs to headscale instead of re-implementing the
calendar or the arithmetic; the rules below are headscale's. The one value
`hs` inspects itself is `--at`, and only for shape, before anything is spawned.
A value headscale rejects comes back as `parsing expiry time: …` or
`parsing duration: …` on stderr, with headscale's exit status.

### `hs expire --at` takes a point in time

`--at` is RFC3339: full date, time and a timezone (`Z` or `±hh:mm`). It is not a
duration and not a Unix timestamp. A value that does not have that shape is
refused locally:

| Input | Accepted | Why |
| --- | --- | --- |
| `2026-02-01T00:00:00Z` | yes | UTC |
| `2026-02-01T08:00:00+08:00` | yes | explicit offset |
| `2026-02-01T00:00:00.500Z` | yes | fractional seconds are allowed |
| `2026-02-01` | no | date only |
| `2026-02-01T00:00:00` | no | missing timezone |
| `2026-02-01 00:00:00Z` | no | space instead of `T` |
| `1767225600` | no | epoch seconds |
| `24h`, `7d` | no | a timestamp, not a duration |

A rejected value prints `hs: --at takes an RFC3339 timestamp with a timezone,
e.g. 2026-02-01T00:00:00Z or 2026-02-01T08:00:00+08:00 (got: <value>)`; an empty
one prints `hs: --at needs a timestamp, …`. Neither reaches headscale.

What the timestamp means:

- no `--at` → the node expires **now**: it is logged out and has to
  re-authenticate;
- `--at` in the past → the same as expiring now;
- `--at` in the future → the node keeps working until that moment, then has to
  re-authenticate;
- `--disable` → the expiry is removed and the `EXPIRY` column shows `-`;
- `--disable` together with `--at` → `--disable` wins and `--at` is not sent, but
  its shape is still checked so a typo does not slip through.

`hs` prints timestamps in UTC, in `ls`, `show`, `key ls` and `user ls`, so a
`+08:00` expiry comes back as the same instant in UTC. `hs expire` echoes the
`--at` value it was given, unchanged, in its confirmation line.

The letter clashes with `hs key new`, where `-e` is a duration:

```sh
hs expire phone --at 2026-02-01T00:00:00Z   # a point in time
hs key new -u alice -e 24h                 # 24 hours from now
```

### `hs key new -e` takes a duration

`-e` is a duration counted from now, parsed by headscale:

- units: `y` (365 d), `w` (7 d), `d` (24 h), `h`, `m`, `s`, `ms` — nothing else
  (`us`, `ns` and `M` for month are rejected);
- whole numbers only: `1.5h` is invalid, write `90m`;
- units run from largest to smallest: `1d12h30m` is fine, `30m1d` is not;
- no negatives and no spaces;
- `0` is accepted and means "expires immediately", **not** "never expires";
- omitted, it is `1h`, which is headscale's own default;
- the upper bound is a Go duration, about 292 years; larger values fail with
  `duration out of range`.

```sh
hs key new -u alice            # expires in an hour
hs key new -u alice -e 30m     # half an hour to enrol the node
hs key new -u alice -e 7d -r   # one week, reusable
```

There is no "forever" preauthkey: a duration is the only way to get a long-lived
one, and `-e 0` hands you a key that is already expired.

## Tags

Tags are checked by headscale, not by `hs`: each has to start with `tag:` (so
`tag:mobile`, not `mobile`), be lowercase, and contain no spaces. `hs tag <node>
<tag…>` sends the whole list in one call, and that call replaces the node's
tags, so the node ends up with exactly the tags you name.

`hs tag <node>` without a tag fails before it sends anything, because headscale
has no way to clear a node's tags:

```console
$ hs tag phone
hs: headscale cannot remove all tags from a node; pass at least one tag (e.g. tag:mobile)
```

## Sample output

```console
$ hs ls
ID  NAME     USER   ADDRESS                       ONLINE   LAST SEEN             EXPIRY                TAGS
1   laptop   alice  100.64.0.1,fd7a:115c:a1e0::1  online   2026-01-01T00:00:00Z  2027-01-15T08:00:00Z  -
2   phone    alice  100.64.0.2                    offline  2025-12-31T16:53:20Z  -                     tag:mobile
3   laptop2  bob    100.64.0.3                    online   2026-01-01T20:40:00Z  2023-11-14T22:13:20Z  -

$ hs show laptop
ID          1
name        laptop
hostname    laptop-hp
user        alice
address     100.64.0.1, fd7a:115c:a1e0::1
online      yes
last seen   2026-01-01T00:00:00Z
expiry      2027-01-15T08:00:00Z
tags        -
approved    192.168.1.0/24
available   192.168.1.0/24, 10.10.0.0/16
serving     192.168.1.0/24

$ hs route
ID  NAME    APPROVED        AVAILABLE                    SERVING
1   laptop  192.168.1.0/24  192.168.1.0/24,10.10.0.0/16  192.168.1.0/24

$ hs key ls
ID  KEY              REUSABLE  EPHEMERAL  USED  EXPIRY                OWNER
1   pk-aaaaaaaaaaaa  yes       no         no    2026-01-02T00:00:00Z  tag:mobile
2   pk-bbbbbbbbbbbb  no        yes        yes   2026-01-01T20:40:00Z  bob

$ hs user ls
ID  NAME   DISPLAY  EMAIL              CREATED
1   alice  Alice    alice@example.com  2025-12-29T09:20:00Z
2   bob    -        -                  2025-12-30T13:06:40Z
```

The rows come from `test/fixtures`, so they are synthetic — including the third
node, which is online with an expiry in the past.

Column conventions: `NAME` is `given_name`, falling back to the hostname (in
`hs show`, `name` is that same value and `hostname` is headscale's `name`);
`ADDRESS`, `TAGS` and the three route columns join multiple values with a comma
and show `-` when the list is empty; `EXPIRY` is `-` when the node has none;
`OWNER` in `hs key ls` is the key's ACL tags when it has any and the user name
otherwise; `DISPLAY`, `EMAIL` and `CREATED` fall back to `-`.

## JSON output

`--json` turns a read command into a JSON printer. It applies to `hs ls`,
`hs show`, `hs route`, `hs key ls`, `hs user ls` and `hs version`, and may come
before or after the command:

```console
$ hs ls --json
[
  {
    "id": 1,
    "machine_key": "mkey:abc123",
    ...
    "given_name": "laptop",
    "approved_routes": ["192.168.1.0/24"],
    "ip_addresses": ["100.64.0.1", "fd7a:115c:a1e0::1"]
  }
]

$ hs show laptop --json | jq -r .user.name
alice
```

| Command | Prints |
| --- | --- |
| `hs ls [user] --json` | `nodes list -o json`, byte for byte |
| `hs show <node> --json` | The one node object, resolved by name, ID or prefix like the table |
| `hs route [node] --json` | An array of the nodes the table would show — always an array, even for one node or none |
| `hs key ls --json` | `preauthkeys list -o json`, byte for byte |
| `hs user ls --json` | `users list -o json`, byte for byte |
| `hs version --json` | `{"version": "vX.Y.Z", "raw": "<headscale version output>"}` |

headscale encodes an empty list as `null`, not `[]`, because the repeated field
is a nil slice in the response struct. `hs` normalises that to `[]` after every
`-o json` read, so a fresh server answers `hs ls --json` with an empty array and
not with `null`. Everything else is passed through unchanged: field names,
ordering and key masking are headscale's.

`hs ls` and `hs route` are the only two that filter, and they filter the same
way with and without `--json`. `hs show --json` re-serialises the single object,
which is the one place the layout comes from `jq`.

`hs version --json` is the other exception: headscale prints its version as text
(`headscale version …`, plus commit and build time), so `hs` takes the version
out of the first line, keeps the original text in `raw`, and promises no schema
for fields headscale may rename.

Write commands ignore `--json`: `hs key new` already prints only the key, and the
other writes print one line each. `--json` never turns an error into an empty
document — a failing read fails the same way the table would.

## Dry runs

`--dry-run` on a write command resolves names exactly as the real run would,
prints the `headscale` command it would execute prefixed with `dry-run: `, and
stops there. Nothing changes and no prompt appears, so a destructive command can
be inspected from a pipe, a cron job or a review script without `--force`:

```console
$ hs rm phone --dry-run
dry-run: headscale nodes delete -i 2

$ hs route add laptop 10.0.0.0/8 --dry-run
dry-run: headscale nodes approve-routes -i 1 -r 10.0.0.0/8,192.168.1.0/24

$ hs key new -u alice -e 24h -r --dry-run
dry-run: headscale preauthkeys create -u 1 -e 24h --reusable
```

It covers `hs rm`, `hs rename`, `hs tag`, both forms of `hs expire`,
`hs route add`, `hs route rm`, `hs key new`, `hs key rm`, `hs key expire`,
`hs user new` and `hs user rm`, including the two-word `hs node <verb>`
spelling. Commands that compute more than they are given print the computed
value — the merged route list for `hs route add`, the remaining one for
`hs route rm` — so the line shows what would be sent rather than what you typed.
The one thing it cannot show is the `--force` that `hs rm` and `hs user rm` add
to headscale *after* their own prompt.

Name resolution still reads: the ID in the printed line comes from a real
`nodes list` or `users list` call, and a name that does not resolve, or resolves
ambiguously, fails with the same message and status as the real run. A dry run
never prints a command for a node it could not identify. Read commands ignore
`--dry-run`, and asking for both is pointless: `--json` applies to reads,
`--dry-run` to writes.

Arguments are quoted only where they have to be (`-r ''` for an empty route
list, `tag:with\ space` for a tag containing a space), so the line can be copied
into a shell as it stands.

## Environment variables

`hs` reads the first two; the third only affects the installer and uninstaller.

| Variable | Default | Effect |
| --- | --- | --- |
| `HS_HEADSCALE_BIN` | `headscale` | The headscale binary `hs` executes. A bare name is looked up in `PATH`, a path is used as given; the same value is used for the up-front existence check. Set it to talk to a non-default install: `HS_HEADSCALE_BIN=/usr/local/bin/headscale ./hs ls` |
| `HS_DEFAULT_USER` | *unset* | Fallback for `hs key new` when `-u` is omitted. With neither set, `hs` uses the only user when headscale has exactly one, and otherwise fails with `a user is required: hs key new -u <name> (N users exist)` |
| `HS_SKIP_ROOT_CHECK` | `0` | Set to `1` to let `install.sh` and `uninstall.sh` skip the write-access check, e.g. when installing into a directory a container wrote. Any other value leaves the check in place. `test/smoke.sh` sets it for itself; normal use never needs it |

## FAQ

### How is this different from a headscale web UI?

`headscale-ui` and `headplane` are web front ends: TLS, an authentication layer,
a session, and a UI that has to track headscale's API. `hs` is the opposite
shape — one script on the server, usually run as root over SSH, with no
credentials of its own. A web UI serves several operators; `hs` is for the single
operator in a terminal.

### Why not use the headscale CLI directly?

Every node command in the native CLI takes `--identifier <id>`, so the ID has to
be carried from one command to the next, and one wrong ID acts on the wrong node.
`hs` resolves the name for you (`hs expire phone` is the whole command) and
prints a table instead of a JSON dump.

### What happens if a name matches more than one node?

Nothing is changed: the candidates are listed with their IDs and the command
stops. [Naming nodes](#naming-nodes) has the matching order.

### Can I use it from a script or cron?

Yes, with one caveat. Reads are safe to pipe. For writes, `hs rm` and
`hs user rm` refuse to run when stdin is not a terminal, so pass `--force` when
you mean it. `hs key rm` and `hs key expire` are the dangerous ones in a cron
job — they never prompt, so a scheduled `hs key rm 3` revokes that key and exits
0. `--force` is also forwarded to headscale, where it skips the CLI's own
confirmation; without it the two prompts would both appear. A `no` at a prompt
cancels the remaining targets as well: `hs rm a b` asks about each node in turn,
stops at the first refusal, prints `cancelled` and exits 0.

### Does it work on IPv4-only or IPv6-only hosts?

Yes, because `hs` is a local wrapper: it executes the `headscale` binary on the
same machine and never opens a socket, listens on a port or resolves a hostname
itself. The test suite checks that when the tools are available — one `hs ls`
runs under `strace` and fails if an `AF_INET` socket appears, another runs inside
`bwrap --unshare-net`. Address families in the data are equally irrelevant: a
node with only an IPv4 address, only an IPv6 address, or both is listed with
exactly what headscale assigned, and route CIDRs like `fd00::/64` are treated
like `10.0.0.0/8`. The requirement stays the same: the local `headscale` CLI has
to work on that host.

### Does it work with other headscale versions?

Only the headscale release that CI pins is tested. The script parses
`--output json` by field name, so a release that renames or reshapes those fields
breaks it quietly — check the JSON before you move the pin. CI runs the
integration test against two patch releases of that one minor and gains a row
when the next one ships; until then, treat any other version as unverified.
[SECURITY.md](SECURITY.md) explains why a renamed field fails silently and what
else follows from running as root.

## Tests

[`test/smoke.sh`](test/smoke.sh) runs `hs` against a fake `headscale`
([`test/fakebin/`](test/fakebin/)) and fixed JSON fixtures
([`test/fixtures/`](test/fixtures/)). Nothing real is touched, so it is the
command to run after any change to `hs`:

```sh
./test/smoke.sh     # "N passed, 0 failed", non-zero exit on a failure
```

It asserts the exact `argv` `hs` hands to headscale — the fake appends every
invocation to `$HS_LOG` — and how `hs` renders a given response, because the fake
reads its JSON from `$FIXTURES`. Both variables are internal to the suite and
point at its own temporary directory. The install and uninstall cases write into
a temporary directory and set `HS_SKIP_ROOT_CHECK=1` for themselves.

[`test/docs-paths.sh`](test/docs-paths.sh) checks the Markdown links and the
backticked `test/`, `docs/` and `.github/` paths in `README.md`, `DOCS.md` and
`SECURITY.md`: a path that is promised but missing fails the test instead of
waiting for a reader to notice.

[`test/integration.sh`](test/integration.sh) is the other half: it starts a real
headscale in Docker, registers a real node with a Tailscale client in userspace
mode, and runs the read commands and the `--json`/`--dry-run` forms against it.
Nothing is installed on the host and no host port is used — `hs` reaches the
server through a `docker exec` wrapper, and the client joins the same Docker
network. Apart from the writes the client needs to register, the test only reads.

```sh
./test/integration.sh     # needs docker and jq
```

Its variables are documented at the top of the file: `HS_IT_IMAGE` overrides the
headscale image, `HS_IT_TS_IMAGE` the client image, and `HS_IT_KEEP=1` leaves the
containers and the working directory behind for debugging.

CI runs all of this on every pull request, every push to `main` and once a week:
`bash -n`, ShellCheck, `shfmt -d`, actionlint, the smoke suite, the documentation
path check and the Docker integration test. The linters are downloaded from
pinned releases and verified against a published SHA-256, so a swapped download
fails the job instead of running; the versions live in
[`.github/workflows/test.yml`](.github/workflows/test.yml). Both workflows also
keep their own history to the three newest runs
([`.github/actions/prune-runs`](.github/actions/prune-runs/action.yml)), which
needs the workflow token and nothing else.

## Releases and how to verify them

Pushing an annotated `vMAJOR.MINOR.PATCH` tag is the release, and it is manual:
the workflow runs on the tag and never creates one.

`.github/workflows/release.yml` re-runs `bash -n`, ShellCheck, actionlint and the
smoke and documentation tests on the tagged tree, rejects a tag that is not
`vMAJOR.MINOR.PATCH`, writes `SHA256SUMS` for `hs`, `install.sh` and
`uninstall.sh`, attests those three files plus the checksum file with GitHub
build provenance, and attaches all four to the GitHub release for that tag
(`gh release create --verify-tag`; re-running the workflow for the same tag
replaces the assets instead of failing). Nothing is signed with a PGP or cosign
key: the attestation is the signature, issued by GitHub for this repository, this
workflow and this tag.

Verify a download:

```sh
sha256sum -c SHA256SUMS --ignore-missing
gh attestation verify hs --repo noelbennettz/headscale-wrapper
```

The checksums catch a truncated or re-uploaded file; the attestation proves the
file came out of this repository's release workflow for that tag. Both are
optional — `hs` is a single bash script you can read before running.

## Mapping to the native CLI

| hs | headscale |
| --- | --- |
| `hs ls` | `headscale nodes list -o json`, then `jq` |
| `hs rm laptop --force` | `headscale nodes delete -i <id> --force` |
| `hs rename phone pixel` | `headscale nodes rename -i <id> pixel` |
| `hs tag phone tag:x` | `headscale nodes tag -i <id> -t tag:x` |
| `hs expire phone` | `headscale nodes expire -i <id>` |
| `hs expire phone --at T` | `headscale nodes expire -i <id> -e T` |
| `hs expire phone --disable` | `headscale nodes expire -i <id> --disable` |
| `hs route add gw 10.0.0.0/8` | read `approved_routes`, then `nodes approve-routes -i <id> -r <merged>` |
| `hs route rm gw` | `nodes approve-routes -i <id> -r ""` |
| `hs key new -u alice -e 24h -r` | `preauthkeys create -u <user id> -e 24h --reusable` |
| `hs key new -u alice -t tag:vpn` | `preauthkeys create -u <user id> -e 1h --tags tag:vpn` |
| `hs key rm 3` | `preauthkeys delete -i 3` |
| `hs key expire 3` | `preauthkeys expire -i 3` |
| `hs user new carol` | `users create carol` |
| `hs user rm bob --force` | `users destroy --name bob --force` |
| `hs user rm 2 --force` | `users destroy --identifier 2 --force` |

## Implementation notes

One invocation, in order:

1. `--json` and `--dry-run` are stripped from anywhere in the argument list, so a
   subcommand parser never sees them.
2. `help`, `-h` and `--help` are answered and the script exits without touching
   anything else.
3. `jq`, then the headscale binary, are checked; a missing one is a single line
   on stderr and exit 1.
4. The command parses its own flags. A name becomes an ID through one
   `nodes list -o json`, kept in a shell variable for the rest of the run;
   a name that does not resolve, or resolves ambiguously, stops the command.
5. For a write: `--dry-run` prints the `headscale` call and returns; otherwise
   `hs` asks — for the two commands that ask — and then adds `--force`, so
   headscale's own confirmation cannot become a second prompt.
6. `headscale` runs, its output either shown or parsed.
7. The result is printed: headscale's JSON passed through, or TSV rendered
   through `column`, with `awk` as the fallback.

Details that matter when you change something:

- **Parsing assumptions.** The pinned release serialises its response structs
  with `encoding/json` and without renaming, so keys are snake_case
  (`given_name`, `approved_routes`, `ip_addresses`, …), `id` is a number, and
  timestamps are `{"seconds":…,"nanos":…}`, which `hs` converts with `jq`'s
  `todate`. Errors arrive as a one-line `{"error": …}` object on stderr; `hs`
  keeps the text after `desc = ` and cuts it at 200 characters.
- **Replace, not append.** `nodes approve-routes` and `nodes tag` set the whole
  list, so `hs route add` sends the merge and `hs tag` sends every tag. The
  merged route list is sorted and deduplicated.
- **`null` is an empty list.** A repeated field is a nil slice server-side, so
  `hs` normalises `null` to `[]` once per read, before any filter runs.
- **No sockets, no name resolution.** `hs` executes `$HS_HEADSCALE_BIN` and
  nothing else; IP addresses and CIDRs are opaque strings that are never parsed
  or family-checked locally.
- **One temporary file.** `mktemp` under `TMPDIR` holds a `nodes list` call's
  stderr so a failure can be reported without the gRPC noise; it is deleted
  immediately.
- **One file on purpose.** `install.sh`, the release checksums, the attestation
  and `uninstall.sh` all treat `hs` as a single file, and the script has to run
  from a checkout, from `/usr/local/bin` and from a symlink without a "where are
  my helpers" problem. The sections are separated by banner comments and every
  command is exercised by [`test/smoke.sh`](test/smoke.sh) and
  [`test/integration.sh`](test/integration.sh). Splitting it would add a
  directory to the install and release path for no behaviour change; revisit
  only if a second entry point appears.
- **Security.** Root, the absence of privilege separation and the coupling to
  headscale's JSON are security-relevant; [SECURITY.md](SECURITY.md) says what
  that means in practice and where to report a problem.







