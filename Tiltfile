"""
=============================================================================
ILUM ALL-IN-ONE — TILTFILE
Configurable local dev with module selection, multi-cluster, and namespace modes.

REQUIREMENTS (Windows / WSL2):
  Create ~/.wslconfig with at least:
    [wsl2]
    memory=18192MB
    processors=12
    swap=18192MB

USAGE:
  tilt up                                            # core platform (defaults)
  tilt up -- --modules=airflow --modules=superset    # enable optional modules
  tilt up -- --ns-mode=production                    # production namespace
  tilt up -- --cluster=k3d                           # use k3d cluster

REFERENCES:
  https://docs.tilt.dev/
  https://ilum.cloud/docs/
  https://ilum.cloud/docs/production/
  https://artifacthub.io/packages/helm/ilum/ilum
  https://github.com/tilt-dev/tilt-extensions
=============================================================================
"""

load('ext://namespace', 'namespace_create')
load('ext://helm_remote', 'helm_remote')
load('ext://dotenv', 'dotenv')

# ============================================================================
# ENVIRONMENT
# ============================================================================

# Load .env file if present (provides LICENSE_KEY and other secrets).
# Create .env from .env.example: cp .env.example .env
if os.path.exists('.env'):
    dotenv()

# ============================================================================
# CONFIGURATION
# ============================================================================

config.define_string_list('modules', usage='Optional modules to enable (e.g. airflow, superset, mlflow)')
config.define_string('ns-mode', usage='Namespace mode: simple (default) or production')
config.define_string('cluster', usage='Cluster type: kind (default), k3d, or minikube')
cfg = config.parse()

enabled_modules = cfg.get('modules', [])
ns_mode = cfg.get('ns-mode', 'simple')
cluster_type = cfg.get('cluster', 'kind')

# ============================================================================
# ILUM CHART VERSION
# ============================================================================

ILUM_VERSION = '6.7.1'

# ============================================================================
# MODULE FLAG REGISTRY
# Maps user-facing module names to their Helm enable/disable flag sets.
# Sourced from ilum-cli ModuleResolver (core/modules.py) to match CLI behavior.
# Multi-flag modules include companion flags that configure ilum-core.
# ============================================================================

