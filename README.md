# Le Van Anh

**DevOps / Infrastructure Engineer** · Hanoi, Vietnam · [leanh9331@gmail.com](mailto:leanh9331@gmail.com)

Focused on production **Kubernetes HA**, **GitOps (ArgoCD / Argo Rollouts)**, **Zero-Trust Security (Vault, Kyverno, NetworkPolicy)**, **AWS Serverless IaC (Terraform)**, and **Full-Stack Observability & AIOps**.

---

## Featured Infrastructure & Engineering Work

### 1. [k3s-gitops-vault-infra-template](https://github.com/anhle1106/k3s-gitops-vault-infra-template)
Production-oriented Kubernetes GitOps & Zero-Trust infrastructure template designed for multi-tenant workloads (**20+ services**).
- **Cluster & Delivery:** K8s HA (3 control-plane, 5 workers), ArgoCD (App-of-Apps, Image Updater), Argo Rollouts (Canary + metric auto-rollback), KEDA, Descheduler, Longhorn.
- **Defense-in-Depth Security:** 3-replica `cloudflared` (outbound QUIC), default-deny `NetworkPolicy`, least-privilege RBAC (`automountServiceAccountToken: false`), Kyverno admission guardrails, multi-stage non-root Alpine containers.
- **Secrets & Disaster Recovery:** HashiCorp Vault HA (3-node Raft, K8s Auth `TokenReview`, KV v2 rollback), ESO, BWS Auto-Unseal, Vault Raft snapshots (2x/day to R2), and compliant MongoDB DR via a non-voting Hidden Secondary (`votes: 0`, Oplog) to an isolated on-prem backup server.
- **Observability & AIOps:** Grafana Beyla (eBPF), Vector, VictoriaMetrics, Grafana, Loki, Tempo (trace-to-log correlation), Blackbox Exporter, and AI-assisted incident triage (Claude/MCP reading PII-sanitized logs → Slack).

### 2. AWS Serverless & Hybrid Observability Platform
100% Terraform-provisioned AWS Serverless architecture for multi-service workloads.
- **Zero-NAT VPC & Compute:** Multi-tier VPC using PrivateLink / VPC Endpoints (`Lambda`, `SQS`, `Secrets Manager`, `Bedrock`, `X-Ray`, `EventBridge`, `DynamoDB`); 5 NestJS microservices on AWS Lambda (LWA) behind API Gateway HTTP v2 (`JWT RS256` + `AWS KMS RSA-PSS`).
- **CI/CD & FinOps:** Self-hosted GitLab Runners with IaC quality gates (`tflint`, `Trivy`, `pre-commit`), Amazon ECR atomic updates, AWS Budgets Cost Circuit Breaker, and DLQ alarms.
- **Hybrid Observability:** AWS X-Ray + structured JSON logging (`traceId` / `correlationId`) streamed via CloudWatch → Kinesis Data Firehose (S3 DLQ) → Splunk Enterprise HEC (EC2 + Caddy TLS) & CIM/SPL trace-waterfall dashboards.

---

## Core Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **IaC & Linux** | Terraform (Modules, Remote State, `tflint`), Linux (Ubuntu/Alpine, `systemd`, `cgroups`), Bash, Python |
| **Containers & K8s** | Kubernetes (HA, RBAC, NetworkPolicy, Kustomize, KEDA, Longhorn), Docker; *Familiar: Helm (values & rollback)* |
| **CI/CD & GitOps** | GitHub Actions, GitLab CI/CD (Self-hosted Runner), ArgoCD, Argo Rollouts, GHCR, Amazon ECR |
| **Cloud & Edge** | AWS (Lambda/LWA, API Gateway HTTP v2, PrivateLink, SQS/DLQ, EventBridge, Firehose, Bedrock, KMS, DynamoDB), Cloudflare Tunnel, DNS |
| **Observability & AIOps** | Splunk Enterprise (HEC, CIM, SPL), VictoriaMetrics, Grafana, Loki, Tempo (OTel), Grafana Beyla (eBPF), Vector, AWS X-Ray; MCP & AI-Assisted Triage |
| **Security & Data** | HashiCorp Vault, ESO, Kyverno, Trivy, Gitleaks · MongoDB (ReplicaSet), Redis, Redpanda |

---

## Certifications & Languages

- **Anthropic – Claude Certified Architect - Foundations** (Dec 2026 – Dec 2027)
- **Japanese:** JLPT N4 · **English:** Aptis ESOL B2 (CEFR)
