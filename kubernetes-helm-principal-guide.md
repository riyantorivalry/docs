# Kubernetes + Helm: Principal Engineer's Guide

I'll teach you how production platforms are actually built. This will be deep, opinionated, and pragmatic.

---

## 1️⃣ Kubernetes Architecture Mindset

### Control Plane vs Data Plane

**The Mental Model:**
Kubernetes is a **declarative reconciliation engine**, not an imperative orchestrator.

- **Control Plane**: Maintains desired state (API server, etcd, scheduler, controller-manager)
- **Data Plane**: Runs your workloads (kubelets, kube-proxy, container runtime)

**Why This Matters:**
You don't "deploy" to Kubernetes. You declare desired state, and controllers reconcile reality toward that state. This is **level-triggered, not edge-triggered**.

**Architect Takeaway:**
Design your Helm charts to **describe outcomes, not actions**. Never think "I'm running a deployment" — think "I'm declaring that 3 replicas should exist."

---

### Why Kubernetes Is NOT a VM Scheduler

**The Fundamental Misconception:**
VMs run stateful, long-lived, snowflake infrastructure. Kubernetes assumes **cattle, not pets**.

**Kubernetes Design Assumptions:**
- Pods are **ephemeral and disposable**
- IP addresses are **not stable** (use Services)
- Local disk is **scratch space** (use Volumes)
- Processes **will be killed** (use graceful shutdown)

**Architect Takeaway:**
If your chart assumes stable pod identity without using StatefulSet, or relies on pod IPs, **you've misunderstood the platform**. Helm charts must embrace ephemerality.

---

### Stateless vs Stateful Workloads

**Stateless (Deployment):**
- No persistent identity
- Any pod can handle any request
- Scale up/down freely
- Example: API servers, web frontends

**Stateful (StatefulSet):**
- Stable network identity (pod-0, pod-1)
- Stable storage (PVC per pod)
- Ordered start/stop
- Example: Databases, ZooKeeper, Kafka

**The Critical Decision:**
95% of workloads should be stateless. StatefulSets are **operationally complex** — only use when you need stable identity or storage.

**Architect Takeaway:**
Default to Deployment in your charts. Add StatefulSet support only when explicitly required, and document why.

---

### Twelve-Factor App Alignment

**Kubernetes Embodies 12-Factor:**

1. **Config in environment** → ConfigMap/Secret
2. **Backing services as resources** → Service discovery
3. **Stateless processes** → Ephemeral pods
4. **Port binding** → Container ports + Services
5. **Disposability** → Fast startup, graceful shutdown
6. **Logs to stdout** → Container logging

**Architect Takeaway:**
If your app violates 12-factor (writes to local disk, uses hard-coded IPs, requires manual setup), fix the **app first**, not the Helm chart.

---

## 2️⃣ Helm Philosophy & Role

### Why Helm Exists

**The Problem Helm Solves:**

Raw Kubernetes YAML is:
- **Repetitive** (same labels everywhere)
- **Environment-specific** (different replicas per env)
- **Unversioned** (no release history)
- **Unparameterized** (no reuse)

**What Helm Provides:**

1. **Templating** — DRY your YAML
2. **Packaging** — Bundle related resources
3. **Release management** — Versioned deployments
4. **Values abstraction** — Environment-specific overrides

---

### Helm vs Raw YAML vs Kustomize

**Raw YAML:**
- ✅ Simple, explicit
- ❌ No reuse, repetitive, no versioning

**Kustomize:**
- ✅ Patch-based, GitOps-friendly
- ❌ No templating, limited parameterization
- **Use when:** You have simple overlays and avoid templating logic

**Helm:**
- ✅ Full templating, versioning, release management
- ❌ Can become complex, templating can be abused
- **Use when:** You need reusable charts across teams/environments

**Architect Decision:**
- **Kustomize** for app-specific YAML with light variance
- **Helm** for reusable platform components (databases, ingress, monitoring)
- **Never** use both in the same chart — pick one philosophy

---

### Chart Lifecycle and Release Model

**Key Concepts:**

1. **Chart** = Package (templates + values)
2. **Release** = Installed instance of a chart
3. **Revision** = Numbered version of a release

**Release Lifecycle:**
```
helm install → Revision 1
helm upgrade → Revision 2
helm rollback → Back to Revision 1
```

**Critical Understanding:**
Helm stores release state in **secrets** (or configmaps) in the cluster. This is why `helm rollback` works — it knows previous manifests.

**Architect Takeaway:**
Helm is **stateful** about releases. Deleting the release secret breaks rollback. Never manually delete release secrets.

---

### Why Helm Is NOT a Deployment Engine

**Common Misconception:**
"Helm deploys my app."

**Reality:**
Helm **renders manifests and applies them via kubectl**. The actual deployment is done by Kubernetes controllers (Deployment controller, ReplicaSet controller).

**Implication:**
- Helm doesn't track pod status
- Helm doesn't guarantee zero-downtime (that's your Deployment strategy)
- Helm doesn't manage traffic shifting (that's Ingress/Service Mesh)

**Architect Takeaway:**
Helm is a **packaging tool**. Deployment safety comes from Kubernetes primitives (readinessProbe, PodDisruptionBudget, RollingUpdate).

---

## 3️⃣ Helm Chart Design Best Practices

### Chart Structure

```
mychart/
├── Chart.yaml           # Chart metadata
├── values.yaml          # Default values
├── charts/              # Chart dependencies
├── templates/           # Kubernetes manifests
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── _helpers.tpl     # Template helpers
│   ├── NOTES.txt        # Post-install notes
│   └── tests/           # Helm tests
└── .helmignore          # Files to ignore
```

---

#### **Chart.yaml**

**Purpose:** Chart identity and metadata

**Required Fields:**
```yaml
apiVersion: v2
name: myapp
version: 1.2.3         # Chart version
appVersion: "2.0.1"    # App version (semantic)
description: Production-grade app
type: application      # application | library
```

**Architect Decisions:**

- **`version`** — Increment on chart changes (SemVer)
- **`appVersion`** — Tracks container image version
- **`type`** — Use `library` for shared helpers only

