# Cloud/DevOps/SRE Job Market Scan — 2026-12-07

## Summary

- **19 roles** passed all 3 locked filters this run; **16 shipped** to the shortlist after curating out 3 for redundancy.
- **1 `[ENERGY]`-tagged** role (Crusoe Energy) and **4 `[SEATTLE]`-tagged** roles (Crusoe, Palantir, Okta EPG, Cloudflare).
- **Strong new source found: Horizon3.ai** (Ashby, autonomous-pentest/cybersecurity company) — 2 roles shipped, a 3rd held back for redundancy. **Grafana Labs** also broke its multi-run presales-only pattern with one genuine hands-on infra/security pick.
- **Infrastructure note:** Workday (`*.myworkdayjobs.com`) was platform-wide rate-limited (HTTP 429 / Cloudflare challenge) this session, blocking live validation of CrowdStrike, F5, Red Hat, Palo Alto Networks, SUSE, Workiva, and all 6 Leidos recurring picks — none shipped this run, none confirmed dead either; re-check next run.
- Top recurring stack overlap: Terraform + Ansible + observability (Datadog/Grafana/Splunk/Prometheus) continues to be the strongest signal across qualifying roles; **Censys's board is now confirmed dead** (0 Terraform/Ansible reqs, former top pick 404'd).

## Top picks (3–5)

- **Senior Staff Automation Engineer** — Crusoe Energy `[ENERGY][SEATTLE]`
  Dedicated config-management/observability charter (Terraform + Ansible + AWX + osquero) on bare-metal GPU infrastructure — the strongest single IaC-tool match this run and directly maps to the candidate's hardening/automation background.

- **Senior Site Reliability Engineer** — Horizon3.ai
  Brand-new source this run (Terraform + Datadog + Grafana + observability, genuinely hands-on IC role, no citizenship/clearance gate) — a strong first-appearance fit worth tracking as a recurring source.

- **Site Reliability Engineer, Infrastructure Platforms (Intermediate to Staff)** — GitLab
  GitLab remains this scan's highest cumulative-yield source; this req (Terraform + Kubernetes + observability, Remote US) is the new primary pick after the long-tracked prior req died.

- **Senior Site Reliability Engineer – EPG** — Okta `[SEATTLE][US-CITIZEN]`
  Terraform + Datadog + Splunk + Grafana, Bellevue WA hybrid — Okta's 2nd distinct reliable Seattle-area pick, reconfirmed live for multiple consecutive runs.

- **Sr Software Engineer, Cloud Infrastructure/SRE** — Corelight `[US-CITIZEN]`
  Terraform + Kubernetes + Prometheus + Grafana in a FedRAMP federal-cloud context — strong recurring stack match, reconfirmed live.

## Full shortlist (16)

- **Senior Staff Automation Engineer — Crusoe Energy** `[ENERGY][SEATTLE]`
  Location: Onsite/hybrid — San Francisco primary, Bellevue WA secondary
  Stack match: Linux, Terraform, Ansible, Observability (+ AWX, osquery)
  Why it fits: Dedicated config-management/observability charter on Linux infra — direct match to candidate's IaC + telemetry background.
  Apply link: https://jobs.ashbyhq.com/Crusoe/ab5a5395-5480-4731-9053-3906b0f92f23
  Source: Ashby — Crusoe Energy careers (org slug `Crusoe`)

- **Senior Software Engineer, Substrate — Palantir** `[SEATTLE]`
  Location: Seattle, WA — hybrid
  Stack match: Terraform, Ansible, Kubernetes, Observability/SRE
  Why it fits: 7th consecutive live run as a reliable Seattle source; IaC + K8s + observability stack matches candidate's profile directly.
  Apply link: https://jobs.lever.co/palantir/c38bb622-6f8e-43a1-8ae7-32291da328a8
  Source: Lever — Palantir careers (slug `palantir`)

- **Senior Site Reliability Engineer – EPG — Okta** `[SEATTLE][US-CITIZEN]`
  Location: Bellevue, WA / San Francisco, CA — hybrid (FedRAMP/US-Person requirement)
  Stack match: Terraform, Datadog, Splunk, Grafana
  Why it fits: Strong observability/SIEM-adjacent stack on a FedRAMP platform team; candidate is a US citizen.
  Apply link: https://job-boards.greenhouse.io/okta/jobs/8268917
  Source: Greenhouse — Okta careers

