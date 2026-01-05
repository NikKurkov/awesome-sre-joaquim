# 🛠️ SRE Tools - Guia Detalhado de Ferramentas

Este documento fornece uma visão detalhada das principais ferramentas open-source utilizadas em SRE.

---

## 📊 Observabilidade

### Stack Prometheus + Grafana (Recomendado)

```
┌─────────────────────────────────────────────────────────────────┐
│                        OBSERVABILIDADE                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────┐    ┌─────────────┐    ┌──────────────┐           │
│   │ Metrics │───▶│ Prometheus  │───▶│   Grafana    │           │
│   └─────────┘    └─────────────┘    │              │           │
│                                      │  Dashboards  │           │
│   ┌─────────┐    ┌─────────────┐    │              │           │
│   │  Logs   │───▶│    Loki     │───▶│              │           │
│   └─────────┘    └─────────────┘    │              │           │
│                                      │              │           │
│   ┌─────────┐    ┌─────────────┐    │              │           │
│   │ Traces  │───▶│   Jaeger    │───▶│              │           │
│   └─────────┘    └─────────────┘    └──────────────┘           │
│                                                                 │
│   ┌─────────────────────────────────────────────────┐          │
│   │              Alertmanager                        │          │
│   └─────────────────────────────────────────────────┘          │
│                         │                                       │
│                         ▼                                       │
│   ┌─────────┐    ┌─────────┐    ┌─────────┐                    │
│   │  Slack  │    │ PagerDuty│    │  Email  │                    │
│   └─────────┘    └─────────┘    └─────────┘                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Prometheus

**Descrição**: Sistema de monitoramento e alertas baseado em time series.

**Links**:
- 🔗 Site: https://prometheus.io/
- 📚 Docs: https://prometheus.io/docs/
- 💻 GitHub: https://github.com/prometheus/prometheus

**Instalação**:
```bash
# Docker
docker run -p 9090:9090 prom/prometheus

# Kubernetes (Helm)
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install prometheus prometheus-community/prometheus
```

**Exemplo de Regra de Alerta**:
```yaml
groups:
- name: sre-alerts
  rules:
  - alert: HighErrorRate
    expr: rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) > 0.01
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "High error rate detected"
      description: "Error rate is {{ $value | humanizePercentage }}"
```

---

### Grafana

**Descrição**: Plataforma de visualização e analytics.

**Links**:
- 🔗 Site: https://grafana.com/
- 📚 Docs: https://grafana.com/docs/
- 💻 GitHub: https://github.com/grafana/grafana

**Instalação**:
```bash
# Docker
docker run -p 3000:3000 grafana/grafana

# Kubernetes (Helm)
helm repo add grafana https://grafana.github.io/helm-charts
helm install grafana grafana/grafana
```

**Dashboards Recomendados**:
- [Node Exporter Full](https://grafana.com/grafana/dashboards/1860) - ID: 1860
- [Kubernetes Cluster](https://grafana.com/grafana/dashboards/6417) - ID: 6417
- [NGINX](https://grafana.com/grafana/dashboards/9614) - ID: 9614
- [PostgreSQL](https://grafana.com/grafana/dashboards/9628) - ID: 9628

---

### Loki

**Descrição**: Sistema de agregação de logs inspirado no Prometheus.

**Links**:
- 🔗 Site: https://grafana.com/oss/loki/
- 📚 Docs: https://grafana.com/docs/loki/
- 💻 GitHub: https://github.com/grafana/loki

**Instalação**:
```bash
# Docker
docker run -p 3100:3100 grafana/loki

