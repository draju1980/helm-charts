# Datadog Integration Guide

This document explains how to use the generic chart's Datadog monitoring support in conjunction with the gitops-cluster-services cluster setup.

## Architecture Overview

The Datadog integration is split into two parts:

### 1. Cluster-Level Setup (gitops-cluster-services)
Deployed once per cluster via `gitops-cluster-services/releases/datadog.yaml.gotmpl`:
- **Datadog Operator**: Manages the lifecycle of Datadog Agent and Cluster Agent
- **Datadog Secret**: Contains the API key for authentication
- **DatadogAgent CR**: Cluster configuration with features enabled (APM, logs, security, etc.)

### 2. Per-Application Setup (helm-charts generic chart)
Deployed per application via the generic chart with Datadog configuration:
- **Unified Service Tagging**: Labels for correlating logs, traces, and metrics
- **APM Injection**: Automatic library injection for distributed tracing
- **Datadog Pod Autoscaler**: Optional Datadog-managed workload scaling

## Prerequisites

1. **Cluster-Level Datadog Deployment**:
   ```bash
   # In gitops-cluster-services directory
   helmfile -e dev apply  # or prod, staging, etc.
   ```

2. **Verify DatadogAgent is Running**:
   ```bash
   kubectl get datadogagent -n datadog
   kubectl get pods -n datadog
   ```

3. **Verify Admission Controller is Enabled**:
   ```bash
   kubectl get mutatingwebhookconfigurations | grep datadog
   ```

## Enable Datadog for an Application

### Minimal Setup (Recommended)

Just add `datadog.enabled: true` to your helmfile values. Everything else is automatic:

```yaml
releases:
  - name: my-app
    chart: ./generic
    namespace: default
    values:
      - type: deployment
        replicaCount: 3
        
        image:
          repository: myapp
          tag: v1.0.0
        
        datadog:
          enabled: true
        # That's it! Defaults will be used for:
        # - env: from your cluster's clusterName value
        # - service: from release name (my-app)
        # - version: from image.tag (v1.0.0)
        # - apmInjectionEnabled: true (automatic)
```

This automatically:
- Adds labels for unified service tagging: `tags.datadoghq.com/env`, `/service`, `/version`
- Adds the `admission.datadoghq.com/enabled: "true"` label
- Triggers the Datadog admission controller to inject APM libraries

### Advanced: Override Defaults

```yaml
releases:
  - name: my-app
    chart: ./generic
    namespace: default
    values:
      - type: deployment
        datadog:
          enabled: true
          env: us-west-prod          # Override cluster name if needed
          service: my-custom-name    # Override service name if needed
          version: v1.0.0            # Override version if needed
```

### With Datadog Pod Autoscaler (optional)

```yaml
releases:
  - name: my-app
    chart: ./generic
    namespace: default
    values:
      - type: deployment
        replicaCount: 2
        
        image:
          repository: myapp
          tag: v1.0.0
        
        datadog:
          enabled: true
          workloadAutoscalerEnabled: true  # Enable workload autoscaling
          workloadAutoscaler:
            metric: cpu
            targetValue: "80"
        
        # Important: set resource requests for scaling to work
        resources:
          requests:
            cpu: 500m
            memory: 256Mi
```

**Important**: Do NOT enable both `autoscaling.enabled` and `datadog.workloadAutoscalerEnabled`. They are mutually exclusive.

## Configuration Reference

### `datadog.enabled` (bool)
Enable Datadog monitoring for the application.

### `datadog.env` (string)
Cluster/environment name for Datadog unified service tagging. Identifies which cluster/environment the application is running in.
- Example: `us-west-prod`, `eu-staging`, `us-east-dev`

### `datadog.service` (string)
Application service name for Datadog unified service tagging. Identifies the application.
- Defaults to release name if not specified
- Example: `my-api`, `auth-service`, `payment-processor`

### `datadog.version` (string)
Version tag for the application.
- Defaults to `image.tag` if not specified

