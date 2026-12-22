# Module `postgresql`

## Source

- Backend: `swagger`
- Source kind: `git`
- Repository: `https://github.com/DaoCloud/daocloud-api-docs.git`
- Pinned tag: `fdb1444c45f1b6daa07b27204906187fb3b72077`
- Files: `docs/openapi/mcamel/postgresql/postgresql-v0.22.1.json`
- Resolved SHA: `fdb1444c45f1b6daa07b27204906187fb3b72077`
- Reproducible: yes

## CloudShellService

### `dce postgresql cloudshellservice create-cloud-shell`

- Summary: CloudShellService_CreateCloudShell
- HTTP: `POST /apis/mcamel.io/postgresql/v1alpha2/cloudshells`
- Auth: required
- Body: required
- Flags: none

### `dce postgresql cloudshellservice delete-cloud-shell`

- Summary: DeleteCloudShell delete a cloudshell in golobal cluster.
- HTTP: `DELETE /apis/mcamel.io/postgresql/v1alpha2/cloudshells/{name}`
- Auth: required
- Body: none
- Flags:
  - `--name` (path, required): name

### `dce postgresql cloudshellservice get-cloud-shell`

- Summary: GetCloudShell get a cloudshell in golobal cluster.
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/cloudshells/{name}`
- Auth: required
- Body: none
- Flags:
  - `--name` (path, required): name

## Cluster

### `dce postgresql cluster get-all-event-kinds-list`

- Summary: Cluster_GetAllEventKindsList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{cluster}/all-events-kinds`
- Auth: required
- Body: none
- Flags:
  - `--cluster` (path, required): cluster
- Output: list path `data`

### `dce postgresql cluster get-all-event-list`

- Summary: Cluster_GetAllEventList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/{cluster}/{namespace}/{name}/all-events`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--cluster` (path, required): cluster
  - `--namespace` (path, required): namespace
  - `--name` (path, required): name
  - `--page` (query, int32): page
  - `--page-size` (query, int32): pageSize
  - `--sort-dir` (query, default `ASC`, one of: `ASC` | `DESC`): sortDir
  - `--sort-by` (query): sortBy
  - `--search-key` (query): searchKey
  - `--event-type` (query, default `EVENT_TYPE_UNSPECIFIED`, one of: `EVENT_TYPE_UNSPECIFIED` | `Normal` | `Warning`): - EVENT_TYPE_UNSPECIFIED: This is only a meaningless placeholder, to avoid zero not return.
  - `--kind-name` (query): kindName
- Output: list path `items`; columns `metadata.name`, `metadata.namespace`, `kind`, `type`, `metadata.creationTimestamp`, `apiVersion`; pagination `page`

### `dce postgresql cluster get-all-visible-workspace-cluster-list`

- Summary: Cluster_GetAllVisibleWorkspaceClusterList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/clusters`
- Auth: required
- Body: none
- Flags: none
- Output: list path `clusters`; columns `metadata.name`

### `dce postgresql cluster get-all-visible-workspace-cluster-namespace-list`

- Summary: Cluster_GetAllVisibleWorkspaceClusterNamespaceList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{cluster}/namespaces`
- Auth: required
- Body: none
- Flags:
  - `--cluster` (path, required): cluster
- Output: list path `items`; columns `namespace`, `cluster`, `workspaceId`, `workspaceName`

### `dce postgresql cluster get-all-visible-workspace-permissions-list`

- Summary: Cluster_GetAllVisibleWorkspacePermissionsList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/permissions`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (query, int64): workspaceId

### `dce postgresql cluster get-cluster`

- Summary: Cluster_GetCluster
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/clusters/{name}`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int64): workspaceId
  - `--name` (path, required): @inject_tag: v:"required&#35;choose clusterName!"

### `dce postgresql cluster get-cluster-hostnetwork-ports`

- Summary: Cluster_GetClusterHostnetworkPorts
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/hostnetwork-ports`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--cluster` (query): @inject_tag: v:"required&#35;Input Cluster"
- Output: list path `items`

### `dce postgresql cluster get-cluster-list`

- Summary: Cluster_GetClusterList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/clusters`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--search-key` (query): searchKey
- Output: list path `items`

### `dce postgresql cluster get-cluster-namespace-list`