**Why Separate Versions:**
Chart logic can evolve independently of app code. You might update HPA settings (chart v1.2.3 → v1.2.4) without changing the app (still v2.0.1).

---

#### **values.yaml**

**Purpose:** Opinionated defaults that work out-of-box

**Golden Rule:**
```yaml
# ✅ Good: Sensible production defaults
replicaCount: 3
image:
  repository: myapp
  tag: ""  # Defaults to .Chart.AppVersion
  pullPolicy: IfNotPresent

resources:
  limits:
    cpu: 1000m
    memory: 512Mi
  requests:
    cpu: 100m
    memory: 128Mi

# ❌ Bad: No defaults (forces user to set everything)
replicaCount: null
image:
  repository: ""
  tag: ""
```

**Architect Philosophy:**
Your `values.yaml` should **deploy successfully with zero overrides** for a basic workload.

---

#### **values-{env}.yaml Strategy**

**Anti-Pattern:**
```
values-dev.yaml
values-staging.yaml
values-prod.yaml
```

**Why This Fails:**
1. Chart now knows about environments (leaks abstraction)
2. Hard to add new environments
3. Violates single-source-of-truth

**Correct Approach:**
```bash
# Store per-environment values in gitops repo, NOT chart
helm install myapp mychart/ -f environments/prod/values.yaml
```

**Architect Takeaway:**
Charts are **environment-agnostic**. Environment-specific values live in GitOps repos.

---

#### **templates/**

**What Belongs Here:**
- Kubernetes manifests (deployment.yaml, service.yaml)
- Conditional resources (ingress.yaml if .Values.ingress.enabled)
- Helper templates (_helpers.tpl)
- Tests (tests/test-connection.yaml)

**What Does NOT Belong:**
- Application config files (use ConfigMap)
- Scripts (use Jobs/Hooks)
- Documentation (use README.md)

---

#### **_helpers.tpl**

**Purpose:** DRY shared template logic

**Must-Have Helpers:**

```yaml
{{/*
Expand the name of the chart.
*/}}
{{- define "mychart.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
Create a fully qualified app name.
Truncate at 63 chars (DNS label limit).
*/}}
{{- define "mychart.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- printf "%s-%s" .Release.Name (include "mychart.name" .) | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}

{{/*
Common labels
*/}}
{{- define "mychart.labels" -}}
helm.sh/chart: {{ include "mychart.chart" . }}
{{ include "mychart.selectorLabels" . }}
{{- if .Chart.AppVersion }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
{{- end }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}

{{/*
Selector labels
*/}}
{{- define "mychart.selectorLabels" -}}
app.kubernetes.io/name: {{ include "mychart.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
```

**Why These Matter:**
- **Consistent naming** across all resources
- **DNS-safe** (63 char limit)
- **Standard labels** (Kubernetes recommended labels spec)

**Architect Takeaway:**
Every chart should have these helpers. Copy them from the Helm starter chart.

---

### Values Design Philosophy

#### **Opinionated Defaults**

**Bad (Unopinionated):**
```yaml
replicaCount: 1  # Too low for production
resources: {}    # No limits → OOMKilled in prod
```

**Good (Opinionated):**
```yaml
replicaCount: 3  # HA by default

resources:
  limits:
    cpu: 1000m
    memory: 512Mi
  requests:
    cpu: 100m
    memory: 128Mi

autoscaling:
  enabled: false  # Opt-in for advanced users
  minReplicas: 3
  maxReplicas: 10

podDisruptionBudget:
  enabled: true
  minAvailable: 1  # Survive node drains
```

**Architect Principle:**
Default to **production-safe, not demo-safe**.

---

#### **Avoiding Values Explosion**

**Anti-Pattern:**
```yaml
deployment:
  annotations:
    annotation1: value1
    annotation2: value2
  labels:
    label1: value1
  podAnnotations:
    podAnnotation1: value1
  podLabels:
    podLabel1: value1
  containers:
    main:
      env:
        - name: ENV1
          value: val1
      ports:
        - containerPort: 8080
```

**Problem:** 50+ lines to configure one deployment.

**Better (Sensible Abstraction):**
```yaml
image:
  repository: myapp
  tag: "1.0.0"

env:  # Automatically converted to container env vars
  LOG_LEVEL: info
  DATABASE_HOST: postgres

podAnnotations:  # When you actually need them
  prometheus.io/scrape: "true"
```

**Architect Principle:**
Expose **common 80% use cases simply**. Advanced users can use `--set-string` or chart forks.

---

## 4️⃣ Templating Rules (Senior-Level)

### When to Template vs When Not To

**Template When:**
- Values change per environment (replicas, image tags, ingress hosts)
- Resources are conditional (ingress, autoscaling)
- Names/labels need consistency

**Do NOT Template:**
- Static config that never changes
- Complex business logic
- Entire Kubernetes API specs

**Anti-Pattern:**
```yaml
apiVersion: {{ .Values.apiVersion | default "apps/v1" }}
```

**Why Bad:** API versions don't change per deployment. Templating adds complexity with zero value.

**Rule of Thumb:**
If it's not in `values.yaml`, don't template it.

---

### Using Helpers for Naming, Labels, Annotations

**Anti-Pattern (Manual Labels):**
```yaml
# deployment.yaml
metadata:
  labels:
    app: myapp
    release: {{ .Release.Name }}
    chart: {{ .Chart.Name }}

# service.yaml  
metadata:
  labels:
    app: myapp  # ❌ Forgot release label — inconsistency
```

**Correct (Helper-Based):**
```yaml
# deployment.yaml
metadata:
  labels:
    {{- include "mychart.labels" . | nindent 4 }}

# service.yaml
metadata:
  labels:
    {{- include "mychart.labels" . | nindent 4 }}
```

**Architect Takeaway:**
Labels MUST be generated by helpers. Manual labels cause selector mismatches.

---

### Avoiding Logic-Heavy Templates

**Anti-Pattern:**
```yaml
{{- if and .Values.persistence.enabled (not .Values.persistence.existingClaim) }}
  {{- if eq .Values.persistence.storageClass "standard" }}
    {{- if gt (.Values.replicaCount | int) 1 }}
# ... 50 lines of nested ifs
```

