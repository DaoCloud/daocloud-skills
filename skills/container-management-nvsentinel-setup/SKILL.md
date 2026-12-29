---
name: container-management:nvsentinel-setup
description: >
  Use when a user asks to install, configure, upgrade, verify, or troubleshoot
  NVSentinel GPU fault protection, gpu-health-recorder, or Kpanda GPU health
  integration on DCE clusters. Covers prerequisites (cert-manager, StorageClass,
  DCGM, GPU drivers, Insight), nvsentinel actionScope/values, external MongoDB
  TLS/SCRAM mapping, Kpanda GPUHealth feature gate, offline charts-syncer
  deployment, circuit-breaker recovery, and issues where GPU device list or
  gpuHealth fields are empty or return 503/504. Also use for Chinese requests
  like NVSentinel 安装、GPU 故障防护配置、gpu-health-recorder 部署、Kpanda 开启
  GPUHealth、NVSentinel 熔断恢复、GPU 列表为空、GPU 健康状态为空.
---

# NVSentinel & Kpanda GPU Fault Protection Setup

Guide end-to-end installation, configuration, verification, and troubleshooting
across the **Global cluster (Kpanda)** and **Member cluster (NVSentinel +
gpu-health-recorder + GPU/Insight prerequisites)**.

**REQUIRED SUB-SKILL:** Use `dce` for DCE cluster/addon API discovery and checks.

**MUTATION SAFETY:** Never install, upgrade, patch, label, or restart cluster
resources without explicit user confirmation of the target cluster and parameters.

## Architecture & Component Boundaries

| Component | Cluster / Namespace | Responsibility | Required |
|---|---|---|---|
| **GPU Driver + DCGM** | Member (`gpu-operator` / host) | Provides GPU devices and DCGM health telemetry (`:5555`) | Yes (GPU nodes) |
| **insight-agent** | Member (`insight-system`) | Ships `kpanda_gpu_device_info` to the Global cluster's Insight | Yes (GPU list UI) |
| **cert-manager** | Member (`cert-manager`) | Issues mTLS certificates for in-cluster Percona MongoDB | Yes (in-cluster MongoDB) |
| **nvsentinel** (`v1.31.0+`) | Member (`nvsentinel`) | Health monitors, event store, and optional quarantine/drain/remediation | Yes |
| **gpu-health-recorder** | Member (`nvsentinel`) | Consumes NVSentinel MongoDB events and serves gRPC to Kpanda | Yes (Kpanda health UI) |
| **kpanda-apiserver / controller-manager** | Global (`kpanda-system`) | Queries recorder over gRPC when `GPUHealth=true` is enabled | Yes |

## Workflow

### Step 1 — Pre-Flight Cluster & Environment Checks

Before installing or diagnosing, verify both the Global cluster and target Member cluster:

1. **Identify target member cluster via `dce`**:
   ```bash
   dce container-management cluster list-clusters -o json
   dce container-management core list-nodes --cluster <cluster> -o json
   dce container-management clustersetting list-gpu-setting --cluster <cluster> --available-enable=true -o json
   ```
2. **Verify Member cluster prerequisites (`kubectl` against member cluster)**:
   - **Real NVIDIA GPUs & labels**: GPU nodes carry `nvidia.com/gpu.present=true` and `runtimeClassName: nvidia` exists (for DRA / GPUCluster mode, set `nvsentinel.global.gpuDraEnabled=true` instead).
   - **Driver mode**: Check whether NVIDIA driver is installed on the host (DCE default: `assumeDriverInstalled=true`) or via GPU Operator driver DaemonSet (`assumeDriverInstalled=false`).
   - **DCGM reachable**: Default `operator-service` tries `nvidia-dcgm-dra.gpu-operator.svc:5555,nvidia-dcgm.gpu-operator.svc:5555`.
   - **cert-manager & default StorageClass**: Required for in-cluster Percona MongoDB (`8Gi` RWO PVC by default).
   - **Prometheus Operator**: If `monitoring.coreos.com/v1` `PodMonitor` CRD is absent, plan `nvsentinel.podMonitor.enabled=false`.
   - **Insight target**: Confirm member `insight-agent` reports to the **current Global cluster's Insight** (migrated clusters often still point to an old DCE host, leaving GPU lists empty).
3. **Verify Global cluster Kpanda feature gate**:
   ```bash
   kubectl -n kpanda-system get deploy kpanda-apiserver \
     -o jsonpath='{.spec.template.spec.containers[0].command}{"\n"}'
   ```
   Confirm whether `--feature-gates` includes `GPUHealth=true`.

### Step 2 — Member Cluster: Install & Configure `nvsentinel`

Install the DCE repackaged `nvsentinel` chart (`v1.31.0+`) into namespace `nvsentinel`.