- Summary: Cluster_GetClusterNamespaceList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/{cluster}/namespaces`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): @inject_tag: v:"required&#35;请输入WSid"
  - `--cluster` (path, required): @inject_tag: v:"required&#35;请输入Cluster"
- Output: list path `items`

### `dce postgresql cluster get-cluster-node-label-list`

- Summary: Cluster_GetClusterNodeLabelList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{cluster}/nodelabels`
- Auth: required
- Body: none
- Flags:
  - `--cluster` (path, required): @inject_tag: v:"required&#35;请输入Cluster"
- Output: list path `items`; columns `key`

### `dce postgresql cluster get-cluster-node-list`

- Summary: Cluster_GetClusterNodeList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/clusters/{cluster}/nodes`
- Auth: required
- Body: none
- Flags:
  - `--cluster` (path, required): cluster
- Output: list path `items`; columns `name`

### `dce postgresql cluster get-cluster-node-port-list`

- Summary: Cluster_GetClusterNodePortList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{cluster}/nodeports`
- Auth: required
- Body: none
- Flags:
  - `--cluster` (path, required): @inject_tag: v:"required&#35;请输入Cluster"
- Output: list path `items`

### `dce postgresql cluster get-cluster-node-taint-list`

- Summary: Cluster_GetClusterNodeTaintList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/clusters/{cluster}/nodes/taints`
- Auth: required
- Body: none
- Flags:
  - `--cluster` (path, required): cluster
  - `--node-name` (query): nodeName
- Output: list path `items`; columns `effect`, `key`, `nodeName`, `value`

### `dce postgresql cluster get-cluster-pod-label-list`

- Summary: Cluster_GetClusterPodLabelList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{cluster}/podlabels`
- Auth: required
- Body: none
- Flags:
  - `--cluster` (path, required): @inject_tag: v:"required&#35;请输入Cluster"
  - `--page` (query, int32): page
  - `--page-size` (query, int32): pageSize
  - `--search-key` (query): searchKey
  - `--filter-namespace` (query): filterNamespace
- Output: list path `items`; columns `key`; pagination `page`

### `dce postgresql cluster get-event-list`

- Summary: pod 列表上会使用
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{cluster}/{namespace}/events`
- Auth: required
- Body: none
- Flags:
  - `--cluster` (path, required): cluster represents the name of deployment belongs to.
  - `--namespace` (path, required): Namespace represents which namespace the deployment belongs to.
  - `--kind` (query, default `KIND_UNSPECIFIED`, one of: `KIND_UNSPECIFIED` | `Pod`): Kind represents what type of event is needed.
  - `--kind-name` (query): The name of involvedObject.
  - `--page` (query, int32): page
  - `--page-size` (query, int32): pageSize
  - `--type` (query): Type is used for query, showing events of specified type.
- Output: list path `items`; columns `type`, `lastTimestamp`, `message`, `reason`; pagination `page`

### `dce postgresql cluster get-insight-agent-status`

- Summary: Cluster_GetInsightAgentStatus
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{cluster}/insight/status`
- Auth: required
- Body: none
- Flags:
  - `--cluster` (path, required): cluster

### `dce postgresql cluster get-install-version`

- Summary: Cluster_GetInstallVersion
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{cluster}/install-version`
- Auth: required
- Body: none
- Flags:
  - `--cluster` (path, required): cluster

### `dce postgresql cluster get-metallb-ip-address-pools-list`

- Summary: Cluster_GetMetallbIPAddressPoolsList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{cluster}/lbaddress/pools`
- Auth: required
- Body: none
- Flags:
  - `--cluster` (path, required): mcamel_type is holdplace for mcamel type.
- Output: list path `items`; columns `name`, `autoAssign`, `avoidBuggyIPs`

### `dce postgresql cluster get-permissions-list`

- Summary: Cluster_GetPermissionsList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/permissions`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int64): workspaceId

### `dce postgresql cluster get-resource-quota`

- Summary: Cluster_GetResourceQuota
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{cluster}/{namespace}/resourcequota`
- Auth: required
- Body: none
- Flags:
  - `--cluster` (path, required): @inject_tag: v:"required&#35;choose cluster"
  - `--namespace` (path, required): @inject_tag: v:"required&#35;choose namespace"

### `dce postgresql cluster get-workspace-list`

