# SigmaOS-repo-delta

Generate binary delta packages between repository package versions.
Inspired by Arch Linux `repo-delta` from `pacman-contrib`.

## Overview

`sigmaos-repo-delta` scans a package repository directory for
`*.pkg.tar.*` archives, groups them by package name and architecture,
and emits a zstd binary delta for each consecutive version pair —
`<name>-<oldver>-<newver>-<arch>.delta.zst` — plus a `deltas` index
file (TSV: name, from-version, to-version, delta file).

Deltas use `zstd --patch-from`, which encodes only byte-level
differences between the two archives. For typical package upgrades
(most files unchanged) this is dramatically smaller than shipping the
full new package.

## Features

- **Version grouping**: packages grouped by name+arch, versions sorted
  (`sort -V`)
- **Binary deltas**: `zstd --patch-from` with `--long=27` for large
  packages
- **Index file**: `deltas` TSV consumed by repo tooling
- **Roundtrip verification**: `--verify` decompresses each delta and
  `cmp`s it against the target archive
- **Keep mode**: `-k` skips already-generated deltas

## Usage

```bash
# Generate deltas for a repo
sigmaos-repo-delta /srv/repo

# Generate and verify each delta reconstructs its target
sigmaos-repo-delta --verify /srv/repo

# Skip existing deltas
sigmaos-repo-delta --keep /srv/repo
```

## What's next

- Declared next milestone: Integration with sigmaos-makepkg
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) — Universal Pacman wrapper for SigmaOS. Delegates to the system's pacman while tracking installs in the SigmaOS solver DB. Supports install, remove, and search actions. Generates /etc/pacman.d/sigmaos.conf with core/extra mirrors if needed.
- [SigmaOS-repo-add](https://github.com/AaryanSinghChauhan09/SigmaOS-repo-add) — Add packages to a local pacman repository. Build repository database and manage local packages. Inspired by Arch Linux repo-add.
- [SigmaOS-repo-remove](https://github.com/AaryanSinghChauhan09/SigmaOS-repo-remove) — Remove packages from a local pacman repository. Manage local repository database. Inspired by Arch Linux repo-remove.

## License

GPL-3.0-or-later
