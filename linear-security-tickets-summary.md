# Linear Security/Vulnerability Tickets Summary

**Generated:** 2026-05-08
**Purpose:** Deduplication reference for security scan findings

---

## Organization Structure (Relevant Security Teams)

| Team | Key | Description |
|------|-----|-------------|
| Security & IT | SECIT | Primary security team for vulnerability management |
| Security Requests | SECREQ | Intake for security requests, vendor reviews, reports |
| Security Operations | SECOPS | SecOps - detection, response, infrastructure hardening |
| DevOps | DEVOPS | Infrastructure and deployment security |
| EPD | EPD | Engineering - handles dependency/repo vulnerabilities |
| Platform | PLA | Platform team - auth, session management |

**Key Labels:** `Vulnerability`, `Product Security`, `XBOW`, `prodsec-ai`, `VDP`, `2025-pentest`, `CWE-*` series

---

## OPEN Security/Vulnerability Issues (Active, Todo, Backlog, In Review, Triage)

### Critical / High Priority

| ID | Title | Status | Priority | Team | Labels |
|----|-------|--------|----------|------|--------|
| SECIT-770 | Publicly exposed container with initial access vulns – enterprise-sftp-sftpgo (CVE-2025-59937) | In Progress | High | Security & IT | Vulnerability |
| SECIT-764 | Review authentication, authorization, and data exposure (GetLabs assessment) | Backlog | High | Security & IT | Product Security |
| SECIT-760 | Finalize Application Security assessment checklist for acquisitions | Backlog | High | Security & IT | Product Security |
| PLA-1500 | Mobile and Browser Persistent Session Risk – no session expiry | Triage | High | Platform | — |
| EPD-1849 | Update Particle Health service docker images/dependencies to fix vulnerabilities | Todo | High | EPD | — |

### Medium Priority

| ID | Title | Status | Priority | Team | Labels |
|----|-------|--------|----------|------|--------|
| SECIT-165 | LLM Information Exposure via Prompt Injection (pentest finding) | Todo | Medium | Security & IT | CWE-1427, CWE-200, Vulnerability |
| SECIT-141 | GoLang Vulnerability in Production (CVE-2024-45337 in golang.org/x/crypto) | Todo | Medium | Security & IT | Vulnerability |
| SECIT-471 | AI-Chat Serialization Injection Vulnerability in LangChain/LangChainJS | Todo | Medium | Security & IT | Vulnerability |
| SECIT-361 | Promo Code Brute-Force Vulnerability – Missing Rate Limiting | In Review | Medium | Security & IT | CWE-307, CWE-200, Vulnerability |
| SECIT-690 | [XBOW] Information Disclosure in CopilotKit /info Endpoint | Todo | Medium | Security & IT | XBOW, CWE-200, Vulnerability |
| SECOPS-250 | Fix DMARC/SPF email spoofing vulnerabilities on functionhealth.ai and .com | Todo | Low | Security Operations | VDP |

### Low Priority / Backlog

| ID | Title | Status | Priority | Team | Labels |
|----|-------|--------|----------|------|--------|
| SECIT-178 | Android – Vulnerable dependencies (pentest finding, outdated libs with CVEs) | Todo | Low | Security & IT | CWE-1395, Vulnerability |
| SECIT-413 | Missing security.txt File | Todo | Low | Security & IT | Vulnerability |
| SECIT-783 | Generate remediation PRs for safe vulnerability classes (Dependabot) | Backlog | Low | Security & IT | Product Security |
| EPD-32 | Android – Vulnerable dependencies (duplicate/child of SECIT-178) | Todo | Low | EPD | — |
| AII2-199 | Remove unneeded dependencies and upgrade out-of-date deps with CVE issues | Todo | None | AI Infra | — |

---

## RECENTLY CLOSED (Completed/Canceled) Security Vulnerability Issues

### Product Security / Application-Level Findings

