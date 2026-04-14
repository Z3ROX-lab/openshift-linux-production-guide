# Sécurité Linux — Hardening, SELinux, Audit, Accès

---

## 📐 Architecture Sécurité Linux sur OpenShift

```
┌─────────────────────────────────────────────────────────────────┐
│                    Security Stack OpenShift                     │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   Layer 1 : OS (RHCOS)                   │  │
│  │                                                          │  │
│  │  SELinux Enforcing ──► contexte sécurité chaque process  │  │
│  │  auditd ──► trace événements système                     │  │
│  │  sysctl hardening ──► paramètres kernel sécurisés        │  │
│  │  FIPS mode ──► chiffrement certifié NIST                 │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │               Layer 2 : Kubernetes/OpenShift             │  │
│  │                                                          │  │
│  │  SCC (Security Context Constraints) ──► politique pods   │  │
│  │  RBAC ──► qui peut faire quoi sur quels objets           │  │
│  │  audit-policy ──► logs API Server                        │  │
│  │  NetworkPolicy ──► isolation réseau                      │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                Layer 3 : Operators                       │  │
│  │                                                          │  │
│  │  Compliance Operator ──► NIST SP 800-53 / CIS scan       │  │
│  │  Falco ──► détection syscalls suspects runtime           │  │
│  │  Kyverno ──► admission policies (block/audit)            │  │
│  │  Vault ──► secrets + PKI                                 │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 1. Hardening Linux / RHCOS

### Principe RHCOS immuable
```
┌─────────────────────────────────────────────────────┐
│              RHCOS Hardening Flow                   │
│                                                     │
│  ❌ SSH + sysctl -w → temporaire, perdu au reboot   │
│  ❌ Modifier /etc/sysctl.conf → INTERDIT sur RHCOS  │
│                                                     │
│  ✅ MachineConfig → MCO → Ignition → rolling reboot │
│                                                     │
│  MachineConfig (YAML)                               │
│       │                                             │
│       ▼                                             │
│  MCO applique                                       │
│       │                                             │
│       ├── sysctl → /etc/sysctl.d/99-custom.conf    │
│       ├── systemd units → désactiver services      │
│       └── fichiers → /etc/ssh/sshd_config          │
│       │                                             │
│       ▼                                             │
│  rolling reboot node par node                       │
│  (respecte PodDisruptionBudget)                     │
└─────────────────────────────────────────────────────┘
```

### Sysctl hardening via MachineConfig
```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  name: 99-worker-sysctl-hardening
  labels:
    machineconfiguration.openshift.io/role: worker
spec:
  config:
    ignition:
      version: 3.2.0
    storage:
      files:
        - path: /etc/sysctl.d/99-hardening.conf
          mode: 0644
          contents:
            source: data:,net.ipv4.tcp_syncookies%3D1%0Anet.ipv4.ip_forward%3D0%0Anet.ipv4.conf.all.rp_filter%3D1%0Akernel.dmesg_restrict%3D1%0Akernel.kptr_restrict%3D2%0Akernel.randomize_va_space%3D2
    systemd:
      units:
        - name: bluetooth.service
          enabled: false
        - name: chronyd.service
          enabled: true
```

### Sysctl paramètres clés

| Paramètre | Valeur | Protection |
|-----------|--------|-----------|
| `net.ipv4.tcp_syncookies` | 1 | SYN flood |
| `net.ipv4.ip_forward` | 0 | Anti-routing non autorisé |
| `net.ipv4.conf.all.rp_filter` | 1 | Anti-spoofing IP |
| `net.ipv6.conf.all.disable_ipv6` | 1 | Désactive IPv6 si inutilisé |
| `kernel.dmesg_restrict` | 1 | Cache dmesg aux non-root |
| `kernel.kptr_restrict` | 2 | Cache adresses kernel |
| `kernel.randomize_va_space` | 2 | ASLR activé |
| `net.netfilter.nf_conntrack_max` | 131072 | Anti-saturation conntrack |

---

## 2. SELinux

### Architecture SELinux

```
┌─────────────────────────────────────────────────────┐
│                SELinux sur RHCOS                    │
│                                                     │
│  Chaque objet a un LABEL SELinux :                  │
│  user:role:type:level                               │
│                                                     │
│  Exemples :                                         │
│  /etc/passwd → system_u:object_r:passwd_file_t:s0  │
│  httpd process → system_u:system_r:httpd_t:s0      │
│                                                     │
│  Règle : httpd_t PEUT lire passwd_file_t ?          │
│  → Policy dit NON → DENIED → log AVC               │
│                                                     │
│  Sur OpenShift :                                    │
│  Container ──► SCC ──► SELinux options              │
│  Namespace ──► MCS label unique (s0:c123,c456)     │
│  → isolation entre namespaces                      │
└─────────────────────────────────────────────────────┘
```

### 3 modes SELinux

| Mode | Comportement | Usage |
|------|-------------|-------|
| `Enforcing` | Bloque + loggue violations | ✅ Production (RHCOS par défaut) |
| `Permissive` | Loggue uniquement | Debug temporaire |
| `Disabled` | SELinux off | ❌ Jamais en prod |

### Commandes Linux SELinux
```bash
# Mode actuel
getenforce
sestatus

