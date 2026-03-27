# Dify Kubernetes 部署

与 `docker/` 平级的 K8s 部署清单，面向生产环境高可用。

**一句话**：云上准备好 PostgreSQL（`dify` + `dify_plugin`）与 Redis → 配置 ConfigMap + **自建 Secret** → `kubectl apply -k` → 待 **`app-storage` PVC Bound** → 单独跑 **`db-migrate-job.yaml`** 至成功 → `rollout restart` api/worker/beat。升级 API 镜像时：**删旧 Job → 再 apply Job → wait → restart**。

## 部署流程一览（推荐顺序）

1. **PostgreSQL**：业务库 **`dify`**、插件库 **`dify_plugin`**；推荐 **`CREATE DATABASE … OWNER dify`**，避免 Cloud SQL 上 `postgres` 非超户导致的权限问题。`dify_plugin` 须预先存在并授权；业务用户通常无 `CREATEDB`，不要让 plugin-daemon 指望自动建库。
2. **仅允许 SSL（如 Cloud SQL）**：API/Worker 用连接串参数 **`DB_EXTRAS=sslmode=require`**（写在 **`api.yaml` / `worker.yaml` / `worker-beat.yaml`**）；**不要**把 `sslmode` 放进共享 ConfigMap 的 **`DB_EXTRAS`**，否则 **plugin-daemon** 会把它拼进服务端 `options=` 报错。**plugin-daemon** 用 **`DB_SSL_MODE=require`**，且在 **`plugin-daemon.yaml`** 中 **`DB_EXTRAS: ""`** 覆盖。**`DB_DEFAULT_DATABASE`** 云库上常用 **`dify`**（业务用户往往无权连 `postgres` 库）。
3. **Redis / Weaviate**：按 `configmap.yaml`；Weaviate 本仓库不包含，需自行部署。
4. **`pvc.yaml`**：**`app-storage` 必须为 `ReadWriteMany`**（api/worker 多副本共享）；`plugin-storage` / `sandbox-storage` 多为 RWO。换存储类后需与 NFS/Filestore 权限、uid **1001** / **`fsGroup: 1001`** 一致。
5. **Secret**：`kubectl create secret generic dify-secrets …` 或 External Secrets。**`kustomization.yaml` 默认不含 Secret**（避免误提交密钥）；与 `secret.yaml` 占位结构对齐字段名即可。
6. **`kubectl apply -k k8s/`**。
7. **`kubectl get pvc -n dify`**：待 **`app-storage` Bound** 后再跑迁移 Job（Job 也挂该 PVC）。
8. **迁移**：`kubectl apply -f k8s/db-migrate-job.yaml`，`kubectl wait --for=condition=complete job/dify-db-migrate -n dify --timeout=1800s`。再次跑迁移前一般需 **`kubectl delete job -n dify dify-db-migrate`**（Job 模板不可变；已完成 Job 不会自动重跑）。
9. **`kubectl rollout restart deployment/api deployment/worker deployment/worker-beat -n dify`**（必要时含 web、plugin-daemon）。
10. **按需**：`kubectl apply -f k8s/hpa.yaml`（需 metrics-server）；Ingress / 对外 URL（`CONSOLE_WEB_URL`、`SERVICE_API_URL` 等）改 ConfigMap 后重启 web、api。

## 〇、与 `docker/docker-compose.png` 架构对齐

示意图中的数据面与默认本仓库清单一致：

| 数据组件 | 说明 |
|----------|------|
| **PostgreSQL** | 主库：业务库 `dify`；插件库 `dify_plugin`（plugin-daemon 使用 `DB_PLUGIN_DATABASE`）。生产推荐 **GCP Cloud SQL（PostgreSQL）**，不必部署 `optional/postgresql.yaml`。 |
| **Redis** | 缓存与 Celery Broker。生产推荐 **GCP Memorystore for Redis**；不必部署 `optional/redis.yaml`。在 ConfigMap/Secret 中配置 `REDIS_HOST` / `REDIS_PORT` 与 `CELERY_BROKER_URL`。 |
| **向量库（Weaviate）** | **不由本仓库创建**；请自行在集群部署（如官方 Helm chart）。Dify 通过 `WEAVIATE_ENDPOINT` / `WEAVIATE_GRPC_ENDPOINT` 访问；示例值对应常见 chart 默认 Service（`http://weaviate:80`、`grpc://weaviate-grpc:50051`），请以你实际 Service 为准。 |

