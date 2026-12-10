# Kubernetes (K8s) Visual Classroom Tutorial & Demo Guide

> **Teaching Style:** **Kubernetes Dashboard-first** (visual UI in the browser) paired with short, punchy `kubectl` triggers and a live color-coded web app (**Blue v1.0 ↔ Green v2.0**).
> **Environment:** Windows + VS Code (PowerShell) + Docker Desktop Kubernetes (`kind` mode) + Kubernetes Dashboard (`https://localhost:8443`)

---

## Folder Structure

```text
dockerdesktop-demo/
├── K8s-Class-Tutorial.md            # This Dashboard-first classroom walkthrough
├── demo.yaml                        # Part 2: Commented starter Deployment + ClusterIP Service
├── Tutorial.txt                     # Original reference notes
└── manifests/                       # Part 3: Visual concept & live-change demos
    ├── 01-namespace.yaml            # Dedicated namespace (k8s-class-demo) for a clean UI view
    ├── 02-configmap-v1.yaml         # App configuration v1.0 (Blue banner)
    ├── 03-deployment-v1.yaml        # Deployment v1.0 (2 replicas, Downward API, probes, limits)
    ├── 04-service-loadbalancer.yaml # LoadBalancer Service on http://localhost:8081
    ├── 05-configmap-v2.yaml         # App configuration v2.0 (Green banner)
    ├── 06-deployment-v2.yaml        # Deployment v2.0 (3 replicas, triggers RollingUpdate)
    └── 07-broken-pod.yaml           # Broken image Pod (turns Dashboard red for debugging demo)
```

---

## Pre-Class Setup (2 Minutes — Do This Before Students Arrive)

### Recommended Projector Layout
- **Left / Main Screen (Browser):**
  - **Tab 1:** Kubernetes Dashboard → `https://localhost:8443` *(your live visual control room)*
  - **Tab 2:** Live Demo Web App → `http://localhost:8080` (Part 2) / `http://localhost:8081` (Part 3)
- **Right Screen / Split View (VS Code):**
  - Open this folder (`dockerdesktop-demo`) to show YAML files side-by-side and run short trigger commands in the integrated PowerShell terminal.

### Launch & Log Into the Kubernetes Dashboard

1. Confirm **Docker Desktop** is running with Kubernetes enabled (*Settings → Kubernetes*).
2. Open **Terminal 1** in VS Code (**Terminal → New Terminal**) and start the Dashboard tunnel (leave this tab running for the whole class):
   ```powershell
   kubectl config use-context docker-desktop
   kubectl port-forward -n kubernetes-dashboard service/kubernetes-dashboard 8443:443
   ```
3. Open **Terminal 2** in VS Code (**PowerShell**) and copy a **48-hour** admin login token straight to your clipboard:
   ```powershell
   $t = (kubectl -n kubernetes-dashboard create token dashboard-admin --duration=48h).Trim()
   $t | Set-Clipboard
   "Copied length=$($t.Length), startsWithEyJ=$($t.StartsWith('eyJ'))"
   ```
   *(Confirm it prints `startsWithEyJ=True`. In Command Prompt `cmd`, run `kubectl -n kubernetes-dashboard create token dashboard-admin --duration=48h | clip` instead.)*
4. Open **https://localhost:8443** in your browser:
   - Click **Advanced → Proceed to localhost** (local self-signed certificate).
   - Select **Token**, press **`Ctrl+V`**, and click **Sign in**.

You are now ready to teach visually!

---

## Part 1 — What's Under the Hood? (Docker Desktop → Kubernetes Dashboard)

### 1.1 Show Docker Desktop's 3 Automatic `kind` Containers

Run one quick command (or open **Docker Desktop → Containers**) so students see what Docker Desktop runs when Kubernetes is enabled:

```powershell
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
```