# Contexte SELinux d'un fichier
ls -Z /etc/passwd
# → system_u:object_r:passwd_file_t:s0

# Contexte SELinux d'un process
ps -eZ | grep httpd
# → system_u:system_r:httpd_t:s0

# Violations SELinux récentes
ausearch -m AVC -ts recent
journalctl _AUDIT_TYPE=AVC | tail -20

# Suggérer une règle pour autoriser
audit2allow -a
audit2why -a  # expliquer pourquoi c'est bloqué
```

### SELinux sur OpenShift

```bash
# SCC disponibles
oc get scc

# SCC d'un pod
oc get pod <pod> -o yaml | grep -A5 securityContext

# SCC assignée à un service account
oc get rolebinding -n <namespace> | grep scc

# Debug SELinux pod
oc debug node/<node>
chroot /host
ausearch -m AVC -ts recent | grep <container-id>

# Vérifier MCS label namespace
oc get namespace <ns> -o yaml | grep openshift.io/sa.scc
```

### SCC — Hiérarchie des permissions

```
┌─────────────────────────────────────────────────────┐
│              SCC Hierarchy (restrictive → permissive)│
│                                                     │
│  restricted (défaut)                                │
│  → runAsNonRoot: true                              │
│  → SELinux: MustRunAs                              │
│  → Capabilities: drop ALL                         │
│       │                                            │
│       ▼                                            │
│  restricted-v2                                     │
│  → + seccompProfile RuntimeDefault                │
│       │                                            │
│       ▼                                            │
│  nonroot                                           │
│  → runAsNonRoot: true                              │
│  → SELinux: RunAsAny                              │
│       │                                            │
│       ▼                                            │
│  anyuid                                            │
│  → runAsUser: RunAsAny (peut être root)            │
│       │                                            │
│       ▼                                            │
│  privileged ← ❌ JAMAIS pour workloads normaux     │
│  → tout autorisé                                   │
└─────────────────────────────────────────────────────┘
```

---

## 3. Audit Linux / OpenShift

### auditd — Audit Linux natif
```bash
# Status auditd
systemctl status auditd

# Règles actives
auditctl -l

# Ajouter une règle de surveillance
auditctl -w /etc/passwd -p rwa -k passwd_changes
# -w = watch, -p = permissions (r/w/a/x), -k = key

# Chercher par clé
ausearch -k passwd_changes

# Rapport résumé
aureport --summary
aureport --auth  # tentatives d'authentification
aureport --login # connexions
```

### audit-policy OpenShift — API Server

```yaml
# Niveaux d'audit
# None      → ne loggue pas
# Metadata  → loggue metadata (user, resource, verb) sans body
# Request   → loggue metadata + request body
# RequestResponse → loggue tout (verbose)

apiVersion: audit.k8s.io/v1
kind: Policy
rules:
  # Loggue toutes les opérations sur les secrets
  - level: RequestResponse
    resources:
    - group: ""
      resources: ["secrets"]

  # Loggue metadata pour les pods
  - level: Metadata
    resources:
    - group: ""
      resources: ["pods"]

  # Ne loggue pas les health checks
  - level: None
    nonResourceURLs:
      - "/healthz"
      - "/readyz"
      - "/livez"

  # Ne loggue pas les system components
  - level: None
    users:
      - "system:kube-proxy"
      - "system:kube-scheduler"
```

### Récupérer logs audit OpenShift
```bash
# Logs API Server audit
oc adm node-logs <master-node> --path=openshift-apiserver/audit.log | tail -50

# Filtrer par verb et resource
oc adm node-logs <master> --path=openshift-apiserver/audit.log | \
  jq 'select(.verb=="delete" and .objectRef.resource=="secrets")'

# Via Loki (Console OCP → Observe → Logs)
{log_type="audit"} | json | verb="delete" | objectRef_resource="secrets"

# Via ClusterLogForwarder → Splunk (cas GTT)
# → règles de corrélation sur accès secrets + élévations privilèges
```

---

## 4. Gestion des accès

### SSH Hardening (RHCOS via MachineConfig)
```yaml
# MachineConfig SSH hardening
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  name: 99-ssh-hardening
spec:
  config:
    storage:
      files:
        - path: /etc/ssh/sshd_config.d/99-hardening.conf
          mode: 0600
          contents:
            source: data:,PermitRootLogin%20no%0APasswordAuthentication%20no%0AMaxAuthTries%203%0AClientAliveInterval%20300
