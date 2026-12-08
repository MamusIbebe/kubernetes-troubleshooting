# Kubernetes RBAC Lab — Command Cheat Sheet

Dec 2, 2026 · @no name for now

## Lab setup

Goal: give the user `gateway1` limited access to the `devops` namespace only. The user can list pods, read logs from one pod and manage configmaps, but cannot see nodes, other namespaces or delete pods.

| Machine | Role | Kubeconfig identity |
| --- | --- | --- |
| manager01 (`manager1`) | Control plane, holds the cluster CA in `/etc/kubernetes/pki/` | `kubernetes-admin` (full access) |
| gateway (`gateway1`) | User workstation | `gateway1` (cert CN), limited by RBAC |

Key idea: Kubernetes doesn't know Linux users. It takes the user name from the **CN of the client certificate** in the kubeconfig. Renaming fields in a kubeconfig changes nothing.

## Networking and SSH

These commands find the gateway's address and fix a host-key warning when copying files.

| Command | Run on | What it does |
| --- | --- | --- |
| `ip route \| grep default` | any | Shows the default gateway IP (the address after `via`) |
| `ip neigh show 10.0.0.199` | any | Shows the MAC address that answers at that IP. `00:0c:29:…` = a VMware VM |
| `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` | target host | Prints the host's real key fingerprint, to compare with an SSH warning |
| `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` | client | Removes the old saved host key so you can accept the new one |
| `scp <file> <user>@<ip>:` | client | Copies a file to the user's home folder on the remote host |
| `chmod 600 ~/config` | any | Makes a kubeconfig readable only by its owner |

`Permission denied (publickey,password)` means wrong username, wrong password or the wrong machine. It is not a host-key problem.

## Certificates (user identity)

The user makes a key and a signing request, and the cluster CA on manager01 signs it. The private key never leaves the gateway.

1. **On the gateway:** create the private key.

```bash
openssl genrsa -out gateway1.key 2048
```

2. **On the gateway:** create a signing request. `CN` = the Kubernetes user name, `O` = a group.

```bash
openssl req -new -key gateway1.key -out gateway1.csr -subj "/CN=gateway1/O=devops"
scp gateway1.csr manager1@<manager-ip>:~
```

3. **On manager01:** sign the CSR with the cluster CA (valid 365 days) and send the cert and CA cert back.

```bash
sudo openssl x509 -req -in gateway1.csr -CA /etc/kubernetes/pki/ca.crt \
  -CAkey /etc/kubernetes/pki/ca.key -CAcreateserial -out gateway1.crt -days 365
sudo chown manager1: gateway1.crt
cp /etc/kubernetes/pki/ca.crt .
scp gateway1.crt ca.crt gateway1@<gateway-ip>:~
```

| Check command | What it tells you |
| --- | --- |
| `openssl x509 -in gateway1.crt -noout -subject` | The CN (user name) inside the cert |
| `openssl x509 -in X.crt -noout -modulus \| md5sum` and `openssl rsa -in X.key -noout -modulus \| md5sum` | Key and cert belong together when the two hashes match |

## Kubeconfig

Build the user's kubeconfig **on the gateway** from the user's own cert. Never hand-edit the admin kubeconfig, and never run `delete-user` on manager01.

```bash
kubectl config set-cluster kubernetes --server=https://<manager-ip>:6443 \
  --certificate-authority=ca.crt --embed-certs=true
kubectl config set-credentials gateway1 --client-certificate=gateway1.crt \
  --client-key=gateway1.key --embed-certs=true
kubectl config set-context gateway1@kubernetes --cluster=kubernetes \
  --user=gateway1 --namespace=devops
kubectl config use-context gateway1@kubernetes
```

| Command | What it does |
| --- | --- |
| `kubectl config set-cluster` | Saves the API server address and the CA cert used to trust it |
| `kubectl config set-credentials` | Saves the user's cert and key; `--embed-certs` copies them into the file |
| `kubectl config set-context` | Links a cluster, a user and a default namespace under one name |
| `kubectl config use-context` | Makes that context the active one |
| `kubectl config delete-context` / `delete-user` | Removes an entry from the kubeconfig (gateway only) |
| `kubectl config view --minify` | Shows the active context, cluster and user |
| `kubectl config current-context` | Prints the active context name |
| `kubectl auth whoami` | Shows who the API server thinks you are |
| `--kubeconfig=<file>` | Makes any `kubectl config` command edit that file instead of `~/.kube/config` |

**Restore admin on manager01** if its kubeconfig gets broken:

```bash
sudo cp /etc/kubernetes/admin.conf ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
```

## RBAC: Role and RoleBinding

The Role says **what** is allowed in `devops`. The RoleBinding says **who** gets it. Recommended `~/rbac-role/dev-rbac-roles.yaml` on manager01:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: devops
  name: devops-mid
rules:
- apiGroups: [""]                 # "" = core API group
  resources: ["pods"]
  verbs: ["get", "watch", "list", "create"]
