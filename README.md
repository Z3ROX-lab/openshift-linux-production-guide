# openshift-linux-production-guide

> **Linux expertise contextualised for OpenShift/RHCOS production environments**  
> By [@Z3R0X](https://github.com/Z3ROX-lab) — Cloud Native Security Architect | OpenShift Platform Lead

---

## 🎯 Objectif

Ce guide couvre l'expertise Linux **dans le contexte OpenShift/RHCOS** :
- On ne modifie pas l'OS directement (RHCOS est immuable)
- Le tuning passe par **MachineConfig/MCO**
- Le debug passe par **Prometheus/Console OCP** avant SSH
- La sécurité passe par **SELinux/SCC/Compliance Operator**

> **Philosophie production :** SSH sur un node = dernier recours. Prometheus/Grafana d'abord, `oc describe` ensuite, `oc debug node` si vraiment nécessaire.

---

## 📐 Architecture de référence

```
┌─────────────────────────────────────────────────────────────────┐
│                    OpenShift Cluster                            │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   Control Plane                         │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐             │   │
│  │  │ master-1 │  │ master-2 │  │ master-3 │             │   │
│  │  │  RHCOS   │  │  RHCOS   │  │  RHCOS   │             │   │
│  │  │  etcd    │  │  etcd    │  │  etcd    │             │   │
│  │  └──────────┘  └──────────┘  └──────────┘             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   Worker Nodes                          │   │
│  │  ┌──────────────────────────────────────────────────┐  │   │
│  │  │  MachineConfigPool: worker                       │  │   │
│  │  │  ┌──────────┐  ┌──────────┐  ┌──────────┐       │  │   │
│  │  │  │ worker-1 │  │ worker-2 │  │ worker-3 │       │  │   │
│  │  │  │  RHCOS   │  │  RHCOS   │  │  RHCOS   │       │  │   │
│  │  │  │  CRI-O   │  │  CRI-O   │  │  CRI-O   │       │  │   │
│  │  │  │  OVN-K8s │  │  OVN-K8s │  │  OVN-K8s │       │  │   │
│  │  │  └──────────┘  └──────────┘  └──────────┘       │  │   │
│  │  └──────────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Operators (MCO/NTO/Compliance)             │   │
│  │  MCO ──► MachineConfig ──► Ignition ──► rolling reboot  │   │
│  │  NTO ──► PerformanceProfile ──► kernel-rt + HugePages   │   │
│  │  Compliance Op ──► ScanSetting ──► ComplianceCheckResult│   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📋 Workflow debug production

```
┌─────────────────────────────────────────────────────┐
│           PROBLÈME DÉTECTÉ EN PRODUCTION            │
└─────────────────────┬───────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────┐
│  ÉTAPE 1 : Grafana/Console OCP                      │
│  Observe → Dashboards → Node Exporter / etcd        │
│  → Identifier node/pod suspect                      │
└─────────────────────┬───────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────┐
│  ÉTAPE 2 : PromQL ciblé                             │
│  Observe → Metrics → requête sur node/pod           │
│  → Confirmer CPU/RAM/IO/réseau                      │
└─────────────────────┬───────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────┐
│  ÉTAPE 3 : oc adm top / oc describe                 │
│  oc adm top nodes                                   │
│  oc describe node/<node>                            │
│  oc describe pod/<pod>                              │
└─────────────────────┬───────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────┐
│  ÉTAPE 4 : oc logs / oc exec                        │
│  oc logs <pod> --previous                           │
│  oc exec -it <pod> -- bash                          │
└─────────────────────┬───────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────┐
│  ÉTAPE 5 : oc debug node (DERNIER RECOURS)          │
│  oc debug node/<node>                               │
│  chroot /host                                       │
│  → dmesg, journalctl, crictl                        │
└─────────────────────────────────────────────────────┘
```

---

## 📚 Sections

| Section | Contenu | Niveau |
|---------|---------|--------|
| [01 - Debug Système](./01-debug-system/) | CPU, Mémoire, IO, Réseau | ⭐⭐⭐ |
| [02 - Observabilité](./02-observability/) | Prometheus, Grafana, Console OCP | ⭐⭐⭐ |
| [03 - Sécurité Linux](./03-security/) | Hardening, SELinux, Audit, Accès | ⭐⭐⭐ |
| [04 - Kernel Tuning](./04-kernel-tuning/) | RT kernel, HugePages, CPU pinning, NUMA | ⭐⭐⭐ |
| [05 - Scripting](./05-scripting/) | Bash, Python, Ansible/Jinja2 | ⭐⭐ |

---

## 🔑 Principe fondamental RHCOS

```
┌─────────────────────────────────────────────────────┐
│              RHCOS = OS IMMUABLE                    │
│                                                     │
│  ❌ SSH + yum install → INTERDIT                    │
│  ❌ Modifier /etc/ directement → INTERDIT           │
│  ❌ Installer packages manuellement → INTERDIT      │
│                                                     │
│  ✅ MachineConfig → MCO → Ignition → reboot        │
│  ✅ oc debug node → shell temporaire               │
│  ✅ Operators → gèrent l'OS de façon déclarative   │
└─────────────────────────────────────────────────────┘
```

---

## 🏷️ Tags

`openshift` `kubernetes` `linux` `rhcos` `mco` `production` `mcо` `debug` `security` `kernel-tuning` `selinux` `prometheus` `grafana` `bnp` `telecom` `cloud-native`