```

### Accès node en production — bonne pratique OpenShift
```bash
# ✅ CORRECT — shell temporaire sécurisé
oc debug node/<node>
chroot /host
# → shell dans le namespace du node
# → accès au système de fichiers hôte
# → pod debug supprimé à la fin

# ✅ CORRECT — logs système sans SSH
oc adm node-logs <node> -u kubelet
oc adm node-logs <node> --path=journal

# ❌ INCORRECT — SSH direct sur RHCOS
ssh core@<node-ip>
# → RHCOS peut avoir SSH désactivé en prod
# → pas de trace dans audit OpenShift
# → viole le principe "tout passe par l'API"
```

### RBAC OpenShift — Principe moindre privilège
```bash
# Voir les droits d'un user
oc auth can-i --list --as=<user>
oc auth can-i get pods --as=<user> -n <namespace>

# ClusterRoles disponibles
oc get clusterrole | grep -v "system:"

# Assigner un role
oc adm policy add-role-to-user edit <user> -n <namespace>
oc adm policy add-cluster-role-to-user cluster-reader <user>

# Voir les RoleBindings
oc get rolebinding -n <namespace> -o wide
oc get clusterrolebinding | grep <user>

# Qui peut faire quoi sur les secrets ?
oc policy who-can get secret -n <namespace>
```

---

## 5. Compliance Operator — NIST SP 800-53 / CIS

### Architecture Compliance Operator

```
┌─────────────────────────────────────────────────────┐
│            Compliance Operator Flow                 │
│                                                     │
│  ScanSetting (fréquence, nodes cibles)              │
│       +                                             │
│  ScanSettingBinding (profil à appliquer)            │
│       │                                             │
│       ▼                                             │
│  ComplianceScan (scan lancé)                        │
│       │                                             │
│       ▼                                             │
│  ComplianceSuite (résultat global)                  │
│       │                                             │
│       ▼                                             │
│  ComplianceCheckResult (détail par règle)           │
│  → PASS / FAIL / INFO / NOT-APPLICABLE             │
│       │                                             │
│       ▼                                             │
│  ComplianceRemediation (fix automatique possible)   │
│  → applique MachineConfig automatiquement          │
└─────────────────────────────────────────────────────┘
```

```bash
# Profils disponibles
oc get profile.compliance -n openshift-compliance

# Lancer un scan NIST SP 800-53
cat <<EOF | oc apply -f -
apiVersion: compliance.openshift.io/v1alpha1
kind: ScanSettingBinding
metadata:
  name: nist-scan
  namespace: openshift-compliance
spec:
  profiles:
    - name: ocp4-moderate
      kind: Profile
      apiGroup: compliance.openshift.io/v1alpha1
  settingsRef:
    name: default
    kind: ScanSetting
    apiGroup: compliance.openshift.io/v1alpha1
EOF

# Voir résultats
oc get compliancecheckresult -n openshift-compliance | grep FAIL

# Appliquer les remediations automatiques
oc get complianceremediation -n openshift-compliance
oc patch complianceremediation <name> -n openshift-compliance \
  --type=merge -p '{"spec":{"apply":true}}'
```

---

## 📊 Tableau récap — Linux vs OpenShift Sécurité

| Concept | Linux | OpenShift | Operator |
|---------|-------|-----------|----------|
| Hardening OS | sysctl + /etc/sysctl.conf | MachineConfig sysctl | MCO |
| SELinux | getenforce / ausearch | SCC + oc get pod securityContext | — |
| Audit syscalls | auditd / auditctl | audit-policy API Server | — |
| Accès node | SSH direct | oc debug node | — |
| Conformité NIST | OpenSCAP / scap-security-guide | Compliance Operator | Compliance Op |
| Runtime security | auditd AVC | Falco DaemonSet syscalls | Falco |
| Admission control | AppArmor / seccomp | Kyverno / OPA Gatekeeper | Kyverno |
| Secrets | /etc/shadow, env vars | Vault + ExternalSecret | Vault |
| Accès control | sudo / PAM | RBAC + SCC | — |
| Logs audit | /var/log/audit/audit.log | ClusterLogForwarder → SIEM | Cluster Logging Op |

---

## 💡 Signal entretien BNP

> *"Sur Nokia Cloud RAN, le hardening passait par MachineConfig + Compliance Operator avec profil NIST SP 800-53. Le Compliance Operator scannait chaque node et remontait les violations dans des ComplianceCheckResult — on avait une PrometheusRule qui alertait sur les scores de conformité. Sur GTT, les logs audit API Server étaient forwardés via ClusterLogForwarder vers Splunk on-prem SIEM avec des règles de corrélation sur les accès aux secrets et élévations de privilèges — requis pour la conformité données classifiées C1-C5."*