#### Choose `nvsentinel.global.actionScope` (Start Conservative)

| `actionScope` | Auto-Deployed Components | Behavior |
|---|---|---|
| `detect-only` *(default)* | Monitors + `platform-connectors` + `labeler` + `metadata-collector` + `mongodb-store` | Detect, record, and update Node Conditions only; zero workload impact |
| `quarantine` | Above + `fault-quarantine` | Cordons nodes matching enabled fatal rules (`gpu` & `syslog` default to `warn`; switch to `auto` to cordon) |
| `drain` | Above + `node-drainer` | Drains pods per `defaultDrainMode` (`AllowCompletion` / `Immediate` / `DeleteAfterTimeout`) |
| `remediate` | Above + `fault-remediation` + `janitor` + `janitor-provider` (+ `lifecycle-manager` if `postRemediationValidation.enabled=true`) | Runs `GPUReset` + partial drain (`single-gpu`) or `RebootNode` (`node-reboot`), with optional post-reboot `dcgmi diag` |

**CRITICAL — Never use `global.dryRun=true` as a detect-only mode:**
- `global.dryRun=true` still advances MongoDB remediation state and writes observation annotations / `nvsentinel-state` labels to Nodes, causing `gpu-health-recorder` to push Phase 1 records into later phases (returning `PHASE_UNSPECIFIED`).
- Always use `nvsentinel.global.actionScope=detect-only` when you only want detection and recording.

**Install example (Phase 1 / initial observation):**
```bash
helm upgrade --install nvsentinel <addon-repo>/nvsentinel \
  --namespace nvsentinel --create-namespace \
  --version <chart-version>
```

Adjust non-schema infrastructure values in YAML / `--set` when needed:
- `nvsentinel.labeler.assumeDriverInstalled=false` when GPU Operator installs the driver container (default `true` for host drivers).
- `nvsentinel.mongodb-store.psmdb-db.replsets.rs0.size=3` and `unsafeFlags.replsetSize=false` for HA on >= 3 nodes (default `1`).
- `nvsentinel.podMonitor.enabled=false` if Prometheus Operator CRDs are not installed.

For the full 22-field Schema-to-Values mapping, helper linkages, and 7 render-time validation guardrails, see [references/configuration-reference.md](references/configuration-reference.md).

### Step 3 — Member Cluster: Install `gpu-health-recorder`

Install `gpu-health-recorder` in the **same namespace** as NVSentinel (`nvsentinel`). Keep the Helm release name `gpu-health-recorder` so the Service resolves at Kpanda's default `nvsentinel/gpu-health-recorder` port `grpc` (`9443`).

**In-cluster MongoDB (default):**
```bash
helm upgrade --install gpu-health-recorder <nvsentinel-repo>/gpu-health-recorder \
  --namespace nvsentinel \
  --version <chart-version>
```
- Automatically reuses `<nvs-release>-datastore-config` (`nvsentinel-datastore-config`) and `mongo-app-client-cert-secret`. If the NVSentinel release name differs, set `nvsentinel.datastoreConfigMap=<nvs-release>-datastore-config`.

**External MongoDB (`nvsentinel.global.mongodbStore.enabled=false`):**
- Pass `nvsentinel.mongoUriSecret` matching NVSentinel's `global.datastore.credentialsFromSecret.name`.
- For **SCRAM + private CA**, set `nvsentinel.clientCertSecret=<ca-secret>` **and `nvsentinel.caOnly=true`** — omitting `caOnly: true` when the Secret also holds `tls.crt`/`tls.key` (common with cert-manager) switches authentication to X.509 and breaks SCRAM credentials.
- See [references/configuration-reference.md](references/configuration-reference.md) for the complete 5-mode Secret/TLS mapping and offline `charts-syncer` import guide.

### Step 4 — Global Cluster: Enable Kpanda `GPUHealth`

Update the Global cluster `kpanda` Helm release (preserve any existing feature gates — append `GPUHealth=true`, never overwrite existing flags):

```yaml
apiServer:
  featureGates: "GPUHealth=true"
  gpuHealth:
    nvsentinelHealthRecorder:
      portForward:
        enabled: true          # true: tunnel via member kube-apiserver; false: direct via Service annotation
      service:
        namespace: nvsentinel
        name: gpu-health-recorder
        portName: grpc
      tls:
        clientSecretName: ""   # set when recorder enables mTLS (Secret keys: tls.crt, tls.key, ca.crt)
        serverName: ""
      queryTimeout: 10s
```

Also ensure the target member cluster has the matching GPU type enabled in Kpanda Cluster Settings.

### Step 5 — Post-Install Verification

Run all checks before reporting success:

```bash
# Member cluster
kubectl get pods -n nvsentinel
kubectl get psmdb -n nvsentinel
kubectl get svc gpu-health-recorder -n nvsentinel \
  -o jsonpath='{.metadata.name} {.spec.ports[*].name}:{.spec.ports[*].port}{"\n"}'
kubectl get nodes -L nvidia.com/gpu.present,nvsentinel.dgxc.nvidia.com/driver.installed

# Global cluster
kubectl -n kpanda-system get deploy kpanda-apiserver \
  -o jsonpath='{.spec.template.spec.containers[0].command}{"\n"}' | grep GPUHealth
```

Expected results:
- All NVSentinel and `gpu-health-recorder` pods are `Running`/`Ready`, and `PerconaServerMongoDB` status is `ready`.
- Service reports `gpu-health-recorder grpc:9443`.
- GPU nodes have `nvsentinel.dgxc.nvidia.com/driver.installed=true` (required for `gpu-health-monitor`, `syslog-health-monitor`, and `metadata-collector` DaemonSets to schedule).
- Kpanda GPU device list shows cards and `includeGpuHealth: true` returns health data.

## Operational Runbooks

### Opt Out / Re-Enable a Single Node
```bash
# Pause automated quarantine/drain/remediation for one node (detection still records)
kubectl label node <node-name> nvsentinel.dgxc.nvidia.com/managed=false

# Resume automated handling
kubectl label node <node-name> nvsentinel.dgxc.nvidia.com/managed-
```

### Recover from a Tripped Circuit Breaker
When `cm/circuit-breaker` is `TRIPPED`, `fault-quarantine` halts **all** event processing — including automatic uncordon on recovery — and does **not** auto-reset:
```bash
kubectl get cm circuit-breaker -n nvsentinel -o yaml
# 1. Investigate root cause and manually uncordon confirmed healthy nodes:
kubectl uncordon <node-name>
# 2. Reset breaker (CREATE drops backlogged events to avoid immediate re-trip; RESUME replays them):
kubectl patch cm circuit-breaker -n nvsentinel \
  --type=merge -p '{"data":{"status":"CLOSED","cursor":"CREATE"}}'
# 3. Restart fault-quarantine:
kubectl rollout restart deployment/fault-quarantine -n nvsentinel
```

## Common Pitfalls & Known Behaviors

| Symptom | Root Cause | Fix |
|---|---|---|
| Kpanda GPU list is empty | No physical/passthrough NVIDIA GPU, missing GPU Operator, or `insight-agent` still ships metrics to a different DCE Global host | Verify `nvidia.com/gpu.present=true` and check `insight-system` `insight-agent` remote-write target |
| Node/GPU lists work, but `gpuHealth` is empty | Global `kpanda-apiserver` lacks `GPUHealth=true`, or `gpu-health-recorder` is missing / Service name != `nvsentinel/gpu-health-recorder:grpc` | Enable `GPUHealth=true`; install/align `gpu-health-recorder` namespace, Service name, and `grpc` port |
| `ListNodes` / `GetNode` / `ListGPUDevices` return HTTP 503/504 (even for CPU nodes) | `gpu-health-recorder` is installed but crashed/unreachable or exceeded `queryTimeout` (default `10s`) when `includeGpuHealth=true` | Restore `gpu-health-recorder` health and add Pod readiness alerts |
| `gpu-health-monitor` / `syslog-health-monitor` / `metadata-collector` DaemonSets have 0 Pods | Nodes lack `nvsentinel.dgxc.nvidia.com/driver.installed=true` due to `assumeDriverInstalled` mismatch | Set `nvsentinel.labeler.assumeDriverInstalled=true` for host drivers or `false` for GPU Operator driver containers |
| `helm install/upgrade` fails with validation error | One of the 7 render-time guardrails caught a CrashLoop or unsafe config (e.g., empty `enabledChecks`, all-zero circuit-breaker thresholds, `node-reboot` + `partialDrainEnabled=true`) | Fix the reported value conflict; see [references/configuration-reference.md](references/configuration-reference.md) |
| Lowering `actionScope` leaves nodes cordoned | Lowering scope removes higher-tier controllers and does not auto-uncordon nodes already under remediation | Manually verify and `kubectl uncordon` remaining cordoned nodes |

## Rules

- Always verify target cluster identity and prerequisites before proposing or running installs.
- Obtain explicit user confirmation before any cluster mutation (`helm upgrade --install`, `kubectl patch/label/uncordon`, Kpanda feature-gate changes).
- Never overwrite existing `--feature-gates` values on `kpanda-apiserver`; merge `GPUHealth=true` with existing flags.
- Never recommend `global.dryRun=true` for detect-only monitoring; use `actionScope=detect-only`.
- Never expose credentials or kubeconfig secrets in output.
