# Bash Scripting — OpenShift & Linux Production

---

## 📐 Bash sur OpenShift — Contexte

```
┌─────────────────────────────────────────────────────────────────┐
│                  Bash sur OpenShift                             │
│                                                                 │
│  3 usages principaux :                                          │
│                                                                 │
│  1. Scripts d'administration cluster                            │
│     → oc commands + parsing JSON/YAML                          │
│     → approbation CSRs, drain nodes, backup etcd               │
│                                                                 │
│  2. Ansible playbooks (Jinja2 + Bash tasks)                     │
│     → déploiement infrastructure                               │
│     → post-install operators                                    │
│                                                                 │
│  3. CI/CD pipelines (GitHub Actions / GitLab CI)                │
│     → build + scan + deploy                                     │
│     → gate-based upgrade                                        │
└─────────────────────────────────────────────────────────────────┘
```

---

## 1. Bases Bash — Rappels essentiels

### Variables et substitution
```bash
# Variables
NAME="openshift"
VERSION="4.16"
CLUSTER="${NAME}-${VERSION}"

# Variables d'environnement
export KUBECONFIG=/home/user/.kube/config
echo $KUBECONFIG

# Valeur par défaut si variable vide
NAMESPACE=${NAMESPACE:-"default"}
TIMEOUT=${TIMEOUT:-"300"}

# Substitution de commande
NODE_COUNT=$(oc get nodes --no-headers | wc -l)
DATE=$(date +%Y%m%d-%H%M%S)
```

### Conditions
```bash
# Test fichier
if [[ -f "/path/to/file" ]]; then
  echo "fichier existe"
fi

# Test variable vide
if [[ -z "$VAR" ]]; then
  echo "variable vide"
fi

# Test code retour commande
if oc get node $NODE &>/dev/null; then
  echo "node existe"
else
  echo "node introuvable"
fi

# Opérateurs
[[ "$A" == "$B" ]]   # égalité string
[[ "$A" != "$B" ]]   # différence
[[ $N -eq 0 ]]       # égalité numérique
[[ $N -gt 5 ]]       # supérieur
```

### Boucles
```bash
# For sur liste
for NODE in node-1 node-2 node-3; do
  echo "Processing $NODE"
  oc describe node $NODE
done

# For sur output commande
for POD in $(oc get pods -n myapp --no-headers -o custom-columns=NAME:.metadata.name); do
  echo "Pod: $POD"
done

# While avec compteur
COUNT=0
while [[ $COUNT -lt 10 ]]; do
  echo "Attempt $COUNT"
  COUNT=$((COUNT + 1))
  sleep 5
done

# Until — attendre condition
until oc get node $NODE | grep -q "Ready"; do
  echo "Waiting for node $NODE..."
  sleep 10
done
```

### Fonctions
```bash
# Définition
log() {
  echo "[$(date +%Y-%m-%d\ %H:%M:%S)] $1"
}

check_oc() {
  if ! command -v oc &>/dev/null; then
    log "ERROR: oc CLI not found"
    exit 1
  fi
}

# Appel
log "Starting deployment"
check_oc
```

---

## 2. Scripts OpenShift — Patterns courants

### Approbation CSRs (cas réel Nokia UPI)
```bash
#!/bin/bash
# approve-csrs.sh — approuve les CSRs en attente
# Utilisé lors du déploiement UPI OpenShift

set -euo pipefail

TIMEOUT=${1:-600}   # timeout en secondes (défaut 10min)
INTERVAL=10

log() { echo "[$(date +%H:%M:%S)] $1"; }

log "Starting CSR approval loop (timeout: ${TIMEOUT}s)"

START=$(date +%s)
while true; do
  # Récupérer CSRs en attente
  PENDING=$(oc get csr --no-headers | grep -c "Pending" || true)

  if [[ $PENDING -gt 0 ]]; then
    log "Found $PENDING pending CSR(s) — approving..."
    oc get csr -o name | xargs oc adm certificate approve
    log "Approved $PENDING CSR(s)"
  else
    log "No pending CSRs"
  fi

  # Vérifier si tous les nodes sont Ready
  NOT_READY=$(oc get nodes --no-headers | grep -vc "Ready" || true)
  if [[ $NOT_READY -eq 0 ]]; then
    log "✅ All nodes Ready — exiting"
    exit 0
  fi

  # Vérifier timeout
  ELAPSED=$(( $(date +%s) - START ))
  if [[ $ELAPSED -gt $TIMEOUT ]]; then
    log "❌ Timeout after ${TIMEOUT}s — some nodes still not Ready"
    oc get nodes
    exit 1
  fi

  sleep $INTERVAL
done
```

