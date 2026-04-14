# Debug CPU — Linux & OpenShift

---

## 📐 Architecture CPU sur OpenShift

```
┌─────────────────────────────────────────────────────────────────┐
│                        WORKER NODE (RHCOS)                      │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    Linux Kernel                          │  │
│  │                                                          │  │
│  │   CPU 0    CPU 1    CPU 2    CPU 3  ...  CPU N           │  │
│  │  ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐    ┌─────┐         │  │
│  │  │ OS  │  │ OS  │  │ APP │  │ APP │    │ APP │         │  │
│  │  │ IRQ │  │ IRQ │  │ pod │  │ pod │    │ pod │         │  │
│  │  └─────┘  └─────┘  └─────┘  └─────┘    └─────┘         │  │
│  │  reserved (0-1)     isolated (2-N) ← CPU Manager        │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              CRI-O + Kubelet                             │  │
│  │  Pod A: cpu request=4 limit=4 → Guaranteed QoS          │  │
│  │         → CPU Manager static → CPUs 2,3,4,5 dédiés      │  │
│  │  Pod B: cpu request=100m → Burstable QoS                 │  │
│  │         → partagé sur CPUs disponibles                   │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │           node_exporter (DaemonSet)                      │  │
│  │  node_cpu_seconds_total → Prometheus → Grafana           │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📊 Tableau récap — Linux vs OpenShift

| Concept | Commande Linux | Équivalent OpenShift | Operator concerné |
|---------|---------------|---------------------|-------------------|
| CPU usage global | `top` / `htop` | `oc adm top nodes` | — |
| CPU par core | `mpstat -P ALL 1` | Grafana → Node Exporter dashboard | node_exporter |
| CPU par process | `pidstat -u 1` | `oc adm top pods -A --sort-by=cpu` | — |
| CPU profiling | `perf top` | `oc exec` → `perf top` dans pod | — |
| Load average | `cat /proc/loadavg` | Grafana → `node_load1` | node_exporter |
| Context switches | `vmstat 1` | `rate(node_context_switches_total[5m])` | node_exporter |
| CPU steal (VM) | `top` → colonne `st` | `rate(node_cpu_seconds_total{mode="steal"}[5m])` | node_exporter |
| CPU throttling pod | N/A | `rate(container_cpu_cfs_throttled_seconds_total[5m])` | kube-state-metrics |
| CPU pinning | `taskset -c 2-5 <pid>` | PerformanceProfile + Guaranteed QoS | NTO |
| IRQ affinity | `cat /proc/irq/*/smp_affinity` | MachineConfig sysctl | MCO |

---

## 🔧 Commandes Linux — Debug CPU

### Vue globale
```bash
# Vue générale CPU par process
top
htop

# Load average (1/5/15 min)
cat /proc/loadavg
uptime

# CPU par core — détecte déséquilibre NUMA
mpstat -P ALL 1

# CPU par PID
pidstat -u 1 5

# Context switches + interrupts
vmstat 1 5

# Profiling kernel/userspace temps réel
perf top
```

### CPU Steal (important sur VMs/hyperviseur)
```bash
# Dans top : colonne "st" = steal
# > 5% steal = hyperviseur surchargé

top
# ou
sar -u 1 5 | grep -v Average
```

### IRQ Affinity
```bash
# Voir sur quels CPUs les IRQs sont traitées
cat /proc/irq/*/smp_affinity_list

# Déplacer IRQ sur CPU 0 seulement
echo 1 > /proc/irq/<N>/smp_affinity
```

---

## 🔧 Commandes OpenShift — Debug CPU

### Niveau cluster/node
```bash
# CPU usage par node
oc adm top nodes

# CPU usage par pod (tous namespaces)
oc adm top pods -A --sort-by=cpu

# Ressources allouées sur un node
oc describe node <node> | grep -A 20 "Allocated resources"

# Events CPU sur un node
oc describe node <node> | grep -A 10 "Events"
```

### Niveau pod
```bash
# CPU limits/requests d'un pod
oc get pod <pod> -o jsonpath='{.spec.containers[*].resources}'

