# Existing Linear Vulnerability Tickets

*Generated: 2026-05-11 — For deduplication against new scan findings*

## Summary Statistics

- **Total vulnerability tickets found:** 165+
- **Label used for query:** "Vulnerability"
- **Related labels found:** XSS, XBOW, GETLABS, prodsec-ai, CWE-840, CWE-862, Security Review, UAP

---

## Active / Open Vulnerabilities (Triage, Backlog, Todo, In Progress)

### CRITICAL / URGENT Priority

| ID | Title | Status | Severity |
|---|---|---|---|
| SECIT-686 | MCS Unauthenticated PHI Exposure | In Progress | High (P1) |

### HIGH Priority — Infrastructure / Cloud

| ID | Title | Status | Area |
|---|---|---|---|
| SECIT-790 | Twilio Auth Token in Kubernetes ConfigMap Instead of Secret | Triage | Infra (GKE) |
| SECIT-788 | GKE Master Authorized Networks Open to 0.0.0.0/0 | Triage | Infra (GKE) |
| SECIT-770 | Publicly exposed container with initial access vulns — enterprise-sftp-sftpgo (CVE-2025-59937) | In Progress | Infra |
| SECIT-769 | Admin Impersonation Login Page Publicly Accessible — /admin-login | Triage | Web App |
| SECIT-743 | Missing Critical Windows Server 2019 patch — auto-receive-instance | Triage | Infra (Windows) |
| SECIT-737 | Vulnerable container image flash-infra-flash-orthanc in dev-flash-infra-ecs | Triage | Infra (Container) |
| SECIT-736 | Vulnerable container image flash-infra-dicom-systems-orthanc in dev-flash-infra-ecs | Triage | Infra (Container) |
| SECIT-624 | Publicly Exposed MongoDB Instances Hosting PII and PHI | In Progress | Infra (DB) |
| SECOPS-536 | PHI/PII exposure in questapi logs — Datadog SDS insufficient | In Progress | Logging |
| SECIT-162 | Hardcoded and default credentials in repos | Done | Code |
| DEVOPS-1458 | Refactor usage of function-prod-connector (security risk) | Todo | Infra (VPC) |

### HIGH Priority — Application Security

| ID | Title | Status | Area |
|---|---|---|---|
| SECIT-786 | IDOR: Missing Auth on PATCH /appointment-requests/:id/cancel (External API) | Backlog | API (GETLABS) |
| SECIT-785 | IDOR: Missing Auth on GET /appointment/:id/collected-data-raw (External API) | Backlog | API (GETLABS) |
| SECIT-784 | IDOR: Missing Auth on GET /appointment/:id/collected-data (External API) | Backlog | API (GETLABS) |
| SECIT-750 | [GETLABS] IDOR Read — Unauthorized Access to Staff User Data via GET /user/staff | Triage | API (GETLABS) |
| SECIT-749 | [GETLABS] Mass Assignment — PIN Field Injection via PATCH /user/staff/:id | Triage | API (GETLABS) |
| SECIT-748 | [GETLABS] IDOR Write — Unauthorized Modification of Staff Users via PATCH /user/staff/:id | Triage | API (GETLABS) |
| SECIT-711 | [GETLABS] Unrestricted File Upload — POST /file accepts SVG, HTML, PHP, JS | Triage | API (GETLABS) |
| SECIT-710 | [GETLABS] Stored XSS via SVG upload — CDN serves application/xml without nosniff | Triage | Web (GETLABS) |
| SECIT-713 | [GETLABS] Admin can read/overwrite other admins' PINs via staff profile API | Backlog | API (GETLABS) |
| SECIT-692 | [XBOW] Authentication Bypass in /login/email — Email-Only Token Issuance | Todo | API (Auth) |
| SECIT-689 | [XBOW] Payment Bypass in Gift Purchase — Unlimited Free Gift Codes | Todo | API (Business Logic) |

### MEDIUM Priority — Application Security