- apiGroups: [""]
  resources: ["pods/log"]          # singular: pods/log
  resourceNames: ["employee-back"] # logs from this pod only
  verbs: ["get"]
- apiGroups: [""]
  resources: ["configmaps", "persistentvolumeclaims"]
  verbs: ["get", "watch", "list", "create", "delete", "update"]
- apiGroups: ["apps"]
  resources: ["deployments", "replicasets", "daemonsets"]
  verbs: ["get", "watch", "list", "create"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: devops-mid-bind
  namespace: devops
subjects:                          # one "- kind:" entry per user
- kind: User
  name: gateway1                   # must equal the cert CN
  apiGroup: rbac.authorization.k8s.io
- kind: User
  name: mamus
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: devops-mid
  apiGroup: rbac.authorization.k8s.io
```

| Command (manager01) | What it does |
| --- | --- |
| `kubectl create ns devops` | Creates the namespace |
| `kubectl apply -f dev-rbac-roles.yaml` | Creates or updates the Role and RoleBinding |
| `kubectl -n devops get roles` / `get rolebindings` | Lists them |
| `kubectl -n devops describe role devops-mid` | Shows each rule: resources, names, verbs |
| `kubectl -n devops describe rolebinding devops-mid-bind` | Shows the bound users |
| `kubectl get clusterroles` / `describe clusterrole cluster-admin` | Shows cluster-wide roles (admin = `*` on everything) |
| `kubectl auth can-i <verb> <resource> -n devops --as gateway1` | Tests a permission as gateway1 without switching kubeconfig |
| `kubectl api-resources` | Lists every resource name and API group you can use in rules |

**What gateway1 can do with this Role:**

| Action | Allowed |
| --- | --- |
| `kubectl get pods -n devops` (list, get, watch, create) | Yes |
| `kubectl logs employee-back` | Yes |
| `kubectl logs employee-front` | No (not in `resourceNames`) |
| Create, delete, update configmaps and PVCs | Yes |
| Get, list, create deployments, replicasets, daemonsets | Yes |
| Delete pods, `kubectl exec`, `port-forward` | No |
| Secrets, other namespaces, `get nodes`, create namespaces | No |

## Pods and logs

Send a few requests to the pods from manager01 so they write log lines, then read the logs.

| Command | Run on | What it does |
| --- | --- | --- |
| `kubectl get pods -n devops -o wide` | manager01 | Lists pods with their IPs and nodes |
| `kubectl get pods -A` | manager01 | Lists pods in every namespace (find a pod's namespace) |
| `curl http://<pod-ip>` | manager01 | Sends a request to the pod; nginx logs it |
| `kubectl port-forward -n devops pod/employee-back 8081:80 &` then `curl localhost:8081` | manager01 | Reaches the pod when its IP isn't reachable directly |
| `kubectl logs <pod> -n devops --tail=10` | either | Shows the pod's last 10 log lines |
| `kubectl get pods` | gateway | Lists pods in the default namespace of the context (`devops`) |

Generate 5 requests to one pod:

```bash
for i in $(seq 1 5); do curl -s -o /dev/null -w "%{http_code}\n" http://<pod-ip>; done
```

A log line looks like `172.17.58.64 - - [02/Dec/2026:21:39:15 +0000] "GET / HTTP/1.1" 200 612 "-" "curl/8.18.0"`. `kubectl logs` needs the exact pod name from `get pods`; there is no pod named `adminpod` or `gateway1pod`.

## Mistakes hit in this lab

| Symptom | Cause | Fix |
| --- | --- | --- |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | The host at that IP has a new SSH key | Check the fingerprint, then `ssh-keygen -R <ip>` |
| gateway1 could still run `get nodes` | Kubeconfig was the admin one with names edited; the cert inside was still admin | Build the kubeconfig from gateway1's own cert |
| Only `mamus` was bound | `subjects:` had one `-` with repeated `kind`/`name` keys | One `- kind: User` entry per user |
| manager01 lost admin | `delete-user kubernetes-admin` ran on manager01 | Copy `/etc/kubernetes/admin.conf` back to `~/.kube/config` |
| `cannot get resource "pods/log"` | Rule said `pods/logs` | Use `pods/log` (singular) |
| `cannot list resource "pods"` | `resourceNames` added to the `pods` rule; `list` can't be limited by name | Remove `resourceNames` from the `pods` rule |
| Daemonsets not allowed | Typo `daemonsest` | `daemonsets` |
| Pod rules matched nothing | `apiGroups: ["apps"]` on pods, configmaps, PVCs | Core resources use `apiGroups: [""]` |
| `NotFound` on `kubectl logs` | Pod name doesn't exist, or a missing space (`employee-front-n`) | Copy the name from `kubectl get pods` |
| `kubectl -n dev get roles` empty | Role lives in `devops`, not `dev` | Use `-n devops` |

Security note: the admin kubeconfig never leaves manager01, and the user's private key never leaves the gateway.