**Why This Fails:**
1. Unreadable
2. Untestable
3. Error-prone
4. Not how YAML authors think

**Better:**
```yaml
{{- if .Values.persistence.enabled }}
volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      storageClassName: {{ .Values.persistence.storageClass }}
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: {{ .Values.persistence.size }}
{{- end }}
```

**Architect Principle:**
If you need complex logic, **rethink your values structure** or use chart dependencies.

---

### Fail-Fast Templates

**Required (Fail on Missing Values):**
```yaml
image: {{ required "image.repository is required" .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}
```

**Default (Safe Fallback):**
```yaml
replicas: {{ .Values.replicaCount | default 3 }}
```

**Quote (Prevent Type Coercion):**
```yaml
env:
  - name: PORT
    value: {{ .Values.port | quote }}  # "8080", not 8080
```

**Architect Takeaway:**
Use `required` for values that MUST be set. Use `quote` for all env var values.

---

### Common Templating Anti-Patterns

#### **Anti-Pattern 1: Over-Templating**
```yaml
# ❌ Bad
protocol: {{ .Values.service.protocol | default "TCP" }}
```
TCP is the protocol 99.9% of the time. Don't template it.

#### **Anti-Pattern 2: Logic in Templates**
```yaml
# ❌ Bad
{{- if eq .Values.environment "prod" }}
replicas: 5
{{- else }}
replicas: 1
{{- end }}
```
Put this in values files, not templates.

#### **Anti-Pattern 3: String Concatenation Hell**
```yaml
# ❌ Bad
- name: DATABASE_URL
  value: "postgresql://{{ .Values.db.user }}:{{ .Values.db.password }}@{{ .Values.db.host }}:{{ .Values.db.port }}/{{ .Values.db.name }}"
```
Use a ConfigMap and construct the URL in the app, not Helm.

---

## 5️⃣ Kubernetes Resources Best Practices

### Deployment vs StatefulSet vs DaemonSet

#### **Deployment**

**Use When:**
- Stateless workload
- Any pod can serve any request
- Need rolling updates
- Scale up/down freely

**Helm Considerations:**
```yaml
# values.yaml
replicaCount: 3

strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0  # Zero-downtime deploys
```

**Architect Insight:**
`maxUnavailable: 0` + readinessProbe = zero-downtime. Always use this in production.

---

#### **StatefulSet**

**Use When:**
- Need stable pod identity (pod-0, pod-1)
- Need stable storage (each pod gets own PVC)
- Ordered startup/shutdown matters

**Helm Considerations:**
```yaml
# Enable conditionally
statefulSet:
  enabled: false  # Default to Deployment

persistence:
  enabled: true
  size: 10Gi
  storageClass: fast-ssd
```

**Architect Warning:**
StatefulSets are **operationally expensive**:
- Scaling down doesn't delete PVCs (orphaned storage)
- Pod rescheduling is slower (wait for PVC reattach)
- Upgrades are serial, not parallel

Only use when you **truly need** stable identity.

---

#### **DaemonSet**

**Use When:**
- Exactly one pod per node
- Node-level services (logging, monitoring, networking)

**Examples:**
- Fluentd (log collector)
- Node exporter (metrics)
- Calico/Cilium (CNI)

**Helm Considerations:**
```yaml
# Usually NOT in app charts
# DaemonSets are infrastructure, not apps
```

**Architect Takeaway:**
If you're considering a DaemonSet for your app, **you're probably wrong**. Use a Deployment with node affinity instead.

---

### Service Types

#### **ClusterIP (Default)**

**Use When:**
- Internal service-to-service communication
- 95% of services

```yaml
service:
  type: ClusterIP
  port: 80
  targetPort: 8080
```

**Architect Principle:**
Default to ClusterIP. Never expose a Service externally unless required.

---

#### **NodePort**

**Use When:**
- Debugging (rarely)
- No LoadBalancer available (bare metal, dev)

**Anti-Pattern in Production:**
```yaml
service:
  type: NodePort  # ❌ Exposes random high port on every node
```

**Why Bad:**
- Wastes ports (30000-32767 range)
- No load balancing
- Firewall nightmare

**Architect Takeaway:**
NodePort is a **debug tool**, not a production pattern.

---

#### **LoadBalancer**

**Use When:**
- External traffic needs to reach your service
- Cloud provider supplies LoadBalancers (AWS ELB, GCP LB)

```yaml
service:
  type: LoadBalancer
  port: 80
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: nlb
```

**Cost Warning:**
Each LoadBalancer service = one cloud load balancer ($$$). Use Ingress for multiple services.

---

### Ingress / Gateway API

**Ingress (Current Standard):**
```yaml
ingress:
  enabled: true
  className: nginx  # Or traefik, istio, etc.
  hosts:
    - host: myapp.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: myapp-tls
      hosts:
        - myapp.example.com
```

**Helm Best Practice:**
```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "mychart.fullname" . }}
  annotations:
    {{- toYaml .Values.ingress.annotations | nindent 4 }}
spec:
  ingressClassName: {{ .Values.ingress.className }}
  rules:
  {{- range .Values.ingress.hosts }}
    - host: {{ .host | quote }}
      http:
        paths:
        {{- range .paths }}
          - path: {{ .path }}
            pathType: {{ .pathType }}
            backend:
              service:
                name: {{ include "mychart.fullname" $ }}
                port:
                  number: {{ $.Values.service.port }}
        {{- end }}
  {{- end }}
  {{- if .Values.ingress.tls }}
  tls:
    {{- toYaml .Values.ingress.tls | nindent 4 }}
  {{- end }}
{{- end }}
```

**Architect Takeaway:**
Ingress consolidates external access. One LoadBalancer → many services.

---

### ConfigMap vs Secret

**ConfigMap:**
- Non-sensitive config
- Mounted as files or env vars
- Example: app config, feature flags

**Secret:**
- Sensitive data (base64-encoded, not encrypted by default)
- Passwords, API keys, TLS certs
- **Must enable encryption-at-rest in etcd**