应用路径与图一致：**用户 → nginx → web / api / plugin-daemon**；**api、worker → ssrf_proxy（3128）、sandbox（8194）、Redis、PostgreSQL、Weaviate**。

**MySQL** 不是该架构图的默认库，仅作 Dify 的可选 `DB_TYPE`，见 `optional/mysql.yaml`。

## GKE 说明（NFS RWX + 云中间件）

- **RWX 共享盘（api/worker 同挂 `app-storage`）**：在 `pvc.yaml` 里为 `app-storage` 设置 NFS/Filestore 的 `storageClassName`。`plugin-storage`、`sandbox-storage` 一般 **RWO** 即可。Weaviate 数据盘随你自建方式（Helm values 等）自行配置。
- **PostgreSQL**：优先 **Cloud SQL**，`DB_HOST` 填实例私网连接地址；注意 VPC 与防火墙，使 GKE 节点池能访问。
- **Redis**：优先 **Memorystore**，`REDIS_HOST` 填实例 IP；`CELERY_BROKER_URL` 需与实例认证方式一致（无密码则 URL 中不含 `:password@`）。
- **入口**：`nginx.yaml` 默认 `LoadBalancer` 会分配 GCP LB；也可改为 `ClusterIP` + **GKE Ingress**（见 `ingress.yaml`，class 按你集群的 Ingress Controller 调整）。

## 一、服务分类：无状态 vs 有状态

| 服务 | 类型 | 是否需要 PV | 说明 |
|------|------|-------------|------|
| **api** | 无状态 | 是（共享存储） | 多副本 + HPA，挂载 app-storage PVC |
| **worker** | 无状态 | 是（共享存储） | 多副本，挂载 app-storage PVC |
| **worker_beat** | 无状态 | 否 | **仅 1 副本**，Celery 调度器单实例 |
| **web** | 无状态 | 否 | 多副本 |
| **nginx** | 无状态 | 否 | 可选：用 Ingress 替代 |
| **plugin_daemon** | 无状态 | 是（共享存储） | 挂载 plugin-storage PVC |
| **sandbox** | 无状态 | 可选 | dependencies/conf 可用 PVC 或 ConfigMap |
| **ssrf_proxy** | 无状态 | 否 | 配置来自 ConfigMap |
| **weaviate** | 有状态（自建） | 是 | **不在 `apply -k` 中**；自行 Helm/清单部署；PVC 随你的部署方式 |
| **redis** | 有状态（可选） | 是 | 仅自建时使用 `optional/redis.yaml`；**GKE 推荐 Memorystore** |
| **db (PostgreSQL)** | 有状态（可选） | 是 | **推荐 Cloud SQL**；自建见 `optional/postgresql.yaml` |
| **db (MySQL)** | 有状态（可选） | 是 | 非架构图默认；见 `optional/mysql.yaml` |

## 二、数据库（DB）方案：自建 vs 云服务

- **推荐（生产）：PostgreSQL 云托管**（与架构图一致）
  - **GKE**：**Cloud SQL for PostgreSQL**（或 AlloyDB 等兼容产品）、`DB_TYPE=postgresql`。
  - 其它云：RDS / Azure Database for PostgreSQL 等。
  - K8s 内**不部署** `optional/postgresql.yaml`，仅用 ConfigMap/Secret 填 `DB_HOST`、`DB_PORT`、`DB_USERNAME`、`DB_PASSWORD`、`DB_DATABASE`。

- **MySQL（备选）**：仅当业务明确要求 `DB_TYPE=mysql` 时使用云 RDS 或 `optional/mysql.yaml`，**不是** compose 架构图上的默认路径。

## 三、ConfigMap 与 Secret

