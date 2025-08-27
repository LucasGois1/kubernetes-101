# Apresentação Completa de Kubernetes para Engenheiros de Software

## Estrutura da Apresentação

### Visão Geral do Tempo

- **Introdução e Fundamentos**: 10 minutos
- **Arquitetura**: 8 minutos
- **Objetos Principais**: 20 minutos
- **Gerenciamento e Storage**: 10 minutos
- **Networking e Ingress**: 7 minutos
- **kubectl e Prática**: 5 minutos

---

## Slide 1-3: O que é Kubernetes e Por Que Usar

### Slide 1: Introdução ao Kubernetes

**Pontos-Chave:**

- **Definição**: Plataforma open-source para orquestração de containers
- **Origem**: Desenvolvido pelo Google (baseado no Borg), doado para CNCF em 2015
- **Propósito**: Automatizar deployment, scaling e gerenciamento de aplicações containerizadas

**O que Kubernetes NÃO é:**

- Não é apenas um orquestrador (é um sistema de controle distribuído)
- Não é uma plataforma como serviço (PaaS)
- Não impõe linguagem ou framework específico

### Slide 2: Problemas que o Kubernetes Resolve

**Container Management at Scale:**

```yaml
# Sem Kubernetes: Deploy manual de 100 containers
# Com Kubernetes: Um único arquivo YAML
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 100 # Gerencia automaticamente 100 pods
```

**Principais Benefícios:**

1. **Alta Disponibilidade**: Auto-healing, failover automático
2. **Escalabilidade**: Horizontal e vertical scaling
3. **Portabilidade**: Funciona em qualquer cloud ou on-premise
4. **Otimização de Recursos**: Bin packing inteligente
5. **Service Discovery**: DNS e load balancing nativos

### Slide 3: Conceitos Fundamentais

**Modelo Declarativo:**

```yaml
# Você declara o estado desejado
spec:
  replicas: 3 # "Quero 3 réplicas"

# Kubernetes garante que sempre existam 3 réplicas rodando
```

**Reconciliation Loop:**

- Estado Atual → Comparação → Estado Desejado
- Controllers monitoram e corrigem desvios continuamente
- Self-healing automático

---

## Slide 4-6: Arquitetura Básica do Kubernetes

### Slide 4: Visão Geral da Arquitetura

```
┌─────────────────── CONTROL PLANE ──────────────────┐
│                                                     │
│  ┌──────────────┐    ┌──────────────┐             │
│  │ kube-apiserver│◄──►│     etcd     │             │
│  └──────┬───────┘    └──────────────┘             │
│         │                                          │
│  ┌──────▼────────┐   ┌──────────────────┐        │
│  │kube-scheduler │   │kube-controller-mgr│        │
│  └───────────────┘   └──────────────────┘        │
└─────────────────────────────────────────────────────┘
                          │
┌─────────────────── WORKER NODES ───────────────────┐
│                         │                           │
│  ┌─────────────────────▼─────────────────────┐    │
│  │               kubelet                      │    │
│  ├─────────────────────────────────────────────│    │
│  │            Container Runtime                │    │
│  ├─────────────────────────────────────────────│    │
│  │              kube-proxy                    │    │
│  ├─────────────────────────────────────────────│    │
│  │    Pod A    │    Pod B    │    Pod C       │    │
│  └─────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────┘
```

### Slide 5: Control Plane Components

**Componentes Essenciais:**

| Componente                  | Função                     | Analogia                  |
| --------------------------- | -------------------------- | ------------------------- |
| **kube-apiserver**          | Hub central de comunicação | Recepcionista do cluster  |
| **etcd**                    | Armazena estado do cluster | Banco de dados do cluster |
| **kube-scheduler**          | Decide onde rodar pods     | Gerente de alocação       |
| **kube-controller-manager** | Mantém estado desejado     | Supervisor automático     |

### Slide 6: Node Components

**Em Cada Node:**

- **kubelet**: Agente que garante pods rodando
- **kube-proxy**: Gerencia regras de rede
- **Container Runtime**: Docker/containerd/CRI-O

```yaml
# Como um Pod é executado no Node
1. Scheduler escolhe o node
2. kubelet recebe PodSpec via API Server
3. Container runtime baixa imagem
4. kubelet inicia container(s)
5. kube-proxy configura networking
```

---

## Slide 7-16: Conceitos e Objetos Principais

### Slide 7-8: Pods

**Conceito:**

