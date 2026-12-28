# Cloud / DevOps / SRE Job Market Scan — 2026-12-28

## Summary

- **10 roles** passed all four filters and live validation (target 10–15). 5 are US-remote, 5 are Seattle-area. 0 `[ENERGY]`.
- Best fits: Nordstrom (SOAR/SIEM), Cloudflare SRE Edge, a Leidos DevSecOps role (needs an **active Secret**) and Tailscale Infrastructure.
- Common overlap: Terraform + observability. Ansible appears in 4 of 10.
- 3 of the 10 are weaker fits (app development or customer-facing), listed last.
- **Coverage gaps:** Workday rate-limited (HTTP 429) much of the run. SUSE and Workiva were not searched; CrowdStrike, F5, Red Hat, Palo Alto, Cisco, AT&T, Leidos and Blue Origin only partly. Duke and Sunrun returned zero results on one search.

## Top picks

1. **Nordstrom — Senior Security Engineer, Agentic AI & Automation** `[SEATTLE]`: SOAR/SIEM workflows, Terraform and detection-as-code. Closest to your security telemetry background. Hybrid, 4+ days in office.
2. **Cloudflare — Systems Reliability Engineer, Edge** `[SEATTLE]`: Linux-first SRE with Ansible, Python, Prometheus and Grafana.
3. **Leidos — Senior DevSecOps / Infrastructure Automation Engineer** `[CLEARANCE-ACTIVE]` `[US-CITIZEN]`: Linux hardening, Ansible, Terraform, Python. **Requires an active DoD Secret, which you do not hold.**
4. **Tailscale — Software Engineer, Infrastructure & Tooling**: fully remote; Terraform, observability, incident response.
5. **Leidos — Cloud Engineer (Senior), FEMA**: remote; Ansible, Terraform, Splunk/ELK, Python. No active-clearance line in the posting. Pay is lower ($71,650–$129,250).

## Full shortlist