**Helm Pattern:**
```yaml
# values.yaml
config:
  logLevel: info
  featureX: enabled

secrets:
  apiKey: ""  # User must provide via --set or external secret

# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "mychart.fullname" . }}
data:
  {{- toYaml .Values.config | nindent 2 }}

# secret.yaml (only if not using External Secrets)
{{- if .Values.secrets.apiKey }}
apiVersion: v1
kind: Secret
metadata:
  name: {{ include "mychart.fullname" . }}
stringData:
  apiKey: {{ .Values.secrets.apiKey }}
{{- end }}
```

**Architect Warning:**
Never commit secrets to `values.yaml`. Use:
1. Sealed Secrets
2. External Secrets Operator
3. Vault
4. `--set-file` or separate secrets repo

---

### Job vs CronJob

**Job (One-Time Task):**
```yaml
jobs:
  migration:
    enabled: false
    command: ["python", "migrate.py"]
```

**CronJob (Scheduled Task):**
```yaml
cronJobs:
  backup:
    enabled: false
    schedule: "0 2 * * *"  # 2 AM daily
    command: ["backup.sh"]
```

**Helm Hook Alternative:**
```yaml
# templates/migration-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "mychart.fullname" . }}-migration
  annotations:
    "helm.sh/hook": pre-upgrade
    "helm.sh/hook-weight": "0"
    "helm.sh/hook-delete-policy": before-hook-creation
```

**Architect Decision:**
- **Hooks** for install/upgrade tasks (migrations)
- **Jobs** for one-off tasks
- **CronJobs** for recurring tasks

---

### HorizontalPodAutoscaler

**Production Pattern:**
```yaml
autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
  targetMemoryUtilizationPercentage: 80
```

**Helm Template:**
```yaml
{{- if .Values.autoscaling.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ include "mychart.fullname" . }}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ include "mychart.fullname" . }}
  minReplicas: {{ .Values.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.autoscaling.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.autoscaling.targetCPUUtilizationPercentage }}
{{- end }}
```

**Critical Mistake:**
```yaml
# ❌ Bad
replicaCount: 3
autoscaling:
  enabled: true
```

When HPA is enabled, **remove `replicas` from Deployment**. Otherwise HPA and Deployment fight.

**Correct:**
```yaml
{{- if not .Values.autoscaling.enabled }}
replicas: {{ .Values.replicaCount }}
{{- end }}
```

---

### PodDisruptionBudget

**Why It Matters:**
Prevents cluster operations (node drains, upgrades) from taking down your entire app.

**Production Pattern:**
```yaml
podDisruptionBudget:
  enabled: true
  minAvailable: 1  # At least 1 pod survives drain
```

**Helm Template:**
```yaml
{{- if .Values.podDisruptionBudget.enabled }}
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: {{ include "mychart.fullname" . }}
spec:
  minAvailable: {{ .Values.podDisruptionBudget.minAvailable }}
  selector:
    matchLabels:
      {{- include "mychart.selectorLabels" . | nindent 6 }}
{{- end }}
```

**Architect Takeaway:**
Every production Deployment with >1 replica should have a PDB.

---

## 6️⃣ Configuration & Secrets Strategy

### Externalized Configuration

**Twelve-Factor Principle:**
Config varies per environment; code doesn't.

**Kubernetes Implementation:**
```yaml
# ConfigMap for non-sensitive config
env:
  - name: LOG_LEVEL
    valueFrom:
      configMapKeyRef:
        name: myapp-config
        key: logLevel

# Secret for sensitive config
  - name: API_KEY
    valueFrom:
      secretKeyRef:
        name: myapp-secrets
        key: apiKey
```

**Helm Pattern:**
```yaml
# values.yaml
env:
  LOG_LEVEL: info
  DATABASE_HOST: postgres

# deployment.yaml
env:
{{- range $key, $value := .Values.env }}
  - name: {{ $key }}
    value: {{ $value | quote }}
{{- end }}
```

---

### Immutable vs Mutable Config

**Mutable (Default):**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: myapp-config
data:
  config.yaml: |
    key: value
```

Pods see updated config without restart (if mounted as volume).

**Immutable (Recommended for Production):**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: myapp-config-{{ .Values.configHash }}
immutable: true
data:
  config.yaml: |
    key: value
```

**Why Immutable:**
- Forces pod restart on config change
- Prevents config drift
- Enables rollback (old pods use old ConfigMap)

**Helm Pattern:**
```yaml
{{- $configHash := .Values.config | toYaml | sha256sum | trunc 8 }}
metadata:
  name: {{ include "mychart.fullname" . }}-config-{{ $configHash }}

# In deployment, reference by hash
envFrom:
  - configMapRef:
      name: {{ include "mychart.fullname" . }}-config-{{ $configHash }}
```

**Architect Takeaway:**
Immutable ConfigMaps + rolling restart = safe config updates.

---

### Secrets Management Strategies

**❌ Don't: Secrets in values.yaml**
```yaml
# values.yaml
database:
  password: "mysecretpassword123"  # Committed to git
```

**✅ Option 1: External Secrets Operator**
```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: myapp-secrets
spec:
  secretStoreRef:
    name: vault-backend
  target:
    name: myapp-secrets
  data:
    - secretKey: apiKey
      remoteRef:
        key: myapp/apiKey
```

**✅ Option 2: Sealed Secrets**
```yaml
# Generate sealed secret (encrypted)
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: myapp-secrets
spec:
  encryptedData:
    apiKey: AgB8... # Encrypted, safe to commit
```

**✅ Option 3: Helm Values from External Source**
```bash
# CI/CD fetches secrets at deploy time
helm upgrade myapp ./mychart \
  --set-file secrets.apiKey=<(vault kv get -field=value secret/apiKey)
```

**Architect Decision Matrix:**

| Solution | Best For | Pros | Cons |
|----------|----------|------|------|
| External Secrets | Multi-cluster | Centralized, audited | Complexity |
| Sealed Secrets | GitOps | Git-native | One secret store per cluster |
| CI/CD injection | Simple setups | No extra operators | Secrets in CI logs |

---

### What Should NEVER Go Into values.yaml

