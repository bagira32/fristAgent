# Job Market Scan — 2026-12-21

Cloud / DevOps / SRE — US-remote or Seattle-area, Linux Systems Engineer profile.

## Summary

- **7 roles shortlisted** (down from 8 last week) — mostly driven by a **session network-allowlist limitation**, not a market signal: the energy-sector/Palantir/Leidos collection pass found most company career domains (`octopus.energy`, `kraken.tech`, `careers-exeloncorp.icims.com`, `duke-energy.com`, `evgo.com`, `nexteraenergy.com`, `constellationenergy.com`) unreachable this session (DNS `ENOTFOUND`), and Workday's JSON API (Leidos, Duke Energy, Sunrun) requires a POST call this run's tool loadout couldn't make, so none of those sources could be validated. See "Known gaps" below.
- **2 brand-new qualifying finds**: **CrowdStrike** ("DevOps Engineer (Remote)", full Terraform+Ansible+observability match, new recurring-pick candidate) and a **new Okta req** ("Senior SRE – Auth0", Bellevue WA option, 6 days old).
- **Major methodology fix**: Nordstrom Tech's real ATS is **Workday** (`nordstrom.wd501.myworkdayjobs.com`, site `nordstrom_careers`), not a custom site with no API as previously documented — this is far more reliable than last run's keyword-scrape approach and gives exact posted dates directly. `resources/sources.md` updated accordingly.
- **3 long-tracked recurring picks confirmed DEAD this run** (not just aged-out): GitLab `8623389002`, Grafana Labs `6281742004`, F5 `RP1038966`. SmarterDx and DigiCert's prior picks are also confirmed gone from their boards.
- **0 `[ENERGY]` and 0 `[US-CITIZEN]`/`[CLEARANCE]` roles** this run (a 2nd consecutive run at zero for both) — driven by Leidos being fully unvalidatable (network block, 3rd consecutive run) and Crusoe/Palantir's energy-adjacent picks staying dead/permanently aged-out. **4 `[SEATTLE]`-tagged roles** shipped.

## Top picks (5)

1. **Senior Site Reliability Engineer - Public Cloud** — Canonical
   Full IaC + observability stack named explicitly (Terraform, Terragrunt, Juju, Prometheus, Grafana, OpenTelemetry, Datadog). 2nd consecutive-run appearance for this exact req — worth formalizing as a recurring pick.

2. **DevOps Engineer (Remote)** — CrowdStrike
   Brand-new find this run: explicitly names both Terraform *and* Ansible plus Datadog/Splunk/Grafana/PagerDuty — one of the cleanest full-stack matches found this run. No citizenship/clearance language.

3. **Staff Software Engineer – Infrastructure & Cloud Platform** — Zscaler `[SEATTLE]`
   Terraform, Crossplane, Prometheus, Grafana, OpenTelemetry. Bellevue, WA / Santa Clara, CA hybrid — within commute range.

4. **Senior Security Engineer, Agentic AI & Automation (Hybrid – Seattle, WA)** — Nordstrom Tech `[SEATTLE]`
   Strongest SIEM/SOAR overlap in this run's shortlist — SIEM, SOAR workflow-building, detection-as-code, and MITRE ATT&CK all explicitly named, Terraform as a nice-to-have.

5. **Senior Site Reliability Engineer (Auth0)** — Okta `[SEATTLE]`
   Brand-new find: genuine IaC-at-scale and SRE-tooling/observability-ownership language. Bellevue, WA listed alongside Chicago/NYC/DC as hybrid options.

## Full shortlist (7)

- **Senior Site Reliability Engineer - Public Cloud** — Canonical
  **Location**: Remote (AMER and EMEA)
  **Posted**: 2026-12-11 (Greenhouse `first_published`) — 10 days old
  **Stack match**: Terraform, Terragrunt, Juju, Prometheus, Grafana, OpenTelemetry, Datadog
  **Why it fits**: Full IaC + observability-tool stack named explicitly; strongest single-JD match this run.
  **Apply link**: https://job-boards.greenhouse.io/canonical/jobs/8476430
  **Source**: Greenhouse — Canonical careers
  **Verified via**: WebFetch — full JD confirmed live, title/stack/location matched (2026-12-21, re-checked as part of Step 6 spot-check)

