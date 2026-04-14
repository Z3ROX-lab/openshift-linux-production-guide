# Debug IO / Disque — Linux & OpenShift

---

## 📐 Architecture IO sur OpenShift

```
┌─────────────────────────────────────────────────────────────────┐
│                        WORKER NODE (RHCOS)                      │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   Storage Stack                          │  │
│  │                                                          │  │
│  │  Pod A ──► PVC ──► StorageClass ──► CSI Driver          │  │
│  │  Pod B ──► PVC ──► Rook/Ceph ──► OSD (disque physique)  │  │
│  │  etcd   ──► /var/lib/etcd ──► SSD local (CRITIQUE)      │  │
│  │                                                          │  │
│  │  ┌────────────────────────────────────────────────────┐ │  │
│  │  │  Block Device Layer                               │ │  │
│  │  │  /dev/sda → IO Scheduler → Page Cache → Process  │ │  │
│  │  │                                                   │ │  │
│  │  │  iowait = CPU en attente IO → goulot disque       │ │  │
│  │  └────────────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  node_exporter → node_disk_* → Prometheus → Grafana      │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### etcd IO — critique pour OpenShift

```
┌─────────────────────────────────────────────────────┐
│                   etcd IO Flow                      │
│                                                     │
│  API Server ──► etcd WAL (Write-Ahead Log)          │
│                      │                             │
│                      ▼                             │
│               SSD local (obligatoire)              │
│                      │                             │
│                      ▼                             │
│         fsync() → attente confirmation disque      │
│                      │                             │
│        wal_fsync_duration > 10ms = PROBLÈME IO     │
│        wal_fsync_duration > 100ms = CLUSTER DÉGRADÉ│
│                      │                             │
│                      ▼                             │
│  etcd disk full → WAL bloque → cluster KO          │
│  → etcdctl defrag --cluster                        │
│  → etcdctl alarm disarm                            │
└─────────────────────────────────────────────────────┘
```

---

## 📊 Tableau récap — Linux vs OpenShift

| Concept | Commande Linux | Équivalent OpenShift | Operator concerné |
|---------|---------------|---------------------|-------------------|
| IO wait CPU | `iostat -xz 1` (colonne `%iowait`) | `rate(node_cpu_seconds_total{mode="iowait"}[5m])` | node_exporter |
| IO par device | `iostat -xz 1` | Grafana → Node Exporter → Disk | node_exporter |
| IO par process | `iotop` | `oc exec` → `iotop` dans pod | — |
| Espace disque | `df -h` | `node_filesystem_avail_bytes` | node_exporter |
| Latence IO (await) | `iostat -x` colonne `await` | `rate(node_disk_io_time_seconds_total[5m])` | node_exporter |
| Fichiers ouverts | `lsof` | `oc exec` → `lsof` dans pod | — |
| etcd santé | N/A | `etcdctl endpoint status` | etcd Operator |
| etcd latence WAL | N/A | `etcd_disk_wal_fsync_duration_seconds` | etcd Operator |
| etcd defrag | N/A | `etcdctl defrag --cluster` | — |
| PVC usage | N/A | `oc get pvc -A` | CSI Driver |

---

## 🔧 Commandes Linux — Debug IO

### Vue globale IO
```bash
# IO par device — colonnes clés :
# await = latence moyenne (ms) → < 10ms = ok, > 100ms = problème
# %iowait = CPU en attente IO → > 20% = goulot disque
# %util = device saturé → > 80% = critique
iostat -xz 1 5

# IO par process temps réel
iotop
iotop -o  # seulement les process avec IO actif

# Vue combinée CPU/IO/réseau
dstat

