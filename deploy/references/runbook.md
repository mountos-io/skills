# Bring-up runbook

The ordered path from nothing to a mounted volume. Read
https://mountos.io/skills/deploy.md, https://mountos.io/skills/provision.md, and
https://mountos.io/skills/volumes.md alongside this. Those documents are generated from the
current source and are authoritative for flags, variable names, and defaults. This file is
the sequence, the hand-off points, and the decisions that are easy to get wrong.

## Before you start

Confirm these with the operator. Do not infer them.

- **Cloud and region.** One of `aws`, `gcp`, `azure`. Pick the region closest to the people
  and the workloads that will use it.
- **Hub domain.** A name the operator controls, resolvable to the hub. Clients are given
  this name as their discovery URL, so it is hard to change later.
- **Secret store.** The cloud-native store is the default and the recommendation. The other
  option is a HashiCorp Vault that the operator already runs. This flow never installs one.
- **Database.** A managed PostgreSQL the operator already runs is the recommended
  production path. The package can also provision one.
- **Mode.** Production or non-production. Non-production relaxes high-availability and
  deletion-protection settings, which makes a test environment cheaper and stoppable.
- **Budget and lifecycle.** A running deployment costs money continuously. Agree up front
  whether an idle environment is stopped, scaled down, or destroyed, and who decides.

## Stage 1: cloud substrate and hub

Get the deployment package by cloning the public repository:

```
git clone https://github.com/mountos-io/deployment.git
```

`release.yaml`'s `version` is the version of the deployment package itself. The server
packages, the client, and the admin SDK each have their own version, and a release can publish
some packages and not others. Set versions in `terraform.tfvars`:

| Variable | Packages |
| --- | --- |
| `hub_version` | mountos.hub |
| `data_version` | mountos.data and mountos.gc |
| `block_version` | mountos.block |
| `client_version` | the mountos client |
| `pfkit_version` | mountos.pfkit |

Each one is empty by default, which installs the latest version. `mos_version` is the fallback
for an empty `hub_version`, `data_version`, `block_version`, or `client_version`, and not for
`pfkit_version`. Set a version only when that package has it. Check with
`curl -fsSL https://mountos.sh/install | bash -s -- --pkg <package> --list`. Record the versions
that were installed. Never set a version below the one that already runs.

Older instructions mention cloning a release tag or installing `--pkg deploy`. Neither works
yet: the repository publishes no tags and `deploy` is not a published installer package.
Clone the default branch. The `mos-verify` and `mos-keygen` helpers are likewise unpublished,
and the make targets build them from source automatically.

```
make interview          # scaffolds answers.env
# fill answers.env and clouds/<cloud>/terraform/terraform.tfvars
make plan
make apply
make bootstrap          # generates keys, seeds the secret store
make verify
```

Notes that are easy to miss:

- Set a remote state backend before the first apply. The sample is `backend.tf.sample`.
- `make bootstrap` runs **after** `make apply`, never before. On GCP the apply owns the
  empty secret containers, so seeding first makes the later apply fail with an
  already-exists error.
- `make bootstrap` writes fresh keys into `secrets.local.json`. The `admin_private` key in
  that file is the operator root credential. It stays offline. It is never committed and
  never pasted anywhere.
- For a provisioned database, no DSN is ever a Terraform value. Terraform outputs the host
  plus a reference to the stored password, and the seed script fetches the password itself.
  **On AWS only**, the platform owns and rotates that password, so it never enters Terraform
  state. On GCP and Azure the master password is a Terraform value and is present in state.
  Bringing your own database avoids this on every cloud. See
  [clouds.md](clouds.md), item 4.

**Assertion:** `make verify` is green. The hub answers `https://<hub_domain>/api/v1/*`,
rejects an unauthenticated call, and accepts a signed admin call.

## Stage 2: tenant

Use the Admin SDK (`@mountos-io/admin-sdk` for TypeScript, the Go module, or the Rust
crate) against the running hub, with the operator's admin private key.

Create the account, then add users to it.

