# Architecture and component interaction

Use this to explain the system, to size a deployment, and to decide where a new workload
attaches. The authoritative source is https://mountos.io/ai/topics/architecture.md and
https://mountos.io/ai/topics/components.md. Fetch those for the current detail. The
diagrams here are the shape you can draw for an operator without reading the full corpus.

Ports named below are the defaults. `APP_PORT` defaults to 6464, the replication port to
`APP_PORT+1`, and the peer RPC port to `APP_PORT+2`. `BLOCK_PORT` defaults to 9100 and peer
replication binds `BLOCK_PORT+1`. The hub's internal RPC port is set by the deployment
package. Confirm any port against https://mountos.io/skills/env.md before you put it in a
firewall rule.

## Topology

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
      DS["mountos.data x3<br/>metadata + client sessions"]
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
  metadata goes through mountos.data. This drives firewall and sizing decisions: the object
  store must be reachable from every client host, not only from the fleet, and mountos.data is
  not sized for user byte throughput. Block-backed volumes are the exception; their bytes go
  through mountos.block.
- A region owns exactly one database and one secret store. A metadata cluster owns neither.
  A metadata cluster is a load partition, not a tenant boundary.
- A volume lives in one region on exactly one storage. Its data does not cross a region
  boundary while it is being served.

## Control plane and data plane

```mermaid
flowchart LR
  subgraph CONTROL["Control plane"]
    ADMIN["operator app or admin dashboard"]
    API["mountos.hub Admin API<br/>ML-DSA-44-signed JWT"]
    ADMIN -->|"HTTPS"| API
  end

  subgraph DATA["Data plane"]
    C["mountos client"]
    D["mountos.data"]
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

## Bring-up sequence

```mermaid
sequenceDiagram
  autonumber
  participant OP as Operator
  participant TF as deployment package
  participant HUB as mountos.hub
  participant SDK as Admin SDK
  participant DS as mountos.data fleet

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

  OP->>TF: set metadata cluster id, make apply
  TF->>DS: boot mountos.data and mountos.gc
  OP->>TF: make region-bootstrap
  TF->>DS: seed region secrets, fan out service verifiers
  DS->>HUB: register over internal RPC
  HUB-->>OP: metadata cluster uno ready, nodes healthy

  OP->>SDK: create storage, volume, access key
  SDK-->>OP: apiKey and apiSecret, returned once
```

The two `make apply` calls are not a mistake. The first brings up the hub. The metadata
cluster id does not exist until the hub is running and the region is created, so the region
fleet can only be configured after that.

## Mount and I/O path

```mermaid
sequenceDiagram
  autonumber
  participant U as User process
  participant C as mountos client
  participant H as mountos.hub
  participant D as mountos.data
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
- The object bytes never traverse mountos.data. The client talks to the object store itself, so
  every client host needs reachability to that store, and mountos.data is sized for metadata
  rate rather than throughput.

## Replication inside a metadata cluster

mountos.data nodes in one metadata cluster replicate for fault tolerance. This is where most
first-deployment failures live.

```mermaid
flowchart LR
  N1["mountos.data A"] <-->|"replication, private address, APP_PORT+1"| N2["mountos.data B"]
  N2 <-->|"replication"| N3["mountos.data C"]
  N1 <-->|"replication"| N3
  N2 -.->|"JOIN handshake, peer RPC, APP_PORT+2"| N1
  N3 -.->|"JOIN handshake, peer RPC"| N1
```

The join handshake uses the **peer RPC port**, not the replication port. Open both between
region services. With only the replication port open, the cluster never actually forms:
nodes report healthy individually while every other node loops on a join error. See
[pitfalls.md](pitfalls.md).

## Access surfaces on one volume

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
