# Python Scripting — OpenShift & Linux Production

---

## 📐 Python sur OpenShift — Contexte

```
┌─────────────────────────────────────────────────────────────────┐
│                  Python sur OpenShift                           │
│                                                                 │
│  3 usages principaux :                                          │
│                                                                 │
│  1. Kubernetes Python client (kubernetes SDK)                   │
│     → interaction API OpenShift/Kubernetes                     │
│     → automation avancée (impossible en Bash)                  │
│                                                                 │
│  2. Scripts PKI / IAM / certificats                             │
│     → génération certs, rotation, validation                   │
│     → intégration Vault API                                     │
│                                                                 │
│  3. Agents IA / GitHub Actions                                  │
│     → Anthropic API, LLM Guard                                 │
│     → tech watch, dashboards                                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## 1. Kubernetes Python Client

### Installation
```bash
pip install kubernetes openshift-client
# ou
pip install kubernetes --break-system-packages
```

### Connexion au cluster
```python
from kubernetes import client, config

# Depuis kubeconfig local (~/.kube/config)
config.load_kube_config()

# Depuis un pod (in-cluster)
config.load_incluster_config()

# API clients
v1 = client.CoreV1Api()           # pods, nodes, namespaces, services
apps_v1 = client.AppsV1Api()      # deployments, daemonsets
custom = client.CustomObjectsApi() # CRDs (MachineConfig, etc.)
```

### Lister les nodes
```python
from kubernetes import client, config

config.load_kube_config()
v1 = client.CoreV1Api()

nodes = v1.list_node()
for node in nodes.items:
    name = node.metadata.name
    # Condition Ready
    ready = next(
        (c.status for c in node.status.conditions if c.type == "Ready"),
        "Unknown"
    )
    # Version kernel
    kernel = node.status.node_info.kernel_version
    print(f"{name:40} Ready:{ready:8} Kernel:{kernel}")
```

### Approuver les CSRs (version Python)
```python
from kubernetes import client, config
import time

config.load_kube_config()
certs = client.CertificatesV1Api()

def approve_pending_csrs():
    """Approuve tous les CSRs en attente."""
    csrs = certs.list_certificate_signing_request()
    approved = 0

    for csr in csrs.items:
        # Vérifier si en attente
        is_approved = any(
            c.type == "Approved"
            for c in (csr.status.conditions or [])
        )

        if not is_approved:
            # Construire l'approbation
            approval = client.V1CertificateSigningRequest(
                status=client.V1CertificateSigningRequestStatus(
                    conditions=[
                        client.V1CertificateSigningRequestCondition(
                            type="Approved",
                            status="True",
                            reason="AutoApproved",
                            message="Approved by automation script"
                        )
                    ]
                )
            )

            certs.replace_certificate_signing_request_approval(
                csr.metadata.name,
                approval
            )
            print(f"✅ Approved CSR: {csr.metadata.name}")
            approved += 1

    return approved

# Boucle d'approbation
while True:
    count = approve_pending_csrs()
    if count == 0:
        print("No pending CSRs")
    time.sleep(10)
```

### Vérifier la santé des pods
```python
from kubernetes import client, config
from datetime import datetime, timezone

config.load_kube_config()
v1 = client.CoreV1Api()

def check_pods_health(namespace="default"):
    """Retourne les pods non-Running avec leur raison."""
    pods = v1.list_namespaced_pod(namespace)
    issues = []

    for pod in pods.items:
        phase = pod.status.phase

        if phase not in ["Running", "Succeeded"]:
            # Récupérer raison si container terminé
            reason = phase
            for cs in (pod.status.container_statuses or []):
                if cs.state.waiting:
                    reason = cs.state.waiting.reason
                elif cs.state.terminated:
                    reason = cs.state.terminated.reason

            issues.append({
                "name": pod.metadata.name,
                "namespace": namespace,
                "phase": phase,
                "reason": reason,
                "restarts": sum(
                    cs.restart_count
                    for cs in (pod.status.container_statuses or [])
                )
            })

    return issues

# Usage
issues = check_pods_health("my-namespace")
for pod in issues:
    print(f"⚠️  {pod['namespace']}/{pod['name']} → {pod['reason']} (restarts: {pod['restarts']})")