- **Site Reliability Engineer, Infrastructure Platforms (Intermediate to Staff) — GitLab**
  Location: Remote, US
  Stack match: Terraform, Kubernetes, Observability
  Why it fits: GitLab's highest-yield recurring source; direct SRE/infra-platform fit.
  Apply link: https://job-boards.greenhouse.io/gitlab/jobs/8623389002
  Source: Greenhouse — GitLab careers

- **Security Engineer, Product & Production Infrastructure — Wiz**
  Location: Remote, USA
  Stack match: Terraform, Python, detection-and-response tooling
  Why it fits: Hands-on DevSecOps engineering role mapping to candidate's security-automation background.
  Apply link: https://job-boards.greenhouse.io/wizinc/jobs/4711762006
  Source: Greenhouse — Wiz careers (token `wizinc`)

- **Senior Infrastructure Engineer, Storage Platform — Cloudflare** `[SEATTLE]`
  Location: Seattle, WA among listed offices (plus Austin/NYC/SF/London)
  Stack match: Terraform, Observability, Prometheus
  Why it fits: Infra/storage-platform IC role with explicit IaC + observability stack.
  Apply link: https://job-boards.greenhouse.io/cloudflare/jobs/7629805
  Source: Greenhouse — Cloudflare careers

- **Senior Software Engineer – Platform InfraSec | US | Remote — Grafana Labs**
  Location: Remote, US/Canada
  Stack match: Terraform, Observability, Grafana, Python
  Why it fits: First genuine hands-on platform/security engineering role found at Grafana Labs after multiple runs of presales-only false positives — cloud IAM, K8s RBAC, secrets management.
  Apply link: https://job-boards.greenhouse.io/grafanalabs/jobs/6281742004
  Source: Greenhouse — Grafana Labs careers (token `grafanalabs`)

- **Senior Security Engineer, Security Automation — SmarterDx**
  Location: Remote, US
  Stack match: Terraform, SIEM/security-automation angle
  Why it fits: Detection-engineering/security-automation role matching candidate's SIEM background.
  Apply link: https://job-boards.greenhouse.io/smarterdx/jobs/5204868007
  Source: Greenhouse — SmarterDx careers

- **Senior Staff Site Reliability Engineer (Senior Staff Platform Engineer) — Garner Health**
  Location: Remote, US
  Stack match: Terraform, Grafana, OpenSearch
  Why it fits: IC infra/platform-engineering role with direct observability stack match.
  Apply link: https://job-boards.greenhouse.io/garnerhealth/jobs/6261236004
  Source: Greenhouse — Garner Health careers

- **Senior Site Reliability Engineer (FedRAMP) — Coalfire**
  Location: Remote, US
  Stack match: Terraform, Ansible, SIEM/log-pipeline
  Why it fits: FedRAMP compliance consultancy role with both IaC tools plus a dedicated SIEM/log-pipeline specialty line.
  Apply link: https://jobs.lever.co/coalfire/e2620778-f8e9-4b22-910e-ae0edfcc8238
  Source: Lever — Coalfire careers

- **Staff Site Reliability Engineer — TENEX.AI**
  Location: Remote, USA
  Stack match: Terraform, SIEM, Datadog
  Why it fits: MDR provider; SRE role with explicit IaC + SIEM stack.
  Apply link: https://jobs.ashbyhq.com/tenex/fc7c5446-8d7d-4f8e-97fa-14a7e4ac3ad6
  Source: Ashby — TENEX.AI careers (org slug `tenex`)

- **Senior DevOps Engineer — DigiCert**
  Location: US-Remote
  Stack match: Terraform, Ansible, Splunk
  Why it fits: Strongest IaC-tool combination (both Terraform AND Ansible) plus observability.
  Apply link: https://job-boards.greenhouse.io/digicert/jobs/8885889002
  Source: Greenhouse — DigiCert careers