### `datadog.apmInjectionEnabled` (bool, default: true)
Enable automatic APM library injection via Datadog's admission controller.
- When true, adds `admission.datadoghq.com/enabled: "true"` pod label
- Requires DatadogAgent with APM instrumentation enabled

### `datadog.workloadAutoscalerEnabled` (bool, default: false)
Use Datadog Pod Autoscaler for workload scaling.
- **Mutually exclusive with `autoscaling.enabled`**
- Requires `autoscaling.minReplicas` and `autoscaling.maxReplicas` to be set

### `datadog.workloadAutoscaler.metric` (string, default: "cpu")
Target metric for scaling:
- `cpu`: CPU utilization
- `memory`: Memory utilization
- Other metrics supported by Datadog Pod Autoscaler

### `datadog.workloadAutoscaler.targetValue` (string, default: "80")
Target value for the metric. Example: "80" for 80% CPU utilization.

## Verification

### Check Pod Labels

```bash
# Verify Datadog labels are on pods
kubectl get pods -L tags.datadoghq.com/env,tags.datadoghq.com/service

# Or describe a pod
kubectl describe pod <pod-name>
```

Expected output:
```yaml
labels:
  tags.datadoghq.com/env: dev
  tags.datadoghq.com/service: my-app
  tags.datadoghq.com/version: v1.0.0
  admission.datadoghq.com/enabled: "true"
```

### Check APM Injection

After deploying a pod with Datadog enabled:

```bash
# Check if APM libraries are injected
kubectl exec <pod-name> -- env | grep DD_

# You should see DD_* environment variables like:
# DD_AGENT_HOST=datadog-agent
# DD_TRACE_ENABLED=true
# DD_ENV=dev
# DD_SERVICE=my-app
# DD_VERSION=v1.0.0
```

### Check Datadog Pod Autoscaler

```bash
# List DPA resources
kubectl get datadogpodautoscalers

# Describe a DPA
kubectl describe datadogpodautoscaler <release-name>
```

## Troubleshooting

### APM Libraries Not Injected

1. Verify admission controller webhook is working:
   ```bash
   kubectl get mutatingwebhookconfigurations | grep datadog
   ```

2. Check DatadogAgent status:
   ```bash
   kubectl describe datadogagent -n datadog
   ```

3. Verify admission label on pod:
   ```bash
   kubectl get pods -o jsonpath='{.items[*].metadata.labels.admission\.datadoghq\.com/enabled}'
   ```

### Datadog Pod Autoscaler Not Scaling

1. Verify DPA exists and is ready:
   ```bash
   kubectl get datadogpodautoscalers
   kubectl describe datadogpodautoscaler <name>
   ```

2. Check metrics are available:
   ```bash
   kubectl top pods  # Verify metrics-server is working
   ```

3. Verify HPA is NOT enabled (mutually exclusive):
   ```bash
   kubectl get hpa
   ```

### No Traces in Datadog

1. Verify APM libraries are injected:
   ```bash
   kubectl exec <pod-name> -- env | grep DD_TRACE
   ```

2. Check application is sending traces:
   ```bash
   kubectl logs <pod-name> | grep -i trace
   ```

3. Verify Datadog Agent is collecting traces:
   ```bash
   kubectl logs -n datadog -l app=datadog-agent | grep -i trace
   ```

## Examples

See the `examples/` directory for complete working examples:

- **`examples/datadog-example.yaml`**: Basic Datadog monitoring with APM
- **`examples/datadog-autoscaler-example.yaml`**: Datadog Pod Autoscaler with scaling

## References

- [Datadog Operator Documentation](https://github.com/DataDog/datadog-operator)
- [Datadog APM Setup](https://docs.datadoghq.com/tracing/)
- [Unified Service Tagging](https://docs.datadoghq.com/getting_started/tagging/unified_service_tagging)
- [Datadog Pod Autoscaler](https://docs.datadoghq.com/orchestration/kubernetes_workload_autoscaling/)
