
# Infrastructure as Code (IaC) Delivery at [Your Org / Team]

We provision infrastructure declaratively using **OpenTofu** (Terraform-compatible) through our **Internal Developer Portal (IDP)**.  
Delivery follows two models, both powered by **Harness IaCM** (workspaces, state management) and GitOps principles.

## 1. Golden Paths – Recommended Production Flow

Developers request pre-approved **blueprints** via the IDP.  
Platform team owns **composite wrappers** that consume **core modules** built by Cloud Engineering.  
Wrappers deliver complete, opinionated stacks (networking, security, observability + RDS, S3, Lambda, VPC, etc.).

**Key benefits**
- Single **central repository** owned by Platform team  
  → One folder per business application + environment (dev/test/prod)  
  → No workspace sprawl, strong governance
- **Harness IaCM** manages per-app/env workspaces and state
- **Day-2 operations** (IAM policies, SG rules, etc.) are rare — blueprints include most integrations and least-privilege defaults out of the box

### Golden Paths Diagram

![Golden Paths Flow](https://via.placeholder.com/800x450.png?text=Golden+Paths+Diagram)  
*(Replace with actual image path or embed from repo / external host)*

<!-- Example if hosting images in repo:
![Golden Paths Flow](./docs/images/golden-paths-flow.png)
-->

## 2. BYOC – Bring Your Own Code (Legacy / Custom Flow)

Developers request a **scaffolded repository** from IDP.  
Scaffold includes:
- Best-practice directory layout
- Sample modules & tests
- Ready CI/CD pipeline
- **BYOP** placeholder (Bring Your Own Policy) for custom IAM policies, Security Group rules, etc.

Developers write their own OpenTofu/Terraform code.

**GitOps workflow**
- Commit to `dev` branch → automatic `terraform plan` (preview only)
- Merge/PR to `main` → automatic `terraform apply`

More flexibility, higher ownership & maintenance.

### BYOC Diagram

![BYOC GitOps Flow](https://via.placeholder.com/800x450.png?text=BYOC+GitOps+Flow)  
*(Replace with actual image path or embed from repo / external host)*

<!-- Example if hosting images in repo:
![BYOC Flow](./docs/images/byoc-flow.png)
-->

## Comparison

| Aspect                  | Golden Paths (Recommended)                     | BYOC (Self-Service / Custom)                  |
|-------------------------|------------------------------------------------|-----------------------------------------------|
| **Target use case**     | Standard production workloads                  | Experimental, unique, or legacy patterns      |
| **Code ownership**      | Platform + Cloud Engineering                   | Application / Developer team                  |
| **Repository**          | Single central repo (app/env folders)          | Per-team scaffolded repo                      |
| **Customization**       | Medium (within blueprint constraints)          | High                                          |
| **Day-2 operations**    | Handled by platform (low delta)                | Developer provides BYOP policies              |
| **Governance & drift**  | Strong (central control, least-privilege)      | Good (pipeline + reviews), more manual        |
| **Time to first deploy**| Very fast                                      | Moderate (scaffolding + coding)               |
| **Risk / operational toil** | Low                                         | Higher                                        |

## Recommendation (2026)

**Start with Golden Paths** — they cover **80–90%** of use cases with:

- Faster time-to-value
- Stronger security & consistency
- Lower long-term toil & drift risk

**Use BYOC only** when requirements fall significantly outside existing golden-path blueprints (now rare in a mature IDP).

This model gives teams speed + safety for the majority of workloads while keeping flexibility available for true edge cases.

Questions? Reach out to #platform-engineering or check the [IaC Playbook](./docs/iac-playbook.md).
