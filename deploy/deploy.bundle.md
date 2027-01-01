# mountOS deploy skill (single-file bundle, version 3.0.0)

This file is the entire skill in one document: the entry point followed by every
reference it links to. It exists for agents that cannot follow relative links or read
a directory. The links below point at sections in this same file.

Source and updates: https://github.com/mountos-io/skills

---


# mountOS

mountOS is self-hosted, POSIX-compatible distributed storage. It gives native filesystem
mounts on macOS, Linux, and Windows over the same data, plus S3 and WebHDFS gateways, with
forks, time travel, and file versioning (one minute by default). The operator runs it on infrastructure they
control.

This skill is the deployment and operations entry point. It carries what a real bring-up
teaches you and what the reference documentation cannot: the order of operations, the
assertions that prove each stage, and the failure modes that look like success.

## Step 0: load the live context first

**Always do this before you plan or run anything.** This repository is deliberately thin.
The authoritative documentation is generated from the current mountOS source and is
published on the web, so it is correct for the version the operator is about to install.
Where this repository and the live documentation disagree, the live documentation wins.

Fetch in this order:

| Order | URL | What it gives you |
| --- | --- | --- |
| 1 | https://mountos.io/skill.md | Entry-point skill: the mental model and the task-to-skill routing table |
| 2 | https://mountos.io/llms.txt | Topic index: one line per topic, with its URL |
| 3 | https://mountos.io/skills/deploy.md | Cloud substrate and hub bring-up |
| 4 | https://mountos.io/skills/provision.md | Account, region, metadata cluster, region services |
| 5 | https://mountos.io/skills/volumes.md | Storages, volumes, access keys, mounting |

Fetch other task skills (`operate.md`, `integrate.md`, `s3.md`, `iceberg.md`, `env.md`) and
topic pages (`https://mountos.io/ai/topics/<slug>.md`) as the task needs them. The full
corpus is at https://mountos.io/ai/llms-full.txt, which is large; prefer the index and the
single topic you need.

If you have no network access, say so plainly before you continue. You can still work from
the references in this repository, but tell the operator that you are working from a cached
summary and that version-specific details are unverified.

## Keep this skill current

The version of this skill is in the `version` field at the top of this file (in the
single-file bundle, in the title line). Two different things go stale, and they are refreshed
differently.

- **mountOS facts** (flags, variable names, endpoints, defaults) refresh on every use,
  through step 0. Nothing to upgrade.
- **This guidance** (the runbook, the pitfalls, the diagrams) ships in the repository and
  only changes when the repository is updated.

Check for a newer skill release when a deployment task starts, or when guidance here does
not match what the operator sees:

```bash
curl -fsSL https://raw.githubusercontent.com/mountos-io/skills/main/deploy/VERSION
```

If that value is higher than the version of this file, tell the operator, point them at
https://github.com/mountos-io/skills/blob/main/deploy/CHANGELOG.md, and offer the upgrade:

```bash
git -C ~/.mountos-skills pull --ff-only
```

Adjust the path if the clone lives somewhere else. Do not silently continue on a
known-stale version when the changed guidance is relevant to the task in hand.

## Mental model

Enough to route correctly. The live documentation is authoritative for the detail.

- The **hub** is `mountos.hub`. There is exactly one per deployment and it is multi-tenant. It
  owns the admin database and the hub secret store, serves the Admin API at
  `<hub>/api/v1/*`, and answers client discovery. Its domain is the discovery URL every
  client is given.
- An **account** is the tenant. It owns its regions, users, and storages.
- A **region** belongs to one account and owns one database and one secret store. It holds
  storages, each pointing at an S3-compatible or Azure object store.
- A **metadata cluster** partitions volume load inside a region. It shares the region's
  database and secret store. `mountos.meta`, `mountos.gc`, `mountos.block`, and the gateways are
  metadata-cluster-scoped. Creating a region auto-creates its default metadata cluster,
  named `uno`.
- A **volume** lives in one region on exactly one storage. Its data does not cross a region
  boundary at serving time.
- The server program names (`mountos.hub`, `mountos.meta`, `mountos.gc`, `mountos.block`) and
  `mountos.pfkit` apply from mountOS release 1.33. Metadata server versions up to 1.32.1
  have the program name `mountos.data` (1.32.0 and 1.32.1) or `dataserv` (older, in the
  package `mountos-dataserv`), not `mountos.meta`.
- The client binary is `mountos`. It discovers at the hub, then talks to the owning metadata
  cluster directly.

## Route the task

