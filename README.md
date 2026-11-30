<p align="center">
  <a href="https://yohan.is-a.dev"><img src="assets/header.svg" alt="Yohan Senadheera, Site Reliability and DevOps Engineer in Colombo, Sri Lanka. Open to roles." width="860"></a>
</p>

<p align="center">
  <a href="https://yohan.is-a.dev"><img alt="Portfolio" src="https://img.shields.io/badge/yohan.is--a.dev-0d1117?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/yohan-senadheera"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge"></a>
  <a href="https://medium.com/@yohansenadheera"><img alt="Medium" src="https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white"></a>
  <a href="mailto:yohansenadheera@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"></a>
</p>

Computer Engineering graduate of University of Peradeniya and former SRE Intern at WSO2. I automate the manual work that makes systems fragile, then break things on purpose to see what I missed.

## Featured: PageRewind

**On-call that pages you, then rewinds what your pods did before they died.** Seven Java (Spring Boot) microservices, run on AWS with Terraform, k3s and Argo CD.

```mermaid
flowchart LR
    A[Alerts] --> B[Intake]
    B -->|outbox + quorum queues| C{One incident}
    C --> D[Page on Telegram<br/>or email]
    D -->|nobody answers| E[Escalate]
    K[(Pod logs<br/>and deploys)] --> F[Flight recorder]
    C --> F
    F --> G[Evidence +<br/>likely cause]
    style C fill:#da3633,stroke:#f85149,color:#fff
    style F fill:#1f6feb,stroke:#58a6ff,color:#fff
    style G fill:#238636,stroke:#3fb950,color:#fff
```

<p>
  <a href="https://github.com/Yohan-Senadheera/pagerewind"><img alt="Code" src="https://img.shields.io/badge/code-PageRewind-1f6feb?style=flat-square&logo=github"></a>
  <a href="https://yohan-senadheera.github.io/pagerewind/"><img alt="Docs" src="https://img.shields.io/badge/docs-read-238636?style=flat-square"></a>
  <a href="https://youtu.be/7NzK9PC7FjE"><img alt="Demo" src="https://img.shields.io/badge/demo-watch-FF0000?style=flat-square&logo=youtube&logoColor=white"></a>
  <a href="https://github.com/Yohan-Senadheera/pagerewind/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/Yohan-Senadheera/pagerewind?style=flat-square&color=8957e5"></a>
  <a href="https://github.com/Yohan-Senadheera/pagerewind/tree/main/docs/postmortems"><img alt="Failure drill post-mortems" src="https://img.shields.io/badge/failure_drills-post--mortems-da3633?style=flat-square"></a>
</p>

## At WSO2 (SRE Intern, Apr – Oct 2026)

| | What I did |
|:--|:--|
| 🔐 **Certificates** | Automated CA-signed issuance and rotation for **20+ microservices** across 7 repositories, now in production |
| 🚇 **CI/CD** | Built the **Argo pipeline layer** of a pull-based platform with **zero inbound connections** into production, validated on EKS and AKS |
| 🗝️ **Secrets** | Replaced **50+ inline secret injections** with External Secrets Operator and workload identity |
| 🧱 **Terraform** | Modules merged into WSO2's public [azure-terraform-modules](https://github.com/wso2/azure-terraform-modules) library |

## Upstream

The status badges are live.