- Summary: Cluster_GetWorkspaceList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/workspaces`
- Auth: required
- Body: none
- Flags:
  - `--page` (query, int32): page
  - `--page-size` (query, int32): pageSize
  - `--sort-dir` (query, default `ASC`, one of: `ASC` | `DESC`): sortDir
  - `--sort-by` (query): sortBy
  - `--search-key` (query): searchKey
- Output: list path `items`; columns `alias`, `visible`, `workspaceId`; pagination `page`

### `dce postgresql cluster install-file`

- Summary: Cluster_InstallFile
- HTTP: `POST /apis/mcamel.io/postgresql/v1alpha2/{cluster}/install-file`
- Auth: required
- Body: required
- Flags:
  - `--cluster` (path, required): cluster

### `dce postgresql cluster restart-instance`

- Summary: Cluster_RestartInstance
- HTTP: `POST /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/restart`
- Auth: required
- Body: required
- Flags:
  - `--workspace-id` (path, required, int64): workspaceId

## Metric

### `dce postgresql metric get-alerts-list`

- Summary: Metric_GetAlertsList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/{cluster}/{namespace}/{name}/alerts`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--cluster` (path, required): @inject_tag: v:"required&#35;input cluster!"
  - `--namespace` (path, required): @inject_tag: v:"required&#35;input namespace!"
  - `--name` (path, required): @inject_tag: v:"required&#35;input name!"
  - `--page` (query, int32): page
  - `--page-size` (query, int32): pageSize
  - `--sort-dir` (query, default `ASC`, one of: `ASC` | `DESC`): sortDir
  - `--sort-by` (query): sortBy
  - `--search-key` (query): searchKey
- Output: list path `items`; columns `namespace`, `id`, `clusterName`, `description`, `groupId`, `groupName`; pagination `page`

## PostgresqlV2

### `dce postgresql postgresqlv2 create-bucket-exist-checking`

- Summary: PostgresqlV2_CreateBucketExistChecking
- HTTP: `PUT /apis/mcamel.io/postgresql/v1alpha2/postgresql/s3/config/checking`
- Auth: required
- Body: required
- Flags: none

### `dce postgresql postgresqlv2 create-postgresql`

- Summary: PostgresqlV2_CreatePostgresql
- HTTP: `POST /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresql`
- Auth: required
- Body: required
- Flags:
  - `--workspace-id` (path, required, int32): @inject_tag: v:"required&#35;choose workspace_id!"

### `dce postgresql postgresqlv2 create-postgresql-backup`

- Summary: PostgresqlV2_CreatePostgresqlBackup
- HTTP: `POST /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresql/{cluster}/{namespace}/{name}/backup`
- Auth: required
- Body: required
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--cluster` (path, required): @inject_tag: v:"update&#124;required&#35;RBAC error&#124;input clusterName!"
  - `--namespace` (path, required): @inject_tag: v:"required&#35;input namespace!"
  - `--name` (path, required): cluster's name

### `dce postgresql postgresqlv2 create-postgresql-restore`

- Summary: PostgresqlV2_CreatePostgresqlRestore
- HTTP: `POST /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresql/{cluster}/{namespace}/{name}/restore`
- Auth: required
- Body: required
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--cluster` (path, required): @inject_tag: v:"update
  - `--namespace` (path, required): @inject_tag: v:"required&#35;choose Namespace"
  - `--name` (path, required): name is source postgresql cluster get config from source mysql cluster

### `dce postgresql postgresqlv2 delete-postgresql`

- Summary: PostgresqlV2_DeletePostgresql
- HTTP: `DELETE /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresql/{cluster}/{namespace}/{name}`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--cluster` (path, required): @inject_tag: v:"delete&#124;required&#35;RBAC error&#124;unkonwn clusterName!"
  - `--namespace` (path, required): @inject_tag: v:"required&#35;unkonwn namespace!"
  - `--name` (path, required): @inject_tag: v:"regex:^[a-z][a-z0-9-]{0,38}[a-z0-9]$&#35;unknown name!"

### `dce postgresql postgresqlv2 delete-postgresql-backup`

