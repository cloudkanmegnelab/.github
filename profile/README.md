# ☁️ cloudkanmegnelab

**An ephemeral, cost-smart Azure cloud platform lab — built and operated entirely as code.**

> *« Détruire plutôt qu'arrêter : ce qui n'existe pas ne coûte rien. »*
> A managed-Kubernetes (AKS) platform that is **created at the start of a work session and destroyed
> at the end** — so it costs ≈ **€0 when idle** (target ≤ 30 €/mo infra). This is where I master
> **Cloud / Platform Engineering / SRE / AI-platform**, end to end: from Terraform to GitOps to
> running real workloads.

### 📘 Live documentation → **https://docs.kanmegne.com**

---

## What's here

| Repo | What it is |
|---|---|
| [**azure-cloud-platform**](https://github.com/cloudkanmegnelab/azure-cloud-platform) | The platform: Terraform (permanent *landing zone* + ephemeral AKS), GitOps (Argo CD), CI/CD (GitHub Actions + OIDC), operator & build-from-zero playbooks, ADRs, and tied-to-the-code concept/revision docs. |

## The idea

- **Ephemeral by design** — `terraform apply` in the morning, `terraform destroy` at night; a nightly
  auto-destroy is the real cost brake (a budget alert only *warns*).
- **Two workload profiles** — **Enterprise** (insurance IS, Microsoft Entra ID SSO) and **Startup**
  (cloud-native + RAG).
- **Zero secrets in Git** — GitHub → Azure via **OIDC federation**; pods → Key Vault via **Workload
  Identity**.
- **Everything as code** — nothing clicked in the portal.

## Stack

`Azure` · `AKS` · `Terraform` · `GitOps / Argo CD` · `Cilium (eBPF)` · `Microsoft Entra ID` ·
`Azure Key Vault` · `ACR` · `GitHub Actions (OIDC)` · `Docusaurus`

## Positioning

**Software Engineer — Cloud & AI Platform Engineering / Distributed Systems.**
Facets exercised here: *Platform Engineer · DevOps · SRE · Cloud Solution Architect · AI Engineer.*

---

<sub>Companion to an always-on showcase (Docker Compose on a VPS) and the application source repos.
The full architecture, ADRs, cost model, and the <em>build-it-from-zero</em> playbook live at
<a href="https://docs.kanmegne.com">docs.kanmegne.com</a>.</sub>
