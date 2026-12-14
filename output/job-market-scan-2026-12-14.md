# Job Market Scan — 2026-12-14

Cloud / DevOps / SRE — US-remote or Seattle-area, Linux Systems Engineer profile.

## Summary

- **8 roles shortlisted** (down sharply from 16 last week) — the drop is mostly a **methodology fix, not a market signal**: this run cross-checked Greenhouse's `updated_at` against the true `first_published` date, and found several previously-shipped "reliable recurring" picks (GitLab `8623389002`, Wiz `4711762006`, Cloudflare `7629805`, Okta `7617976`/`8385706`) are long-open reqs that were merely *edited* recently — their real post dates are 27–285 days old. Per the locked 14-day freshness filter, these are correctly dropped as **aged out, not dead**. See "Methodology note" below.
- **2 brand-new qualifying sources**: **Canonical** (first-ever qualifying role) and **Nordstrom Tech** (2 roles — first time clearing the SIEM/SOAR filter after 4+ runs of near-misses).
- **Zscaler and Censys both broke multi-run zero-qualifying streaks** this run.
- **0 `[ENERGY]`-tagged and 0 `[US-CITIZEN]`/`[CLEARANCE]`-tagged roles** this run — a first for both in this scan's history. Driving causes: Palantir's Seattle pick and Crusoe's top pick both dropped (aged-out / confirmed dead respectively), and Leidos/CrowdStrike/F5/Red Hat/PANW/SUSE/Workiva's Workday tenants were platform-wide rate-limited (HTTP 429) for a **2nd consecutive week** — none of those recurring picks are confirmed dead, just unvalidatable two runs running.
- **3 `[SEATTLE]`-tagged roles**: Zscaler (Bellevue hybrid) and both new Nordstrom Tech roles (Seattle onsite/hybrid).

## Top picks (5)

1. **Senior Site Reliability Engineer – Public Cloud** — Canonical
   Strongest single-JD stack match this run: Terraform, Juju (IaC), Prometheus, Grafana, OpenTelemetry, and Datadog all named explicitly. Canonical's first-ever qualifying role after many zero-match runs — directly maps to the candidate's multi-cloud hardening + observability-pipeline background.

2. **Staff Software Engineer – Infrastructure & Cloud Platform** — Zscaler `[SEATTLE]`
   Terraform, Crossplane, Prometheus, Grafana, OpenTelemetry. Bellevue, WA / Santa Clara, CA hybrid — within commute range. Zscaler's first qualifying role after 4 consecutive zero-qualifying runs.

3. **Senior Security Engineer, Agentic AI & Automation** — Nordstrom Tech `[SEATTLE]`
   Strongest SIEM/SOAR overlap in this run's shortlist — SIEM, SOAR workflow-building, detection-as-code, and MITRE ATT&CK all explicitly named, plus Terraform as a nice-to-have. First Nordstrom Tech role in this scan's history to clear the observability/SIEM filter outright.

4. **Cloud Security Engineer** — Horizon3.ai
   Direct DevSecOps/cloud-security-posture fit: Terraform-based IaC, cloud-native threat detection, and remediation work map closely to the candidate's hardening and detection-engineering background. Remote US, no citizenship/clearance friction.

5. **Senior Software Engineer, Platform InfraSec** — Grafana Labs
   Terraform, observability tooling, Grafana, Python, plus cloud IAM/Kubernetes-RBAC/secrets-management work. Genuinely hands-on infra-security IC role (not a presales rewrite, unlike several past Grafana Labs near-misses).

## Full shortlist (8)

- **Senior Site Reliability Engineer – Public Cloud** — Canonical
  **Location**: Remote (AMER and EMEA)
  **Posted**: 2026-12-11 (Greenhouse `first_published`) — 3 days old
  **Stack match**: Terraform, observability (Prometheus, Grafana, OpenTelemetry, Datadog)
  **Why it fits**: Full IaC + observability-tool stack named explicitly; strongest single-JD match this run.
  **Apply link**: https://job-boards.greenhouse.io/canonical/jobs/8476430
  **Source**: Greenhouse — Canonical careers (NEW qualifying source)

- **Staff DevOps Engineer – Platform Engineering (AI Security)** — Zscaler
  **Location**: Remote – USA (hybrid preference, not required)
  **Posted**: 2026-11-30 (Greenhouse `first_published`) — 14 days old
  **Stack match**: Terraform/OpenTofu, CI/CD, GitOps, observability
  **Why it fits**: IaC + platform-observability charter directly overlaps candidate's automated-infrastructure background.
  **Apply link**: https://job-boards.greenhouse.io/zscaler/jobs/5298629007
  **Source**: Greenhouse — Zscaler careers