| ID | Title | Status | Area |
|---|---|---|---|
| SECIT-794 | ExternalDNS Service Account Has Overly Broad dns.admin Role | Triage | Infra (GCP IAM) |
| SECIT-793 | Long-Lived GCP Service Account Keys Created Alongside Workload Identity | Triage | Infra (GCP) |
| SECIT-792 | Missing Network Policy in GKE Cluster — Unrestricted Pod-to-Pod Communication | Triage | Infra (GKE) |
| SECIT-791 | Missing Binary Authorization in GKE Cluster | Triage | Infra (GKE) |
| SECIT-789 | Missing Application-Layer Secrets Encryption in GKE Cluster | Triage | Infra (GKE) |
| SECIT-787 | IDOR: Missing Authorization on GET /appointment/:id/group (Internal API) | Backlog | API (GETLABS) |
| SECIT-772 | [GETLABS] Missing Rate Limiting on POST /lab-sample-guidelines | Triage | API (GETLABS) |
| SECIT-771 | [GETLABS] Missing Rate Limiting on POST /routing-groups | Triage | API (GETLABS) |
| SECIT-753 | [GETLABS] Unauthenticated Partner Data Enumeration — GET /partner-url-referrer | Triage | API (GETLABS) |
| SECIT-751 | [GETLABS] Sensitive Data Exposure — Lockscreen PIN Stored in Plaintext | Triage | API (GETLABS) |
| SECIT-747 | [XBOW][EZRA] DOM XSS in / (Homepage) via lucid_core Parameter | Backlog | Web (EZRA) |
| SECIT-746 | [XBOW][EZRA] Reflected XSS in /en-gb/care-team via lucid_core Parameter | Backlog | Web (EZRA) |
| SECIT-745 | [XBOW][EZRA] Open Redirect in /care-team via lucid_core Parameter | Backlog | Web (EZRA) |
| SECIT-744 | [XBOW][EZRA] DOM XSS in /care-team via lucid_core Parameter | Backlog | Web (EZRA) |
| SECIT-740 | [GETLABS] Missing Uniqueness Constraint on Product key Field | Triage | API (GETLABS) |
| SECIT-739 | [GETLABS] Unauthenticated Access to Partner Configuration Data | Triage | API (GETLABS) |
| SECIT-712 | [GETLABS] POST /file validation error leaks internal file purpose enum | Triage | API (GETLABS) |
| SECIT-709 | [GETLABS] Stored XSS via lastName HTML injection — POST /auth/register | Triage | API (GETLABS) |
| SECIT-708 | [GETLABS] CDN misconfiguration — X-Content-Type-Options: nosniff missing | Triage | Infra (CDN) |
| SECIT-697 | [XBOW] Exposed Developer Tools Page at /devTools | Todo | Web App |
| SECIT-696 | [XBOW] IDOR in Appointment API — Enumeration of Patient Appointments | Todo | API |
| SECIT-695 | [XBOW] Auth Tokens Exposed in localStorage — Full Account Takeover | Todo | Web App |
| SECIT-694 | [XBOW] Internal Guardrail Prompt & Orchestration Metadata Leaked | Todo | API (AI Chat) |
| SECIT-693 | [XBOW] Missing Access Control on /medical-docs/version | Todo | API |
| SECIT-691 | [XBOW] GraphQL Introspection Enabled on CopilotKit /copilotkit | Todo | API (GraphQL) |
| SECIT-690 | [XBOW] Information Disclosure in CopilotKit /info Endpoint | Todo | API (AI Chat) |
| SECIT-688 | [XBOW] Source Code Disclosure via Exposed Source Map on dev | Todo | Web App |
| SECIT-160 | Hardcoded Secrets in Terraform State Files | In Progress | Infra |
| SECOPS-133 | Over Privileged Service Accounts | Todo | GCP IAM |
| SECIT-469 | PHI Exfiltration via Link Smuggling | Todo | AI Chat |
| SECIT-468 | Memory Poisoning via Emotional Manipulation | Todo | AI Chat |
| SECIT-464 | Enable Rate Limiting for MCP Endpoints | Todo | Infra |
| SECIT-463 | Verify JWT Algorithm Validation | Todo | Auth |
| SECIT-471 | AI-Chat Vulnerable to Serialization Injection in LangChain | Todo | AI Chat |
| SECIT-460 | Publicly Accessible Development Intercom Instance | Done | Web App |
| SECIT-407 | Missing Permissions-Policy Header | In Review | Web |
| SECIT-361 | Promo Code Brute-Force Vulnerability — Missing Rate Limiting | In Review | API |
| SECIT-362 | Unauthenticated Exposure of Product Catalog and Pricing Details | Todo | API |
| SECIT-360 | Hardcoded API Key Leaking Through Authentication Flow | Todo | Auth |
| SECIT-387 | Unauthenticated Webhook Endpoint in Production Gateway | Todo | API |
| SECIT-386 | Public Webhook and Deploy Endpoints in dxdora Dev Service | Todo | API |
| SECIT-384 | Unauthenticated Access to /medical-docs/version Endpoint | Todo | API |
| SECIT-385 | Unauthenticated Access to /product/list Exposes Product Catalog | Todo | API |
| SECIT-381 | Pre-Account Takeover via Unverified Email Sessions (EZRA) | In Progress | Auth |
| SECIT-353 | Weak DKIM keys (mailgun) | Todo | Email |
| SECIT-189 | Admin App Dev — Exposed to Internet | Backlog | Infra |
| SECIT-157 | ArgoCD Dev UI/API & Swagger Publicly Exposed | In Progress | Infra |
| SECIT-165 | LLM — Information Exposure via Prompt Injection | Todo | AI |
| SECIT-177 | Mobile API — Open redirect in Terra integration | Todo | Mobile API |
| SECIT-169 | LLM — Unnecessary metadata disclosure | In Progress | API |
| SECREQ-400 | Server-side request forgery in actions/freshpaint-proxy | In Progress | SSRF |
| SECREQ-502 | Admin App — Open Redirect (Logout Callback) | Todo | Web |
| SECIT-173 | Missing USER Directive in Dockerfile | In Progress | Infra |
| SECIT-172 | Services running with writable root filesystem | In Progress | Infra |
| SECIT-216 | Overly Permissive Firewall Rules | Todo | Infra (GCP) |
| EPD-11405 | Secure Cloud Run dev ingress — switch from public to internal | Pending Deploy | Infra |
| SECIT-141 | GoLang Vulnerability in Production Environment (CVE-2024-45337) | Todo | Infra |
| SECIT-156 | Langsmith API Key Committed to GitHub | Todo | Secrets |
| SECIT-221 | Weak Cipher Suites (TLS) | Todo | Infra |
| SECOPS-4 | Enforce Encrypted Connections for All DBs | Backlog | DB |

