# Debug Réseau — Linux & OpenShift

---

## 📐 Architecture Réseau sur OpenShift (OVN-Kubernetes)

```
┌─────────────────────────────────────────────────────────────────┐
│                    OpenShift Cluster                            │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   OVN-Kubernetes CNI                     │  │
│  │                                                          │  │
│  │  Pod A (ns: app) ──► OVN logical port                   │  │
│  │       │                    │                            │  │
│  │       │              OVN logical switch (ns)            │  │
│  │       │                    │                            │  │
│  │       │              OVN logical router                 │  │
│  │       │                    │                            │  │
│  │  Pod B (ns: db) ◄─── NetworkPolicy DENY?               │  │
│  │                                                          │  │
│  │  NetworkPolicy = règles OVN → implémentées dans kernel  │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              Node Network Stack                          │  │
│  │                                                          │  │
│  │  eth0 (physique) → br-ex (OVN bridge) → ovn-k8s-mp0    │  │
│  │                                                          │  │
│  │  conntrack → suivi connexions → peut saturer            │  │
│  │  MTU = 1500 (physique) - overhead VXLAN = 1400 (pods)  │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  CoreDNS → résolution DNS intra-cluster                  │  │
│  │  <service>.<namespace>.svc.cluster.local                │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### NetworkPolicy Flow

```
┌─────────────────────────────────────────────────────┐
│           NetworkPolicy — Flux d'une requête        │
│                                                     │
│  Pod A (namespace: frontend)                        │
│       │                                             │
│       │ requête HTTP vers Pod B                     │
│       ▼                                             │
│  OVN-Kubernetes évalue les NetworkPolicies          │
│       │                                             │
│       ├── Policy "deny-all" sur namespace backend ? │
│       │        → OUI → DROP                        │
│       │                                             │
│       └── Policy "allow-frontend" existe ?          │
│                → OUI → ALLOW                       │
│                → NON → DROP (deny-all actif)        │
│                                                     │
│  Debug : Pod A → nc -zv <Pod B IP> <port>           │
│  Si bloqué → tcpdump sur Pod B → pas de paquets     │
│  → NetworkPolicy trop restrictive                   │
└─────────────────────────────────────────────────────┘
```

---

## 📊 Tableau récap — Linux vs OpenShift

| Concept | Commande Linux | Équivalent OpenShift | Operator concerné |
|---------|---------------|---------------------|-------------------|
| Connexions actives | `ss -tunapé` | `oc exec` → `ss` dans pod | — |
| Routes | `ip route` | `oc get network.operator cluster` | OVN-K8s |
| Interfaces | `ip addr` | `oc debug node` → `ip addr` | — |
| Capture paquets | `tcpdump -i eth0` | `oc exec` → `tcpdump` dans pod | — |
| DNS | `nslookup` / `dig` | `oc exec` → `nslookup <svc>` | CoreDNS |
| Port ouvert | `nc -zv <ip> <port>` | `oc exec` → `nc -zv <svc> <port>` | — |
| Débit réseau | `iperf3` | `oc exec` → `iperf3` entre pods | — |
| conntrack | `cat /proc/net/nf_conntrack \| wc -l` | `node_nf_conntrack_entries` | node_exporter |
| MTU | `ip link show \| grep mtu` | `oc get network.operator cluster -o yaml \| grep mtu` | OVN-K8s |
| NetworkPolicy | N/A | `oc get networkpolicy -A` | OVN-K8s |
| Bande passante | `iftop` / `nload` | `rate(node_network_receive_bytes_total[5m])` | node_exporter |

---

## 🔧 Commandes Linux — Debug Réseau

### Vue globale réseau
```bash
# Connexions actives (remplace netstat)
ss -tunapé
# -t TCP, -u UDP, -n numeric, -a all, -p process, -e extended

# États TCP — trop de TIME_WAIT = problème
ss -s
# → TIME-WAIT élevé = connexions non fermées proprement

# Routing table
ip route
ip route get <ip-destination>

# Interfaces réseau
ip addr show
ip link show | grep mtu  # vérifier MTU

