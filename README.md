# Instructions

Create a Minikube cluster locally for testing, otherwise skip to the next steps.
```
minikube start -p my-cluster --memory=16384 --cpus=8
```

## Kubernetes Operator
Add the OpenTelemetry repo to Helm
```
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update
```

Install and deploy the Kubernetes Operator with Helm
```
helm install opentelemetry-operator open-telemetry/opentelemetry-operator `
--set "manager.collectorImage.repository=ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-k8s" `
--set admissionWebhooks.certManager.enabled=false `
--set admissionWebhooks.autoGenerateCert.enabled=true
```

### Custom Resource Definition
Edit the `instrumentation.yaml` file as needed. This repo has `Python`, `Java`, and `dotnet` auto-instrumentation enabled.

```
kubectl apply -f .\instrumentation.yaml
```

### Annotate Applications
For each application you deploy, add the annotation for auto-injection.
For example, Java looks like this:
```
spec:
  template:
    metadata:
      annotations:
        instrumentation.opentelemetry.io/inject-java: "true"
```

Deploy sample applications:
```
kubectl apply -f .\app_dotnet-webapi.yaml
kubectl apply -f .\app_java-spring.yaml
kubectl apply -f .\app_python-eamusement.yaml
```

If application has already deployed, restart:
```
kubectl rollout restart deployment dotnet-webapi
kubectl rollout restart deployment java-spring
kubectl rollout restart deployment python-eamusement
```

## eBPF 
Edit `ebpf.yaml` as needed and deploy.
```
kubectl apply -f .\ebpf.yaml
```

## Cluster Metrics
Edit `k8s-daemonset.yaml` or `k8s-deployment.yaml` (or both) and deploy as needed.

```
helm install otel-collector open-telemetry/opentelemetry-collector --values k8s-daemonset.yaml
helm install otel-collector-cluster open-telemetry/opentelemetry-collector --values k8s-deployment.yaml
```