- Summary: PostgresqlV2_DeletePostgresqlBackup
- HTTP: `DELETE /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresql/backups/{cluster}/{namespace}/{name}/backup/{backupName}`
- Auth: required
- Body: required
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--cluster` (path, required): @inject_tag: v:"update&#124;required&#35;RBAC error&#124;input clusterName!"
  - `--namespace` (path, required): @inject_tag: v:"required&#35;input namespace!"
  - `--name` (path, required): cluster's name
  - `--backup-name` (path, required): backup's name

### `dce postgresql postgresqlv2 delete-postgresqls`

- Summary: PostgresqlV2_DeletePostgresqls
- HTTP: `POST /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresqls`
- Auth: required
- Body: required
- Flags:
  - `--workspace-id` (path, required, int32): @inject_tag: v:"min:1&#124;get&#35;choose workspace_id!RBAC error"

### `dce postgresql postgresqlv2 get-all-visible-workspace-postgresql-list`

- Summary: PostgresqlV2_GetAllVisibleWorkspacePostgresqlList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/postgresqls`
- Auth: required
- Body: none
- Flags:
  - `--page` (query, int32): page
  - `--page-size` (query, int32): pageSize
  - `--search-key` (query): search_key 中间件实例名称
  - `--filter-cluster` (query): filterCluster
  - `--filter-namespace` (query): filterNamespace
  - `--filter-namespaces` (query): filterNamespaces
- Output: list path `items`; columns `metadata.name`, `metadata.namespace`, `kind`, `spec.version`, `metadata.creationTimestamp`, `apiVersion`; pagination `page`

### `dce postgresql postgresqlv2 get-postgresql`

- Summary: PostgresqlV2_GetPostgresql
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresql/{cluster}/{namespace}/{name}`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--cluster` (path, required): cluster
  - `--namespace` (path, required): namespace
  - `--name` (path, required): name

### `dce postgresql postgresqlv2 get-postgresql-backup-list`

- Summary: PostgresqlV2_GetPostgresqlBackupList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresql/{cluster}/{namespace}/{name}/backups`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--cluster` (path, required): @inject_tag: v:"required&#35;choose clusterName!"
  - `--namespace` (path, required): @inject_tag: v:"required&#35;choose Namespace"
  - `--name` (path, required): @inject_tag: v:"required&#35;input name!"
  - `--page` (query, int32): page
  - `--page-size` (query, int32): pageSize
  - `--sort-dir` (query, default `ASC`, one of: `ASC` | `DESC`): sortDir
  - `--sort-by` (query): sortBy
  - `--search-key` (query): searchKey
- Output: list path `items`; columns `metadata.name`, `metadata.namespace`, `metadata.creationTimestamp`; pagination `page`

### `dce postgresql postgresqlv2 get-postgresql-confs`

- Summary: PostgresqlV2_GetPostgresqlConfs
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresql/{cluster}/{namespace}/{name}/confs`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--cluster` (path, required): @inject_tag: v:"required&#35;choose clusterName!"
  - `--namespace` (path, required): @inject_tag: v:"required&#35;choose Namespace"
  - `--name` (path, required): @inject_tag: v:"required&#35;input name!"
  - `--page` (query, int32): page
  - `--page-size` (query, int32): pageSize
  - `--sort-dir` (query, default `ASC`, one of: `ASC` | `DESC`): sortDir
  - `--sort-by` (query): sortBy
  - `--search-key` (query): searchKey
- Output: list path `items`; columns `paramName`, `paramType`, `value`; pagination `page`

### `dce postgresql postgresqlv2 get-postgresql-grafana-addr`

- Summary: PostgresqlV2_GetPostgresqlGrafanaAddr
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresql/{cluster}/{namespace}/{name}/grafana`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--cluster` (path, required): cluster
  - `--namespace` (path, required): namespace
  - `--name` (path, required): name
  - `--from` (query): from
  - `--to` (query): to

### `dce postgresql postgresqlv2 get-postgresql-list`

- Summary: PostgresqlV2_GetPostgresqlList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresqls`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): @inject_tag: v:"min:1&#124;get&#35;choose workspace_id!&#124;RBAC error"
  - `--page` (query, int32): common.PageInfoReq = 1;
  - `--page-size` (query, int32): pageSize
  - `--sort-dir` (query, default `ASC`, one of: `ASC` | `DESC`): sortDir
  - `--sort-by` (query): sortBy
  - `--search-key` (query): @inject_tag: v:"listSearchKey&#35;invalid search key"
  - `--filter-cluster` (query): filterCluster
  - `--filter-namespace` (query): filterNamespace
  - `--filter-namespaces` (query): filterNamespaces
- Output: list path `items`; columns `metadata.name`, `metadata.namespace`, `kind`, `spec.version`, `metadata.creationTimestamp`, `apiVersion`; pagination `page`

### `dce postgresql postgresqlv2 get-postgresql-operator-version-list`

- Summary: PostgresqlV2_GetPostgresqlOperatorVersionList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/postgres-operator/versions`
- Auth: required
- Body: none
- Flags: none
- Output: list path `items`; columns `namespace`, `cluster`, `version`

