# hs — run headscale commands by node name

`hs` wraps the `headscale` command line on the headscale server. The native CLI
makes you copy a node ID into `--identifier` for every command; `hs` takes the
name you already use, prints readable tables, and asks before it deletes
anything.

```console
$ hs ls
ID  NAME     USER   ADDRESS                       ONLINE   LAST SEEN             EXPIRY                TAGS
1   laptop   alice  100.64.0.1,fd7a:115c:a1e0::1  online   2026-01-01T00:00:00Z  2027-01-15T08:00:00Z  -
2   phone    alice  100.64.0.2                    offline  2025-12-31T16:53:20Z  -                     tag:mobile

$ hs expire phone
logged out phone, it has to re-authenticate
```

`hs` is one bash script plus `jq`. It calls the `headscale` binary that is
already on the machine, keeps no state of its own, and has no daemon, config
file or web UI. Licence: MIT.

> This tree documents `main`. The headscale release it is verified against is
> the one pinned in `.github/workflows/test.yml`; each release keeps the README
> and DOCS it shipped with at its own tag (`git show <tag>:DOCS.md`).

[![Release](https://img.shields.io/github/v/release/noelbennettz/headscale-wrapper?label=release&logo=github)](https://github.com/noelbennettz/headscale-wrapper/releases)
[![Bash](https://img.shields.io/badge/bash-script-4EAA25?logo=gnubash&logoColor=white)](hs)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

## Requirements

Root, or write access to the path you install into; `jq`; and the `headscale`
binary on the same server. `column` from util-linux is optional — `hs` aligns
its tables with `awk` when `column` is missing.

## Install

```sh
./install.sh                          # /usr/local/bin/hs (run as root)
./install.sh /usr/bin/hs              # or pick the exact path
./install.sh --prefix "$HOME/.local"  # without root: ~/.local/bin/hs
./uninstall.sh                        # removes the script, nothing else
```

Check the install before you rely on it:

```console
$ command -v hs     # prints where it was installed
$ hs help           # the command list, without touching headscale
$ hs ls             # the node table; only the header on an empty server
```

A `command not found` after installing to a custom path means that directory is
not in `PATH`. The installer says so, and warns when another `hs` would be found
first.

To update, pull and run the installer again with the same argument. It replaces
one file, and there is no state to migrate.

```sh
git pull
./install.sh
```

## Documentation

| Document | Contents |
| --- | --- |
| [DOCS.md](DOCS.md) | Command reference, sample output, exit codes, environment variables, JSON and dry runs, tests, FAQ, mapping to the native CLI, implementation notes |
| [SECURITY.md](SECURITY.md) | Security policy and limits: root-only, coupling to headscale's JSON, what is not validated, how to report a problem |
| [test/smoke.sh](test/smoke.sh) | Smoke tests: a fake `headscale` and fixed fixtures, no real server needed |
| [test/integration.sh](test/integration.sh) | Integration test: a real headscale in Docker plus a real node |
| [test/docs-paths.sh](test/docs-paths.sh) | Checks that every repository path these documents mention exists |
| [.github/workflows/](.github/workflows/) | CI: syntax, linters, smoke and documentation tests, Docker integration, and the tag-driven release |

## Removing it

`./uninstall.sh` deletes the `hs` file and nothing else: headscale, `jq` and
every preauthkey created with `hs key new` stay where they are.

[DOCS.md](DOCS.md#removing-it) lists what is left afterwards;
[DOCS.md](DOCS.md#releases-and-how-to-verify-them) covers the checksums and the
build provenance attached to a release.

## Security

`hs` runs the local `headscale` CLI as root and adds no privileges of its own, so
the same binary that lists nodes also deletes them. Run it on the headscale
server, not as a shared tool for unprivileged users. `HS_HEADSCALE_BIN` decides
which binary is executed: do not inherit it from an untrusted environment when
`hs` runs as root.

[SECURITY.md](SECURITY.md) has the details and the reporting channel.

## Licence

MIT — see [LICENSE](LICENSE). Keep the copyright notice and the permission text
with your copy. The runtime dependencies are not bundled and keep their own
licences: `headscale` is BSD-3-Clause and `jq` is MIT (CC-BY-3.0 for its
manual).
