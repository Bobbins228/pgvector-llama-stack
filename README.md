# PG Vector Database Llama Stack

This directory contains Kubernetes/OpenShift manifests for deploying a Llama Stack distribution configured to use PostgreSQL with the pgvector extension as a vector database backend.

## Note

The v0.3.0 Red Hat image of Llama Stack does not include pgvector as an available database option by default. However, since `psycopg2` is installed in the image, pgvector can be added manually by configuring it within the `run.yaml` llama-stack-config ConfigMap. This configuration enables the Llama Stack Server to use PostgreSQL with the pgvector extension as a vector database backend.

## Files

### `llama-stack-distribution.yaml`

This file contains two resources:

1. **ConfigMap (`llama-stack-config`)**: Defines the Llama Stack runtime configuration including:
   - API endpoints (agents, datasetio, eval, inference, safety, scoring, telemetry, tool_runtime, vector_io, files)
   - Multiple inference providers (vLLM, AWS Bedrock, WatsonX, Azure, Vertex AI, OpenAI, sentence-transformers)
   - Vector I/O providers including pgvector, Milvus, and FAISS
   - Safety, agents, eval, scoring, telemetry, and tool runtime providers
   - Model configurations for inference and embedding models
   - Server configuration (port 8321)

2. **LlamaStackDistribution Custom Resource**: Deploys the Llama Stack server with:
   - Resource requests/limits (250m CPU / 500Mi memory requests, 8 CPU / 12Gi memory limits)
   - Environment variables for inference model configuration (from secrets)
   - pgvector connection settings pointing to the pgvector service
   - References to the ConfigMap for user configuration

The distribution is configured to connect to a PostgreSQL database with pgvector extension at `pgvector:5432`.

### `pgvector-deployment.yaml`

This file contains four resources for deploying a PostgreSQL database with the pgvector extension:

1. **PersistentVolumeClaim (`pgvector-pvc`)**: Requests 10Gi of persistent storage for the database
2. **Deployment (`pgvector`)**: Deploys a PostgreSQL 16 container with:
   - Docker image: `pgvector/pgvector:pg16`
   - Database initialization with pgvector extension (created via postStart lifecycle hook)
   - Security context with fsGroup for OpenShift compatibility
   - Environment variables for database name, user, and password (from secret)
3. **Secret (`pgvector-secret`)**: Stores the PostgreSQL password (default: `yourpassword` - should be changed)
4. **Service (`pgvector`)**: Exposes the PostgreSQL database on port 5432

## Deployment

To deploy these resources to an OpenShift cluster:

```bash
# Apply the pgvector database deployment first
oc apply -f pgvector-deployment.yaml

# Wait for the pgvector pod to be ready
oc wait --for=condition=ready pod -l app=pgvector --timeout=300s

# Apply the Llama Stack distribution
oc apply -f llama-stack-distribution.yaml
```
