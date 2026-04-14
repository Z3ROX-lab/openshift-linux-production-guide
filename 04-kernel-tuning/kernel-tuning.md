# Kernel Tuning — RT kernel, HugePages, CPU Pinning, NUMA

---

## 📐 Architecture Kernel Tuning sur OpenShift

```
┌─────────────────────────────────────────────────────────────────┐
│                   Kernel Tuning Stack                           │
│                                                                 │
│  PerformanceProfile (NTO)                                       │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  realTimeKernel: true ──► installe kernel-rt             │  │
│  │  cpu.isolated: "2-31" ──► CPUs dédiés workloads RT       │  │
│  │  cpu.reserved: "0-1"  ──► CPUs OS + IRQ                  │  │
│  │  hugepages: 1G x16    ──► 16GB pré-alloués               │  │
│  │  numa: single-numa-node ──► alignement NUMA strict        │  │
│  └──────────────────────────────────────────────────────────┘  │
│           │                                                     │
│           ▼                                                     │
│  NTO génère :                                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  MachineConfig ──► MCO ──► Ignition ──► rolling reboot   │  │
│  │  KubeletConfig ──► CPU Manager policy: static            │  │
│  │  TunedProfile  ──► sysctl + irqbalance + RT tuning       │  │
│  └──────────────────────────────────────────────────────────┘  │
│           │                                                     │
│           ▼                                                     │
│  Résultat sur le node :                                         │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  kernel-rt actif (uname -r → .rt)                        │  │
│  │  HugePages 1G pré-allouées (/proc/meminfo)               │  │
│  │  CPUs 2-31 isolés (taskset visible)                      │  │
│  │  IRQs sur CPUs 0-1 uniquement                            │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 1. RT Kernel (Real-Time)

### Pourquoi kernel-rt ?

```
┌─────────────────────────────────────────────────────┐
│          Kernel Standard vs RT                      │
│                                                     │
│  Kernel Standard                                    │
│  ┌────────────────────────────────────────────┐    │
│  │  Task A (haute priorité)                   │    │
│  │  → preemption possible                     │    │
│  │  → latence variable 100µs - 1ms            │    │
│  │  → imprévisible pour workloads RT          │    │
│  └────────────────────────────────────────────┘    │
│                                                     │
│  Kernel RT (PREEMPT_RT)                             │
│  ┌────────────────────────────────────────────┐    │
│  │  Task A (haute priorité)                   │    │
│  │  → preemption complète et déterministe     │    │
│  │  → latence garantie < 50µs                 │    │
│  │  → prévisible → workloads RAN/HFT/médical  │    │
│  └────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────┘
```

### PerformanceProfile — RT kernel
```yaml
apiVersion: performance.openshift.io/v2
kind: PerformanceProfile
metadata:
  name: du-performance-profile
spec:
  realTimeKernel:
    enabled: true          # installe kernel-rt
  cpu:
    isolated: "2-31"       # CPUs dédiés workloads RT
    reserved: "0-1"        # CPUs système/OS/IRQ
  hugepages:
    defaultHugepagesSize: "1G"
    pages:
      - size: "1G"
        count: 16
        node: 0            # NUMA node 0
  numa:
    topologyPolicy: "single-numa-node"
  machineConfigPoolSelector:
    machineconfiguration.openshift.io/role: worker-du
```

### Vérifier kernel-rt
```bash
# Sur le node (via oc debug)
oc debug node/<du-node>
chroot /host

uname -r
# → 4.18.0-305.rt7.72.el8_4.x86_64
# Le ".rt" confirme kernel-rt actif

# Latence RT (benchmark)
cyclictest -p 99 -t 1 -n -i 1000 -l 10000
# Max latency doit être < 50µs avec kernel-rt
# Sans kernel-rt : peut atteindre 1ms+
```

### Tableau RT kernel

| Paramètre | Kernel Standard | Kernel RT | Impact |
|-----------|----------------|-----------|--------|
| Latence max | ~1ms | < 50µs | Fronthaul RAN |
| Préemption | Partielle | Complète | Déterminisme |
| Throughput | ✅ Optimal | Légèrement réduit | Trade-off |
| Usage | Workloads généraux | RAN, HFT, médical | Contexte |

---

## 2. HugePages

### Pourquoi HugePages ?

```
┌─────────────────────────────────────────────────────┐
│         Pages mémoire standard vs HugePages         │
│                                                     │
│  Pages standard (4KB)                               │
│  ┌────────────────────────────────────────────┐    │
│  │  1GB RAM = 262,144 pages de 4KB            │    │
│  │  TLB doit gérer 262,144 entrées            │    │
│  │  TLB miss fréquents → cache reload         │    │
│  │  → latence supplémentaire                  │    │
│  └────────────────────────────────────────────┘    │
│                                                     │
│  HugePages 1GB                                      │
│  ┌────────────────────────────────────────────┐    │
│  │  1GB RAM = 1 page de 1GB                   │    │
│  │  TLB gère 1 seule entrée                   │    │
│  │  TLB miss quasi impossible                 │    │
│  │  → latence réduite significativement       │    │
│  └────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────┘
```

### Vérifier HugePages
```bash
# Status HugePages sur le node
cat /proc/meminfo | grep -i huge
# HugePages_Total:      16    ← 16GB réservés
# HugePages_Free:        8    ← 8GB disponibles
# Hugepagesize:    1048576 kB ← 1GB par page