Admin-level access needs no user record. `superadmin`, `l1admin`, and `l2admin` are
provider-defined roles; mountos.hub treats any role other than `user` as system-admin scope,
with no matching account user required. If the deployment's operator app is the mountOS
admin dashboard (https://github.com/mountos-io/mountos-admin-client), prefer that over
scripting an Admin API user for the operator's own first login: mint a Provider-signed
sign-in token (ML-DSA-44 JWT, `aud=mountos/dashboard`, `role=superadmin`, ~60s TTL) and open
`<dashboard>/?token=<jwt>`. The dashboard ships a browser tool for exactly this,
`/tools/generate-login-token`. Paste the Provider signing seed into that tab (it stays
client-side, never sent anywhere) instead of writing the JWT by hand. It is a manual,
one-shot bootstrap aid, not a persistent login method; regenerate it whenever the token
lapses. Only `role=user` needs an existing account user, resolved by `username` and
`account_id`.

An alternative for the dashboard's own first login: turn on its native login extension by
setting `MOUNTOS_PORTAL_DATABASE_URL` (a dedicated Postgres database, separate from
mountOS's own database) plus an email provider (`EMAIL_PROVIDER=ses` today), the sender `EMAIL_FROM`, and the three
`MOUNTOS_PORTAL_*` values for the password pepper, the TOTP key, and the app URL
(`MOUNTOS_PORTAL_PASSWORD_PEPPER`, `MOUNTOS_PORTAL_TOTP_ENC_KEY`, `MOUNTOS_PORTAL_APP_URL`). This adds
invite-based account creation, a real username/password login, and mandatory two-factor
authentication (an authenticator app with backup codes, or a WebAuthn passkey) for every
admin role. Run `make portal-migrate`, then seed the first account with `make seed-admin`, both
in the dashboard's own repository; it is a persistent login, not a one-shot token, so there is nothing to
regenerate. See the dashboard's own README for the full variable list.

**Assertion:** the account reads back by id.

## Stage 3: region

Create the region on the hub. This auto-creates its default metadata cluster, named `uno`.

Read back the metadata cluster id. It is a UUID and you need it for stage 4.

**Assertion:** the region reads back, and you hold its metadata cluster UUID.

Metadata cluster `uno` is **not** ready yet. It becomes ready when the first
metadata-cluster-scoped service registers into it. That happens in stage 4.

## Stage 4: region services

Put the metadata cluster id into the Terraform variables, along with the mountos.data count, the
arena size, and the region database and secret-store choices. Then:

```
make apply              # provisions the region database and the mountos.data fleet
make region-bootstrap   # seeds the region store, fans out service verifiers both ways
```

Decisions in this stage:

- **mountos.data count.** Three nodes give a real quorum. One node works for a throwaway test
  but has no failure tolerance.
- **arena size.** Size it to the metadata working set. The published rule is roughly five
  million files per GiB of arena, and that is the number to plan against. As a bring-up
  starting point before you know the working set, about half the machine's memory is a
  reasonable placeholder. Confirm the value the service actually adopted in its own startup
  log rather than assuming the configured value took effect.
- **mountos.gc placement.** mountos.gc runs on the mountos.data nodes. It needs its own HTTP
  port and its own RPC port. See [pitfalls.md](pitfalls.md), item 3.

**Assertion:** metadata cluster `uno` reports ready, the node list shows every mountos.data and mountos.gc
node healthy at the expected version, and all mountos.data nodes are joined in one cluster. A node that formed a cluster alone,
while the others loop on a join error, is a real failure. See [verification.md](verification.md).

## Stage 5: storage and volume

The deployment package does not create your object store. That is deliberate. You bring a
bucket or container, and register it as a storage record.

1. Create the bucket or container in the same locality as the region.
2. Register it as a storage on the hub.
3. Create a volume on that storage.
4. Generate a volume access key pair for a user. The secret is returned once. The operator
   stores it; you do not.

For block-backed volumes, provision a block storage first, which yields member ids, then
enable mountos.block in the Terraform variables with those members. Skip mountos.block entirely for
object-backed volumes.

A block storage is a fleet of copysets, and every copyset is a fixed two-server pair. Once
it is serving, do **not** upgrade it with a plain apply: the members are individual machines
rather than an instance group, so one apply replaces both members at the same time and the
pair goes down together. Roll them one at a time instead, keeping the other serving. The
deployment package ships `make block-roll` for exactly this. On AWS, if `terraform plan` shows
no replacement for a changed member, replace the members one at a time with
`terraform apply -replace` (see Day 2). It does not apply to the upgrade
from a release before 1.33 (see Day 2).

**Assertion:** the volume reads back with the expected region, metadata cluster, and storage.

## Stage 6: mount

Install the client with the public installer and mount the volume.

```
curl -fsSL https://mountos.sh/install | bash
```

Install one package per invocation. The installer honors only the last `--pkg` flag when
given several, with no error.

On Linux the client install also installs `mountos.pfkit`, a separate package with its own version.
`--version` and `--major` apply to the client only. The installer does not start `mountos.pfkit`.
Start it as root (`sudo mountos.pfkit`) on a host with Linux 5.12 or later and kernel BTF to turn on prefetch hints for
the mounts of that host. Pass `--no-pfkit` to skip it. A failed `mountos.pfkit` install is a warning
and never fails the client install.

Mount from a machine that is **genuinely outside** the deployment network. Discovery hands
the client the metadata cluster's public address, and most clouds do not route an instance's public
address back to a machine inside the same virtual network. A client placed inside the
deployment network therefore tests a path that no real user takes, and it can fail for a
reason that has nothing to do with the deployment being correct.

The mount point is a positional argument. The secret is never the value of a flag; the
secret flag is a switch that reads the value from a prompt or from standard input, which
keeps it out of the process list and the shell history. The access key id, the secret, and
the discovery URL each have an environment-variable equivalent, which is why operators keep
them in a profile file and source it for the session.

For production mounts, use the shipped mount helper and an fstab entry with an environment
file, rather than a login-shell command. See https://mountos.io/skills/volumes.md.

**Assertion:** write a file through the mount, read it back, compare the content, run
`mountos sync <mount-path>`, and confirm the object appears in the backing store. A successful mount command alone is not
the assertion.

## Host network tuning (block storage nodes)

Clients connect to a region from anywhere, so many clients are far from it. With the
kernel's default TCP settings, a client far from the region gets low throughput. The
provided Terraform writes this file on every mountos.block host before mountos.block starts:

```
# /etc/sysctl.d/90-mountos-net.conf
net.core.rmem_max = 67108864
net.core.wmem_max = 67108864
net.ipv4.tcp_rmem = 4096 131072 67108864
net.ipv4.tcp_wmem = 4096 65536 67108864
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
net.ipv4.tcp_mtu_probing = 1
net.ipv4.tcp_slow_start_after_idle = 0
```

The startup script also loads the `tcp_bbr` kernel module. It lists the module in
`/etc/modules-load.d/bbr.conf`, so the module loads again at each boot. mountos.block does not
load the module itself. If the image has no `tcp_bbr` module, the script does not write the
congestion control line, and the kernel default (`cubic`) stays. The script then writes a
`WARN:` line to the startup log. See [pitfalls.md](pitfalls.md), item 13.

Each mountos.block node compares its settings with a target. The target has two parts.

- The third value of both `net.ipv4.tcp_rmem` and `net.ipv4.tcp_wmem` is 33554432 bytes
  (32 MiB) or more.
- The block data connections use `bbr`.

TCP grows the buffer of each connection up to that third value. The file sets 67108864
(64 MiB).

Check the values on each host:

```
sysctl net.ipv4.tcp_congestion_control   # expect: bbr
sysctl net.ipv4.tcp_rmem                 # expect: 4096 131072 67108864
sysctl net.ipv4.tcp_wmem                 # expect: 4096 65536 67108864
```

The `fq` queueing discipline applies to a network interface when the kernel makes its queue.
The provided Terraform replaces the queue of the primary interface on the first boot, so `fq`
applies at once. On a host that you set up yourself, restart the host after you apply the file,
or replace the queue yourself. If `tc qdisc show dev <interface>` shows `qdisc mq`, run
`tc qdisc replace dev <interface> root handle 1: mq`. If not, run
`tc qdisc replace dev <interface> root fq`. Then `tc qdisc show` shows `fq`. `bbr` does not
need `fq` to work.

**Hosts that the provided Terraform did not make.** You must apply the same file yourself.
Do these steps before you start mountos.block. If mountos.block already runs, restart it after the
last step.

1. Write the file above to `/etc/sysctl.d/90-mountos-net.conf`.
2. Load the module: `modprobe tcp_bbr`.
3. Keep it loaded after a reboot: `echo tcp_bbr > /etc/modules-load.d/bbr.conf`.
4. Apply the file: `sysctl --system`.
5. If `sysctl net.ipv4.tcp_available_congestion_control` does not list `bbr`, remove the
   congestion control line from the file and run `sysctl --system` again. See
   [pitfalls.md](pitfalls.md), item 13.

**Container hosts.** The mountos.block container runs as a non-root user. A non-root process can
select `bbr` only when `bbr` is in the host's allowed list. The host, not the container, must
do these steps:

1. Apply the file above, as for any other host.
2. Add this line to the same file, then run `sysctl --system` again:
   `net.ipv4.tcp_allowed_congestion_control = reno cubic bbr`
3. Start the container after the host applies the file. A new container network copies the
   congestion control and the `tcp_rmem` and `tcp_wmem` values from the host when it starts.
4. With a bridge network, also set the two values that a new container network does not copy:
   `--sysctl net.ipv4.tcp_mtu_probing=1 --sysctl net.ipv4.tcp_slow_start_after_idle=0`.
   With host networking, the host values apply directly.

## Day 2

- **Schema migration.** A release can change the database schema. The boot scripts run only
  `db install`, and never migrate. Migrate as one operator step before the roll, with the server
  packages of the new release and the environment of each service: `mountos.hub db migrate` for
  the admin database, then `mountos.data db migrate` for each region. It is safe to repeat.
- **Upgrade.** Read the release notes first. Migrate the schema. Then set the version variables
  in `terraform.tfvars` and apply. The instance group or scale set replaces the nodes whose boot
  script changed. With the versions empty and no change to the boot scripts, an apply replaces
  nothing, so replace the nodes through your cloud. Block storage members are not in an instance
  group, so upgrade them one at a time with `make block-roll`. Check `terraform plan` first. On
  AWS, if it shows no replacement for a member, replace that member with `terraform
  -chdir=clouds/aws/terraform apply -var-file=terraform.tfvars
  -replace='aws_instance.blockserv["<member>"]'`, and wait for it to serve again before the next
  one. Stored file data is not touched.
- **Upgrade from a release before 1.33.** This needs a maintenance window. It is not a rolling
  upgrade, and `make block-roll` does not apply to it. Servers of 1.33 refuse older clients and
  older services. Do not apply the new deployment templates before the window: a changed boot
  script replaces nodes. With its version variable empty, a node that the cloud replaces installs
  the latest release, so do not let a node be replaced outside the window.
  1. Unmount every mount that uses a temporary fork (`--temporary-fork`). Keep the old garbage collection service
     (`gcserv`, unit `gcserv.service`) running until it has removed these forks, up to about 11 minutes after the last unmount, or longer
     in a busy region. The migration refuses to run while such a fork is live.
  2. Unmount all clients and stop all mountOS services, block storage members included
     (the units `appserv.service`,
     `dataserv.service`, `gcserv.service`, and `blockserv.service`). The
     package has no target for this, and an instance group can replace a node whose service you
     stop, so suspend that replacement first.
  3. Install the new server packages with the installer on a hub host and on a node of each
     region, and run the schema migration.
  4. Resume the instance replacement. Set each version variable to the new release, or leave it
     and `mos_version` empty. An older pin starts old services on the new schema. Replace every
     node with the current deployment templates, block storage members included. On AWS, if the
     plan shows no replacement for a block storage member, use `terraform
     -chdir=clouds/aws/terraform apply -var-file=terraform.tfvars
     -replace='aws_instance.blockserv["<member>"]'`. Then upgrade every client.

  From 1.33 on, a plain version difference does not refuse a client or a server, so later
  upgrades roll.
- **Re-run anything.** `apply`, `bootstrap`, and `region-bootstrap` are all idempotent.
- **Add capacity beyond the free tier.** Load a signed license through the Admin API. There
  is no redeploy.
- **Changing instance configuration needs replacement, not restart.** Startup scripts run
  once, at first boot. Editing the startup-script configuration of a running instance changes nothing on that
  instance, and a stop and start does not re-run it. Force a replacement, or roll the
  instance group or scale set. Note the converse: a stop and start preserves the private address, which
  matters when other services have that address in their configuration.
