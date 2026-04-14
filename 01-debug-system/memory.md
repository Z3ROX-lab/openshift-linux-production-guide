# Debug Mémoire — Linux & OpenShift

---

## 📐 Architecture Mémoire sur OpenShift

```
┌─────────────────────────────────────────────────────────────────┐
│                        WORKER NODE (RHCOS)                      │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                  RAM Physique (ex: 64GB)                  │  │
│  │                                                          │  │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐         │  │
│  │  │  OS/Kernel │  │  HugePages │  │  Pod RAM   │         │  │
│  │  │  ~2-4 GB   │  │  (1GB/2MB) │  │  (limits)  │         │  │
│  │  └────────────┘  └────────────┘  └────────────┘         │  │
│  │                                                          │  │
│  │  MemAvailable = RAM utilisable par les pods              │  │
│  │  (PAS MemFree — le cache kernel est récupérable)         │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              cgroups → memory limits par pod             │  │
│  │                                                          │  │
│  │  Pod A: limit=8Gi → dépasse → OOM Killer → SIGKILL      │  │
│  │  Pod B: limit=4Gi → ok                                   │  │
│  │  Pod C: limit=16Gi HugePages → DPDK polling mode        │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  OOM Killer → dmesg: "Out of memory: Kill process..."   │  │
│  │  node_exporter → node_vmstat_oom_kill → Prometheus       │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📊 Tableau récap — Linux vs OpenShift

| Concept | Commande Linux | Équivalent OpenShift | Operator concerné |
|---------|---------------|---------------------|-------------------|
| RAM globale | `free -h` | `oc adm top nodes` | — |
| RAM détaillée | `cat /proc/meminfo` | Grafana → Node Exporter | node_exporter |
| RAM par process | `ps aux --sort=-%mem` | `oc adm top pods --sort-by=memory` | — |
| OOM kills | `dmesg \| grep -i oom` | `rate(node_vmstat_oom_kill[5m])` | node_exporter |
| Slab cache | `slabtop` | `node_memory_Slab_bytes` | node_exporter |
| HugePages status | `cat /proc/meminfo \| grep Huge` | PerformanceProfile status | NTO |
| Memory pressure node | `vmstat -s` | `kube_node_status_condition{condition="MemoryPressure"}` | kube-state-metrics |
| Swap | `swapon -s` | Désactivé sur RHCOS (Kubernetes) | — |
| OOMKilled pod | N/A | `oc describe pod \| grep OOMKilled` | — |
| Limits/Requests | N/A | `oc get pod -o jsonpath='{.spec.containers[*].resources}'` | — |

---

## 🔧 Commandes Linux — Debug Mémoire

### Vue globale
```bash
# Vue globale RAM/swap
free -h
#              total   used   free   shared  buff/cache  available
# Mem:          62Gi   24Gi   10Gi    1.2Gi        28Gi       37Gi
# → "available" = ce que les apps peuvent utiliser (buff/cache récupérable)

# Détail complet
cat /proc/meminfo
# → MemAvailable: plus fiable que MemFree
# → HugePages_Total / HugePages_Free
# → Slab: mémoire kernel

# Stats mémoire système
vmstat -s
```

### OOM Killer
```bash
# Détecter OOM kills récents
dmesg -T | grep -i "oom\|killed process\|out of memory"

# Exemple output OOM :
# [Mar15 14:23] Out of memory: Kill process 12345 (java) score 847
# [Mar15 14:23] Killed process 12345 (java) total-vm:8388608kB

# Qui a été tué et pourquoi
journalctl -k | grep -i oom
```

### HugePages
```bash
# Status HugePages
cat /proc/meminfo | grep -i huge
# HugePages_Total:      16     ← 16 pages de 1GB = 16GB réservés
# HugePages_Free:        8     ← 8GB disponibles
# HugePages_Rsvd:        2     ← 2GB réservés mais pas encore alloués
# Hugepagesize:    1048576 kB  ← 1GB par page

# NUMA HugePages
numactl --hardware
cat /sys/devices/system/node/node*/hugepages/hugepages-1048576kB/nr_hugepages
```

---

## 🔧 Commandes OpenShift — Debug Mémoire

### Niveau cluster/node
```bash
# RAM usage par node
oc adm top nodes

# RAM usage par pod
oc adm top pods -A --sort-by=memory

# Memory pressure sur les nodes
oc get nodes -o custom-columns=\
NAME:.metadata.name,\
MEMORY_PRESSURE:.status.conditions[?(@.type=="MemoryPressure")].status

# Ressources allouées sur le node
oc describe node <node> | grep -A 30 "Allocated resources"
```

### OOMKilled — diagnostiquer
```bash
# Pod OOMKilled → raison
oc describe pod <pod> | grep -A 5 "Last State"
# → Reason: OOMKilled
# → Exit Code: 137 (128 + SIGKILL)

# Events OOMKill sur le namespace
oc get events -n <namespace> | grep OOMKill