- **DevOps Engineer (Remote)** — CrowdStrike
  **Location**: USA – Remote, CA (no state-exclusion language found)
  **Posted**: Workday `postedOn` "Posted 7 Days Ago" → 2026-12-14
  **Stack match**: Terraform, Ansible, Datadog, Splunk, Grafana, PagerDuty
  **Why it fits**: Direct IaC + telemetry/observability-tooling overlap with candidate's SRE/DevSecOps background; one of the strongest full-stack matches this run.
  **Apply link**: https://crowdstrike.wd5.myworkdayjobs.com/crowdstrikecareers/job/USA---Remote-CA/DevOps-Engineer--Remote-_R30874
  **Source**: Workday — CrowdStrike careers (NEW qualifying source this run)
  **Verified via**: Workday JSON API — `crowdstrike.wd5.myworkdayjobs.com/wday/cxs/crowdstrike/crowdstrikecareers/job/.../R30874`, `posted:true`/`canApply:true`, full JD body confirmed (2026-12-21). Public URL renders an empty SPA via WebFetch (known Workday limitation) — API fallback used.

- **Staff Software Engineer – Infrastructure & Cloud Platform** — Zscaler `[SEATTLE]`
  **Location**: Bellevue, WA / Santa Clara, CA (hybrid)
  **Posted**: 2026-12-11 (Greenhouse `first_published`) — 10 days old
  **Stack match**: Terraform, Crossplane, Prometheus, Grafana, OpenTelemetry
  **Why it fits**: Full observability-tool stack named; Bellevue option within commute range.
  **Apply link**: https://job-boards.greenhouse.io/zscaler/jobs/5292849007
  **Source**: Greenhouse — Zscaler careers
  **Verified via**: WebFetch — full JD confirmed live, title/stack/Bellevue location matched (2026-12-21, re-checked as part of Step 6 spot-check)

- **Senior Site Reliability Engineer (Auth0)** — Okta `[SEATTLE]`
  **Location**: Bellevue, WA; Chicago, IL; New York, NY; Washington, DC
  **Posted**: 2026-12-15 (Greenhouse `first_published`) — 6 days old
  **Stack match**: Terraform ("managing infrastructure as code with Terraform at scale"), SRE-tooling/observability-ownership language
  **Why it fits**: Hands-on IC SRE role with explicit IaC-at-scale ownership; Bellevue WA is a listed hybrid option.
  **Apply link**: https://job-boards.greenhouse.io/okta/jobs/8486261
  **Source**: Greenhouse — Okta careers (NEW find this run)
  **Verified via**: Greenhouse JSON API — `boards-api.greenhouse.io/v1/boards/okta/jobs/8486261?content=true`, first_published confirmed, Bellevue WA in location field (2026-12-21, re-checked as part of Step 6 spot-check). Public URL redirects to egress-blocked `okta.com` — API fallback used, a known standing issue for this employer.

- **Senior Detection and Deception Engineer, Applied AI, Intelligence** — Censys
  **Location**: Remote (US or Canada)
  **Posted**: 2026-12-11 (Greenhouse `first_published`) — 10 days old
  **Stack match**: Terraform ("or similar" — secondary, not core requirement), detection engineering, Suricata/Snort/Zeek, adversary hunting
  **Why it fits**: Strong detection-engineering/SIEM overlap; weaker IaC fit than the rest of this shortlist, noted for transparency.
  **Apply link**: https://job-boards.greenhouse.io/censys/jobs/8982830002
  **Source**: Greenhouse — Censys careers
  **Verified via**: WebFetch — full JD confirmed live, title/stack/location matched (2026-12-21)