| The operator wants to | Read |
| --- | --- |
| Understand the architecture, or draw it | [references/architecture.md](#reference-architecture), plus https://mountos.io/ai/topics/architecture.md |
| Add mountOS under an existing product and an existing user base | The `integrate` skill, https://github.com/mountos-io/skills |
| Create cloud infrastructure and bring up the hub | https://mountos.io/skills/deploy.md, then [references/runbook.md](#reference-runbook) |
| Create the tenant, region, and region services | https://mountos.io/skills/provision.md |
| Create storages, volumes, and access keys, and mount | https://mountos.io/skills/volumes.md |
| Mount in production, with fstab or a mount helper | https://mountos.io/skills/volumes.md, section on the mount helper |
| Inspect a running deployment or a live mount | https://mountos.io/skills/operate.md, plus the client's read-only MCP connector |
| Use S3, WebHDFS, Kubernetes CSI, or the change feed | https://mountos.io/skills/integrate.md |
| Understand what an environment variable does | https://mountos.io/skills/env.md |
| Work out why a healthy-looking deployment does not work | [references/pitfalls.md](#reference-pitfalls) |
| Deploy on GCP or Azure rather than AWS | [references/clouds.md](#reference-clouds) |
| Tune block storage hosts for clients far from the region | [references/runbook.md](#reference-runbook), section "Host network tuning (block storage nodes)" |
| Prove a stage actually completed | [references/verification.md](#reference-verification) |

## Deployment spine

The order is load-bearing. Each stage has an assertion that must pass before the next one
starts. Do not treat "the command exited 0" as the assertion.

1. **Substrate and hub.** Drive the `mountos-io/deployment` package. Do not hand-roll
   Terraform or systemd. Assertion: the hub answers the Admin API with auth enforced.
2. **Tenant.** Create the account, then the users. Assertion: the account reads back with
   its id.
3. **Region.** Create the region, which auto-creates metadata cluster `uno`. Assertion: you
   can read back the metadata cluster id, a UUID. You need this value for the next stage.
4. **Region services.** Seed the region secrets, then put the metadata cluster id into the
   deployment configuration and apply again. Assertion: metadata cluster `uno` reports
   ready, and the node list shows every mountos.meta and mountos.gc node healthy.
5. **Storage and volume.** Register the object store as a storage, create a volume on it,
   then generate a volume access key pair. Assertion: the volume reads back and the key
   pair is returned once.
6. **Mount.** Install the client on a machine that is genuinely outside the deployment
   network and mount the volume. Assertion: write a file, read it back, run
   `mountos sync <mount-path>`, and confirm the object landed in the backing store.

Full commands and per-stage assertions are in [references/runbook.md](#reference-runbook)
and [references/verification.md](#reference-verification).

## Hard rules

- **Never destroy a production deployment.** The deployment package has no destroy target
  by design. `apply` can replace running nodes, so read the plan first. Run the bootstrap
  scripts again only on the host that has their local secret files. Decommissioning is a
  separate human decision.
- **Never install or launch HashiCorp Vault or OpenBao as part of this flow**, and never suggest it.
  The supported secret stores are the cloud-native one (recommended) or a Vault or
  OpenBao the operator already brings and operates (provider `hashicorp`, alias `openbao`).
- **Never handle the operator's secrets.** The admin private key is the root credential.
  Do not print it, commit it, paste it into chat, or write it into instance configuration,
  Terraform variables, or state. Volume access keys are the same. Ask the operator to place
  credentials themselves, in their own session.
- **Do not pass credentials through a remote-command API.** Parameters to cloud
  run-command services are recorded in the provider's audit log. Use an interactive session
  instead.
- **The operator owns their cloud account, their Terraform state, their keys, and their
  DNS.** Confirm before anything that costs money or is hard to reverse.
- **No license file is needed to start.** A deployment runs the free tier automatically.
  Capacity is raised by loading a signed license through the Admin API, with no redeploy.

## Verify, do not assume

Several mountOS failure modes produce a service that looks healthy and is functionally
broken: a single-node metadata cluster that believes it is a quorum, a co-located service that
crash-loops while the node still reports healthy, an addressing feature that silently uses
the wrong address family. After any change to addressing, clustering, or ports, assert the
specific invariant rather than the general health check. See
[references/verification.md](#reference-verification).

## What is in this repository

- [references/architecture.md](#reference-architecture): how the components interact,
  with diagrams you can show an operator. Control plane against data plane, the bring-up
  sequence, the mount and I/O path, replication inside a metadata cluster, and the access
  surfaces.
- [references/runbook.md](#reference-runbook): the ordered bring-up, with the commands
  and the hand-off points between stages.
- [references/verification.md](#reference-verification): what "done" means at each
  stage, and the exact check that proves it.
- [references/pitfalls.md](#reference-pitfalls): failure modes that present as success.
  Read before a first deployment.
- [references/clouds.md](#reference-clouds): what was run on which cloud, and the
  checklist to work through when you extrapolate to a cloud that has not been run for real.

## Provenance

The operational content here comes from real bring-ups, not from review. An earlier
version of the AWS templates ran in a real account, with a mount from outside the network. The
current version of all templates is checked locally only. The GCP and Azure templates are provided and must be verified by the operator. [references/clouds.md](#reference-clouds)
states exactly what that means and what to check.


---

<a id="reference-architecture"></a>

## Architecture and component interaction

Use this to explain the system, to size a deployment, and to decide where a new workload
attaches. The authoritative source is https://mountos.io/ai/topics/architecture.md and
https://mountos.io/ai/topics/components.md. Fetch those for the current detail. The
diagrams here are the shape you can draw for an operator without reading the full corpus.

Ports named below are the defaults. `APP_PORT` defaults to 6464, the replication port to
`APP_PORT+1`, and the peer RPC port to `APP_PORT+2`. `BLOCK_PORT` defaults to 9100 and peer
replication binds `BLOCK_PORT+1`. The hub's internal RPC port is set by the deployment
package. Confirm any port against https://mountos.io/skills/env.md before you put it in a
firewall rule.

### Topology

One hub serves the whole deployment. Regions sit under an account. Metadata clusters
partition load inside a region.

```mermaid
flowchart TB
  subgraph HUB["Hub, one per deployment"]
    HUBSRV["mountos.hub<br/>Admin API + client discovery"]
    ADMINDB[("admin database")]
    HUBVAULT[["hub secret store"]]
  end

  subgraph REGION["Region, one database and one secret store"]
    REGIONDB[("region database")]
    REGIONVAULT[["region secret store"]]
    subgraph UNO["Metadata cluster uno"]
      DS["mountos.meta x3<br/>metadata + client sessions"]
      GC["mountos.gc<br/>background reclaim"]
      BS["mountos.block<br/>optional block byte plane"]
    end
  end

  OBJ[("object store<br/>S3-compatible or Azure")]
  CLIENT["mountos client"]

  HUBSRV --- ADMINDB
  HUBSRV --- HUBVAULT
  DS --- REGIONDB
  GC --- REGIONDB
  DS --- REGIONVAULT
  GC --- REGIONVAULT
  BS --- REGIONVAULT
  DS --> OBJ
  GC -->|"reclaim"| OBJ
  BS --> OBJ

  CLIENT -->|"1. discover"| HUBSRV
  CLIENT -->|"2. metadata"| DS
  CLIENT -->|"3. object bytes, direct"| OBJ
  CLIENT -->|"3b. bytes, block-backed volumes"| BS

  DS -->|"register over internal RPC"| HUBSRV
  GC -->|"register over internal RPC"| HUBSRV
  BS -->|"register over internal RPC"| HUBSRV
```

Read the diagram this way:

- The client contacts the hub **once**, to discover. After that it talks to the owning
  metadata cluster directly. The hub is not in the data path.
- The client reads and writes object bytes **itself**, straight to the backing store. Only
  metadata goes through mountos.meta. This drives firewall and sizing decisions: the object
  store must be reachable from every client host, not only from the fleet, and mountos.meta is
  not sized for user byte throughput. Block-backed volumes are the exception; their bytes go
  through mountos.block.
- A region owns exactly one database and one secret store. A metadata cluster owns neither.
  A metadata cluster is a load partition, not a tenant boundary.
- A volume lives in one region on exactly one storage. Its data does not cross a region
  boundary while it is being served.

### Control plane and data plane

```mermaid
flowchart LR
  subgraph CONTROL["Control plane"]
    ADMIN["operator app or admin dashboard"]
    API["mountos.hub Admin API<br/>ML-DSA-44-signed JWT"]
    ADMIN -->|"HTTPS"| API
  end

  subgraph DATA["Data plane"]
    C["mountos client"]
    D["mountos.meta"]
    B["mountos.block"]
    O[("object store")]
    C -->|"metadata<br/>encrypted transport, volume access key"| D
    C -->|"object bytes, direct"| O
    C -->|"encrypted block protocol"| B
    D --> O
    B --> O
  end

  API -.->|"discovery answer:<br/>which metadata cluster owns this volume"| C
```

The two planes use different credentials and never share them:

- **Control plane.** The operator's ML-DSA-44 admin private key signs a short-lived JWT for
  the Admin API. This key is the root credential for the deployment.
- **Data plane.** A per-volume access key pair, an id and a secret, authenticates the
  client. The same pair serves the filesystem mount, the S3 gateway, the WebHDFS gateway,
  the CSI driver, and the change-event feed.

A client never holds the admin key. An operator app never gives a browser the admin key.

### Bring-up sequence

```mermaid
sequenceDiagram
  autonumber
  participant OP as Operator
  participant TF as deployment package
  participant HUB as mountos.hub
  participant SDK as Admin SDK
  participant DS as mountos.meta fleet

  OP->>TF: make apply
  TF->>HUB: create substrate, boot hub
  OP->>TF: make bootstrap
  TF->>HUB: seed secret store, install admin schema
  OP->>TF: make verify
  HUB-->>OP: Admin API answers, auth enforced

  OP->>SDK: create account
  OP->>SDK: create region
  SDK-->>OP: region id, metadata cluster uno auto-created but not ready
  OP->>SDK: list the region's metadata clusters
  SDK-->>OP: metadata cluster uno exportId, the UUID the fleet needs

  OP->>TF: make region-bootstrap
  TF->>TF: seed region secrets, fan out service verifiers
  OP->>TF: set metadata cluster id, make apply
  TF->>DS: boot mountos.meta and mountos.gc
  DS->>HUB: register over internal RPC
  HUB-->>OP: metadata cluster uno ready, nodes healthy

  OP->>SDK: create storage, volume, access key
  SDK-->>OP: apiKey and apiSecret, returned once
```

The two `make apply` calls are not a mistake. The first brings up the hub. The metadata
cluster id does not exist until the hub is running and the region is created, so the region
fleet can only be configured after that.

### Mount and I/O path

```mermaid
sequenceDiagram
  autonumber
  participant U as User process
  participant C as mountos client
  participant H as mountos.hub
  participant D as mountos.meta
  participant S as object store

  C->>H: discover, volume access key id
  H-->>C: owning metadata cluster address set
  C->>D: open session, encrypted transport
  U->>C: write file
  C->>D: metadata operations
  C->>S: object write
  C->>D: commit metadata
  U->>C: read file
  C->>D: resolve
  D-->>C: metadata, object location
  C->>S: object read
```

Three properties that drive deployment decisions:

- Discovery returns the metadata cluster's **client-facing** address. A client inside the same
  virtual network as the fleet usually cannot reach that address, because most clouds do
  not route an instance's public address back inside the network. Test from outside.
- The hub is out of the path after discovery, so hub sizing follows admin and discovery
  traffic, not user I/O.
- The object bytes never traverse mountos.meta. The client talks to the object store itself, so
  every client host needs reachability to that store, and mountos.meta is sized for metadata
  rate rather than throughput.

### Replication inside a metadata cluster

mountos.meta nodes in one metadata cluster replicate for fault tolerance. This is where most
first-deployment failures live.

```mermaid
flowchart LR
  N1["mountos.meta A"] <-->|"replication, private address, APP_PORT+1"| N2["mountos.meta B"]
  N2 <-->|"replication"| N3["mountos.meta C"]
  N1 <-->|"replication"| N3
  N2 -.->|"JOIN handshake, peer RPC, APP_PORT+2"| N1
  N3 -.->|"JOIN handshake, peer RPC"| N1
```

The join handshake uses the **peer RPC port**, not the replication port. Open both between
region services. With only the replication port open, the cluster never actually forms:
nodes report healthy individually while every other node loops on a join error. See
[pitfalls.md](#reference-pitfalls).

### Access surfaces on one volume

Every surface below fronts the same bytes and the same metadata, and every one authenticates
with the same volume access key pair. All of them run from the `mountos` client binary.
There is no separate gateway service to deploy.

```mermaid
flowchart LR
  V[("volume")]
  subgraph CLI["mountos client on the workload host"]
    M["filesystem mount<br/>macOS, Linux, Windows"]
    S3["S3 REST gateway<br/>AWS SigV4, service s3"]
    HDFS["WebHDFS gateway<br/>mountOS SigV4, service hdfs"]
    CSI["Kubernetes CSI driver"]
    EV["change-event feed"]
  end
  V --- M
  V --- S3
  V --- HDFS
  V --- CSI
  V --- EV
```

Pick a surface per workload:

| Workload | Surface |
| --- | --- |
| Anything that expects a POSIX filesystem | filesystem mount |
| Any S3 SDK or tool | S3 gateway. Minimum part size 8 MiB on every part except the last, listings capped at 1000 keys per page. Path-style addressing is the safe default |
| Stock Hadoop tooling, Spark, Hive, Trino, distcp, Flink | WebHDFS gateway, or the `hadoop-mountos` jar with the `mountos://` scheme |
| Pods that need a PersistentVolume | CSI driver `csi.mountos.io` |
| A service that must react to changes without walking the tree | change-event feed |

Details, flags, and SDK configuration are in https://mountos.io/skills/integrate.md and
https://mountos.io/skills/s3.md.


---

<a id="reference-clouds"></a>

## Cloud coverage, and how to extrapolate safely

The `mountos-io/deployment` package supports `aws`, `gcp`, and `azure` behind the same make
targets and the same bootstrap scripts. The **confidence** in each is not the same. Say so
to the operator before an unattended apply.

### What was run

| Cloud | Level | What that means |
| --- | --- | --- |
| AWS | An earlier version ran in a real account | It covered region nodes, block storage, and a mount from outside the network. The current version is checked locally only. Verify it, and the hub layout that you use. |
| GCP | Templates provided | Verify them in your own project before production use. |
| Azure | Templates provided | Verify them in your own subscription before production use. |

The service-side root causes behind the pitfalls list are in shared code, so they apply to
every cloud. The GCP and Azure trees carry the same fixes as the AWS tree. Verify each one in your own
deployment.

### Checklist when you apply on GCP or Azure

Work through this before and during the first real apply. Each item is a place where the
provider differs enough that a correct AWS pattern can still fail.

1. **Instance metadata does not always carry the public address.** The private one is
   reliable everywhere. The public one is not. On **Azure** the instance-metadata field for
   a VM's own public IPv4 only ever served Basic-SKU addresses, and Basic SKU reached end of
   life in September 2025, so on any current deployment it is empty. The Load Balancer
   Metadata API does report an instance's own address, but returns 404 for a VM that is not
   behind a standard load balancer. A machine with a static public IP and no load balancer
   therefore has no metadata path to its own public address at all.

   Do not paper over this with a retry loop; it will time out on every boot forever. Supply
   the public address instead, through the variable that sets **only** the public role, so
   the private one is still auto-detected. Where the address is known when you provision
   (a static IP attached to the interface) template it in. Where it is allocated per
   instance from a pool, the instance has to ask the cloud's own API for it, using an
   instance identity rather than a stored credential.

   Whatever path you use, a missing value must cause a hard exit rather than an empty
   variable that flows onward into registration.
2. **Address attachment timing.** A static or reserved public address may attach slightly
   after the machine boots. A startup script that reads the address immediately can capture
   an ephemeral one. Poll until the expected address appears, and fail hard on timeout.
3. **Firewall model.** The rule that allows region service to region service on the peer RPC
   port must actually match. On GCP that means source and target tags or service accounts,
   not a source range. On Azure it means a network security group rule whose priority does
   not collide with an existing rule in the same group. Verify the chosen priority is free.
4. **Managed database password.** On AWS, Terraform does not keep the password of a
   provisioned database. On GCP and Azure the master password **is** a Terraform value and is
   present in state. A database that you bring avoids this, and is the recommended production
   path on every cloud.
5. **Certificates.** Azure has no zero-touch DNS-validated managed certificate equivalent. The
   operator supplies the gateway certificate (`hub_certificate_secret_id`). The hub nodes use a
   certificate of a private CA: `make hub-cert` makes it, and `hub_backend_ca_pem` gives the CA
   to the gateway. See [Hub server certificate](https://github.com/mountos-io/deployment#hub-server-certificate-azure).
6. **Secret name prefix.** If a resource prefix is in use, both the infrastructure and the
   service must agree on it. The service reads its secrets by name, so a prefix set on one
   side only produces a service that starts and then fails on missing configuration. This is
   invisible when the prefix is empty, because both sides then agree on the bare name.
7. **Instance group repair.** An auto-repairing instance group or scale set turns a service that cannot
   start into an endless recreate loop. A schema install that fails stops the service start, so
   read [pitfalls.md](#reference-pitfalls) item 2.
8. **One package per installer invocation.** The installer behaviour in
   [pitfalls.md](#reference-pitfalls) item 4 is provider-independent. Check every startup script.
9. **Port assignments for co-located services.** Item 3 is provider-independent as well.
   Check that the co-located service has its own HTTP port and an explicitly pinned RPC
   port, and that the firewall rule references the same RPC port.
10. **Test the mount from outside.** The address-routing limitation behind item 1 exists on
    GCP and Azure as well. A client inside the deployment network is not a valid test.

### Azure node access

Port 22 is closed. To run a command that has no secrets, use `az vmss run-command invoke`
(hub and data nodes) or `az vm run-command invoke` (block storage members). For SSH, set
`bastion_subnet_cidr` to the range of your `AzureBastionSubnet` and apply. The default is
empty. The package does not create a Bastion host, and `clouds/azure/blockserv-only` has no
such variable. This is not tested in a cloud. See [Azure node access](https://github.com/mountos-io/deployment#azure-node-access).

### If you are the first to run a cloud for real

Tell the operator plainly that they are the first, agree a small non-production environment
for the first attempt, and keep a record of what failed and why. That record is worth more
than the deployment. Feed it back to https://mountos.io/contact so the next operator does
not repeat it.


---

<a id="reference-pitfalls"></a>

## Failure modes that present as success

Every item here was found by deploying, not by review. They share one property: the system
reports healthy while it is functionally broken, so you lose hours unless you know them
first. The root causes are in shared service code, so they apply to every cloud even though
most were first hit on AWS.

The live copy of this list is in https://mountos.io/skills/deploy.md, under "Known traps".
If the two disagree, the live copy wins.

### 1. Never set an explicit advertised address on a host that has both a public and a private address

Supplying an explicit advertised address forces explicit-address mode, which mirrors that
**one** address into **both** the public and the private role. Pin it to a public address
and every peer, including the replication peers, tries to reach that public address from
inside your own network. Most clouds do not route an instance's public address back to a
machine in the same virtual network. The failure is a silent timeout, not an error that names the cause, and the
private-address machinery looks broken when it is not.

Leave it unset so the service auto-detects the public and the private address separately
from instance metadata. The one exception is a host whose only reachable address is private,
where pinning the private address is correct.

When only the **public** half needs supplying, and that is the normal case on Azure because
its metadata does not report a VM's own public IP, use the variable that sets the public role
alone. The private address then still comes from metadata and the two roles stay distinct.
Reaching for the both-roles variable there reintroduces exactly the failure above.

Symptom: peers time out with no error text that names addressing. A dial to the same port on
the private address connects instantly.

### 2. `<svc> db install` is not idempotent

It exits non-zero with "already installed" once the schema exists. That happens on a
restart, on a replacement instance, and on the second node that shares the database. If each
non-zero exit stops the start, the service is blocked after the first successful install.

Accept only the "already installed" answer as success. Retry a different error a limited
number of times, then stop the start and keep the log. Do not prefix the `ExecStartPre=` line
with `-`, because that hides each error. The boot scripts of the deployment package do this.
They never run `db migrate`. It affects mountos.hub against the admin database and
mountos.meta against the region database, and it appears only on the **second** start.

### 3. Co-located mountos.gc and mountos.meta collide on one port

They share one environment file and neither sets the HTTP port, so both bind the same
health and metrics port. Whichever loses crash-loops, invisibly, while the node still
reports healthy.

Give mountos.gc its own HTTP port **and** pin its RPC port explicitly. The RPC port derives from
the HTTP port, so moving the HTTP port alone silently moves the RPC port out from under your
firewall rules. Keep the two values well apart so later services have room.

**Deliver those overrides as a second environment file, not as systemd `Environment=` lines.**
`systemd.exec` specifies that `EnvironmentFile=` settings override `Environment=` settings
regardless of the order the lines appear in the unit. So an `Environment=` override of any key
the shared file also sets is silently discarded, and you get the shared value with no error.
Later `EnvironmentFile=` entries **do** override earlier ones, so the working pattern is a
per-service file listed after the shared one. An `Environment=` line appears to work only
while the key is absent from the shared file, which makes this fail later, when someone adds
that key.

Symptom: a node lists as healthy, but the co-located service never appears in the node list,
and its restart counter climbs steadily. For the silent-override case there is no symptom at
all; check the value the process actually received.

### 4. The installer honors only the last package flag

Passing two package flags in one invocation installs only the second one, with no error. Use
one invocation per package.

Symptom: a missing binary and a service that cannot start, with a message that points at the
service rather than at the install.

### 5. Open the peer RPC port, not only the replication port

The replication data plane is one port, but a joining node dials an existing peer's RPC port
to ask for admission. Allow region service to region service on **both**.

With only the replication port open, every other node loops on "no peer accepted join
request" while the cluster never actually forms. You get a single-node quorum that reports
healthy per node while the cluster has no real fault tolerance.

### 6. Client-facing ports are internet-facing by design

Client discovery, the client mount path, the client byte plane, and the admin dashboard must
be reachable from arbitrary networks. Access control is at the **application** layer:
encrypted transport plus per-volume access keys on the data path, a signed JWT on the Admin
API, token auth on the dashboard. A source-address allowlist adds nothing there and breaks
real clients.

If you do pin an allowlist to an operator's own address, note that a dynamic or residential
address rotation locks the entire environment out, and because cloud firewall rules drop rather
than reject, every request simply hangs with no error. Narrow it only for a genuinely
private deployment behind a VPN or a fixed range.

### 7. A cold fleet takes minutes to reach quorum, and that is usually normal

Records for terminated nodes linger, and deactivation can lag many hours. A fresh node waits
for those phantom peers to age out of the participant set before it bootstraps.

Measured on a three-node region: nodes healthy in about 90 seconds, full quorum at about six
minutes. The difference is staleness timeouts, not a fault.

Do **not** conclude "deadlock" and start deleting node records. Wait at least ten minutes
before you diagnose. The log lines during that window look identical to the genuine failure
in item 5. The difference is whether the peer RPC port is actually reachable, which you can
test directly.

### 8. Changing instance configuration needs replacement, not restart

Startup scripts run once, at first boot. Editing that configuration on a running instance updates
the stored attribute and changes nothing on the machine, and a stop and start does not re-run
it either. Force a replacement, or roll the instance group or scale set.

The converse matters too: a stop and start **preserves** the private address. When another
service has that address in its configuration, an in-place binary upgrade is safer than
replacing the node.

### 9. Connection pools are sized per service, and the floor dominates on small nodes

Each service holds its own pool. A three-node region with co-located mountos.gc is six pools,
plus the hub's. The default is derived per CPU but floored, so a small two-CPU node takes the
same pool as a much larger one.

Count total demand against the database's own connection limit, which is itself derived from
the database instance size, before you assume it fits. Override per service if you need to.
Do **not** pin a single-primary number on a distributed engine, which wants more connections,
not fewer.

When two services share an environment file, a per-service pool override has to reach the
process through a later `EnvironmentFile=`, for the reason in item 3. Assert the value the
process actually holds rather than the value you configured.

### 10. Verify the fix, not the deploy

Several of these produce a healthy-looking service that is functionally broken: a single-node
"quorum", a crash-looping co-located service, an addressing feature silently using the wrong
address family. After any addressing, clustering, or port change, assert the specific
invariant. See [verification.md](#reference-verification).

### 11. Test the mount from outside the deployment network

Discovery hands the client the cluster's client-facing address. A test client placed inside
the deployment's own network hits the same address-routing limitation as item 1, so it can
fail for a reason unrelated to whether the deployment is correct, or pass only because an
internal-preference setting routed it a way no real user takes.

Put the test client somewhere genuinely external. A small instance in a different network in
the same account is enough.

### 12. Do not pass secrets through a remote-command API

Parameters to a cloud provider's run-command service are recorded in that provider's audit
log. Use an interactive session, and have the operator place credentials themselves.

### 13. A minimal image can have no `tcp_bbr` module

Some minimal and custom images do not include the `tcp_bbr` kernel module. The host then
keeps `cubic`, and mountos.block still starts and serves. Nothing fails, but a client far from
the region gets much less throughput.

Symptom: `sysctl net.ipv4.tcp_available_congestion_control` does not list `bbr`, and the
startup log has `WARN: tcp_bbr unavailable; TCP congestion control stays cubic`. Use an image
that includes the module, or install the kernel modules package for the running kernel. See
the host network tuning section in [runbook.md](#reference-runbook).

### 14. The kernel default lowers the send rate after each idle period

Clients keep connections open and use them again. With the kernel default
`net.ipv4.tcp_slow_start_after_idle = 1`, a connection that was idle for a short time starts
again at a low send rate. On a long-distance link, each transfer after a pause then starts
slowly. Set it to `0` on block storage hosts and on Linux clients.

Symptom: short bursts after a pause are slow, but a long, continuous copy is fast.

### 15. A non-root container cannot select `bbr` by itself

The mountos.block container runs as a non-root user. A non-root process can select `bbr` only
when `bbr` is in the host's `net.ipv4.tcp_allowed_congestion_control` list. You cannot set
that list from inside the container. The host must set it, together with the rest of the
tuning file.

Symptom: the host shows `bbr` as available, but the "Congestion Control" row of the node in
the admin dashboard shows a different value. See [verification.md](#reference-verification).


---

<a id="reference-runbook"></a>

## Bring-up runbook

The ordered path from nothing to a mounted volume. Read
https://mountos.io/skills/deploy.md, https://mountos.io/skills/provision.md, and
https://mountos.io/skills/volumes.md alongside this. Those documents are generated from the
current source and are authoritative for flags, variable names, and defaults. This file is
the sequence, the hand-off points, and the decisions that are easy to get wrong.

### Before you start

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

### Stage 1: cloud substrate and hub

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
## fill answers.env, backend.tf, and terraform.tfvars in clouds/<cloud>/terraform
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
  A database that you bring avoids this on every cloud. See [clouds.md](#reference-clouds), item 4.
- **AWS, a deployment that an older copy of the package made:** the first apply changes the
  password of the provisioned databases. Follow
  [AWS database password change](https://github.com/mountos-io/deployment#aws-database-password-change) before you apply.

**Assertion:** `make verify` is green. The hub answers `https://<hub_domain>/api/v1/*`,
rejects an unauthenticated call, and accepts a signed admin call.

### Stage 2: tenant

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

### Stage 3: region

Create the region on the hub. This auto-creates its default metadata cluster, named `uno`.

Read back the metadata cluster id. It is a UUID and you need it for stage 4.

**Assertion:** the region reads back, and you hold its metadata cluster UUID.

Metadata cluster `uno` is **not** ready yet. It becomes ready when the first
metadata-cluster-scoped service registers into it. That happens in stage 4.

### Stage 4: region services

Seed the region secret store first. Then give Terraform the metadata cluster id, the
mountos.meta count, the arena size, and the region database and secret-store choices:

```
make region-bootstrap   # seeds the region store, exchanges service verifiers both ways
## set region_cluster_id and dataserv_count in terraform.tfvars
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
  port and its own RPC port. See [pitfalls.md](#reference-pitfalls), item 3.

**Assertion:** metadata cluster `uno` reports ready, the node list shows every mountos.meta and mountos.gc
node healthy at the expected version, and all mountos.meta nodes are joined in one cluster. A node that formed a cluster alone,
while the others loop on a join error, is a real failure. See [verification.md](#reference-verification).

### Stage 5: storage and volume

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

### Stage 6: mount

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

### Host network tuning (block storage nodes)

Clients connect to a region from anywhere, so many clients are far from it. With the
kernel's default TCP settings, a client far from the region gets low throughput. The
provided Terraform writes this file on every mountos.block host before mountos.block starts:

```
## /etc/sysctl.d/90-mountos-net.conf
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
`WARN:` line to the startup log. See [pitfalls.md](#reference-pitfalls), item 13.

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
   [pitfalls.md](#reference-pitfalls), item 13.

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

### Day 2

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


---

<a id="reference-verification"></a>

## Verification: what "done" means at each stage

A command exiting zero is not an assertion. Several mountOS failure modes leave a service
reporting healthy while it is functionally broken, so each stage below names the specific
invariant and the check that proves it.

Run these against the operator's deployment with their own credentials. Do not print secrets
in the process of checking.

### Hub is up

**Invariant:** the Admin API answers, enforces auth, and reaches its database.

- An unauthenticated call to `/api/v1/*` is rejected. A 401 here is a pass, not a failure.
- A signed admin call returns data.
- The service log shows the database connection verified and the secret store initialised
  with the expected provider.
- The hub's own reserved region and metadata cluster appear as self-registered.

Failure to watch for: the service starts, then fails to read its secrets and exits on
missing configuration. If a resource prefix is in use, the secret names the service reads
must carry the same prefix that the infrastructure created.

### Region services are up

**Invariant:** every node registered, and the metadata cluster has a real quorum.

- The metadata cluster reports ready.
- The node list shows every mountos.meta node **and** every mountos.gc node, healthy, at the version
  you expect. A missing mountos.gc is the port collision in [pitfalls.md](#reference-pitfalls) item 3.
- All mountos.meta nodes are joined in one cluster. A node that formed a cluster alone, while
  the others loop on a join error, is a single-node metadata cluster pretending to be a quorum.
  Run `sudo /usr/local/bin/mountos.meta raft` on each data node. Each node must show the same
  `Coordinator` and all data nodes under `Nodes`.
- The advertised addresses are **two distinct addresses** per node, one public and one
  private, and the peer address used for replication is the private one. One address in
  both roles is [pitfalls.md](#reference-pitfalls) item 1.
- Restart counters are flat. A steadily climbing counter on a healthy-looking node is a
  crash loop.
- The arena size in the service's own startup log matches what you configured. Do not trust
  the configured value alone.

Give a cold fleet at least ten minutes before you diagnose a join problem. See
[pitfalls.md](#reference-pitfalls) item 7.

### Volume is usable

**Invariant:** the volume reads back with the region, metadata cluster, and storage you
intended, and a key pair was issued.

- Read the volume back by id and check its region, metadata cluster, and storage.
- The generate call returned a key pair. Note whether it reported evicted keys; if it did,
  anything caching an older pair for that user must be updated.

### Mount works

**Invariant:** data written through the mount is real data in the backing store.

- Mount from a machine **outside** the deployment network.
- Write a file, read it back, and compare the content, not only the size.
- Run `mountos sync <mount-path>`, then confirm the object appears in the backing store. By
  default, close can return before the upload is complete.
- Unmount and remount, then read the same file again. This catches state that only existed
  in the client's cache.

A successful mount command alone proves discovery and auth, not the data path.

### Block storage network tuning

**Invariant:** every mountos.block host has the network tuning from the host network tuning
section in [runbook.md](#reference-runbook).

- Open each mountos.block node in the admin dashboard. The node detail shows these rows:

  | Row | Metadata key | Value |
  | --- | --- | --- |
  | Network Tuned | `net_tuned` | "Yes" when the host meets the target, "Below target" when it does not |
  | Congestion Control | `net_cc` | The TCP congestion control that block data connections use, for example `bbr` |
  | Queue Discipline | `net_qdisc` | The default queueing discipline, for example `fq`. A node in a container with its own network (for example a bridge network) does not show this row |
  | Receive Buffer Max | `net_rmem_max` | The third value of `net.ipv4.tcp_rmem` (bytes in the metadata). The dashboard shows it in binary units, for example "64 MB" for 67108864 |
  | Send Buffer Max | `net_wmem_max` | The third value of `net.ipv4.tcp_wmem` (bytes in the metadata). The dashboard shows it in binary units, for example "64 MB" for 67108864 |

  When the node cannot read a value, the node detail does not show that row. The node
  compares only the values that it can read with the target.

  - When one of these values is below the target, "Network Tuned" shows "Below target",
    and the node raises the alert.
  - When all of these values meet the target, but the node cannot read one of the target
    values, "Network Tuned" shows "Not reported". The node does not raise the alert, and it
    clears the alert of an earlier start.
  - When the node can read no value, "Network Tuned" is the only network tuning row in the
    node detail, and it shows "Not reported".
  - When the congestion control is the cause of "Below target", the node detail also shows
    the system default congestion control ("System Default"). In that case, when a
    per-process override is set, the node detail also shows that override ("Per-Socket
    Override").

- The target is 33554432 bytes (32 MiB) or more for both buffer maximums, and the `bbr`
  congestion control. The provided tuning file sets 67108864.
- "Network Tuned" must show "Yes" on every node. A node below target raises a health alert
  titled "Host network tuning below target". The alert message shows the current values and
  the target values. It shows the congestion control of the block data connections and the
  system default as two values. When a per-process override sets the congestion control, the
  message names that override as the source of the value. At startup, the node also writes
  `host network tuning below target` to its log. A second health alert reports UDP socket buffer limits below target. Its text gives
  the values to set.
- A client session shows a "Network Tuning" section in the admin dashboard. It shows the
  client host's settings. Use it when one client is slow and the others are not. On
  Windows, the section shows "not supported". On other systems, the client uses the same
  rule as the node. A value that the client can read and that is below the target shows the
  client as below target. A missing value, with all other values at the target, shows "not
  reported". On Linux, the section shows the congestion control in one row.

### After any addressing, clustering, or port change

Re-assert the specific thing you changed. Concretely:

| You changed | Assert |
| --- | --- |
| An advertised address | Two distinct addresses discovered per node, and replication using the private one |
| A firewall rule | The specific port is reachable between the specific pair of hosts, tested directly |
| A service port | The service is listening on the new port **and** its derived RPC port is where the firewall expects it |
| The node count | Every node joined to the same cluster, not just every node healthy |
| A binary version | The running version reported by the service itself, on every node, not the version you installed |
| A database pool setting | Total connections across every service against the database's own limit |
| Host network tuning | "Network Tuned" is "Yes" on every mountos.block node (metadata `net_tuned` = `true`), and no "Host network tuning below target" alert is open |

### Before you report a stage complete

Ask yourself which of these is true:

- I checked the thing that was broken, not a general health endpoint.
- I checked it on every node, not on the first one.
- I checked it after the change had time to take effect, and I know how long that is.
- If the check passed for a reason other than my fix, I would be able to tell.

If you cannot answer the last one, the check is too weak.
