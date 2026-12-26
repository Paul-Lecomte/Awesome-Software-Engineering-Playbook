# DevOps & Cloud Infrastructure

This category covers modern DevOps practices, cloud infrastructure, containerization, CI/CD pipelines, monitoring, and deployment strategies — from Docker and Kubernetes to Terraform, AWS/Azure/GCP, Prometheus, Grafana, and infrastructure security.

## Contents

- [Books](#books)
- [Containerization: Docker](#containerization-docker)
- [Orchestration: Kubernetes](#orchestration-kubernetes)
- [Infrastructure as Code](#infrastructure-as-code)
- [CI/CD Pipelines](#cicd-pipelines)
- [Cloud Platforms](#cloud-platforms)
- [Monitoring & Observability](#monitoring--observability)
- [Deployment Strategies](#deployment-strategies)
- [Serverless Architecture](#serverless-architecture)

## Books

### Fundamentals

- [The DevOps Handbook](https://itrevolution.com/product/the-devops-handbook-second-edition/) — Gene Kim et al.'s guide to world-class software organizations through DevOps practices. *(Book · Intermediate · Paid)*
- [Accelerate: Building and Scaling High Performing Technology Organizations](https://itrevolution.com/product/accelerate/) — Nicole Forsgren, Jez Humble, Gene Kim on what separates high-performing tech organizations. *(Book · Intermediate · Paid)*
- [Site Reliability Engineering](https://sre.google/sre-book/table-of-contents/) — Google's free book on running production systems like a software engineering problem. *(Book · Advanced · Free)*
- [The Site Reliability Workbook](https://sre.google/workbook/table-of-contents/) — Google's practical companion to the SRE book, full of real-world case studies. *(Book · Intermediate · Free)*
- [roadmap.sh DevOps](https://roadmap.sh/devops) — Visual DevOps roadmap with resources and tools. *(Guides · Beginner · Free)*
- [Systems Performance (Gregg)](https://www.brendangregg.com/systems-performance-2nd-edition-book.html) — Enterprise and cloud systems performance methodology. *(Books · Advanced · Paid)*
- [BPF Performance Tools (Gregg)](https://www.brendangregg.com/bpf-performance-tools-book.html) — Systems performance analysis with eBPF. *(Books · Advanced · Paid)*
- [Continuous Delivery (Humble & Farley)](https://continuousdelivery.com/) — Classic book on software delivery and deployment automation. *(Books · Advanced · Paid)*

### Cloud & Infrastructure

- [The Phoenix Project](https://itrevolution.com/product/the-phoenix-project/) — Gene Kim's DevOps novel that made IT operations relatable to a generation of engineers. *(Book · Beginner · Paid)*
- [Kubernetes in Action](https://www.manning.com/books/kubernetes-in-action) — Marko Luksa's deep, practical guide to deploying and managing containerized applications on Kubernetes. *(Book · Intermediate · Paid)*
- [Cloud Native Patterns](https://www.manning.com/books/cloud-native-patterns) — Cornelia Davis on designing change-tolerant software with microservices, containers, and declarative APIs. *(Book · Advanced · Paid)*

## Containerization: Docker

### Official Documentation

- [Docker Documentation](https://docs.docker.com/) — Comprehensive guide to Docker concepts, installation, and usage. *(Documentation · Beginner · Free)*
- [Docker Hub](https://hub.docker.com/) — Repository of official and community Docker images. *(Platform · Beginner · Free)*

### Courses

- [Docker Mastery (Complete Guide)](https://www.udemy.com/course/docker-mastery/) — Bret Fisher's comprehensive course from basics to orchestration. *(Course · Beginner · Paid)*
- [Play with Docker](https://training.play-with-docker.com/) — Interactive Docker playground in your browser. *(Tutorial · Beginner · Free)*

### Best Practices

- [Awesome Docker](https://github.com/veggiemonk/awesome-docker) — Curated list of Docker tools, examples, and resources. *(GitHub Repository · Intermediate · Free)*
- [12-Factor App Methodology](https://12factor.net/) — Methodology for building SaaS apps that works well with containers. *(Documentation · Intermediate · Free)*

## Orchestration: Kubernetes

### Official Documentation

- [Kubernetes Documentation](https://kubernetes.io/docs/home/) — Official K8s docs covering architecture, concepts, tasks. *(Documentation · Intermediate · Free)*
- [Kubernetes by Example](https://kubernetes.io/docs/tutorials/) — Hands-on tutorials for learning K8s through examples. *(Tutorial · Beginner · Free)*

### Courses

- [Kubernetes the Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) — Kelsey Hightower's guide to building a Kubernetes cluster from scratch. *(Tutorial · Advanced · Free)*

### Tools

- [Helm](https://helm.sh/) — Kubernetes package manager for managing complex applications. *(Tool · Intermediate · Free)*
- [Kustomize](https://kustomize.io/) — Template-free customization of Kubernetes manifests. *(Tool · Intermediate · Free)*
- [Lens](https://k8slens.dev/) — Powerful IDE for Kubernetes management. *(Tool · Intermediate · Freemium)*

### Learning Resources

- [Kubernetes GitHub](https://github.com/kubernetes/kubernetes) — The source code and community repository. *(GitHub Repository · Advanced · Free)*
- [CNCF Landscape](https://landscape.cncf.io/) — Cloud Native Computing Foundation's tool ecosystem map. *(Reference · Intermediate · Free)*

## Infrastructure as Code

### Terraform

- [Terraform Documentation](https://www.terraform.io/docs) — Official HashiCorp Terraform documentation. *(Documentation · Intermediate · Free)*
- [Terraform Registry](https://registry.terraform.io/) — Public registry of Terraform modules and providers. *(Registry · Intermediate · Free)*
- [Awesome Terraform](https://github.com/shuaibiyy/awesome-terraform) — Curated list of Terraform resources. *(GitHub Repository · Intermediate · Free)*

### Ansible

- [Ansible Documentation](https://docs.ansible.com/) — Official Red Hat Ansible automation platform docs. *(Documentation · Beginner · Free)*
- [Ansible Galaxy](https://galaxy.ansible.com/) — Community repository for Ansible roles and collections. *(Registry · Beginner · Free)*

### Other IaC Tools

- [Pulumi](https://www.pulumi.com/) — Infrastructure as code using general-purpose programming languages. *(Tool · Intermediate · Freemium)*
- [AWS CloudFormation](https://aws.amazon.com/cloudformation/) — AWS's native IaC service. *(Tool · Intermediate · Free)*
- [Azure Resource Manager Templates](https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/) — Azure's declarative infrastructure templates. *(Tool · Intermediate · Free)*

## CI/CD Pipelines

### GitHub Actions

- [GitHub Actions Documentation](https://docs.github.com/en/actions) — Official GitHub CI/CD platform documentation. *(Documentation · Beginner · Free)*
- [GitHub Marketplace](https://github.com/marketplace?type=actions) — Pre-built actions for common CI/CD tasks. *(Registry · Beginner · Free)*

### Jenkins

- [Jenkins Documentation](https://www.jenkins.io/doc/) — Official Jenkins automation server documentation. *(Documentation · Intermediate · Free)*
- [Jenkins Pipeline](https://www.jenkins.io/doc/book/pipeline/) — Guide to Jenkins Pipeline as Code. *(Documentation · Intermediate · Free)*

### GitLab CI/CD

- [GitLab CI/CD Documentation](https://docs.gitlab.com/ee/ci/) — GitLab's built-in CI/CD system. *(Documentation · Intermediate · Free)*

### Alternatives

- [CircleCI](https://circleci.com/docs/) — Cloud-based CI/CD platform. *(Documentation · Intermediate · Freemium)*
- [Travis CI](https://docs.travis-ci.com/) — Hosted CI/CD service. *(Documentation · Intermediate · Freemium)*
- [Azure DevOps](https://docs.microsoft.com/en-us/azure/devops/) — Microsoft's complete DevOps platform. *(Documentation · Intermediate · Freemium)*

## Cloud Platforms

### Amazon Web Services (AWS)

- [AWS Documentation](https://docs.aws.amazon.com/) — Comprehensive AWS service documentation. *(Documentation · Intermediate · Free)*
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) — Best practices for cloud architecture. *(Framework · Intermediate · Free)*
- [AWS Free Tier](https://aws.amazon.com/free/) — Free usage limits for learning and prototyping. *(Program · Beginner · Free)*

### Microsoft Azure

- [Azure Documentation](https://docs.microsoft.com/en-us/azure/) — Official Azure service documentation. *(Documentation · Intermediate · Free)*
- [Azure Learn](https://docs.microsoft.com/en-us/learn/) — Free interactive Azure training modules. *(Course · Beginner · Free)*
- [Azure Free Account](https://azure.microsoft.com/en-us/free/) — Free credits and services for 12 months. *(Program · Beginner · Free)*

### Google Cloud Platform (GCP)

- [Google Cloud Documentation](https://cloud.google.com/docs) — Official GCP service documentation. *(Documentation · Intermediate · Free)*
- [Google Cloud Skills Boost](https://www.cloudskillsboost.google/) — Hands-on cloud training labs. *(Course · Beginner · Freemium)*
- [GCP Free Tier](https://cloud.google.com/free) — Free usage limits and $300 credit for new customers. *(Program · Beginner · Free)*

### Multi-Cloud

- [The Cloud Native Compute Foundation](https://www.cncf.io/) — Vendor-neutral foundation for cloud-native computing. *(Organization · Intermediate · Free)*
- [12-Factor App](https://12factor.net/) — Methodology for building cloud-native applications. *(Documentation · Intermediate · Free)*

## Monitoring & Observability

### Prometheus

- [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/) — Official Prometheus monitoring system docs. *(Documentation · Intermediate · Free)*
- [Prometheus Node Exporter](https://github.com/prometheus/node_exporter) — Hardware and OS metrics exporter. *(GitHub Repository · Intermediate · Free)*
- [Prometheus Documentation](https://prometheus.io/docs/) — Official monitoring and alerting toolkit documentation. *(Guides · Intermediate · Free)*

### Grafana

- [Grafana Documentation](https://grafana.com/docs/grafana/latest/) — Official Grafana visualization platform docs. *(Documentation · Intermediate · Free)*
- [Grafana Playbooks](https://grafana.com/blog/) — Blog with dashboards, tutorials, best practices. *(Blog · Intermediate · Free)*
- [Grafana Documentation](https://grafana.com/docs/) — Official analytics and visualization platform docs. *(Guides · Intermediate · Free)*

### Logging

- [ELK Stack (Elasticsearch, Logstash, Kibana)](https://www.elastic.co/elastic-stack) — Popular logging and analytics stack. *(Tool · Intermediate · Freemium)*
- [Loki](https://grafana.com/oss/loki/) — Horizontally-scalable, multi-tenant log aggregation system. *(Tool · Intermediate · Free)*

### Tracing

- [Jaeger](https://www.jaegertracing.io/) — Open-source end-to-end distributed tracing platform. *(Tool · Advanced · Free)*
- [OpenTelemetry](https://opentelemetry.io/) — Observability framework for traces, metrics, logs. *(Framework · Advanced · Free)*

### Alerting

- [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) — Prometheus alert routing and deduplication. *(Tool · Intermediate · Free)*
- [PagerDuty](https://www.pagerduty.com/) — Incident management and on-call scheduling. *(Tool · Intermediate · Paid)*

## Deployment Strategies

### Blue-Green Deployment

- [Blue-Green Deployment Pattern](https://docs.microsoft.com/en-us/azure/architecture/patterns/blue-green-deployment) — Zero-downtime deployment strategy. *(Pattern · Intermediate · Free)*

### Canary Releases

- [Canary Release Pattern](https://docs.microsoft.com/en-us/azure/architecture/patterns/canary-release) — Gradual rollout to reduce risk. *(Pattern · Intermediate · Free)*

### Feature Flags

- [Feature Flags](https://docs.microsoft.com/en-us/azure/architecture/patterns/feature-toggle) — Toggle functionality without deploying code. *(Pattern · Intermediate · Free)*
- [LaunchDarkly](https://launchdarkly.com/) — Enterprise feature flag management platform. *(Tool · Advanced · Paid)*

### GitOps

- [GitOps and Weave Flux](https://www.weave.works/blog/whats-in-a-name-gitops) — Git-based declarative infrastructure management. *(Pattern · Advanced · Free)*
- [Argo CD](https://argoproj.github.io/cd/) — Declarative continuous delivery for Kubernetes. *(Tool · Advanced · Free)*

## Serverless Architecture

### AWS Lambda

- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/) — Serverless compute service documentation. *(Documentation · Intermediate · Free)*
- [Serverless Framework](https://www.serverless.com/framework) — Build serverless applications across clouds. *(Framework · Intermediate · Freemium)*

### Azure Functions

- [Azure Functions Documentation](https://docs.microsoft.com/en-us/azure/azure-functions/) — Event-driven serverless compute platform. *(Documentation · Intermediate · Free)*

### Google Cloud Functions

- [Cloud Functions Documentation](https://cloud.google.com/functions/docs) — Lightweight serverless execution environment. *(Documentation · Intermediate · Free)*

### Serverless Patterns

- [Serverless Land](https://serverlessland.com/) — AWS serverless application patterns and examples. *(Reference · Intermediate · Free)*
- [Serverless Stack](https://www.serverlessstack.com/) — Guides and tools for serverless development. *(Resource · Intermediate · Free)*