### LOW Priority

| ID | Title | Status | Area |
|---|---|---|---|
| SECIT-742 | [GETLABS] POST /lab-location/import-csv returns 500 | Backlog | API (GETLABS) |
| SECIT-741 | [GETLABS] GET /quality-investigation/export-csv returns 500 | Backlog | API (GETLABS) |
| SECIT-752 | [GETLABS] Host Header Injection — GET /partner-url-referrer | Triage | API (GETLABS) |
| SECIT-738 | [GETLABS] Information Disclosure — React Stack Trace | Triage | Web (GETLABS) |
| SECIT-413 | Missing security.txt File | Todo | Web |
| SECIT-411 | Missing Clear-Site-Data Header | Todo | Web |
| SECIT-412 | Missing X-Permitted-Cross-Domain-Policies Header | Todo | Web |
| SECIT-408 | Deprecated TLS Versions Enabled (TLS 1.0/1.1) | Todo | Infra |
| SECIT-410 | Missing Subresource Integrity (SRI) on External Scripts | Todo | Web |
| SECIT-178 | Android — Vulnerable dependencies | Todo | Mobile |
| SECIT-179 | Android — Shared libraries lack security flags | Todo | Mobile |
| SECIT-180 | Android — User data stored in cleartext | Todo | Mobile |
| SECIT-181 | iOS — User data stored in cleartext | Todo | Mobile |
| SECIT-182 | Android — Unnecessary permissions | Todo | Mobile |
| SECIT-183 | Android — Application signed with SHA1withRSA | Todo | Mobile |
| SECIT-184 | Android — Application allows backup | Todo | Mobile |
| SECIT-185 | Android — Application shipped with debug file | Todo | Mobile |
| SECIT-187 | Android — Use of non-standard TLS/SSL providers | Todo | Mobile |
| SECIT-188 | Android & iOS — Missing application protections | Todo | Mobile |
| SECIT-465 | Validate Patient ID Format in Identity Mapping | Done | Auth |