- **ConfigMap（k8s/configmap.yaml）**
  - 非敏感配置：`LOG_LEVEL`、`DB_HOST`、`DB_PORT`、`DB_USERNAME`、`REDIS_HOST`、`REDIS_PORT`、各类 URL、功能开关、超时、资源限制相关等。
  - 可从 `docker/.env.example` 中抽取非敏感项，或通过 Kustomize/Helm 注入。

- **Secret（k8s/secret.yaml）**
  - 敏感配置：`SECRET_KEY`、`DB_PASSWORD`、`REDIS_PASSWORD`、`CELERY_BROKER_URL`（含密码）、`INIT_PASSWORD`、各类云厂商 AK/SK、插件密钥、`SANDBOX_API_KEY` 等。
  - 仓库内仅提供占位或示例；生产环境建议：
    - `kubectl create secret generic dify-secrets --from-env-file=.env.production`
    - 或使用 **Sealed Secrets / External Secrets / 云厂商 Secret 管理** 注入。

### 数据库迁移 Job（推荐）

多副本 **api** 同时跑 `MIGRATION_ENABLED=true` 易导致 Alembic 竞态（重复建索引等）。本仓库约定：

- **api Deployment** 默认 **`MIGRATION_ENABLED=false`**，启动时**不**跑迁移。
- 使用 **`k8s/db-migrate-job.yaml`**：单 Pod、`MODE=migration`，执行完 `flask upgrade-db` 后退出（与镜像 `entrypoint.sh` 一致）。

**首次部署、清空库重建、或镜像升级后需要跑新迁移时**（ConfigMap/Secret/PVC 已就绪后）：

```bash
kubectl apply -k k8s/
kubectl delete job -n dify --ignore-not-found dify-db-migrate
kubectl apply -f k8s/db-migrate-job.yaml
kubectl wait --for=condition=complete job/dify-db-migrate -n dify --timeout=1800s
kubectl rollout restart deployment/api deployment/worker deployment/worker-beat -n dify
```

该 Job **未**写入 `kustomization.yaml`：迁移只在空库/升级时执行，且 Job 的 `spec.template` **不可变**，改镜像或参数后须先 `kubectl delete job` 再 apply；放进 `apply -k` 也容易让人误以为每次都会重跑迁移（已完成 Job 不会自动再执行）。若你仍希望写进 Kustomize，可自行把 `db-migrate-job.yaml` 加进 `resources:`，并遵守上述删除再跑流程。

重复执行迁移前请先 `delete job`。若 api 在迁移完成前已拉起，可能在缺表阶段不健康，**Job 成功后再 `rollout restart` api** 即可。

### Cloud SQL 常见：uuidv7 与重复索引（不改应用代码时）

镜像内迁移 **`1c9ba48be8e4`** 使用 `COMMENT ON FUNCTION uuidv7`（未写参数表）。当实例上存在**多个 `uuidv7` 重载**（较新 PostgreSQL 或扩展）时，会报 **`function name "uuidv7" is not unique`**。  
Job **重跑**时，若 **`4474872b0ee6` 里 `CREATE INDEX CONCURRENTLY` 已提交**而版本号未前进，会报 **`workflow_node_executions_tenant_id_idx` already exists**。

**不要用 `apply -k` 多副本抢迁移**；仍只用单 Job。库侧用 **`dify` 用户**连 **`dify` 库**处理：

1. **看当前版本与重载**

   ```sql
   SELECT version_num FROM alembic_version;

   SELECT n.nspname, p.proname, pg_get_function_identity_arguments(p.oid) AS args
   FROM pg_proc p
   JOIN pg_namespace n ON n.oid = p.pronamespace
   WHERE p.proname LIKE 'uuidv7%'
   ORDER BY 1, 3;
   ```