- **Staff Software Engineer – Infrastructure & Cloud Platform** — Zscaler `[SEATTLE]`
  **Location**: Bellevue, WA / Santa Clara, CA (hybrid)
  **Posted**: 2026-12-11 (Greenhouse `first_published`) — 3 days old
  **Stack match**: Terraform, Crossplane, Prometheus, Grafana, OpenTelemetry
  **Why it fits**: Full observability-tool stack named; Bellevue option within commute range.
  **Apply link**: https://job-boards.greenhouse.io/zscaler/jobs/5292849007
  **Source**: Greenhouse — Zscaler careers

- **Senior Software Engineer, Platform InfraSec** — Grafana Labs
  **Location**: United States (Remote)
  **Posted**: 2026-12-07 (Greenhouse `first_published`) — 7 days old
  **Stack match**: Terraform, Observability, Grafana, Python
  **Why it fits**: Hands-on cloud IAM / K8s RBAC / secrets-management role; genuine infra-security IC fit.
  **Apply link**: https://job-boards.greenhouse.io/grafanalabs/jobs/6281742004
  **Source**: Greenhouse — Grafana Labs careers

- **Senior Detection and Deception Engineer, Applied AI, Intelligence** — Censys
  **Location**: Remote (US or Canada)
  **Posted**: 2026-12-11 (Greenhouse `first_published`) — 3 days old
  **Stack match**: Terraform ("or similar," named as IaC baseline), hands-on Suricata/Snort/Zeek detection-rule authoring
  **Why it fits**: Strong SIEM/detection-engineering overlap; Terraform is a secondary rather than core requirement — noted for transparency.
  **Apply link**: https://job-boards.greenhouse.io/censys/jobs/8982830002
  **Source**: Greenhouse — Censys careers (source revived this run after being confirmed fully dead last week)

- **Cloud Security Engineer** — Horizon3.ai
  **Location**: US, Remote
  **Posted**: 2026-12-03 (Ashby `publishedAt`) — 11 days old
  **Stack match**: Terraform (IaC), cloud security posture management, cloud-native threat detection
  **Why it fits**: Direct hardening + detection-engineering overlap; hands-on DevSecOps IC role.
  **Apply link**: https://jobs.ashbyhq.com/horizon3ai/2ee80b22-b450-48fb-b401-cd9cd7f28422
  **Source**: Ashby — Horizon3.ai careers

