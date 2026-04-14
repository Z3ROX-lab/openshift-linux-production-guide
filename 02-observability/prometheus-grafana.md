# Observabilité — Prometheus, Grafana & Console OCP

---

## 📐 Architecture Monitoring OpenShift

```
┌─────────────────────────────────────────────────────────────────┐
│                OpenShift Monitoring Stack                       │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │          Stack 1 : openshift-monitoring (cluster)       │   │
│  │                                                         │   │
│  │  node_exporter ──► métriques OS Linux (CPU/RAM/IO/net) │   │
│  │  kube-state-metrics ──► état objets K8s                │   │
│  │  etcd metrics ──► santé etcd                           │   │
│  │  kubelet metrics ──► pods/containers                   │   │
│  │         │                                              │   │
│  │         ▼                                              │   │
│  │  Prometheus ──► scrape toutes les métriques            │   │
│  │         │                                              │   │
│  │         ├──► Alertmanager ──► Slack/PagerDuty/email    │   │
│  │         ├──► Thanos Querier ──► long-term storage      │   │
│  │         └──► Console OCP Observe ──► dashboards        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │    Stack 2 : openshift-user-workload-monitoring         │   │
│  │                                                         │   │
│  │  Prometheus user ──► scrape métriques applicatives     │   │
│  │  ServiceMonitor CRD ──► configuration scraping         │   │
│  │  PrometheusRule CRD ──► alertes applicatives           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Multi-cluster (Hub Nokia)                  │   │
│  │                                                         │   │
│  │  Prometheus local ──remote-write──► Prometheus Hub     │   │
│  │  Loki local ──ClusterLogForwarder──► Loki Hub          │   │
│  │  Grafana Hub ──► dashboards multi-cluster unifiés      │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📊 Dashboards préconfigurés Console OCP

| Dashboard | Chemin Console OCP | Ce qu'il montre |
|-----------|-------------------|----------------|
| Node CPU/RAM/IO | Observe → Dashboards → "Kubernetes / Compute Resources / Node" | CPU, RAM, IO par node |
| Pod resources | Observe → Dashboards → "Kubernetes / Compute Resources / Pod" | CPU throttling, RAM par pod |
| Networking | Observe → Dashboards → "Kubernetes / Networking" | Bande passante, paquets droppés |
| Node Exporter | Observe → Dashboards → "Node Exporter / Nodes" | Métriques OS Linux détaillées |
| etcd | Observe → Dashboards → "etcd" | WAL latency, DB size, leader elections |
| Alertmanager | Observe → Alerting | Alertes actives + historique |

---

## 📊 Alertes préconfigurées OpenShift

| Alerte | Condition | Sévérité |
|--------|-----------|----------|
| `KubePodCrashLooping` | Pod restart > seuil | Warning |
| `KubeNodeNotReady` | Node NotReady > 15min | Critical |
| `etcdHighFsyncDurations` | WAL fsync P99 > 10ms | Critical |
| `NodeFilesystemAlmostOutOfSpace` | Disque > 85% | Warning |
| `NodeFilesystemSpaceFillingUp` | Disque plein dans 4h | Critical |
| `KubeMemoryOvercommit` | RAM overcommit cluster | Warning |
| `CPUThrottlingHigh` | CPU throttling > 25% | Warning |
| `KubePersistentVolumeFillingUp` | PVC > 85% | Warning |
| `AlertmanagerClusterDown` | Alertmanager KO | Critical |
| `PrometheusOperatorNotReady` | Operator KO | Warning |

---

## 🔧 Workflow debug production via Console OCP

```
┌─────────────────────────────────────────────────────┐
│         Console OCP → Observe → Dashboards          │
│                                                     │
│  1. Sélectionner "Kubernetes / Compute Resources"   │
│     → Choisir le node suspect                       │
│     → Vue CPU/RAM/IO en temps réel                  │
│                    │                               │
│                    ▼                               │
│  2. Observe → Metrics (PromQL direct)               │
│     → Taper requête PromQL                         │
│     → Visualiser le résultat                       │
│                    │                               │
│                    ▼                               │
│  3. Observe → Alerting                              │
│     → Alertes actives sur ce node/pod              │
│                    │                               │
│                    ▼                               │
│  4. Workloads → Pods                                │
│     → Filtrer par node                             │
│     → Voir CPU/RAM par pod                         │
└─────────────────────────────────────────────────────┘
```

---

## 📈 PromQL essentiels — Référence rapide

### CPU
```promql
# CPU node (%)
100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m]))*100)

# CPU steal (hyperviseur)
rate(node_cpu_seconds_total{mode="steal"}[5m]) * 100

# CPU throttling pods
rate(container_cpu_cfs_throttled_seconds_total[5m]) /
rate(container_cpu_cfs_periods_total[5m]) * 100

# Top 10 pods CPU
topk(10, rate(container_cpu_usage_seconds_total{container!=""}[5m]))
```

### Mémoire
```promql
# RAM disponible node (%)
node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100

# OOM kills
rate(node_vmstat_oom_kill[5m])

# Pod proche limite RAM (%)
container_memory_working_set_bytes /
on(pod,namespace) kube_pod_container_resource_limits{resource="memory"} * 100

