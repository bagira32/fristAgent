# Cloud / DevOps / SRE Job Market Scan — 2026-11-30

## Summary

- **27 roles** passed all 3 locked filters (Linux+IaC, observability/SIEM, US-remote-or-Seattle) across ~5,200 reqs touched; curated to a **19-role shortlist** (8 held back purely for redundancy/weaker fit — see Sources & method). This is an unusually strong week — above the normal 10–15 shortlist target — driven by **2 brand-new qualifying sources** and a 3-role Leidos "Orchestration" team surfacing at once.
- **2 brand-new qualifying sources found via this run's discovery sweep**: **Censys** (internet-intelligence/security platform, Greenhouse) and **Iterable** (Ashby) — both strong, uncapped Terraform + observability/SIEM matches with no citizenship gate.
- **Leidos's "Orchestration" team is unusually active**: alongside the 2 recurring picks shipped last run, a fresh sweep found 3 more near-identical reqs on the same team; only the 2 strongest are shipped here to avoid redundancy (see held-back list). All Leidos roles require an *active* DoD Secret clearance at hire — tagged `[CLEARANCE-ACTIVE][US-CITIZEN]` per project rule, never dropped for this.
- **6 `[SEATTLE]`-tagged**, **1 `[ENERGY]`-tagged**, **6 `[US-CITIZEN]`-tagged**, and **2 `[CLEARANCE-ACTIVE]`-tagged** roles shipped. Top recurring stack overlap: Terraform + Ansible + Datadog/Splunk/Elastic/Grafana/Prometheus/SIEM. Okta, Palantir, and Leidos remain the most reliable recurring sources.
- **Cloudflare's `8263016` Remote-US option flip-flopped again** (present 2026-11-23, gone this run) — still qualifies via its Seattle office-list option. **Fastly's board now has zero Terraform/Ansible matches at all** (down from 6 near-misses last run) — effectively exhausted as a source.

## Top picks (5)

### 1. Senior Site Reliability Engineer — Censys (brand-new qualifying source)
Remote (US or Canada). Terraform, Prometheus, Grafana, and OpenTelemetry all explicitly named for an internet-intelligence/security-outcomes platform — a clean, direct match to the candidate's telemetry/observability background. No citizenship or clearance language found.
**Apply**: https://job-boards.greenhouse.io/censys/jobs/8932085002
**Verified**: Greenhouse JSON API — `boards-api.greenhouse.io/v1/boards/censys/jobs/8932085002` (2026-11-30) + WebFetch re-confirmation same day, STATUS=LIVE, title and Terraform/Grafana/Prometheus match confirmed
**Source**: Greenhouse — Censys careers (new source, found via fresh discovery sweep)

### 2. Senior Cloud Security Engineer — Iterable (brand-new qualifying source)
Remote, US. Terraform, SIEM, Datadog, Elastic, and Grafana all named directly — one of the strongest single-JD keyword matches found in this scan's history. No citizenship or clearance language found.
**Apply**: https://jobs.ashbyhq.com/iterable/00f45628-ae53-4f95-a414-e3e8fdc7155d
**Verified**: Ashby JSON API — `api.ashbyhq.com/posting-api/job-board/iterable`, `descriptionPlain` field read (2026-11-30). WebFetch re-check gave an empty SPA render (known Ashby limitation per `resources/sources.md`) — inconclusive via WebFetch, API verification stands per Step 3.5 protocol.
**Source**: Ashby — Iterable careers (new source, found via fresh discovery sweep)