2. **若卡在 `1c9ba48be8e4`**：较新 PostgreSQL 在 **`pg_catalog` 自带多个 `uuidv7` 重载**，镜像里 `COMMENT ON FUNCTION uuidv7`（无 schema、无 `()`）会报 **not unique**。请在 **`public` 建函数**，且 **COMMENT 必须带 schema 与 `()`**：

   ```sql
   CREATE OR REPLACE FUNCTION public.uuidv7() RETURNS uuid
   LANGUAGE SQL VOLATILE PARALLEL SAFE AS $$
   SELECT encode(
          set_bit(
                  set_bit(
                          overlay(uuid_send(gen_random_uuid()) placing
                                  substring(int8send((extract(epoch from clock_timestamp()) * 1000)::bigint) from 3)
                                  from 1 for 6),
                          52, 1),
                  53, 1), 'hex')::uuid;
   $$;

   COMMENT ON FUNCTION public.uuidv7() IS
     'Generate a uuid-v7 value with a 48-bit timestamp (millisecond precision) and 74 bits of randomness';

   CREATE OR REPLACE FUNCTION public.uuidv7_boundary(timestamptz) RETURNS uuid
   LANGUAGE SQL STABLE STRICT PARALLEL SAFE AS $$
   SELECT encode(
          overlay('\x00000000000070008000000000000000'::bytea
                  placing substring(int8send(floor(extract(epoch from $1) * 1000)::bigint) from 3)
                  from 1 for 6),
          'hex')::uuid;
   $$;

   COMMENT ON FUNCTION public.uuidv7_boundary(timestamptz) IS
     'Generate a non-random uuidv7 with the given timestamp (first 48 bits) and all random bits to 0. As the smallest possible uuidv7 for that timestamp, it may be used as a boundary for partitions.';

   UPDATE alembic_version SET version_num = '1c9ba48be8e4';
   ```

3. **若卡在 `4474872b0ee6`、索引已存在**：**索引可能在并发迁移中已提交，但列未加**。先查列；**列缺失**则 `ALTER TABLE workflow_draft_variables ADD COLUMN node_execution_id uuid NULL;`（类型与同表 `id` 一致），再：

   ```sql
   UPDATE alembic_version SET version_num = '4474872b0ee6';
   ```

   若列、索引都已齐，仅 `UPDATE` 即可（或维护窗口 `DROP INDEX CONCURRENTLY …` 后**仅单 Job** 重跑，勿多副本）。

4. **`alembic_version` 与真实 DDL 必须一致**：**不要**在未执行对应迁移的情况下，仅把 `alembic_version` 改到高版本。典型后果：`workflow_runs.sequence_number` 仍在、`app_mcp_servers` / `tool_mcp_providers` 不存在，后续迁移报 **relation does not exist**。修复方式：按目标 revision **补 DDL** 或把版本回退到真实状态后**仅单 Job** 重跑（回退需谨慎）。空库重建是最干净方案。

5. 修正后：`kubectl delete job -n dify dify-db-migrate` → 再 `kubectl apply -f k8s/db-migrate-job.yaml` → `kubectl wait ... complete`，让后续迁移继续跑。

**手工补 `58eb7bdb93fe` 两张表**（仅当版本已越过该 revision 但表不存在时）：见下文「九、常见踩坑」中的 SQL。

## 四、PV/PVC 设计

| PVC 名称 | 用途 | 使用方 | 建议 StorageClass / 大小 |
|----------|------|--------|---------------------------|
| **app-storage** | API/Worker 用户文件与日志 | api, worker | ReadWriteMany（如 NFS/EFS），或单节点 ReadWriteOnce + 共享方案，建议 ≥ 20Gi |
| **plugin-storage** | 插件 daemon 数据 | plugin_daemon | ReadWriteOnce 或 ReadWriteMany，建议 ≥ 10Gi |
| **sandbox-storage** | 沙箱依赖与配置（可选） | sandbox | ReadWriteOnce，建议 ≥ 5Gi |
| **（自建）Weaviate PVC** | 向量持久化 | 自建 Weaviate | 由你的 Helm/StatefulSet 创建 |
| **redis-data** | Redis 持久化（仅自建 `optional/redis.yaml`） | redis | ReadWriteOnce，建议 ≥ 5Gi |
| **db 数据卷** | 仅自建 DB 时 | 见 optional/ | 通常 ≥ 20Gi |

生产环境需根据集群实际 StorageClass（如 `standard`、`efs-sc`、`nfs-client`）修改 PVC 的 `storageClassName` 与 `resources.requests.storage`。

## 五、Service（SVC）与访问