# NUMA HugePages
cat /sys/devices/system/node/node0/hugepages/hugepages-1048576kB/nr_hugepages

# Prometheus
node_hugepages_total
node_hugepages_free
```

### Pod avec HugePages
```yaml
# PodSpec avec HugePages
spec:
  containers:
    - name: dpdk-app
      resources:
        requests:
          memory: "4Gi"
          hugepages-1Gi: "4Gi"    # 4 HugePages de 1GB
        limits:
          memory: "4Gi"
          hugepages-1Gi: "4Gi"    # requests == limits obligatoire
      volumeMounts:
        - mountPath: /dev/hugepages
          name: hugepage
  volumes:
    - name: hugepage
      emptyDir:
        medium: HugePages-1Gi
```

### Tableau HugePages

| Taille | Usage | Avantage |
|--------|-------|---------|
| 2MB | JVM, PostgreSQL, Redis | Standard, flexible |
| 1GB | DPDK, RAN, gros workloads | Minimal TLB overhead |

---

## 3. CPU Pinning

### Architecture CPU Pinning

```
┌─────────────────────────────────────────────────────┐
│              CPU Pinning Flow                       │
│                                                     │
│  NODE (32 CPUs)                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │  CPUs 0-1 : RESERVED                        │   │
│  │  → OS, kernel, IRQs, kubelet               │   │
│  │  → ne JAMAIS mettre workloads RT ici        │   │
│  │                                             │   │
│  │  CPUs 2-31 : ISOLATED                       │   │
│  │  → EXCLUSIVEMENT pods Guaranteed QoS        │   │
│  │  → CPU Manager static policy               │   │
│  │  → Pod A (4 CPUs) → CPUs 2,3,4,5 DÉDIÉS   │   │
│  │  → Pod B (2 CPUs) → CPUs 6,7 DÉDIÉS       │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  Condition : Pod doit être Guaranteed QoS           │
│  → cpu requests == cpu limits (entier, pas 100m)   │
│  → memory requests == memory limits                │
└─────────────────────────────────────────────────────┘
```

### QoS Classes et CPU Pinning

| QoS Class | Condition | CPU Pinning | Priorité OOM |
|-----------|-----------|-------------|-------------|
| **Guaranteed** | requests == limits (CPU + RAM) | ✅ Oui (si CPU Manager static) | Dernier tué |
| **Burstable** | requests < limits | ❌ Non | Milieu |
| **BestEffort** | Pas de requests/limits | ❌ Non | Premier tué |

```yaml
# Pod Guaranteed QoS + CPU pinning
spec:
  containers:
    - name: ran-workload
      resources:
        requests:
          cpu: "4"          # ENTIER obligatoire pour pinning
          memory: "8Gi"
        limits:
          cpu: "4"          # == requests → Guaranteed
          memory: "8Gi"     # == requests → Guaranteed
```

### Vérifier CPU pinning
```bash
# CPU Manager state sur le node
oc debug node/<node>
chroot /host
cat /var/lib/kubelet/cpu_manager_state | python3 -m json.tool
# → "policyName": "static"
# → "entries": { "<pod-id>": { "<container>": "2,3,4,5" } }

# QoS class d'un pod
oc get pod <pod> -o jsonpath='{.status.qosClass}'
# → Guaranteed