# Kubernetes (Helm)
helm install loki grafana/loki-stack
```

**Promtail Config Exemplo**:
```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: containers
    static_configs:
      - targets:
          - localhost
        labels:
          job: containerlogs
          __path__: /var/lib/docker/containers/*/*log
```

---

### Jaeger

**Descrição**: Plataforma de distributed tracing.

**Links**:
- 🔗 Site: https://www.jaegertracing.io/
- 📚 Docs: https://www.jaegertracing.io/docs/
- 💻 GitHub: https://github.com/jaegertracing/jaeger

**Instalação**:
```bash
# Docker (all-in-one)
docker run -p 16686:16686 -p 6831:6831/udp jaegertracing/all-in-one

# Kubernetes
kubectl apply -f https://github.com/jaegertracing/jaeger-operator/releases/latest/download/jaeger-operator.yaml
```

---

## 🚨 Incident Management

### Grafana OnCall

**Descrição**: Gerenciamento de on-call e alertas open-source.

**Links**:
- 🔗 Site: https://grafana.com/oss/oncall/
- 💻 GitHub: https://github.com/grafana/oncall

**Instalação**:
```bash
# Docker Compose
git clone https://github.com/grafana/oncall.git
cd oncall
docker-compose up -d
```

---

### Netflix Dispatch

**Descrição**: Plataforma de gerenciamento de incidentes.

**Links**:
- 💻 GitHub: https://github.com/Netflix/dispatch
- 📚 Docs: https://hawkins.gitbook.io/dispatch/

**Instalação**:
```bash
# Docker
git clone https://github.com/Netflix/dispatch.git
cd dispatch
docker-compose up -d
```

---

## 🔥 Chaos Engineering

### Litmus

**Descrição**: Framework de Chaos Engineering para Kubernetes.

**Links**:
- 🔗 Site: https://litmuschaos.io/
- 💻 GitHub: https://github.com/litmuschaos/litmus
- 📚 Hub: https://hub.litmuschaos.io/

**Instalação**:
```bash
# Kubernetes
kubectl apply -f https://litmuschaos.github.io/litmus/litmus-operator-v2.14.0.yaml

# Experimento exemplo
kubectl apply -f https://hub.litmuschaos.io/api/chaos/2.14.0?file=charts/generic/pod-delete/experiment.yaml
```

**Experimento Exemplo**:
```yaml
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: nginx-chaos
  namespace: default
spec:
  appinfo:
    appns: 'default'
    applabel: 'app=nginx'
    appkind: 'deployment'
  chaosServiceAccount: litmus-admin
  experiments:
    - name: pod-delete
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: '30'
            - name: CHAOS_INTERVAL
              value: '10'
            - name: FORCE
              value: 'false'
```

---

### Chaos Mesh

**Descrição**: Plataforma de Chaos Engineering para Kubernetes.

**Links**:
- 🔗 Site: https://chaos-mesh.org/
- 💻 GitHub: https://github.com/chaos-mesh/chaos-mesh

**Instalação**:
```bash
# Helm
helm repo add chaos-mesh https://charts.chaos-mesh.org
helm install chaos-mesh chaos-mesh/chaos-mesh -n chaos-mesh --create-namespace
```

---

## 📊 SLO Tools

### Sloth

**Descrição**: Gerador de SLOs para Prometheus.

**Links**:
- 💻 GitHub: https://github.com/slok/sloth
- 📚 Docs: https://sloth.dev/

**Exemplo de SLO**:
```yaml
version: "prometheus/v1"
service: "my-service"
labels:
  owner: "sre-team"
slos:
  - name: "requests-availability"
    objective: 99.9
    description: "SLO for HTTP requests availability"
    sli:
      events:
        error_query: sum(rate(http_requests_total{status=~"5.."}[{{.window}}]))
        total_query: sum(rate(http_requests_total[{{.window}}]))
    alerting:
      name: MyServiceHighErrorRate
      labels:
        category: "availability"
      annotations:
        summary: "High error rate on my-service"
      page_alert:
        labels:
          severity: critical
      ticket_alert:
        labels:
          severity: warning
```

---

### Pyrra

**Descrição**: SLO management com Prometheus e Kubernetes.

**Links**:
- 💻 GitHub: https://github.com/pyrra-dev/pyrra

**Instalação**:
```bash
# Kubernetes
kubectl apply -f https://github.com/pyrra-dev/pyrra/releases/latest/download/kubernetes.yaml
```

---

## 🔒 Secrets Management

### HashiCorp Vault

**Descrição**: Gerenciamento de secrets e proteção de dados.

**Links**:
- 🔗 Site: https://www.vaultproject.io/
- 💻 GitHub: https://github.com/hashicorp/vault

**Instalação**:
```bash
# Docker
docker run --cap-add=IPC_LOCK -p 8200:8200 vault

# Kubernetes (Helm)
helm repo add hashicorp https://helm.releases.hashicorp.com
helm install vault hashicorp/vault
```

**Comandos Básicos**:
```bash
# Inicializar
vault operator init

# Unsealing
vault operator unseal <key>

# Login
vault login <token>

# Armazenar secret
vault kv put secret/myapp password="s3cr3t"

# Ler secret
vault kv get secret/myapp
```

---

## 🔄 CI/CD

### Argo CD

**Descrição**: GitOps contínuo para Kubernetes.

**Links**:
- 🔗 Site: https://argoproj.github.io/cd/
- 💻 GitHub: https://github.com/argoproj/argo-cd

**Instalação**:
```bash
# Kubernetes
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# CLI
brew install argocd

# Obter senha inicial
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

**Application Exemplo**:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/my-org/my-app.git
    targetRevision: HEAD
    path: k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: my-app
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

---

## 📈 Load Testing

### k6

**Descrição**: Ferramenta moderna de load testing.

**Links**:
- 🔗 Site: https://k6.io/
- 💻 GitHub: https://github.com/grafana/k6

**Instalação**:
```bash
# macOS
brew install k6

# Linux
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys C5AD17C747E3415A3642D57D77C6C491D6AC1D69
echo "deb https://dl.k6.io/deb stable main" | sudo tee /etc/apt/sources.list.d/k6.list
sudo apt-get update
sudo apt-get install k6

# Docker
docker run --rm -i grafana/k6 run - <script.js
```

**Script Exemplo**:
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '30s', target: 20 },   // Ramp up
    { duration: '1m', target: 20 },    // Stay at 20 users
    { duration: '10s', target: 0 },    // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(99)<500'], // 99% das requisições < 500ms
    http_req_failed: ['rate<0.01'],   // Taxa de erro < 1%
  },
};

export default function () {
  const res = http.get('https://api.example.com/health');
  
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 200ms': (r) => r.timings.duration < 200,
  });
  
  sleep(1);
}
```

**Executar**:
```bash
k6 run script.js
```

---

## 🐳 Kubernetes Tools

### k9s

**Descrição**: Terminal UI para Kubernetes.

**Links**:
- 🔗 Site: https://k9scli.io/
- 💻 GitHub: https://github.com/derailed/k9s

**Instalação**:
```bash
# macOS
brew install derailed/k9s/k9s

# Linux
curl -sS https://webinstall.dev/k9s | bash
```

**Atalhos Úteis**:
| Atalho | Ação |
|--------|------|
| `:pods` | Listar pods |
| `:svc` | Listar services |
| `:deploy` | Listar deployments |
| `l` | Ver logs |
| `s` | Shell no pod |
| `d` | Descrever recurso |
| `ctrl-d` | Deletar recurso |
| `/` | Filtrar |
| `?` | Ajuda |

---

### Lens

**Descrição**: IDE para Kubernetes.

**Links**:
- 🔗 Site: https://k8slens.dev/
- 💻 GitHub: https://github.com/lensapp/lens

---

## 📋 Cheat Sheet de Comandos

### kubectl

```bash
# Contexto
kubectl config get-contexts
kubectl config use-context <context>

# Pods
kubectl get pods -A
kubectl describe pod <pod-name>
kubectl logs <pod-name> -f
kubectl exec -it <pod-name> -- /bin/sh

# Debug
kubectl run debug --image=busybox -it --rm --restart=Never -- sh
kubectl top pods
kubectl top nodes

# Aplicar/Deletar
kubectl apply -f manifest.yaml
kubectl delete -f manifest.yaml

# Port Forward
kubectl port-forward svc/<service> 8080:80

# Rollout
kubectl rollout status deployment/<name>
kubectl rollout undo deployment/<name>
kubectl rollout history deployment/<name>
```

### Docker

```bash
# Containers
docker ps -a
docker logs <container> -f
docker exec -it <container> /bin/sh
docker stats

# Images
docker images
docker build -t <image>:<tag> .
docker push <image>:<tag>

# Cleanup
docker system prune -a
docker volume prune
```

### Prometheus (PromQL)

```promql
# Taxa de requisições
rate(http_requests_total[5m])

# Error rate
sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))

# Latência P99
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))

# CPU usage
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory usage
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes * 100
```

---

## 🔗 Links Rápidos

| Ferramenta | Site | GitHub | Docs |
|------------|------|--------|------|
| Prometheus | [prometheus.io](https://prometheus.io/) | [GitHub](https://github.com/prometheus/prometheus) | [Docs](https://prometheus.io/docs/) |
| Grafana | [grafana.com](https://grafana.com/) | [GitHub](https://github.com/grafana/grafana) | [Docs](https://grafana.com/docs/) |
| Loki | [grafana.com/loki](https://grafana.com/oss/loki/) | [GitHub](https://github.com/grafana/loki) | [Docs](https://grafana.com/docs/loki/) |
| Jaeger | [jaegertracing.io](https://www.jaegertracing.io/) | [GitHub](https://github.com/jaegertracing/jaeger) | [Docs](https://www.jaegertracing.io/docs/) |
| k6 | [k6.io](https://k6.io/) | [GitHub](https://github.com/grafana/k6) | [Docs](https://k6.io/docs/) |
| Vault | [vaultproject.io](https://www.vaultproject.io/) | [GitHub](https://github.com/hashicorp/vault) | [Docs](https://www.vaultproject.io/docs) |
| ArgoCD | [argoproj.io](https://argoproj.github.io/cd/) | [GitHub](https://github.com/argoproj/argo-cd) | [Docs](https://argo-cd.readthedocs.io/) |
| Litmus | [litmuschaos.io](https://litmuschaos.io/) | [GitHub](https://github.com/litmuschaos/litmus) | [Docs](https://docs.litmuschaos.io/) |

---

> 💡 **Dica**: Comece com o stack básico (Prometheus + Grafana + Alertmanager) e adicione ferramentas conforme a necessidade.
