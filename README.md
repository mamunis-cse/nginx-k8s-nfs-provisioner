# 🚀 NGINX on Kubernetes with Dynamic NFS Storage

Welcome! This guide walks you through deploying **NGINX on Kubernetes** using **dynamic NFS storage**—ideal for scalable, highly-available web content.  
All storage is managed automatically using the [NFS Subdir External Provisioner](https://github.com/kubernetes-sigs/nfs-subdir-external-provisioner) and [Helm](https://helm.sh/).

---

## 📁 Project Structure

```
nginx-nfs-k8s/
├── README.md                 # Project documentation
├── .gitignore                # Ignore local/OS files
├── index.html                # Example static file to test NFS sync
└── yamls/
    ├── deployment.yaml       # NGINX Deployment & Service spec
    ├── pvc.yaml              # PersistentVolumeClaim for NFS dynamic storage
    └── nfs-sc-helm.txt       # Helm install commands for NFS provisioner
```

---

## 🌟 Why This Project?

- **Centralized Storage:** All NGINX pods share the same content via NFS.
- **Dynamic Provisioning:** No static volumes—PVCs are created and mapped automatically.
- **Production-Ready:** Easily scale to multiple nodes and pods.

---

## 📦 Project Overview

- **NFS Server:** `/var/nfs/general` is shared and exported to all K8s nodes.
- **NFS Clients:** All Kubernetes nodes mount the shared NFS directory.
- **Helm:** Installs the dynamic NFS provisioner.
- **StorageClass:** Created by the provisioner for PVC binding.
- **PVC:** Requests storage via the dynamic provisioner.
- **NGINX Deployment:** Each pod mounts the PVC for shared HTML content.

---

## 🧱 Storage Concepts

- **PV (Persistent Volume):** Created dynamically for each claim.
- **PVC (Persistent Volume Claim):** Requests 1Gi of `ReadWriteMany` storage from the `nfs-client` storage class.
- **Storage Class:** `nfs-client` (dynamic, managed by the provisioner).

---

## ⚙️ Step-by-Step Deployment

### 1️⃣ NFS Server Setup (on Master/Storage Node)

```sh
sudo apt update
sudo apt install nfs-kernel-server -y
sudo mkdir -p /var/nfs/general
sudo chown nobody:nogroup /var/nfs/general
sudo chmod 777 /var/nfs/general
sudo vim /etc/exports
# Add this line:
# /var/nfs/general 192.168.0.0/24(rw,sync,no_subtree_check,no_root_squash)
sudo systemctl restart nfs-kernel-server
sudo exportfs -a
```

### 2️⃣ NFS Client Setup (All Kubernetes Nodes)

```sh
sudo apt update
sudo apt install nfs-common -y
# Optional test:
sudo mount 192.168.0.190:/var/nfs/general /mnt
ls /mnt
sudo umount /mnt
```

### 3️⃣ Install Helm

```sh
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
```

### 4️⃣ Install NFS Subdir External Provisioner (Dynamic StorageClass)

```sh
helm repo add nfs-subdir-external-provisioner https://kubernetes-sigs.github.io/nfs-subdir-external-provisioner/
helm install nfs-subdir-external-provisioner nfs-subdir-external-provisioner/nfs-subdir-external-provisioner \
  --set nfs.server=192.168.0.190 \
  --set nfs.path=/var/nfs/general
```
*Change the IP and path as per your server.*

### 5️⃣ Create PersistentVolumeClaim (PVC)

<details>
<summary><strong>📁 yamls/pvc.yaml</strong> (click to expand)</summary>

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  storageClassName: nfs-client
  resources:
    requests:
      storage: 1Gi
  accessModes:
    - ReadWriteMany
```
</details>

Apply with:
```sh
kubectl apply -f yamls/pvc.yaml
kubectl get pvc
kubectl get pv
```
PVC should be `Bound`.

---

## 🧩 How Volumes Are Mounted

```yaml
volumeMounts:
  - name: my-data
    mountPath: /usr/share/nginx/html
volumes:
  - name: my-data
    persistentVolumeClaim:
      claimName: my-pvc
```
All pods share `/usr/share/nginx/html` from the same NFS-backed PVC.

---

## ✅ How to Verify

- PVC is **bound**:  
  `kubectl get pvc`
- PV is **created**:  
  `kubectl get pv`
- NGINX pods are running and **share the same content**:  
  - File `index.html` is visible in all pods via the mounted volume.
  - Update it in NFS, all pods see the change instantly!

---

## 🗂️ NFS Directory Structure

```
/var/nfs/general/
└── devops-my-pvc-pvc-<unique-id>
    └── index.html
```
This folder is auto-created and managed by the provisioner, one per PVC.

---

## 🌐 Access NGINX in Browser

- Go to: `http://<AnyNodeIP>:30080`
- Get your node IPs with:
  ```sh
  kubectl get nodes -o wide
  ```

---

## 📝 Example .gitignore

```
.DS_Store
*.log
*.env
*.kubeconfig
get_helm.sh
```

---

## 🏁 Final Output

If everything is successful:
- You can access your NGINX app from **any Kubernetes node’s IP** at port **30080**.
- All pods serve the same `index.html`—any update is instantly reflected across all pods.
- NFS directories are created and managed automatically for every PVC.

---

**Deploy, scale, and enjoy persistent, shared storage with Kubernetes!**