# ARP table
arp -n
ip neigh show
```

### Capture et analyse
```bash
# Capture paquets sur interface
tcpdump -i eth0 -nn -v
tcpdump -i eth0 host <ip> -nn          # filtrer par IP
tcpdump -i eth0 port 443 -nn           # filtrer par port
tcpdump -i eth0 -w /tmp/capture.pcap   # sauvegarder

# Test connectivité
nc -zv <ip> <port>          # test port TCP
nc -zvu <ip> <port>         # test port UDP
curl -v http://<ip>:<port>  # test HTTP avec détail

# DNS
nslookup <hostname>
dig <hostname>
dig @<dns-server> <hostname>

# Débit réseau
iperf3 -s                   # serveur
iperf3 -c <server-ip>       # client
```

### conntrack — saturation
```bash
# Nombre de connexions trackées
cat /proc/net/nf_conntrack | wc -l

# Limite conntrack
cat /proc/sys/net/netfilter/nf_conntrack_max

# Ratio utilisation
echo "$(cat /proc/net/nf_conntrack | wc -l) / $(cat /proc/sys/net/netfilter/nf_conntrack_max)"
# Si > 80% → risque perte connexions

# Augmenter via sysctl (temporaire)
sysctl -w net.netfilter.nf_conntrack_max=131072
# Permanent via MachineConfig sur OpenShift
```

---

## 🔧 Commandes OpenShift — Debug Réseau

### Debug NetworkPolicy
```bash
# Lister toutes les NetworkPolicies
oc get networkpolicy -A

# Détail d'une NetworkPolicy
oc describe networkpolicy <name> -n <namespace>

# Test connectivité depuis un pod
oc exec -it <pod> -n <namespace> -- nc -zv <target-service> <port>
oc exec -it <pod> -n <namespace> -- curl -v http://<service>:<port>

# DNS depuis un pod
oc exec -it <pod> -- nslookup kubernetes.default
oc exec -it <pod> -- cat /etc/resolv.conf
oc exec -it <pod> -- nslookup <service>.<namespace>.svc.cluster.local

# Capture réseau dans un pod
oc exec -it <pod> -- tcpdump -i eth0 -nn port <port>
```

### Debug OVN-Kubernetes
```bash
# Status OVN-Kubernetes
oc get pods -n openshift-ovn-kubernetes

# Logs ovnkube-node (par node)
oc logs -n openshift-ovn-kubernetes daemonset/ovnkube-node -c ovnkube-node

# OVN North Bound database (sur master node)
oc debug node/<master-node>
chroot /host
ovn-nbctl show                        # logical switches/routers
ovn-nbctl acl-list <switch>           # ACLs (= NetworkPolicies traduites)

# OVN South Bound database
ovn-sbctl show                        # état du datapath

# Vérifier MTU OVN
oc get network.operator cluster -o yaml | grep -i mtu
```

### Debug DNS (CoreDNS)
```bash
# Status CoreDNS
oc get pods -n openshift-dns
oc logs -n openshift-dns -l dns.operator.openshift.io/daemonset-dns

# Test DNS depuis un pod de debug
oc run debug-dns --image=busybox --rm -it -- nslookup kubernetes.default
oc run debug-dns --image=busybox --rm -it -- nslookup <service>.<ns>.svc.cluster.local

# Config DNS cluster
oc get dns.operator cluster -o yaml
```

### Debug Service/Route
```bash
# Vérifier endpoints d'un service
oc get endpoints <service> -n <namespace>
# Si EMPTY → pods du service ne matchent pas le selector

# Vérifier selector du service
oc describe service <service> | grep Selector
oc get pods -l <selector> -n <namespace>  # pods qui matchent

# Route OpenShift
oc get route -n <namespace>
oc describe route <route> | grep -A5 "TLS"
```

---

## 📈 PromQL — Debug Réseau via Prometheus

```promql
# Bande passante en réception par node (MB/s)
rate(node_network_receive_bytes_total{device!="lo"}[5m]) / 1024 / 1024

# Bande passante en émission par node (MB/s)
rate(node_network_transmit_bytes_total{device!="lo"}[5m]) / 1024 / 1024

# Erreurs réseau en réception
rate(node_network_receive_errs_total[5m])