| ID | Title | Status | Priority | Description Summary |
|----|-------|--------|----------|---------------------|
| SECIT-347 | Critical PHI Exposure via Unauthenticated API Endpoint | Done | Urgent | Unauthenticated GET /v1/results-report exposed PHI with only patient_id |
| SECIT-383 | IDOR Vulnerability in /get-recommendations Exposes User Biomarker Data | Done | High | IDOR on recommendations endpoint, no auth check on patient_id |
| SECIT-382 | Unauthenticated User Creation via /api/v1/new-patient – Pre-Account Takeover | Done | High | No auth on user creation endpoint, enabling account pre-registration |
| SECIT-56 | Intercom/Decagon Chat Session Hijack via Unauthenticated PID Access | Done | High | Chat widget impersonation using known patient IDs |
| SECIT-74 | Firebase DB vulnerable to full read/write by any authenticated user | Done | High | Firebase RTDB rules allowed any authed user full access |
| SECIT-118 | SSH Auth Bypass via PublicKeyCallback | Done | High | SSH public key auth bypass in prod GKE cluster |
| SECREQ-520 | Gift Card Generation Replay Attack | Done | High | No idempotency on gift card generation, replay attack possible |
| PLA-1029 | Allowlist theme values from user settings API (Stored XSS) | Done | Urgent | Stored XSS via arbitrary theme field in user settings |
| SECIT-168 | No restrictions on file upload (WSTG: BUSL-08) | Done | Medium | Profile picture upload accepted arbitrary file types including HTML |
| SECIT-198 | Information exposure via SDL query (GraphQL schema leak) | Done | Medium | GraphQL schema/SDL fully exposed to unauthenticated users |
| SECIT-514 | CVE-2026-22028 – HTML Injection in Admin app | Canceled | Medium | HTML injection in admin app (Next.js), assessed as medium-high actual risk |
| SECIT-164 | Vulnerable dependencies in use (pentest: requests, urllib3, aiohttp, etc.) | Canceled | Medium | Outdated dependencies flagged during 2025 pentest |
| SECIT-52 | Personal Email Addresses in Slack Including Admin Accounts | Canceled | Medium | Non-corporate emails used for Slack admin accounts |
| SECOPS-77 | Remediate Privilege Escalation via hardcoded credentials | Done | Urgent | Hardcoded credentials enabling privilege escalation |

### Infrastructure Vulnerability Findings (Wiz/Internal)

| ID | Title | Status | Priority | Description Summary |
|----|-------|--------|----------|---------------------|
| SECIT-342 | Privilege Escalation and Lateral Movement (wearables-service) | Done | High | Internet-exposed Cloud Run with initial access vulns + TF state access |
| SECIT-346 | Dicom Systems Server – SSRF vulnerabilities using IMDSv1 | Done | High | Public EC2 with SSRF vulns and IMDSv1 enabled |
| SECIT-705 | Andrei-flash-infra – initial access vulns + cleartext AWS keys | Done | High | Public EC2 with CVE-2023-6015 (mlflow) + cleartext AWS keys with wildcard |
| SECIT-638 | member-app – Internet-facing with initial access vulnerabilities | Done | High | Multiple member-app Cloud Run revisions with vulns |
| SECIT-643 | production-admin-app-fe-next-00231 – Internet-facing with vulns | Done | High | Admin app prod Cloud Run with initial access vulnerabilities |
| SECIT-645 | access code service – Internet-facing with vulns | Done | High | Access code service Cloud Run with vulnerability + sensitive data access |
| SECIT-517 | production-admin-app-fe-next-00217 – Critical vuln | Done | High | Critical initial access vulnerability in admin app prod |
| SECIT-402 | production-admin-app-fe-next-00209 – CVE-2025-65945 | Done | High | Admin app Cloud Run with CVE-2025-65945 |
| SECIT-657 | production-admin-app-fe-next-00232 – basic-ftp CVE-2026-27699 | Done | Medium | basic-ftp < 5.2.0 vulnerability in admin app |
| SECIT-192 | Publicly exposed development-admin-app-fe-next Cloud Runs | Done | High | Multiple dev Cloud Run functions with initial access vulns |
| SECIT-191 | Publicly exposed run-rag-poc Cloud Run | Done | High | RAG PoC Cloud Run with initial access vulnerability |
| SECIT-193 | Publicly exposed development-grail-rpa Cloud Run | Done | High | Grail RPA Cloud Run with initial access vulnerability |
| SECIT-195 | Publicly exposed production-auth-service Cloud Run | Done | High | Auth service prod with initial access vulnerability |
| SECIT-227 | Publicly exposed development-recommend-service | Done | High | Recommendation service with initial access vulnerability |
| SECIT-329 | Publicly exposed development-member-app-mid-8 | Done | High | Member app mid Cloud Run with initial access vulnerability |
| SECIT-344 | Publicly exposed production-particlehealth-service | Done | High | Particle Health Cloud Run with vulnerability |
| SECIT-345 | Publicly exposed production-member-ingest-service | Done | High | Member ingest service with vulnerability |
| SECIT-348 | Publicly exposed development-admin-app-backend | Done | High | Admin app backend with initial access vulnerability |
| SECIT-350 | stripe-subscription-logs – CVE-2024-6827 (gunicorn) | Done | High | Stripe subscription service with gunicorn vulnerability |
| SECIT-351 | development-member-app-mid-0 – CVE-2025-58050 | Done | High | Member app mid with system-level vulnerability |
| SECIT-706 | development-admin-app-backend-01730 – initial access vuln | Done | High | Admin app backend serverless with initial access vulnerability |
| SECIT-725 | Node.js vulnerability on datawarehouse VM | Done | High | Windows VM with vulnerable Node.js |
| SECIT-726 | inetutils-telnet vuln on MIL-ext-data-procurement | Done | High | Linux VM with exploitable telnet package |
| SECIT-727 | telnet vuln on MIL-ext-data-procurement | Done | High | Linux VM with exploitable telnet package |
| SECIT-728 | inetutils-telnet vuln on data-pipeline-96vCPUs | Done | High | Linux VM with exploitable telnet package |
| SECIT-729 | inetutils-telnet vuln on Reporter-llm-api | Done | High | Linux VM with exploitable telnet package |
| SECIT-730 | telnet vuln on Reporter-llm-api | Done | High | Linux VM with exploitable telnet package |
| SECIT-733 | httpd vuln on Dicom Systems Server Staging | Done | High | Linux VM with exploitable httpd package |