### `dce postgresql postgresqlv2 get-postgresql-param`

- Summary: PostgresqlV2_GetPostgresqlParam
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresql-params/{cluster}`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--cluster` (path, required): cluster

### `dce postgresql postgresqlv2 get-postgresql-pod-list`

- Summary: PostgresqlV2_GetPostgresqlPodList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresql/{cluster}/{namespace}/{name}/pods`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--cluster` (path, required): cluster
  - `--namespace` (path, required): namespace
  - `--name` (path, required): name
  - `--page` (query, int32): page
  - `--page-size` (query, int32): pageSize
  - `--sort-dir` (query, default `ASC`, one of: `ASC` | `DESC`): sortDir
  - `--sort-by` (query): sortBy
  - `--search-key` (query): searchKey
- Output: list path `items`; columns `cpuLimit`, `cpuUsage`, `createTimestamp`, `healthStatus`, `ip`, `memoryLimit`; pagination `page`

### `dce postgresql postgresqlv2 get-postgresql-s3config-list`

- Summary: PostgresqlV2_GetPostgresqlS3ConfigList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/s3/configs`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): @inject_tag: v:"min:1&#124;configGet&#35;choose workspace_id!&#124;RBAC error!"
  - `--page` (query, int32): common.PageInfoReq = 1;
  - `--page-size` (query, int32): pageSize
  - `--sort-dir` (query, default `ASC`, one of: `ASC` | `DESC`): sortDir
  - `--sort-by` (query): sortBy
  - `--search-key` (query): searchKey
- Output: list path `items`; columns `spec.provider`; pagination `page`

### `dce postgresql postgresqlv2 get-postgresql-topology`

- Summary: PostgresqlV2_GetPostgresqlTopology
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresql/{cluster}/{namespace}/{name}/topology`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--cluster` (path, required): cluster
  - `--namespace` (path, required): namespace
  - `--name` (path, required): name

### `dce postgresql postgresqlv2 get-postgresql-users`

- Summary: PostgresqlV2_GetPostgresqlUsers
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresql/{cluster}/{namespace}/{name}/users`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--cluster` (path, required): WHY check update?
  - `--namespace` (path, required): @inject_tag: v:"required&#35;choose Namespace"
  - `--name` (path, required): @inject_tag: v:"required&#35;input name!"
- Output: list path `users`; columns `password`, `username`

### `dce postgresql postgresqlv2 update-postgresql-backup-config`

- Summary: PostgresqlV2_UpdatePostgresqlBackupConfig
- HTTP: `PUT /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresql/{cluster}/{namespace}/{name}/backup/config`
- Auth: required
- Body: required
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--cluster` (path, required): 根据下面 3 个字段反查 pg cr，并将当前 req 保存上去。
  - `--namespace` (path, required): @inject_tag: v:"required&#35;choose Namespace"
  - `--name` (path, required): @inject_tag: v:"required&#35;input name!"

### `dce postgresql postgresqlv2 update-postgresql-conf`

- Summary: PostgresqlV2_UpdatePostgresqlConf
- HTTP: `PUT /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresql/{cluster}/{namespace}/{name}/conf`
- Auth: required
- Body: required
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--cluster` (path, required): @inject_tag: v:"update&#124;required&#35;RBAC error&#124;choose clusterName!"
  - `--namespace` (path, required): @inject_tag: v:"required&#35;choose Namespace"
  - `--name` (path, required): @inject_tag: v:"required&#35;input name!"

### `dce postgresql postgresqlv2 update-postgresql-params`

- Summary: PostgresqlV2_UpdatePostgresqlParams
- HTTP: `PUT /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresql/{cluster}/{namespace}/{name}/params`
- Auth: required
- Body: required
- Flags:
  - `--workspace-id` (path, required, int32): @inject_tag: v:"required&#35;choose workspace_id!"
  - `--cluster` (path, required): WHY check update?
  - `--namespace` (path, required): @inject_tag: v:"required&#35;choose Namespace"
  - `--name` (path, required): @inject_tag: v:"required&#124;regex:^[a-z][a-z0-9-]{0,38}[a-z0-9]$&#35;input name!&#124;input invalid name!"

### `dce postgresql postgresqlv2 update-postgresql-s3config`

- Summary: PostgresqlV2_UpdatePostgresqlS3Config
- HTTP: `PUT /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/postgresql/{cluster}/{namespace}/{name}/s3/config`
- Auth: required
- Body: required
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--cluster` (path, required): @inject_tag: v:"configUpdate&#124;required&#35;RBAC error&#124;choose clusterName!"
  - `--namespace` (path, required): @inject_tag: v:"required&#35;choose Namespace"
  - `--name` (path, required): @inject_tag: v:"required&#35;input name!"