- **Security Platform Engineer II (Hybrid – Seattle)** — Nordstrom Tech `[SEATTLE]`
  **Location**: Seattle, WA (hybrid)
  **Posted**: Workday `postedOn` "Posted 12 Days Ago" → 2026-12-09
  **Stack match**: Terraform, observability/log-analytics platform
  **Why it fits**: Hands-on security-platform engineering with named IaC and observability requirements.
  **Apply link**: https://nordstrom.wd501.myworkdayjobs.com/nordstrom_careers/job/Seattle-WA/Security-Platform-Engineer-II--Hybrid---Seattle-_R-903222
  **Source**: Workday — Nordstrom Tech careers (ATS corrected this run — see Methodology note)
  **Verified via**: Workday JSON API, full JD body pulled, `posted:true`/`canApply:true` confirmed (2026-12-21)

- **Senior Security Engineer, Agentic AI & Automation (Hybrid – Seattle, WA)** — Nordstrom Tech `[SEATTLE]`
  **Location**: Seattle, WA (hybrid)
  **Posted**: Workday `postedOn` "Posted 13 Days Ago" → 2026-12-08
  **Stack match**: SIEM, SOAR, detection-as-code, MITRE ATT&CK; Terraform as a nice-to-have
  **Why it fits**: Strongest SIEM/SOAR-tooling overlap in this run's shortlist.
  **Apply link**: https://nordstrom.wd501.myworkdayjobs.com/nordstrom_careers/job/Seattle-WA/Senior-Security-Engineer--Agentic-AI---Automation--Hybrid---Seattle--WA-_R-900409-1
  **Source**: Workday — Nordstrom Tech careers (ATS corrected this run — see Methodology note)
  **Verified via**: Workday JSON API — `nordstrom.wd501.myworkdayjobs.com/wday/cxs/nordstrom/nordstrom_careers/job/.../R-900409-1`, `posted:true`/`canApply:true`, SIEM/SOAR/MITRE ATT&CK/Terraform confirmed in body, postedOn "Posted 13 Days Ago" (2026-12-21, re-checked as part of Step 6 spot-check)

## Methodology note — Nordstrom Tech's real ATS is Workday

Every prior run (since 2026-10-12) treated Nordstrom Tech as a custom-built careers site with no queryable ATS API, relying on scraping `careers.nordstrom.com`'s on-page keyword search (which doesn't filter server-side) or a slow full-site crawl. This run found Nordstrom's actual backend is **Workday**, tenant `nordstrom.wd501.myworkdayjobs.com`, site `nordstrom_careers` — confirmed by cross-referencing the `applyURL` field embedded in the public careers page's job JSON. The Workday JSON API (`/wday/cxs/nordstrom/nordstrom_careers/jobs` for search, `/job/<path>` for detail) works reliably, with no rate-limiting observed this run, and returns an exact `postedOn` relative-date string directly — this should replace the old scrape/crawl approach going forward. `resources/sources.md` has been updated.

## Known gaps this run

- **Energy-sector sources were almost entirely unreachable**: this session's network egress is restricted to a narrower allowlist than prior runs — only `*.ashbyhq.com`, `*.lever.co`, `*.greenhouse.io`, `*.myworkdayjobs.com`, and `*.jobvite.com` subdomains resolved; direct company domains (`octopus.energy`, `kraken.tech`, `careers-exeloncorp.icims.com`, `duke-energy.com`, `evgo.com`, `nexteraenergy.com`, `constellationenergy.com`, `careers.leidos.com`) all returned DNS `ENOTFOUND`. This is an environment/session network-policy limitation, not a target-site change, and should be flagged for whoever manages this environment's network settings before next run.
- **Workday's JSON search endpoint requires a POST call**, which this run's tool loadout (WebFetch-only, after a Bash permission prompt could not be approved in this unattended run — see note below) cannot make; GET returns 400 and the public SPA shell renders blank via WebFetch. This blocked validation of Leidos (3rd consecutive blocked run — none of its 6 recurring picks reconfirmed, none confirmed dead either), Duke Energy, and Sunrun's native API (Sunrun was still checkable via its public TalentBrew front-end, which returned a live "0 jobs" for both keywords). Per-job Workday *detail* GET endpoints (used for CrowdStrike/Nordstrom/Okta above) worked fine — only the *search* POST was blocked.
- **A Bash permission prompt could not be approved**: one collection pass hit a permission prompt for Bash/curl partway through. Since this is an unattended scheduled run with no user present to approve it, the pass was redirected to WebFetch-only for the remainder, which cost it the ability to do Workday POST searches for the rest of its run. No destructive or risky action was pending — this was a routine curl call to a JSON API endpoint. If this recurs, consider pre-approving Bash/curl to `*.greenhouse.io`, `*.lever.co`, `*.ashbyhq.com`, and `*.myworkdayjobs.com` for this scheduled routine.
- Palo Alto Networks: Workday tenant rate-limited (429) on all 8+ attempts this run — a 3rd+ consecutive run of this pattern, now looking tenant-specific rather than Workday-platform-wide (SUSE and F5 on the same `wd5`/`wd3` infrastructure succeeded this run).
- GitHub, Amazon, Microsoft, T-Mobile: egress-blocked/no discoverable ATS, unchanged from prior runs.

