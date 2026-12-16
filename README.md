# Le Van Anh

**DevOps / Infrastructure Engineer** · Hanoi, Vietnam · [leanh9331@gmail.com](mailto:leanh9331@gmail.com)

Specializing in **Kubernetes HA**, **GitOps (ArgoCD / Argo Rollouts)**, **Zero-Trust Security (Vault HA, Kyverno, NetworkPolicy)**, **Terraform AWS Serverless**, and **Observability & AIOps**.

<p>
  <img src="https://img.shields.io/badge/Kubernetes-0F172A?style=flat-square&logo=kubernetes&logoColor=326CE5" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/Terraform-0F172A?style=flat-square&logo=terraform&logoColor=7B42BC" alt="Terraform" />
  <img src="https://img.shields.io/badge/ArgoCD-0F172A?style=flat-square&logo=argo&logoColor=EF7B4D" alt="ArgoCD" />
  <img src="https://img.shields.io/badge/Vault-0F172A?style=flat-square&logo=vault&logoColor=FFEC6E" alt="HashiCorp Vault" />
  <img src="https://img.shields.io/badge/Docker-0F172A?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker" />
  <img src="https://img.shields.io/badge/AWS-0F172A?style=flat-square&logo=amazonwebservices&logoColor=FF9900" alt="AWS" />
  <img src="https://img.shields.io/badge/Cloudflare-0F172A?style=flat-square&logo=cloudflare&logoColor=F38020" alt="Cloudflare" />
  <img src="https://img.shields.io/badge/Grafana-0F172A?style=flat-square&logo=grafana&logoColor=F46800" alt="Grafana" />
  <img src="https://img.shields.io/badge/Splunk-0F172A?style=flat-square&logo=splunk&logoColor=65A637" alt="Splunk" />
  <img src="https://img.shields.io/badge/Anthropic_Claude-0F172A?style=flat-square&logo=anthropic&logoColor=D97757" alt="Anthropic Claude" />
</p>

---

## Architecture & Design Decisions

> *Rather than repeating my CV, this profile highlights **why** specific architectural trade-offs were chosen and how production failures are diagnosed.*

| System | Design Decision & Trade-Off |
| :--- | :--- |
| **Multi-Tenant K8s Fleet** | Chose **K8s HA + Kustomize overlays + ArgoCD ApplicationSet** over Docker Swarm/Compose to enforce per-tenant isolation (default-deny `NetworkPolicy`, `LimitRange`, Vault/ESO RBAC) and **Canary auto-rollback** across 20+ services. |
| **Token-Free Secrets & DR** | Paired **HashiCorp Vault (3-node Raft)** with **K8s Auth (`TokenReview`)** and **BWS Auto-Unseal**. Vault snapshots (2x/day) go offsite to **Cloudflare R2**, while patient-data **MongoDB DR** uses a **non-voting Hidden Secondary (`votes: 0`, Oplog)** syncing to an **isolated on-prem backup server** for in-country data residency. |
| **Zero-NAT AWS & Splunk** | Replaced AWS NAT Gateways with **PrivateLink / VPC Endpoints** (`Lambda`, `SQS`, `Bedrock`, `X-Ray`, `DynamoDB`). Streamed CloudWatch logs via **Kinesis Firehose (S3 DLQ)** to **Splunk Enterprise HEC (EC2 + Caddy TLS)** for SPL trace-waterfall analysis, while keeping on-prem 20+ services on **VictoriaMetrics + Loki + Beyla (eBPF)** for cost efficiency. |

---

## Production Incident Case Studies (Blameless SRE Notes)

1. **Kyverno Webhook Deadlock & Node Skew (`etcd` / Rancher):**
   - **Symptom:** API server returned `503` on control-plane restart; `rancher` lost leader election.
   - **Root Cause:** `validate.kyverno.svc-fail` (`failurePolicy: Fail`) blocked CRD updates before the Kyverno pod was ready; combined with CPU skew (`load ~14.8`) causing `etcd` request timeouts.
   - **Fix & Guardrail:** Relaxed non-critical admission rules to `failurePolicy: Ignore` and deployed **Descheduler (`*/5 * * * *`)** + `podAntiAffinity` across `cloudflared` and `vault` replicas.
2. **Post-Restart Sealed-Vault ESO Sync Failure:**
   - **Symptom:** Newly rolled-out pods did not receive updated environment variables.
   - **Root Cause:** Traced `Pod envFrom → Secret → ExternalSecret (SecretSyncedError) → Vault status (Sealed: true)` after node/pod restart.
   - **Fix & Guardrail:** Engineered automated **BWS Auto-Unseal** so Vault unseals immediately on restart, and used **Vault KV v2 rollback** for instant config recovery.
3. **Canary Dependency Crash & Monitoring OOMKills:**
   - **Symptom:** Canary pod entered `CrashLoopBackOff` (`ERR_MODULE_NOT_FOUND: xlsx` after CVE removal); `victoria-metrics` hit cgroup OOM (~512Mi).
   - **Fix & Guardrail:** Stable traffic remained unaffected thanks to **Argo Rollouts Canary**. Migrated `xlsx` → `exceljs`, added `ci:check` (ESM import smoke gate) + unit tests before image build, and right-sized monitoring limits.

---

## Repository Navigation

- **[k3s-gitops-vault-infra-template](https://github.com/anhle1106/k3s-gitops-vault-infra-template)** — Sanitized GitOps & Zero-Trust K8s infrastructure template:
  - [Architecture Diagram & Tree (`Readme.md`)](https://github.com/anhle1106/k3s-gitops-vault-infra-template/blob/main/Readme.md)
  - [ArgoCD App-of-Apps & Image Updater (`k8s/argocd/`)](https://github.com/anhle1106/k3s-gitops-vault-infra-template/tree/main/k8s/argocd)
  - [Vault Raft Backup CronJob (`k8s/infrastructure/vault-backup/`)](https://github.com/anhle1106/k3s-gitops-vault-infra-template/tree/main/k8s/infrastructure/vault-backup)
  - [Auto-Unseal & DR Runbooks (`scripts/`)](https://github.com/anhle1106/k3s-gitops-vault-infra-template/tree/main/scripts)

---

## Core Technical Stack & Certifications

- **IaC & Linux:** Terraform (`tflint`, `Trivy`, `pre-commit`), Linux (`Ubuntu/Alpine`, `systemd`, `cgroups`), Bash, Python
- **Containers & GitOps:** Kubernetes (HA, RBAC, NetworkPolicy, Kustomize, KEDA, Longhorn), Docker, GitHub Actions, GitLab CI/CD (Self-hosted Runner), ArgoCD, Argo Rollouts, *Familiar: Helm*
- **Cloud & Observability:** AWS (Lambda/LWA, API Gateway HTTP v2, PrivateLink, SQS/DLQ, EventBridge, Firehose, Bedrock, KMS, DynamoDB), Cloudflare Tunnel, Splunk (HEC, CIM, SPL), VictoriaMetrics, Grafana, Loki, Tempo, Grafana Beyla (eBPF), Vector, X-Ray
- **Security & AIOps:** HashiCorp Vault, ESO, Kyverno, Trivy, Gitleaks · MCP, Tool Use, Context/PII Guardrails, AI-Assisted SRE Triage
- **Certifications & Languages:** **Anthropic – Claude Certified Architect - Foundations** (Dec 2026 – Dec 2027) · Japanese (JLPT N4) · English (Aptis ESOL B2)
