# 可选组件（按需 `kubectl apply -f k8s/optional/<file>`）

生产环境 **优先使用云托管**（Cloud SQL、Memorystore、托管向量库等）。以下清单用于无法在集群外购买服务、或本地/POC 自建时使用。

**向量库 Weaviate** **不在** `kubectl apply -k k8s/` 中，请自行在集群部署（如 `helm install`）。部署后根据实际 Service 名称与端口修改 **`configmap.yaml`** 中的 `WEAVIATE_ENDPOINT`、`WEAVIATE_GRPC_ENDPOINT`，并在 **`secret.yaml`** 中配置 `WEAVIATE_API_KEY`（若 Chart 要求独立 Secret 键名，按官方文档处理）。

| 文件 | 说明 | 高可用说明 |
|------|------|------------|
| `redis.yaml` | 单副本 Redis + PVC | **GKE 推荐 Memorystore**；自建仅作备选 |
| `postgresql.yaml` | 单副本 PostgreSQL 15 + PVC | **GKE 推荐 Cloud SQL**；自建仅作备选 |
| `mysql.yaml` | 单副本 MySQL 8 + PVC | 非架构图主路径；仅 `DB_TYPE=mysql` 时考虑 |

部署自建 PostgreSQL 后，请将 `dify-config` 中 `DB_HOST` 设为 `db-postgres`（与本目录 Service 名一致），`CELERY_BROKER_URL` 与 `REDIS_PASSWORD` 与 Secret 保持一致。

使用 **云 Redis（如 Memorystore）** 时：不要部署 `redis.yaml`；在 ConfigMap 中设置 `REDIS_HOST`、`REDIS_PORT`（及是否 TLS），在 Secret 中设置 `REDIS_PASSWORD` 与 `CELERY_BROKER_URL`（例如 `redis://:密码@10.x.x.x:6379/1`）。