# Espace disque
df -h
du -sh /* 2>/dev/null | sort -rh | head -20

# Fichiers les plus gros
find / -type f -size +100M 2>/dev/null | sort -k5 -rn

# Fichiers ouverts par process
lsof -p <pid>
lsof | grep deleted  # fichiers supprimés mais encore ouverts (libère pas l'espace !)
```

### Identifier goulot IO
```bash
# Dirty pages — données RAM pas encore écrites sur disque
cat /proc/meminfo | grep Dirty
# Dirty: > 1GB = IO en retard

# IO scheduler (important pour SSD vs HDD)
cat /sys/block/sda/queue/scheduler
# SSD → none ou mq-deadline
# HDD → bfq

# Latence IO en temps réel
iostat -xz 1 | grep -v "^$\|^avg"
# → await > 10ms pour etcd = CRITIQUE
```

---

## 🔧 Commandes OpenShift — Debug IO

### etcd — cas critique
```bash
# Santé etcd cluster
etcdctl endpoint status --cluster -w table
# → DB SIZE : si > 8GB → défragmenter
# → LEADER : doit avoir un seul leader

# Health check
etcdctl endpoint health --cluster

# Latence IO etcd
etcdctl check perf
# → wal_fsync_duration doit être < 10ms

# etcd disk full → RÉSOLUTION
etcdctl defrag --cluster           # défragmente toutes les instances
etcdctl alarm list                 # voir alarmes actives (NOSPACE)
etcdctl alarm disarm               # désarme l'alarme NOSPACE

# Backup etcd (MCO/PRA)
etcdctl snapshot save /backup/etcd-$(date +%Y%m%d).db

# Restore etcd
etcdctl snapshot restore /backup/etcd-20240315.db \
  --data-dir=/var/lib/etcd-restored
```

### PVC / Storage
```bash
# Status PVCs
oc get pvc -A
oc get pvc -A | grep -v Bound  # PVCs non-attachés

# Espace utilisé dans un PVC (via exec dans le pod)
oc exec -it <pod> -- df -h /data

# Events storage
oc get events -A | grep -i "pvc\|volume\|disk"

# StorageClass disponibles
oc get storageclass

# Rook/Ceph health (si présent)
oc exec -n rook-ceph rook-ceph-tools -- ceph status
oc exec -n rook-ceph rook-ceph-tools -- ceph df
```

### Espace disque nodes
```bash
# Via oc debug
oc debug node/<node>
chroot /host
df -h
# → /var/lib/etcd → doit avoir > 20% libre
# → /var/lib/containers → images CRI-O

# Nettoyer images CRI-O inutilisées
crictl rmi --prune
```

---

## 📈 PromQL — Debug IO via Prometheus

```promql
# iowait CPU par node (%)
rate(node_cpu_seconds_total{mode="iowait"}[5m]) * 100

# IOPS en lecture par device
rate(node_disk_reads_completed_total[5m])

# IOPS en écriture par device
rate(node_disk_writes_completed_total[5m])

# Latence IO par device (ms)
rate(node_disk_read_time_seconds_total[5m]) /
rate(node_disk_reads_completed_total[5m]) * 1000

# Espace disque disponible (%) — alerte à 85%
(node_filesystem_avail_bytes{mountpoint="/"} /
node_filesystem_size_bytes{mountpoint="/"}) * 100

# etcd WAL fsync latency P99 (CRITIQUE)
histogram_quantile(0.99,
  rate(etcd_disk_wal_fsync_duration_seconds_bucket[5m]))
# Seuil critique : > 10ms

# etcd DB size
etcd_mvcc_db_total_size_in_bytes / 1024 / 1024 / 1024
# Seuil : > 6GB → défragmenter

# Disk pressure sur nodes
kube_node_status_condition{condition="DiskPressure", status="true"}
```

---

## 🚨 Scénarios incidents IO — Diagnostic

### Scénario 1 : etcd disk full (cas réel Nokia)
```
Symptôme : API Server lent / timeout / AlertManager → etcdHighFsyncDurations
                    ↓
etcdctl endpoint status → DB SIZE proche de 8GB
                    ↓
etcdctl alarm list → NOSPACE actif
                    ↓
etcdctl defrag --cluster   (peut prendre 1-2 min par membre)
                    ↓
etcdctl alarm disarm
                    ↓
Vérifier : etcdctl endpoint status → DB SIZE réduit
                    ↓
Prévention : PrometheusRule alerte à 6GB
```

### Scénario 2 : Node DiskPressure
```
Symptôme : oc get nodes → node en DiskPressure
           Pods évincés du node
                    ↓
oc debug node → df -h → quel filesystem plein ?
                    ↓
/var/lib/containers plein → images CRI-O non nettoyées
→ crictl rmi --prune
                    ↓
/var/log plein → logs applicatifs non rotés
→ vérifier logrotate / ClusterLogForwarder
```

### Scénario 3 : PVC non-bound
```
Symptôme : pod en Pending → oc describe pod → "waiting for PVC"
                    ↓
oc get pvc → STATUS: Pending
                    ↓
oc describe pvc → Events : StorageClass introuvable / CSI driver KO
                    ↓
oc get storageclass → vérifier StorageClass existe
oc get pods -n rook-ceph → vérifier Ceph healthy
```

---

## 🔗 Operators concernés

```
┌─────────────────────────────────────────────────────┐
│             IO Management sur OpenShift             │
│                                                     │
│  etcd Operator                                      │
│  └── gère etcd HA (3 membres)                      │
│      → backup automatique                          │
│      → monitoring WAL fsync latency                │
│                                                     │
│  Rook/Ceph Operator (si présent)                    │
│  └── CephCluster → OSDs → StorageClass ceph-block  │
│      → PVC ReadWriteOnce                           │
│      → réplication x3                              │
│                                                     │
│  CSI Drivers                                        │
│  └── aws-ebs-csi / azure-disk-csi / ceph-csi       │
│      → provisionnement dynamique PVC               │
│                                                     │
│  Prometheus Operator                                │
│  └── node_exporter → métriques disque              │
│      → PrometheusRule → alerte DiskPressure        │
│      → PrometheusRule → alerte etcd DB size        │
└─────────────────────────────────────────────────────┘
```

---

## 💡 Tips

- Pour etcd : `wal_fsync_duration P99 > 10ms` = problème IO — SSD obligatoire, jamais de HDD pour etcd
- Créer une PrometheusRule alertant à **6GB** de DB size etcd pour déclencher le defrag avant d'atteindre la limite 8GB
- Les fichiers supprimés mais encore ouverts (`lsof | grep deleted`) ne libèrent pas l'espace disque — redémarrer le process concerné
- Sur RHCOS, nettoyer les images CRI-O inutilisées avec `crictl rmi --prune` si `/var/lib/containers` est plein