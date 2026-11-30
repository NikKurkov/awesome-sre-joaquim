# Awesome Site Reliability Engineering [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

<div align="center">
  <img src="assets/sre-logo.svg" alt="Awesome SRE Logo" width="200">
  <br>
  <strong>Uma lista curada dos melhores recursos sobre Site Reliability Engineering</strong>
  <br>
  <em>Focado em Open Source, recursos gratuitos e conhecimento acessível</em>
</div>

---

## 📖 O que é Site Reliability Engineering?

> "Fundamentalmente, é o que acontece quando você pede a um engenheiro de software para projetar uma função de operações." - **Ben Treynor Sloss**, VP Google Engineering, fundador do Google SRE

Site Reliability Engineering (SRE) é uma disciplina que incorpora aspectos de engenharia de software e os aplica a problemas de infraestrutura e operações. O objetivo principal é criar sistemas de software escaláveis e altamente confiáveis.

---

## 🤝 Contribuindo

Por favor, leia as [diretrizes de contribuição](CONTRIBUTING.md) antes de enviar um Pull Request. Contribuições são sempre bem-vindas!

---

## 📚 Índice

- [Cultura SRE](#-cultura-sre)
- [Fundamentos e Conceitos](#-fundamentos-e-conceitos)
- [Educação e Aprendizado](#-educação-e-aprendizado)
- [Livros Gratuitos](#-livros-gratuitos)
- [Cursos e Certificações](#-cursos-e-certificações)
- [SLIs, SLOs e SLAs](#-slis-slos-e-slas)
- [Monitoramento e Observabilidade](#-monitoramento-e-observabilidade)
- [Incident Management e On-Call](#-incident-management-e-on-call)
- [Post-Mortems e Blameless Culture](#-post-mortems-e-blameless-culture)
- [Chaos Engineering](#-chaos-engineering)
- [Capacity Planning](#-capacity-planning)
- [Confiabilidade e Resiliência](#-confiabilidade-e-resiliência)
- [Performance Engineering](#-performance-engineering)
- [Automação e Toil](#-automação-e-toil)
- [Ferramentas Open Source](#-ferramentas-open-source)
- [Infrastructure as Code](#-infrastructure-as-code)
- [Kubernetes e Cloud Native](#-kubernetes-e-cloud-native)
- [Programação para SRE](#-programação-para-sre)
- [Contratação e Carreira](#-contratação-e-carreira)
- [Blogs e Sites](#-blogs-e-sites)
- [Newsletters](#-newsletters)
- [Podcasts](#-podcasts)
- [Vídeos e Canais](#-vídeos-e-canais)
- [Conferências e Meetups](#-conferências-e-meetups)
- [Comunidades](#-comunidades)
- [Templates e Checklists](#-templates-e-checklists)
- [Case Studies](#-case-studies)

---

## 🎯 Cultura SRE

### Artigos Fundamentais
- [What is Site Reliability Engineering?](https://sre.google/in-conversation/) - Entrevista com Ben Treynor Sloss sobre a origem do SRE
- [Keys To SRE](https://www.usenix.org/conference/srecon14/technical-sessions/presentation/keys-sre) - Palestra fundamental de Ben Treynor
- [Google SRE Resources](https://sre.google/resources/) - Portal oficial de recursos do Google SRE
- [How Google Runs Production Systems](https://sre.google/sre-book/introduction/) - Introdução ao livro SRE do Google
- [SRE vs DevOps: What's the Difference?](https://cloud.google.com/blog/products/devops-sre/sre-vs-devops-competing-standards-or-close-friends) - Comparação entre SRE e DevOps

### SRE em Empresas
- [Site Reliability Engineering at Google](https://www.youtube.com/watch?v=d2wn_E1jxn4) 📹 - Como o Google faz SRE
- [Site Reliability Engineering at Netflix](https://www.youtube.com/watch?v=lZI51YzIgVE) 📹 - De Sysadmin para SRE Netflix
- [SRE at LinkedIn](https://engineering.linkedin.com/blog/2017/05/building-the-sre-culture-at-linkedin) - Construindo cultura SRE no LinkedIn
- [Site Reliability Engineering at Dropbox](https://www.youtube.com/watch?v=ggizCjUCCqE) 📹 - SRE no Dropbox
- [SRE at Facebook/Meta](https://engineering.fb.com/category/production-engineering/) - Production Engineering na Meta
- [Site Reliability Engineering at Uber](https://www.youtube.com/watch?v=qJnS-EfIIIE) 📹 - História do SRE na Uber
- [SRE at Spotify](https://engineering.atspotify.com/) - Blog de engenharia do Spotify
- [SRE at Twitter/X](https://blog.twitter.com/engineering) - Blog de engenharia do Twitter
- [SRE at Airbnb](https://medium.com/airbnb-engineering) - Blog de engenharia do Airbnb
- [How we do SRE at GitLab](https://about.gitlab.com/handbook/engineering/infrastructure/) - Handbook público do GitLab

### Cultura e Mindset
- [Hope Is Not a Strategy](https://sre.google/sre-book/introduction/) - Princípio fundamental do SRE
- [Toil: A Word Every Engineer Should Know](https://sre.google/sre-book/eliminating-toil/) - Entendendo e eliminando toil
- [The Softer Side of DevOps](https://www.youtube.com/watch?v=ry51Llzil1I) 📹 - Aspectos humanos do DevOps/SRE
- [SRE Cultural Values](https://sre.google/sre-book/being-an-sre/) - Valores culturais do SRE
- [Blameless Culture](https://sre.google/sre-book/postmortem-culture/) - Cultura sem culpa

---

## 📘 Fundamentos e Conceitos

### Pirâmide de Necessidades SRE
- [Dickerson's Hierarchy of Reliability](https://sre.google/sre-book/part-III-practices/) - A hierarquia de confiabilidade
- [Practical Applications of the Dickerson Pyramid](https://www.youtube.com/watch?v=xWAfTAu0Mww) 📹 - Aplicações práticas

### Conceitos Core
- [The Four Golden Signals](https://sre.google/sre-book/monitoring-distributed-systems/#xref_monitoring_golden-signals) - Latência, Tráfego, Erros, Saturação
- [Error Budgets](https://sre.google/sre-book/embracing-risk/) - Orçamentos de erro
- [Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) - SLOs explicados
- [Eliminating Toil](https://sre.google/sre-book/eliminating-toil/) - Automatizando trabalho repetitivo
- [Release Engineering](https://sre.google/sre-book/release-engineering/) - Engenharia de releases

### Artigos Técnicos
- [The Production Environment at Google](https://sre.google/sre-book/production-environment/) - Ambiente de produção do Google
- [Distributed Systems at Google](https://sre.google/sre-book/managing-machines/) - Sistemas distribuídos
- [Simplicity: A Prerequisite for Reliability](https://sre.google/sre-book/simplicity/) - Simplicidade e confiabilidade

---

## 🎓 Educação e Aprendizado

### Cursos Gratuitos Online
- [School of SRE by LinkedIn](https://linkedin.github.io/school-of-sre/) - 🌟 Currículo completo e gratuito de SRE
- [Google Cloud - SRE Fundamentals](https://www.coursera.org/learn/site-reliability-engineering-slos) - Curso no Coursera (audit gratuito)
- [Intro to DevOps - Udacity](https://www.udacity.com/course/intro-to-devops--ud611) - Fundamentos de DevOps
- [edX - Introduction to DevOps](https://www.edx.org/learn/devops) - Cursos gratuitos de DevOps
- [AWS Training - Free Digital Courses](https://aws.amazon.com/training/digital/) - Treinamentos AWS gratuitos
- [Microsoft Learn - DevOps](https://learn.microsoft.com/en-us/training/paths/evolve-your-devops-practices/) - Trilha DevOps Microsoft
- [Linux Foundation - Free Courses](https://training.linuxfoundation.org/resources/free-courses/) - Cursos gratuitos Linux Foundation

### Tutoriais Práticos
- [Incident Management Training: Wheel of Misfortune](https://dastergon.gr/wheel-of-misfortune/) - Simulador de incidentes
- [Kubernetes the Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) - Aprenda K8s da forma difícil
- [SRE Classroom: Distributed PubSub](https://sre.google/resources/practices-and-processes/sre-classroom/) - Workshop prático
- [Chaos Engineering Bootcamp](https://github.com/chaos-eng/chaos-bootcamp) - Bootcamp de Chaos Engineering

### Roadmaps
- [SRE Roadmap](https://roadmap.sh/devops) - Roadmap visual para DevOps/SRE
- [Platform Engineering Roadmap](https://github.com/cncf/glossary) - Glossário CNCF

### Certificações Relevantes
- [Certified Kubernetes Administrator (CKA)](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)
- [AWS Certified SysOps Administrator](https://aws.amazon.com/certification/certified-sysops-admin-associate/)
- [Google Cloud Professional Cloud DevOps Engineer](https://cloud.google.com/certification/cloud-devops-engineer)
- [HashiCorp Certified: Terraform Associate](https://www.hashicorp.com/certification/terraform-associate)

---

## 📚 Livros Gratuitos

### Livros do Google (100% Gratuitos)
- [Site Reliability Engineering](https://sre.google/sre-book/table-of-contents/) - 🌟 O livro definitivo de SRE
- [The Site Reliability Workbook](https://sre.google/workbook/table-of-contents/) - 🌟 Workbook prático
- [Building Secure & Reliable Systems](https://sre.google/books/building-secure-reliable-systems/) - Segurança e confiabilidade

### Livros Gratuitos da O'Reilly
- [Chaos Engineering](https://www.oreilly.com/library/view/chaos-engineering/9781492043850/) - Chaos Engineering (disponível com trial)
- [Observability Engineering](https://www.oreilly.com/library/view/observability-engineering/9781492076438/) - Observabilidade
- [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) - Monitoramento
- [The Human Side of Postmortems](https://www.oreilly.com/library/view/the-human-side/9781492048985/) - Post-mortems

### Outros Livros Gratuitos
- [Kubernetes Up & Running](https://azure.microsoft.com/en-us/resources/kubernetes-up-and-running/) - K8s gratuito pela Microsoft
- [The Phoenix Project](https://itrevolution.com/product/the-phoenix-project/) - Romance sobre DevOps (capítulos gratuitos)
- [Production-Ready Microservices](https://www.oreilly.com/library/view/production-ready-microservices/9781491965962/)

---

## 📜 Cursos e Certificações

### Plataformas com Conteúdo Gratuito
- [KodeKloud - Free Labs](https://kodekloud.com/courses/labs-cka-certified-kubernetes-administrator/) - Labs gratuitos de K8s
- [Katacoda Scenarios](https://www.katacoda.com/courses) - Cenários interativos
- [Play with Docker](https://labs.play-with-docker.com/) - Playground Docker gratuito
- [Play with Kubernetes](https://labs.play-with-k8s.com/) - Playground K8s gratuito
- [Killercoda](https://killercoda.com/) - Cenários interativos (sucessor do Katacoda)

### YouTube - Séries Educacionais
- [TechWorld with Nana](https://www.youtube.com/c/TechWorldwithNana) - 📹 DevOps e K8s tutorials
- [That DevOps Guy](https://www.youtube.com/c/MarcelDempers) - 📹 Tutoriais avançados
- [DevOps Directive](https://www.youtube.com/c/DevOpsDirective) - 📹 Tutoriais práticos
- [freeCodeCamp DevOps](https://www.youtube.com/watch?v=Xrgk023l4lI) - 📹 Cursos completos

---

## 📊 SLIs, SLOs e SLAs

### Documentação Oficial
- [SRE Fundamentals: SLIs, SLAs and SLOs](https://cloud.google.com/blog/products/devops-sre/sre-fundamentals-slis-slas-and-slos) - Fundamentos
- [Implementing SLOs](https://sre.google/workbook/implementing-slos/) - Implementação prática
- [Setting SLOs: a step-by-step guide](https://cloud.google.com/blog/products/management-tools/practical-guide-to-setting-slos) - Guia passo a passo

### Artigos e Tutoriais
- [The Art of SLOs](https://sre.google/resources/practices-and-processes/art-of-slos/) - Workshop do Google
- [Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/) - Alertas baseados em SLO
- [SLO Alerting for Mortals](https://ervinbarta.com/2021/10/19/slo-alerting-for-mortals/) - Alertas simplificados
- [Error Budget Policy](https://sre.google/workbook/error-budget-policy/) - Políticas de error budget
- [Consequences of SLO violations](https://cloud.google.com/blog/products/devops-sre/consequences-of-slo-violations-cre-life-lessons)

### Ferramentas
- [OpenSLO](https://openslo.com/) - 🌟 Especificação open-source para SLOs
- [Sloth](https://github.com/slok/sloth) - Gerador de SLOs para Prometheus
- [Pyrra](https://github.com/pyrra-dev/pyrra) - SLOs com Prometheus
- [SLO Generator](https://github.com/google/slo-generator) - Ferramenta do Google
- [Availability Calculator](https://availability.sre.xyz/) - Calculadora de disponibilidade
- [Error Budget Calculator](https://dastergon.gr/error-budget-calculator/) - Calculadora de error budget

---

## 📈 Monitoramento e Observabilidade

### Os 4 Golden Signals
1. **Latency** - Tempo para atender uma requisição
2. **Traffic** - Demanda no sistema
3. **Errors** - Taxa de requisições com falha
4. **Saturation** - Quão "cheio" o sistema está

### Ferramentas Open Source de Monitoramento

#### Métricas
- [Prometheus](https://prometheus.io/) - 🌟 Sistema de monitoramento e alertas
  - [Documentação](https://prometheus.io/docs/introduction/overview/)
  - [Best Practices](https://prometheus.io/docs/practices/naming/)
- [Grafana](https://grafana.com/oss/) - 🌟 Visualização e dashboards
  - [Grafana Dashboards](https://grafana.com/grafana/dashboards/) - Dashboards prontos
- [VictoriaMetrics](https://victoriametrics.com/) - Time series DB de alta performance
- [Thanos](https://thanos.io/) - Prometheus de longa duração e alta disponibilidade
- [Cortex](https://cortexmetrics.io/) - Prometheus multi-tenant escalável
- [Mimir](https://grafana.com/oss/mimir/) - Backend de métricas da Grafana

#### Logs
- [Loki](https://grafana.com/oss/loki/) - 🌟 Agregação de logs inspirada no Prometheus
- [Elasticsearch](https://www.elastic.co/elasticsearch/) - Search engine para logs
- [Fluentd](https://www.fluentd.org/) - Coletor de logs unificado
- [Fluent Bit](https://fluentbit.io/) - Coletor leve de logs
- [Vector](https://vector.dev/) - Pipeline de observabilidade de alta performance

#### Traces
- [Jaeger](https://www.jaegertracing.io/) - 🌟 Distributed tracing
- [Zipkin](https://zipkin.io/) - Distributed tracing system
- [OpenTelemetry](https://opentelemetry.io/) - 🌟 Framework de observabilidade unificado

#### Plataformas Completas
- [Signoz](https://signoz.io/) - 🌟 APM open-source (alternativa ao DataDog)
- [Uptrace](https://uptrace.dev/) - APM com OpenTelemetry
- [Hyperdx](https://github.com/hyperdxio/hyperdx) - Plataforma de observabilidade open-source

#### Monitoramento externo
- [SiteWatcher](https://github.com/NikKurkov/sitewatcher) - Monitoramento auto-hospedado de disponibilidade, TLS e vencimento de domínios

### Artigos sobre Observabilidade
- [My Philosophy on Alerting](https://docs.google.com/document/d/199PqyG3UsyXlwieHaqbGiWVa8eMWi8zzAn0YfcApr8Q/preview) - Rob Ewaschuk
- [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) - Capítulo do livro SRE
- [Observability vs Monitoring](https://thenewstack.io/monitoring-vs-observability-whats-the-difference/)
- [The 3 Pillars of Observability](https://www.oreilly.com/library/view/distributed-systems-observability/9781492033431/ch04.html)

---

## 🚨 Incident Management e On-Call

### Guias e Handbooks
- [PagerDuty Incident Response Guide](https://response.pagerduty.com/) - 🌟 Guia completo e gratuito
- [Atlassian Incident Management Handbook](https://www.atlassian.com/incident-management/handbook) - Handbook Atlassian
- [The On-Call Handbook](https://github.com/alicegoldfuss/oncall-handbook) - 🌟 Handbook open-source
- [GitLab Incident Management](https://about.gitlab.com/handbook/engineering/infrastructure/incident-management/) - Processo do GitLab

### Artigos Fundamentais
- [Being an On-Call Engineer](https://sre.google/sre-book/being-on-call/) - Perspectiva Google SRE
- [Incident Management at Google](https://sre.google/sre-book/managing-incidents/) - Como o Google gerencia incidentes
- [Emergency Response](https://sre.google/sre-book/emergency-response/) - Resposta a emergências
- [On-Call Doesn't Have to Suck](https://medium.com/@copyconstruct/on-call-b0bd8c5ea4e0) - Cindy Sridharan
- [Avoiding Burnout for SREs](https://www.squadcast.com/blog/how-to-avoid-on-call-burnout)

### Ferramentas Open Source
- [Oncall by LinkedIn](https://github.com/linkedin/oncall) - Gerenciamento de on-call
- [Dispatch by Netflix](https://github.com/Netflix/dispatch) - 🌟 Gerenciamento de incidentes
- [Response by Monzo](https://github.com/monzo/response) - Gerenciamento de incidentes Slack
- [Grafana OnCall](https://grafana.com/oss/oncall/) - On-call management open-source
- [Keep](https://github.com/keephq/keep) - Plataforma de alerting open-source

### Templates de Runbooks
- [Runbook Template](https://github.com/SkeltonThatcher/run-book-template) - Template de runbook
- [Incident Response Template](https://github.com/pagerduty/incident-response-docs) - Templates PagerDuty

---

## 📝 Post-Mortems e Blameless Culture

### Filosofia e Cultura
- [Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/) - 🌟 Cultura de post-mortem
- [Blameless PostMortems and a Just Culture](https://www.etsy.com/codeascraft/blameless-postmortems) - Etsy
- [The Infinite Hows](https://www.oreilly.com/radar/the-infinite-hows/) - Além dos "5 Whys"

### Templates e Guias
- [Postmortem Templates Collection](https://github.com/dastergon/postmortem-templates) - 🌟 Coleção de templates
- [Google Postmortem Template](https://sre.google/sre-book/example-postmortem/) - Exemplo do Google
- [Etsy Debriefing Guide](https://www.etsy.com/codeascraft/debriefing-facilitation-guide/) - Guia de facilitação

### Coleções de Post-Mortems
- [Collection of Post-Mortems](https://github.com/danluu/post-mortems) - 🌟 Coleção de post-mortems públicos
- [Kubernetes Failure Stories](https://k8s.af/) - Histórias de falhas em K8s
- [SRE Horror Stories](https://github.com/hjacobs/kubernetes-failure-stories) - Histórias de falhas

### Ferramentas
- [Jeli](https://www.jeli.io/) - Análise de incidentes (tem tier gratuito)
- [Incident.io](https://incident.io/) - Gerenciamento de incidentes

---

## 🔥 Chaos Engineering

### Princípios e Filosofia
- [Principles of Chaos Engineering](https://principlesofchaos.org/) - 🌟 Princípios fundamentais
- [Chaos Engineering Book](https://www.oreilly.com/library/view/chaos-engineering/9781492043850/) - Livro O'Reilly

### Ferramentas Open Source
- [Chaos Monkey](https://github.com/Netflix/chaosmonkey) - 🌟 Ferramenta original da Netflix
- [Litmus](https://litmuschaos.io/) - 🌟 Chaos Engineering para Kubernetes
- [Chaos Mesh](https://chaos-mesh.org/) - 🌟 Plataforma de Chaos para K8s
- [Gremlin Free](https://www.gremlin.com/free/) - Tier gratuito do Gremlin
- [Pumba](https://github.com/alexei-led/pumba) - Chaos testing para Docker
- [PowerfulSeal](https://github.com/powerfulseal/powerfulseal) - Chaos testing para K8s
- [Toxiproxy](https://github.com/Shopify/toxiproxy) - Proxy para simular condições de rede
- [ChaosBlade](https://github.com/chaosblade-io/chaosblade) - Ferramenta de chaos da Alibaba
- [Steadybit](https://steadybit.com/) - Plataforma de chaos (tier gratuito)

### Artigos e Tutoriais
- [Chaos Engineering Resources](https://github.com/dastergon/awesome-chaos-engineering) - 🌟 Lista curada
- [Getting Started with Chaos Engineering](https://www.gremlin.com/community/tutorials/chaos-engineering-the-history-principles-and-practice/)
- [GameDay: Creating Resilient Teams](https://www.gremlin.com/community/tutorials/how-to-run-a-gameday/)

---

## 📐 Capacity Planning

### Artigos e Guias
- [Capacity Planning](https://sre.google/sre-book/software-engineering-in-sre/) - Capítulo do livro SRE
- [How do you do Capacity Planning?](https://jvns.ca/blog/2016/03/20/how-do-you-do-capacity-planning/) - Julia Evans
- [Intent-based Capacity Planning](https://cloud.google.com/blog/products/management-tools/a-guide-to-automated-capacity-management)

### Ferramentas
- [Kubernetes HPA](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) - Auto-scaling horizontal
- [KEDA](https://keda.sh/) - Event-driven autoscaling
- [Vertical Pod Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler)

---

## 🛡️ Confiabilidade e Resiliência

### Padrões de Resiliência
- [Release It!](https://pragprog.com/titles/mnee2/release-it-second-edition/) - Padrões de estabilidade
- [Circuit Breaker Pattern](https://martinfowler.com/bliki/CircuitBreaker.html) - Martin Fowler
- [Bulkhead Pattern](https://docs.microsoft.com/en-us/azure/architecture/patterns/bulkhead)
- [Retry Pattern](https://docs.microsoft.com/en-us/azure/architecture/patterns/retry)
- [Timeout Pattern](https://microservices.io/patterns/reliability/circuit-breaker.html)

### Production Readiness
- [Production Readiness Review](https://sre.google/sre-book/evolving-sre-engagement-model/) - Modelo do Google
- [Production Checklist](https://srcco.de/posts/web-service-on-kubernetes-production-checklist-2019.html) - Checklist para K8s
- [Production Readiness Spectrum](https://dastergon.gr/posts/2020/09/the-production-readiness-spectrum/)

### Artigos
- [Fail at Scale](https://queue.acm.org/detail.cfm?id=2839461) - Ben Maurer
- [10 Years of Crashing Google](https://www.usenix.org/conference/lisa15/conference-program/presentation/krishnan)
- [Resilience Engineering](https://queue.acm.org/detail.cfm?id=2371297)

---

## ⚡ Performance Engineering

### Recursos Fundamentais
- [Brendan Gregg's Website](https://www.brendangregg.com/) - 🌟 O guru de performance
- [Performance Checklists for SREs](https://www.brendangregg.com/blog/2016-05-04/srecon2016-perf-checklists-for-sres.html)
- [Systems Performance Book](https://www.brendangregg.com/systems-performance-2nd-edition-book.html)

### Ferramentas de Performance
- [perf](https://perf.wiki.kernel.org/index.php/Main_Page) - Linux profiling
- [BPF/eBPF Tools](https://github.com/iovisor/bcc) - Performance observability
- [Flame Graphs](https://www.brendangregg.com/flamegraphs.html) - Visualização de CPU
- [pprof](https://github.com/google/pprof) - Profiling tool do Google
- [Apache Benchmark](https://httpd.apache.org/docs/2.4/programs/ab.html) - Load testing simples
- [wrk](https://github.com/wg/wrk) - HTTP benchmarking tool
- [k6](https://k6.io/) - 🌟 Load testing moderno e scriptável
- [Locust](https://locust.io/) - Load testing em Python
- [Vegeta](https://github.com/tsenart/vegeta) - HTTP load testing

---

## 🤖 Automação e Toil

### Conceitos
- [Eliminating Toil](https://sre.google/sre-book/eliminating-toil/) - 🌟 Capítulo do livro SRE
- [Measuring Toil](https://sre.google/workbook/eliminating-toil/)
- [Identifying and Tracking Toil](https://cloud.google.com/blog/products/management-tools/identifying-and-tracking-toil-using-sre-principles)

### Ferramentas de Automação
- [Ansible](https://www.ansible.com/) - 🌟 Automação de configuração
  - [Ansible Galaxy](https://galaxy.ansible.com/) - Roles da comunidade
- [Terraform](https://www.terraform.io/) - 🌟 Infrastructure as Code
- [Pulumi](https://www.pulumi.com/) - IaC com linguagens de programação
- [Puppet](https://puppet.com/open-source/) - Configuration management
- [Chef](https://www.chef.io/) - Configuration management
- [SaltStack](https://saltproject.io/) - Automação e orquestração

---

## 🔧 Ferramentas Open Source

### Observabilidade Stack Completo
| Componente | Ferramenta | Descrição |
|-----------|------------|-----------|
| Métricas | [Prometheus](https://prometheus.io/) | Coleta e armazenamento de métricas |
| Visualização | [Grafana](https://grafana.com/) | Dashboards e visualização |
| Logs | [Loki](https://grafana.com/oss/loki/) | Agregação de logs |
| Traces | [Jaeger](https://www.jaegertracing.io/) | Distributed tracing |
| Alerting | [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) | Gerenciamento de alertas |

### Service Mesh
- [Istio](https://istio.io/) - 🌟 Service mesh completo
- [Linkerd](https://linkerd.io/) - Service mesh leve
- [Consul Connect](https://www.consul.io/docs/connect) - Service mesh do HashiCorp

### API Gateway
- [Kong](https://konghq.com/kong/) - API Gateway open-source
- [Traefik](https://traefik.io/) - Cloud-native edge router
- [NGINX](https://nginx.org/) - Web server e reverse proxy

### Secrets Management
- [HashiCorp Vault](https://www.vaultproject.io/) - 🌟 Gerenciamento de secrets
- [Mozilla SOPS](https://github.com/mozilla/sops) - Secrets encryption
- [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) - Secrets para K8s

### CI/CD
- [Jenkins](https://www.jenkins.io/) - Automação de CI/CD
- [GitLab CI](https://docs.gitlab.com/ee/ci/) - CI/CD integrado ao GitLab
- [GitHub Actions](https://github.com/features/actions) - CI/CD do GitHub
- [Argo CD](https://argoproj.github.io/cd/) - 🌟 GitOps para Kubernetes
- [Flux](https://fluxcd.io/) - GitOps toolkit
- [Tekton](https://tekton.dev/) - CI/CD cloud-native

### Feature Flags
- [Unleash](https://www.getunleash.io/) - Feature toggle open-source
- [Flagsmith](https://www.flagsmith.com/) - Feature flags open-source

---

## 🏗️ Infrastructure as Code

### Terraform
- [Terraform Documentation](https://www.terraform.io/docs)
- [Terraform Best Practices](https://www.terraform-best-practices.com/)
- [Awesome Terraform](https://github.com/shuaibiyy/awesome-terraform) - Lista curada
- [Terragrunt](https://terragrunt.gruntwork.io/) - Wrapper para Terraform

### Kubernetes Manifests
- [Helm](https://helm.sh/) - Package manager para K8s
- [Kustomize](https://kustomize.io/) - Customização de manifests
- [Jsonnet](https://jsonnet.org/) - Data templating language

### Policy as Code
- [Open Policy Agent](https://www.openpolicyagent.org/) - 🌟 Policy engine
- [Kyverno](https://kyverno.io/) - Policy engine para K8s
- [Checkov](https://www.checkov.io/) - Static analysis para IaC

---

## ☸️ Kubernetes e Cloud Native

### Documentação Oficial
- [Kubernetes Documentation](https://kubernetes.io/docs/home/)
- [CNCF Landscape](https://landscape.cncf.io/) - Mapa do ecossistema cloud native
- [CNCF Glossary](https://glossary.cncf.io/) - Glossário de termos

### Tutoriais Gratuitos
- [Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)
- [Kubernetes the Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way)
- [Learn Kubernetes](https://www.katacoda.com/courses/kubernetes) - Katacoda/Killercoda

### Ferramentas de Debugging
- [kubectl](https://kubernetes.io/docs/reference/kubectl/) - CLI do K8s
- [k9s](https://k9scli.io/) - 🌟 Terminal UI para K8s
- [Lens](https://k8slens.dev/) - IDE para K8s
- [Kubectx/Kubens](https://github.com/ahmetb/kubectx) - Troca rápida de contexto
- [stern](https://github.com/stern/stern) - Multi-pod log tailing
- [kube-ps1](https://github.com/jonmosco/kube-ps1) - Prompt customizado

### Segurança K8s
- [Falco](https://falco.org/) - Runtime security
- [Trivy](https://github.com/aquasecurity/trivy) - Vulnerability scanner
- [Kubescape](https://github.com/kubescape/kubescape) - Security scanner
- [kube-bench](https://github.com/aquasecurity/kube-bench) - CIS benchmark

---

## 💻 Programação para SRE

### Linguagens Recomendadas
- **Python** - Scripting, automação, análise
- **Go** - Ferramentas de infraestrutura, alta performance
- **Bash** - Scripts de sistema
- **SQL** - Queries e análise de dados

### Recursos de Aprendizado
- [Go for SREs](https://www.usenix.org/sites/default/files/conference/protected-files/srecon16_slides_hamilton.pdf) - PDF sobre Go para SRE
- [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/) - 🌟 Livro gratuito
- [The Linux Command Line](https://linuxcommand.org/tlcl.php) - Livro gratuito de Bash

### Bibliotecas Úteis
- [Prometheus Client Libraries](https://prometheus.io/docs/instrumenting/clientlibs/) - Instrumentação
- [OpenTelemetry SDKs](https://opentelemetry.io/docs/instrumentation/) - Telemetria

---

## 👔 Contratação e Carreira

### Preparação para Entrevistas
- [SRE Interview Preparation Guide](https://github.com/mxssl/sre-interview-prep-guide) - 🌟 Guia completo
- [System Design Primer](https://github.com/donnemartin/system-design-primer) - 🌟 Design de sistemas
- [Awesome System Design](https://github.com/madd86/awesome-system-design)
- [Engineering Manager SRE Interview Prep](https://danrl.com/blog/srm)

### Artigos sobre Carreira
- [How to Get Into SRE](https://blog.alicegoldfuss.com/how-to-get-into-sre/) - Alice Goldfuss
- [So You Want to Be an SRE?](https://hackernoon.com/so-you-want-to-be-an-sre-34e832357a8c)
- [SRE Career Path](https://www.linkedin.com/pulse/new-sre-team-anthony-caiafa/)

### Job Boards
- [SRE Jobs](https://www.srejobs.com/)
- [DevOps Jobs](https://www.devopsjobsite.com/)
- [RemoteOK - DevOps](https://remoteok.com/remote-devops-jobs)

---

## 📰 Blogs e Sites

### Blogs de Empresas
- [Google SRE Blog](https://sre.google/blog/) - 🌟 Blog oficial do Google SRE
- [Netflix Tech Blog](https://netflixtechblog.com/) - Engenharia Netflix
- [Uber Engineering](https://eng.uber.com/)
- [Spotify Engineering](https://engineering.atspotify.com/)
- [Airbnb Engineering](https://medium.com/airbnb-engineering)
- [Twitter Engineering](https://blog.twitter.com/engineering)
- [Meta/Facebook Engineering](https://engineering.fb.com/)
- [LinkedIn Engineering](https://engineering.linkedin.com/blog)
- [Dropbox Tech](https://dropbox.tech/)
- [GitHub Engineering](https://github.blog/category/engineering/)
- [Cloudflare Blog](https://blog.cloudflare.com/)
- [Stripe Engineering](https://stripe.com/blog/engineering)

### Blogs Pessoais
- [Brendan Gregg](https://www.brendangregg.com/) - Performance
- [Julia Evans](https://jvns.ca/) - 🌟 Explicações técnicas simples
- [Charity Majors](https://charity.wtf/) - Observabilidade
- [Cindy Sridharan](https://copyconstruct.medium.com/) - Sistemas distribuídos
- [Rachel by the Bay](https://rachelbythebay.com/w/) - SRE stories
- [High Scalability](http://highscalability.com/) - Arquiteturas escaláveis

### Sites de Referência
- [SRE.xyz](https://sre.xyz/) - Portal SRE
- [DevOps Topologies](https://web.devopstopologies.com/) - Estruturas de times
- [The Twelve-Factor App](https://12factor.net/) - 12 fatores para apps modernas

---

## 📧 Newsletters

- [SRE Weekly](https://sreweekly.com/) - 🌟 Newsletter semanal de SRE
- [DevOps Weekly](https://www.devopsweekly.com/) - Newsletter DevOps
- [KubeWeekly](https://www.cncf.io/kubeweekly/) - Newsletter Kubernetes
- [Monitoring Weekly](https://monitoring.love/) - Newsletter de monitoramento
- [Chaos Engineering Newsletter](https://chaosengineering.news/)
- [TLDR DevOps](https://tldr.tech/devops) - Resumo diário

---

## 🎧 Podcasts

- [Google SRE Prodcast](https://sre.google/prodcast/) - 🌟 Podcast oficial Google SRE
- [On-Call Nightmares](https://www.oncallnightmares.com/) - Histórias de on-call
- [Arrested DevOps](https://www.arresteddevops.com/) - Podcast de DevOps
- [The Ship Show](https://theshipshow.com/) - Build engineering
- [Software Engineering Daily](https://softwareengineeringdaily.com/) - Entrevistas técnicas
- [The Changelog](https://changelog.com/podcast) - Open source e desenvolvimento
- [Kubernetes Podcast](https://kubernetespodcast.com/) - Podcast oficial K8s
- [Screaming in the Cloud](https://www.lastweekinaws.com/podcast/screaming-in-the-cloud/)
- [DevOps Paradox](https://www.devopsparadox.com/)

---

## 📹 Vídeos e Canais

### Canais YouTube
- [Google Cloud Tech](https://www.youtube.com/googlecloudtech) - Conteúdo Google Cloud/SRE
- [CNCF](https://www.youtube.com/c/cloudnativefdn) - Cloud Native Computing Foundation
- [DevOps Conference](https://www.youtube.com/c/DevOpsConference)
- [HashiCorp](https://www.youtube.com/c/HashiCorp) - Terraform, Vault, etc.
- [TechWorld with Nana](https://www.youtube.com/c/TechWorldwithNana) - 🌟 Tutoriais DevOps
- [That DevOps Guy](https://www.youtube.com/c/MarcelDempers) - K8s e DevOps

### Playlists Recomendadas
- [SREcon Talks](https://www.youtube.com/playlist?list=PLbRoZ5Rrl5ldRwunyzYNj1BfudZDorIlN) - Palestras SREcon
- [KubeCon Talks](https://www.youtube.com/c/cloudnativefdn/playlists) - Palestras KubeCon
- [Google SRE Classroom](https://www.youtube.com/watch?v=eVlMfW8P2Vc&list=PLIivdWyY5sqJrKl7D2u-gmis8h9K66qoj)

### Vídeos Essenciais
- [Keys to SRE](https://www.youtube.com/watch?v=n4Wf14e2jxQ) - Ben Treynor
- [GOTO 2017 • SRE at Google](https://www.youtube.com/watch?v=Cxb7a8lTv8A)
- [What is Site Reliability Engineering?](https://www.youtube.com/watch?v=tEylFyxbDLE)

---

## 🎤 Conferências e Meetups

### Conferências Principais
- [SREcon](https://www.usenix.org/srecon) - 🌟 A conferência oficial de SRE
- [KubeCon + CloudNativeCon](https://www.cncf.io/kubecon-cloudnativecon-events/) - Cloud Native
- [DevOpsDays](https://devopsdays.org/) - Eventos DevOps globais
- [Velocity](https://conferences.oreilly.com/velocity) - Performance e operações
- [QCon](https://qconferences.com/) - Engenharia de software
- [LISA](https://www.usenix.org/conferences/byname/5) - SysAdmin/SRE
- [All Day DevOps](https://www.alldaydevops.com/) - Conferência online gratuita

### Meetups
- [Site Reliability Engineering Meetups](https://www.meetup.com/topics/site-reliability-engineering/)
- [DevOps Meetups](https://www.meetup.com/topics/devops/)
- [Kubernetes Meetups](https://www.meetup.com/topics/kubernetes/)

---

## 💬 Comunidades

### Slack
- [Hangops Slack](https://hangops.slack.com/) - 🌟 Comunidade DevOps/SRE
  - Canal #sre
  - Canal #incident_response
- [Kubernetes Slack](https://kubernetes.slack.com/) - Comunidade K8s oficial
- [CNCF Slack](https://cloud-native.slack.com/) - Cloud Native community

### Discord
- [DevOps Discord](https://discord.gg/devops)
- [Kubernetes Discord](https://discord.gg/kubernetes)

### Reddit
- [r/sre](https://www.reddit.com/r/sre/) - 🌟 Subreddit de SRE
- [r/devops](https://www.reddit.com/r/devops/) - Subreddit DevOps
- [r/kubernetes](https://www.reddit.com/r/kubernetes/) - Subreddit K8s
- [r/sysadmin](https://www.reddit.com/r/sysadmin/) - Subreddit SysAdmin

### Fóruns
- [Stack Overflow - SRE](https://stackoverflow.com/questions/tagged/site-reliability-engineering)
- [HashiCorp Discuss](https://discuss.hashicorp.com/)
- [CNCF Discussions](https://github.com/cncf/tag-observability/discussions)

---

## 📋 Templates e Checklists

### Templates
- [Postmortem Templates](https://github.com/dastergon/postmortem-templates) - 🌟 Templates de post-mortem
- [Runbook Template](https://github.com/SkeltonThatcher/run-book-template) - Template de runbook
- [Incident Response Docs](https://github.com/PagerDuty/incident-response-docs) - Documentação de IR
- [SLO Templates](https://sre.google/workbook/slo-document/) - Templates de SLO

### Checklists
- [Production Readiness Checklist](https://gruntwork.io/devops-checklist/) - Checklist de produção
- [Kubernetes Production Best Practices](https://learnk8s.io/production-best-practices) - Best practices K8s
- [AWS Security Checklist](https://github.com/toniblyx/my-arsenal-of-aws-security-tools)
- [SRE Cheat Sheet](https://github.com/shibumi/SRE-cheat-sheet) - Cheat sheet de SRE

### Calculadoras
- [Availability Calculator](https://availability.sre.xyz/) - Calculadora de disponibilidade
- [Error Budget Calculator](https://dastergon.gr/error-budget-calculator/) - Error budget
- [Uptime Calculator](https://uptime.is/) - Calculadora de uptime

---

## 🏢 Case Studies

### Google
- [How Google Does Planet-Scale Engineering](https://www.youtube.com/watch?v=H4vMcD7zKM0) 📹
- [SRE at Google: Thousands of DevOps Since 2004](https://www.youtube.com/watch?v=iIuTnhdTzK0) 📹

### Netflix
- [Netflix Chaos Engineering](https://netflixtechblog.com/tagged/chaos-engineering)
- [From Sys Admin to Netflix SRE](https://www.youtube.com/watch?v=lZI51YzIgVE) 📹

### Outros
- [SRE at LinkedIn](https://engineering.linkedin.com/blog/topic/sre)
- [SRE at Dropbox](https://dropbox.tech/infrastructure)
- [SRE at Twitter](https://blog.twitter.com/engineering)
- [Platform Engineering at Spotify](https://engineering.atspotify.com/)

---

## 🔗 Links Úteis

### Repositórios Awesome
- [Awesome SRE Tools](https://github.com/SquadcastHub/awesome-sre-tools) - Ferramentas SRE
- [Awesome Chaos Engineering](https://github.com/dastergon/awesome-chaos-engineering) - Chaos Engineering
- [Awesome DevOps](https://github.com/awesome-soft/awesome-devops) - DevOps
- [Awesome Kubernetes](https://github.com/ramitsurana/awesome-kubernetes) - Kubernetes
- [Awesome Docker](https://github.com/veggiemonk/awesome-docker) - Docker
- [Awesome Prometheus](https://github.com/roaldnefs/awesome-prometheus) - Prometheus
- [Awesome Terraform](https://github.com/shuaibiyy/awesome-terraform) - Terraform

### Ferramentas Online
- [Crontab Guru](https://crontab.guru/) - Editor de cron
- [Regex101](https://regex101.com/) - Testador de regex
- [JSON Formatter](https://jsonformatter.curiousconcept.com/) - Formatador JSON
- [YAML Lint](http://www.yamllint.com/) - Validador YAML

---

## 📊 Tabelas de Referência

### Níveis de Disponibilidade (Nines)
| Nines | Uptime % | Downtime/Ano | Downtime/Mês | Downtime/Semana |
|-------|----------|--------------|--------------|-----------------|
| 99% | 99% | 3.65 dias | 7.31 horas | 1.68 horas |
| 99.9% | 99.9% | 8.77 horas | 43.83 min | 10.08 min |
| 99.95% | 99.95% | 4.38 horas | 21.92 min | 5.04 min |
| 99.99% | 99.99% | 52.60 min | 4.38 min | 1.01 min |
| 99.999% | 99.999% | 5.26 min | 26.30 seg | 6.05 seg |

### Latência - Números que Todo SRE Deve Saber
| Operação | Latência Aproximada |
|----------|---------------------|
| Cache L1 | 0.5 ns |
| Cache L2 | 7 ns |
| RAM | 100 ns |
| SSD random read | 150 μs |
| HDD seek | 10 ms |
| Round trip na mesma região | 0.5 ms |
| Round trip costa a costa | 30-100 ms |

---

## 📄 Licença

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

Este trabalho é dedicado ao domínio público sob a licença CC0 1.0 Universal.

---

## 🌟 Contribua!

Contribuições são muito bem-vindas! Por favor, leia nossas [diretrizes de contribuição](CONTRIBUTING.md) antes de enviar um PR.

### Como Contribuir
1. Fork o repositório
2. Crie uma branch para sua feature (`git checkout -b feature/novo-recurso`)
3. Commit suas mudanças (`git commit -am 'Adiciona novo recurso'`)
4. Push para a branch (`git push origin feature/novo-recurso`)
5. Crie um Pull Request

---

<div align="center">
  <strong>⭐ Se este repositório te ajudou, considere dar uma estrela!</strong>
  <br><br>
  <em>Mantido com ❤️ pela comunidade SRE</em>
</div>