| Container Name | What It Does |
| :--- | :--- |
| `desktop-control-plane` | The Kubernetes node + control plane (`kindest/node`). All K8s Pods actually run *inside* this container via its internal `containerd` runtime. |
| `kind-cloud-provider` | Local cloud-provider integration — automatically exposes `type: LoadBalancer` Services on `localhost`. |
| `kind-registry-mirror` | Local image registry mirror to speed up image pulls inside the cluster. |

> **Why don't Kubernetes Pods show up individually in Docker Desktop's *Containers* tab?**
> Because in `kind` mode, Docker runs the **node** (`desktop-control-plane`), and `containerd` inside that node runs the **Pods**! That's why we use the **Kubernetes Dashboard** to watch Pods. *(Never manually stop/delete those 3 Docker containers; manage Kubernetes via Docker Desktop → Settings → Kubernetes.)*

### 1.2 Tour the Cluster Visually in Kubernetes Dashboard

Switch to **https://localhost:8443**:
1. Click **Cluster → Nodes** → click **`desktop-control-plane`** to show CPU, Memory, Kubernetes version (`v1.34.3`), and node conditions visually.
2. Change the **Namespace** dropdown (top-left) to **`kube-system`** → click **Workloads → Pods**.
   > **Significance of `kube-system`:** The `kube-system` namespace is the dedicated built-in namespace reserved for Kubernetes' own control-plane components and core cluster infrastructure add-ons—the internal machinery that keeps the cluster running, scheduled, networked, and resolvable by name (`kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`, `coredns`, `kube-proxy`).
   - **Talking point:** Point out that Kubernetes runs its *own* brain as Pods inside `kube-system` — and remind students never to deploy user/application workloads into `kube-system`.
3. Switch the **Namespace** dropdown back to **`default`**.

---

## Part 2 — Quick Starter Demo (`demo.yaml`) Using the Dashboard

Open [`demo.yaml`](./demo.yaml) in VS Code — it has inline comments explaining every field (`Deployment`, `replicas`, `selector`, `template`, `Service`).

### 2.1 Deploy It & Watch It Appear in the Dashboard

In **Terminal 2**:
```powershell
kubectl apply -f demo.yaml
```
*(Tip: You can also show students the **`+` (Create new resource)** button in the top-right corner of the Dashboard — Kubernetes lets you deploy from YAML in the UI too!)*

**Now switch to Kubernetes Dashboard (`default` namespace):**
- Click **Workloads → Overview** — students see green status rings for **Deployments**, **ReplicaSets**, and **Pods**.
- Click **Workloads → Deployments → `demo-web`** — show the hierarchy visually: **Deployment → New ReplicaSet → 2 Running Pods**.

### 2.2 Live Scaling (Click Right in the Dashboard!)

1. In **Workloads → Deployments**, click the **`⋮` (three dots)** on `demo-web` → click **Scale**.
2. Change **Desired number of pods** from `2` to **`4`** → click **Scale**.
3. Click **Workloads → Pods** (hit browser refresh or wait a few seconds) — students immediately watch **4 green `demo-web` Pods** running!
   - *(CLI equivalent if you want to show it: `kubectl scale deployment/demo-web --replicas=4`)*

### 2.3 Live Self-Healing (Kill a Pod in the UI!)

1. Stay on **Workloads → Pods**.
2. Pick any `demo-web-...` Pod, click **`⋮` → Delete → Delete**.
3. Refresh after 2–3 seconds — **a brand-new `demo-web-...` Pod with a fresh ID and Age `2s` has already replaced it!**
   - **Talking point:** Explain the *Reconciliation Loop* — the ReplicaSet constantly compares *Actual State (3)* vs. *Desired State (4)* and immediately creates a replacement.

### 2.4 In-Browser Logs & Container Shell (No CLI Typing Needed!)

1. Click any `demo-web-...` Pod → click the **Logs** icon (top-right toolbar) to inspect live NGINX logs right in the browser.
2. Click the **Exec** icon (`>_` in top-right toolbar) to open a live shell inside the running container and run `hostname` or `ls /usr/share/nginx/html`.

### 2.5 Optional: View the App & Clean Up Starter Demo

