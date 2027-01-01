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
  option is a HashiCorp Vault or OpenBao that the operator already runs (provider `hashicorp`,
  alias `openbao`). This flow never installs one.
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

| Variable | Packages | Clouds |
| --- | --- | --- |
| `hub_version` | mountos.hub | all |
| `data_version` | mountos.meta and mountos.gc | all |
| `block_version` | mountos.block | all |
| `client_version` | the mountos client on the test client | AWS |
| `pfkit_version` | mountos.pfkit | AWS |

Each one is empty by default, which installs the latest version. `mos_version` is the fallback
for an empty `hub_version`, `data_version`, `block_version`, or `client_version`, and not for
`pfkit_version`. A version value cannot contain `+`. With an empty value or `latest`, a new
release does not change the plan. To upgrade, set an exact number. List the published versions
with `curl -fsSL https://mountos.sh/install | bash -s -- --list --pkg <package>`. Set a version
only when that package has it. Record the installed versions. Never set a version below the one
that runs.

In production mode, set `mos_installer_sha256` to the checksum of the installer that you
reviewed (`curl -fsSL https://mountos.sh/install | shasum -a 256`). Without it, a node installs
nothing. Update the value at each installer change. If you do not, each new node stops at boot.
A new value changes every node template, so run `make block-roll` before `make apply`. See
[Versions and checksums](https://github.com/mountos-io/deployment#versions-and-checksums). The admin dashboard also needs
`admin_client_commit` in production mode.

Clone the default branch. The repository has no release tags, and `deploy` is not an installer
package. The key and verify helpers are not published. The make targets build them from source,
so the operator host needs Go.

```
make interview          # scaffolds answers.env
# fill answers.env, backend.tf, and terraform.tfvars in clouds/<cloud>/terraform
make validate
make plan
make apply
make bootstrap          # generates keys, seeds the secret store
make verify
```

Notes that are easy to miss:

- Set a remote state backend before the first apply. The sample is `backend.tf.sample`.
- For the first apply, set `dataserv_count = 0` and `block_enable = false`, and leave
  `region_cluster_id` empty.
- **Azure only:** make the certificate of the hub nodes with `CLOUD=azure make hub-cert` before
  the first full apply, and set `hub_backend_ca_pem`. See
  [Quick start](https://github.com/mountos-io/deployment#quick-start) and [Hub server certificate](https://github.com/mountos-io/deployment#hub-server-certificate-azure).
- `make bootstrap` runs **after** `make apply`, never before. On GCP the apply owns the
  empty secret containers, so seeding first makes the later apply fail with an
  already-exists error.
- `make bootstrap` writes fresh keys into `secrets.local.json`. The `admin_private` key in
  that file is the operator root credential. It stays offline. It is never committed and
  never pasted anywhere.
- For a provisioned database, no DSN is a Terraform value. Copy the database values that
  `terraform output` shows into `answers.env` before `make bootstrap`. The seed script fetches
  the password itself. **On AWS**, Terraform does not keep the password. It is in AWS Secrets
  Manager. On GCP and Azure the master password is a Terraform value and is present in state.
  A database that you bring avoids this on every cloud. See [clouds.md](clouds.md), item 4.
- **AWS, a deployment that an older copy of the package made:** the first apply changes the
  password of the provisioned databases. Follow
  [AWS database password change](https://github.com/mountos-io/deployment#aws-database-password-change) before you apply.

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

Seed the region secret store first. Then give Terraform the metadata cluster id, the
mountos.meta count, the arena size, and the region database and secret-store choices:

```
make region-bootstrap   # seeds the region store, exchanges service verifiers both ways
# set region_cluster_id and dataserv_count in terraform.tfvars
make apply              # makes the mountos.meta fleet
```

For a provisioned region database, copy its values from `terraform output` into `answers.env`
before `make region-bootstrap`.

Decisions in this stage:

- **mountos.meta count.** Three nodes give a real quorum. One node works for a throwaway test
  but has no failure tolerance.
- **arena size.** Size it to the metadata working set. The published rule is roughly five
  million files per GiB of arena, and that is the number to plan against. As a bring-up
  starting point before you know the working set, about half the machine's memory is a
  reasonable placeholder. Confirm the value the service actually adopted in its own startup
  log rather than assuming the configured value took effect.
- **mountos.gc placement.** mountos.gc runs on the mountos.meta nodes. It needs its own HTTP
  port and its own RPC port. See [pitfalls.md](pitfalls.md), item 3.

**Assertion:** metadata cluster `uno` reports ready, the node list shows every mountos.meta and mountos.gc
node healthy at the expected version, and all mountos.meta nodes are joined in one cluster. A node that formed a cluster alone,
while the others loop on a join error, is a real failure. See [verification.md](verification.md).

## Stage 5: storage and volume

The deployment package does not create your object store. That is deliberate. You bring a
bucket or container, and register it as a storage record.

1. Create the bucket or container in the same locality as the region.
2. Register it as a storage on the hub.
3. Create a volume on that storage.
4. Generate a volume access key pair for a user. The secret is returned once. The operator
   stores it; you do not.

For block-backed volumes, create the block storage and register its copysets on the hub
first. That yields the member ids. Then list each member in `block_members`, set
`block_enable = true`, and apply. On AWS set `block_ami_id`, and on GCP set
`block_machine_image`, before you enable block storage. Skip mountos.block for object-backed
volumes.

A block storage is a fleet of copysets, and every copyset is a fixed two-server pair. A plain
apply replaces all changed members at the same time, so both members of a pair go down
together. When a plan replaces a member, run `make block-roll` first. It replaces one member at
a time. It does not cover `clouds/azure/blockserv-only`. See
[Block storage members](https://github.com/mountos-io/deployment#block-storage-members).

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

The deployment package README is the full procedure for each upgrade. Read the release notes
first. They name the order.

- **Schema migration.** A release can change the database schema. A node never migrates the
  database at boot. Migrate as one operator step, with the server packages of the new release
  and the environment of each service: `mountos.hub db migrate` for the admin database, then
  `mountos.meta db migrate` for each region.
- **Later releases** (when the notes allow a rolling upgrade). Keep each version variable at an
  exact number, change one package at a time, and read `terraform plan` before each apply. The
  order is: schema migration, `hub_version`, `data_version`, `block_version` (with
  `make block-roll`), then the clients. See [Later releases](https://github.com/mountos-io/deployment#later-releases).
  - AWS: the hub and data groups replace their nodes, also when a new node has no service.
    [Check the first new node](https://github.com/mountos-io/deployment#check-the-first-new-node-aws).
  - AWS with `appserv_direct_ip`: an apply does not upgrade the hub. See
    [AWS hub with a direct address](https://github.com/mountos-io/deployment#aws-hub-with-a-direct-address).
  - GCP: the data group does not replace its nodes by itself. Replace one node at a time.
  - Azure (not tested in a cloud): an apply changes only the model of the scale set. Update and
    reimage one instance at a time. See [Azure hub and data nodes](https://github.com/mountos-io/deployment#azure-hub-and-data-nodes).
- **Upgrade from a release before 1.33.** This needs a maintenance window. It is not a rolling
  upgrade. Servers of 1.33 refuse older clients and servers, the data nodes are all replaced,
  and all services are down during the window. Follow
  [1.32 to 1.33](https://github.com/mountos-io/deployment#132-to-133-maintenance-window) exactly. The outline is:
  1. Before the window, set each version variable to an exact number, set
     `mos_installer_sha256`, and read `make plan`. Do not apply.
  2. Unmount the mounts that use a temporary fork and wait until the old garbage collector has
     removed the forks. Then unmount all other mounts.
  3. Stop the node groups from replacing nodes.
  4. Stop the block storage members. Then stop and mask the services on the data nodes, then on
     the hub.
  5. Back up the admin database and each region database with `pg_dump`.
  6. Migrate the schema with the new binaries, hub first, then each region.
  7. Move the raft state of the old release away on every data node.
  8. Do the cloud preparation of the README. Then apply the new templates: `make block-roll`,
     then `make apply`. The first step that
     replaces or deletes a node is the point of no return.
  9. Start the node replacement again, as the README says for your cloud. Wait for the data
     nodes to form their group, run `make verify`, then upgrade the clients.

  If a step fails before the point of no return, see
  [If a step fails](https://github.com/mountos-io/deployment#if-a-step-fails). After it, continue forward only.
- **Re-run.** `make bootstrap` and `make region-bootstrap` can run again only on the host that
  has `secrets.local.json` and `region-secrets.local.json`. Without these files they make new
  keys, which breaks a running deployment. `make apply` can replace running nodes, so read the
  plan first.
- **Add capacity beyond the free tier.** Load a signed license through the Admin API. There
  is no redeploy.
- **Changing instance configuration needs replacement, not restart.** Startup scripts run
  once, at first boot. Editing the startup-script configuration of a running instance changes
  nothing on that instance, and a stop and start does not re-run it. Force a replacement, or
  roll the instance group or scale set. On Azure, reimage the instance. A stop and start keeps
  the private address, which matters when other services have that address in their
  configuration.
