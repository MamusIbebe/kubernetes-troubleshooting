# Adding a New Worker Node to the Kubernetes Cluster

Step-by-step guide for building a fresh Ubuntu Server VM and joining it to my existing `kubeadm` cluster as a worker node. It's based on reinstalling **node01** and preparing to add **node05** and **node06**.

---

## Lab Overview

```
Laptop (Windows + VMware Workstation)
   │   VMware NAT network 192.168.163.0/24  (DNS relay: 192.168.163.2)
   │
Gateway VM  (user: gateway1)
   ens33 = 192.168.163.150   → internet side (NAT)
   ens34 = 10.0.0.199        → internal side (host-only)
   kubectl installed to manage the cluster
   │
   │   Host-only network 10.0.0.0/8
   │
   ├── manager01   10.0.0.101   control plane   (user: manager1)
   ├── node01      10.0.0.1     worker          (user: node1)
   ├── node02      10.0.0.2     worker
   ├── node03      10.0.0.3     worker
   ├── node04      10.0.0.4     worker
   ├── node05      10.0.0.5     worker (new)
   └── node06      10.0.0.6     worker (new)
```

**Cluster version:** Kubernetes `v1.35.7`

### Gateway routing (already configured)

The gateway VM forwards and NATs traffic from the internal network (`ens34`) to the internet (`ens33`):

```
FORWARD:     ACCEPT  ens34 -> ens33
             ACCEPT  ens33 -> ens34  state RELATED,ESTABLISHED
POSTROUTING: MASQUERADE  out ens33
```

---

## Prerequisites

- VMware Workstation with the **host-only** network for `10.0.0.0/8`
- Gateway VM running, with `net.ipv4.ip_forward = 1`
- Ubuntu Server ISO
- `packages.sh` in `/home/manager1/` on manager01 (installs containerd, kubeadm, kubelet, kubectl)

---

## Step 1 — Create the VM

In VMware Workstation:

1. **File → New Virtual Machine**, and attach the Ubuntu Server ISO.
2. Resources similar to the other workers (at least 2 vCPU and 2 GB RAM, which kubeadm requires).
3. **Network adapter:** **Host-only**, the same network as node01–node04.
4. Power on and boot the installer.

---

## Step 2 — Install Ubuntu Server

### Network configuration

**ens33 → Edit IPv4 → Manual**

| Field | node05 | node06 |
|---|---|---|
| Subnet | `10.0.0.0/8` | `10.0.0.0/8` |
| Address | `10.0.0.5` | `10.0.0.6` |
| Gateway | `10.0.0.199` | `10.0.0.199` |
| Name servers | `8.8.8.8` | `8.8.8.8` |

> ⚠️ **Don't leave Name servers empty.** When I first installed node01, this caused the mirror check to fail with
> `Temporary failure resolving 'archive.ubuntu.com'`.
> If 8.8.8.8 is blocked upstream, use VMware's DNS relay `192.168.163.2` instead.
> Full details: [ubuntu-install-dns-troubleshooting.md](./ubuntu-install-dns-troubleshooting.md)

### Archive mirror

Should pass automatically. If it fails, check DNS from **Help → Enter shell**:

```bash
resolvectl status ens33
resolvectl query archive.ubuntu.com
```

### Storage

Defaults are fine.

### Profile

| Field | node05 | node06 |
|---|---|---|
| Server name | `node05` | `node06` |
| Username | `node5` | `node6` |

### SSH

✅ **Install OpenSSH server.** This is required to `scp` files from manager01.

### Featured snaps

Skip them all.

Finish the install and reboot.

---

## Step 3 — Prepare the Node

Log in to the new node (example: node05) and turn off swap. kubelet won't start with swap enabled:

```bash
sudo swapoff -a
sudo sed -i '/swap/ s/^/#/' /etc/fstab
```

Check routing and DNS:

```bash
ip route
# default via 10.0.0.199 dev ens33 proto static
# 10.0.0.0/8 dev ens33 proto kernel scope link src 10.0.0.5

ping -c3 8.8.8.8
resolvectl query registry.k8s.io      # must resolve (needed to pull images)
```

---

## Step 4 — Install the Kubernetes Packages

From **manager01**:

```bash
manager1@manager01:~$ scp packages.sh node5@10.0.0.5:
manager1@manager01:~$ ssh node5@10.0.0.5 'chmod +x packages.sh && sudo ./packages.sh'
```

> ⚠️ **Pin the version to match the cluster (v1.35.7).**
> When I reinstalled node01, it got `v1.35.11` while the cluster runs `v1.35.7`.
> A worker must never run a newer version than the control plane. Make sure `packages.sh` has:
>
> ```bash
> sudo apt install -y kubelet=1.35.7-* kubeadm=1.35.7-* kubectl=1.35.7-*
> sudo apt-mark hold kubelet kubeadm kubectl
> ```
>
> To fix a node that already has a newer version:
>
> ```bash
> sudo apt install -y --allow-downgrades kubelet=1.35.7-* kubeadm=1.35.7-* kubectl=1.35.7-*
> sudo apt-mark hold kubelet kubeadm kubectl
> sudo systemctl restart kubelet
> ```

---

## Step 5 — Join the Node to the Cluster

On **manager01**:

```bash
manager1@manager01:~$ kubeadm token create --print-join-command
kubeadm join 10.0.0.101:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```

Run the printed command on the **new node** with `sudo`:

```bash
node5@node05:~$ sudo kubeadm join 10.0.0.101:6443 --token <token> \
    --discovery-token-ca-cert-hash sha256:<hash>
```

> The token is valid for **24 hours** and can be reused for node05 and node06.
> 🔒 Never commit real tokens or hashes to Git.

---

## Step 6 — Verify

From **manager01** or the **gateway**:

```bash
kubectl get nodes -w
```

Expected result after 1–3 minutes:

```
NAME        STATUS   ROLES           AGE    VERSION
manager01   Ready    control-plane   103d   v1.35.7
node01      Ready    <none>          ...    v1.35.7
node02      Ready    <none>          93d    v1.35.7
node03      Ready    <none>          91d    v1.35.8
node04      Ready    <none>          91d    v1.35.7
node05      Ready    <none>          2m     v1.35.7
node06      Ready    <none>          1m     v1.35.7
```

A new node shows `NotReady` for the first minute or two while the CNI pod starts. That's normal.

Optional: label the workers so ROLES isn't `<none>`:

```bash
kubectl label node node05 node-role.kubernetes.io/worker=
kubectl label node node06 node-role.kubernetes.io/worker=
```

Repeat Steps 1–6 for node06 with `10.0.0.6`, hostname `node06` and user `node6`.

---

## Re-adding a Reinstalled Node (what I did for node01)

node01 (`10.0.0.1`) was reinstalled from scratch, so the cluster still had the old node listed as `NotReady`.

**1. Remove the old node object** (on manager01):

```bash
manager1@manager01:~$ kubectl delete node node01
node "node01" deleted
```

**2. Clear the old SSH host key.** The reinstall generated a new one, so `scp` failed with:

```
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
Offending ECDSA key in /home/manager1/.ssh/known_hosts:6
Host key verification failed.
scp: Connection closed
```

Fix:

```bash
manager1@manager01:~$ ssh-keygen -R 10.0.0.1
```

Optionally confirm the new fingerprint on node01 before accepting it:

```bash
node1@node01:~$ ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

**3. Copy the script, install and join:**

```bash
manager1@manager01:~$ scp packages.sh node1@10.0.0.1:
manager1@manager01:~$ ssh node1@10.0.0.1 'chmod +x packages.sh && sudo ./packages.sh'
manager1@manager01:~$ kubeadm token create --print-join-command
# run the printed join command on node01 with sudo
```

**4. Verify:**

```bash
manager1@manager01:~$ kubectl get node
NAME        STATUS     ROLES           AGE   VERSION
node01      NotReady   <none>          10s   v1.35.11    # → Ready after ~1–2 min
```

> Then downgrade node01 to `1.35.7` (see Step 4) so it matches the cluster.

---

## Troubleshooting

| Symptom | Check / Fix |
|---|---|
| Installer mirror fails: `Temporary failure resolving` | Name server missing or blocked. Set `8.8.8.8` (or `192.168.163.2`) |
| `ping 8.8.8.8` works but DNS doesn't | DNS blocked upstream. On the gateway: `sudo tcpdump -ni ens33 port 53` |
| `scp`: `REMOTE HOST IDENTIFICATION HAS CHANGED` | Node was reinstalled. Run `ssh-keygen -R 10.0.0.X` |
| Node stuck in `NotReady` | `kubectl get pods -A -o wide \| grep node05` |
| CNI pod in `ImagePullBackOff` | DNS/internet on the node: `resolvectl query registry.k8s.io` |
| kubelet not running | `sudo journalctl -u kubelet -n 50 --no-pager`. Check swap is off |
| cgroup errors in kubelet logs | Set `SystemdCgroup = true` in `/etc/containerd/config.toml`, then `sudo systemctl restart containerd kubelet` |
| Node shows a newer version (e.g. `v1.35.11`) | Downgrade to `1.35.7` and `apt-mark hold` (Step 4) |
| Join token expired | `kubeadm token create --print-join-command` |
| Commands give unexpected results | Check the prompt: `manager1@manager01`, `gateway1@gateway` or `root@ubuntu-server` (installer) |

---

## Appendix — kubectl on the Gateway VM

Manage the cluster from the gateway (`gateway1@gateway`) without logging into manager01.

**Install kubectl v1.35.7:**

```bash
sudo apt update
sudo apt install -y apt-transport-https ca-certificates curl gpg
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key | \
  sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /' | \
  sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt update
sudo apt install -y kubectl=1.35.7-*
sudo apt-mark hold kubectl
```

**Copy the kubeconfig from manager01:**

```bash
mkdir -p ~/.kube
scp manager1@10.0.0.101:~/.kube/config ~/.kube/config
chmod 600 ~/.kube/config
kubectl get nodes
```

If it doesn't connect:

```bash
nc -zv 10.0.0.101 6443              # API server reachable?
grep server ~/.kube/config          # should be https://10.0.0.101:6443
```

> 🔒 **Security:** the kubeconfig gives full **cluster-admin** access.
> Keep it at `chmod 600`, and **never commit it to GitHub**. Add to `.gitignore`:
>
> ```
> .kube/
> *kubeconfig*
> ```