```

---

## 2. Scripts PKI / Certificats

### Générer un certificat TLS avec Python
```python
from cryptography import x509
from cryptography.x509.oid import NameOID
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import rsa
from datetime import datetime, timedelta, timezone
import ipaddress

def generate_tls_cert(
    common_name: str,
    san_dns: list[str] = None,
    san_ips: list[str] = None,
    validity_days: int = 365
):
    """Génère une clé privée + certificat auto-signé."""

    # Générer clé privée RSA 4096
    private_key = rsa.generate_private_key(
        public_exponent=65537,
        key_size=4096,
    )

    # Subject
    subject = issuer = x509.Name([
        x509.NameAttribute(NameOID.COMMON_NAME, common_name),
        x509.NameAttribute(NameOID.ORGANIZATION_NAME, "MyOrg"),
    ])

    # SANs (Subject Alternative Names)
    san_list = []
    for dns in (san_dns or []):
        san_list.append(x509.DNSName(dns))
    for ip in (san_ips or []):
        san_list.append(x509.IPAddress(ipaddress.IPv4Address(ip)))

    # Construire le certificat
    cert = (
        x509.CertificateBuilder()
        .subject_name(subject)
        .issuer_name(issuer)
        .public_key(private_key.public_key())
        .serial_number(x509.random_serial_number())
        .not_valid_before(datetime.now(timezone.utc))
        .not_valid_after(datetime.now(timezone.utc) + timedelta(days=validity_days))
        .add_extension(x509.SubjectAlternativeName(san_list), critical=False)
        .add_extension(
            x509.BasicConstraints(ca=False, path_length=None),
            critical=True
        )
        .sign(private_key, hashes.SHA256())
    )

    return private_key, cert

# Usage
key, cert = generate_tls_cert(
    common_name="keycloak.apps.cluster.local",
    san_dns=["keycloak.apps.cluster.local", "keycloak"],
    san_ips=["192.168.1.100"],
    validity_days=365
)

# Sauvegarder
with open("keycloak.key", "wb") as f:
    f.write(key.private_bytes(
        serialization.Encoding.PEM,
        serialization.PrivateFormat.TraditionalOpenSSL,
        serialization.NoEncryption()
    ))

with open("keycloak.crt", "wb") as f:
    f.write(cert.public_bytes(serialization.Encoding.PEM))

print("✅ Certificate generated")
```

### Vérifier expiration des certificats
```python
from cryptography import x509
from cryptography.hazmat.backends import default_backend
from datetime import datetime, timezone
import ssl
import socket

def check_cert_expiry(hostname: str, port: int = 443) -> dict:
    """Vérifie l'expiration d'un certificat TLS via connexion SSL."""
    ctx = ssl.create_default_context()
    ctx.check_hostname = False
    ctx.verify_mode = ssl.CERT_NONE

    with socket.create_connection((hostname, port), timeout=5) as sock:
        with ctx.wrap_socket(sock, server_hostname=hostname) as ssock:
            cert_der = ssock.getpeercert(binary_form=True)

    cert = x509.load_der_x509_certificate(cert_der, default_backend())
    expiry = cert.not_valid_after_utc
    now = datetime.now(timezone.utc)
    days_remaining = (expiry - now).days

    return {
        "hostname": hostname,
        "expiry": expiry.strftime("%Y-%m-%d"),
        "days_remaining": days_remaining,
        "status": "⚠️ EXPIRING SOON" if days_remaining < 30 else "✅ OK"
    }

# Vérifier plusieurs endpoints OpenShift
endpoints = [
    ("api.cluster.local", 6443),
    ("keycloak.apps.cluster.local", 443),
    ("harbor.cluster.local", 443),
]

for host, port in endpoints:
    try:
        result = check_cert_expiry(host, port)
        print(f"{result['status']} {result['hostname']:40} expires: {result['expiry']} ({result['days_remaining']} days)")
    except Exception as e:
        print(f"❌ ERROR {host}: {e}")
```

---

## 3. Intégration Vault API

```python
import hvac
import os