## StorageConfig

### `dce postgresql storageconfig create-storage-config`

- Summary: StorageConfig_CreateStorageConfig
- HTTP: `POST /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/storage-config`
- Auth: required
- Body: required
- Flags:
  - `--workspace-id` (path, required, int32): @inject_tag: v:"configUpdate&#124;min:1&#35;RBAC error&#124;choose workspace_id!"

### `dce postgresql storageconfig create-storage-config-bucket-check-job`

- Summary: StorageConfig_CreateStorageConfigBucketCheckJob
- HTTP: `POST /apis/mcamel.io/postgresql/v1alpha2/storage-config/bucket/check-job`
- Auth: required
- Body: required
- Flags: none

### `dce postgresql storageconfig delete-storage-config`

- Summary: StorageConfig_DeleteStorageConfig
- HTTP: `DELETE /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/storage-config/{cluster}/{namespace}/{name}`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): @inject_tag: v:"configDelete&#124;min:1&#35;RBAC error&#124;choose workspace_id!"
  - `--cluster` (path, required): @inject_tag: v:"required&#35;input cluster!"
  - `--namespace` (path, required): @inject_tag: v:"required&#35;input namespace!"
  - `--name` (path, required): @inject_tag: v:"required&#35;input name!"

### `dce postgresql storageconfig get-storage-config`

- Summary: StorageConfig_GetStorageConfig
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/storage-config/{name}`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): @inject_tag: v:"min:1&#35;choose workspace_id!"
  - `--name` (path, required): @inject_tag: v:"required&#35;input name!"
  - `--namespace` (query): @inject_tag: v:"required&#35;input namespace!"
  - `--cluster` (query): @inject_tag: v:"required&#35;input cluster!"

### `dce postgresql storageconfig get-storage-config-consumers`

- Summary: StorageConfig_GetStorageConfigConsumers
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/storage-config/{name}/consumers`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): @inject_tag: v:"min:1&#35;choose workspace_id!"
  - `--name` (path, required): @inject_tag: v:"required&#35;input name!"
- Output: list path `consumers`; columns `name`, `namespace`, `type`, `cluster`

### `dce postgresql storageconfig get-storage-config-list`

- Summary: StorageConfig_GetStorageConfigList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/storage-configs`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): @inject_tag: v:"min:1&#124;configGet&#35;choose workspace_id!RBAC error"
  - `--page` (query, int32): page
  - `--page-size` (query, int32): pageSize
  - `--sort-dir` (query, default `ASC`, one of: `ASC` | `DESC`): sortDir
  - `--sort-by` (query): sortBy
  - `--search-key` (query): searchKey
- Output: list path `items`; pagination `page`

### `dce postgresql storageconfig get-storage-config-param`

- Summary: StorageConfig_GetStorageConfigParam
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/storage-config/param`
- Auth: required
- Body: none
- Flags: none

### `dce postgresql storageconfig update-storage-config`

- Summary: StorageConfig_UpdateStorageConfig
- HTTP: `PUT /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/storage-config/{name}`
- Auth: required
- Body: required
- Flags:
  - `--workspace-id` (path, required, int32): @inject_tag: v:"configUpdate&#124;min:1&#35;RBAC error&#124;choose workspace_id!"
  - `--name` (path, required): @inject_tag: v:"required&#35;input name!"

## Template

### `dce postgresql template create-template-config`

- Summary: Template_CreateTemplateConfig
- HTTP: `POST /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/template_config`
- Auth: required
- Body: required
- Flags:
  - `--workspace-id` (path, required, int32): @inject_tag: v:"configUpdate&#35;RBAC error"