### CVE / Dependency Vulnerabilities (Repo-Level)

| ID | Title | Status | Priority | Description Summary |
|----|-------|--------|----------|---------------------|
| SECREQ-626 | Critical Vulnerabilities in React and Next.js (RSC RCE) | Done | High | Insecure deserialization in React Server Components Flight protocol |
| SECREQ-628 | Critical Vulnerabilities in React and Next.js – FunctionHealth | Done | None | Follow-up to SECREQ-626 for FH-specific remediation |
| EPD-3717 | h11 package critical CVE-2025-43859 | Done | None | h11 dependency of httpcore with critical CVE |
| EPD-3478 | Health gorilla repo jinja2 CVEs | Done | None | Jinja2 CVE in health-gorilla-services |
| EPD-3477 | particle-health-flat-service CVE for starlette | Done | None | Starlette CVE requiring FastAPI update |
| EPD-3955 | emr-service and particle-health-file-service CVE (retry pkg) | Canceled | None | retry library dependency with CVE |
| EPD-2267 | Fix starlette CVE in EMR service | Done | None | Starlette CVE in EMR service |
| DEVOPS-64 | Multiple Vulnerabilities in cloud_functions (setuptools command injection) | Canceled | Medium | setuptools command injection via package URL + others |
| DEVOPS-814 | Patch SSRF vulnerability in actions.git PR 59 | Done | None | CodeQL flagged SSRF – URL depends on user-provided value |

---

## Key Vulnerability Categories Found in Linear

| Category | Example Issues | Open Count |
|----------|---------------|------------|
| **Prompt Injection / LLM** | SECIT-165 | 1 open |
| **IDOR / Broken Access Control** | SECIT-383 (closed), SECIT-347 (closed) | 0 open |
| **XSS** | PLA-1029 (closed, stored XSS via theme field) | 0 open |
| **SSRF** | SECIT-346 (closed), DEVOPS-814 (closed) | 0 open |
| **Auth Bypass** | SECIT-118 (closed), SECIT-382 (closed) | 0 open |
| **Privilege Escalation** | SECIT-342 (closed), SECOPS-77 (closed) | 0 open |
| **Session Management** | PLA-1500 (open, persistent sessions) | 1 open |
| **Information Disclosure** | SECIT-690 (open), SECIT-198 (closed) | 1 open |
| **Dependency CVEs** | SECIT-770 (open), many closed | 3+ open |
| **Missing Rate Limiting** | SECIT-361 (in review) | 1 open |
| **File Upload** | SECIT-168 (closed) | 0 open |
| **Serialization/Deserialization** | SECIT-471 (open), SECREQ-626 (closed) | 1 open |
| **HTML/Code Injection** | SECIT-514 (canceled) | 0 open |
| **Email Security (DMARC/SPF)** | SECOPS-250 (open) | 1 open |
| **Exposed Infrastructure** | Many SECIT-xxx (mostly closed) | 1 open (SECIT-770) |

---

## Notes for Deduplication

1. **Vulnerability label**: The `Vulnerability` label (ID: `5a353184-ccd3-402b-90b9-ed3862f99915`) is the primary tag used for security findings.
2. **XBOW label**: Used for findings from the XBOW automated scanner.
3. **prodsec-ai label**: Used for the automated recon and vulnerability analysis agents project.
4. **2025-pentest label**: Used for findings from the 2025 penetration test (Sekurno).
5. **CWE labels**: Various CWE labels exist (CWE-200, CWE-284, CWE-307, CWE-434, CWE-639, CWE-840, CWE-862, CWE-1395, CWE-1427).
6. **Primary security teams**: SECIT (Security & IT), SECREQ (Security Requests), SECOPS (Security Operations).
7. **Most infrastructure vulns (Wiz findings)** have been closed. The main open one is SECIT-770 (SFTPGo).
8. **Product security findings** from pentests and internal reviews are tracked under the "2025 Penetration Test Issues" project.
