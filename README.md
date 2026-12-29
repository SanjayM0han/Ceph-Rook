# Rook-Ceph Deployment & Operations Guide

Production-ready deployment and lifecycle management guide for Rook-Ceph in Kubernetes / Harvester environments.

---

## ✅ Tested Environment

- Rook v1.15 / v1.16  
- Ceph Reef (v18.2.x)  
- Ceph Squid (v19.2.x)  
- Kubernetes (RKE2 / Harvester)

---

# 📌 Table of Contents

- [Deployment Steps](#deployment-steps)
- [Storage Pools and StorageClasses](#storage-pools-and-storageclasses)
- [Troubleshooting](#troubleshooting)
- [OSD Replacement Procedure](#osd-replacement-procedure)
- [Manual OSD with Separate DB/WAL](#manual-osd-with-separate-dbwal)
- [Recovery Tuning](#recovery-tuning)
- [Snapshot Scheduling](#snapshot-scheduling)
- [Maintenance Commands](#maintenance-commands)
- [Best Practices](#best-practices)

---

# Deployment Steps

---

## 1️⃣ Choose a Rook Release

Pick the Rook tag that ships the Ceph version you want:

| Ceph version | Rook tag  |
|--------------|-----------|
| v18.2.4      | `v1.15.9` |
| v19.2.2      | `v1.16.9` |

The default image is set in `deploy/examples/cluster.yaml` under `cephVersion.image`.

---

## 2️⃣ Clone Rook Repository

```bash
ROOK_VERSION=v1.16.9

git clone --single-branch --depth=1 --branch "$ROOK_VERSION" https://github.com/rook/rook.git
cd rook
```

Use a release tag, not `master`, so the CRDs, operator and examples all match.

---

## 3️⃣ Enable Discovery Daemon

```bash
cd deploy/examples

sed -i 's/ROOK_ENABLE_DISCOVERY_DAEMON: "false"/ROOK_ENABLE_DISCOVERY_DAEMON: "true"/' operator.yaml

grep ROOK_ENABLE_DISCOVERY_DAEMON operator.yaml
```

---

## 4️⃣ Annotate Nodes for MON IPs

```bash
kubectl annotate node node1 network.rook.io/mon-ip=192.168.1.2 --overwrite
```

---

## 5️⃣ Label Storage Nodes

```bash
kubectl label node node1 role=storage-node
kubectl label node node1 ceph-role=monitor

kubectl label node node1 ceph-monitor=true
kubectl label node node1 ceph-manager=true
```

Check labels:

```bash
kubectl get node node1 --show-labels
```

---

## 6️⃣ Deploy Rook-Ceph

```bash
kubectl apply -f crds.yaml -f common.yaml -f operator.yaml
kubectl apply -f cluster.yaml
```

⚠️ Before applying `cluster.yaml`, verify:
- Failure domain
- Device selection
- Network configuration
- Resource limits

---

## 7️⃣ Create Toolbox Pod

```bash
kubectl create -f toolbox.yaml
kubectl -n rook-ceph exec -it deploy/rook-ceph-tools -- bash
```

---

## 8️⃣ Retrieve Dashboard Credentials

Get password:

```bash
kubectl -n rook-ceph get secret rook-ceph-dashboard-password \
-o jsonpath="{['data']['password']}" | base64 --decode && echo
```

Get service details:

```bash
kubectl get svc -n rook-ceph
```

Access:

```
https://<NODE-IP>:<NODEPORT>
```

---

# Storage Pools and StorageClasses

Run these from `rook/deploy/examples`. Review the pool and StorageClass names before applying.

Block storage (creates the pool and the `rook-ceph-block` StorageClass). Apply **one** of these, because both use the same StorageClass name:

```bash
# Replicated
kubectl apply -f csi/rbd/storageclass.yaml

# Erasure coded
kubectl apply -f csi/rbd/storageclass-ec.yaml
```

CephFS (creates the filesystem, then the `rook-cephfs` StorageClass). Again, choose one pair:

```bash
# Replicated
kubectl apply -f filesystem.yaml
kubectl apply -f csi/cephfs/storageclass.yaml

# Erasure coded
kubectl apply -f filesystem-ec.yaml
kubectl apply -f csi/cephfs/storageclass-ec.yaml
```

Verify:

```bash
kubectl get sc
ceph osd pool ls
```

---

# Troubleshooting

---

## VM Not Starting (Finalizer Issue)

> Removing finalizers skips the normal cleanup. Check why the object is stuck first, and use this only as a last resort.

```bash
kubectl patch vmi <vm-name> -n <namespace> \
-p '{"metadata":{"finalizers":[]}}' --type=merge
```

Node finalizer:

```bash
kubectl patch node <node-name> \
-p '{"metadata":{"finalizers":[]}}' --type=merge
```

---

## Machines Stuck Deleting

```bash
kubectl -n fleet-local get machines.cluster.x-k8s.io
```

Remove finalizer:

```bash
kubectl -n fleet-local patch machines.cluster.x-k8s.io <machine-name> \
-p '{"metadata":{"finalizers":[]}}' --type=merge
```

---

## PG Unfound

```bash
ceph health detail
ceph pg dump
```

Investigate before force actions.

---

# OSD Replacement Procedure

---

## Step 1 — Scale Down Operator

```bash
kubectl -n rook-ceph scale deployment rook-ceph-operator --replicas=0
```

---

## Step 2 — Identify Failed OSD

```bash
ceph osd find osd.<ID>
ls -la /var/lib/rook/rook-ceph/*_<OSDfsid>
```

---

## Step 3 — Remove OSD

Mark it out and wait until Ceph confirms that no data depends on it:

```bash
ceph osd out osd.<ID>
ceph osd safe-to-destroy osd.<ID>
```

Stop the daemon by deleting its deployment. Ceph refuses to remove an OSD that is still up:

```bash
kubectl delete deployment -n rook-ceph rook-ceph-osd-<ID>
```

Remove the OSD from the cluster:

```bash
ceph osd crush remove osd.<ID>
ceph auth del osd.<ID>
ceph osd rm <ID>
```

---

## Step 4 — Prepare New Disk (LSI RAID)

Run MegaCLI container:

```bash
docker run --rm -ti --privileged kamermans/docker-megacli
```

Create RAID0:

```bash
MegaCli64 -CfgLdAdd -r0 [252:0] -a0
```

Clear foreign config if required:

```bash
MegaCli64 -CfgForeign -Clear -a0
```

---

## Step 5 — Verify Disk

Run `ceph-volume` in a Ceph container on the storage node. Use the same image version as your cluster:

```bash
docker run -it --rm --privileged \
  -v /dev:/dev \
  -v /run/udev:/run/udev \
  -v /etc/ceph:/etc/ceph \
  -v /var/lib/ceph:/var/lib/ceph \
  quay.io/ceph/ceph:v19.2.2 \
  ceph-volume inventory
```

Confirm that the new disk is listed as **available**. If it is missing or shows old metadata, zap it and run the inventory again:

```bash
docker run -it --rm --privileged \
  -v /dev:/dev \
  -v /run/udev:/run/udev \
  -v /etc/ceph:/etc/ceph \
  -v /var/lib/ceph:/var/lib/ceph \
  quay.io/ceph/ceph:v19.2.2 \
  ceph-volume lvm zap --destroy /dev/sdX
```

> ⚠️ `zap --destroy` erases the disk. Check the device name twice before replacing `/dev/sdX`.

---

## Step 6 — Scale Operator Up

```bash
kubectl -n rook-ceph scale deployment rook-ceph-operator --replicas=1
```

---

# Manual OSD with Separate DB/WAL

This method is used when:

- Replacing a failed OSD
- Using separate SSD for DB/WAL
- Manual LVM-based OSD creation
- Running in Rook-Ceph / Harvester environment

---

## ⚠ Important

Both LVs must be created **outside the container** before running `ceph-volume`.

---

## Step 1 — Create LVM for HDD (Data Device)

```bash
VGNAME=ceph-$(uuidgen)
LVNAME=osd-block-$(uuidgen)

pvcreate /dev/sdf
vgcreate $VGNAME /dev/sdf
lvcreate -l 100%FREE -n $LVNAME $VGNAME
```

---

## Step 2 — Create LV on SSD (DB Device)

If SSD VG already exists:

```bash
lvcreate -l 50%FREE -n osd-db-manual-01 ceph-a6791ca0-d67a-4d12-bcc3-db18b44f1fff
```

---

## Step 3 — Run Ceph Container on Harvester Node

```bash
docker run -it --rm --privileged \
  -v /dev:/dev \
  -v /run/udev:/run/udev \
  -v /var/lib/rook/rook-ceph:/var/lib/rook/rook-ceph \
  -v /var/lib/ceph:/var/lib/ceph \
  -v /var/lib/rook/rook-ceph/rook-ceph.config:/etc/ceph/ceph.conf:ro \
  -v /var/lib/rook/rook-ceph/client.admin.keyring:/etc/ceph/ceph.client.admin.keyring:ro \
  quay.io/ceph/ceph:v19.2.2
```

---

## Step 4 — Create Bootstrap Keyring (Inside Container)

```bash
set -e

mkdir -p /var/lib/ceph/bootstrap-osd

key=$(ceph -c /etc/ceph/ceph.conf \
           --name client.admin \
           --keyring /etc/ceph/ceph.client.admin.keyring \
           auth get-key client.bootstrap-osd)

printf "[client.bootstrap-osd]\n\tkey = %s\n" "$key" > /var/lib/ceph/bootstrap-osd/ceph.keyring

chmod 0400 /var/lib/ceph/bootstrap-osd/ceph.keyring

echo "Bootstrap keyring created"
```

---

## Step 5 — Prepare OSD (Explicit Data + DB LVs)

```bash
ceph-volume lvm prepare \
  --bluestore \
  --data /dev/<DATA-VG>/<DATA-LV> \
  --block.db /dev/<SSD-VG>/osd-db-manual-01
```

Example:

```bash
ceph-volume lvm prepare \
  --bluestore \
  --data /dev/ceph-518cfa35-956f-4dc4-ac4e-1f6056d7f2d7/osd-block-9304c5e1-f7c6-46b1-bebb-638c63d5754f \
  --block.db /dev/ceph-a6791ca0-d67a-4d12-bcc3-db18b44f1fff/osd-db-manual-01
```

After preparation, restart or scale operator back if needed.

---

# Recovery Tuning

By default, Ceph limits recovery and backfill to protect client I/O. To speed up recovery after replacing an OSD, enable the override and raise the limits:

```bash
ceph config set osd osd_mclock_override_recovery_settings true
ceph config set osd osd_recovery_max_active 3
ceph config set osd osd_max_backfills 16
```

Adjust the values for your disk type, network bandwidth and client workload.

Return to the defaults once the cluster is healthy:

```bash
ceph config rm osd osd_max_backfills
ceph config rm osd osd_recovery_max_active
ceph config rm osd osd_mclock_override_recovery_settings
```

Reference: https://docs.ceph.com/en/latest/rados/configuration/mclock-config-ref/#recovery-backfill-options

Check a pool's `min_size` before changing it:

```bash
ceph osd pool get <pool-name> min_size
ceph osd pool set <pool-name> min_size <value>
```

> For erasure-coded pools, keep `min_size` at `k+1` or higher. For example, use 9 for an 8+2 or 8+3 profile.

---

# Snapshot Scheduling

```bash
ceph fs snap-schedule add /volumes/csi/<volume> 1h --fs <fs-name>
ceph fs snap-schedule retention add /volumes/csi/<volume> 1w --fs <fs-name>
```

---

# Maintenance Commands

Cluster status:

```bash
watch ceph -s
```

OSD tree:

```bash
ceph osd tree
```

Drop MDS cache (also useful after deleting CephFS subvolumes):

```bash
ceph tell mds.* cache drop
```

Manual scrub:

```bash
ceph pg dump pgs_brief 2>/dev/null | awk '/^[0-9]+\.[0-9a-f]+/{print $1}' | xargs -I{} ceph pg scrub {}
```

Deep scrub (heavy on I/O, so run it outside peak hours):

```bash
ceph pg dump pgs_brief 2>/dev/null | awk '/^[0-9]+\.[0-9a-f]+/{print $1}' | xargs -P10 -I{} ceph pg deep-scrub {}
```

NIC debug:

```bash
dmesg -T | grep "NIC Link is Down"
```

---

# Best Practices

- Always verify device name before zapping
- Confirm LV paths before running `ceph-volume`
- Monitor `ceph -s` during recovery
- Avoid aggressive recovery tuning during production peak hours
- Ensure DB device is SSD/NVMe for optimal performance
- Always verify failure domains before deployment  
- Do not force-remove PGs without full investigation  
- Never zap disks without confirming OSD FSID  
- Monitor recovery during OSD replacement  
- Validate MTU consistency across nodes
