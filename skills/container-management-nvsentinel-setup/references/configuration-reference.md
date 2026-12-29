# NVSentinel & gpu-health-recorder Configuration Reference

Reference tables for the DCE repackaged `nvsentinel` (`v1.31.0+`) Helm chart,
`gpu-health-recorder`, and offline deployment.

---

## 1. NVSentinel Schema Fields (22 Fields)

All paths live under the wrapper key `nvsentinel.`.

### Core Protection Settings

| Values Path | Type / Enum | Default | Notes |
|---|---|---|---|
| `nvsentinel.global.actionScope` | `detect-only` \| `quarantine` \| `drain` \| `remediate` | `detect-only` | Master pipeline gate controlling 6 downstream subcharts; when non-empty, supersedes `global.faultQuarantine.enabled` etc. |
| `nvsentinel.global.gpuHealthMonitor.enabled` | `boolean` | `true` | DCGM GPU health monitoring (ECC, PCIe, NVLink) |
| `nvsentinel.global.syslogHealthMonitor.enabled` | `boolean` | `true` | Kernel log monitoring (XID, SXID, GPU Fallen Off Bus) |
| `nvsentinel.global.nicHealthMonitor.enabled` | `boolean` | `false` | IB / RoCE port, link state, and error counters |
| `nvsentinel.global.kubernetesObjectMonitor.enabled` | `boolean` | `false` | Detects nodes continuously `NotReady > 2h` (bare-metal requires manual replacement) |
| `nvsentinel.global.remediationMode` | `single-gpu` \| `node-reboot` | `single-gpu` | Active in `remediate` only. `single-gpu` maps `COMPONENT_RESET` to `GPUReset` + `partialDrainEnabled=true`; `node-reboot` keeps `RebootNode` |
| `nvsentinel.global.postRemediationValidation.enabled` | `boolean` | `false` | Active in `remediate` only. Deploys `lifecycle-manager` and enables `fault-quarantine` `[validation]` + `validationrequests` RBAC |

### Detection Sub-Settings

| Values Path | Type / Enum | Default | Notes |
|---|---|---|---|
| `nvsentinel.gpu-health-monitor.dcgmFieldsMonitoring.gpuTempLimitMonitoringEnabled` | `boolean` | `true` | Enables GPU thermal margin monitoring |
| `nvsentinel.gpu-health-monitor.dcgmFieldsMonitoring.gpuTempLimitStoreOnly` | `boolean` | `true` | Records overheat events as `STORE_ONLY` alerts without treating them as fatal |
| `nvsentinel.syslog-health-monitor.enabledChecks` | `string[]` (`SysLogsXIDError`, `SysLogsSXIDError`, `SysLogsGPUFallenOff`) | All 3 | Must be non-empty when `syslogHealthMonitor.enabled=true` |
| `nvsentinel.platformConnector.dedup.enabled` | `boolean` | `false` | Suppresses repeated Syslog XID/SXID automated actions within 3 minutes while still recording events |

### Quarantine & Circuit Breaker (`actionScope != detect-only`)

| Values Path | Type / Enum | Default | Notes |
|---|---|---|---|
| `nvsentinel.fault-quarantine.builtinRuleToggles.gpu` | `auto` \| `warn` | `warn` | Controls built-in `GPU fatal error ruleset` |
| `nvsentinel.fault-quarantine.builtinRuleToggles.syslog` | `auto` \| `warn` | `warn` | Controls built-in `Syslog fatal error ruleset` |
| `nvsentinel.fault-quarantine.builtinRuleToggles.nic` | `auto` \| `warn` | `auto` | Controls built-in `NIC health monitor fatal error ruleset` |
| `nvsentinel.fault-quarantine.builtinRuleToggles.k8sObject` | `auto` \| `warn` | `auto` | Controls built-in `Kubernetes object monitor fatal error ruleset` |
| `nvsentinel.fault-quarantine.circuitBreaker.enabled` | `boolean` | `true` | Halts both auto-quarantine and auto-uncordon once tripped; requires manual reset |
| `nvsentinel.fault-quarantine.circuitBreaker.maxCordonedNodes` | `integer >= 0` | `0` | Standing cap on simultaneously NVSentinel-cordoned nodes (`0` = unlimited) |
| `nvsentinel.fault-quarantine.circuitBreaker.percentage` | `integer [0, 100]` | `50` | 5-minute window rate cap as % of GPU nodes (`math.Ceil`, `0` = unlimited) |

### Node Draining (`drain` / `remediate`)

| Values Path | Type / Enum | Default | Notes |
|---|---|---|---|
| `nvsentinel.node-drainer.defaultDrainMode` | `AllowCompletion` \| `Immediate` \| `DeleteAfterTimeout` | `AllowCompletion` | Drives default wildcard `*` `userNamespaces` entry |
| `nvsentinel.node-drainer.deleteAfterTimeoutMinutes` | `integer >= 1` | `60` | Used when `defaultDrainMode=DeleteAfterTimeout`; counted from health event creation time |
| `nvsentinel.node-drainer.drainGPUPods` | `boolean` | `false` | Evicts all GPU Pods on the node while leaving CPU-only Pods running (full reboot still interrupts them) |

### Remediation Limits (`remediate`)