MODULE_FLAGS = {
    # -- Multi-flag modules (companion flags configure ilum-core) --
    'kafka': {
        'enable':  ['kafka.enabled=true', 'ilum-core.communication.type=kafka'],
        'disable': ['kafka.enabled=false', 'ilum-core.communication.type=grpc'],
    },
    'trino': {
        'enable':  ['trino.enabled=true', 'ilum-sql.config.trino.enabled=true'],
        'disable': ['trino.enabled=false', 'ilum-sql.config.trino.enabled=false'],
    },
    'nessie': {
        'enable':  ['nessie.enabled=true', 'ilum-hive-metastore.enabled=false', 'ilum-core.metastore.enabled=true', 'ilum-core.metastore.type=nessie'],
        'disable': ['nessie.enabled=false'],
    },
    'ilum-unity-catalog': {
        'enable':  ['ilum-unity-catalog.enabled=true', 'ilum-hive-metastore.enabled=false', 'ilum-core.metastore.enabled=true', 'ilum-core.metastore.type=unity'],
        'disable': ['ilum-unity-catalog.enabled=false'],
    },
    'loki': {
        'enable':  ['global.logAggregation.enabled=true', 'global.logAggregation.loki.enabled=true', 'global.logAggregation.promtail.enabled=true'],
        'disable': ['global.logAggregation.enabled=false', 'global.logAggregation.loki.enabled=false', 'global.logAggregation.promtail.enabled=false'],
    },
    'graphite-exporter': {
        'enable':  ['graphite-exporter.graphite.enabled=true', 'ilum-core.job.graphite.enabled=true'],
        'disable': ['graphite-exporter.graphite.enabled=false', 'ilum-core.job.graphite.enabled=false'],
    },
    # -- Single-flag modules --
    'ilum-jupyter':          {'enable': ['ilum-jupyter.enabled=true'],           'disable': ['ilum-jupyter.enabled=false']},
    'ilum-jupyterhub':       {'enable': ['ilum-jupyterhub.enabled=true'],        'disable': ['ilum-jupyterhub.enabled=false']},
    'ilum-zeppelin':         {'enable': ['ilum-zeppelin.enabled=true'],          'disable': ['ilum-zeppelin.enabled=false']},
    'airflow':               {'enable': ['airflow.enabled=true'],                'disable': ['airflow.enabled=false']},
    'superset':              {'enable': ['superset.enabled=true'],               'disable': ['superset.enabled=false']},
    'mlflow':                {'enable': ['mlflow.enabled=true'],                 'disable': ['mlflow.enabled=false']},
    'kube-prometheus-stack':  {'enable': ['kube-prometheus-stack.enabled=true'],  'disable': ['kube-prometheus-stack.enabled=false']},
    'promtail':              {'enable': ['global.logAggregation.promtail.enabled=true'],  'disable': ['global.logAggregation.promtail.enabled=false']},
    'n8n':                   {'enable': ['ilum-n8n.enabled=true'],               'disable': ['ilum-n8n.enabled=false']},
    'kestra':                {'enable': ['kestra.enabled=true'],                 'disable': ['kestra.enabled=false']},
    'nifi':                  {'enable': ['nifi.enabled=true'],                   'disable': ['nifi.enabled=false']},
    'mageai':                {'enable': ['mageai.enabled=true'],                 'disable': ['mageai.enabled=false']},
    'streamlit':             {'enable': ['streamlit.enabled=true'],              'disable': ['streamlit.enabled=false']},
    'clickhouse':            {'enable': ['clickhouse.enabled=true'],             'disable': ['clickhouse.enabled=false']},
    'langfuse':              {'enable': ['langfuse.enabled=true'],               'disable': ['langfuse.enabled=false']},
    'openldap':              {'enable': ['openldap.enabled=true'],               'disable': ['openldap.enabled=false']},
}

# ============================================================================
# VALIDATE USER-SPECIFIED MODULES
# ============================================================================

for mod in enabled_modules:
    if mod not in MODULE_FLAGS:
        fail('Unknown module: %s. Available modules: %s' % (mod, ', '.join(sorted(MODULE_FLAGS.keys()))))

# Metastore conflict: nessie and unity-catalog are mutually exclusive
METASTORE_MODULES = ['nessie', 'ilum-unity-catalog']
active_metastores = [m for m in METASTORE_MODULES if m in enabled_modules]
if len(active_metastores) > 1:
    fail('Conflicting metastore modules: %s. Only one alternative metastore can be active at a time.' % ', '.join(active_metastores))

# ============================================================================
# CLUSTER CONFIGURATION
# ============================================================================

CLUSTER_CONTEXTS = {
    'kind':     'kind-ilum-dev',
    'k3d':      'k3d-ilum-dev',
    'minikube': 'minikube',
}

if cluster_type not in CLUSTER_CONTEXTS:
    fail('Unknown cluster type: %s. Must be one of: kind, k3d, minikube' % cluster_type)

allow_k8s_contexts(CLUSTER_CONTEXTS[cluster_type])

# ============================================================================
# NAMESPACE SETUP
# ============================================================================

if ns_mode == 'production':
    namespace = 'ilum'
elif ns_mode == 'simple':
    namespace = 'ilum-dev'
else:
    fail('Unknown ns-mode: %s. Must be "simple" or "production"' % ns_mode)

namespace_create(namespace)

# ============================================================================
# UPDATE SETTINGS
# ============================================================================

update_settings(
    max_parallel_updates=3,
    k8s_upsert_timeout_secs=300,
)

# ============================================================================
# METRICS SERVER
# ============================================================================

k8s_yaml(kustomize('files/metrics-server/'))
k8s_resource('metrics-server', labels=['setup'])