### Backup etcd (MCO/PRA)
```bash
#!/bin/bash
# etcd-backup.sh — backup etcd OpenShift
# À planifier en cron ou dans un CronJob Kubernetes

set -euo pipefail

BACKUP_DIR="/backup/etcd"
DATE=$(date +%Y%m%d-%H%M%S)
BACKUP_FILE="${BACKUP_DIR}/etcd-${DATE}.db"
RETENTION_DAYS=${RETENTION_DAYS:-7}

log() { echo "[$(date +%Y-%m-%d\ %H:%M:%S)] $1"; }

# Créer répertoire backup
mkdir -p "$BACKUP_DIR"

log "Starting etcd backup → $BACKUP_FILE"

# Backup via etcdctl
ETCDCTL_API=3 etcdctl snapshot save "$BACKUP_FILE" \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/static-pod-resources/etcd-certs/configmaps/etcd-serving-ca/ca-bundle.crt \
  --cert=/etc/kubernetes/static-pod-resources/etcd-certs/secrets/etcd-all-certs/etcd-peer-$(hostname).crt \
  --key=/etc/kubernetes/static-pod-resources/etcd-certs/secrets/etcd-all-certs/etcd-peer-$(hostname).key

# Vérifier le backup
ETCDCTL_API=3 etcdctl snapshot status "$BACKUP_FILE" -w table
log "✅ Backup completed: $BACKUP_FILE"

# Rotation — supprimer backups > RETENTION_DAYS
log "Cleaning backups older than ${RETENTION_DAYS} days..."
find "$BACKUP_DIR" -name "etcd-*.db" -mtime +$RETENTION_DAYS -delete
log "Retention cleanup done"

# Lister les backups disponibles
log "Available backups:"
ls -lh "$BACKUP_DIR"
```

### Gate-based upgrade check (cas réel Nokia)
```bash
#!/bin/bash
# preflight-check.sh — vérifie le cluster avant upgrade OCP

set -euo pipefail

CLUSTER=${1:-"default"}
EXIT_CODE=0

log()   { echo "[INFO]  $1"; }
error() { echo "[ERROR] $1"; EXIT_CODE=1; }
ok()    { echo "[OK]    $1"; }

log "=== Preflight checks for cluster: $CLUSTER ==="

# 1. Nodes Ready
log "Checking nodes..."
NOT_READY=$(oc get nodes --no-headers | grep -v " Ready" | wc -l)
if [[ $NOT_READY -gt 0 ]]; then
  error "$NOT_READY node(s) not Ready:"
  oc get nodes | grep -v Ready
else
  ok "All nodes Ready"
fi

# 2. Operators Available
log "Checking cluster operators..."
DEGRADED=$(oc get co --no-headers | awk '{print $3,$4,$5}' | grep -c "False\|True" || true)
if [[ $DEGRADED -gt 0 ]]; then
  error "$DEGRADED operator(s) degraded:"
  oc get co | grep -v "True.*False.*False"
else
  ok "All operators Available"
fi

# 3. MachineConfigPools Updated
log "Checking MachineConfigPools..."
NOT_UPDATED=$(oc get mcp --no-headers | grep -vc "True.*False.*False" || true)
if [[ $NOT_UPDATED -gt 0 ]]; then
  error "$NOT_UPDATED MachineConfigPool(s) not Updated:"
  oc get mcp
else
  ok "All MCPs Updated"
fi

# 4. etcd health
log "Checking etcd..."
UNHEALTHY=$(oc get pods -n openshift-etcd --no-headers | grep -vc "Running" || true)
if [[ $UNHEALTHY -gt 0 ]]; then
  error "etcd pods not Running"
  oc get pods -n openshift-etcd
else
  ok "etcd pods Running"
fi

# 5. Résumé
echo ""
if [[ $EXIT_CODE -eq 0 ]]; then
  log "✅ All preflight checks PASSED — safe to upgrade"
else
  log "❌ Preflight checks FAILED — DO NOT upgrade"
fi

exit $EXIT_CODE
```