# CPU throttling — pod limité par ses CPU limits
oc exec -it <pod> -- cat /sys/fs/cgroup/cpu/cpu.stat
# → throttled_time élevé = CPU limits trop basses

# Entrer sur le node pour debug avancé
oc debug node/<node>
chroot /host
# puis : top, mpstat, perf top...
```

### CPU Manager — vérifier le pinning
```bash
# Policy CPU Manager sur le node
oc debug node/<node>
chroot /host
cat /var/lib/kubelet/cpu_manager_state | python3 -m json.tool

# Vérifier QoS d'un pod (Guaranteed = eligible CPU pinning)
oc get pod <pod> -o jsonpath='{.status.qosClass}'
# → Guaranteed si requests == limits
```

---

## 📈 PromQL — Debug CPU via Prometheus

```promql
# CPU usage par node (%)
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# CPU steal par node
rate(node_cpu_seconds_total{mode="steal"}[5m]) * 100

# Context switches par node
rate(node_context_switches_total[5m])

# Load average relatif (load/nb CPUs)
node_load1 / count by(instance)(node_cpu_seconds_total{mode="idle"})

# CPU throttling pods (% du temps throttlé)
rate(container_cpu_cfs_throttled_seconds_total[5m]) /
rate(container_cpu_cfs_periods_total[5m]) * 100

# Top 10 pods par CPU
topk(10, rate(container_cpu_usage_seconds_total{container!=""}[5m]))
```

---

## 🚨 Scénarios incidents CPU — Diagnostic

### Scénario 1 : Node CPU saturé
```
Symptôme : oc adm top nodes → node à 95%+ CPU
                    ↓
oc adm top pods -A --sort-by=cpu → trouver pod coupable
                    ↓
oc describe pod <pod> → vérifier limits CPU
                    ↓
Si limits trop basses → CPU throttling
→ augmenter limits OU optimiser l'application
```

### Scénario 2 : Pod CPU throttlé
```
Symptôme : latence application élevée mais CPU node ok
                    ↓
PromQL : rate(container_cpu_cfs_throttled_seconds_total[5m]) élevé
                    ↓
Pod atteint sa CPU limit → throttlé par cgroups
                    ↓
Solution : augmenter cpu limit dans le PodSpec
```

### Scénario 3 : CPU steal élevé (VM)
```
Symptôme : node_cpu_seconds_total{mode="steal"} > 5%
                    ↓
L'hyperviseur vole du CPU → problème infrastructure
                    ↓
Escalader vers équipe infrastructure/virtualisation
```

---

## 🔗 Operators concernés

```
┌─────────────────────────────────────────────────────┐
│              CPU Management sur OpenShift           │
│                                                     │
│  MCO (Machine Config Operator)                      │
│  └── MachineConfig → sysctl kernel → IRQ affinity  │
│                                                     │
│  NTO (Node Tuning Operator)                         │
│  └── PerformanceProfile → CPU isolated/reserved    │
│      → CPU Manager policy: static                  │
│      → kernel-rt (si workload temps-réel)          │
│                                                     │
│  Kubelet                                            │
│  └── CPU Manager → CPU pinning (Guaranteed QoS)    │
│      → cgroups → limite CPU par container          │
│                                                     │
│  Prometheus Operator                                │
│  └── node_exporter → métriques CPU                 │
│      → PrometheusRule → alertes CPU                │
└─────────────────────────────────────────────────────┘
```

---

## 💡 Tips

- Toujours commencer par **Grafana Node Exporter dashboard** avant SSH — `oc adm top nodes` en second
- Un pod avec CPU throttling élevé n'est pas forcément un problème d'infra — vérifier les **cpu limits** du PodSpec
- Sur les workloads temps-réel, le CPU pinning via Guaranteed QoS + CPU Manager static policy est indispensable — un cpu request en `100m` (non entier) ne sera jamais pinné
- `container_cpu_cfs_throttled_seconds_total` est la métrique la plus utile pour diagnostiquer une app lente sans CPU node saturé