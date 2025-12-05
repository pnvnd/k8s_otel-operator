minikube start -p my-cluster --memory=16384 --cpus=8

#####################
Kubernetes Operator #
#####################
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update

helm install opentelemetry-operator open-telemetry/opentelemetry-operator `
--set "manager.collectorImage.repository=ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-k8s" `
--set admissionWebhooks.certManager.enabled=false `
--set admissionWebhooks.autoGenerateCert.enabled=true

kubectl apply -f .\instrumentation.yaml

kubectl apply -f .\app_dotnet-webapi.yaml
kubectl apply -f .\app_java-spring.yaml
kubectl apply -f .\app_python-eamusement.yaml

kubectl rollout restart deployment dotnet-webapi
kubectl rollout restart deployment java-spring
kubectl rollout restart deployment python-eamusement

########
# eBPF #
########
kubectl apply -f .\ebpf.yaml

###########
# Cluster #
###########

helm install otel-collector open-telemetry/opentelemetry-collector --values k8s-daemonset.yaml
helm install otel-collector-cluster open-telemetry/opentelemetry-collector --values k8s-deployment.yaml