- Menor unidade deployável
- Um ou mais containers compartilhando rede e storage
- Efêmero por design

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: web
spec:
  containers:
    - name: nginx
      image: nginx:1.26
      ports:
        - containerPort: 80
      resources:
        requests:
          cpu: 100m
          memory: 128Mi
        limits:
          cpu: 500m
          memory: 512Mi
```

**Ciclo de Vida do Pod:**

- **Pending** → **Running** → **Succeeded/Failed**
- Pods não são "curados", são substituídos

### Slide 9-10: Services

**Por que Services?**

- Pods são efêmeros (IPs mudam)
- Services fornecem endpoint estável
- Load balancing automático

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  selector:
    app: web # Conecta aos pods com label app=web
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP # Tipos: ClusterIP, NodePort, LoadBalancer
```

**Tipos de Services:**

| Tipo             | Uso                    | Acesso                   |
| ---------------- | ---------------------- | ------------------------ |
| **ClusterIP**    | Comunicação interna    | Apenas dentro do cluster |
| **NodePort**     | Acesso externo simples | IP-do-node:porta         |
| **LoadBalancer** | Produção com cloud     | Load balancer externo    |

### Slide 11-12: Deployments

**Gerenciamento Declarativo de Aplicações:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deployment
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: nginx:1.26
          ports:
            - containerPort: 80
```

**Recursos do Deployment:**

- **Rolling Updates**: Zero downtime
- **Rollback**: Voltar versões anteriores
- **Scaling**: Ajuste de réplicas
- **Self-healing**: Recria pods falhos

### Slide 13: ReplicaSets

**Mantém Número de Réplicas:**

- Geralmente gerenciado pelo Deployment
- Garante N pods sempre rodando
- Usa label selectors

```yaml
# Deployment cria ReplicaSet automaticamente
Deployment → ReplicaSet → Pods

# Hierarquia:
web-deployment (Deployment)
└── web-deployment-5d6f7b9d8 (ReplicaSet)
    ├── web-deployment-5d6f7b9d8-abc12 (Pod)
    ├── web-deployment-5d6f7b9d8-def34 (Pod)
    └── web-deployment-5d6f7b9d8-ghi56 (Pod)
```

### Slide 14: Namespaces

**Isolamento Lógico:**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
---
# Recursos no namespace
apiVersion: v1
kind: Pod
metadata:
  name: app-pod
  namespace: production # Especifica namespace
```

**Uso de Namespaces:**

- Separação de ambientes (dev/staging/prod)
- Multi-tenancy
- Organização de recursos
- Quotas e limites por namespace

### Slide 15: ConfigMaps e Secrets

**ConfigMap - Configuração não sensível:**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  database-host: "postgres.db.local"
  log-level: "INFO"
---
# Uso no Pod
env:
  - name: DB_HOST
    valueFrom:
      configMapKeyRef:
        name: app-config
        key: database-host
```

**Secret - Dados sensíveis:**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  password: cGFzc3dvcmQxMjM= # base64 encoded
---
# Uso no Pod
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: password
```

### Slide 16: Volumes

**Tipos de Volumes:**

```yaml
spec:
  containers:
    - name: app
      volumeMounts:
        - name: data-volume
          mountPath: /data
        - name: config-volume
          mountPath: /config
  volumes:
    # Volume temporário
    - name: temp-volume
      emptyDir: {}
    # ConfigMap como volume
    - name: config-volume
      configMap:
        name: app-config
    # PersistentVolume
    - name: data-volume
      persistentVolumeClaim:
        claimName: data-pvc
```

**PersistentVolumeClaim:**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: fast-ssd
```

---

## Slide 17-18: Como Kubernetes Gerencia Containers

### Slide 17: Container Lifecycle Management

**Processo de Gerenciamento:**

```yaml
# 1. Scheduling
Scheduler analisa recursos disponíveis
└── Escolhe melhor node para o pod

# 2. Container Runtime
kubelet instrui runtime (containerd/docker)
└── Pull da imagem
└── Criação do container

# 3. Monitoring
kubelet monitora saúde
├── Liveness probe: Container está vivo?
└── Readiness probe: Pronto para tráfego?

# 4. Self-healing
Controller detecta falha
└── Cria novo pod automaticamente
```

### Slide 18: Probes e Health Checks

```yaml
spec:
  containers:
    - name: app
      livenessProbe: # Reinicia se falhar
        httpGet:
          path: /health
          port: 8080
        initialDelaySeconds: 30
        periodSeconds: 10
      readinessProbe: # Remove do service se falhar
        httpGet:
          path: /ready
          port: 8080
        initialDelaySeconds: 5
        periodSeconds: 5