| Service | 类型 | 端口 | 说明 |
|---------|------|------|------|
| **api** | ClusterIP | 5001 | 集群内访问 API |
| **worker** | 无 Service | - | 仅通过 Redis 与 API 协作，不需对外暴露 |
| **worker-beat** | 无 Service | - | 仅调度任务，不需对外暴露 |
| **web** | ClusterIP | 3000 | 前端 |
| **nginx** | ClusterIP / LoadBalancer | 80, 443 | 对外入口；或使用 Ingress 替代 nginx Service |
| **plugin_daemon** | ClusterIP | 5002, 5003 | 插件与调试端口 |
| **sandbox** | ClusterIP | 8194 | 代码执行沙箱 |
| **ssrf_proxy** | ClusterIP | 3128, 8194 | 正向代理 + 反代 sandbox（与 compose 一致） |
| **weaviate**（自建） | 视部署 | 常见 80→8080 | HTTP；`WEAVIATE_ENDPOINT` 与 Service 一致 |
| **weaviate-grpc**（自建） | 视部署 | 常见 50051 | gRPC；`WEAVIATE_GRPC_ENDPOINT` 与实际 Service 一致 |
| **redis** | ClusterIP | 6379 | 仅自建 `optional/redis.yaml` 时存在；云 Redis 无此 Service |

对外暴露方式任选其一：
- **Ingress**：推荐，配合 TLS 与域名（见 `ingress.yaml` 或 overlays）。
- **nginx Service type: LoadBalancer**：云厂商负载均衡。
- **NodePort**：仅测试用。

## 六、生产高可用要点

- **api**：`replicas >= 2`，配置 PodDisruptionBudget（PDB），必要时 HPA（CPU/内存）。
- **worker**：`replicas >= 2`，PDB，Celery 多 worker 并发消费。
- **worker_beat**：`replicas: 1`，避免多调度器冲突。
- **web**：`replicas >= 2`，PDB。
- **数据库与 Redis**：优先使用云托管多可用区/主从，避免单点。
- 若自建 Redis：可后续改为 Redis Sentinel/Cluster 或使用 Operator 部署。

## 七、可选项清单（按需部署）

**Weaviate**：**自行部署**（本仓库不提供清单）。

其余与 `docker-compose` **profiles** 类似的自建中间件：

| 可选组件 | 说明 | 部署方式 |
|----------|------|----------|
| **PostgreSQL（自建）** | 主库 POC | `optional/postgresql.yaml` |
| **Redis（自建）** | 不推荐与云 Redis 叠加 | `optional/redis.yaml` |
| **MySQL（自建）** | 非架构默认 | `optional/mysql.yaml` |
| **Qdrant / Milvus / OpenSearch / ES 等** | 向量/检索 | Dify 中改 `VECTOR_STORE` 后自建或购买对应云服务；可参考 `docker/docker-compose.yaml` 镜像与端口在 `optional/` 下自增 YAML。 |
| **Unstructured** | 文档解析 | 需在 compose 中有对应 profile 时自行迁移 |
| **Certbot + Ingress** | TLS | GKE 上常用 **cert-manager + Ingress** |

完整说明见 `optional/README.md`。

## 八、部署顺序建议

与文首 **「部署流程一览」** 一致；此处仅作索引：

- **清单入口**：`kubectl apply -k k8s/`（`kustomization.yaml` **不含** Secret、HPA、`db-migrate-job`）。
- **迁移**：见 **「三 → 数据库迁移 Job」**；**务必在 `app-storage` Bound 后**再 apply Job。
- **清空数据重来**：除删库外，建议同步删除 **`app-storage` / `plugin-storage` 等 PVC**（或删 namespace 并注意 PV 回收策略），避免旧文件与空库不一致。

## 九、常见踩坑与注意事项（汇总）