# Erreurs réseau en émission
rate(node_network_transmit_errs_total[5m])

# Connexions TCP actives
node_netstat_Tcp_CurrEstab

# Saturation conntrack (> 80% = critique)
node_nf_conntrack_entries / node_nf_conntrack_entries_limit * 100

# Paquets droppés
rate(node_network_receive_drop_total[5m])
rate(node_network_transmit_drop_total[5m])

# CoreDNS latence (DNS lent = tout est lent)
histogram_quantile(0.99, rate(coredns_dns_request_duration_seconds_bucket[5m]))
# Seuil : > 100ms = problème DNS → impact toutes les apps
```

---

## 🚨 Scénarios incidents Réseau — Diagnostic

### Scénario 1 : NetworkPolicy bloque (cas réel Nokia O-RAN)
```
Symptôme : pod ne peut pas contacter un service
                    ↓
oc exec -it <pod> -- nc -zv <service> <port>
→ Connection refused OU timeout
                    ↓
Si timeout → NetworkPolicy bloque (DROP silencieux)
Si refused → service down ou mauvais port
                    ↓
oc get networkpolicy -n <namespace>
→ deny-all présent ? → besoin d'une policy explicite
                    ↓
Créer NetworkPolicy allow pour ce flux spécifique
                    ↓
Retester : nc -zv → Connection succeeded
```

### Scénario 2 : DNS résolution échoue
```
Symptôme : app ne peut pas contacter <service-name>
           mais l'IP directe fonctionne
                    ↓
oc exec -it <pod> -- nslookup <service>
→ NXDOMAIN ou timeout
                    ↓
oc get pods -n openshift-dns → CoreDNS pods Running ?
                    ↓
oc exec -it <pod> -- cat /etc/resolv.conf
→ nameserver pointe vers CoreDNS ClusterIP ?
                    ↓
Si CoreDNS KO → restart pods CoreDNS
```

### Scénario 3 : MTU mismatch (fréquent VXLAN/OVN)
```
Symptôme : connexions établies mais data transfer échoue
           fichiers petits ok, fichiers grands KO
                    ↓
tcpdump → paquets fragmentés
                    ↓
ip link show → MTU physique = 1500
oc get network.operator cluster → MTU cluster = 1400 (- overhead OVN)
                    ↓
Si MTU physique < MTU cluster → fragmentation
→ Ajuster MTU dans network.operator
```

---

## 🔗 Operators concernés

```
┌─────────────────────────────────────────────────────┐
│           Network Management sur OpenShift          │
│                                                     │
│  OVN-Kubernetes (CNI)                               │
│  └── ovnkube-master → OVN North/South Bound DB     │
│      ovnkube-node → DaemonSet sur chaque node      │
│      → NetworkPolicies → ACLs OVN                  │
│      → Services → Load Balancing OVN               │
│                                                     │
│  DNS Operator                                       │
│  └── CoreDNS DaemonSet                             │
│      → <svc>.<ns>.svc.cluster.local                │
│      → résolution DNS intra-cluster                │
│                                                     │
│  Ingress Operator (HAProxy)                         │
│  └── Routes → HAProxy → Services → Pods            │
│      → TLS termination / passthrough               │
│                                                     │
│  SR-IOV Operator (workloads RAN/HPC)               │
│  └── SriovNetworkNodePolicy → VFs DPDK             │
│      → bypass kernel network stack                 │
│      → latence < 10µs                             │
└─────────────────────────────────────────────────────┘
```

---

## 💡 Signal entretien BNP

> *"Sur la migration OCP 3.11→4.x O-RAN, le gRPC TLS port 50051 était bloqué après migration SDN vers OVN-Kubernetes — les NetworkPolicies SDN ne se comportent pas pareil sur OVN. J'ai diagnostiqué avec `nc -zv` depuis le pod VIAVI → timeout = DROP NetworkPolicy. J'ai réécrit toutes les NetworkPolicies namespace par namespace, validé avec tcpdump sur le pod Kafka pour confirmer la réception des paquets gRPC. Le pipeline VIAVI→Kafka était rétabli en 2h."*