# IRQ affinity (doit être sur CPUs reserved)
cat /proc/irq/*/smp_affinity_list | sort -u
# Doit montrer uniquement "0-1" (CPUs reserved)
```

---

## 4. NUMA (Non-Uniform Memory Access)

### Architecture NUMA

```
┌─────────────────────────────────────────────────────┐
│           Serveur Dual-Socket (NUMA)                │
│                                                     │
│  Socket 0 (NUMA node 0)     Socket 1 (NUMA node 1) │
│  ┌───────────────────┐      ┌───────────────────┐  │
│  │  CPU 0-15         │      │  CPU 16-31        │  │
│  │  RAM 64GB         │      │  RAM 64GB         │  │
│  │  NIC eth0 (PCIe)  │      │  NIC eth1 (PCIe)  │  │
│  └─────────┬─────────┘      └────────┬──────────┘  │
│            │                         │             │
│            └──── QPI/UPI ────────────┘             │
│                 ~160ns (vs ~80ns local)             │
│                                                     │
│  ⚠️ NUMA crossing = latence doublée                 │
│                                                     │
│  Pod DPDK sur CPU 0-3 (NUMA 0)                     │
│  + SR-IOV VF sur eth1 (NUMA 1)                     │
│  = chaque paquet traverse QPI → +80ns latence      │
│                                                     │
│  Solution : Topology Manager single-numa-node      │
│  → CPU + RAM + SR-IOV VF sur même socket          │
└─────────────────────────────────────────────────────┘
```

### Topology Manager Policies

| Policy | Comportement | Usage |
|--------|-------------|-------|
| `none` | Pas d'alignement NUMA | Workloads généraux |
| `best-effort` | Essaie NUMA local, accepte crossing | Semi-RT |
| `restricted` | NUMA local ou reject pod | Near-RT |
| `single-numa-node` | NUMA local strict | ✅ DU/RAN latence critique |

### Vérifier NUMA
```bash
# Topologie NUMA
numactl --hardware
# → node 0 cpus: 0-15  node 0 size: 65536 MB
# → node 1 cpus: 16-31 node 1 size: 65536 MB

# Stats accès mémoire NUMA
numastat
# → numa_miss élevé = NUMA crossing fréquent

# NUMA du NIC SR-IOV
cat /sys/class/net/eth0/device/numa_node
# → 0 = NIC sur NUMA 0

# Topology Manager policy kubelet
oc debug node/<node>
chroot /host
cat /var/lib/kubelet/config.json | grep topologyManager
```

---

## 📊 Tableau récap — Kernel Tuning Linux vs OpenShift

| Concept | Linux natif | OpenShift (MCO/NTO) | Operator |
|---------|------------|---------------------|----------|
| RT kernel | `yum install kernel-rt` | PerformanceProfile `realTimeKernel: true` | NTO |
| HugePages | `echo 16 > /sys/kernel/mm/hugepages/hugepages-1048576kB/nr_hugepages` | PerformanceProfile `hugepages` | NTO |
| CPU isolation | `isolcpus=2-31` dans grub | PerformanceProfile `cpu.isolated` | NTO |
| IRQ affinity | `echo 3 > /proc/irq/*/smp_affinity` | PerformanceProfile auto-configure | NTO |
| CPU pinning pod | `taskset -c 2-5 <pid>` | Guaranteed QoS + CPU Manager static | Kubelet |
| NUMA policy | `numactl --cpunodebind=0 <cmd>` | PerformanceProfile `numa.topologyPolicy` | NTO |
| sysctl kernel | `/etc/sysctl.conf` | MachineConfig sysctl file | MCO |
| Vérif RT | `uname -r` (cherche `.rt`) | `oc debug node` → `uname -r` | — |

---

## 🔗 Operators concernés

```
┌─────────────────────────────────────────────────────┐
│          Kernel Tuning Operators OpenShift          │
│                                                     │
│  NTO — Node Tuning Operator                         │
│  └── PerformanceProfile CRD                        │
│      → génère MachineConfig (kernel-rt, HugePages) │
│      → génère KubeletConfig (CPU Manager)          │
│      → génère TunedProfile (sysctl, irqbalance)    │
│                                                     │
│  MCO — Machine Config Operator                      │
│  └── applique MachineConfig générés par NTO        │
│      → Ignition → rolling reboot node par node     │
│      → MachineConfigPool: worker-du (DU clusters)  │
│                                                     │
│  SR-IOV Network Operator                            │
│  └── SriovNetworkNodePolicy → VFs DPDK             │
│      → aligne VFs sur NUMA node                    │
│      → fronthaul eCPRI ~25Gbps/cell                │
│                                                     │
│  PTP Operator                                       │
│  └── PtpConfig → IEEE 1588v2 sync                  │
│      → < 100ns précision GPS                       │
│      → requis 3GPP NR slot processing              │
└─────────────────────────────────────────────────────┘
```

---

## 💡 Signal entretien BNP

> *"Sur Nokia DU clusters, le kernel-rt était déployé via PerformanceProfile NTO. Le CPU pinning dédié les CPUs 2-31 exclusivement aux workloads RAN — condition : pods en Guaranteed QoS avec cpu requests == limits entiers. Le Topology Manager en single-numa-node garantissait que CPU + RAM + SR-IOV VF étaient sur le même socket — sans ça, le NUMA crossing ajoutait ~80ns de latence sur chaque paquet eCPRI, ce qui dépassait le budget latence 3GPP NR. Sur BNP, ce type de tuning s'applique pour les workloads Java critiques (JVM + HugePages 2MB) ou les bases de données Oracle (CPU pinning + NUMA)."*