# Historique restarts (OOMKill = restart récurrent)
oc get pod <pod> -o jsonpath='{.status.containerStatuses[*].restartCount}'

# Entrer sur le node pour dmesg
oc debug node/<node>
chroot /host
dmesg | grep -i oom
```

### HugePages sur OpenShift
```bash
# Status HugePages via PerformanceProfile
oc get performanceprofile -o yaml | grep -A 10 hugepages

# Vérifier allocation HugePages sur un node
oc debug node/<node>
chroot /host
cat /proc/meminfo | grep Huge

# Pod avec HugePages — vérifier la request
oc get pod <pod> -o yaml | grep -A 5 "hugepages"
```

### Memory limits/requests
```bash
# Voir limits/requests de tous les pods d'un namespace
oc get pods -n <namespace> -o custom-columns=\
NAME:.metadata.name,\
MEM_REQ:.spec.containers[*].resources.requests.memory,\
MEM_LIM:.spec.containers[*].resources.limits.memory

# QoS class d'un pod
oc get pod <pod> -o jsonpath='{.status.qosClass}'
# Guaranteed = requests == limits → pas d'OOMKill si dans les limits
# Burstable = requests < limits → peut être OOMKilled en pression
# BestEffort = pas de requests/limits → premier tué par OOM Killer
```

---

## 📈 PromQL — Debug Mémoire via Prometheus

```promql
# RAM disponible par node (%)
node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100

# RAM utilisée par node (GB)
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / 1024^3

# OOM kills détectés
rate(node_vmstat_oom_kill[5m])

# HugePages utilisées vs disponibles
(node_hugepages_total - node_hugepages_free) / node_hugepages_total * 100

# Memory pressure node
kube_node_status_condition{condition="MemoryPressure", status="true"}

# Pod proche de sa memory limit (risque OOMKill)
container_memory_working_set_bytes /
  on(pod, namespace) kube_pod_container_resource_limits{resource="memory"} * 100
# Seuil : > 90% = risque OOMKill imminent → alerter

# Top 10 pods par RAM
topk(10, container_memory_working_set_bytes{container!=""})

# Pods OOMKilled récents
kube_pod_container_status_last_terminated_reason{reason="OOMKilled"}
```

---

## 🚨 Scénarios incidents Mémoire — Diagnostic

### Scénario 1 : Pod OOMKilled en boucle
```
Symptôme : pod restart count élevé, Exit Code 137
                    ↓
oc describe pod → Last State: Terminated Reason: OOMKilled
                    ↓
oc adm top pods → RAM réelle consommée
                    ↓
Comparer avec memory limit dans le PodSpec
                    ↓
Si limit trop basse → augmenter memory limit
Si fuite mémoire → analyser heap dump application
```

### Scénario 2 : Node MemoryPressure
```
Symptôme : kube_node_status_condition{condition="MemoryPressure"}=1
                    ↓
Kubelet commence à évincer les pods BestEffort puis Burstable
                    ↓
oc get events | grep Evicted
                    ↓
Solutions :
  - Ajouter requests/limits sur les pods sans ressources
  - Migrer workloads sur autre node
  - Ajouter RAM au node (infra)
```

### Scénario 3 : HugePages insuffisantes
```
Symptôme : pod DPDK/RAN crashe au démarrage
                    ↓
oc describe pod → "insufficient hugepages-1Gi"
                    ↓
cat /proc/meminfo | grep HugePages_Free → 0
                    ↓
Solution : augmenter count dans PerformanceProfile
→ MCO rolling reboot du node
```

---

## 🔗 Operators concernés

```
┌─────────────────────────────────────────────────────┐
│           Memory Management sur OpenShift           │
│                                                     │
│  MCO (Machine Config Operator)                      │
│  └── MachineConfig → sysctl vm.* → swap off        │
│                                                     │
│  NTO (Node Tuning Operator)                         │
│  └── PerformanceProfile → HugePages (1G/2M)        │
│      → NUMA topology → mémoire pré-allouée         │
│                                                     │
│  Kubelet                                            │
│  └── cgroups → memory limits par container         │
│      → OOM Killer → SIGKILL si dépassement         │
│      → QoS classes (Guaranteed/Burstable/BestEffort)│
│                                                     │
│  Prometheus Operator                                │
│  └── node_exporter → métriques RAM                 │
│      → PrometheusRule → alerte MemoryPressure      │
└─────────────────────────────────────────────────────┘
```

---

## 💡 Tips

- Utiliser `MemAvailable` (pas `MemFree`) pour évaluer la RAM réellement disponible — le cache kernel est récupérable
- Un pod OOMKilled avec Exit Code 137 = SIGKILL envoyé par le kernel — augmenter la memory limit ou corriger la fuite mémoire
- Alerter sur `container_memory_working_set_bytes > 90% de la limit` pour anticiper les OOMKill avant qu'ils se produisent
- Sur les workloads DPDK/RAN, HugePages 1G sont obligatoires — le pod crashera immédiatement sans allocation suffisante