### `dce postgresql template delete-template-config`

- Summary: Template_DeleteTemplateConfig
- HTTP: `DELETE /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/template_config/{name}/{version}`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): @inject_tag: v:"configDelete&#35;RBAC error"
  - `--name` (path, required): @inject_tag: v:"required&#35;choose name!"
  - `--version` (path, required): @inject_tag: v:"required&#35;choose version!"

### `dce postgresql template get-template-config`

- Summary: Template_GetTemplateConfig
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/template_config/{name}`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--name` (path, required): @inject_tag: v:"required&#35;choose name!"
  - `--page` (query, int32): page
  - `--page-size` (query, int32): pageSize
  - `--sort-dir` (query, default `ASC`, one of: `ASC` | `DESC`): sortDir
  - `--sort-by` (query): sortBy
  - `--search-key` (query): searchKey
  - `--version` (query): version
  - `--template-type` (query): templateType
  - `--type` (query): type
  - `--create-timestamp` (query, int64): createTimestamp
  - `--template-instance-type` (query, default `TemplateInstanceTypeUnspecified`, one of: `TemplateInstanceTypeUnspecified` | `MysqlMasterReplica` | `RedisStandalone` | `RedisFailover` | `RedisCluster` | `KafkaConfig` | `MysqlMgrConfig` | `MongodbConfig` | `PostgresqlConfig` | `RabbitmqConfig`): templateInstanceType
- Output: pagination `page`

### `dce postgresql template get-template-config-list`

- Summary: Template_GetTemplateConfigList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/template_config`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): @inject_tag: v:"min:1&#35;choose workspace_id!"
  - `--page` (query, int32): @inject_tag: v:"configGet&#35;RBAC error"
  - `--page-size` (query, int32): pageSize
  - `--sort-dir` (query, default `ASC`, one of: `ASC` | `DESC`): sortDir
  - `--sort-by` (query): sortBy
  - `--search-key` (query): searchKey
  - `--version` (query): version
  - `--template-instance-type` (query, default `TemplateInstanceTypeUnspecified`, one of: `TemplateInstanceTypeUnspecified` | `MysqlMasterReplica` | `RedisStandalone` | `RedisFailover` | `RedisCluster` | `KafkaConfig` | `MysqlMgrConfig` | `MongodbConfig` | `PostgresqlConfig` | `RabbitmqConfig`): templateInstanceType
- Output: list path `items`; columns `name`, `type`, `createTimestamp`, `page`, `pageSize`, `searchKey`; pagination `page`

### `dce postgresql template get-template-config-string`

- Summary: 模版 -> string
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/template_config/{name}/to_string`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
  - `--name` (path, required): @inject_tag: v:"required&#35;choose name!"

### `dce postgresql template get-template-config-versions`

- Summary: Template_GetTemplateConfigVersions
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/template_config/versions`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId

### `dce postgresql template get-template-instance-type-list`

- Summary: Template_GetTemplateInstanceTypeList
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/template_instance_type`
- Auth: required
- Body: none
- Flags:
  - `--workspace-id` (path, required, int32): workspaceId
- Output: list path `type`

### `dce postgresql template update-template-config`

- Summary: Template_UpdateTemplateConfig
- HTTP: `PUT /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/template_config`
- Auth: required
- Body: required
- Flags:
  - `--workspace-id` (path, required, int32): @inject_tag: v:"configUpdate&#35;RBAC error"

### `dce postgresql template update-template-config-to-item`

- Summary: string -> 模版 items
- HTTP: `PUT /apis/mcamel.io/postgresql/v1alpha2/{workspaceId}/template_config/to_template`
- Auth: required
- Body: required
- Flags:
  - `--workspace-id` (path, required, int32): @inject_tag: v:"configUpdate&#35;RBAC error"
- Output: list path `items`; columns `name`, `current`, `default`, `isNeedRestart`, `updateTimestamp`, `value`

## Version

### `dce postgresql version get`

- Summary: Version_Get
- HTTP: `GET /apis/mcamel.io/postgresql/v1alpha2/postgresql/version`
- Auth: required
- Body: none
- Flags: none

### `dce postgresql version healthz`

- Summary: Version_Healthz
- HTTP: `GET /healthz`
- Auth: required
- Body: none
- Flags: none