```

---

## Slide 19-21: Networking e Ingress

### Slide 19: Networking Básico

**Modelo de Rede do Kubernetes:**

- Cada Pod tem IP único no cluster
- Pods comunicam sem NAT
- Services fornecem DNS e load balancing

```yaml
# DNS interno
<service-name>.<namespace>.svc.cluster.local

# Exemplo
postgres-service.database.svc.cluster.local
```

### Slide 20-21: Ingress

**Ingress Controller - Gateway HTTP/HTTPS:**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - app.example.com
      secretName: tls-secret
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-service
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-service
                port:
                  number: 80
```

**Ingress vs LoadBalancer:**

- **Ingress**: Layer 7, múltiplos hosts/paths, um LB
- **LoadBalancer**: Layer 4, um LB por service

---

## Slide 22-23: Comandos kubectl Essenciais

### Slide 22: Comandos Básicos

```bash
# Visualizar recursos
kubectl get pods                    # Listar pods
kubectl get pods -o wide            # Mais detalhes
kubectl describe pod nginx-pod      # Detalhes completos

# Criar/Atualizar recursos
kubectl apply -f deployment.yaml    # Aplicar configuração
kubectl create deployment nginx --image=nginx

# Deletar recursos
kubectl delete pod nginx-pod
kubectl delete -f deployment.yaml

# Debugging
kubectl logs nginx-pod              # Ver logs
kubectl exec -it nginx-pod -- bash  # Entrar no container
kubectl port-forward pod/nginx-pod 8080:80
```

### Slide 23: Comandos Avançados

```bash
# Gerenciamento de deployments
kubectl scale deployment web --replicas=5
kubectl rollout status deployment/web
kubectl rollout undo deployment/web

# Trabalhar com namespaces
kubectl get pods -n production
kubectl get pods --all-namespaces

# Troubleshooting
kubectl top nodes                   # Uso de recursos
kubectl get events --sort-by='.lastTimestamp'
kubectl describe node worker-01

# Output customizado
kubectl get pods -o json
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
```

---

## Slide 24-25: Exemplo Prático Completo

### Aplicação Web Completa

```yaml
# 1. deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
        - name: web
          image: nginx:1.26
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
          livenessProbe:
            httpGet:
              path: /
              port: 80
---
# 2. service.yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
spec:
  selector:
    app: webapp
  ports:
    - port: 80
  type: LoadBalancer
```

**Deploy da aplicação:**

```bash
kubectl apply -f deployment.yaml
kubectl get pods -w              # Assistir pods sendo criados
kubectl get service webapp-service
```

---

## Slide 26: Boas Práticas Essenciais

### Checklist de Produção

**✅ Sempre Configurar:**

```yaml
# 1. Resource Limits
resources:
  requests: { cpu: 100m, memory: 128Mi }
  limits: { cpu: 500m, memory: 512Mi }

# 2. Health Checks
livenessProbe: { httpGet: { path: /health } }
readinessProbe: { httpGet: { path: /ready } }

# 3. Security Context
securityContext:
  runAsNonRoot: true
  readOnlyRootFilesystem: true

# 4. Labels organizados
labels:
  app: myapp
  version: v1.0.0
  environment: production
```

**❌ Evitar:**

- Usar `latest` tag em produção
- Containers rodando como root
- Deployments sem resource limits
- Configurações hardcoded nas imagens

---

## Resumo e Próximos Passos

### Conceitos Dominados Hoje

- ✅ Arquitetura do Kubernetes
- ✅ Objetos fundamentais (Pod, Service, Deployment)
- ✅ Configuração (ConfigMap, Secret, Volumes)
- ✅ Networking e Ingress
- ✅ Comandos kubectl essenciais

### Próximos Tópicos para Estudo

1. **RBAC** - Controle de acesso
2. **Helm** - Gerenciador de pacotes
3. **Operators** - Automação customizada
4. **Service Mesh** - Istio/Linkerd
5. **GitOps** - ArgoCD/Flux

### Recursos para Prática

- **Minikube/Kind**: Kubernetes local
- **Killercoda**: Ambiente online gratuito
- **Kubernetes.io**: Documentação oficial

---

## Material de Apoio - YAML de Referência Rápida

```yaml
# Template mínimo para produção
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: app
          image: myapp:v1.0.0 # Sempre versão específica
          ports:
            - containerPort: 8080
          env:
            - name: CONFIG_VALUE
              valueFrom:
                configMapKeyRef:
                  name: config
                  key: value
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits: { cpu: 500m, memory: 512Mi }
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
```