**Never:**
1. **Secrets** (passwords, API keys)
2. **Environment-specific values** (prod DB URLs)
3. **Organizational knowledge** (team names, Slack channels)
4. **Runtime state** (current replicas during HPA)

**Always:**
1. **Sensible defaults**
2. **Common tunables** (resource limits, replica count)
3. **Feature flags** (ingress.enabled)

---

## 7️⃣ Environment Strategy

### One Chart, Many Environments

**Anti-Pattern (Chart Per Environment):**
```
myapp-dev/
myapp-staging/
myapp-prod/
```

**Why This Fails:**
- Drift between environments
- No way to test prod chart in staging
- Duplicate maintenance

**Correct Pattern:**
```
mychart/               # Single chart
environments/
  dev/values.yaml
  staging/values.yaml
  prod/values.yaml
```

**Deploy:**
```bash
helm upgrade myapp ./mychart -f environments/prod/values.yaml
```

---

### Values Layering Strategy

**Precedence (low to high):**
```
1. Chart values.yaml (defaults)
2. Parent chart values
3. -f values-prod.yaml
4. --set key=value
```

**Prod Pattern:**
```bash
helm upgrade myapp ./mychart \
  -f mychart/values.yaml \           # Base defaults
  -f environments/prod/common.yaml \  # Prod-wide config
  -f environments/prod/myapp.yaml \   # App-specific prod
  --set image.tag=$CI_COMMIT_SHA      # CI override
```

**Architect Principle:**
Layer from general to specific. Never skip the base values.yaml.

---

### Avoiding Chart Forks

**Scenario:**
"We need a special snowflake Deployment for team X."

**Wrong Solution:**
Fork the chart → `myapp-teamx/`

**Right Solutions:**

**1. Values-Based Customization:**
```yaml
# values.yaml
deployment:
  extraVolumes: []
  extraVolumeMounts: []
  extraEnv: []

# team-x values
deployment:
  extraEnv:
    - name: SPECIAL_FLAG
      value: "true"
```

**2. Subchart Overrides:**
```yaml
# Chart.yaml
dependencies:
  - name: myapp
    version: 1.2.3
    repository: "oci://registry.example.com/charts"

# values.yaml
myapp:
  replicaCount: 5  # Override subchart
```

**3. Post-Render Hooks (Advanced):**
```bash
helm upgrade myapp ./mychart --post-renderer ./kustomize-patch.sh
```

**Architect Takeaway:**
Forks create parallel maintenance nightmares. Exhaust customization options first.

---

### Handling Environment-Specific Resources

**Problem:**
Dev needs a debug sidecar. Prod needs a ServiceMonitor.

**Solution (Conditional Resources):**
```yaml
# values-dev.yaml
debug:
  enabled: true

# values-prod.yaml
monitoring:
  enabled: true

# templates/debug-sidecar.yaml
{{- if .Values.debug.enabled }}
# ... sidecar container
{{- end }}

# templates/servicemonitor.yaml
{{- if .Values.monitoring.enabled }}
# ... Prometheus ServiceMonitor
{{- end }}
```

**Architect Principle:**
Conditional resources are fine. Conditional logic inside resources is not.

---

## 8️⃣ CI/CD & GitOps Integration

### Helm in CI Pipelines

**Traditional Push-Based:**
```yaml
# .gitlab-ci.yml
deploy:
  stage: deploy
  script:
    - helm upgrade --install myapp ./chart \
        --namespace production \
        --create-namespace \
        --wait --timeout 5m \
        --set image.tag=$CI_COMMIT_SHA \
        -f environments/prod/values.yaml
```

**Problems:**
- CI needs cluster credentials (security risk)
- No audit trail of what's deployed
- Hard to rollback (no git history)

---

### Helm + GitOps (ArgoCD / Flux)

**Why GitOps Is Superior:**

1. **Declarative** — Git is source of truth
2. **Auditable** — Every change is a commit
3. **Self-Healing** — Reconciliation loop detects drift
4. **RBAC** — No CI credentials needed

**ArgoCD Application:**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/charts
    targetRevision: HEAD
    path: mychart
    helm:
      valueFiles:
        - ../../environments/prod/values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

**Promotion Strategy:**
```
dev branch → dev cluster
staging branch → staging cluster
main branch → prod cluster
```

**Architect Takeaway:**
GitOps is the **only production-grade deployment pattern**. Push-based CI is legacy.

---

### Release Promotion Strategies

**Image Promotion:**
```yaml
# dev
image:
  tag: "main-abc123"

# staging (promote after tests pass)
image:
  tag: "main-abc123"  # Same image, different env

# prod (promote after staging bake time)
image:
  tag: "main-abc123"
```

**Chart Promotion:**
```yaml
# Chart.yaml
version: 1.2.3

# Dev uses 1.2.3-rc1
# Staging uses 1.2.3-rc1 (after tests)
# Prod uses 1.2.3 (release version)
```

**Architect Pattern:**
1. Build image once, tag immutably (SHA or semantic version)
2. Promote same image through environments
3. Change only values, not charts (unless chart needs upgrade)

---

### Rollback & Disaster Recovery

**Helm Native:**
```bash
# View history
helm history myapp -n production

# Rollback to previous
helm rollback myapp -n production

# Rollback to specific revision
helm rollback myapp 5 -n production
```

**GitOps Rollback:**
```bash
# Revert the git commit
git revert HEAD
git push

# ArgoCD auto-syncs to previous state
```

**Architect Advantage of GitOps:**
Rollback is a `git revert`, not a `helm rollback` command. More auditable, no cluster access needed.

---

## 9️⃣ Observability & Operations

### Health Checks

**Liveness Probe:**
"Is the process alive? If not, restart it."

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 3  # 3 failures = restart
```

**Readiness Probe:**
"Is the process ready to serve traffic? If not, remove from Service endpoints."

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
  timeoutSeconds: 3
  failureThreshold: 3
```

**Startup Probe (Slow-Starting Apps):**
```yaml
startupProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 0
  periodSeconds: 10
  failureThreshold: 30  # 5 minutes to start
```

**Architect Decision Matrix:**

