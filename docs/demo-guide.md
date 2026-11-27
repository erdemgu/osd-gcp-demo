# Live Customer Demo Guide: Red Hat OpenShift Dedicated (OSD) on Google Cloud

This presenter runbook provides a structured **30–45 minute live customer demo flow** for showcasing **Red Hat OpenShift Dedicated (OSD)** on **Google Cloud**. It assumes Phase 1 (Private OSD Cluster) and your chosen Phase 2 / Phase 3 workloads are already deployed via [Step-by-Step Installation Guide (`docs/step-by-step-guide.md`)](step-by-step-guide.md).

---

## Demo Agenda & Timing

| Act | Demo Focus | Key Google Cloud & OpenShift Value | Duration |
| :--- | :--- | :--- | :--- |
| **Prep** | Pre-Demo Checklist (T-15 mins) | Wake VMs, start IAP tunnel, open browser tabs | 5–15 min *(before call)* |
| **Act 1** | **Turnkey Private OSD Cluster** | 24×7 Red Hat SRE, 100% Keyless WIF, zero public IPs, Multi-AZ `N4` nodes | 5–8 min |
| **Act 2** | **Option 1: Stateless Web + Regional Cloud Filestore** | Multi-zone `ReadWriteMany` (`100Gi`, `2000 IOPS`, `NFSv4.1`) over Private Service Access | 7–10 min |
| **Act 3** | **Option 2: Stateful PostgreSQL + Hyperdisk + Secret Manager** | `hyperdisk-balanced` on `N4`, zero-secret-in-Git CSI mount, live pod failover | 8–10 min |
| **Act 4** | **Option 3: Public Edge with Cloud Armor WAF, DDoS & Cloud CDN** | OWASP CRS 4.22 (`403`), L7 Rate-Limit (`429`), Cloud CDN (`HIT`), zero public node IPs | 10–12 min |
| **Wrap** | **Cost Governance & Day-2 Ops** | Idle VM Stop/Start (~80–85% compute savings) & OCM managed upgrades | 2 min |

---

## Pre-Demo Checklist (T-15 Minutes)

### 1. Wake Cluster VMs (If Stopped Between Demos)
Run on your **Local Workstation**:
```bash
cd osd-gcp-demo
./scripts/08-stop-start-vms.sh status
# If VMs are TERMINATED, start them (Bastion -> Masters -> Infra -> Workers + auto-approve CSRs):
./scripts/08-stop-start-vms.sh start
```

### 2. Verify Cluster Health & Start Local IAP Tunnel
Run on your **Local Workstation**:
```bash
# 1. Verify Private DNS, API (:6443), Console (:443), and all 9+ nodes are Ready
./scripts/06-access-and-test.sh test

# 2. Refresh local /etc/hosts with Console, OAuth, and Phase 2 Cymbal routes
./scripts/06-access-and-test.sh hosts

# 3. Start the IAP HTTPS/HTTP tunnel (keep this terminal tab running during the demo)
./scripts/06-access-and-test.sh tunnel
```

