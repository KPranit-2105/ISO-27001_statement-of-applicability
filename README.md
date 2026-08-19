# ISO/IEC 27001:2022 Statement of Applicability (SoA) Case Study

[![ISO 27001:2022](https://img.shields.io/badge/Standard-ISO%2FIEC%2027001%3A2022-blue.svg)](https://www.iso.org/standard/27001)
[![Annex A Controls](https://img.shields.io/badge/Annex%20A-93%20Controls%20Evaluated-green.svg)](#statement-of-applicability-summary)
[![Operating Model](https://img.shields.io/badge/Architecture-100%25%20Cloud--Native%20AWS-orange.svg)](scenario/company-profile.md)
[![Workforce](https://img.shields.io/badge/Workforce-100%25%20Remote--First-purple.svg)](isms/isms-scope.md)

---

> ### 🚨 PORTFOLIO DISCLAIMER
> This repository is a **simulated Information Security Management System (ISMS) portfolio case study** created for **CloudNative Analytics Ltd**. It demonstrates practical, audit-defensible GRC engineering, risk assessment, Annex A applicability analysis, and auditor defense strategies. **It does not represent a real commercial entity, live audit, or active ISO/IEC 27001:2022 certification.**

---

## 📌 Project Overview & Scenario Context

**CloudNative Analytics Ltd (CNA)** is a fictional B2B SaaS data analytics platform providing real-time telemetry processing for 200+ enterprise customers. 

Operating as a **100% remote-first organization** hosted entirely on **Amazon Web Services (AWS)** without physical corporate offices or server rooms, CNA requires a risk-driven **Statement of Applicability (SoA)** to satisfy enterprise sales SLAs and achieve ISO/IEC 27001:2022 certification.

### Junior vs. Senior GRC Approach
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      SOA: JUNIOR VS EXPERIENCED APPROACH                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   JUNIOR APPROACH                       EXPERIENCED GRC APPROACH            │
│   ───────────────                       ────────────────────────            │
│   Include all 93 controls "to be safe"  Include only what is risk-justified │
│   Mark controls "Implemented"           Honest implementation accounting    │
│   even when aspirational                (61 Implemented, 14 Partial, 6 Plan)│
│   Avoid exclusions (feel risky)         Defend exclusions confidently       │
│   Generic justifications                Traceable risk-to-control links     │
│                                                                             │
│   Result: Audit debt & weak credibility Result: Proportionate & defensible  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 📊 Statement of Applicability Metrics Dashboard

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                 ISO/IEC 27001:2022 ANNEX A SUMMARY METRICS                  │
├─────────────────────────────────────────────────────────────────────────────┤
│  Total Annex A Controls Evaluated   │  93 Controls                          │
│  Applicable Controls                │  81 Controls (87.1%)                  │
│  Excluded Controls (Defended)       │  12 Controls (12.9%)                  │
│  Implemented Controls               │  67 Controls (82.7% of applicable)    │
│  Partially Implemented Controls     │  11 Controls (13.6% of applicable)    │
│  Planned Controls                   │   3 Controls (3.7% of applicable)     │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Breakdown by ISO 27001:2022 Theme

| Theme | Total | Applicable | Excluded | Implemented | Partially Implemented | Planned | Implementation Rate (%) |
|-------|-------|------------|----------|-------------|-----------------------|---------|-------------------------|
| **Theme 5: Organizational** | 37 | 37 | 0 | 30 | 5 | 2 | 81.1% |
| **Theme 6: People** | 8 | 8 | 0 | 7 | 1 | 0 | 87.5% |
| **Theme 7: Physical** | 14 | 3 | 11 | 3 | 0 | 0 | 100.0% (of applicable) |
| **Theme 8: Technological** | 34 | 33 | 1 | 27 | 5 | 1 | 81.8% |
| **TOTAL** | **93** | **81** | **12** | **67** | **11** | **3** | **82.7%** |

---

## 🏗️ Architecture & ISMS Scope Boundary

The ISMS boundary encompasses 100% of CNA’s remote workforce endpoints and AWS Cloud infrastructure (`eu-west-1` primary, `eu-central-1` DR failover).

```mermaid
flowchart TB
    subgraph IN_SCOPE["IN-SCOPE ISMS BOUNDARY — CLOUDNATIVE ANALYTICS LTD"]
        direction TB
        
        subgraph ENDPOINTS["Remote Workforce Endpoints (85 FTEs)"]
            EP1["macOS Laptops (Jamf MDM + CrowdStrike EDR)"]
            EP2["Okta SSO / Adaptive MFA"]
        end
        
        subgraph CLOUD["AWS Production Cloud Infrastructure (eu-west-1 / eu-central-1)"]
            AWS_IAM["AWS IAM / Service Control Policies"]
            AWS_EKS["AWS EKS Microservices (Ingestion API)"]
            AWS_DB["AWS RDS PostgreSQL (Encrypted Multi-AZ)"]
            AWS_S3["AWS S3 Data Lake (KMS Enforced Enc)"]
            AWS_SEC["AWS GuardDuty + CloudTrail + WAF"]
        end
        
        subgraph CODE["Development & Delivery Pipeline"]
            GH["GitHub Enterprise Repos (IaC & Code)"]
            GHA["GitHub Actions CI/CD (SAST & Vulnerability Scans)"]
        end
        
        EP1 -->|MFA Authenticated OIDC| EP2
        EP2 -->|SAML / Role Assumption| AWS_IAM
        AWS_IAM --> AWS_EKS
        AWS_EKS --> AWS_DB
        AWS_EKS --> AWS_S3
        GH -->|Automated IaC Deployment| GHA
        GHA -->|Terraform Deployment| AWS_EKS
    end
    
    subgraph EXCLUDED["EXCLUDED FROM ISMS SCOPE"]
        EX1["Physical Data Center Hardware (Delegated to AWS SOC 2 / ISO 27001)"]
        EX2["Corporate Physical Offices (Zero physical office premises exist)"]
        EX3["Third-Party Code Outsourcing (100% Internal Development)"]
    end

    IN_SCOPE -. Shared Responsibility Boundary .-> EXCLUDED

    classDef inScope fill:#1e293b,stroke:#3b82f6,stroke-width:2px,color:#fff;
    classDef outScope fill:#334155,stroke:#94a3b8,stroke-width:1px,stroke-dasharray: 5 5,color:#cbd5e1;
    class IN_SCOPE inScope;
    class EXCLUDED outScope;
```

---

## 🔗 Risk → Control → Evidence Traceability

```mermaid
flowchart LR
    subgraph RISKS["Identified Risk Scenarios"]
        R001["R-001: IAM Misconfig Data Leak"]
        R002["R-002: Developer Laptop Theft"]
        R003["R-003: CI/CD Supply Chain Attack"]
        R005["R-005: AWS Region Failure"]
    end

    subgraph CONTROLS["Annex A Controls"]
        C515["5.15 Access Control"]
        C824["8.24 Cryptography"]
        C801["8.1 User Endpoints"]
        C825["8.25 Secure SDLC"]
        C813["8.13 Information Backup"]
    end

    subgraph EVIDENCE["Simulated Audit Artifacts"]
        E_ACC["SOP-ACC-02: Okta & AWS Access Log"]
        E_AWS["CFG-AWS-08: Terraform KMS Config"]
        E_MDM["CFG-MDM-01: Jamf FileVault Audit"]
        E_GH["CFG-GH-01: GitHub SAST Log"]
        E_DR["TEST-BCP-09: RDS DR Failover Report"]
    end

    R001 --> C515 & C824
    R002 --> C801 & C824
    R003 --> C825
    R005 --> C813

    C515 --> E_ACC
    C824 --> E_AWS
    C801 --> E_MDM
    C825 --> E_GH
    C813 --> E_DR

    classDef risk fill:#ef4444,stroke:#991b1b,color:#fff;
    classDef control fill:#3b82f6,stroke:#1d4ed8,color:#fff;
    classDef evidence fill:#10b981,stroke:#047857,color:#fff;
    class RISKS risk;
    class CONTROLS control;
    class EVIDENCE evidence;
```

---

## 🚀 6-Month Remediation Lifecycle

```mermaid
flowchart TD
    subgraph PHASE1["Month 1: Gap Assessment & Governance Baseline"]
        P1_1["Finalize ISMS Scope & SoA v1.0"]
        P1_2["Approve Risk Register & Treatment Plan"]
    end

    subgraph PHASE2["Months 2–3: High-Risk Technical Remediation"]
        P2_1["Roll out Endpoint DLP (Control 8.12)"]
        P2_2["Automate SAST/DAST in CI/CD (Controls 8.8, 8.29)"]
        P2_3["Formalize Tier 2/3 Vendor Audits (Controls 5.19–5.22)"]
    end

    subgraph PHASE3["Month 4: Operational Validation & Internal Audit"]
        P4_1["Execute Live RDS DR Failover Drill (Control 5.29)"]
        P4_2["Conduct Independent Internal ISMS Audit (Control 5.35)"]
        P4_3["Execute Management Review Meeting (ISO Clause 9.3)"]
    end

    subgraph PHASE4["Months 5–6: External Certification Audits"]
        P5_1["Stage 1 Documentation Audit (UKAS Accredited CB)"]
        P5_2["Remediate Stage 1 Findings / Minor Opportunities"]
        P6_1["Stage 2 Implementation Audit & Certification Sign-Off"]
    end

    P1_1 --> P1_2
    P1_2 --> P2_1 & P2_2 & P2_3
    P2_1 & P2_2 & P2_3 --> P4_1
    P4_1 --> P4_2 --> P4_3
    P4_3 --> P5_1 --> P5_2 --> P6_1

    classDef p1 fill:#1e293b,stroke:#3b82f6,color:#fff;
    classDef p2 fill:#1e293b,stroke:#f59e0b,color:#fff;
    classDef p3 fill:#1e293b,stroke:#10b981,color:#fff;
    classDef p4 fill:#1e293b,stroke:#8b5cf6,color:#fff;
    class PHASE1 p1;
    class PHASE2 p2;
    class PHASE3 p3;
    class PHASE4 p4;
```

---

## 📁 Repository Structure & Documentation Index

This case study is organized into modular, audit-ready GRC working papers:

```
02-iso27001-statement-of-applicability/
├── README.md                           # Master Portfolio Overview & Metrics Dashboard
├── scenario/
│   └── company-profile.md              # Organization Profile, Tech Stack, & Assets (Step 1)
├── isms/
│   ├── isms-scope.md                   # Clause 4.3 Scope Statement & ISMS Boundaries (Step 2)
│   └── interested-parties.md           # Clause 4.2 Requirements of Interested Parties
├── risk/
│   ├── risk-assessment.md              # Risk Register (R-001..R-012) & 5x5 Methodology (Step 3)
│   └── risk-treatment-plan.md          # Clause 6.1.3 Risk Treatment Schedule & Sign-offs
├── soa/
│   ├── statement-of-applicability.md   # Complete 93 Annex A Control Matrix Table (Steps 4 & 9)
│   ├── annex-a-applicability.md        # Thematic Control Breakdown & Ownership Matrix
│   └── exclusion-analysis.md           # Deep-Dive Defense of 12 Excluded Controls (Step 5)
├── evidence/
│   └── evidence-matrix.md              # Simulated Audit Evidence Index & Log Artifacts (Step 7)
├── remediation/
│   └── remediation-roadmap.md          # 6-Month Strategic Plan & Top 10 Actions (Step 10)
├── audit/
│   └── auditor-questions.md            # 15 ISO Lead Auditor Challenge Scenarios (Step 8)
└── templates/
    └── soa-template.md                 # Reusable Markdown SoA Template
```

---

## 💡 GRC Senior Insights & Reflection

1. **The Hidden Cost of Over-Inclusion ("Audit Debt"):**
   - Including physical controls (e.g., 7.1 perimeters, 7.2 entry) "to be safe" forces an organization to write, maintain, and audit non-existent physical policies. In an audit, declaring an unneeded control as "implemented" creates instant non-conformances when no evidence exists.
2. **Defending Physical Exclusions in Remote-First Companies:**
   - Physical risks to data reside on endpoints (laptops). By applying strong endpoint security (Jamf FileVault encryption, remote wipe, crowdstrike EDR, zero-trust MFA) and delegating server physical security to AWS (verified via SOC 2 Type II), physical control exclusions are 100% defensible.
3. **Honesty as an Audit Asset:**
   - External ISO auditors respect realistic implementation statuses (61 Implemented, 14 Partial, 6 Planned). Attempting to present a 100% compliant ISMS on Day 1 damages credibility and invites deep sampling.

---

## 📄 License & Attribution

This case study is published under the **MIT License**. Created as part of an advanced Information Security GRC Engineering portfolio.