- **Senior Security Engineer, Agentic AI & Automation** — Nordstrom `[SEATTLE]`
  - Location: Seattle hybrid
  - Posted: Workday "Posted 5 Days Ago" (also on last week's list)
  - Stack: Terraform, Python, SIEM, SOAR, observability
  - Why: SOAR automation and detection pipelines
  - Apply: https://nordstrom.wd501.myworkdayjobs.com/nordstrom_careers/job/Seattle-WA/Senior-Security-Engineer--Agentic-AI---Automation--Hybrid---Seattle--WA-_R-900409-1
  - Verified via: Workday JSON API + WebFetch (2026-12-28)
- **Systems Reliability Engineer (SRE), Edge** — Cloudflare `[SEATTLE]`
  - Location: hybrid; Seattle, Austin, Denver or SF. WA pay $166,000–$229,000
  - Posted: 2026-12-21, 7 days (Greenhouse `first_published`)
  - Stack: Linux, Ansible (one of several options), Python, Prometheus, Grafana
  - Why: Linux automation and reliability at global scale
  - Apply: https://boards.greenhouse.io/cloudflare/jobs/8494821
  - Verified via: Greenhouse JSON API + WebFetch
- **Senior DevSecOps / Infrastructure Automation Engineer** — Leidos `[CLEARANCE-ACTIVE]` `[US-CITIZEN]`
  - Location: US remote, up to 10% travel
  - Posted: Workday "Posted 6 Days Ago"
  - Stack: Linux, Terraform, Ansible, Python, security hardening (STIG)
  - Note: active DoD Secret, IAT Level II cert and a Linux/virtualization cert required
  - Apply: https://leidos.wd5.myworkdayjobs.com/External/job/6314-RemoteTeleworker-US/DEVSECOPS-Infrastructure-Automation-Engineer---Senior_R-00197797
  - Verified via: Workday JSON API
- **Software Engineer, Infrastructure & Tooling** — Tailscale
  - Location: US remote. $163,000–$204,000
  - Posted: 2026-12-23, 5 days (Greenhouse)
  - Stack: Linux, Terraform, Ansible (nice-to-have), observability, Datadog, Prometheus
  - Why: production infrastructure and least-privilege access; Go is used heavily
  - Apply: https://job-boards.greenhouse.io/tailscale/jobs/4766957005
  - Verified via: Greenhouse JSON API + WebFetch
- **Cloud Engineer (Senior)** — Leidos (FEMA)
  - Location: US remote. $71,650–$129,250
  - Posted: Workday "Posted 4 Days Ago"
  - Stack: Ansible, Terraform, Python, Splunk
  - Why: multi-cloud hardening (STIG, FedRAMP)
  - Apply: https://leidos.wd5.myworkdayjobs.com/External/job/6314-RemoteTeleworker-US/Cloud-Engineer--Senior-_R-00199931
  - Verified via: Workday JSON API
- **Senior Site Reliability Engineer (Auth0)** — Okta `[SEATTLE]`
  - Location: Bellevue hybrid (also Chicago, NY, DC)
  - Posted: 2026-12-15, 13 days (Greenhouse) — ages out tomorrow or the day after
  - Stack: Terraform, observability
  - Why: reliability and incident ownership
  - Apply: https://job-boards.greenhouse.io/okta/jobs/8486261
  - Verified via: Greenhouse JSON API + WebFetch of the API. The link redirects to okta.com, which this session cannot reach.
- **Software Engineer, Distributed Systems Reliability** — OpenAI `[SEATTLE]`
  - Location: onsite; Seattle, SF or Mountain View
  - Posted: 2026-12-17, 11 days (Ashby)
  - Stack: Linux, Terraform (preferred), Datadog, Prometheus, Grafana, Splunk
  - Why: infrastructure reliability and observability
  - Apply: https://jobs.ashbyhq.com/openai/3403e819-6b6b-4127-abf2-027d28dcee23
  - Verified via: Ashby JSON API (the web page does not render the description for WebFetch)

### Weaker fits

- **Senior FDE, Digital & AI Sovereignty** — Tailscale
  - Location: US remote, some on-site customer work. $181,000–$226,000
  - Posted: 2026-12-17, 11 days (Greenhouse)
  - Stack: Linux, Terraform, Python, logging integrations
  - Caveat: customer deployment role
  - Apply: https://job-boards.greenhouse.io/tailscale/jobs/4763147005
  - Verified via: Greenhouse JSON API
- **Software Engineer, Backend** — Tailscale
  - Location: US remote. $163,000–$226,000
  - Posted: 2026-12-22, 6 days (Greenhouse)
  - Stack: Terraform (a provider the team builds), SIEM (log streaming feature), observability
  - Caveat: Go product development, not infrastructure
  - Apply: https://job-boards.greenhouse.io/tailscale/jobs/4766389005
  - Verified via: Greenhouse JSON API
- **Principal Software Engineer** — Cloudflare `[SEATTLE]`
  - Location: hybrid, Seattle among several cities
  - Posted: 2026-12-21, 7 days (Greenhouse)
  - Stack: Terraform (familiarity), Prometheus, Grafana
  - Caveat: application platform development, 10+ years
  - Apply: https://boards.greenhouse.io/cloudflare/jobs/8456893
  - Verified via: Greenhouse JSON API

## Left out

- Zscaler Federal SRE roles (active Secret): hybrid Colorado Springs, so they fail the location filter.
- Blue Origin SRE III (Seattle): full-stack app work with no observability or security requirement.
- Jobgether listings: intermediary posting for unnamed employers.
- Okta 8359941: San Francisco pay band only, no clear remote option.
- OpenAI Delivery/CD (Seattle option): no explicit observability or security requirement.

## Sources & method

- **Queried 2026-12-28:** Greenhouse, Ashby and Lever board APIs for the employers in `resources/sources.md` plus a discovery set; Workday JSON APIs (partial, see above); 3 web searches. Per-board detail is in `logs/job-market-scan-2026-12-28.json`.
- **Filters:** Terraform/Ansible named; observability/SIEM/security; US-remote or Seattle-area; posted within 14 days.
- **Dates:** ages are counted from 2026-12-28. Greenhouse uses `first_published`.
