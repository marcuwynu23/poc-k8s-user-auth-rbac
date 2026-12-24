# poc-k8s-user-auth-rbac

## Objectives

Local proof of concept for Kubernetes RBAC using certificate-based user authentication. For learning and local testing only, not production.

- create a Kind cluster and a CA-signed developer certificate
- enforce namespace-scoped RBAC for a developers group
- generate an individual kubeconfig and verify allowed and denied access

## References

- [Kubernetes RBAC authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [OpenSSL documentation](https://www.openssl.org/docs/)

## Environment

Tested on Windows and Linux. Each command block shows `bash` (Linux/macOS) first, then `ps1` (PowerShell/Windows).

- kind: v0.32.0
- Docker: 29.10.1
- kubectl: v1.36.1
- OpenSSL: 3.6.0

## Procedures

Run all commands from the repo root.

### 1. Create the Kind cluster

**Linux:**

```bash
kind create cluster --name rbac-lab
```

**Windows:**

```ps1
kind create cluster --name rbac-lab
```

Verify:

**Linux:**

```bash
kubectl cluster-info --context kind-rbac-lab
```

**Windows:**

```ps1
kubectl cluster-info --context kind-rbac-lab
```

### 2. Retrieve the kind certificate and private key

**Linux:**

```bash
docker cp rbac-lab-control-plane:/etc/kubernetes/pki/ca.crt ./openssl/ca.crt
docker cp rbac-lab-control-plane:/etc/kubernetes/pki/ca.key ./openssl/ca.key
```

**Windows:**

```ps1
docker cp rbac-lab-control-plane:/etc/kubernetes/pki/ca.crt ./openssl/ca.crt
docker cp rbac-lab-control-plane:/etc/kubernetes/pki/ca.key ./openssl/ca.key
```

### 3. Generate Individual Developer Credentials

Generate Private Key:

**Linux:**

```bash
openssl genrsa -out openssl/developers/mark.key 2048
```

**Windows:**

```ps1
openssl genrsa -out openssl/developers/mark.key 2048
```

Generate Certificate Signing Request:

**Linux:**

```bash
openssl req -new -key openssl/developers/mark.key -out openssl/developers/mark.csr -subj "/CN=mark/O=developers"
```

**Windows:**

```ps1
openssl req -new -key openssl/developers/mark.key -out openssl/developers/mark.csr -subj "/CN=mark/O=developers"
```

Create `openssl/client.ext`:

```txt
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=clientAuth
```

Sign Developer Certificate:

**Linux:**

```bash
openssl x509 -req \
  -in openssl/developers/mark.csr \
  -CA openssl/ca.crt \
  -CAkey openssl/ca.key \
  -CAcreateserial \
  -out openssl/developers/mark.crt \
  -days 90 \
  -sha256 \
  -extfile openssl/client.ext
```

**Windows:**

```ps1
openssl x509 -req `
  -in openssl/developers/mark.csr `
  -CA openssl/ca.crt `
  -CAkey openssl/ca.key `
  -CAcreateserial `
  -out openssl/developers/mark.crt `
  -days 90 `
  -sha256 `
  -extfile openssl/client.ext
```

Verify an issued certificate:

**Linux:**

```bash
openssl x509 -in openssl/developers/mark.crt -noout -subject -issuer -dates -text
openssl verify -CAfile openssl/ca.crt openssl/developers/mark.crt
```

**Windows:**

```ps1
openssl x509 -in openssl/developers/mark.crt -noout -subject -issuer -dates -text
openssl verify -CAfile openssl/ca.crt openssl/developers/mark.crt
```

Recommended production workflow: Have each employee generate their private key locally and submit only their CSR to the administrator. The administrator signs the CSR and returns the signed certificate. This prevents the administrator from handling employees' private keys.

### 4. Establish Kubernetes RBAC

Create namespaces:

**Linux:**

```bash
kubectl create namespace development
kubectl create namespace staging
kubectl create namespace production
```

**Windows:**

```ps1
kubectl create namespace development
kubectl create namespace staging
kubectl create namespace production
```

Create a Developer Role

Create `manifests/developers/developer-role.yaml`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer-reader
  namespace: development
rules:
  - apiGroups: [""]
    resources:
      - pods
      - services
    verbs:
      - get
      - list
      - watch

  - apiGroups: ["apps"]
    resources:
      - deployments
    verbs:
      - get
      - list
      - watch
```

apply:

**Linux:**

```bash
kubectl apply -f manifests/developers/developer-role.yaml
```

**Windows:**

```ps1
kubectl apply -f manifests/developers/developer-role.yaml
```

Bind the Role to the Developers group

Create `manifests/developers/developer-binding.yaml`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developers-reader-binding
  namespace: development
subjects:
  - kind: Group
    name: developers
    apiGroup: rbac.authorization.k8s.io
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: developer-reader
```

apply:

**Linux:**

```bash
kubectl apply -f manifests/developers/developer-binding.yaml
```

**Windows:**

```ps1
kubectl apply -f manifests/developers/developer-binding.yaml
```

Create a DevOps ClusterRole for wayne

Create `manifests/devops/devops-role.yaml`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: devops-reader
rules:
  - apiGroups: [""]
    resources:
      - pods
      - services
    verbs:
      - get
      - list
      - watch
      - update
      - patch
      - delete

  - apiGroups: ["apps"]
    resources:
      - deployments
    verbs:
      - get
      - list
      - watch
      - update
      - patch
      - delete
```

apply:

**Linux:**

```bash
kubectl apply -f manifests/devops/devops-role.yaml
```

**Windows:**

```ps1
kubectl apply -f manifests/devops/devops-role.yaml
```

Bind the DevOps ClusterRole to wayne (cluster-wide, limited to devops scope — not admin)

Create `manifests/devops/devops-binding.yaml`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: wayne-devops-binding
subjects:
  - kind: User
    name: wayne
    apiGroup: rbac.authorization.k8s.io
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: devops-reader
```

apply:

**Linux:**

```bash
kubectl apply -f manifests/devops/devops-binding.yaml
```

**Windows:**

```ps1
kubectl apply -f manifests/devops/devops-binding.yaml
```

Wayne's access is limited to the devops scope across all namespaces (development, staging, production):

- `get`/`list`/`watch`/`update`/`patch`/`delete` pods, services, deployments — allowed
- `create clusterrole`, `get nodes`, `delete namespace` — denied (not admin)

### 5. Generate DevOps Credentials for wayne

Generate Private Key:

**Linux:**

```bash
openssl genrsa -out openssl/devops/wayne.key 2048
```

**Windows:**

```ps1
openssl genrsa -out openssl/devops/wayne.key 2048
```

Generate Certificate Signing Request:

**Linux:**

```bash
openssl req -new -key openssl/devops/wayne.key -out openssl/devops/wayne.csr -subj "/CN=wayne/O=devops"
```

**Windows:**

```ps1
openssl req -new -key openssl/devops/wayne.key -out openssl/devops/wayne.csr -subj "/CN=wayne/O=devops"
```

Create `openssl/client.ext`:

```txt
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=clientAuth
```

Sign DevOps Certificate:

**Linux:**

```bash
openssl x509 -req \
  -in openssl/devops/wayne.csr \
  -CA openssl/ca.crt \
  -CAkey openssl/ca.key \
  -CAcreateserial \
  -out openssl/devops/wayne.crt \
  -days 90 \
  -sha256 \
  -extfile openssl/client.ext
```

**Windows:**

```ps1
openssl x509 -req `
  -in openssl/devops/wayne.csr `
  -CA openssl/ca.crt `
  -CAkey openssl/ca.key `
  -CAcreateserial `
  -out openssl/devops/wayne.crt `
  -days 90 `
  -sha256 `
  -extfile openssl/client.ext
```

Verify an issued certificate:

**Linux:**

```bash
openssl x509 -in openssl/devops/wayne.crt -noout -subject -issuer -dates -text
openssl verify -CAfile openssl/ca.crt openssl/devops/wayne.crt
```

**Windows:**

```ps1
openssl x509 -in openssl/devops/wayne.crt -noout -subject -issuer -dates -text
openssl verify -CAfile openssl/ca.crt openssl/devops/wayne.crt
```

### 6. Create Individual Kubeconfig Files

Retrieve the Kubernetes API server address:

**Linux:**

```bash
kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}'
```

**Windows:**

```ps1
kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}'
```

Create Mark kubeconfig:

**Linux:**

```bash
server=$(kubectl config view --context kind-rbac-lab --minify -o jsonpath='{.clusters[0].cluster.server}')

kubectl config set-cluster kind-rbac-lab \
  --server="$server" \
  --certificate-authority=openssl/ca.crt \
  --embed-certs=true \
  --kubeconfig=kubeconfigs/developers/mark.kubeconfig
```

**Windows:**

```ps1
$server = kubectl config view --context kind-rbac-lab --minify -o jsonpath='{.clusters[0].cluster.server}'

kubectl config set-cluster kind-rbac-lab `
  --server="$server" `
  --certificate-authority=openssl/ca.crt `
  --embed-certs=true `
  --kubeconfig="kubeconfigs/devops/wayne.kubeconfig"
```

Add Mark's credentials:

**Linux:**

```bash
kubectl config set-credentials mark \
  --client-certificate=openssl/developers/mark.crt \
  --client-key=openssl/developers/mark.key \
  --embed-certs=true \
  --kubeconfig=kubeconfigs/developers/mark.kubeconfig
```

**Windows:**

```ps1
kubectl config set-credentials mark `
  --client-certificate=openssl/developers/mark.crt `
  --client-key=openssl/developers/mark.key `
  --embed-certs=true `
  --kubeconfig=kubeconfigs/developers/mark.kubeconfig
```

Create Mark's context:

**Linux:**

```bash
kubectl config set-context mark-context \
  --cluster=kind-rbac-lab \
  --user=mark \
  --namespace=development \
  --kubeconfig=kubeconfigs/developers/mark.kubeconfig
```

**Windows:**

```ps1
kubectl config set-context mark-context `
  --cluster=kind-rbac-lab `
  --user=mark `
  --namespace=development `
  --kubeconfig=kubeconfigs/developers/mark.kubeconfig
```

Activate Mark's context:

**Linux:**

```bash
kubectl config use-context mark-context --kubeconfig=kubeconfigs/developers/mark.kubeconfig
```

**Windows:**

```ps1
kubectl config use-context mark-context --kubeconfig="kubeconfigs/developers/mark.kubeconfig"
```

Use Mark's kubeconfig:

**Linux:**

```bash
export KUBECONFIG="./kubeconfigs/developers/mark.kubeconfig"
```

**Windows:**

```ps1
$env:KUBECONFIG = ".\kubeconfigs\developers\mark.kubeconfig"
```

Create wayne kubeconfig:

**Linux:**

```bash
server=$(kubectl config view --context kind-rbac-lab --minify -o jsonpath='{.clusters[0].cluster.server}')

kubectl config set-cluster kind-rbac-lab \
  --server="$server" \
  --certificate-authority=openssl/ca.crt \
  --embed-certs=true \
  --kubeconfig=kubeconfigs/devops/wayne.kubeconfig
```

**Windows:**

```ps1
$server = kubectl config view --context kind-rbac-lab --minify -o jsonpath='{.clusters[0].cluster.server}'

kubectl config set-cluster kind-rbac-lab `
  --server="$server" `
  --certificate-authority=openssl/ca.crt `
  --embed-certs=true `
  --kubeconfig="kubeconfigs/devops/wayne.kubeconfig"
```

Add wayne's credentials:

**Linux:**

```bash
kubectl config set-credentials wayne \
  --client-certificate=openssl/devops/wayne.crt \
  --client-key=openssl/devops/wayne.key \
  --embed-certs=true \
  --kubeconfig=kubeconfigs/devops/wayne.kubeconfig
```

**Windows:**

```ps1
kubectl config set-credentials wayne `
  --client-certificate=openssl/devops/wayne.crt `
  --client-key=openssl/devops/wayne.key `
  --embed-certs=true `
  --kubeconfig=kubeconfigs/devops/wayne.kubeconfig
```

Create wayne's context:

**Linux:**

```bash
kubectl config set-context wayne-context \
  --cluster=kind-rbac-lab \
  --user=wayne \
  --namespace=development \
  --kubeconfig=kubeconfigs/devops/wayne.kubeconfig
```

**Windows:**

```ps1
kubectl config set-context wayne-context `
  --cluster=kind-rbac-lab `
  --user=wayne `
  --namespace=development `
  --kubeconfig=kubeconfigs/devops/wayne.kubeconfig
```

Activate wayne's context:

**Linux:**

```bash
kubectl config use-context wayne-context --kubeconfig=kubeconfigs/devops/wayne.kubeconfig
```

**Windows:**

```ps1
kubectl config use-context wayne-context --kubeconfig="kubeconfigs/devops/wayne.kubeconfig"
```

Use wayne's kubeconfig:

**Linux:**

```bash
export KUBECONFIG="./kubeconfigs/devops/wayne.kubeconfig"
```

**Windows:**

```ps1
$env:KUBECONFIG = ".\kubeconfigs\devops\wayne.kubeconfig"
```

Verify Authentication and Authorization (mark):

**Linux:**

```bash
kubectl --kubeconfig=kubeconfigs/developers/mark.kubeconfig auth whoami
```

**Windows:**

```ps1
kubectl --kubeconfig=kubeconfigs/developers/mark.kubeconfig auth whoami
```

Test allowed operations (mark):

**Linux:**

```bash
kubectl --kubeconfig=kubeconfigs/developers/mark.kubeconfig auth can-i get pods -n development
```

**Windows:**

```ps1
kubectl --kubeconfig=kubeconfigs/developers/mark.kubeconfig auth can-i get pods -n development
```

Test restricted operations (mark):

**Linux:**

```bash
kubectl --kubeconfig=kubeconfigs/developers/mark.kubeconfig auth can-i delete pods -n development
```

**Windows:**

```ps1
kubectl --kubeconfig=kubeconfigs/developers/mark.kubeconfig auth can-i delete pods -n development
```

Try accessing production (mark):

**Linux:**

```bash
kubectl --kubeconfig=kubeconfigs/developers/mark.kubeconfig auth can-i get pods -n production
```

**Windows:**

```ps1
kubectl --kubeconfig=kubeconfigs/developers/mark.kubeconfig auth can-i get pods -n production
```

Verify Authentication and Authorization (wayne):

**Linux:**

```bash
kubectl --kubeconfig=kubeconfigs/devops/wayne.kubeconfig auth whoami
```

**Windows:**

```ps1
kubectl --kubeconfig=kubeconfigs/devops/wayne.kubeconfig auth whoami
```

Test allowed operations (wayne):

**Linux:**

```bash
kubectl --kubeconfig=kubeconfigs/devops/wayne.kubeconfig auth can-i get pods -n development
kubectl --kubeconfig=kubeconfigs/devops/wayne.kubeconfig auth can-i get pods -n staging
kubectl --kubeconfig=kubeconfigs/devops/wayne.kubeconfig auth can-i get pods -n production
```

**Windows:**

```ps1
kubectl --kubeconfig=kubeconfigs/devops/wayne.kubeconfig auth can-i get pods -n development
kubectl --kubeconfig=kubeconfigs/devops/wayne.kubeconfig auth can-i get pods -n staging
kubectl --kubeconfig=kubeconfigs/devops/wayne.kubeconfig auth can-i get pods -n production
```

Test restricted operations (wayne):

**Linux:**

```bash
kubectl --kubeconfig=kubeconfigs/devops/wayne.kubeconfig auth can-i create clusterrole
kubectl --kubeconfig=kubeconfigs/devops/wayne.kubeconfig auth can-i get nodes
kubectl --kubeconfig=kubeconfigs/devops/wayne.kubeconfig auth can-i delete namespace
```

**Windows:**

```ps1
kubectl --kubeconfig=kubeconfigs/devops/wayne.kubeconfig auth can-i create clusterrole
kubectl --kubeconfig=kubeconfigs/devops/wayne.kubeconfig auth can-i get nodes
kubectl --kubeconfig=kubeconfigs/devops/wayne.kubeconfig auth can-i delete namespace
```

### 7. Package and Securely Transfer Credentials

Prepare the developer's package

The simplest approach is to distribute only the completed kubeconfig file because it already contains the embedded certificate, private key, and CA certificate.

Example:

```
mark-access/
kubeconfigs/developers/mark.kubeconfig
```

Set restrictive file permissions:

**Linux:**

```bash
chmod 600 kubeconfigs/developers/mark.kubeconfig
```

**Windows:**

```ps1
# PowerShell: restrict access via ACL (run as Administrator if needed)
icacls kubeconfigs\developers\mark.kubeconfig /grant:r "$($env:USERNAME):(R)"
```

If packaging is required:

**Linux:**

```bash
tar -czf mark-access.tar.gz kubeconfigs/developers/mark.kubeconfig
```

**Windows:**

```ps1
compress-archive -path kubeconfigs/developers/mark.kubeconfig -destinationpath mark-access.tar.gz
```

Protect the archive with an appropriate encryption tool if it will be stored or transferred outside a trusted secure channel.

Transfer using SCP:

**Linux:**

```bash
scp mark-access.tar.gz mark@developer-workstation:/home/mark/
```

**Windows:**

```ps1
scp mark-access.tar.gz mark@developer-workstation:/home/mark/
```

The developer can extract it:

**Linux:**

```bash
tar -xzf mark-access.tar.gz
```

**Windows:**

```ps1
# PowerShell: extract tar.gz requires tar (Windows 10 1809+) or 7-Zip
tar -xzf mark-access.tar.gz
```

Set permissions:

**Linux:**

```bash
chmod 600 kubeconfigs/developers/mark.kubeconfig
```

**Windows:**

```ps1
icacls kubeconfigs\developers\mark.kubeconfig /grant:r "$($env:USERNAME):(R)"
```
