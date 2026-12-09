# Backrest

Web UI for [restic](https://restic.net/): scheduled backups, retention, prune/check and restores in one place. See
the [Backrest documentation](https://garethgeorge.github.io/backrest/).

## Image

The stack builds a local image (`hardened-stacks/backrest`) from the upstream image plus `rsync`, which the hooks
use to pull data from remote servers. `./stacks deploy backrest` builds it whenever the tagged image is missing,
i.e. on the first deploy and after a version bump. The version is set twice in `docker-compose.yml` (`image`
and `base_image`); the update workflow bumps both.

## First Start

1. `sudo ./stacks setup backrest`
2. `./stacks deploy backrest`, open the UI and **immediately** create the user: until then, whoever reaches the
   UI first can set the credentials.
3. Add a repository under `/repos/<name>` and keep the repository password in a password manager. Without it the
   backups cannot be restored, and it is only stored in `config/config.json`.

## Permissions

Backrest runs as root with all capabilities dropped except `CHOWN`, `DAC_OVERRIDE` and `FOWNER`. These are
needed to read stack data of any owner and to keep owners and permissions in the staging directory and on
restore. The backup source is mounted read-only.

`config/` contains the repository passwords, `ssh/` the private key for the servers: keep both private.

## Paths

| Container  | `.env`          | Purpose                                     |
| ---------- | --------------- | ------------------------------------------- |
| `/source`  | `BACKUP_SOURCE` | Local data, read-only (default: all stacks) |
| `/repos`   | `REPO_DIR`      | restic repositories                         |
| `/staging` | `STAGING_DIR`   | Data pulled from remote servers             |
| `/restore` | `RESTORE_DIR`   | Restore target                              |

With the default `BACKUP_SOURCE=..`, the Backrest directory itself is part of the source. Exclude
`/source/backrest/{repos,staging,restore,cache,tmp}` in the backup plan, and stop or dump databases
(`postgres/`) before the snapshot, e.g. with a scheduled `pg_dump` on the host. Backrest has no access to the
Docker socket.

## Remote Servers (Pull)

A hook pulls the data of a server into `/staging` before the snapshot, then restic backs up the staging copy.
The server needs nothing but `rsync` and an SSH key restricted to read-only access (`rrsync -ro`).

1. Put the private key `id_ed25519`, `known_hosts` and a `config` into `ssh/`. The directory is mounted
   read-only, so host keys are never added automatically:

   ```text
   Host server1
     HostName server1.example.com
     User backup
     IdentityFile /root/.ssh/id_ed25519
     StrictHostKeyChecking yes

   Host *
     # Would try to add further host keys to the read-only known_hosts
     UpdateHostKeys no
   ```

   ssh runs as root and rejects a `config` owned by another user. Without root on the host, fix owners and
   modes with a throwaway container:

   ```sh
   docker run --rm -v "$PWD/ssh:/s" --entrypoint sh hardened-stacks/backrest:<version> \
     -c 'chown -R 0:0 /s && chmod 700 /s && chmod 600 /s/config /s/id_ed25519'
   ```

2. Create a plan with the path `/staging/server1` and a hook on *Snapshot Start* with *Fail* on error:

   ```sh
   set -e
   for p in /srv /etc/letsencrypt; do
     mkdir -p "/staging/server1$p"
     rsync -az --numeric-ids --delete "server1:$p/" "/staging/server1$p/"
   done
   ```

   `-a --numeric-ids` keeps owners and groups by ID, so they still match on the server after a restore. The
   hook defines what is pulled, not the server. Every path must exist on the server, otherwise the backup
   fails.

To restore, restore the snapshot to `/restore` in the UI and copy it back to the server with an admin account,
e.g. `rsync -a --numeric-ids --rsync-path="sudo rsync" …`. The backup key can only read. Do not accept the
restore path the UI suggests: it lies inside the plan's source, so the restored files would end up in every
following snapshot.

## Reverse Proxy

The UI streams operation updates over long-running HTTP requests (no WebSocket). Disable response buffering
for this host, otherwise progress only shows up when an operation finishes.

## Private Certificate Authority

For repositories or notification targets behind a certificate of a private CA, copy the root certificate (PEM)
to `certs/`, e.g. `certs/root-ca.crt`, and restart the container. It is trusted in addition to the public CAs.