# Connexion Vault
client = hvac.Client(
    url=os.environ.get("VAULT_ADDR", "https://vault.cluster.local:8200"),
    token=os.environ.get("VAULT_TOKEN"),
    verify="/etc/ssl/certs/vault-ca.crt"
)

# Vérifier connexion
assert client.is_authenticated(), "Vault authentication failed"

def get_secret(path: str, key: str) -> str:
    """Récupère un secret depuis Vault KV v2."""
    response = client.secrets.kv.v2.read_secret_version(
        path=path,
        mount_point="secret"
    )
    return response["data"]["data"][key]

def put_secret(path: str, data: dict):
    """Stocke un secret dans Vault KV v2."""
    client.secrets.kv.v2.create_or_update_secret(
        path=path,
        secret=data,
        mount_point="secret"
    )
    print(f"✅ Secret stored at secret/{path}")

# Usage
db_password = get_secret("myapp/database", "password")
put_secret("myapp/config", {"api_key": "xxx", "env": "prod"})

# PKI — émettre un certificat via Vault
def issue_certificate(common_name: str, ttl: str = "720h") -> dict:
    """Émet un certificat via Vault PKI."""
    response = client.secrets.pki.generate_certificate(
        name="cluster-issuer",
        common_name=common_name,
        ttl=ttl,
        mount_point="pki"
    )
    return {
        "certificate": response["data"]["certificate"],
        "private_key": response["data"]["private_key"],
        "expiration": response["data"]["expiration"]
    }

cert_data = issue_certificate("myapp.cluster.local")
print(f"Certificate expires: {cert_data['expiration']}")
```

---

## 4. GitHub Actions — Agent Python (cas réel Z3ROX-lab)

```python
# tech_watch_agent.py — agent tech watch avec Anthropic API
import anthropic
import json
import os
from datetime import datetime

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])

def generate_tech_watch(topics: list[str]) -> dict:
    """Génère une veille technologique via Claude."""

    prompt = f"""
    Génère une veille technologique pour les sujets suivants :
    {', '.join(topics)}

    Format JSON avec structure :
    {{
        "date": "YYYY-MM-DD",
        "topics": [
            {{
                "name": "...",
                "summary": "...",
                "links": ["..."],
                "importance": "high|medium|low"
            }}
        ]
    }}

    Réponds UNIQUEMENT en JSON valide, sans markdown.
    """

    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=2000,
        messages=[{"role": "user", "content": prompt}]
    )

    return json.loads(response.content[0].text)

# Usage dans GitHub Actions
topics = ["OpenShift", "Kubernetes security", "OVN-Kubernetes", "Falco", "Vault"]
result = generate_tech_watch(topics)

# Sauvegarder pour GitHub Pages
with open("docs/data.json", "w") as f:
    json.dump(result, f, indent=2, ensure_ascii=False)

print(f"✅ Tech watch generated: {len(result['topics'])} topics")
```

---

## 📊 Tableau récap — Python patterns OpenShift

| Tâche | Library | Usage |
|-------|---------|-------|
| Interaction cluster | `kubernetes` SDK | Lister/créer/modifier objets K8s |
| Approuver CSRs | `kubernetes.CertificatesV1Api` | Automation UPI déploiement |
| Générer certs TLS | `cryptography` | PKI automation |
| Vérifier expiry certs | `ssl` + `cryptography` | MCO/monitoring certs |
| Secrets Vault | `hvac` | Integration Vault KV + PKI |
| Appel Anthropic API | `anthropic` | Agents IA, tech watch |
| Parser YAML/JSON | `yaml` + `json` | Manipulation manifests K8s |
| HTTP requests | `requests` | Appels API REST (Keycloak, Harbor...) |

---

## 💡 Tips

- Préférer le **Kubernetes Python client** à `subprocess + oc` pour les scripts complexes — meilleure gestion des erreurs et des types
- Utiliser `config.load_incluster_config()` pour les scripts qui tournent **dans** le cluster (Jobs/CronJobs) — pas besoin de kubeconfig
- Pour les scripts PKI, toujours valider le certificat généré avec `openssl verify` avant de le déployer en production
- Les variables sensibles (tokens, passwords) ne doivent jamais être en dur dans le code — utiliser `os.environ.get()` + Vault ou Kubernetes Secrets