# ============================================================================
# BUILD HELM SET FLAGS
# ============================================================================

helm_sets = []

# Core module companion flags (match CLI ModuleResolver behavior).
# These ensure ilum-core knows about SQL and metastore even though those
# charts are enabled by default. Overridden by nessie/unity-catalog if selected.
helm_sets.extend([
    'ilum-core.sql.enabled=true',
    'ilum-core.metastore.enabled=true',
    'ilum-core.metastore.type=hive',
])

# Module enable/disable flags (multi-flag where CLI requires companion flags)
for mod, flags in MODULE_FLAGS.items():
    if mod in enabled_modules:
        helm_sets.extend(flags['enable'])
    else:
        helm_sets.extend(flags['disable'])

# gRPC NodePort exposure for Spark client connectivity
helm_sets.extend([
    'ilum-core.grpc.host=localhost',
    'ilum-core.grpc.nodePort=33333',
    'ilum-core.grpc.type=NodePort',
])

# License key from .env (optional)
license_key = os.environ.get('LICENSE_KEY', '')
if license_key:
    helm_sets.append('ilum-core.license.privateKey=%s' % license_key)

# ============================================================================
# HELM DEPLOYMENT
# ============================================================================

helm_remote('ilum',
    repo_url='https://charts.ilum.cloud',
    version=ILUM_VERSION,
    namespace=namespace,
    values=['./values-dev.yaml'],
    set=helm_sets,
)

# ============================================================================
# CORE RESOURCES — always-on services with labels, port-forwards, and deps
# ============================================================================

# --- Infrastructure ---
k8s_resource('ilum-mongodb', labels=['infra'])
k8s_resource('ilum-postgresql', labels=['infra'])
k8s_resource('ilum-minio',
    port_forwards=[port_forward(9001, 9001, name='MinIO Console')],
    labels=['infra'],
)

# --- Core platform ---
k8s_resource('ilum-core',
    port_forwards=[
        port_forward(9888, 9888, name='ilum-core API'),
        port_forward(8998, 8998, name='Livy Proxy'),
        port_forward(33333, 33333, name='ilum-core gRPC'),
    ],
    resource_deps=['ilum-mongodb', 'ilum-postgresql', 'ilum-minio'],
    labels=['core'],
)

k8s_resource('ilum-history-server',
    resource_deps=['ilum-core'],
    labels=['core'],
)

k8s_resource('ilum-ui',
    port_forwards=[port_forward(9777, 9777, name='ilum-ui Dashboard')],
    resource_deps=['ilum-core'],
    labels=['core'],
)

k8s_resource('ilum-api',
    port_forwards=[port_forward(8080, 8080, name='ilum REST API')],
    resource_deps=['ilum-core'],
    labels=['core'],
)

k8s_resource('ilum-sql',
    resource_deps=['ilum-core'],
    labels=['core'],
)

# Hive metastore is replaced when nessie or unity-catalog is enabled
if not ('nessie' in enabled_modules or 'ilum-unity-catalog' in enabled_modules):
    k8s_resource('ilum-hive-metastore',
        resource_deps=['ilum-postgresql'],
        labels=['core'],
    )

k8s_resource('ilum-marquez',
    port_forwards=[port_forward(3000, 3000, name='Marquez UI')],
    resource_deps=['ilum-postgresql'],
    labels=['core'],
)

k8s_resource('ilum-gitea',
    port_forwards=[port_forward(3001, 3000, name='Gitea')],
    labels=['core'],
)

# ============================================================================
# OPTIONAL MODULE RESOURCES — conditional based on --modules flags
# ============================================================================

# --- Notebooks ---
if 'ilum-jupyter' in enabled_modules:
    k8s_resource('ilum-jupyter',
        port_forwards=[port_forward(8888, 8888, name='Jupyter')],
        resource_deps=['ilum-core'],
        labels=['notebooks'],
    )

