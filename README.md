<div align="center">

# Hi, I'm Ilya 👋
### Cloud & DevOps Engineer · AWS & Terraform Certified

Building automated, observable, and security-first cloud infrastructure with **AWS**, **Terraform**, **Kubernetes**, **Helm**, and **GitOps (Argo CD)**.

[![GitHub](https://img.shields.io/badge/GitHub-selfzet812-181717?style=flat-square&logo=github)](https://github.com/selfzet812)
<!-- Optional: uncomment and paste your links below
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR_HANDLE)
[![Telegram](https://img.shields.io/badge/Telegram-Contact-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/YOUR_HANDLE)
[![Credly](https://img.shields.io/badge/Credly-Verified_Badges-FF6B00?style=flat-square&logo=credly&logoColor=white)](https://www.credly.com/users/YOUR_CREDLY)
-->

</div>

---

## 🏆 Industry Certifications

<!-- Tip: Replace the href links below with your personal Credly verification URLs -->
<div align="center">
  <table>
    <tr>
      <td align="center" width="320">
        <a href="https://www.credly.com/org/amazon-web-services/badge/aws-certified-cloud-practitioner">
          <img src="https://images.credly.com/images/00634f82-b07f-4bbd-a6bb-53de397fc3a6/image.png" width="125" alt="AWS Certified Cloud Practitioner (CLF-C02)" />
        </a>
        <br />
        <b>AWS Certified Cloud Practitioner</b>
        <br />
        <sub>Exam Code: <code>CLF-C02</code> · Amazon Web Services</sub>
      </td>
      <td align="center" width="320">
        <a href="https://www.credly.com/org/hashicorp/badge/hashicorp-certified-terraform-associate-004">
          <img src="https://images.credly.com/images/6f614b71-3f2e-488e-8b29-71e90d4dbf80/linkedin_thumb_blob" width="125" alt="HashiCorp Certified: Terraform Associate (004)" />
        </a>
        <br />
        <b>HashiCorp Certified: Terraform Associate</b>
        <br />
        <sub>Exam Code: <code>004</code> · HashiCorp</sub>
      </td>
    </tr>
  </table>
</div>

---

## 🛠️ Core Tech Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=aws,terraform,kubernetes,docker,ansible,githubactions,prometheus,grafana,linux,nginx,postgres,redis,python,django,bash,git&perline=8" alt="Tech Stack Icons" />
</div>

<br />

| Domain | Technologies & Practices |
| :--- | :--- |
| **Cloud (AWS)** | `EC2` · `VPC` · `IAM (Least Privilege & Roles)` · `S3` · `EBS (gp3)` · `SSM Parameter Store` · `KMS` · `CloudWatch` · `ALB / Route 53` |
| **Infrastructure as Code & CM** | **Terraform** (Modular Architecture, Layered S3 Remote State, Native State Locking) · **Ansible** (Roles, Jinja2, Dynamic Inventory, Ansible Vault) |
| **Containers & Orchestration** | **Kubernetes** (`StatefulSet`, `Deployment`, `Ingress`, `NodeAffinity`, Probes) · **Helm** Charts · **Traefik** · **Docker** (Multi-Stage, Compose, Buildx) |
| **GitOps & CI/CD** | **Argo CD** (Pull GitOps, Sync Waves, Hooks) · **Argo CD Image Updater** · **External Secrets Operator (ESO)** · **GitHub Actions** (`ruff`, `pip-audit`, Integration Tests, GHCR) |
| **Observability & SRE** | **Prometheus** (`PromQL`, Alert Rules) · **Grafana** (Provisioned as Code) · **Grafana Loki v3** (`LogQL`) · **Grafana Alloy** · **Alertmanager** (Inhibition & Telegram Routing) · `Node Exporter` · `cAdvisor` · `Blackbox Exporter` |
| **Databases, Web & OS** | **PostgreSQL** (Streaming Replication, MVCC/Vacuum, `pg_dump`/PITR, PgBouncer) · **Redis** (Caching, Sentinel HA) · **Nginx** / **uWSGI** (Reverse Proxy, TLS, Rate Limiting, Caching) · **Linux** (Ubuntu/Debian, `systemd`, `iptables`/UFW, Bash) |

---

## 🏗️ What I Build — Reference GitOps & Cloud Workflow

```mermaid
flowchart LR
    subgraph CI["GitHub Actions CI"]
        CODE["App Repo (Django 5)"] --> TEST["Lint (Ruff) + Unit & PG18 Integration Tests + pip-audit"]
        TEST --> GHCR["GHCR (Immutable sha-* Images)"]
    end

    subgraph AWS["AWS Cloud (Provisioned via Modular Terraform)"]
        SSM["AWS SSM Parameter Store (KMS)"]
        subgraph K8S["Kubernetes Cluster"]
            IU["Argo CD Image Updater"] -- "Polls new sha-* & commits to Helm values" --> GITOPS[("GitOps Repo (Helm Chart)")]
            ARGO["Argo CD"] -- "Sync Waves (-1 -> 0 -> 1 -> 2)" --> GITOPS
            ESO["External Secrets Operator"] -- "Syncs SecureStrings" --> SSM
            TRAEFIK["Traefik Ingress"] --> APP["Gunicorn Pods (RollingUpdate)"]
            JOB["Pre-Deploy Migration Job"] --> PG[("PostgreSQL 18 StatefulSet")]
            APP --> PG
        end
    end

    subgraph OBS["Observability Stack"]
        PROM["Prometheus + Blackbox + cAdvisor"] --> GRAF["Grafana"]
        ALLOY["Grafana Alloy"] --> LOKI["Grafana Loki v3"] --> GRAF
        PROM --> AM["Alertmanager"] --> TG["Telegram Alerts"]
    end

    GHCR -.-> IU
```

---

## 🚀 Featured Infrastructure & DevOps Projects

| Repository | Stack | Key Engineering Highlights |
| :--- | :--- | :--- |
| **[`k8s-gitops`](https://github.com/selfzet812/k8s-gitops)**<br/>*Kubernetes GitOps & Helm* | `Kubernetes` `Helm` `Argo CD` `ESO` `AWS SSM` `Traefik` | Pull-based GitOps infrastructure repository for multi-service Kubernetes deployments (starting with FlowBoard: Django + PostgreSQL 18). Packaged as custom **Helm charts** orchestrated via **Argo CD Sync Waves** (ExternalSecrets → DB → Migration Job → Zero-Downtime RollingUpdate), automated image tag write-back with **Argo CD Image Updater**, and zero plaintext secrets in Git via **AWS SSM Parameter Store**. |
| **[`monitoring-stack`](https://github.com/selfzet812/monitoring-stack)**<br/>*Full-Stack Observability* | `Prometheus` `Grafana` `Loki 3` `Alloy` `Alertmanager` `Docker` | Complete metrics, synthetic probing, and centralized logging platform. Combines `Node Exporter`, `cAdvisor`, and `Blackbox Exporter` with **Grafana Alloy → Loki v3 (TSDB)** log pipelines, datasources provisioned as code, `promtool`/`amtool` config validation, and severity-inhibited **Telegram** alerting. |
| **[`aws-terraform-infra`](https://github.com/selfzet812/aws-terraform-infra)**<br/>*Modular AWS IaC* | `Terraform` `AWS VPC` `EC2` `EBS` `S3` `IAM` | Multi-layer AWS architecture (`bootstrap`, `network`, `app`) built with reusable `vpc` and `app` modules, isolated encrypted **S3 remote states** with native state locking (`use_lockfile`), Security Group chaining (`:5432` isolated to app SG, CIDR validation blocking `0.0.0.0/0` SSH), IAM Instance Profiles, and decoupled encrypted `gp3` EBS volumes. |
| **[`ansible`](https://github.com/selfzet812/ansible)**<br/>*Dynamic Config Management* | `Ansible` `Python` `PostgreSQL` `Nginx` `uWSGI` `Vault` | Multi-node bare-VM configuration automation connected directly to Terraform outputs via a custom Python dynamic inventory (`tf_inventory.py`). Automates `ext4` EBS volume mounting, PostgreSQL network hardening (`pg_hba.conf`), `systemd` + `uWSGI` deployment, Nginx TLS termination over Unix sockets, and **Ansible Vault** secret management. |
| **[`flowboard`](https://github.com/selfzet812/flowboard)**<br/>*FlowBoard App & CI Pipeline* | `GitHub Actions` `Docker Buildx` `GHCR` `Django 5` `PostgreSQL` | Kanban & analytics web service backed by a **5-stage CI pipeline**: `ruff` static analysis, unit tests, live PostgreSQL 18 service-container integration testing (`gunicorn` health verification), `pip-audit` CVE scanning, and GHA-cached Docker Buildx publishing to **GHCR**. |
| **[`health-check-linux`](https://github.com/selfzet812/health-check-linux)**<br/>*Linux Triage Utility* | `Bash` `Linux` `Networking` | First-response CLI diagnostics script for Linux servers — inspects load average, top CPU/RAM consumers, filesystem utilization, active interfaces, routing, and DNS health. |

---

<div align="center">
  <sub><i>"Expertise is gained by investigating why a system doesn't work."</i></sub>
</div>