| Probe | Purpose | Failure Action |
|-------|---------|----------------|
| Liveness | Detect deadlock | Restart pod |
| Readiness | Detect overload | Remove from Service |
| Startup | Handle slow boot | Delay liveness |

**Critical Mistake:**
```yaml
# ❌ Bad: Liveness checks database
livenessProbe:
  exec:
    command: ["check-db-connection.sh"]
```

**Why Bad:** If DB is down, Kubernetes restarts all pods → cascading failure.

**Rule:** Liveness checks **only the process health**, not dependencies.

---

### Metrics & ServiceMonitor

**Prometheus Pattern:**
```yaml
# values.yaml
metrics:
  enabled: true
  port: 9090
  path: /metrics

# templates/servicemonitor.yaml
{{- if .Values.metrics.enabled }}
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: {{ include "mychart.fullname" . }}
  labels:
    {{- include "mychart.labels" . | nindent 4 }}
spec:
  selector:
    matchLabels:
      {{- include "mychart.selectorLabels" . | nindent 6 }}
  endpoints:
    - port: metrics
      path: {{ .Values.metrics.path }}
      interval: 30s
{{- end }}
```

**Architect Principle:**
Every production chart should have optional ServiceMonitor support.

---

### Logging Expectations

**Container Logs:**
Kubernetes automatically collects `stdout`/`stderr` from containers.

**Application Responsibility:**
- Log to `stdout` (not files)
- Structured logs (JSON preferred)
- Correlation IDs for tracing

**Helm Chart Responsibility:**
```yaml
env:
  - name: LOG_FORMAT
    value: {{ .Values.logging.format | default "json" | quote }}
  - name: LOG_LEVEL
    value: {{ .Values.logging.level | default "info" | quote }}
```

**Architect Takeaway:**
Charts configure logging behavior via env vars, not volumes/sidecars.

---

### Graceful Shutdown

**Why It Matters:**
During rolling updates, pods receive SIGTERM → 30s grace period → SIGKILL.

**Application Must:**
1. Trap SIGTERM
2. Stop accepting new requests
3. Finish in-flight requests
4. Exit cleanly

**Helm Configuration:**
```yaml
spec:
  terminationGracePeriodSeconds: 60  # Allow 60s for cleanup

lifecycle:
  preStop:
    exec:
      command: ["/bin/sh", "-c", "sleep 5"]  # Brief delay for endpoint removal
```

**Why `preStop` Sleep:**
Kubernetes endpoint removal is async. 5s sleep ensures Service has removed pod IP before shutdown.

---

## 🔟 Security Best Practices

### Pod Security Context

**Required for Production:**
```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  fsGroup: 1000
  seccompProfile:
    type: RuntimeDefault

containers:
  - name: app
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop:
          - ALL
```

**Helm Values:**
```yaml
podSecurityContext:
  runAsNonRoot: true
  runAsUser: 1000
  fsGroup: 1000
  seccompProfile:
    type: RuntimeDefault

containerSecurityContext:
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop:
      - ALL
```

**Architect Enforcement:**
Use **Pod Security Standards** (PSS) to enforce these at the namespace level.

---

### RBAC Design

**Principle of Least Privilege:**
```yaml
# ❌ Bad: App uses default ServiceAccount (no permissions defined)

# ✅ Good: App has minimal custom ServiceAccount
apiVersion: v1
kind: ServiceAccount
metadata:
  name: {{ include "mychart.fullname" . }}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: {{ include "mychart.fullname" . }}
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: {{ include "mychart.fullname" . }}
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: {{ include "mychart.fullname" . }}
subjects:
  - kind: ServiceAccount
    name: {{ include "mychart.fullname" . }}
```

**When to Create RBAC in Charts:**
- App needs to read/write Kubernetes resources (operators, controllers)

**When NOT to:**
- Standard stateless apps (use namespace default, scoped by admin)

---

### Image Security & Supply Chain

**Image Reference Best Practices:**
```yaml
# ❌ Bad
image: myapp:latest

# ✅ Good
image: myregistry.com/myapp:1.2.3-abc123  # Immutable tag

# ✅ Better
image: myregistry.com/myapp@sha256:abc...  # Digest pinning
```

**Helm Values:**
```yaml
image:
  repository: myregistry.com/myapp
  tag: "1.2.3"
  pullPolicy: IfNotPresent
  digest: ""  # Optional: sha256:abc...

# In template
image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}{{ if .Values.image.digest }}@{{ .Values.image.digest }}{{ end }}"
```

**Supply Chain Security:**
1. **Scan images** in CI (Trivy, Snyk)
2. **Sign images** (Sigstore/Cosign)
3. **Enforce signatures** in cluster (Kyverno, OPA)

---

### Network Policies

**Default Deny:**
```yaml
# templates/networkpolicy.yaml
{{- if .Values.networkPolicy.enabled }}
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ include "mychart.fullname" . }}
spec:
  podSelector:
    matchLabels:
      {{- include "mychart.selectorLabels" . | nindent 6 }}
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: postgres
      ports:
        - protocol: TCP
          port: 5432
{{- end }}
```

**Architect Principle:**
NetworkPolicy should be **opt-in** via values, not default-enabled (breaks zero-config deployments).

---

## 1️⃣1️⃣ Upgrade, Rollback & Compatibility

### Chart Versioning Strategy

**SemVer for Charts:**
```
MAJOR.MINOR.PATCH

1.0.0 → Initial release
1.0.1 → Bug fix (template typo)
1.1.0 → New feature (add ServiceMonitor support)
2.0.0 → Breaking change (rename values keys)
```

**When to Bump:**
- **PATCH**: Bug fixes, no behavior change
- **MINOR**: New optional features, backward compatible
- **MAJOR**: Breaking changes (value renames, removed resources)

---

### App Version vs Chart Version

**Chart.yaml:**
```yaml
version: 1.2.3         # Chart logic version
appVersion: "2.5.1"    # Application version
```

**Why Separate:**
- Chart v1.2.3 might support app v2.4.0–2.6.0
- Chart updates (HPA tuning) don't require app rebuild
- App updates don't require chart redesign

**Helm Template:**
```yaml
image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
```

