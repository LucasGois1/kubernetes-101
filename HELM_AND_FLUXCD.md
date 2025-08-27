# Apresentação Completa: Helm e FluxCD para Kubernetes

## Introdução e visão geral

Esta apresentação oferece uma exploração completa das ferramentas Helm e FluxCD para engenheiros que já possuem conhecimento básico de Kubernetes. O objetivo é capacitá-los a implementar GitOps e gerenciamento avançado de aplicações em ambientes cloud native, demonstrando como essas ferramentas revolucionam a entrega contínua em Kubernetes.

## Parte 1: Helm - O Gerenciador de Pacotes do Kubernetes

### O que é Helm e por que usar

Helm é o gerenciador de pacotes oficial do Kubernetes, frequentemente descrito como "o equivalente Kubernetes de um Homebrew, Apt ou Yum". Ele resolve problemas fundamentais no gerenciamento de aplicações Kubernetes ao fornecer **empacotamento padronizado**, **gerenciamento de releases versionadas** e **templating poderoso** para configurações complexas.

Os principais benefícios do Helm sobre manifestos Kubernetes simples incluem a simplificação de deployments complexos em comandos únicos, parametrização através de templates e valores, rastreamento completo de releases com histórico e rollback, gerenciamento automático de dependências entre componentes, e reutilização de charts em diferentes equipes e projetos. Com Helm 3, a arquitetura tornou-se completamente client-side, eliminando o componente Tiller e melhorando drasticamente a segurança.

### Conceitos fundamentais

#### Charts

Um Chart é uma coleção de arquivos que descrevem um conjunto relacionado de recursos Kubernetes. Funciona como um "pacote" contendo tudo necessário para executar uma aplicação, incluindo templates de recursos, configurações padrão e metadados.

#### Values

Values são dados de configuração que customizam os templates do chart. Permitem que o mesmo chart seja implantado com diferentes configurações em múltiplos ambientes através de arquivos values.yaml específicos.

#### Releases

Uma Release é uma instância em execução de um chart combinado com configuração específica. Um único chart pode ter múltiplas releases com nomes diferentes, permitindo várias implantações da mesma aplicação.

#### Repositories

Repositories são locais onde charts podem ser armazenados e compartilhados, similares a registries Docker para imagens de container. Suportam versionamento semântico e distribuição centralizada.

### Estrutura detalhada de um Helm Chart

```
wordpress/
├── Chart.yaml          # Metadados do chart
├── LICENSE             # Licença do chart
├── README.md          # Documentação legível
├── values.yaml        # Valores de configuração padrão
├── values.schema.json # Schema JSON para validação de valores
├── charts/            # Dependências do chart
├── crds/             # Custom Resource Definitions
├── templates/        # Arquivos de template
│   ├── NOTES.txt    # Notas pós-instalação
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── _helpers.tpl # Template helpers
│   └── tests/       # Testes do chart
└── .helmignore       # Arquivos a ignorar no empacotamento
```

#### Chart.yaml - Especificação completa

```yaml
apiVersion: v2
name: wordpress
description: Web publishing platform for building blogs and websites
type: application
version: 1.2.3
appVersion: "5.8.1"
kubeVersion: ">=1.16.0"
keywords:
  - wordpress
  - blog
  - cms
home: https://wordpress.org
sources:
  - https://github.com/wordpress/wordpress
maintainers:
  - name: John Doe
    email: john@example.com
    url: https://johndoe.dev
icon: https://wordpress.org/icon.svg
dependencies:
  - name: mysql
    version: 9.3.4
    repository: https://charts.bitnami.com/bitnami
    condition: mysql.enabled
    tags:
      - database
```

### Templates e valores

O sistema de templates do Helm utiliza a linguagem Go template com funções adicionais. Os templates permitem **interpolação de variáveis**, **lógica condicional**, **loops** e **funções auxiliares** para gerar manifestos Kubernetes dinamicamente.