| 现象 | 原因 | 处理要点 |
|------|------|----------|
| **多副本迁移 / worker 抢 Alembic** | 多个 Pod 同时 `MIGRATION_ENABLED=true` | **api** 清单里已 **`MIGRATION_ENABLED=false`**；**worker / worker-beat** 同理；**只由 `db-migrate-job.yaml` 跑迁移**。 |
| **Cloud SQL 报 `no encryption`** | 要求 SSL，客户端未开 TLS | API/Worker：**`DB_EXTRAS=sslmode=require`**（Deployment）；Plugin-daemon：**`DB_SSL_MODE=require`**，且 **`DB_EXTRAS` 置空**（勿在共享 CM 里给 daemon 传 `sslmode`）。 |
| **`invalid command-line argument … sslmode`** | `DB_EXTRAS` 被 plugin-daemon 当作 PG **服务端 `options=`** | 同上：**sslmode 只给 Python 侧**，daemon 用 **`DB_SSL_MODE`**。 |
| **`permission denied` / `alembic_version`** | Cloud SQL 的 `postgres` 非超户 | 用 **`dify` 用户**维护业务库；**`SELECT/UPDATE alembic_version`** 须该用户有权限。 |
| **`ALTER SCHEMA public OWNER TO dify` 失败** | 当前角色不能 `SET ROLE dify` | **跳过**；改用 **`CREATE DATABASE … OWNER dify`** 或 **`GRANT USAGE,CREATE ON SCHEMA public TO dify`**。 |
| **`uuidv7` not unique** | `pg_catalog` 多载 + 迁移里 `COMMENT` 写法 | 使用 **`public.uuidv7()`** 与 **`COMMENT ON FUNCTION public.uuidv7()`**，见 **「三 → Cloud SQL 常见」** 第 2 步。 |
| **重复索引 / 缺列** | 并发迁移或半失败 | **`4474872b0ee6`**：索引在、列不在则 **`ADD COLUMN`** 再 **`UPDATE alembic_version`**。 |
| **缺 `tool_mcp_providers` 等表** | **只改了 `alembic_version` 未跑对应迁移** | 按真实缺项 **补 DDL**（见下）或空库重来；**不要**在无表情况下把版本号抬过高。 |
| **`workflow_runs.sequence_number` 仍在** | 同上，`0ab65e1cc7fa` 未执行 | **`DROP INDEX IF EXISTS workflow_run_tenant_app_sequence_idx`**，再 **`ALTER TABLE workflow_runs DROP COLUMN sequence_number`**。 |
| **plugin-daemon `plugin working path is empty`** | 未配置工作目录 | ConfigMap：**`PLUGIN_WORKING_PATH`**、**`PLUGIN_*_PATH`**、**`PLUGIN_STORAGE_*`**（与 docker-compose 对齐）；数据仍在 **`plugin-storage` PVC**。 |
| **GKE `runAsUser 0` init** | 受限策略拒绝 root | 清单已依赖 **`fsGroup: 1001`**；NFS 需对 uid/gid **1001** 可写。 |
| **Job 改完镜像无法再 apply** | Job **`spec.template` 不可变** | **`kubectl delete job … dify-db-migrate`** 后再 **`apply`**；首次成功不必为清理而删（清单含 **`ttlSecondsAfterFinished`**）。 |

**手工补 `58eb7bdb93fe`（`app_mcp_servers` + `tool_mcp_providers`）**——仅当 **`alembic_version` 已超过该 revision 但表不存在** 时执行；**不要**把版本号退回去再跑整段迁移（易与已有对象冲突）。在 **`dify` 库**执行：

```sql
CREATE TABLE app_mcp_servers (
  id UUID NOT NULL DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL,
  app_id UUID NOT NULL,
  name VARCHAR(255) NOT NULL,
  description VARCHAR(255) NOT NULL,
  server_code VARCHAR(255) NOT NULL,
  status VARCHAR(255) NOT NULL DEFAULT 'normal'::character varying,
  parameters TEXT NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT app_mcp_server_pkey PRIMARY KEY (id),
  CONSTRAINT unique_app_mcp_server_tenant_app_id UNIQUE (tenant_id, app_id),
  CONSTRAINT unique_app_mcp_server_server_code UNIQUE (server_code)
);

CREATE TABLE tool_mcp_providers (
  id UUID NOT NULL DEFAULT gen_random_uuid(),
  name VARCHAR(40) NOT NULL,
  server_identifier VARCHAR(24) NOT NULL,
  server_url TEXT NOT NULL,
  server_url_hash VARCHAR(64) NOT NULL,
  icon VARCHAR(255),
  tenant_id UUID NOT NULL,
  user_id UUID NOT NULL,
  encrypted_credentials TEXT,
  authed BOOLEAN NOT NULL,
  tools TEXT NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT tool_mcp_provider_pkey PRIMARY KEY (id),
  CONSTRAINT unique_mcp_provider_name UNIQUE (tenant_id, name),
  CONSTRAINT unique_mcp_provider_server_identifier UNIQUE (tenant_id, server_identifier),
  CONSTRAINT unique_mcp_provider_server_url UNIQUE (tenant_id, server_url_hash)
);
```

