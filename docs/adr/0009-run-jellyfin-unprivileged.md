# 9. Run Jellyfin, rffmpeg and discovery as an unprivileged user

Status: Accepted
Date: 2026-12-08

## Context
The server container is privileged because the embedded NFS server
([ADR-0002](0002-embedded-nfs-server.md)) needs `CAP_SYS_ADMIN` to mount `nfsd` and load
its kernel modules. Everything the entrypoint started inherited that: Jellyfin, which is
often reachable from the internet and parses untrusted media and metadata, ran as root
with `CAP_SYS_ADMIN`, so a code-execution bug in it was a root shell on a privileged
container. The worker's `sshd` was also willing to accept any login method the base
configuration allowed, and the server's public key was installed without restrictions.

## Decision
The server's entrypoint stays root, only to start the NFS server. It then starts Jellyfin,
the worker discovery daemon and `rffmpeg` as `transcodessh` (uid 7001, group `users`,
gid 100) through `setpriv`, with `--no-new-privs` and both the inheritable and bounding
capability sets cleared. The nightly `rffmpeg clear` cron job drops privileges the same
way. The worker's `sshd` accepts public keys only, for `transcodessh` only, with every
form of forwarding off, and each installed key carries `restrict,pty` (`pty` because
rffmpeg always asks for a terminal). The image no longer adds `transcodessh` to the
`root` group.

## Alternatives rejected
- **Run the whole container as a non-root user.** The kernel NFS server needs root and
  `CAP_SYS_ADMIN`, so the container cannot be non-root while it embeds one.
- **`gosu` or `su-exec`.** An extra package to install and track, when `setpriv` is already
  in the base image and, unlike them, can also clear the capability bounding set and set
  `no_new_privs`.
- **Leave it as it was.** Cheapest, but it keeps the exposed service at the highest
  privilege the container has.

## Consequences
Anything Jellyfin or rffmpeg writes must be writable by uid 7001 or gid 100: `/config`,
`/cache`, `/transcodes` and the recordings folder. Volumes that an earlier release wrote
as root need a one-time `chown` or `chgrp`, which the README documents, so this is a
breaking change for them. The entrypoint stays root only for container-local paths
whose parents root owns (`/run/rffmpeg`, the SSH key copies, the `/rffmpeg` directory
itself), and only before anything unprivileged runs. Everything under `/config`, `/cache`,
`/transcodes`, `/livetv` and `/rffmpeg` is created and written through `setpriv`, so root
never follows a path that uid 7001 or a worker can rewrite. `rffmpeg init` runs
unprivileged with `--no-root`, which skips its root check and its chown of the state
directory; the entrypoint has already handed that directory to `transcodessh:users`.
The entrypoint warns, without stopping, when one of the volumes is not writable by that
user.

The drop removes `CAP_SYS_ADMIN` and the kernel interfaces from a compromised Jellyfin.
It does not by itself stop that process acting as root on the exported data: while exports
use `no_root_squash`, any local NFS client can, and scoping an export to the overlay subnet
does not exclude the server itself. `root_squash` (see the README) is what closes that,
and it is safe because nothing needs to write as root. Workers mount the exports with
`nosuid,nodev`.

`NFS_VERSION` accepts only `3` and `4.2`. Version 3 is offered because it keeps the
NFSv4.1+ session code out of the network's reach. Minor-version caps such as `4` or `4.1`
are not offered because `rpc.nfsd` only enables a version and never caps one, so they
would silently behave as 4.2. They are accepted with a warning and served as 4.2 so an
existing deployment does not fail to start.