#### Template de Deployment exemplo

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "wordpress.fullname" . }}
  labels:
    {{- include "wordpress.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "wordpress.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "wordpress.selectorLabels" . | nindent 8 }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - name: http
              containerPort: 80
              protocol: TCP
          {{- if .Values.resources }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          {{- end }}
```

#### Values.yaml configurações

```yaml
replicaCount: 1

image:
  repository: wordpress
  pullPolicy: IfNotPresent
  tag: ""

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: false
  className: ""
  annotations: {}
  hosts:
    - host: chart-example.local
      paths:
        - path: /
          pathType: Prefix

resources:
  limits:
    cpu: 100m
    memory: 128Mi
  requests:
    cpu: 100m
    memory: 128Mi

autoscaling:
  enabled: false
  minReplicas: 1
  maxReplicas: 100
  targetCPUUtilizationPercentage: 80
```

A precedência de valores segue a ordem: **parâmetros --set** na linha de comando (maior prioridade), **arquivos --values/-f** (da direita para esquerda), e **values.yaml padrão** do chart (menor prioridade).

### Comandos essenciais do Helm

#### Gerenciamento de Charts

```bash
# Criar novo chart
helm create mychart

# Empacotar chart
helm package mychart/

# Validar chart para problemas
helm lint mychart/

# Renderizar templates localmente
helm template mychart/

# Debug de renderização de templates
helm template mychart/ --debug

# Instalação com dry-run
helm install myrelease mychart/ --dry-run --debug
```

#### Gerenciamento de Repositórios

```bash
# Adicionar repositório
helm repo add bitnami https://charts.bitnami.com/bitnami

# Listar repositórios
helm repo list

# Atualizar cache de repositórios
helm repo update

# Buscar em repositórios
helm search repo nginx
helm search hub nginx

# Remover repositório
helm repo remove bitnami
```

#### Gerenciamento de Releases

```bash
# Instalar release
helm install myrelease mychart/
helm install myrelease mychart/ --values custom-values.yaml
helm install myrelease mychart/ --set image.tag=v2.0.0
helm install myrelease mychart/ --namespace production --create-namespace

# Atualizar release
helm upgrade myrelease mychart/
helm upgrade --install myrelease mychart/  # Instala se não existir

# Rollback de release
helm rollback myrelease           # Para revisão anterior
helm rollback myrelease 2         # Para revisão específica

# Desinstalar release
helm uninstall myrelease
helm uninstall myrelease --keep-history

# Listar releases
helm list
helm list --all-namespaces
helm list --all  # Incluir desinstaladas

# Obter informações da release
helm get all myrelease
helm get values myrelease
helm get manifest myrelease
helm history myrelease
helm status myrelease
```

### Helm Hooks e Lifecycle

Hooks permitem intervenção em pontos específicos do ciclo de vida da release. Os tipos disponíveis são **pre-install**, **post-install**, **pre-delete**, **post-delete**, **pre-upgrade**, **post-upgrade**, **pre-rollback**, **post-rollback** e **test**.

#### Exemplo de Hook Post-Install

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: "{{ .Release.Name }}-post-install"
  labels:
    {{- include "mychart.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": post-install
    "helm.sh/hook-weight": "-5"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  template:
    metadata:
      name: "{{ .Release.Name }}"
    spec:
      restartPolicy: Never
      containers:
        - name: post-install-job
          image: "alpine:3.3"
          command: ["/bin/sleep","{{ default "10" .Values.sleepyTime }}"]
```

### Melhores práticas do Helm

**Versionamento de Charts:** Use SemVer obrigatoriamente para versões de chart, separe chart version de appVersion, incremente a versão do chart para qualquer mudança, e use appVersion para rastrear a versão da aplicação.

**Organização de Values:** Mantenha estrutura plana para facilitar overrides, documente todos os parâmetros com comentários, evite aninhamento profundo que dificulta --set, e forneça valores padrão sensatos.

**Segurança:** Execute containers como non-root, implemente securityContext apropriado, evite secrets hardcoded em values.yaml, e use gerenciamento externo de secrets.

**Testes:** Execute `helm lint` em todos os charts, valide templates com `helm template --debug`, teste instalações com dry-run, e implemente testes automatizados em CI/CD.

## Parte 2: FluxCD - GitOps para Kubernetes

### O que é FluxCD e GitOps

FluxCD é uma ferramenta open-source de entrega contínua projetada para automatizar deployments Kubernetes usando princípios GitOps. Como projeto CNCF Graduated, serve como lar vendor-neutral para GitOps no ecossistema cloud-native.

Os **princípios fundamentais do GitOps** estabelecem que o sistema deve ser declarativo (estado desejado declarado e versionado), versionado e imutável (armazenado em Git com histórico), puxado automaticamente (agentes de software puxam declarações do estado desejado), e continuamente reconciliado (agentes observam o estado atual e aplicam o desejado).

FluxCD implementa esses princípios através de uma **arquitetura pull-based** onde controladores executam dentro do cluster, monitoram repositórios Git e aplicam mudanças automaticamente, detectam e corrigem drift, e mantêm o cluster sincronizado com o Git como fonte única de verdade.

### Arquitetura do Flux v2

O Flux v2 é construído sobre o **GitOps Toolkit**, um conjunto de APIs compostas e ferramentas especializadas para construir entrega contínua em Kubernetes. A arquitetura modular permite extensibilidade e customização avançadas.

#### Source Controller

Responsável pela aquisição de artefatos de fontes externas, o Source Controller suporta repositórios Git, repositórios Helm, repositórios OCI e buckets compatíveis com S3. Ele autentica com diversas metodologias (SSH, usuário/senha, token de API, Workload Identity), valida autenticidade de fontes (PGP, Cosign, Notation), detecta mudanças baseadas em políticas de atualização, empacota recursos em formato tar.gz, e disponibiliza artefatos no cluster para outros controladores.

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: podinfo
  namespace: flux-system
spec:
  interval: 1m
  ref:
    branch: master
  url: https://github.com/stefanprodan/podinfo
```

#### Kustomize Controller

Gerencia manifestos Kubernetes e overlays Kustomize. Suas funções principais incluem buscar artefatos do Source Controller, construir manifestos Kustomization, aplicar recursos usando server-side apply, realizar detecção e correção de drift, gerenciar garbage collection (remover recursos removidos), e avaliar saúde dos recursos implantados.

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: podinfo
  namespace: flux-system
spec:
  interval: 30m
  path: ./kustomize
  prune: true
  sourceRef:
    kind: GitRepository
    name: podinfo
  targetNamespace: default
  timeout: 3m
  wait: true
  healthChecks:
    - apiVersion: apps/v1
      kind: Deployment
      name: podinfo
      namespace: default
```

#### Helm Controller

Gerencia declarativamente releases de Helm charts através de objetos HelmRelease. O controlador observa HelmRelease objects, gera HelmChart objects, executa ações Helm (install, upgrade, test, rollback, uninstall), suporta detecção e correção de drift para releases Helm, e gerencia histórico de releases.

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: podinfo
  namespace: default
spec:
  interval: 10m
  chart:
    spec:
      chart: podinfo
      version: "6.5.*"
      sourceRef:
        kind: HelmRepository
        name: podinfo
        namespace: flux-system
      interval: 5m
  install:
    remediation:
      retries: 3
  upgrade:
    remediation:
      retries: 3
  test:
    enable: true
  driftDetection:
    mode: enabled
    ignore:
      - paths: ["/spec/replicas"]
        target:
          kind: Deployment
  values:
    replicaCount: 2
```

#### Notification Controller

Gerencia eventos e alertas, lidando com eventos inbound (webhooks do GitHub, GitLab, Jenkins), despachando eventos outbound para sistemas externos, suportando múltiplos providers (Slack, Discord, Teams), e filtragem e roteamento de eventos.

```yaml
apiVersion: notification.toolkit.fluxcd.io/v1beta1
kind: Provider
metadata:
  name: slack-dev-alerts
  namespace: flux-system
spec:
  type: slack
  channel: dev-alerts
  secretRef:
    name: slack-url

---
apiVersion: notification.toolkit.fluxcd.io/v1beta1
kind: Alert
metadata:
  name: on-call-webapp
  namespace: flux-system
spec:
  eventSeverity: info
  eventSources:
    - kind: GitRepository
      name: webapp
    - kind: Kustomization
      name: webapp
  providerRef:
    name: slack-dev-alerts
```

#### Image Automation Controllers

Dois controladores trabalham juntos para automação de imagem. O **Image Reflector Controller** escaneia repositórios de imagens container e reflete metadados de imagem em recursos Kubernetes. O **Image Automation Controller** atualiza arquivos YAML baseado nas últimas imagens e commita mudanças de volta para repositórios Git.

```yaml
apiVersion: image.toolkit.fluxcd.io/v1beta2
kind: ImageRepository
metadata:
  name: podinfo
  namespace: flux-system
spec:
  image: ghcr.io/stefanprodan/podinfo
  interval: 1m

---
apiVersion: image.toolkit.fluxcd.io/v1beta2
kind: ImagePolicy
metadata:
  name: podinfo
  namespace: flux-system
spec:
  imageRepositoryRef:
    name: podinfo
  policy:
    semver:
      range: 5.0.x

---
apiVersion: image.toolkit.fluxcd.io/v1beta2
kind: ImageUpdateAutomation
metadata:
  name: flux-system
spec:
  git:
    checkout:
      ref:
        branch: main
    commit:
      author:
        email: fluxcdbot@users.noreply.github.com
        name: fluxcdbot
      messageTemplate: |
        Automated image update

        Files:
        {{ range $filename, $_ := .Changed.FileChanges -}}
        - {{ $filename }}
        {{ end -}}
    push:
      branch: main
  interval: 30m
  sourceRef:
    kind: GitRepository
    name: flux-system
```

### Como funciona a reconciliação

O processo de reconciliação é o coração do FluxCD. O **Source Controller** monitora repositórios Git em intervalos definidos, detecta mudanças através de commit SHA ou versões semânticas. Pode receber webhooks para reconciliação imediata. O **processo de reconciliação** inclui intervalos de fonte (frequência de verificação por mudanças), intervalos de recurso (frequência de reconciliação do estado do cluster), e gatilhos imediatos (mudanças de commit Git, modificações de spec de recursos, requisições manuais de reconciliação).

```bash
# Forçar reconciliação manual
kubectl annotate --field-manager=flux-client-side-apply --overwrite \
  gitrepository/podinfo reconcile.fluxcd.io/requestedAt="$(date +%s)"
```

A **detecção e correção de drift** utiliza server-side apply do Kubernetes para resolução de conflitos. Executa dry-run de server-side apply para detectar drift, compara estado atual do cluster com estado desejado do Git, aplica correções se diferenças forem detectadas, e reporta status e eventos.

### Configuração e bootstrap

O processo de bootstrap instala controladores Flux e os configura para sincronizar com um repositório Git.

```bash
# Bootstrap para GitHub
export GITHUB_TOKEN=<your-token>
export GITHUB_USER=<your-username>

flux bootstrap github \
  --owner=$GITHUB_USER \
  --repository=fleet-infra \
  --branch=main \
  --path=./clusters/my-cluster \
  --personal

# Bootstrap para GitLab
flux bootstrap gitlab \
  --owner=my-gitlab-username \
  --repository=my-project \
  --branch=master \
  --path=clusters/my-cluster \
  --personal
```

#### Estrutura recomendada de repositório

```
fleet-infra/
├── clusters/
│   ├── staging/
│   │   ├── flux-system/
│   │   │   ├── gotk-components.yaml
│   │   │   ├── gotk-sync.yaml
│   │   │   └── kustomization.yaml
│   │   ├── infrastructure.yaml
│   │   └── apps.yaml
│   └── production/
│       ├── flux-system/
│       ├── infrastructure.yaml
│       └── apps.yaml
├── infrastructure/
│   ├── sources/
│   ├── crds/
│   └── controllers/
└── apps/
    ├── base/
    ├── staging/
    └── production/
```

### Recursos principais do FluxCD

#### GitRepository

Define a fonte Git para sincronização:

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: podinfo
  namespace: flux-system
spec:
  interval: 5m
  ref:
    branch: main
    # OR semver: ">=1.0.0"
    # OR tag: "v1.0.0"
    # OR commit: "363a6a8fe6a7f13e05d34c163b0ef02a777da20a"
  url: https://github.com/stefanprodan/podinfo
  timeout: 60s
  ignore: |
    # exclude all
    /*
    # include deploy dir
    !/deploy
  verify:
    mode: HEAD
    secretRef:
      name: pgp-public-keys
```

#### HelmRepository

Define repositórios de Helm charts:

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: HelmRepository
metadata:
  name: bitnami
  namespace: flux-system
spec:
  interval: 30m
  url: https://charts.bitnami.com/bitnami
  secretRef:
    name: basic-auth-credentials
  timeout: 60s
  passCredentials: true
```

#### HelmRelease

Gerencia releases de Helm declarativamente:

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: podinfo
  namespace: default
spec:
  interval: 10m
  timeout: 5m
  chart:
    spec:
      chart: podinfo
      version: ">=4.0.0 <5.0.0"
      sourceRef:
        kind: HelmRepository
        name: podinfo
        namespace: flux-system
      interval: 5m
  releaseName: podinfo
  targetNamespace: default
  install:
    createNamespace: true
    remediation:
      retries: 3
  upgrade:
    remediation:
      retries: 3
  rollback:
    cleanupOnFail: true
  test:
    enable: true
    timeout: 60s
  driftDetection:
    mode: enabled
  valuesFrom:
    - kind: ConfigMap
      name: podinfo-values
      valuesKey: values.yaml
  values:
    replicaCount: 2
    image:
      tag: 5.0.0
    service:
      type: ClusterIP
```

#### Kustomization

Aplica manifestos com personalização:

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: podinfo
  namespace: flux-system
spec:
  interval: 10m
  retryInterval: 2m
  timeout: 5m
  prune: true
  wait: true
  sourceRef:
    kind: GitRepository
    name: podinfo
  path: "./deploy"
  targetNamespace: apps
  commonMetadata:
    labels:
      app.kubernetes.io/name: podinfo
  patches:
    - patch: |-
        apiVersion: apps/v1
        kind: Deployment
        metadata:
          name: podinfo
        spec:
          replicas: 3
      target:
        kind: Deployment
        name: podinfo
  postBuild:
    substitute:
      CLUSTER_NAME: "production"
      REGION: "us-west-2"
    substituteFrom:
      - kind: ConfigMap
        name: cluster-vars
  healthChecks:
    - apiVersion: apps/v1
      kind: Deployment
      name: podinfo
      namespace: apps
  decryption:
    provider: sops
    secretRef:
      name: sops-age
```

### Automação de imagem

A automação de imagem permite atualização automática de deployments quando novas imagens são publicadas. O fluxo completo envolve **ImageRepository** escaneando registries, **ImagePolicy** definindo políticas de seleção de versão, e **ImageUpdateAutomation** commitando mudanças no Git.

### Multi-tenancy e RBAC

FluxCD suporta multi-tenancy nativo através de namespaces Kubernetes e RBAC. A configuração envolve lockdown de controladores para prevenir referências cross-namespace, service accounts dedicados por tenant, e isolamento através de namespaces.

```yaml
# Configuração de tenant
apiVersion: v1
kind: Namespace
metadata:
  name: team-a

---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: team-a
  namespace: team-a

---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: team-a
  namespace: team-a
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: admin
subjects:
  - kind: ServiceAccount
    name: team-a
    namespace: team-a

---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: team-a-apps
  namespace: team-a
spec:
  serviceAccountName: team-a
  interval: 10m
  sourceRef:
    kind: GitRepository
    name: team-a-repo
  path: "./apps"
```

## Parte 3: Integração Kubernetes + Helm + FluxCD

### Fluxo completo de integração

A integração das três ferramentas cria um pipeline GitOps completo onde **Kubernetes** é a plataforma alvo onde aplicações são implantadas e FluxCD controllers executam como operators. **Helm** fornece templating e empacotamento de charts, gerenciamento de configuração baseado em values, e gerenciamento de ciclo de vida de releases. **FluxCD** monitora repositórios Git por mudanças, aplica manifestos Kubernetes e Helm charts aos clusters, gerencia HelmRepository e HelmRelease custom resources, e automatiza atualizações de imagem de container registries.

### Pipeline CI/CD completo

O fluxo de trabalho segue estas etapas:

1. **Desenvolvedor** faz push de código para repositório Git
2. **Pipeline CI** constrói e faz push de imagem container para registry
3. **FluxCD Image Controller** escaneia registry por novas tags de imagem
4. **Image Automation Controller** atualiza manifesto com nova tag de imagem
5. **FluxCD Source Controller** detecta mudanças no Git
6. **Helm Controller** processa HelmRelease e renderiza charts
7. **Kustomize Controller** aplica manifestos ao cluster Kubernetes
8. **Kubernetes** agenda e executa a aplicação atualizada

### Exemplo prático completo

#### Estrutura do repositório GitOps

```
flux-gitops-example/
├── apps/
│   ├── base/
│   │   └── microservice-demo/
│   │       ├── kustomization.yaml
│   │       ├── namespace.yaml
│   │       ├── release.yaml          # HelmRelease
│   │       └── repository.yaml       # HelmRepository
│   ├── production/
│   │   ├── kustomization.yaml
│   │   └── microservice-patch.yaml
│   └── staging/
│       ├── kustomization.yaml
│       └── microservice-patch.yaml
├── infrastructure/
│   ├── configs/
│   │   ├── cluster-issuers.yaml
│   │   └── kustomization.yaml
│   └── controllers/
│       ├── cert-manager.yaml
│       ├── ingress-nginx.yaml
│       └── kustomization.yaml
└── clusters/
    ├── production/
    │   ├── apps.yaml
    │   └── infrastructure.yaml
    └── staging/
        ├── apps.yaml
        └── infrastructure.yaml
```

#### Helm Chart da aplicação

**Chart.yaml:**

```yaml
apiVersion: v2
name: microservice-demo
description: A scalable Node.js microservice
type: application
version: 0.1.0
appVersion: "1.0.0"
dependencies:
  - name: postgresql
    version: "12.x"
    repository: https://charts.bitnami.com/bitnami
    condition: postgresql.enabled
```

**values.yaml:**

```yaml
replicaCount: 2

image:
  repository: ghcr.io/company/microservice-demo
  pullPolicy: IfNotPresent
  tag: "v1.0.0"

service:
  type: ClusterIP
  port: 80
  targetPort: 3000

ingress:
  enabled: true
  className: "nginx"
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt"
    nginx.ingress.kubernetes.io/rate-limit: "100"
  hosts:
    - host: api-dev.company.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: microservice-demo-tls
      hosts:
        - api-dev.company.com

resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 250m
    memory: 256Mi

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70

env:
  NODE_ENV: development
  LOG_LEVEL: info
  PORT: 3000

postgresql:
  enabled: true
  auth:
    postgresPassword: "secretpassword"
    database: "microservice_demo"
```

**templates/deployment.yaml:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "microservice-demo.fullname" . }}
  labels:
    {{- include "microservice-demo.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "microservice-demo.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "microservice-demo.selectorLabels" . | nindent 8 }}
    spec:
      securityContext:
        fsGroup: 2000
        runAsNonRoot: true
        runAsUser: 1000
      containers:
        - name: {{ .Chart.Name }}
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop:
              - ALL
            readOnlyRootFilesystem: true
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - name: http
              containerPort: {{ .Values.env.PORT }}
              protocol: TCP
          env:
            {{- range $key, $value := .Values.env }}
            - name: {{ $key }}
              value: {{ $value | quote }}
            {{- end }}
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: {{ include "microservice-demo.fullname" . }}-secret
                  key: DATABASE_URL
          livenessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: http
            initialDelaySeconds: 5
            periodSeconds: 5
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          volumeMounts:
            - name: temp-dir
              mountPath: /tmp
      volumes:
        - name: temp-dir
          emptyDir: {}
```

#### Configuração do FluxCD

**HelmRepository:**

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: HelmRepository
metadata:
  name: microservice-demo
  namespace: flux-system
spec:
  interval: 10m
  url: https://charts.company.com/microservice-demo
  secretRef:
    name: helm-repo-secret
```

**HelmRelease:**

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: microservice-demo
  namespace: microservice-demo
spec:
  releaseName: microservice-demo
  interval: 10m
  chart:
    spec:
      chart: microservice-demo
      version: ">=0.1.0"
      sourceRef:
        kind: HelmRepository
        name: microservice-demo
        namespace: flux-system
      interval: 5m
  values:
    image:
      repository: ghcr.io/company/microservice-demo
      tag: v1.0.0 # {"$imagepolicy": "flux-system:microservice-demo:tag"}
    ingress:
      enabled: true
      className: nginx
  install:
    createNamespace: true
    remediation:
      retries: 3
  upgrade:
    remediation:
      retries: 3
      strategy: rollback
  rollback:
    cleanupOnFail: true
    force: true
  test:
    enable: true
    ignoreFailures: false
  driftDetection:
    mode: enabled
  dependsOn:
    - name: ingress-nginx
      namespace: ingress-system
```

### Pipeline GitOps completo

#### Configuração de automação de imagem

```yaml
# ImageRepository
apiVersion: image.toolkit.fluxcd.io/v1beta2
kind: ImageRepository
metadata:
  name: microservice-demo
  namespace: flux-system
spec:
  image: ghcr.io/company/microservice-demo
  interval: 5m
  secretRef:
    name: registry-credentials

---
# ImagePolicy
apiVersion: image.toolkit.fluxcd.io/v1beta2
kind: ImagePolicy
metadata:
  name: microservice-demo
  namespace: flux-system
spec:
  imageRepositoryRef:
    name: microservice-demo
  policy:
    semver:
      range: ">=1.0.0"
  filterTags:
    pattern: "^v[0-9]+"

---
# ImageUpdateAutomation
apiVersion: image.toolkit.fluxcd.io/v1beta2
kind: ImageUpdateAutomation
metadata:
  name: microservice-demo
  namespace: flux-system
spec:
  interval: 30m
  sourceRef:
    kind: GitRepository
    name: flux-system
  git:
    checkout:
      ref:
        branch: main
    commit:
      author:
        email: fluxcdbot@company.com
        name: fluxcdbot
      messageTemplate: |
        Automated image update for microservice-demo

        Images:
        {{- range .Changed.Images }}
        - {{ .OldValue }} -> {{ .NewValue }}
        {{- end }}
    push:
      branch: main
  update:
    path: "./apps"
    strategy: Setters
```

### Demonstração de atualização automática

#### Cenário 1: Atualização de versão da aplicação

```bash
# Desenvolvedor faz push de nova versão
git tag v1.0.1
git push origin v1.0.1

# CI constrói e faz push de nova imagem
# FluxCD detecta nova imagem e atualiza manifesto automaticamente
# Kubernetes faz rollout da nova versão
```

#### Cenário 2: Mudança de configuração

```bash
# Editar valores no repositório Git
vim apps/production/microservice-patch.yaml

# Alterar contagem de replicas
spec:
  values:
    replicaCount: 10

git commit -am "Scale up production replicas"
git push origin main

# FluxCD detecta mudança e aplica nova configuração
```

#### Cenário 3: Rollback de emergência

```bash
# Suspender automação
flux suspend image update microservice-demo

# Rollback para versão anterior
flux create image policy microservice-demo \
  --image-ref=microservice-demo \
  --select-semver="1.0.0"

# Ou usar rollback do Helm
helm rollback microservice-demo -n microservice-demo

# Retomar automação quando pronto
flux resume image update microservice-demo
```

## Parte 4: Diagramas de arquitetura

### Como Helm gerencia releases no Kubernetes

```
┌─────────────────┐
│   Helm Client   │
│                 │
│  helm install   │
│  helm upgrade   │
│  helm rollback  │
└────────┬────────┘
         │
         v
┌─────────────────┐
│  Helm Library   │
│                 │
│ • Template      │
│ • Values Merge  │
│ • Validation    │
└────────┬────────┘
         │
         v
┌─────────────────┐
│ Kubernetes API  │
│                 │
│ • Apply Manifests│
│ • Store Secrets │
│ • Track Status  │
└────────┬────────┘
         │
         v
┌─────────────────────────────┐
│     Kubernetes Cluster       │
│                              │
│ ┌──────────────────────────┐ │
│ │  Namespace: default      │ │
│ │                          │ │
│ │  • Deployment           │ │
│ │  • Service              │ │
│ │  • ConfigMap            │ │
│ │  • Secret (Release)     │ │
│ └──────────────────────────┘ │
└──────────────────────────────┘
```

### Como FluxCD monitora Git e aplica mudanças

```
┌──────────────┐     ┌──────────────┐
│     Git      │     │   Registry   │
│  Repository  │     │   (Docker)   │
└──────┬───────┘     └──────┬───────┘
       │                     │
       │ Poll/Webhook        │ Scan
       │                     │
       v                     v
┌──────────────────────────────────┐
│         Source Controller        │
│  • GitRepository                 │
│  • HelmRepository                │
│  • OCIRepository                 │
└────────────┬─────────────────────┘
             │
             │ Artifacts
             │
             v
┌──────────────────────────────────┐
│       Kustomize Controller       │
│  • Build manifests               │
│  • Apply resources               │
│  • Drift detection               │
└──────────────────────────────────┘
             │
┌──────────────────────────────────┐
│         Helm Controller          │
│  • Process HelmRelease           │
│  • Manage chart lifecycle        │
│  • Handle values                 │
└──────────────────────────────────┘
             │
             v
┌──────────────────────────────────┐
│      Kubernetes Cluster          │
│                                  │
│  • Deployments                   │
│  • Services                      │
│  • ConfigMaps                    │
│  • Secrets                       │
└──────────────────────────────────┘
```

### Fluxo completo de CI/CD com GitOps

```
Developer                CI/CD Pipeline              GitOps Repository
    │                          │                            │
    │ Push Code               │                            │
    ├────────────────────────>│                            │
    │                          │                            │
    │                     Build & Test                     │
    │                          ├──────┐                    │
    │                          │      │                    │
    │                          │<─────┘                    │
    │                          │                            │
    │                    Push Container                    │
    │                          ├─────────┐                 │
    │                          │         │                 │
    │                          │         v                 │
    │                          │    Container              │
    │                          │    Registry               │
    │                          │         │                 │
    │                          │<────────┘                 │
    │                          │                            │
    │                    Update Manifest                   │
    │                          ├────────────────────────────>
    │                          │                            │
    │                          │                            │

                              FluxCD Controllers

GitOps Repository          Source Controller         Kubernetes Cluster
       │                          │                         │
       │     Poll for Changes    │                         │
       │<─────────────────────────│                         │
       │                          │                         │
       │     Return Artifacts    │                         │
       ├─────────────────────────>│                         │
       │                          │                         │
       │                    Helm Controller                │
       │                          ├──────┐                 │
       │                          │      │                 │
       │                          │      v                 │
       │                          │  Render Charts         │
       │                          │      │                 │
       │                          │<─────┘                 │
       │                          │                         │
       │                  Kustomize Controller             │
       │                          ├──────┐                 │
       │                          │      │                 │
       │                          │      v                 │
       │                          │  Apply Manifests       │
       │                          │      │                 │
       │                          │<─────┘                 │
       │                          │                         │
       │                     Deploy to Cluster             │
       │                          ├─────────────────────────>
       │                          │                         │
```

## Parte 5: Troubleshooting comum

### Troubleshooting Helm

#### Release travada em pending-install/pending-upgrade

**Problema**: Release fica em estado pendente após interrupção ou timeout.

**Solução**:

```bash
# Verificar status
helm status <release-name> -n <namespace>

# Fazer rollback
helm rollback <release-name> <revision-number> -n <namespace>

# Para primeira instalação sem histórico
helm uninstall <release-name> -n <namespace>

# Deletar secret do Helm diretamente (usar com cautela)
kubectl get secrets -A | grep <release-name>
kubectl delete secret <helm-secret> -n <namespace>
```

#### Erros de renderização de template

**Debugging essencial**:

```bash
helm lint <chart-path>                    # Análise estática
helm template <chart> --debug             # Renderização local
helm install --dry-run --debug <chart>    # Validação contra cluster
helm template <chart> --validate --debug  # Com validação de schema
```

#### Valores não sendo aplicados

**Verificação de valores efetivos**:

```bash
helm get values <release-name> -n <namespace>
helm template <chart> -f values.yaml --debug
helm upgrade <release> <chart> --set key=value --dry-run --debug
```

#### Falhas de hooks

```bash
# Verificar status do hook
kubectl describe pod <hook-pod> -n <namespace>

# Deletar hooks falhados
kubectl delete job <hook-job> -n <namespace>

# Desabilitar hooks para debug
helm install <chart> --no-hooks
```

### Troubleshooting FluxCD

#### Falhas de reconciliação

**Sintomas**: Kustomizations mostram status "Unknown" com "Reconciliation in progress"

**Soluções**:

```bash
# Forçar reconciliação
flux reconcile kustomization <name> --with-source

# Suspender e retomar
flux suspend kustomization <name>
flux resume kustomization <name>

# Verificar eventos e logs
kubectl describe kustomization <name> -n flux-system
flux logs --all-namespaces --level=error
```

#### Erros de "Source not ready"

```bash
# Verificar status do repositório
flux get sources git -A

# Reconciliar fonte
flux reconcile source git <repo-name>

# Verificar descrição detalhada
kubectl describe gitrepository <name> -n flux-system
```

#### Problemas de autenticação

**Para repositórios Git**:

```bash
# Recriar credenciais SSH
kubectl create secret generic git-auth \
  --from-file=identity=/path/to/private-key \
  --from-file=known_hosts=/path/to/known_hosts \
  -n flux-system

# Para HTTPS
kubectl create secret generic git-auth \
  --from-literal=username=<username> \
  --from-literal=password=<token> \
  -n flux-system
```

#### Falhas de instalação HelmRelease

**Processo de debugging**:

```bash
# Verificar status
flux get helmreleases -A

# Examinar eventos
kubectl describe helmrelease <name> -n <namespace>

# Verificar recursos subjacentes
kubectl get helmcharts -A
kubectl get pods -l app.kubernetes.io/instance=<release>
```

#### Automação de imagem não funcionando

```bash
# Verificar componentes
flux get image repository
flux get image policy

# Verificar status de commit
flux get image update

# Verificar permissões de escrita Git
flux check --components image-reflector-controller,image-automation-controller
```

### Monitoramento e observabilidade

#### Comandos essenciais de monitoramento

```bash
# Verificar saúde geral
flux check

# Obter recursos falhando
flux get all -A --status-selector ready=false

# Monitorar eventos
kubectl get events -n flux-system --field-selector type=Warning

# Acompanhar status de reconciliação
flux logs --follow --level=info
```

#### Métricas importantes

- `gotk_reconcile_condition`: Status de prontidão dos CRs Flux
- `controller_runtime_reconcile_total`: Contadores de reconciliação
- `gotk_reconcile_duration_seconds`: Timing de reconciliação

## Parte 6: Comparações com outras ferramentas

### FluxCD vs ArgoCD

| **Aspecto**              | **FluxCD**                                    | **ArgoCD**                                        |
| ------------------------ | --------------------------------------------- | ------------------------------------------------- |
| **Arquitetura**          | Abordagem toolkit com controladores modulares | Plataforma de aplicação completa                  |
| **UI**                   | CLI-first, UI web Capacitor opcional          | UI web completa com visualização em tempo real    |
| **Curva de aprendizado** | Moderada, próxima a conceitos Kubernetes      | Mais fácil, abstrações de alto nível              |
| **Multi-tenancy**        | Usa RBAC e namespaces Kubernetes              | RBAC integrado com SSO                            |
| **Escalabilidade**       | Lida com "dezenas de milhares" de apps        | Boa escalabilidade, limitações de UI em 3-5k apps |
| **Personalização**       | Design de toolkit altamente extensível        | Personalização limitada, mais opinativo           |

**Quando escolher FluxCD:**

- Preferência por abordagens Kubernetes-nativas
- Necessidade de personalização extensiva
- Construção de ferramentas ou plataformas customizadas
- Ambientes air-gapped ou com recursos limitados

**Quando escolher ArgoCD:**

- Necessidade de UI web rica para colaboração
- Setup rápido com configuração mínima
- Gerenciamento complexo multi-cluster
- Equipes preferem gerenciamento visual de deployment

### Helm vs Kustomize

| **Aspecto**                 | **Helm**                                   | **Kustomize**                       |
| --------------------------- | ------------------------------------------ | ----------------------------------- |
| **Abordagem**               | Engine de templating com Go templates      | Sistema de overlay e patching       |
| **Complexidade**            | Curva de aprendizado maior                 | Abordagem mais simples, declarativa |
| **Gerenciamento de estado** | Rastreia releases com histórico            | Stateless, sem conceito de release  |
| **Empacotamento**           | Charts são pacotes completos reutilizáveis | Sem empacotamento nativo            |
| **Ecossistema**             | Grande repositório de charts               | Integrado ao kubectl                |

**Quando usar Helm:**

- Empacotamento e distribuição de aplicações
- Aplicações complexas com muitas opções
- Necessidade de gerenciamento de ciclo de vida
- Compartilhamento entre organizações

**Quando usar Kustomize:**

- Gerenciamento de configuração específica por ambiente
- Customizações simples baseadas em overlay
- Preferência por YAML simples sem templating
- Integração nativa com kubectl

**Usando ambos juntos:**

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: app
spec:
  chart:
    spec:
      chart: myapp
  postRenderers:
    - kustomize:
        patches:
          - target:
              kind: Deployment
            patch: |
              - op: replace
                path: /spec/replicas
                value: 5
```

## Melhores práticas e recomendações

### Estrutura de repositório

```
├── clusters/           # Configuração específica do cluster
├── infrastructure/     # Controllers e configurações base
└── apps/              # Aplicações
    ├── base/          # Configuração base
    ├── staging/       # Overlays de staging
    └── production/    # Overlays de produção
```

### Gerenciamento de secrets

- Use Sealed Secrets, SOPS ou External Secrets Operator
- Nunca commite secrets em texto plano
- Implemente políticas de rotação
- Use service accounts com permissões mínimas

### Segurança

**Para FluxCD:**

- Use RBAC com menor privilégio
- Habilite assinatura de commits Git (GPG)
- Implemente network policies
- Atualizações regulares de segurança

**Para Helm:**

- Execute containers como non-root
- Implemente securityContext apropriado
- Evite secrets hardcoded
- Use gerenciamento externo de secrets

### Performance e escalabilidade

**Ajuste de controladores FluxCD:**

```yaml
args:
  - --events-addr=http://notification-controller/
  - --watch-all-namespaces=false
  - --log-level=info
  - --concurrent=10
  - --kube-api-qps=50
  - --kube-api-burst=100
resources:
  limits:
    cpu: 1000m
    memory: 1Gi
  requests:
    cpu: 100m
    memory: 64Mi
```

**Configuração eficiente de HelmRelease:**

```yaml
spec:
  interval: 10m # Intervalo razoável
  timeout: 5m # Previne travamento
  install:
    crds: CreateReplace
    remediation:
      retries: 3
  upgrade:
    crds: CreateReplace
    remediation:
      retries: 3
      strategy: rollback
```

## Conclusão

A combinação de Kubernetes, Helm e FluxCD oferece uma stack poderosa para implementar GitOps em ambientes cloud native. **Helm** simplifica o empacotamento e gerenciamento de aplicações complexas através de charts reutilizáveis e templating flexível. **FluxCD** automatiza a entrega contínua através de princípios GitOps, mantendo clusters sincronizados com repositórios Git como fonte única de verdade. Juntas, essas ferramentas permitem que equipes de engenharia implementem pipelines de deployment automatizados, seguros e escaláveis.

Os principais benefícios desta abordagem incluem **auditabilidade completa** através do histórico Git, **rollbacks automáticos** em caso de falha, **detecção e correção de drift** para manter consistência, **multi-tenancy nativo** com isolamento adequado, e **automação end-to-end** desde o código até produção. Para organizações adotando Kubernetes, dominar estas ferramentas é essencial para alcançar excelência operacional em ambientes cloud native.

### Próximos passos recomendados

1. **Implemente um ambiente de teste** com FluxCD bootstrap
2. **Migre uma aplicação simples** para Helm chart
3. **Configure automação de imagem** para uma aplicação
4. **Estabeleça práticas de segurança** com SOPS ou Sealed Secrets
5. **Implemente monitoramento** com Prometheus e Grafana
6. **Desenvolva runbooks** para cenários comuns de troubleshooting

Esta apresentação forneceu uma base sólida para implementar GitOps com Helm e FluxCD. O sucesso na adoção depende de prática contínua, automação incremental e evolução gradual das práticas de entrega contínua.