| Values Path | Type / Enum | Default | Notes |
|---|---|---|---|
| `nvsentinel.fault-remediation.maxRemediationAttempts` | `integer >= 0` | `2` | Cumulative count per remediation action before escalating to manual handling (`0` = unlimited) |

---

## 2. Key Non-Schema Infrastructure Values (YAML Only)

| Values Path | Default | Purpose |
|---|---|---|
| `nvsentinel.labeler.assumeDriverInstalled` | `true` | `true` for host-installed NVIDIA driver (DCE default); `false` for GPU Operator driver container |
| `nvsentinel.mongodb-store.psmdb-db.replsets.rs0.size` | `1` | MongoDB replica count (`3` for HA; requires >= 3 nodes) |
| `nvsentinel.mongodb-store.psmdb-db.unsafeFlags.replsetSize` | `true` | Required for `< 3` or even replica count; set `false` with 3 replicas |
| `nvsentinel.mongodb-store.psmdb-db.replsets.rs0.volumeSpec.pvc.storageClassName` | `""` | Override StorageClass for `8Gi` MongoDB PVC |
| `nvsentinel.global.dcgm.mode` | `operator-service` | `operator-service` \| `external-hostengine` \| `embedded-mode` |
| `nvsentinel.global.dcgm.service.endpoint` | `nvidia-dcgm-dra.gpu-operator.svc,nvidia-dcgm.gpu-operator.svc` | Comma-separated DCGM service hosts tried in order |
| `nvsentinel.global.gpuDraEnabled` | `false` | Set `true` in GPU Operator GPUCluster (DRA) mode |
| `nvsentinel.global.imagePullSecrets` | `[]` | Private registry pull secrets |
| `nvsentinel.global.systemNodeSelector` | `{}` | Pin control-plane Deployments to management nodes |
| `nvsentinel.janitor-provider.csp.provider` | `generic` | Bare-metal/generic privileged-pod reboot provider |
| `nvsentinel.podMonitor.enabled` | `true` | Set `false` when Prometheus Operator CRDs are absent |

---

## 3. Helper Linkages & Render-Time Guardrails

### Automatic Linkages
- **`remediate` + `single-gpu`**: Maps `COMPONENT_RESET` to `GPUReset`, injects `gpureset-template.yaml`, grants `gpuresets` RBAC, and derives `partialDrainEnabled=true` for both `node-drainer` and `fault-quarantine.validation`.
- **`remediate` + `node-reboot` + `postRemediationValidation.enabled=true`**: Expands built-in `Post-reboot validation` CEL expression from `event.recommendedAction in [15, 24]` to `[2, 15, 24]` so `COMPONENT_RESET` (2) also runs `dcgm-diag-test` after full reboot.
- **`builtinRuleToggles`**: Toggles only the 4 named built-in rulesets without modifying custom or other built-in rulesets.

### 7 Render-Time `fail` Validations
1. At least one of the 4 detection sources must be enabled.
2. `syslog-health-monitor.enabledChecks` must be non-empty when `syslogHealthMonitor.enabled=true` (prevents startup exit).
3. When `fault-quarantine` and `circuitBreaker.enabled=true`, at least one of `percentage`, `maxNodes`, `maxCordonedNodes`, or `maxCordonedPercentage` must be `> 0` (prevents startup CrashLoop).
4. Enum checks on `actionScope`, `remediationMode`, `defaultDrainMode`, and `builtinRuleToggles.*`.
5. Rejects effective `partialDrainEnabled=true` when `remediationMode=node-reboot` and `COMPONENT_RESET` maps to `RebootNode`.
6. Rejects empty `node-drainer` strategies (requires non-empty `userNamespaces`, non-empty `podDrainPolicies`, or cluster-wide `customDrain` with empty `nodeSelector`).
7. Rejects conflicting `mode` between a single wildcard `userNamespaces: [{name: "*", mode: ...}]` and `defaultDrainMode`.

---

## 4. `gpu-health-recorder` External MongoDB Mapping

When `nvsentinel.global.mongodbStore.enabled=false`:

| NVSentinel Setting | `gpu-health-recorder` Value |
|---|---|
| `global.datastore.credentialsFromSecret.name` | `nvsentinel.mongoUriSecret` (Secret containing `MONGODB_URI`) |
| `global.datastore.auth.clientCertSecretName` (X.509) | `nvsentinel.clientCertSecret` |
| `global.datastore.certificates.{certKey,keyKey,caKey}` | `nvsentinel.certKeys.{cert,key,ca}` |
| `global.datastore.tls.caSecretName` (SCRAM + private CA) | `nvsentinel.clientCertSecret` + **`nvsentinel.caOnly: true`** |
| SCRAM + system CA | `nvsentinel.clientCertSecret: ""` |

---

## 5. Offline Import (`charts-syncer`)

Both charts ship `.relok8s-images.yaml` and support DCE `charts-syncer` image relocation:

```yaml
# offline-import.yaml
source:
  intermediateBundlesPath: ./<bundle-dir>
target:
  containerRegistry: registry.example.com
  containerRepository: nvsentinel
  repo:
    kind: HARBOR
    url: https://registry.example.com/chartrepo/nvsentinel
    auth:
      username: <chart-user>
      password: <chart-password>
  containers:
    auth:
      username: <registry-user>
      password: <registry-password>
```

```bash
charts-syncer sync --config offline-import.yaml
```