If user doesn't set `image.tag`, defaults to `Chart.AppVersion`.

---

### Backward Compatibility Rules

**Golden Rules:**

1. **Never remove values** (deprecate instead)
2. **Never rename values** (support both old + new)
3. **Always provide defaults** (new values must work without user action)

**Deprecation Pattern:**
```yaml
# templates/_helpers.tpl
{{- define "mychart.servicePort" -}}
{{- if .Values.service.port -}}
{{- .Values.service.port }}
{{- else if .Values.servicePort -}}
{{- /* Deprecated: Use service.port instead */ -}}
{{- .Values.servicePort }}
{{- else -}}
80
{{- end -}}
{{- end -}}
```

**Architect Communication:**
```yaml
# NOTES.txt
{{- if .Values.servicePort }}
WARNING: .Values.servicePort is deprecated. Use .Values.service.port instead.
{{- end }}
```

---

### Safe Upgrade Patterns

**Pre-Upgrade Checklist:**
```bash
# 1. Test locally
helm template myapp ./mychart -f prod-values.yaml | kubectl apply --dry-run=client -f -

# 2. Run lint
helm lint ./mychart -f prod-values.yaml

# 3. Diff before apply
helm diff upgrade myapp ./mychart -f prod-values.yaml

# 4. Upgrade with wait
helm upgrade myapp ./mychart \
  -f prod-values.yaml \
  --wait --timeout 10m \
  --atomic  # Auto-rollback on failure
```

**`--atomic` Flag:**
If upgrade fails, Helm automatically rolls back. Production-critical.

---

## 1️⃣2️⃣ Common Helm + Kubernetes Anti-Patterns

### 1. Over-Templating Everything

**Anti-Pattern:**
```yaml
apiVersion: {{ .Values.deployment.apiVersion | default "apps/v1" }}
kind: {{ .Values.deployment.kind | default "Deployment" }}
```

**Why Bad:**
These never change. Templating adds zero value and reduces readability.

**Production Impact:**
Longer reviews, harder debugging, confusion for new team members.

---

### 2. Putting Logic in Templates

**Anti-Pattern:**
```yaml
{{- if eq .Values.environment "production" }}
replicas: 5
{{- else if eq .Values.environment "staging" }}
replicas: 2
{{- else }}
replicas: 1
{{- end }}
```

**Why Bad:**
1. Chart knows about environments (breaks abstraction)
2. Logic is untestable
3. Adding new envs requires chart changes

**Correct:**
```yaml
# prod-values.yaml
replicaCount: 5

# staging-values.yaml
replicaCount: 2
```

---

### 3. Using `:latest` Tags

**Anti-Pattern:**
```yaml
image:
  tag: latest
```

**Production Failures:**
1. **Non-reproducible deployments** (latest changes underneath you)
2. **Rollback impossible** (what was "latest" yesterday?)
3. **ImagePullPolicy=Always** kills registry during outage

**Correct:**
```yaml
image:
  tag: "1.2.3"  # Semantic version
  # OR
  tag: "main-abc123"  # Git SHA
```

---

### 4. Helm as a Runtime Config System

**Anti-Pattern:**
```bash
# Operations team updates config via helm upgrade
helm upgrade myapp ./mychart --reuse-values --set config.newFlag=true
```

**Why Bad:**
1. Config changes hidden in Helm history, not Git
2. `--reuse-values` loses overrides over time
3. Drift between environments

**Correct:**
```bash
# Update Git
echo "newFlag: true" >> environments/prod/values.yaml
git commit -m "Enable newFlag in prod"
git push

# GitOps auto-applies
# OR manual helm upgrade with full values
helm upgrade myapp ./mychart -f environments/prod/values.yaml
```

---

### 5. Environment-Specific Chart Forks

**Anti-Pattern:**
```
charts/
  myapp-dev/
  myapp-staging/
  myapp-prod/
```

**Production Disaster:**
Critical bugfix goes into `myapp-prod`, forgotten in `myapp-dev`. Dev deploys broken version to staging → prod.

**Correct:**
```
charts/
  myapp/  # One chart

environments/
  dev/values.yaml
  staging/values.yaml
  prod/values.yaml
```

---

## 1️⃣3️⃣ Verification & Validation

### helm lint

**What It Checks:**
- Chart.yaml validity
- Required files exist
- Template syntax errors

**Usage:**
```bash
helm lint ./mychart -f prod-values.yaml
```

**Architect CI Integration:**
```yaml
# .gitlab-ci.yml
lint:
  script:
    - helm lint charts/*
```

---

### helm template

**Purpose:**
Render templates locally without cluster access.

**Usage:**
```bash
# Render and inspect
helm template myapp ./mychart -f prod-values.yaml > output.yaml

# Validate Kubernetes syntax
helm template myapp ./mychart -f prod-values.yaml | kubectl apply --dry-run=server -f -
```

**Architect Tip:**
Always run `helm template` before `helm upgrade` in CI.

---

### Dry-Runs

**Client-Side (Fast, Basic):**
```bash
helm upgrade myapp ./mychart --dry-run --debug
```

**Server-Side (Accurate, Validates Against API):**
```bash
helm upgrade myapp ./mychart --dry-run=server
```

**Difference:**
- Client-side: Checks template syntax
- Server-side: Validates against Kubernetes API (catches wrong apiVersions, invalid fields)

---

### kube-score / kube-linter

**kube-score:**
```bash
helm template myapp ./mychart | kube-score score -

# Checks:
# - Missing resource limits
# - No readiness probes
# - Privileged containers
# - Latest tags
```

**kube-linter:**
```bash
helm template myapp ./mychart | kube-linter lint -

# Checks:
# - Security contexts
# - Deprecated APIs
# - Anti-patterns
```

**Architect CI Gate:**
```yaml
validate:
  script:
    - helm template mychart | kube-score score - --output-format ci
    - helm template mychart | kube-linter lint -
```

---

### Runtime Validation