### 3. Open Two Terminal Tabs & Pre-Load Browser Tabs
- **Terminal Tab 1 (Local Workstation)**: Running `./scripts/06-access-and-test.sh tunnel`.
- **Terminal Tab 2 (Bastion VM)**: Connected via `./scripts/06-access-and-test.sh ssh` (where `oc`, `kubectl`, `ocm`, and `~/.kube/config` are ready).
- **Browser Tabs to Pre-Open**:
  1. **Red Hat Hybrid Cloud Console (OCM)**: [console.redhat.com/openshift](https://console.redhat.com/openshift)
  2. **Google Cloud Console**: Compute Engine VM Instances, VPC Networks, Filestore, Secret Manager, Cloud Armor, and Cloud Logging
  3. **OpenShift Dedicated Web Console** *(via IAP tunnel)*: `https://console-openshift-console.apps.<PREFIX>.<id>.p2.openshiftapps.com`
  4. **Option 1 — Cymbal Retail Storefront** *(via IAP tunnel)*: `https://cymbal-storefront-cymbal-storefront.apps.<PREFIX>.<id>.p2.openshiftapps.com`
  5. **Option 2 — Cymbal Order & Inventory Ledger** *(via IAP tunnel)*: `https://cymbal-ledger-cymbal-stateful.apps.<PREFIX>.<id>.p2.openshiftapps.com`
  6. **Option 3 — Cymbal Global Public Storefront** *(Direct Public Internet — No IAP tunnel)*: `https://cymbal.<PUBLIC_VIP>.nip.io`

---

## Act 1: Turnkey Private OpenShift Dedicated on Google Cloud (5–8 mins)

### 1.1 Show Red Hat OCM Console (Browser)
- Open your cluster (`${PREFIX}-cluster`) in [console.redhat.com/openshift](https://console.redhat.com/openshift).
- **Highlight**:
  - **Managed by Red Hat SRE (99.95% SLA)**: Control plane, etcd, and upgrades are managed 24×7 by Red Hat SREs.
  - **Networking**: **Private** cluster (`--private`) using **Private Service Connect (PSC)** so Red Hat SREs manage the cluster without any public API endpoint.
  - **Authentication**: **Workload Identity Federation (`${PREFIX}-wif`)** — 100% keyless, zero GCP Service Account JSON keys.

### 1.2 Show Google Cloud Console — Zero Public IPs & Multi-AZ Topology (Browser)
- Navigate to **Compute Engine $\rightarrow$ VM instances** in `${PROJECT_ID}`.
- **Highlight**:
  - **External IP column is empty (`None`)** across all 3 Control Plane Masters, 3 Dedicated Infra Nodes, 3+ `n4-standard-4` Worker Nodes, and the Bastion VM.
  - **Zones**: Nodes are evenly spread across `zone-a`, `zone-b`, and `zone-c` (`--multi-az`).
  - **Dedicated Infra Nodes**: Router, Monitoring, and Registry run on dedicated Infra nodes that do not consume OpenShift worker subscription licenses.

### 1.3 Show OpenShift Web Console & CLI (Browser + Bastion Terminal)
In **Bastion Terminal**:
```bash
oc get nodes -L topology.kubernetes.io/zone,node.kubernetes.io/instance-type
oc get clusterversion
```
In **Browser**, switch to the **OpenShift Web Console** tab (accessed securely through the Cloud IAP tunnel) and show **Compute $\rightarrow$ Nodes** and **Home $\rightarrow$ Overview**.

---

## Act 2: Option 1 — Stateless Multi-Zone Web Tier + Regional Cloud Filestore (7–10 mins)

> **Storyline**: *"How do stateless microservices spread across 3 Google Cloud zones share files and real-time state with 99.99% regional HA — without managing NFS servers or over-provisioning storage?"*

### 2.1 Inspect Multi-Zone Pods & `ReadWriteMany` PVC (Bastion Terminal)
```bash
oc get sc filestore-regional-csi -o yaml | grep -E "tier:|protocol:|max-iops:|connect-mode:|nfsvers"
oc get pvc,pods -n cymbal-storefront -o wide
```
- **Highlight**:
  - `StorageClass` `filestore-regional-csi` dynamically provisions **Regional Cloud Filestore (`tier: regional`, `100Gi`, `2000 IOPS`, `NFSv4.1`)** over **Private Service Access (PSA)** using keyless WIF.
  - All 3 `cymbal-storefront-web` pods (running UBI9 Python 3.14 across 3 different availability zones) concurrently mount the exact same `cymbal-shared-assets-pvc` (`ReadWriteMany`).

### 2.2 Live Multi-Pod Shared State Demo (Browser)
- Switch to the **Cymbal Retail Storefront** browser tab.
- Watch the page auto-refresh every 3 seconds (or refresh manually):
  - Point out the **Serving Stateless Pod** and **OpenShift Worker Node** cards rotating across all 3 zones on every refresh.
  - Point out the **Live Multi-Pod Shared Access Log** at the bottom — all 3 pods simultaneously read and append to `/mnt/cymbal-filestore` over private NFSv4.1.
- *(Optional)* Show the live Filestore instance in **Google Cloud Console $\rightarrow$ Filestore $\rightarrow$ Instances** (Private IP only, Regional tier, `100 GiB`, `2000 IOPS`, `NFSv4.1`).

---

## Act 3: Option 2 — Stateful PostgreSQL 16 + Hyperdisk Balanced + Secret Manager CSI (8–10 mins)

> **Storyline**: *"How do you run a stateful database on OpenShift with predictable IOPS at lower TCO, while keeping database passwords out of Git and OpenShift etcd?"*

### 3.1 Verify Hyperdisk Storage & Secret Manager CSI Mount (Bastion Terminal)
```bash
oc get pvc,pods -n cymbal-stateful -o wide
oc exec -n cymbal-stateful cymbal-ledger-db-0 -- ls -la /mnt/secrets-store
```
- **Highlight**:
  - `cymbal-ledger-db-0` (PostgreSQL 16 `StatefulSet`) uses a compact `20Gi` **Google Cloud Hyperdisk Balanced** volume (`hyperdisk-balanced-csi`) on `n4-standard-4` workers — decoupling IOPS/throughput from disk size to eliminate over-provisioning.
  - Database credentials are fetched directly from **Google Cloud Secret Manager** via the **Secrets Store CSI Driver (`secrets-store.csi.k8s.io`)** + keyless WIF and mounted into `/mnt/secrets-store` in-memory (`tmpfs`).

### 3.2 Show the Live Ledger UI & Run a Live Pod Failover (Browser + Bastion Terminal)
1. Switch to the **Cymbal Order & Inventory Ledger** browser tab and point out the live PostgreSQL records, **Hyperdisk Balanced** badge, and **Secret Manager CSI** verification panel.
2. In **Bastion Terminal**, simulate an unexpected database pod crash:
   ```bash
   oc delete pod cymbal-ledger-db-0 -n cymbal-stateful
   oc get pods -n cymbal-stateful -w
   ```
3. Within ~15–20 seconds, `cymbal-ledger-db-0` returns to `Running (1/1)`, automatically re-attaches the same `hyperdisk-balanced` volume, and re-mounts the Secret Manager credentials.
4. Refresh the **Cymbal Ledger UI** in the browser to prove **zero data loss**.

---

## Act 4: Option 3 — Public Edge Exposure with Cloud Armor WAF (CRS 4.22), L7 DDoS & Cloud CDN (10–12 mins)

> **Storyline**: *"Our OpenShift cluster is 100% private with zero public IPs on any node. How do we safely expose a public-facing customer storefront with Google-scale WAF, DDoS protection, and global edge caching — without exposing the OpenShift API or Console?"*

### 4.1 Open the Public Storefront Directly Over HTTPS (Browser — No IAP Tunnel!)
- Switch to `https://cymbal.<PUBLIC_VIP>.nip.io` in your browser.
- **Highlight**:
  - Traffic hits a **Global Static Anycast IP** across 180+ Google Edge POPs, terminates TLS 1.2/1.3 (`MODERN` SSL Policy) at the **Global External Application Load Balancer**, passes through **Google Cloud Armor**, and routes directly over Google's internal SDN to private worker VMs via **Zonal `GCE_VM_IP_PORT` NEGs** (`tcp:30080` only, restricted by `${PREFIX}-allow-gfe-public-neg`).
  - The OpenShift API (`:6443`) and Web Console remain **100% unreachable** from the internet.

### 4.2 Run the Live Security Headers, Cloud CDN & OWASP CRS 4.22 Attack Suite (Bastion Terminal)
```bash
cd ~/osd-setup/workloads/option3-public-waf-ddos
./scripts/03-test-waf-and-ddos.sh
```
Walk through the live output section by section:
1. **Custom Edge Security Headers**: Show `strict-transport-security`, `x-content-type-options: nosniff`, and `x-frame-options: DENY`.
2. **Google Cloud CDN Acceleration**: Show `/static/catalog.json` transitioning from `x-cdn-cache-status: MISS` $\rightarrow$ **`HIT`** (served from Google Edge POPs, offloading OpenShift pods).
3. **OWASP ModSecurity CRS 4.22 WAF Blocks (`Priority 1000–1008`)**: Show all 8 simulated attacks returning **`[PASS - BLOCKED (403 Forbidden)]`** at Google's Edge before ever reaching the VPC:
   - SQL Injection (`sqli-v422-stable`)
   - Cross-Site Scripting (`xss-v422-stable`)
   - Local File Inclusion (`lfi-v422-stable`)
   - Remote Code Execution (`rce-v422-stable`)
   - Vulnerability Scanner (`scannerdetection-v422-stable`, `sqlmap/1.6`)
   - Remote File Inclusion / SSRF (`rfi-v422-stable`)
   - Session Fixation (`sessionfixation-v422-stable`)
   - Generic / SSTI Injection (`generic-v422-stable`)
4. *(Interactive Browser Option)* Click any red **Test SQL Injection / XSS / LFI / RCE** button directly on `https://cymbal.<PUBLIC_VIP>.nip.io` to show the live Google Cloud Armor `403 Forbidden` block page in the browser.

### 4.3 Live L7 DDoS Rate-Limiting Demo & Cloud Logging Telemetry (Optional — Bans Your IP for 120s)
> [!NOTE]
> Run this **at the end of Act 4**, because Cloud Armor Rule `Priority 2000` (`rate-based-ban`) will ban your client IP with `HTTP 429` for `120 seconds`.

```bash
./scripts/03-test-waf-and-ddos.sh --test-ddos
```
- Point out **`[PASS - RATE LIMITED (429 Too Many Requests)]`** once the burst crosses `100 req/min`.
- Open **Google Cloud Console $\rightarrow$ Cloud Armor $\rightarrow$ `${PREFIX}-cloud-armor-waf`** (or **Logs Explorer**) to show the 100% sampled `enforcedSecurityPolicy` telemetry (`outcome: DENY`, `priority: 1000–1008 / 2000`).

---

## Post-Demo Wrap-Up & Cost Control

### Option A: Pause Environment Between Demos (Saves ~80–85% Compute Cost)
On your **Local Workstation**:
```bash
# Stop the IAP tunnel (Ctrl+C in Terminal Tab 1), then gracefully stop all OSD VMs + Bastion:
./scripts/08-stop-start-vms.sh stop
```
*(Note: If you want to eliminate Phase 3 Global ALB/Cloud Armor charges between demos while keeping the cluster, run `~/osd-setup/workloads/option3-public-waf-ddos/scripts/04-cleanup-public-waf.sh` before stopping the VMs).*

### Option B: Full Teardown
See [Step 9 in `docs/step-by-step-guide.md`](step-by-step-guide.md#step-9-how-to-remove-the-workloads-cluster--infrastructure-07-cleanupsh) to cleanly remove all Phase 2/3 workloads, the OSD cluster, WIF config, Bastion VM, and VPC.