*(Optional)* Open the NGINX welcome page by running in a temporary terminal, then visit **http://localhost:8080** (`Ctrl+C` when done):
```powershell
kubectl port-forward service/demo-web 8080:80
```

Clean up `demo.yaml` before moving to Part 3:
```powershell
kubectl delete -f demo.yaml
```
Watch `demo-web` disappear from the Dashboard!

---

## Part 3 — Visual Deep-Dive Demos (`manifests/`)

Now we deploy a custom web app (powered by `nginx:alpine`, a **ConfigMap**, and the **Kubernetes Downward API**) that displays its **Version, Banner Color, Pod Name, Pod IP, and Node Name** right on the webpage — so students see changes simultaneously in **both** the **Kubernetes Dashboard** and the **Live Web App**!

---

### Demo A — Namespaces, ConfigMaps & Resource Limits

Apply the Namespace, ConfigMap v1, Deployment v1, and LoadBalancer Service:

```powershell
kubectl apply -f manifests/01-namespace.yaml -f manifests/02-configmap-v1.yaml -f manifests/03-deployment-v1.yaml -f manifests/04-service-loadbalancer.yaml
```

**One-Time Prerequisite (for Live CPU & Memory Graphs in Step 3):**
Docker Desktop Kubernetes does not install `metrics-server` by default. Run these manual commands once in **PowerShell** *before* opening the Dashboard views below (it takes ~30 seconds to start scraping, which completes while you walk through Steps 1–2):

```powershell
# 1. Install official Kubernetes metrics-server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# 2. Allow local Docker Desktop / kind self-signed kubelet certificates
kubectl -n kube-system patch deployment metrics-server --type='json' -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

# 3. Wait until metrics-server is Ready (~20-30s due to built-in readiness delay), then verify live metrics
kubectl -n kube-system rollout status deployment/metrics-server
kubectl top nodes
kubectl top pods -n k8s-class-demo
```

**Switch to Kubernetes Dashboard:**
1. Change the **Namespace** dropdown (top-left) to **`k8s-class-demo`** — now students have a completely clean, clutter-free workspace!
2. Click **Config and Storage → ConfigMaps → `web-config-v1`**:
   - Show `APP_VERSION: v1.0`, `BANNER_COLOR: #2563eb`, and `APP_MESSAGE` decoupled from the container image.
3. Click **Workloads → Deployments → `class-web`**:
   - Point out **2/2 Ready Pods**, the managed ReplicaSet, and the **live CPU & Memory usage graphs** (enabled by `metrics-server` above — refresh if needed).
   - To inspect the **configured CPU/Memory requests & limits (`50m/32Mi` → `200m/128Mi`)** and **`/healthz` Readiness & Liveness probes**, click the **Edit / YAML (`✎`)** icon at the top-right of `class-web` (or click into one **`class-web-...` Pod** to view its Containers & Probes section).
   - *(CLI alternative to show Limits, Requests & Probes cleanly in terminal)*:
     ```powershell
     kubectl describe deployment class-web -n k8s-class-demo
     ```
4. Click **Service → Services → `class-web`**:
   - Show **Type: `LoadBalancer`**, **Port `8081`**, and the **Endpoints** list showing the exact IPs of our 2 Ready Pods! *(Connect back to Part 1: `kind-cloud-provider` makes this LoadBalancer reachable on `localhost:8081` — and spawns a 4th Envoy container `kindccm-...` in `docker ps`!)*

---

### Demo B — Live Web App & Service Load Balancing

> **Why no `kubectl port-forward` is needed here:** In Demo A, [`manifests/04-service-loadbalancer.yaml`](./manifests/04-service-loadbalancer.yaml) created a `type: LoadBalancer` Service on port `8081`, so Docker Desktop's `kind-cloud-provider` automatically bound **`http://localhost:8081`** via its Envoy proxy container (`kindccm-...`). *(Contrast this with Part 2's `ClusterIP` Service, which needed a manual `port-forward`.)*

1. Open **http://localhost:8081** in Browser Tab 2!
   - Students see the **Blue `v1.0`** webpage displaying the exact **Pod Name** and **Pod IP** currently serving the request.