**Helm Test:**
```yaml
# templates/tests/test-connection.yaml
apiVersion: v1
kind: Pod
metadata:
  name: "{{ include "mychart.fullname" . }}-test-connection"
  annotations:
    "helm.sh/hook": test
spec:
  containers:
    - name: wget
      image: busybox
      command: ['wget']
      args: ['{{ include "mychart.fullname" . }}:{{ .Values.service.port }}']
  restartPolicy: Never
```

**Run Tests:**
```bash
helm test myapp -n production
```

**Architect Practice:**
Every chart should have a test that validates basic connectivity.

---

## 1️⃣4️⃣ Architect Decision Framework

### Reviewing Helm Charts in PRs

**Checklist:**

**1. Values Design:**
- [ ] Sensible defaults (works out-of-box)
- [ ] No secrets in values.yaml
- [ ] No environment-specific values in chart

**2. Templates:**
- [ ] Uses helpers for labels/names
- [ ] Minimal logic (no if/else chains)
- [ ] Resources are conditional (ingress, HPA optional)

**3. Security:**
- [ ] Non-root user
- [ ] Read-only root filesystem
- [ ] No privileged containers
- [ ] Resource limits defined

**4. Operability:**
- [ ] Liveness/readiness probes
- [ ] PodDisruptionBudget for HA workloads
- [ ] Graceful shutdown configured

**5. Compatibility:**
- [ ] Backward-compatible (no value renames)
- [ ] Chart version bumped correctly (SemVer)
- [ ] Deprecation warnings for old values

---

### Deciding Chart Boundaries

**One Chart Per:**
- Logical application unit
- Independently deployable service

**Anti-Pattern:**
```yaml
# mega-chart/
# Contains: frontend, backend, database, redis, monitoring
```

**Why Bad:**
- Can't deploy components independently
- Blast radius of changes is huge
- Version coupling (DB change forces frontend redeploy)

**Correct:**
```yaml
frontend-chart/
backend-chart/
postgres-chart/  # Or use upstream chart
redis-chart/     # Or use upstream chart
```

**Umbrella Chart (Optional):**
```yaml
# myapp-platform/Chart.yaml
dependencies:
  - name: frontend
    version: 1.0.0
  - name: backend
    version: 2.3.1
  - name: postgresql
    version: 12.1.2
    repository: https://charts.bitnami.com/bitnami
```

---

### Designing for Multi-Team Usage

**Platform Team Responsibility:**
Create **base charts** with best practices baked in.

**Example:**
```yaml
# platform-service/  (base chart)
# - Pre-configured probes
# - Security contexts
# - ServiceMonitor support
# - NetworkPolicy templates
```

**App Teams:**
```yaml
# Chart.yaml
dependencies:
  - name: platform-service
    version: 1.0.0
    repository: "oci://platform-registry.com/charts"

# values.yaml (overrides)
platform-service:
  image:
    repository: myteam/myapp
    tag: "1.0.0"
  env:
    DATABASE_HOST: postgres
```

**Architect Advantage:**
- Platform team enforces standards
- App teams focus on app-specific config
- Security/observability consistent across org

---

### Balancing Flexibility vs Standardization

**The Spectrum:**

**Too Rigid:**
```yaml
# Chart only supports one exact use case
# No customization allowed
```
**Problem:** Teams fork chart to add features.

**Too Flexible:**
```yaml
# Chart exposes 200+ values
# Every Kubernetes field is templated
```
**Problem:** Overwhelming, inconsistent usage, maintenance nightmare.

**The Balance:**

**80/20 Rule:**
- Support 80% of use cases with **simple values**
- Support 20% edge cases with **extraVolumes, extraEnv, etc.**

**Example:**
```yaml
# Simple 80%
persistence:
  enabled: true
  size: 10Gi

# Advanced 20%
extraVolumes:
  - name: custom-volume
    hostPath:
      path: /data

extraVolumeMounts:
  - name: custom-volume
    mountPath: /mnt/data
```

---

## Architect Final Takeaways

### 1. **Kubernetes Is Declarative**
You declare desired state. Controllers reconcile reality. Design Helm charts as state declarations, not procedural scripts.

### 2. **Helm Is a Packaging Tool**
It renders YAML and tracks releases. It is NOT a deployment orchestrator, config management system, or runtime controller.

### 3. **Values Are an API**
Treat `values.yaml` like a public API. Breaking changes require major version bumps. Backward compatibility is sacred.

### 4. **Defaults Matter**
Your chart should work out-of-box for 80% of use cases. Production-safe defaults (resource limits, replicas, probes) are non-negotiable.

### 5. **Templates Are Code**
Apply software engineering principles: DRY (helpers), testability (no logic), readability (minimal templating).

### 6. **Security Is a Design Decision**
Non-root users, read-only filesystems, RBAC, NetworkPolicies — these must be designed into charts from day one, not bolted on later.

### 7. **GitOps Is the Only Production Pattern**
Push-based CI deployments are legacy. Git as source of truth + reconciliation loops = auditability, rollback, security.

### 8. **Operability Beats Features**
A chart with health checks, metrics, graceful shutdown, and PDBs is better than one with 50 customization options.

### 9. **One Chart, Many Environments**
Environment-specific values live in separate files, not chart forks. The chart is environment-agnostic.

### 10. **Measure Twice, Cut Once**
`helm lint`, `helm template`, dry-runs, kube-score — verification before deployment is cheap. Production incidents are expensive.

---

## Your Next Steps

1. **Clone the official Helm starter chart:**
   ```bash
   helm create mychart
   ```
   Study its structure. It embodies best practices.

2. **Review the Bitnami charts:**
   https://github.com/bitnami/charts
   Production-grade examples of every pattern I've described.

3. **Set up kube-score in CI:**
   Enforce resource limits, probes, security contexts automatically.

4. **Adopt GitOps:**
   Install ArgoCD or Flux. Experience declarative, auditable deployments.

5. **Write a "base chart" for your org:**
   Codify your platform's standards. App teams inherit best practices.

---

You now understand Kubernetes + Helm as a **Principal Engineer**. You know:
- **What** to do (best practices)
- **Why** to do it (platform internals)
- **How** to enforce it (verification, CI, GitOps)
- **What NOT to do** (anti-patterns, production failures)

Go build reliable, scalable, maintainable platforms.