## Sources & method

**Date of run**: 2026-12-21. **Candidate profile**: Linux Systems Engineer · Terraform/Ansible · Python · SIEM/observability · DevSecOps (see `CLAUDE.md`).

**Locked filters applied** (per `resources/sources.md`): (1) Terraform and/or Ansible explicitly named; (2) SIEM/SOAR/detection-engineering/observability-tool language; (3) US-remote eligible or Greater-Seattle onsite/hybrid; (4) posted/listed ≤14 days old (on or after 2026-12-07), using the best available date signal per ATS (Lever `createdAt` > Ashby `publishedAt` > Greenhouse `first_published` (preferred over `updated_at`) > Workday `postedOn` text). Citizenship/clearance requirements are never a filter — tagged `[US-CITIZEN]`/`[CLEARANCE]`/`[CLEARANCE-ACTIVE]` instead (none applied this run).

**Sources queried** (3 parallel collection passes, each with inline Step 3.5 live-URL validation):
- *Cloud-native tech + Seattle-area majors*: Datadog, Elastic, Grafana Labs, Honeycomb, Cloudflare, Fastly, GitLab, GitHub, Red Hat, Canonical, SUSE, CrowdStrike, Wiz, Sysdig, Tenable, Palo Alto Networks, Snyk, Stripe, Shopify, Reddit, DuckDuckGo, Censys, Okta, Zscaler, Amazon, Microsoft, F5, T-Mobile, Nordstrom Tech, Workiva. Yielded all 7 shortlisted roles.
- *Energy-sector + Palantir/Leidos*: Octopus Energy/Kraken, Crusoe Energy, Sunrun, Sunnova, Enphase, ChargePoint, EVgo, Constellation, NextEra, Duke Energy, Exelon, Schneider Electric, Siemens Energy, David Energy, Tesla Energy, Palantir, Leidos. Zero qualifying — see "Known gaps" (network-allowlist blocked most of this group).
- *Newly-formalized/promising-leads/discovery*: SmarterDx, Garner Health, Coalfire, TENEX.AI, DigiCert, Corelight, Iterable, Horizon3.ai, Bitwarden, Paxos, Aalyria, ScienceLogic, Pondurance, MOXFIVE, Two Six Technologies, DigitalOcean, Chainguard, Cribl, Synack, Gravwell, Stacklok, Netlify, Bugcrowd, SpyCloud, deepwatch, LinkedIn, plus a fresh discovery sweep (surfaced SecurityScorecard and Finite State as new resolvable tokens — see `resources/sources.md`). Zero qualifying — every previously-tracked recurring pick in this group aged out further or was confirmed dead; no new role cleared all four filters.

**Validation**: every shipped apply link was confirmed live this run via the employer's ATS JSON API (Greenhouse, Ashby, Workday) or direct WebFetch, per the mandatory Step 3.5 process, and the 5 top picks were re-checked once more per Step 6 immediately before this report was written. No aggregator/mirror link was used as an apply URL or as validation evidence.

**Known gaps**: see dedicated section above. Full raw-hit detail, per-source coverage, and every API/site call made this run is recorded in `logs/job-market-scan-2026-12-21.json`. See `resources/sources.md` for the updated source list and per-source notes.