2. Run this 1-line loop in **Terminal 2** to demonstrate live load balancing across the Pods listed in the Dashboard:
   ```powershell
   1..8 | ForEach-Object { curl.exe -s http://localhost:8081/info.txt }
   ```
   Students see requests bouncing between **both Pod names & IPs** (`10.244.x.x`)!
3. *(Optional)* Go to **Workloads → Deployments**, click **`⋮` → Scale** on **`class-web`** and set replicas to **`4`** *(remember: you scale the Deployment, never the Service)*. Then open **Service → Services → `class-web`** to show **4 Endpoints** automatically appeared, and re-run the `curl.exe` loop — traffic now fans out across all 4 Pods! Scale the Deployment back to **`2`** afterward.

---

### Demo C — Zero-Downtime Rolling Update (`Blue v1.0` → `Green v2.0`)

Explain in VS Code ([`manifests/06-deployment-v2.yaml`](./manifests/06-deployment-v2.yaml)) that `maxUnavailable: 0` and `maxSurge: 1` tell Kubernetes to start a healthy new v2 Pod *before* stopping an old v1 Pod.

Trigger the update in **Terminal 2**:
```powershell
kubectl apply -f manifests/05-configmap-v2.yaml -f manifests/06-deployment-v2.yaml
```

**Watch it happen live in the browser:**
1. **Kubernetes Dashboard (`k8s-class-demo`):**
   - Go to **Workloads → ReplicaSets** — students see **two ReplicaSets**: the old v1 ReplicaSet scaling down to **`0/0`** while the new v2 ReplicaSet scales up to **`3/3`**!
   - Go to **Config and Storage → ConfigMaps** — both `web-config-v1` and `web-config-v2` exist (versioned ConfigMaps allow clean rollbacks).
2. **Demo Web App (`http://localhost:8081`):**
   - Press **`Ctrl+F5`** — the banner turns **Green (`v2.0`)** with the new Pod Name & IP!

---

### Demo D — Rollout History & Instant Rollback (`Green v2.0` → `Blue v1.0`)

Suppose v2.0 had a bug in production. Show the revision history and roll back in 2 commands:

```powershell
kubectl rollout history deployment/class-web -n k8s-class-demo
kubectl rollout undo deployment/class-web -n k8s-class-demo
```

**Watch it happen live in the browser:**
1. **Kubernetes Dashboard → Workloads → ReplicaSets:** The v2 ReplicaSet drops back to `0/0` and the v1 ReplicaSet comes back to life!
2. **Demo Web App (`http://localhost:8081`):** Press **`Ctrl+F5`** — it is immediately back to **Blue (`v1.0`)**!

---

### Demo E — Visual Troubleshooting (`ImagePullBackOff` & Liveness Probe Recovery)

#### E.1 Diagnose a Broken Pod in the Dashboard (Red Alert!)

Deploy the intentionally broken Pod:
```powershell
kubectl apply -f manifests/07-broken-pod.yaml
```

**Switch to Kubernetes Dashboard (`k8s-class-demo`):**
1. Click **Workloads → Pods** — `broken-pod` shows an **amber/red warning icon** (`ErrImagePull` / `ImagePullBackOff`).
2. Click **`broken-pod`** and scroll to **Events** — students read the exact failure reason (`Failed to pull image "nginx:this-tag-does-not-exist"`) right in the UI!
3. Click the **Delete** icon (top-right) to remove `broken-pod` directly from the Dashboard.

#### E.2 Watch a Liveness Probe Auto-Restart an Unhealthy Container

Break `/healthz` inside one running `class-web` Pod from **Terminal 2**:
```powershell
$POD = kubectl get pods -n k8s-class-demo -l app=class-web -o jsonpath='{.items[0].metadata.name}'
Write-Host "Breaking /healthz on $POD"
kubectl exec -n k8s-class-demo $POD -- rm /usr/share/nginx/html/healthz
```