---

## Completed / Resolved Vulnerabilities

| ID | Title | Completed | Severity |
|---|---|---|---|
| SECIT-658 | IDOR in Agent Endpoint — Cross-Patient Medical Record Access | 2026-03-13 | P0 Critical |
| SECIT-347 | Critical PHI Exposure via Unauthenticated API Endpoint | 2025-12-08 | P0 Critical |
| SECIT-623 | Critical Privilege Escalation on Admin Portal via Cookie Manipulation | 2026-02-06 | P0 Critical |
| SECIT-151 | Privilege Escalation via Hardcoded Credentials | 2025-09-04 | Critical |
| SECREQ-515 | Exposed PostgreSQL Instance and Default Credentials | 2025-08-21 | Critical |
| SECREQ-469 | Unprotected PHI access through /api/v1/medical-docs | 2025-08-11 | Critical |
| SECIT-687 | [XBOW] Missing Access Control in Firebase Storage Bucket | 2026-04-09 | High |
| SECIT-705 | Internet-facing VM with initial access vulns — Andrei-flash-infra | 2026-04-17 | High |
| SECIT-638 | member-app — Internet-facing with initial access vulns | 2026-04-09 | High |
| SECIT-650 | Exposed Google Maps API Key Enables Access to Gemini AI API | 2026-03-17 | High |
| SECIT-621 | Unauthenticated IDOR allows brute-forcing access codes | 2026-03-03 | High |
| SECIT-622 | Unauthenticated Slack message injection via API | 2026-03-03 | High |
| SECIT-382 | Unauthenticated User Creation via /api/v1/new-patient | 2026-02-02 | High |
| SECIT-383 | IDOR Vulnerability in /get-recommendations | 2025-12-15 | High |
| SECIT-354 | Unauthenticated Account Creation & Onboarding Abuse | 2025-11-17 | High |
| SECIT-613 | Unauthenticated Exposure of Enriched Personal Data via Signup Form | 2026-02-10 | High |
| SECIT-518 | raven-db — AWS database cluster with weak password | 2026-01-26 | High |
| SECREQ-626 | Critical Vulnerabilities in React and Next.js | 2025-12-04 | High |
| SECREQ-520 | Gift Card Generation Replay Attack | 2025-09-03 | High |
| SECREQ-524 | Gift Quantity and Price Manipulation | 2025-09-23 | High |
| SECREQ-495 | GraphQL Introspection Enabled (CopilotKit) | 2026-05-07 | Medium |
| SECREQ-500 | Admin App — Insecure Session Cookie Configuration | 2026-03-06 | Medium |
| SECIT-404 | Missing Strict-Transport-Security (HSTS) Header | 2026-04-07 | Low |
| SECIT-405 | Missing Referrer-Policy Header | 2026-03-26 | Low |
| SECIT-409 | Weak Cipher Suites Enabled | 2026-01-16 | Low |
| SECIT-53 | Clickjacking: Missing X-Frame-Options | 2026-02-05 | Medium |
| SECIT-170 | Misconfigured CORS | 2026-01-27 | Medium |
| SECIT-100 | Mobile and Browser Persistent Session Risk | 2026-01-15 | High |
| SECIT-466 | Add Input Validation to MCP Tools | 2026-01-21 | Medium |
| SECIT-462 | PHI Exposure in Error Messages | 2026-01-08 | High |
| SECIT-461 | Access Tokens Logged in Plaintext | 2026-01-06 | Medium |
| SECIT-467 | Run MCP Container as Non-Root User | 2026-01-07 | Medium |
| SECIT-219 | Prevent Password Brute Force Attack | 2025-11-19 | Medium |
| SECIT-218 | Missing HIPAA Encryption and Data Protection Controls | 2025-11-04 | Medium |
| SECIT-167 | Mobile — IDOR in Plans endpoints | 2025-11-14 | Medium |
| SECIT-176 | Mobile API — IDOR in device disconnecting endpoint | 2025-10-07 | High |
| SECIT-175 | API Mass Assignment (WSTG: INPV-20) | 2025-10-23 | Low |
| SECIT-161 | Insecure Direct Object References — Docs | 2025-09-16 | Urgent |
| SECIT-168 | No restrictions on file upload | 2025-09-23 | Medium |
| SECIT-198 | Information exposure via SDL query | 2025-09-23 | Medium |
| SECIT-199 | GraphQL Endpoint Allows Unauthenticated Introspection | 2025-09-23 | Medium |
| SECIT-194 | Hardcoded Credentials in Instance Startup-Script | 2025-09-19 | High |