# Memory pressure
kube_node_status_condition{condition="MemoryPressure",status="true"}
```

### IO / Disque
```promql
# iowait (%)
rate(node_cpu_seconds_total{mode="iowait"}[5m]) * 100

# Espace disque disponible (%)
node_filesystem_avail_bytes{mountpoint="/"} /
node_filesystem_size_bytes{mountpoint="/"} * 100

# etcd WAL latency P99 (ms)
histogram_quantile(0.99,
  rate(etcd_disk_wal_fsync_duration_seconds_bucket[5m])) * 1000

# etcd DB size (GB)
etcd_mvcc_db_total_size_in_bytes / 1024^3
```

### Réseau
```promql
# Bande passante réception (MB/s)
rate(node_network_receive_bytes_total{device!="lo"}[5m]) / 1024^2

# Erreurs réseau
rate(node_network_receive_errs_total[5m])

# conntrack saturation (%)
node_nf_conntrack_entries / node_nf_conntrack_entries_limit * 100

# DNS latency P99 (ms)
histogram_quantile(0.99,
  rate(coredns_dns_request_duration_seconds_bucket[5m])) * 1000
```

### Pods / Cluster
```promql
# Pods non-Running
kube_pod_status_phase{phase!~"Running|Succeeded"}

# Pods en CrashLoopBackOff
rate(kube_pod_container_status_restarts_total[15m]) > 0

# Nodes NotReady
kube_node_status_condition{condition="Ready",status="false"}

# PVC non-bound
kube_persistentvolumeclaim_status_phase{phase!="Bound"}
```

---

## 🔧 PrometheusRule — Créer ses propres alertes

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: custom-alerts
  namespace: openshift-monitoring
  labels:
    role: alert-rules
spec:
  groups:
    - name: etcd.rules
      rules:
        - alert: EtcdDbSizeHigh
          expr: etcd_mvcc_db_total_size_in_bytes / 1024^3 > 6
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "etcd DB size > 6GB sur {{ $labels.instance }}"
            description: "Défragmenter avant d'atteindre 8GB"

    - name: node.rules
      rules:
        - alert: NodeDiskAlmostFull
          expr: |
            node_filesystem_avail_bytes{mountpoint="/"} /
            node_filesystem_size_bytes{mountpoint="/"} * 100 < 15
          for: 10m
          labels:
            severity: critical
          annotations:
            summary: "Disque < 15% sur {{ $labels.instance }}"

    - name: pod.rules
      rules:
        - alert: PodMemoryNearLimit
          expr: |
            container_memory_working_set_bytes /
            on(pod,namespace) kube_pod_container_resource_limits{resource="memory"}
            * 100 > 90
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "Pod {{ $labels.pod }} à > 90% de sa memory limit"
```

---

## 🔧 ServiceMonitor — Scraper ses propres apps

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app-monitor
  namespace: my-app
spec:
  selector:
    matchLabels:
      app: my-app          # doit matcher les labels du Service
  endpoints:
    - port: metrics        # nom du port dans le Service
      interval: 30s
      path: /metrics       # endpoint Prometheus de l'app
```

---

## 🔧 Loki — Logs via Console OCP

```bash
# Console OCP → Observe → Logs
# → Sélectionner namespace/pod
# → LogQL queries

# LogQL basiques
{namespace="my-app"}                          # tous logs du namespace
{pod="my-pod-xxx"} |= "error"                # filtrer par mot
{namespace="my-app"} | json | level="error"  # parser JSON + filtrer

# Logs audit API Server via Loki
{log_type="audit"} | json | verb="delete" | objectRef_resource="secrets"

# Logs infrastructure
{log_type="infrastructure"} | json | kubernetes_namespace_name="openshift-etcd"
```

---

## 🔗 Operators concernés

```
┌─────────────────────────────────────────────────────┐
│         Monitoring Operators sur OpenShift          │
│                                                     │
│  Prometheus Operator                                │
│  └── Prometheus CRD → instance Prometheus          │
│      ServiceMonitor → config scraping              │
│      PrometheusRule → alertes custom               │
│      Alertmanager → routing alertes                │
│                                                     │
│  Grafana Operator (si déployé séparément)           │
│  └── Grafana CRD → instance Grafana                │
│      GrafanaDashboard → dashboards as code         │
│      GrafanaDataSource → connexion Prometheus/Loki │
│                                                     │
│  Cluster Logging Operator                           │
│  └── ClusterLogging → stack Loki/Vector            │
│      ClusterLogForwarder → routing logs            │
│      → vers Loki Hub, Splunk, Elasticsearch        │
│                                                     │
│  Thanos (inclus dans openshift-monitoring)          │
│  └── Thanos Querier → federation multi-cluster     │
│      remote-write → long-term storage              │
└─────────────────────────────────────────────────────┘
```

---

## 💡 Tips

- En production RHCOS : Prometheus/Grafana d'abord, `oc describe` ensuite, `oc debug node` en dernier recours
- Activer `openshift-user-workload-monitoring` pour permettre aux équipes applicatives de créer leurs propres ServiceMonitor/PrometheusRule sans toucher au stack cluster
- `remote-write` Prometheus vers un hub central = pattern recommandé pour les architectures multi-cluster (évite de multiplier les accès aux clusters spoke)
- LogQL Loki + audit logs = combinaison puissante pour les investigations sécurité (qui a supprimé ce secret ? qui a modifié ce configmap ?)