若 **`gen_random_uuid` 不存在**：`CREATE EXTENSION IF NOT EXISTS pgcrypto;`，或改用 **`uuid_generate_v4()`** + **`CREATE EXTENSION IF NOT EXISTS "uuid-ossp";`**。

## 十、目录结构

```
k8s/
├── README.md                 # 本说明
├── kustomization.yaml        # kubectl apply -k k8s/ 一键部署核心组件（不含 Secret/HPA/迁移 Job）
├── namespace.yaml
├── configmap.yaml            # 非敏感配置
├── secret.yaml               # 敏感配置（占位/示例，生产勿提交真实密钥）
├── db-migrate-job.yaml       # 不纳入 kustomization，单独 apply
├── pvc.yaml                  # 持久化卷声明
├── hpa.yaml                  # 可选：api/worker/web 的 HPA（需 metrics-server）
├── api.yaml
├── worker.yaml
├── worker-beat.yaml
├── web.yaml
├── nginx-configmap.yaml      # 须在 nginx.yaml 之前应用（或由 kustomization 统一应用）
├── nginx.yaml
├── plugin-daemon.yaml
├── sandbox.yaml
├── ssrf-proxy.yaml           # Squid 配置已按 docker/ssrf_proxy 模板对齐
├── ingress.yaml              # 可选，替代 nginx 对外暴露
└── optional/                 # 自建中间件（云托管可跳过）
    ├── README.md
    ├── redis.yaml
    ├── postgresql.yaml
    └── mysql.yaml
```

### 一键部署（推荐）

```bash
# 先自行部署 Weaviate（如 helm install），再部署 Dify
# 先准备好 Secret（勿将含真实密码的 secret.yaml 提交到 Git）
kubectl apply -k k8s/
kubectl get pvc -n dify   # 确认 app-storage 为 Bound
kubectl delete job -n dify --ignore-not-found dify-db-migrate
kubectl apply -f k8s/db-migrate-job.yaml
kubectl wait --for=condition=complete job/dify-db-migrate -n dify --timeout=1800s
kubectl rollout restart deployment/api deployment/worker deployment/worker-beat -n dify
# GKE：先用 NFS/Filestore SC 填好 pvc.yaml 中 app-storage 的 storageClassName
# 按需：kubectl apply -f k8s/hpa.yaml（需 metrics-server）
# 若不用 Cloud SQL / Memorystore，再按需自建：
kubectl apply -f k8s/optional/postgresql.yaml
kubectl apply -f k8s/optional/redis.yaml
```

### 分步部署

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl create secret generic dify-secrets --from-env-file=.env.production -n dify  # 或 apply secret.yaml（仅开发）
kubectl apply -f k8s/pvc.yaml
kubectl apply -f k8s/nginx-configmap.yaml
kubectl apply -f k8s/ssrf-proxy.yaml
kubectl apply -f k8s/sandbox.yaml
kubectl apply -f k8s/plugin-daemon.yaml
kubectl apply -f k8s/api.yaml
kubectl apply -f k8s/worker.yaml
kubectl apply -f k8s/worker-beat.yaml
kubectl apply -f k8s/web.yaml
kubectl apply -f k8s/nginx.yaml
# 自建 Redis / PostgreSQL（Weaviate 仅 Helm，不在此列表）
kubectl apply -f k8s/optional/redis.yaml
kubectl apply -f k8s/optional/postgresql.yaml
```
