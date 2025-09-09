# Bitnami Helm Charts - Image Analysis Results

This document contains detailed findings from analyzing each Bitnami Helm chart for container images.

## Argo CD Chart Analysis (Production Focus)

Helm chart: https://github.com/argoproj/argo-helm/tree/main/charts/argo-cd

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Production Status |
|------------|------------------------------|---------|-------------|-------------------|
| argocd | quay.io/argoproj/argocd:v3.1.4 | main_application | values.yaml | **Required** |
| dex | ghcr.io/dexidp/dex:v2.44.0 | authentication | values.yaml | **Recommended** |
| redis | ecr-public.aws.com/docker/library/redis:7.2.8-alpine | caching_layer | values.yaml | **Recommended** |
| redis-exporter | ghcr.io/oliver006/redis_exporter:v1.76.0 | metrics_exporter | values.yaml | Optional |
| haproxy | ecr-public.aws.com/docker/library/haproxy | load_balancer | values.yaml | Optional |
| extension-installer | quay.io/argoprojlabs/argocd-extension-installer:v0.0.8 | extension_management | values.yaml | Optional |

### Dependencies (Conditional - Mostly Disabled by Default)
- **redis-ha**: Redis HA chart (https://dandydeveloper.github.io/charts/) - **OPTIONAL** high-availability Redis (`redis-ha.enabled: false` by default)

### Production Requirements Analysis

**Minimum Production Deployment:**
- **argocd image** - Core GitOps controller and API server (all components use same image)
- **External Git repositories** - Required for GitOps workflow
- **RBAC configuration** - Essential for security

**Recommended Production Setup:**
- **argocd image** - Core application (server, controller, repo-server, applicationset, notifications)
- **dex** - OIDC/OAuth2 authentication provider for SSO integration
- **redis** - Caching layer for improved performance and session storage
- **TLS certificates** - SSL/TLS termination for secure access

**Optional Production Components:**
- **redis-exporter** - Prometheus metrics for Redis monitoring
- **haproxy** - Load balancer for Redis HA deployments
- **extension-installer** - For Argo CD UI extensions and plugins
- **commit-server** - Git commit signing capabilities (disabled by default)

**Enterprise/High-Availability:**
- **redis-ha subchart** - Multi-node Redis cluster with HAProxy load balancer
- **Multiple replicas** - High availability for all components

### Notes
- **Official Argo Project chart**: From argoproj/argo-helm repository, not Bitnami
- **Single image architecture**: All core components (server, controller, repo-server, applicationset, notifications) use the same argocd image
- **GitOps focused**: Designed for declarative application deployment and management
- **Authentication critical**: Dex provides enterprise SSO integration (OIDC, LDAP, SAML)
- **Redis performance**: Significantly improves UI responsiveness and API performance
- **Component flexibility**: Individual components can be disabled/scaled independently
- **Security first**: Includes RBAC, TLS, and authentication by default
- **Version consistency**: Chart v8.3.5 with Argo CD v3.1.4

## Elasticsearch Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| elasticsearch | docker.io/bitnami/elasticsearch:9.1.2-debian-12-r0 | main_application | values.yaml | Yes |
| elasticsearch-exporter | docker.io/bitnami/elasticsearch-exporter:1.9.0-debian-12-r16 | sidecar | values.yaml | Conditional |
| os-shell | docker.io/bitnami/os-shell:12-debian-12-r50 | init_container | values.yaml | Conditional |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **Multi-node support**: Supports master, data, coordinating, and ingest node types
- **Metrics collection**: elasticsearch-exporter sidecar conditional on `metrics.enabled=true`
- **Volume permissions**: os-shell init container conditional on `volumePermissions.enabled`
- **Node specialization**: Same elasticsearch image used across all node types with different configurations
- **Tag patterns**: Follows debian-12 base with elasticsearch using r0 and exporter using r16

## Grafana Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| grafana | docker.io/bitnami/grafana:12.1.1-debian-12-r1 | main_application | values.yaml | Yes |
| os-shell | docker.io/bitnami/os-shell:12-debian-12-r50 | init_container | values.yaml | Conditional |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **Minimal setup**: Simple single-component architecture with just main application and optional init container
- **Volume permissions**: os-shell init container conditional on `volumePermissions.enabled`
- **No metrics sidecar**: Unlike other charts, no dedicated metrics exporter image
- **Tag patterns**: Follows debian-12 base with r1 revision

## Kafka Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| kafka | docker.io/bitnami/kafka:4.0.0-debian-12-r10 | main_application | values.yaml | Yes |
| os-shell | docker.io/bitnami/os-shell:12-debian-12-r51 | init_container | values.yaml | Conditional |
| kubectl | docker.io/bitnami/kubectl:1.33.4-debian-12-r0 | init_container | values.yaml | Conditional |
| jmx-exporter | docker.io/bitnami/jmx-exporter:1.4.0-debian-12-r0 | sidecar | _helpers.tpl | Conditional |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **Multi-mode architecture**: Supports both broker-only and controller-eligible (KRaft) deployment modes
- **Auto-discovery**: kubectl init container used for external access auto-discovery when `externalAccess.autoDiscovery.enabled=true`
- **Volume permissions**: os-shell init container conditional on `volumePermissions.enabled`
- **Metrics collection**: JMX exporter sidecar conditional on `metrics.jmx.enabled`
- **Provisioning support**: Uses main kafka image for provisioning jobs (topic/user creation)
- **Image reuse**: Main kafka image reused across statefulsets, init containers, and provisioning jobs
- **Tag patterns**: Consistent debian-12 base with different revision numbers per image type

## Kibana Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| kibana | docker.io/bitnami/kibana:9.1.2-debian-12-r0 | main_application | values.yaml | Yes |
| os-shell | docker.io/bitnami/os-shell:12-debian-12-r50 | init_container | values.yaml | Conditional |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **Elasticsearch companion**: Designed to work with Elasticsearch, shares same version (9.1.2)
- **Volume permissions**: os-shell init container conditional on `volumePermissions.enabled`
- **Single purpose**: Only visualization component, no metrics or additional sidecars
- **Tag patterns**: Matches Elasticsearch version exactly (9.1.2-debian-12-r0)

## Kube-Prometheus Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| prometheus-operator | docker.io/bitnami/prometheus-operator:0.85.0-debian-12-r0 | main_application | values.yaml | Yes |
| prometheus | docker.io/bitnami/prometheus:3.5.0-debian-12-r3 | main_application | values.yaml | Yes |
| alertmanager | docker.io/bitnami/alertmanager:0.28.1-debian-12-r15 | main_application | values.yaml | Yes |
| thanos | docker.io/bitnami/thanos:0.39.2-debian-12-r2 | sidecar | values.yaml | Conditional |
| blackbox-exporter | docker.io/bitnami/blackbox-exporter:0.27.0-debian-12-r4 | main_application | values.yaml | Conditional |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **Complete monitoring stack**: Comprehensive Prometheus ecosystem with operator, server, alerting, and exporters
- **Prometheus Operator**: Manages Prometheus instances via Kubernetes CRDs
- **Thanos integration**: Optional Thanos sidecar for long-term storage and multi-cluster querying
- **Blackbox monitoring**: blackbox-exporter for probing external endpoints
- **High revision alertmanager**: alertmanager uses r15 revision, indicating active maintenance
- **Same Thanos version**: Uses identical Thanos image as standalone Thanos chart (0.39.2-debian-12-r2)
- **Complex architecture**: Multiple interconnected components for full observability stack

## Kube-State-Metrics Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| kube-state-metrics | docker.io/bitnami/kube-state-metrics:2.16.0-debian-12-r5 | main_application | values.yaml | Yes |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **Single image architecture**: Simplest chart analyzed with only one container image
- **Kubernetes metrics**: Generates Prometheus metrics from Kubernetes API objects
- **No supporting containers**: No init containers, sidecars, or volume permissions needed
- **High revision**: Uses r5 revision indicating active updates
- **Essential monitoring**: Core component for Kubernetes cluster monitoring

## Logstash Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| logstash | docker.io/bitnami/logstash:9.1.2-debian-12-r0 | main_application | values.yaml | Yes |
| os-shell | docker.io/bitnami/os-shell:12-debian-12-r50 | init_container | values.yaml | Conditional |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **ELK Stack component**: Part of Elasticsearch ecosystem, shares same version (9.1.2)
- **Volume permissions**: os-shell init container conditional on `volumePermissions.enabled`
- **Data processing focus**: Single-purpose log processing, no metrics sidecars
- **Tag patterns**: Matches Elasticsearch/Kibana version exactly (9.1.2-debian-12-r0)

## Loki Chart Analysis (Production Focus)

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Production Status |
|------------|------------------------------|---------|-------------|-------------------|
| loki | docker.io/grafana/loki:3.5.3 | main_application | values.yaml | **Required** |
| nginx-gateway | docker.io/nginxinc/nginx-unprivileged:1.29-alpine | reverse_proxy | values.yaml | **Recommended** |
| memcached | docker.io/memcached:1.6.38-alpine | caching_layer | values.yaml | **Recommended** |
| memcached-exporter | docker.io/prom/memcached-exporter:v0.15.3 | metrics_exporter | values.yaml | Optional |
| loki-canary | docker.io/grafana/loki-canary:3.5.3 | monitoring | values.yaml | Optional |
| k8s-sidecar | docker.io/kiwigrid/k8s-sidecar:1.30.7 | config_management | values.yaml | Optional |
| enterprise-logs | docker.io/grafana/enterprise-logs:3.5.3 | enterprise_application | values.yaml | Enterprise Only |
| enterprise-provisioner | grafanalabs-global/docker-enterprise-provisioner-prod/enterprise-provisioner:latest | enterprise_licensing | values.yaml | Enterprise Only |
| helm-test | docker.io/grafana/loki-helm-test:ewelch-distributed-helm-chart-17db5ee | testing | values.yaml | Test Only |

### Dependencies (Conditional - Disabled by Default)
- **minio**: MinIO chart (https://charts.min.io/) - **OPTIONAL** development/testing storage (`minio.enabled: false` by default)
- **grafana-agent-operator**: **OPTIONAL** self-monitoring (`monitoring.selfMonitoring.grafanaAgent.installOperator: false` by default)
- **rollout-operator**: **OPTIONAL** advanced deployments (`rollout_operator.enabled: false` by default)

### Production Requirements Analysis

**Minimum Production Deployment:**
- **loki image** - Core requirement
- **External object storage** (S3, GCS, Azure Blob) - Required for SimpleScalable/Distributed modes

**Recommended Production Setup:**
- **loki image** - Core application
- **nginx-gateway** - Load balancing, SSL termination, authentication
- **memcached** - Significantly improves query performance and reduces storage I/O
- **memcached-exporter** - Production monitoring of cache layer

**Optional Production Components:**
- **loki-canary** - Continuous log flow validation and alerting
- **k8s-sidecar** - Dynamic configuration management
- **Enterprise images** - Advanced features (RBAC, multi-tenancy, retention policies)

### Notes
- **Official Grafana chart**: Non-Bitnami version from grafana/helm-charts repository
- **Object storage mandatory**: Production modes (SimpleScalable/Distributed) require external S3-compatible storage
- **No embedded storage**: SingleBinary mode suitable only for development/small deployments
- **Gateway critical**: nginx-gateway handles authentication, rate limiting, and SSL in production
- **Caching essential**: memcached dramatically improves performance for production workloads
- **Version alignment**: Core Loki images maintain consistent versioning (3.5.3)

## MongoDB Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| mongodb | docker.io/bitnami/mongodb:8.0.13-debian-12-r0 | main_application | values.yaml | Yes |
| nginx | docker.io/bitnami/nginx:1.29.1-debian-12-r0 | sidecar | values.yaml | Conditional |
| kubectl | docker.io/bitnami/kubectl:1.33.4-debian-12-r0 | init_container | values.yaml | Conditional |
| os-shell | docker.io/bitnami/os-shell:12-debian-12-r51 | init_container | values.yaml | Conditional |
| mongodb-exporter | docker.io/bitnami/mongodb-exporter:0.47.0-debian-12-r1 | sidecar | values.yaml | Conditional |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **Complex architecture**: More sophisticated than simple charts with TLS proxy and external access features
- **TLS proxy**: nginx sidecar used as TLS proxy/gateway when TLS is enabled
- **External access**: kubectl init container for auto-discovery when `externalAccess.autoDiscovery.enabled=true`
- **Volume permissions**: os-shell init container conditional on `volumePermissions.enabled`
- **DNS checking**: os-shell also used for DNS validation in external access scenarios
- **Dedicated metrics**: mongodb-exporter specifically designed for MongoDB metrics collection
- **Newer os-shell**: Uses `r51` revision vs `r50` in most other charts
- **Tag patterns**: Mix of versions - MongoDB 8.0.13, nginx 1.29.1, kubectl 1.33.4, all on debian-12 base

## NGINX Ingress Controller Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| nginx-ingress-controller | docker.io/bitnami/nginx-ingress-controller:1.13.1-debian-12-r1 | main_application | values.yaml | Yes |
| nginx | docker.io/bitnami/nginx:1.29.1-debian-12-r0 | main_application | values.yaml | Conditional |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **Ingress functionality**: Main controller for routing external traffic into Kubernetes cluster
- **Default backend**: nginx image used as default backend when `defaultBackend.enabled=true`
- **Shared nginx**: Uses same nginx image as MongoDB TLS proxy (1.29.1-debian-12-r0)
- **Network focus**: Primary purpose is traffic routing and load balancing
- **No init containers**: Direct deployment without volume permissions or setup containers

## Node Exporter Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| node-exporter | docker.io/bitnami/node-exporter:1.9.1-debian-12-r14 | main_application | values.yaml | Yes |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **Host metrics collection**: Collects hardware and OS metrics from Kubernetes nodes
- **DaemonSet deployment**: Typically deployed as DaemonSet to run on every node
- **High revision**: Uses r14 revision, highest among single-image charts
- **System monitoring**: Essential for infrastructure monitoring and alerting
- **Simple architecture**: Single container with no supporting images needed

## PostgreSQL Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| postgresql | docker.io/bitnami/postgresql:17.6.0-debian-12-r4 | main_application | values.yaml | Yes |
| os-shell | docker.io/bitnami/os-shell:12-debian-12-r51 | init_container | values.yaml | Conditional |
| postgres-exporter | docker.io/bitnami/postgres-exporter:0.17.1-debian-12-r16 | sidecar | values.yaml | Conditional |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **Latest PostgreSQL**: Uses PostgreSQL 17.6.0, latest major version
- **Dedicated metrics exporter**: postgres-exporter specifically designed for PostgreSQL metrics collection
- **Volume permissions**: os-shell init container conditional on `volumePermissions.enabled`
- **Primary/replica support**: Chart supports both standalone and primary-replica configurations using same image
- **High revision numbers**: PostgreSQL r4 and postgres-exporter r16, indicating active maintenance
- **Newer os-shell**: Uses `r51` revision like MongoDB, Redis-Cluster, and Tomcat charts
- **Database focus**: Simple architecture focused on database functionality without complex networking features
- **Tag patterns**: PostgreSQL 17.6.0 on debian-12-r4, postgres-exporter 0.17.1 on debian-12-r16

## PyTorch Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| pytorch | docker.io/bitnami/pytorch:2.8.0-debian-12-r2 | main_application | values.yaml | Yes |
| os-shell | docker.io/bitnami/os-shell:12-debian-12-r50 | init_container | values.yaml | Conditional |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **Machine learning framework**: Latest PyTorch 2.8.0 for deep learning workloads
- **Volume permissions**: os-shell init container conditional on `volumePermissions.enabled`
- **Older os-shell**: Uses r50 revision (older than most recent charts using r51)
- **Scientific computing**: Designed for ML/AI workloads and research
- **Simple setup**: Minimal architecture focused on compute rather than networking/storage

## RabbitMQ Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| rabbitmq | docker.io/bitnami/rabbitmq:4.1.3-debian-12-r1 | main_application | values.yaml | Yes |
| os-shell | docker.io/bitnami/os-shell:12-debian-12-r50 | init_container | values.yaml | Conditional |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **Image construction**: Uses helper templates `rabbitmq.image` and `rabbitmq.volumePermissions.image` in `_helpers.tpl`
- **Volume permissions**: The os-shell init container is conditional based on `volumePermissions.enabled`
- **Plugin preparation**: Uses the main rabbitmq image as an init container for plugin directory setup
- **Sidecar support**: Template supports additional sidecar containers via `sidecars` value but no default images
- **Tag patterns**: All images follow debian-12 base with incremental revision numbers

## Redis Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| redis | docker.io/bitnami/redis:8.2.1-debian-12-r0 | main_application | values.yaml | Yes |
| redis-sentinel | docker.io/bitnami/redis-sentinel:8.2.1-debian-12-r0 | main_application | values.yaml | Conditional |
| redis-exporter | docker.io/bitnami/redis-exporter:1.76.0-debian-12-r0 | sidecar | values.yaml | Conditional |
| os-shell | docker.io/bitnami/os-shell:12-debian-12-r51 | init_container | values.yaml | Conditional |
| kubectl | docker.io/bitnami/kubectl:1.32.1-debian-12-r0 | init_container | _helpers.tpl | Conditional |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **Multi-architecture support**: Chart supports master-replica and sentinel architectures
- **Conditional images**: Redis Sentinel only deployed when `sentinel.enabled=true`
- **Metrics exporter**: Redis exporter only deployed when `metrics.enabled=true`
- **Init containers**: Multiple init containers for volume permissions (`volumePermissions.enabled`) and system tuning (`sysctlImage.enabled`)
- **Kubectl image**: Used for master service management in sentinel mode
- **Image construction**: Uses comprehensive helper templates in `_helpers.tpl` for flexible image selection
- **Tag patterns**: Consistent debian-12 base across all images with incremental revisions

## Redis Cluster Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| redis-cluster | docker.io/bitnami/redis-cluster:8.2.1-debian-12-r0 | main_application | values.yaml | Yes |
| os-shell | docker.io/bitnami/os-shell:12-debian-12-r51 | init_container | values.yaml | Conditional |
| redis-exporter | docker.io/bitnami/redis-exporter:1.76.0-debian-12-r0 | sidecar | values.yaml | Conditional |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **Specialized Redis image**: Uses dedicated `redis-cluster` image instead of regular `redis` image for cluster functionality
- **Cluster architecture**: Designed for Redis clustering with automatic sharding and replication
- **Volume permissions**: os-shell init container conditional on `volumePermissions.enabled`
- **Metrics collection**: redis-exporter sidecar conditional on `metrics.enabled=true`
- **Shared exporter**: Uses same redis-exporter as standalone Redis chart (1.76.0-debian-12-r0)
- **Version alignment**: Redis cluster version (8.2.1) matches standalone Redis chart version
- **Newer os-shell**: Uses `r51` revision like MongoDB chart
- **Tag patterns**: Follows debian-12 base with Redis 8.2.1 and consistent exporter version

## Spark Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| spark | docker.io/bitnami/spark:4.0.0-debian-12-r20 | main_application | values.yaml | Yes |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **Simplest chart**: Only uses a single container image unlike other charts analyzed
- **Image reuse**: Same spark image used for both master and worker StatefulSets
- **SSL init container**: Uses the main spark image as init container when SSL is enabled
- **Sidecar support**: Templates support additional sidecar containers via `master.sidecars` and `worker.sidecars` values but no default images
- **No dedicated init containers**: Unlike other charts, no volume permissions or utility init containers
- **No metrics images**: No built-in monitoring/metrics collection containers
- **Tag pattern**: Follows same debian-12 pattern with highest revision number (r20) among all analyzed charts

## Thanos Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| thanos | docker.io/bitnami/thanos:0.39.2-debian-12-r2 | main_application | values.yaml | Yes |
| os-shell | docker.io/bitnami/os-shell:12-debian-12-r50 | init_container | values.yaml | Conditional |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **Single image architecture**: Uses one Thanos image for all components (query, compactor, store-gateway, ruler, receive, etc.)
- **Multi-component deployment**: Same thanos image deployed as different components with different configurations
- **Components included**: query, queryFrontend, bucketweb, compactor, storegateway, ruler, receive, receiveDistributor
- **Volume permissions**: os-shell init container conditional on `volumePermissions.enabled`
- **No metrics exporter**: Unlike other charts, no dedicated metrics sidecar (Thanos provides its own metrics)
- **Older os-shell**: Uses `r50` revision (older than MongoDB/Redis-Cluster which use r51)
- **Prometheus ecosystem**: Designed for long-term storage and querying of Prometheus metrics
- **Tag patterns**: Thanos 0.39.2 on debian-12-r2, os-shell 12-debian-12-r50

## Tomcat Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| tomcat | docker.io/bitnami/tomcat:11.0.10-debian-12-r4 | main_application | values.yaml | Yes |
| os-shell | docker.io/bitnami/os-shell:12-debian-12-r51 | init_container | values.yaml | Conditional |
| jmx-exporter | docker.io/bitnami/jmx-exporter:1.4.0-debian-12-r0 | sidecar | values.yaml | Conditional |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **Java application server**: Apache Tomcat servlet container for Java web applications
- **JMX metrics**: Uses jmx-exporter sidecar for Java application metrics when `metrics.jmx.enabled=true`
- **Volume permissions**: os-shell init container conditional on `volumePermissions.enabled`
- **Shared JMX exporter**: Uses same jmx-exporter as Kafka chart (1.4.0-debian-12-r0)
- **Newer os-shell**: Uses `r51` revision like MongoDB and Redis-Cluster charts
- **High revision**: Tomcat uses r4 revision, indicating active maintenance
- **Tag patterns**: Tomcat 11.0.10 on debian-12-r4, consistent with other Java-based charts using JMX monitoring

## Zookeeper Chart Analysis

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| zookeeper | docker.io/bitnami/zookeeper:3.9.3-debian-12-r21 | main_application | values.yaml | Yes |
| os-shell | docker.io/bitnami/os-shell:12-debian-12-r50 | init_container | values.yaml | Conditional |

### Dependencies
- **common**: Bitnami common chart (oci://registry-1.docker.io/bitnamicharts/common) - provides helper templates but no additional images

### Notes
- **Distributed coordination**: Ensemble-based architecture with multiple replicas
- **Volume permissions**: os-shell init container conditional on `volumePermissions.enabled`
- **High revision number**: Uses r21 revision, suggesting active maintenance
- **Kafka dependency**: Often used as coordination service for Kafka and other distributed systems
- **Tag patterns**: Follows debian-12 base with highest revision number (r21) among analyzed charts

## Grafana Helm Chart Analysis (Non-Bitnami)

**Chart URL**: https://github.com/grafana/helm-charts/tree/main/charts/grafana

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| grafana | docker.io/grafana/grafana:12.1.1 | main_application | values.yaml | Yes |
| grafana-image-renderer | docker.io/grafana/grafana-image-renderer:latest | image_renderer | values.yaml | Conditional |
| k8s-sidecar | quay.io/kiwigrid/k8s-sidecar:1.30.10 | config_sidecar | values.yaml | Conditional |
| busybox | docker.io/library/busybox:1.31.1 | init_container | values.yaml | Conditional |
| curlimages/curl | docker.io/curlimages/curl:8.9.1 | download_dashboards | values.yaml | Conditional |
| bats/bats | docker.io/bats/bats:v1.4.1 | test_framework | values.yaml | Test Only |

### Dependencies
- **None**: This is a standalone chart with no subchart dependencies

### Notes
- **Official Grafana chart**: From grafana/helm-charts repository, not Bitnami
- **Image renderer**: grafana-image-renderer for server-side image generation (conditionally enabled)
- **Sidecar pattern**: k8s-sidecar for dynamic configuration loading from ConfigMaps/Secrets
- **Init containers**: busybox for volume permissions, curl for dashboard downloads
- **Test framework**: bats for Helm tests
- **Flexible sidecars**: Multiple sidecar containers supported for dashboards, datasources, plugins, notifiers, alerts, and rules
- **Same sidecar image**: All sidecars use the same k8s-sidecar:1.30.10 image with different configurations
- **Version alignment**: Main Grafana version 12.1.1 matches chart appVersion

## Strimzi Kafka Operator Chart Analysis

**Chart URL**: https://github.com/strimzi/strimzi-kafka-operator/tree/main/packaging/helm-charts/helm3/strimzi-kafka-operator

### Images Discovered

| Image Name | Full Registry/Repository:Tag | Purpose | Source File | Required |
|------------|------------------------------|---------|-------------|----------|
| strimzi-operator | quay.io/strimzi/operator:latest | cluster_operator | values.yaml | Yes |
| kafka | quay.io/strimzi/kafka:latest-kafka-4.0.0 | kafka_broker | values.yaml | Conditional |
| kafka | quay.io/strimzi/kafka:latest-kafka-4.1.0 | kafka_broker | values.yaml | Conditional |
| kafka-bridge | quay.io/strimzi/kafka-bridge:0.32.0 | kafka_bridge | values.yaml | Conditional |
| kaniko-executor | quay.io/strimzi/kaniko-executor:latest | build_executor | values.yaml | Conditional |
| maven-builder | quay.io/strimzi/maven-builder:latest | build_tool | values.yaml | Conditional |
| drain-cleaner | quay.io/strimzi/drain-cleaner:1.4.0 | drain_cleaner | install manifests | Conditional |
| access-operator | quay.io/strimzi/access-operator:0.1.1 | access_operator | install manifests | Conditional |

### Dependencies
- **None**: This is a standalone chart with no subchart dependencies

### Container Image Functions

**Core Operator Components:**
- **strimzi-operator (operator:latest)** - Multi-purpose operator image used for:
  - Cluster Operator - Main Kafka cluster management
  - Topic Operator - Kafka topic lifecycle management  
  - User Operator - Kafka user and ACL management
  - Kafka Init - Initialization containers

**Kafka Runtime Components:**
- **kafka (kafka:latest-kafka-4.0.0/4.1.0)** - Multi-purpose Kafka image used for:
  - Kafka Broker - Core Kafka server
  - Kafka Connect - Streaming data integration
  - Kafka MirrorMaker 2 - Cross-cluster replication
  - Kafka Exporter - Prometheus metrics export
  - Cruise Control - Kafka cluster optimization

**Additional Components:**
- **kafka-bridge** - HTTP/REST API bridge to Kafka
- **kaniko-executor** - Container image building for Kafka Connect
- **maven-builder** - Maven-based builds for custom connectors
- **drain-cleaner** - Kubernetes node drain coordination
- **access-operator** - Kafka access management and authentication

### Kafka Version Support
- **Kafka 4.0.0** - Supported with dedicated image tags
- **Kafka 4.1.0** - Supported with dedicated image tags
- **Version flexibility** - Images support multiple Kafka versions via tag suffixes

### Notes
- **Official Strimzi project**: From strimzi/strimzi-kafka-operator repository
- **Multi-purpose images**: Core operator and kafka images serve multiple functions
- **Version-specific tags**: Kafka images include Kafka version in tag (e.g., `-kafka-4.1.0`)
- **Default registry**: All images default to `quay.io/strimzi` registry
- **Flexible configuration**: Chart allows overriding registry, repository, and tags per component
- **Dual deployment**: Supports both Helm charts and raw Kubernetes manifests
- **Component modularity**: Individual operators can be deployed separately
- **Build support**: Includes container building capabilities for custom Kafka Connect images
- **Latest tag strategy**: Most images use `latest` tag with Kafka version suffixes

## Analysis Instructions

### How to populate this document:

1. **For each chart section**:
   - Visit the GitHub chart directory
   - Examine `values.yaml` for primary image configs
   - Check all `templates/*.yaml` files for image references
   - Review `Chart.yaml` for dependencies
   - Fill in the tables with discovered images

2. **Image Purpose Categories**:
   - `main_application` - Primary service container
   - `init_container` - Initialization containers
   - `sidecar` - Supporting containers (monitoring, proxies, etc.)
   - `dependency` - Images from dependent charts

3. **Required Field**:
   - `Yes` - Always deployed
   - `Conditional` - Deployed based on configuration
   - `Optional` - User can disable

4. **Complete Cross-Chart Analysis**:
   - After analyzing all charts, fill in shared images section
   - Identify patterns and commonalities