---

## Canceled / Risk Accepted

| ID | Title | Area |
|---|---|---|
| SECREQ-501 | Admin App — Improper Error Handling | API |
| SECIT-514 | CVE-2026-22028 — HTML Injection in Admin app | Web |
| SECIT-186 | iOS — Binary contains debugging symbols | Mobile |
| SECIT-403 | Missing Content-Security-Policy (CSP) Header | Web |
| SECIT-140 | Exposed Prometheus Metrics | Infra |
| SECIT-164 | Vulnerable dependencies in use | Dependencies |
| SECIT-71 | Username Enumeration via Password Reset | Auth |
| SECIT-52 | Use of Personal Email Addresses in Slack | Identity |
| SECIT-101 | Publicly Exposed Endpoints without MFA | Web |
| SECIT-197 | Publicly readable bucket — production-fh-code-push-server | Infra |
| SECIT-217 | Lack of service account keys management | GCP IAM |

---

## Key Vulnerability Categories for Deduplication

When deduplicating scan findings, check against these major categories:

1. **IDOR / Missing Authorization (CWE-862, CWE-639):** Many tickets for GETLABS and FH API endpoints
2. **XSS (CWE-79):** GETLABS SVG upload, EZRA Lucid loader DOM XSS, GETLABS lastName injection
3. **Unauthenticated Data Exposure (CWE-200):** Multiple endpoints exposing PII/PHI without auth
4. **Hardcoded Credentials (CWE-798):** Terraform state files, GitHub repos, startup scripts
5. **Infrastructure Misconfigs:** GKE cluster security, open firewall rules, public-facing dev services
6. **Container Vulnerabilities:** Multiple CVEs in container images (flash-orthanc, SFTPGo, etc.)
7. **Missing Security Headers:** HSTS, CSP, Referrer-Policy, Permissions-Policy, nosniff
8. **SSRF:** actions/freshpaint-proxy (SECREQ-400)
9. **Business Logic (CWE-840):** Gift purchase payment bypass, promo code brute-force
10. **Auth Bypass (CWE-287):** Email-only token issuance, cookie-based role manipulation
11. **AI/LLM Security:** Prompt injection, memory poisoning, metadata leakage, PHI exfiltration
12. **Windows Patching:** Multiple Windows Server 2019/2022/2025 missing critical patches
13. **Mobile Security:** Cleartext storage, debug symbols, weak signing, missing protections
14. **File Upload:** Unrestricted file upload accepting SVG/HTML/PHP/JS (GETLABS)
15. **Open Redirects:** EZRA Lucid loader, Admin App logout callback, Terra integration