- **Sr Software Engineer, Cloud Infrastructure/SRE — Corelight** `[US-CITIZEN]`
  Location: North America (US presence required)
  Stack match: Terraform, Kubernetes, Prometheus, Grafana
  Why it fits: FedRAMP federal-cloud platform role with a strong recurring observability stack.
  Apply link: https://boards.greenhouse.io/corelight/jobs/8369707?gh_jid=8369707
  Source: Greenhouse — Corelight careers

- **Senior Cloud Security Engineer — Iterable**
  Location: Remote, US
  Stack match: Terraform, SIEM, Datadog, Elastic, Grafana
  Why it fits: One of the strongest single-JD keyword matches found in this scan's history.
  Apply link: https://jobs.ashbyhq.com/iterable/00f45628-ae53-4f95-a414-e3e8fdc7155d
  Source: Ashby — Iterable careers (org slug `iterable`)

- **Senior/Staff Site Reliability Engineer — Horizon3.ai**
  Location: Remote, US
  Stack match: Terraform, Datadog, Grafana, Observability
  Why it fits: Strongest stack match among this new source's 4 open qualifying reqs.
  Apply link: https://jobs.ashbyhq.com/horizon3ai/64a3a2aa-eeed-4f86-95ca-716108e507a4
  Source: Ashby — Horizon3.ai careers (org slug `horizon3ai`)

- **Senior/Staff Platform Engineer — Horizon3.ai**
  Location: Remote, US
  Stack match: Terraform, Datadog, Observability, telemetry
  Why it fits: 2nd distinct qualifying role at this new source, confirming it as a real recurring lead.
  Apply link: https://jobs.ashbyhq.com/horizon3ai/079c71cc-2203-46da-97d2-e39a6e9eb8c9
  Source: Ashby — Horizon3.ai careers

## Sources & method

**Date:** 2026-12-07. **Filter criteria applied:** (1) Linux + IaC — Terraform and/or Ansible explicitly named; (2) observability/SIEM/security angle; (3) US-remote eligible OR onsite/hybrid in the Greater Seattle area. Citizenship/clearance language is never a filter — tagged `[US-CITIZEN]` / `[CLEARANCE]` / `[CLEARANCE-ACTIVE]` instead. Every apply link above was validated live this run via WebFetch and/or the employer's ATS JSON API (Greenhouse/Lever/Ashby) per workflow Step 3.5 — see `logs/job-market-scan-2026-12-07.json` for the full per-role verification trail.

**Sources queried:** Okta, Cloudflare, GitLab, Wiz, Grafana Labs, Datadog, Elastic, Honeycomb, Fastly, Canonical, Tenable, Snyk, DuckDuckGo, Stripe, Reddit, Zscaler, Sysdig, Nordstrom Tech, Shopify, GitHub, Amazon, Microsoft, T-Mobile (cloud-native/Seattle group); Crusoe Energy, Palantir, Leidos, ChargePoint, Sunnova, Octopus Energy/Kraken, Arcadia, Tesla Energy, Siemens Energy, EVgo, Enphase, David Energy, Exelon, Schneider Electric (energy group); SmarterDx, Garner Health, Coalfire, TENEX.AI, DigiCert, Corelight, Censys, Iterable, Two Six Technologies, Paxos, DigitalOcean, Epic Games, Netlify, Stacklok, Bugcrowd, ScienceLogic, Pondurance, Chainguard, Blackpoint Cyber, Gravwell, Cribl, Synack, MOXFIVE, Horizon3.ai (new), LinkedIn Jobs (newly-formalized/discovery group). CrowdStrike, F5, Red Hat, Palo Alto Networks, SUSE, and Workiva were queried but inconclusive this run due to a session-wide Workday rate-limit/Cloudflare challenge (HTTP 429) — not validated, not shippable, and not confirmed dead.

**Note on shortlist size:** 19 roles passed all 3 locked filters; 3 were held back purely for redundancy/curation (Okta's DBRE pick, redundant with the shipped EPG pick; Horizon3.ai's "Federal Platform Engineer" and "Cloud Security Engineer" reqs, redundant with the 2 shipped Horizon3.ai picks) — not a validation or quality issue.