if 'ilum-jupyterhub' in enabled_modules:
    k8s_resource('ilum-jupyterhub-hub',
        resource_deps=['ilum-core'],
        labels=['notebooks'],
    )

if 'ilum-zeppelin' in enabled_modules:
    k8s_resource('ilum-zeppelin',
        resource_deps=['ilum-core'],
        labels=['notebooks'],
    )

if 'mageai' in enabled_modules:
    k8s_resource('ilum-mageai',
        resource_deps=['ilum-core', 'ilum-postgresql'],
        labels=['notebooks'],
    )

if 'streamlit' in enabled_modules:
    k8s_resource('ilum-streamlit',
        resource_deps=['ilum-core'],
        labels=['notebooks'],
    )

# --- Orchestration ---
if 'airflow' in enabled_modules:
    k8s_resource('ilum-airflow-api-server',
        port_forwards=[port_forward(8082, 8080, name='Airflow')],
        resource_deps=['ilum-core', 'ilum-postgresql'],
        labels=['orchestration'],
    )
    k8s_resource('ilum-airflow-scheduler', labels=['orchestration'])
    k8s_resource('ilum-airflow-dag-processor', labels=['orchestration'])

if 'superset' in enabled_modules:
    k8s_resource('ilum-superset',
        port_forwards=[port_forward(8088, 8088, name='Superset')],
        resource_deps=['ilum-postgresql'],
        labels=['orchestration'],
    )

if 'n8n' in enabled_modules:
    k8s_resource('ilum-n8n',
        resource_deps=['ilum-postgresql'],
        labels=['orchestration'],
    )

if 'kestra' in enabled_modules:
    k8s_resource('ilum-kestra-standalone',
        resource_deps=['ilum-postgresql'],
        labels=['orchestration'],
    )

if 'nifi' in enabled_modules:
    k8s_resource('ilum-nifi',
        labels=['orchestration'],
    )

# --- Analytics ---
if 'mlflow' in enabled_modules:
    k8s_resource('ilum-mlflow-tracking',
        port_forwards=[port_forward(5000, 5000, name='MLflow')],
        resource_deps=['ilum-postgresql'],
        labels=['analytics'],
    )

if 'trino' in enabled_modules:
    k8s_resource('ilum-trino-coordinator',
        resource_deps=['ilum-core'],
        labels=['analytics'],
    )

if 'clickhouse' in enabled_modules:
    k8s_resource('ilum-clickhouse-shard0',
        labels=['analytics'],
    )

if 'langfuse' in enabled_modules:
    k8s_resource('ilum-langfuse-web',
        resource_deps=['ilum-postgresql'],
        labels=['analytics'],
    )

# --- Monitoring ---
if 'kube-prometheus-stack' in enabled_modules:
    k8s_resource('ilum-ilum-grafana',
        port_forwards=[port_forward(3002, 3000, name='Grafana')],
        labels=['monitoring'],
    )
    k8s_resource('ilum-ilum-kps-operator', labels=['monitoring'])

if 'loki' in enabled_modules:
    k8s_resource('ilum-loki-gateway',
        labels=['monitoring'],
    )

if 'promtail' in enabled_modules:
    k8s_resource('ilum-promtail',
        labels=['monitoring'],
    )

if 'graphite-exporter' in enabled_modules:
    k8s_resource('ilum-graphite',
        labels=['monitoring'],
    )

# --- Data Catalog ---
if 'nessie' in enabled_modules:
    k8s_resource('ilum-nessie',
        labels=['data-catalog'],
    )

if 'ilum-unity-catalog' in enabled_modules:
    k8s_resource('ilum-unity-catalog-server',
        labels=['data-catalog'],
    )

# --- Infrastructure (optional) ---
if 'kafka' in enabled_modules:
    k8s_resource('ilum-kafka-controller',
        labels=['infra'],
    )

if 'openldap' in enabled_modules:
    k8s_resource('ilum-openldap',
        labels=['infra'],
    )

# ============================================================================
# FILE WATCHING
# ============================================================================

watch_file('values-dev.yaml')