| Project | Change | Status |
|:--|:--|:--|
| Argo Workflows | Document that SSO group claims are not revalidated mid-session | [![#17131](https://img.shields.io/github/pulls/detail/state/argoproj/argo-workflows/17131?style=flat-square&label=%2317131)](https://github.com/argoproj/argo-workflows/pull/17131) |
| Argo Workflows | Report denied workflow actions instead of success | [![#17142](https://img.shields.io/github/pulls/detail/state/argoproj/argo-workflows/17142?style=flat-square&label=%2317142)](https://github.com/argoproj/argo-workflows/pull/17142) |
| Argo Workflows | Keep workflow tab icons clickable when the toolbar is full | [![#17527](https://img.shields.io/github/pulls/detail/state/argoproj/argo-workflows/17527?style=flat-square&label=%2317527)](https://github.com/argoproj/argo-workflows/pull/17527) |
| Kubernetes Python client | Trust `ca_cert_data` in the websocket client | [![#2794](https://img.shields.io/github/pulls/detail/state/kubernetes-client/python/2794?style=flat-square&label=%232794)](https://github.com/kubernetes-client/python/pull/2794) |
| OpenAPI Generator | Honor `assert_hostname` in the asyncio and httpx Python clients | [![#25796](https://img.shields.io/github/pulls/detail/state/OpenAPITools/openapi-generator/25796?style=flat-square&label=%2325796)](https://github.com/OpenAPITools/openapi-generator/pull/25796) |
| Prometheus client_python | No traceback when a TLS client disconnects mid-response | [![#1261](https://img.shields.io/github/pulls/detail/state/prometheus/client_python/1261?style=flat-square&label=%231261)](https://github.com/prometheus/client_python/pull/1261) |
| OpenChoreo modules | Events collector: extra volumes and mounts | [![#909](https://img.shields.io/github/pulls/detail/state/openchoreo/community-modules/909?style=flat-square&label=%23909)](https://github.com/openchoreo/community-modules/pull/909) |
| OpenChoreo modules | Prometheus remote write: TLS config | [![#910](https://img.shields.io/github/pulls/detail/state/openchoreo/community-modules/910?style=flat-square&label=%23910)](https://github.com/openchoreo/community-modules/pull/910) |
| OpenChoreo modules | Fluent Bit TLS options | [![#911](https://img.shields.io/github/pulls/detail/state/openchoreo/community-modules/911?style=flat-square&label=%23911)](https://github.com/openchoreo/community-modules/pull/911) |

## Toolbox

<p>
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white">
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white">
  <img alt="Argo" src="https://img.shields.io/badge/Argo-EF7B4D?style=flat-square&logo=argo&logoColor=white">
  <img alt="Helm" src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="AWS" src="https://img.shields.io/badge/AWS_%28EKS%29-232F3E?style=flat-square">
  <img alt="Azure" src="https://img.shields.io/badge/Azure_%28AKS%29-0078D4?style=flat-square">
  <img alt="Azure DevOps" src="https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white">
  <img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white">
  <img alt="Grafana" src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white">
  <img alt="Istio" src="https://img.shields.io/badge/Istio-466BB0?style=flat-square&logo=istio&logoColor=white">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
  <img alt="Bash" src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="Java and Spring Boot" src="https://img.shields.io/badge/Java_+_Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="RabbitMQ" src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white">
</p>

`mTLS` `PKI` `OIDC` `RBAC` `GitOps` `External Secrets` `Workload Identity` `SLOs` `networking`

## Also built

- **[Cloud Reliability Platform](https://github.com/Yohan-Senadheera/cloud-reliability-platform)**: Kubernetes self-healing, Prometheus, Grafana, Alertmanager, chaos tests and runbooks
- **[P-E-BO Desk Companion](https://github.com/cepdnaclk/e20-3yp-P-E-BO-Desk-Companion)**: AI desk robot; 3rd place at ICIIS 2025, IESL Undergraduate Inventor of the Year Top 10 finalist
- **[Free tools](https://yohan.is-a.dev/tools)**: Pod Doctor, an SLO-to-alert-rules generator and more

## Credentials

<a href="https://certdirectory.io/profile/yohan-senadheera?utm_source=github&utm_medium=readme">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://certdirectory.io/badge/yohan-senadheera.svg?style=card&theme=dark">
    <img alt="Yohan Senadheera on CertDirectory" src="https://certdirectory.io/badge/yohan-senadheera.svg?style=card">
  </picture>
</a>

---

```console
$ kubectl rollout status engineer/yohan
Ready for SRE, DevOps, cloud and platform engineering roles. Available immediately.
```