### 3. Orchestration Application Performance Engineer - Mid — Leidos `[CLEARANCE-ACTIVE]` `[US-CITIZEN]`
Remote/Teleworker, US. The strongest of Leidos's "Orchestration" team reqs: Terraform, Ansible, SIEM, telemetry, Splunk, and Elastic all explicitly named. Requires an active DoD Secret clearance and US citizenship at hire — candidate is a US citizen but holds no active clearance today, flagged accordingly (still shipped, never dropped for this). Live for a 2nd consecutive run.
**Apply**: https://leidos.wd5.myworkdayjobs.com/External/job/6314-RemoteTeleworker-US/Orchestration-Application-Performance-Engineer---Mid_R-00197276
**Verified**: Workday JSON API — job-detail endpoint, HTTP 200 (2026-11-30); WebFetch re-check this run returned STATUS=LIVE directly (title and Terraform/Prometheus/Grafana confirmed; note the JD's infra-automation line also names Crossplane/ArgoCD alongside Terraform)
**Source**: Workday — Leidos careers

### 4. Senior Software Engineer, Substrate — Palantir `[SEATTLE]`
Seattle, WA (hybrid). Terraform, Ansible, Puppet, and Kubernetes operators all named under "infrastructure automation tools." Live for a 6th consecutive run — the most reliably recurring Seattle source alongside Okta.
**Apply**: https://jobs.lever.co/palantir/c38bb622-6f8e-43a1-8ae7-32291da328a8
**Verified**: Lever JSON API — `api.lever.co/v0/postings/palantir?mode=json` (2026-11-30); WebFetch re-check same day, STATUS=LIVE, title/location/Terraform+ansible confirmed directly in the JD body
**Source**: Lever — Palantir careers

### 5. Senior Staff Automation Engineer — Crusoe Energy `[ENERGY]` `[SEATTLE]`
San Francisco, CA (primary); Bellevue, WA + Sunnyvale, CA (secondary onsite locations). Terraform, Ansible, AWX, and osquery under a dedicated configuration-management-and-observability charter — a direct match to the candidate's IaC + observability-ownership background. Live for another consecutive run.
**Apply**: https://jobs.ashbyhq.com/Crusoe/ab5a5395-5480-4731-9053-3906b0f92f23
**Verified**: Ashby JSON API — `api.ashbyhq.com/posting-api/job-board/Crusoe`, `isListed: true` (2026-11-30). WebFetch re-check gave an empty SPA render (known Ashby limitation) — inconclusive via WebFetch, API verification stands.
**Source**: Ashby — Crusoe Energy careers

## Full shortlist (19 total — 5 top picks above + 14 more)

- **Senior Database Reliability Engineer (DBRE)** — Okta `[SEATTLE]` `[US-CITIZEN]`
  - Location: Bellevue, WA (+ Chicago/NYC/SF/DC)
  - Stack match: Terraform, Ansible, Kubernetes Operators, Prometheus/Grafana/Datadog
  - Why it fits: Okta's most reliable recurring pick, live 8+ consecutive runs
  - Apply link: https://job-boards.greenhouse.io/okta/jobs/7617976
  - Source: Greenhouse — Okta careers (verified via JSON API, 2026-11-30)

- **Senior Site Reliability Engineer - EPG** — Okta `[SEATTLE]` `[US-CITIZEN]`
  - Location: Bellevue, WA / San Francisco, CA
  - Stack match: Terraform; Datadog, Splunk, Grafana; FedRAMP
  - Why it fits: Okta's 2nd distinct Seattle-area IC pick, reconfirmed live again this run
  - Apply link: https://job-boards.greenhouse.io/okta/jobs/8268917
  - Source: Greenhouse — Okta careers (verified via JSON API, 2026-11-30)

- **Senior Infrastructure Engineer, Storage Platform** — Cloudflare `[SEATTLE]`
  - Location: In-office, Seattle among listed offices (also Atlanta/Austin/Denver/NYC/SF/DC/Toronto)
  - Stack match: Terraform, SaltStack, Prometheus, Grafana
  - Why it fits: Fleet-lifecycle infra ownership with Terraform + Prometheus/Grafana observability — direct Linux/SRE match
  - Apply link: https://job-boards.greenhouse.io/cloudflare/jobs/7629805
  - Source: Greenhouse — Cloudflare careers (verified via JSON API, 2026-11-30)

- **Cloud Platform Engineer** — GitLab
  - Location: Remote, US/Canada
  - Stack match: Terraform, platform observability
  - Why it fits: Reliable recurring pick; direct IaC + observability ownership
  - Apply link: https://job-boards.greenhouse.io/gitlab/jobs/8889193002
  - Source: Greenhouse — GitLab careers (verified via JSON API, 2026-11-30)

- **Security Engineer, Product & Production Infrastructure** — Wiz
  - Location: Remote – USA
  - Stack match: Terraform/IaC, detection-and-response-equivalent security tooling
  - Why it fits: Detection-engineering-equivalent function plus Terraform ownership; reliable recurring pick
  - Apply link: https://job-boards.greenhouse.io/wizinc/jobs/4711762006
  - Source: Greenhouse — Wiz careers (verified via JSON API, 2026-11-30)

- **Principal Engineer – Network (Remote)** — CrowdStrike `[US-CITIZEN]`
  - Location: USA – Remote, CA
  - Stack match: Terraform, Ansible, CI/CD, GitOps, telemetry/analytics strategy
  - Why it fits: Owns network automation/IaC direction plus telemetry-analysis strategy; requires US citizenship/GC, candidate qualifies. Workday detail endpoint returned a clean 200 again this run.
  - Apply link: https://crowdstrike.wd5.myworkdayjobs.com/crowdstrikecareers/job/USA---Remote-CA/Principal-Engineer---Network--Remote-_R30292
  - Source: Workday — CrowdStrike careers (verified via JSON API, 2026-11-30)

- **Site Reliability Engineer** — F5 Networks `[SEATTLE]`
  - Location: Seattle, WA (hybrid)
  - Stack match: Terraform, Prometheus, Grafana
  - Why it fits: Live for a 9th+ consecutive run — Terraform config management + Prometheus/Grafana observability directly named
  - Apply link: https://ffive.wd5.myworkdayjobs.com/f5jobs/job/Seattle/Site-Reliability-Engineer_RP1038966
  - Source: Workday — F5 careers (verified via JSON API, 2026-11-30)

- **Cryptography & Security Infrastructure Engineer – Mid-Level** — Leidos `[CLEARANCE-ACTIVE]` `[US-CITIZEN]`
  - Location: Remote/Teleworker, US
  - Stack match: Terraform, Ansible, SIEM
  - Why it fits: Second-strongest Leidos "Orchestration" team find — direct SIEM term plus both IaC tools named. Requires active DoD Secret clearance + US citizenship at hire.
  - Apply link: https://leidos.wd5.myworkdayjobs.com/External/job/6314-RemoteTeleworker-US/Cryptography---Security-Infrastructure-Engineer---Mid-Level_R-00197465
  - Source: Workday — Leidos careers (verified via JSON API, 2026-11-30)

- **Senior Site Reliability Engineer (FedRAMP)** — Coalfire
  - Location: Remote, United States
  - Stack match: Terraform (in a "Bonus Points" JD section, still explicit); SIEM/log-pipeline language
  - Why it fits: Direct match to the candidate's FedRAMP/NIST 800-53 + SIEM background. Reconfirmed live for another consecutive run.
  - Apply link: https://jobs.lever.co/coalfire/e2620778-f8e9-4b22-910e-ae0edfcc8238
  - Source: Lever — Coalfire careers (verified via JSON API, 2026-11-30)

- **Staff Site Reliability Engineer** — TENEX.AI
  - Location: Remote, USA
  - Stack match: Terraform, SIEM, Datadog
  - Why it fits: TENEX.AI is an AI-native MDR provider — this SRE role builds the observability/detection platform itself, a strong domain match
  - Apply link: https://jobs.ashbyhq.com/tenex/fc7c5446-8d7d-4f8e-97fa-14a7e4ac3ad6
  - Source: Ashby — TENEX.AI careers (verified via JSON API, 2026-11-30)

- **Senior DevOps Engineer** — DigiCert
  - Location: United States - Remote
  - Stack match: Terraform AND Ansible both named, plus Splunk
  - Why it fits: Strongest IaC-tool match of this run's recurring picks — infra-automation/reliability-and-scale charter, genuinely remote
  - Apply link: https://job-boards.greenhouse.io/digicert/jobs/8885889002
  - Source: Greenhouse — DigiCert careers (verified via JSON API, 2026-11-30; `digicert.com` itself is egress-blocked, use this Greenhouse-hosted URL)

- **Sr Software Engineer, Cloud Infrastructure/SRE** — Corelight `[US-CITIZEN]`
  - Location: North America (role requires physical presence in the US)
  - Stack match: Terraform, Kubernetes, Prometheus, Grafana
  - Why it fits: FedRAMP-context federal cloud security platform — Terraform + observability ownership, direct match
  - Apply link: https://job-boards.greenhouse.io/corelight/jobs/8369707
  - Source: Greenhouse — Corelight careers (verified via JSON API, 2026-11-30)

- **Senior Security Engineer, Security Automation** — SmarterDx
  - Location: Remote, United States
  - Stack match: Terraform, SIEM/SOAR, AWS GuardDuty/Wiz detection tooling
  - Why it fits: SIEM/detection-engineering fit mapped directly to candidate's SIEM/DevSecOps background; reliable recurring pick, held back last run purely for shortlist-size curation
  - Apply link: https://job-boards.greenhouse.io/smarterdx/jobs/5204868007
  - Source: Greenhouse — SmarterDx careers (verified via JSON API, 2026-11-30)

- **Senior Staff Site Reliability Engineer** — Garner Health
  - Location: Remote, United States
  - Stack match: Terraform, Grafana/OpenSearch
  - Why it fits: SRE/platform-engineering role with Terraform + observability ownership. Note: the Greenhouse `title` field says "SRE" while the JD body's opening line says "Senior Staff Platform Engineer" — investigated this run and confirmed cosmetic (same IC infra role, not a stale/wrong listing), so shipped without further hold.
  - Apply link: https://job-boards.greenhouse.io/garnerhealth/jobs/6261236004
  - Source: Greenhouse — Garner Health careers (verified via JSON API, 2026-11-30)

## Sources & method

**Date of scan**: 2026-11-30. **Method**: Three parallel collection agents, each scoped to a disjoint slice of `resources/sources.md`: (1) cloud-native tech + Seattle-area majors, (2) energy-sector + Palantir/Leidos, (3) newly-formalized/promising-leads/aggregators + a fresh discovery sweep for brand-new sources. Each agent queried its sources' own ATS JSON APIs (Greenhouse, Lever, Ashby, Workday) and/or WebFetch on career pages, applied the three locked filters, and performed Step 3.5 live URL validation on every surviving role inline before reporting back. A final Step 6 spot-check re-validated all 5 top-pick links via WebFetch the same day — Censys, Palantir, and Leidos confirmed LIVE directly; Iterable and Crusoe (both Ashby-hosted) gave the documented empty-SPA render, so their Ashby JSON API verification from collection stands. No unverified or aggregator-sourced apply link appears on this report.

**Sources queried**: Datadog, Elastic, Grafana Labs, Honeycomb, Cloudflare, Fastly, GitLab, GitHub, Red Hat, Canonical, SUSE, CrowdStrike, Wiz, Sysdig, Tenable, Palo Alto Networks, Snyk, Stripe, Shopify, Reddit, DuckDuckGo, Okta, Zscaler, Amazon, Microsoft, T-Mobile, F5 Networks, Nordstrom Tech, Workiva, Octopus Energy/Kraken (quick existence check only, per monthly-cadence decision), Crusoe Energy, Sunnova, Sunrun, Duke Energy, Tesla Energy, Siemens Energy, EVgo, Enphase, David Energy, Exelon, Schneider Electric, Arcadia, Constellation Energy, NextEra Energy, ChargePoint, Palantir, Leidos, SmarterDx, Garner Health, Paxos (spot-check only), Aalyria/Rippling, DigitalOcean, Epic Games, Qlik, Experian, Coalfire, TENEX.AI, DigiCert, Stellar Cyber, Netlify, Stacklok, Bugcrowd, ScienceLogic, Pondurance, Chainguard, Corelight, Blackpoint Cyber, LinkedIn Jobs, plus a fresh discovery sweep that surfaced Censys, Iterable, Two Six Technologies, Gravwell, Cribl, and Synack. (Hut8, remote.com, and BlackCloak were skipped entirely — all formally dropped from rotation in prior runs.)

**27 roles passed all 3 locked filters** this run; **19 were shipped** above. The following **8 were held back purely for redundancy or weaker fit (not for failing the locked filters, and never for citizenship/clearance language)**:
- Okta "Staff Site Reliability Engineer" (`8385706`) — redundant with the shipped Okta EPG pick (same Bellevue FedRAMP team)
- Cloudflare "Senior Software Engineer – Kubernetes platform" (`8263016`) — redundant with the shipped Cloudflare Storage Platform pick; Ansible is only a nice-to-have; its Remote-US option flip-flopped again (gone this run, present last run)
- GitLab "SRE, Infrastructure Platforms — AMER" (`8623389002`) — redundant with the shipped GitLab Cloud Platform Engineer pick
- Crusoe Energy "Senior Software Engineer, Platform Networking" (`d0a11984-9ed0-42e1-99af-e63113b3681c`) — Terraform/Ansible only a nice-to-have, and the named telemetry is network telemetry (gNMI/gRPC/NETCONF), not security/observability telemetry
- Leidos "Orchestration & Analytics Systems Engineer – Mid-Level" (`R-00197231`) — a new find this run, strong stack match, but the 3rd near-identical "Orchestration" team req; held back given 2 stronger siblings already shipped
- Leidos "Orchestration Event Management Engineer – Mid" (`R-00197800`) — same team, 4th near-identical req, held back for redundancy
- Leidos "Orchestration & Performance Management Engineer – Mid-Level" (`R-00197235`) — same team, 5th near-identical req, held back for redundancy
- Leidos "Senior Network Support Engineer Remote" (`R-00196293`) — weakest of the Leidos finds (Elastic+Grafana only, no SIEM term), held back given 2 stronger Leidos picks already shipped

**Notable source changes this run**: **2 brand-new qualifying sources** — Censys and Iterable — found via a fresh discovery sweep (see Top picks). Leidos's "Orchestration" team surfaced 3 additional near-duplicate qualifying reqs beyond the 2 already-recurring picks — a genuinely active team, but curated down to 2 shipped for shortlist diversity. Fastly's board now returns **zero** Terraform/Ansible matches at all (down from 6 near-misses last run) — effectively exhausted as a source following its top pick's confirmed death two runs ago. Cloudflare's `8263016` lost its Remote-US location option again (flip-flopped from present last run to absent this run) — still ships via its Seattle office-list option. Zscaler shipped zero for a 3rd consecutive run on a fresh full-board sweep (35 raw hits, all onsite/state-restricted/manager-tier) — approaching the 3-strikes demotion threshold. A Workday URL-format gotcha was confirmed this run: the per-job detail endpoint requires the full `externalPath` (location slug + job title + ID), not the bare job ID — a bare-ID 404 is not a dead-job signal. Garner Health's previously-flagged title/body field inconsistency (`6261236004`) was investigated and confirmed cosmetic — shipped without further hold.

No roles were dropped this run for citizenship/clearance language — per project rule, those roles ship with `[US-CITIZEN]`/`[CLEARANCE]`/`[CLEARANCE-ACTIVE]` tags instead.

Full run detail (sites visited, API calls, token usage, source-by-source coverage) is logged in `logs/job-market-scan-2026-11-30.json`.