- **Security Platform Engineer II (Hybrid – Seattle)** — Nordstrom Tech `[SEATTLE]`
  **Location**: Seattle, WA (1600 7th Ave)
  **Posted**: 2026-12-09 — 5 days old
  **Stack match**: Terraform (IaC + preferred skill), observability/log-analytics platform
  **Why it fits**: Hands-on security-platform engineering with IaC and a named observability/log-analytics requirement.
  **Apply link**: https://careers.nordstrom.com/security-platform-engineer-ii-hybrid-seattle/job/F5E1A756838D5FCBA34C1C5FF0B382B2
  **Source**: Nordstrom Tech careers site (NEW qualifying source — first Nordstrom role to clear filter 2 in this scan's history)

- **Senior Security Engineer, Agentic AI & Automation (Hybrid – Seattle, WA)** — Nordstrom Tech `[SEATTLE]`
  **Location**: Seattle, WA (1600 7th Ave)
  **Posted**: 2026-12-08 — 6 days old
  **Stack match**: SIEM, SOAR, detection-as-code, MITRE ATT&CK; Terraform as a nice-to-have
  **Why it fits**: Strongest SIEM/SOAR-tooling overlap in this run's shortlist.
  **Apply link**: https://careers.nordstrom.com/senior-security-engineer-agentic-ai-automation-hybrid-seattle-wa/job/1761BD1ECA3A5918F0B8EFCC996873C8
  **Source**: Nordstrom Tech careers site (NEW qualifying source)

## Methodology note — Greenhouse freshness signal

This run found that Greenhouse's `updated_at` field (used as an approximation per the locked filter criteria) can lag far behind the true listing date. Direct API checks this run showed several long-open reqs with a recently-touched `updated_at` but a `first_published` months earlier:

| Req | `updated_at` (looked fresh) | `first_published` (true) | Age by true date |
|---|---|---|---|
| GitLab `8623389002` | 2026-12-04 | 2026-07-10 | 157 days — **dropped** |
| Wiz `4711762006` | 2026-12-04 | 2026-09-24 | 81 days — **dropped** |
| Cloudflare `7629805` | 2026-12-04 | 2026-03-04 | 285 days — **dropped** |
| Okta `7617976` (DBRE) | 2026-12-11 | 2026-05-05 | 223 days — **dropped** |
| Okta `8385706` (Staff SRE) | 2026-12-11 | 2026-11-17 | 27 days — **dropped** |

All five were confirmed live and well-matched on stack/location, but fail the 14-day freshness filter once the true post date is used, and have been dropped from this shortlist as **"aged out (>14 days), not dead."** They remain open roles and are not confirmed closed. **Recommendation for next run**: prefer Greenhouse's `first_published` field over `updated_at` wherever it's present — this was corroborated independently by the collection pass covering newly-formalized sources (Garner Health, DigiCert, SmarterDx, Corelight, Coalfire, TENEX.AI, and 3 of 4 Horizon3.ai roles all lost their "reliable recurring pick" status this run for the same reason). A corresponding note has been added to `resources/sources.md`.

## Sources & method

**Date of run**: 2026-12-14. **Candidate profile**: Linux Systems Engineer · Terraform/Ansible · Python · SIEM/observability · DevSecOps (see `CLAUDE.md`).

**Locked filters applied** (per `resources/sources.md`): (1) Terraform and/or Ansible explicitly named; (2) SIEM/SOAR/detection-engineering/observability-tool language; (3) US-remote eligible or Greater-Seattle onsite/hybrid; (4) posted/listed ≤14 days old (on or after 2026-11-30), using the best available date signal per ATS (Lever `createdAt` > Ashby `publishedAt` > Greenhouse `first_published`/`updated_at` approximation > Workday `postedOn` text). Citizenship/clearance requirements are never a filter — tagged `[US-CITIZEN]`/`[CLEARANCE]`/`[CLEARANCE-ACTIVE]` instead (none applied this run).

**Sources queried** (3 parallel collection passes, each with inline Step 3.5 live-URL validation):
- *Cloud-native tech + Seattle-area majors*: Datadog, Elastic, Grafana Labs, Honeycomb, Cloudflare, Fastly, GitLab, GitHub, Red Hat, Canonical, SUSE, CrowdStrike, Wiz, Sysdig, Tenable, Palo Alto Networks, Snyk, Stripe, Shopify, Reddit, DuckDuckGo, Censys, Okta, Zscaler, Amazon, Microsoft, F5, T-Mobile, Nordstrom Tech, Workiva.
- *Energy-sector + Palantir/Leidos*: Octopus Energy/Kraken, Crusoe Energy, Sunrun, Sunnova, Enphase, ChargePoint, EVgo, Constellation, NextEra, Duke Energy, Exelon, Schneider Electric, Siemens Energy, David Energy, Tesla Energy, Palantir, Leidos.
- *Newly-formalized/promising-leads/discovery*: SmarterDx, Garner Health, Coalfire, TENEX.AI, DigiCert, Corelight, Iterable, Horizon3.ai, Paxos, Aalyria, ScienceLogic, Pondurance, Blackpoint Cyber, MOXFIVE, Two Six Technologies, DigitalOcean, Epic Games, Cribl, Synack, Chainguard, Gravwell, Stacklok, Netlify, Bugcrowd, LinkedIn, plus a fresh discovery sweep (surfaced Bitwarden, deepwatch, SpyCloud as newly-resolved non-qualifying/aged-out tokens).

**Validation**: every shipped apply link was confirmed live this run via the employer's ATS JSON API (Greenhouse `boards-api.greenhouse.io`, Ashby `api.ashbyhq.com/posting-api`) or direct WebFetch (Nordstrom Tech's custom careers site), per the mandatory Step 3.5 process. No aggregator/mirror link was used as an apply URL or as validation evidence.

**Known gaps this run**: Workday was platform-wide rate-limited (HTTP 429 / Cloudflare challenge) for a 2nd consecutive week across every `myworkdayjobs.com` tenant queried (Leidos, CrowdStrike, F5, Red Hat, Palo Alto Networks, SUSE, Workiva, Sunrun, Duke Energy) — none of the previously-shippable picks on those tenants are confirmed dead, just unvalidatable. Amazon/Microsoft/GitHub/T-Mobile remain egress-blocked, unchanged. See `resources/sources.md` for full per-source detail and the updated source list.