### Drain node proprement
```bash
#!/bin/bash
# drain-node.sh — drain + cordon un node OpenShift

set -euo pipefail

NODE=${1:?"Usage: $0 <node-name>"}

log() { echo "[$(date +%H:%M:%S)] $1"; }

log "Cordoning node: $NODE"
oc adm cordon $NODE

log "Draining node: $NODE"
oc adm drain $NODE \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --force \
  --timeout=300s

log "✅ Node $NODE drained successfully"
log "Verify: oc get node $NODE"
oc get node $NODE
```

---

## 3. Parsing JSON/YAML avec jq

```bash
# jq est indispensable pour parser la sortie oc -o json

# Nom de tous les pods Running
oc get pods -A -o json | jq -r '.items[] | select(.status.phase=="Running") | .metadata.name'

# CPU limits de tous les containers
oc get pods -A -o json | jq -r '
  .items[] |
  .metadata.name as $pod |
  .spec.containers[] |
  [$pod, .name, (.resources.limits.cpu // "none")] |
  join(" | ")
'

# Nodes avec leur version kernel
oc get nodes -o json | jq -r '.items[] | [.metadata.name, .status.nodeInfo.kernelVersion] | join(" → ")'

# Images utilisées par les pods
oc get pods -A -o json | jq -r '.items[].spec.containers[].image' | sort -u

# Trouver pods sans limits
oc get pods -A -o json | jq -r '
  .items[] |
  select(.spec.containers[].resources.limits == null) |
  [.metadata.namespace, .metadata.name] | join("/")
'
```

---

## 4. Bash dans les pipelines CI/CD

### GitLab CI — script Bash
```yaml
# .gitlab-ci.yml
stages:
  - build
  - scan
  - deploy

scan-image:
  stage: scan
  script:
    - |
      # Script Bash inline dans GitLab CI
      IMAGE="harbor.internal/myapp:${CI_COMMIT_SHA}"

      echo "Scanning image: $IMAGE"
      trivy image --exit-code 1 --severity CRITICAL "$IMAGE"

      if [[ $? -ne 0 ]]; then
        echo "❌ Critical CVEs found — blocking deployment"
        exit 1
      fi
      echo "✅ No critical CVEs"
```

### GitHub Actions — script Bash
```yaml
# .github/workflows/deploy.yml
- name: Preflight checks
  run: |
    chmod +x scripts/preflight-check.sh
    ./scripts/preflight-check.sh ${{ env.CLUSTER_NAME }}

- name: Approve CSRs
  run: |
    for CSR in $(oc get csr --no-headers | grep Pending | awk '{print $1}'); do
      oc adm certificate approve $CSR
    done
```

---

## 📊 Tableau récap — Bash patterns OpenShift

| Tâche | Pattern Bash | Commande oc |
|-------|-------------|-------------|
| Approbation CSRs | boucle until + grep Pending | `oc get csr -o name \| xargs oc adm certificate approve` |
| Attendre node Ready | until + grep Ready | `oc wait node/<n> --for=condition=Ready --timeout=300s` |
| Backup etcd | etcdctl snapshot save | `oc exec -n openshift-etcd <pod> -- etcdctl snapshot save` |
| Drain node | oc adm drain | `oc adm drain <node> --ignore-daemonsets --force` |
| Preflight upgrade | check nodes + operators + MCPs | `oc get co \| oc get mcp \| oc get nodes` |
| Parser output | `oc get -o json \| jq` | `oc get pods -o jsonpath='{.items[*].metadata.name}'` |
| Attendre pod Ready | until + oc get pod | `oc wait pod/<p> --for=condition=Ready --timeout=120s` |

---

## 💡 Tips

- Toujours utiliser `set -euo pipefail` en début de script production — arrête le script sur erreur, variable non définie, ou pipe cassé
- Préférer `oc wait --for=condition=Ready` à une boucle `sleep` manuelle — plus fiable et plus propre
- `jq` est indispensable pour parser `oc get -o json` — ne jamais parser du YAML/JSON avec `grep` ou `awk`
- Dans les pipelines CI/CD, externaliser les scripts Bash dans des fichiers `.sh` versionnés plutôt que des scripts inline YAML — plus testable et réutilisable