**Switch to Kubernetes Dashboard → Workloads → Pods** (refresh every ~10 seconds):
- Watch the **Restarts** column on that Pod increment from **`0` → `1`** automatically!
- Click that Pod → scroll to **Events** to show students `Liveness probe failed: HTTP probe failed with statuscode: 404` → `Container nginx failed liveness probe, will be restarted` → `Started container nginx`!

#### E.3 *(Optional Bonus)* Prove Pods Are Real Containers Inside `desktop-control-plane`

To tie back to Part 1, run:
```powershell
docker exec desktop-control-plane crictl ps
```
Students see the live `nginx` containers running inside the `desktop-control-plane` node!

---

## Part 4 — Clean Up After Class

Delete the entire classroom namespace in one step (either from CLI or **Dashboard → Cluster → Namespaces → `k8s-class-demo` → `⋮` → Delete**):

```powershell
kubectl delete namespace k8s-class-demo
```

Stop the Dashboard `port-forward` in **Terminal 1** with `Ctrl+C`.

---

## Part 5 — Classroom Quick-Reference (Dashboard UI ↔ `kubectl` CLI)

| K8s Concept | Where to Show in Kubernetes Dashboard | Equivalent `kubectl` Command |
| :--- | :--- | :--- |
| **Cluster Nodes** | *Cluster → Nodes → `desktop-control-plane`* | `kubectl get nodes -o wide` |
| **Namespace Isolation** | *Top-left Namespace dropdown (`k8s-class-demo`)* | `kubectl get all -n k8s-class-demo` |
| **Deploy YAML** | *Top-right `+` button → Create from file/input* | `kubectl apply -f demo.yaml` |
| **Scale Up / Down** | *Workloads → Deployments → `⋮` → Scale* | `kubectl scale deployment/class-web -n k8s-class-demo --replicas=4` |
| **Self-Healing** | *Workloads → Pods → `⋮` → Delete* (then refresh) | `kubectl delete pod <pod-name> -n k8s-class-demo` |
| **ConfigMaps** | *Config and Storage → ConfigMaps* | `kubectl get configmaps -n k8s-class-demo` |
| **Services & Endpoints** | *Service → Services → `class-web`* | `kubectl get svc,endpoints -n k8s-class-demo` |
| **Rolling Update** | *Workloads → ReplicaSets* (watch v1→0, v2→3) | `kubectl apply -f manifests/06-deployment-v2.yaml` |
| **Rollback** | *Workloads → ReplicaSets* (watch v2→0, v1→3) | `kubectl rollout undo deployment/class-web -n k8s-class-demo` |
| **Logs** | *Workloads → Pods → `<pod>` → Logs icon* | `kubectl logs <pod-name> -n k8s-class-demo` |
| **Container Shell** | *Workloads → Pods → `<pod>` → Exec (`>_`) icon* | `kubectl exec -it <pod-name> -n k8s-class-demo -- sh` |
| **Debugging / Events** | *Workloads → Pods → `<pod>` → Events section* | `kubectl describe pod <pod-name> -n k8s-class-demo` |

---

## Troubleshooting Tips

- **Dashboard asks to sign in again (token expired or `Unauthorized 401`):** Make sure you are in **PowerShell** (not `cmd`/Git Bash) and re-run `$t = (kubectl -n kubernetes-dashboard create token dashboard-admin --duration=48h).Trim(); $t | Set-Clipboard`, verify `$t.StartsWith('eyJ')` is `True`, then paste into the Token box.
- **Browser shows old color after v1 ↔ v2 update:** Press **`Ctrl+F5`** (hard refresh) on `http://localhost:8081`.
- **PowerShell `curl` behaves weirdly:** Always use `curl.exe` on Windows PowerShell (plain `curl` is aliased to `Invoke-WebRequest`).
- **Port `8443` or `8081` busy:** Change `8443:443` to `9443:443` in `port-forward`, or change `port: 8081` in [`manifests/04-service-loadbalancer.yaml`](./manifests/04-service-loadbalancer.yaml).
