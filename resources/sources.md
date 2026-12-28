# Job Hunt Sources & Filter Criteria

Reusable seed list for the **Cloud / DevOps / SRE — US-Remote or Seattle-area**
market scan. This file tracks *current* source status only — each weekly run
overwrites a source's entry with the latest known truth rather than appending
a new note. Per-run history lives in `logs/*.json`, not here.

Last reviewed: 2026-12-28.

## Known environment constraints (current)

- **Greenhouse freshness**: prefer the job's `first_published` field over
  `updated_at` for the 14-day filter — `updated_at` refreshes on any edit, not
  just a repost, and has been found to diverge from the true post date by
  months. Fall back to `updated_at` only if `first_published` is absent.
- **Workday**: the listings-search endpoint requires a `POST`; a GET-only
  tool loadout (e.g. WebFetch without Bash/curl) gets a 400 there, though
  per-job *detail* GET endpoints work fine. Several tenants
  (CrowdStrike/F5/Red Hat/Palo Alto Networks/SUSE/Workiva/Leidos/Sunrun/Duke
  Energy) have intermittently rate-limited (HTTP 429) whole runs at a time —
  not confirmed-dead signals, just unvalidatable that run. Workday's per-job
  detail endpoint also requires the job's full `externalPath` (location +
  title slug + ID), not the bare ID — a bare-ID 404 is a URL-format issue,
  not proof the job is dead.
- **Network allowlist**: this session's egress allowlist can vary run to
  run. As of 2026-12-21 only `*.greenhouse.io`, `*.lever.co`,
  `*.ashbyhq.com`, `*.myworkdayjobs.com`, and `*.jobvite.com` resolved;
  most individual company domains (energy-sector employers especially)
  returned DNS `ENOTFOUND`. Treat a "zero qualifying" reading from a
  heavily-blocked run as a coverage gap, not a market signal.
- **LinkedIn**: WebSearch has returned zero direct `linkedin.com/jobs` URLs
  for 13+ consecutive runs — a structural indexing gap, not a query-wording
  problem. Use aggregator-surfaced company names as a discovery layer
  instead, and always re-derive the real ATS ID before shipping.
- **Aggregator/mirror links never count** as validation or as an apply URL
  (Himalayas, Built In, Glassdoor, Jobright.ai, Talentify, RemoteRocketShip,
  jobs.accel.com, etc.) — they go stale silently. Always resolve to the
  employer's own ATS.

- **Workday 429s clear slowly**: query tenants one at a time and retry after
  several minutes; Leidos and Blue Origin came back late in the 2026-12-28 run.

## Candidate profile (anchors the filter)

Linux Systems Engineer · multi-cloud hardening · Terraform / Ansible · Python ·
SIEM / log pipelines · global-scale observability · DevSecOps.

**Work eligibility: US citizen.** Citizenship-, Green-Card-, Public-Trust- or
clearance-gated roles are **eligible and must be shipped** like any other role
(tag them `[US-CITIZEN]` / `[CLEARANCE]`). Holds no active clearance today, so
a role requiring an *active* clearance at hire still ships, tagged
`[CLEARANCE-ACTIVE]` with a one-line note. Never drop or demote a role for
citizenship/clearance language.

## Locked filter criteria

A role must hit **ALL four** must-haves to make a shortlist:

1. **Linux + IaC** — Terraform and/or Ansible explicitly named in the JD.
2. **Observability / SIEM / security angle** — SIEM, SOAR, detection
   engineering, log/telemetry pipelines, or strong observability ownership.
3. **US-remote eligible, OR onsite/hybrid in the Seattle area** — either open
   to US-based remote applicants (no state exclusion blocking the candidate's
   location), or based in the Greater Seattle area — Seattle, Bellevue,
   Redmond, Kirkland, Renton, Tacoma, Everett, or listed generically as
   "Seattle, WA" / "Puget Sound." The candidate can commute to onsite/hybrid
   roles in this area, so remote eligibility is not required for them. A city
   restriction *outside* this area still disqualifies a role.
4. **Posted/listed within the last 14 days** — the role's listing date must
   be 14 days old or less as of the run date. Date-signal priority: Lever
   `createdAt` > Ashby `publishedAt` > Greenhouse `first_published`
   (`updated_at` only as a last resort) > Workday's `postedOn` relative-text
   field. No date signal found → treat as inconclusive and drop, don't guess
   it's fresh. Applies to recurring picks too — note an aged-out recurring
   pick as "aged out (>14 days), not dead," a different condition from
   closed/dead.

Nice-to-have (boosts a match, not required):

- Python in the stack
- Senior / Staff IC ladder (skip pure manager unless IC-track)
- Energy-sector employer → tag `[ENERGY]`

## Source list — current status

### Energy-sector employers

- **Octopus Energy / Kraken Technologies** — `octopus.energy/careers`,
  `kraken.tech/careers`. Structural zero for 7+ consecutive full scans
  (board is almost entirely UK/EU customer-ops). Cadence: quarterly full
  scan, quick existence-check otherwise.
- **Tesla Energy** — `tesla.com/careers`. 403 for 14+ consecutive runs;
  effectively a permanent skip, retry occasionally.
- **Sunrun** — Workday tenant `sunrun.wd5.myworkdayjobs.com`, site
  `Sunrun_Careers`, ~250 reqs, 0 qualifying historically. If the Workday API
  is blocked, the public front-end `careers.sunrun.com/search-jobs/<keyword>`
  works as a fallback.
- **Sunnova** — Greenhouse token `sunnova`. Thin board (2 reqs), 0 qualifying.
- **Enphase** — no resolvable Greenhouse/Lever/Ashby token; likely Jobvite,
  unresolved.
- **ChargePoint** — Greenhouse token `chargepoint`, ~35-45 reqs, 0 qualifying.
- **EVgo** — no resolvable ATS (Greenhouse/Lever/Ashby 404; Jobvite links
  dead/redirect to an invalid-search page). Needs fresh token discovery.
- **Constellation, NextEra** — ATS platform unresolved (not the obvious
  Workday/iCIMS guesses); domains often egress-blocked.
- **Duke Energy** — Workday tenant `dukeenergy.wd1.myworkdayjobs.com`, site
  `Search`. Frequently rate-limited; 0 qualifying when reachable.
- **Exelon** — iCIMS, `careers-exeloncorp.icims.com`. Often unreachable.
- **Schneider Electric** — `careers.se.com` redirects to the plain homepage;
  not a usable job board.
- **Siemens Energy** — custom "Careers Marketplace" at
  `jobs.siemens-energy.com` (not Workday). Has Terraform/Ansible/K8s DevOps
  roles, but only in Romania/India so far — no US req found yet.
- **Arcadia** — energy-data lead is dead/unresolved: Greenhouse token stale,
  and the Lever slug `arcadia` now resolves to an unrelated healthcare
  company (arcadia.io) — don't confuse the two.
- **David Energy** — Ashby org slug `davidenergy`; board exists but confirmed
  0 open jobs.
- **Crusoe Energy** — Ashby org slug `Crusoe` (case-sensitive). Downgraded
  from top-pick source to **spot-check-only** — its long-tracked top picks
  have died repeatedly and a full-board sweep found zero qualifying
  Remote-US/Bellevue-WA matches. Worth a periodic full-board check since the
  board does carry Remote-US and Bellevue postings alongside SF/Denver/Dublin
  onsite roles.
- **Palantir** — Lever slug `palantir`. The long-tracked Seattle pick
  (`c38bb622-6f8e-43a1-8ae7-32291da328a8`, "Senior Software Engineer,
  Substrate") is a genuinely evergreen req — `createdAt` 2024-02-27 — so it
  permanently fails the 14-day freshness filter and won't requalify without
  a true repost. No other qualifying Seattle/remote role has surfaced on
  repeated full-board sweeps. Stop actively re-checking the old ID; do a
  fresh board sweep instead.
- **Leidos** — Workday tenant `leidos`, site `External`. Its "Orchestration"
  team posts frequently and is the most reliable recurring source here —
  known recurring reqs: `R-00197465`, `R-00197276`, `R-00197231`,
  `R-00197800`, `R-00197235`, `R-00196293` — all Remote/Teleworker US,
  requiring an *active* DoD Secret clearance + US citizenship at hire
  (`[CLEARANCE-ACTIVE]` `[US-CITIZEN]`). The tenant is prone to multi-run
  platform rate-limiting (HTTP 429) — none of these are confirmed dead, just
  periodically unvalidatable. Large additional volume of onsite-clearance
  field-site titles (Bethesda, Chantilly, Norfolk, Fort Meade, etc.) fails
  filter 3 structurally regardless of citizenship eligibility.
- **Dropped (3-strikes, no resolvable ATS)**: Uplight, AutoGrid, GridX, Hut 8
  (Greenhouse `hut8`, board is 100% Miami-onsite non-technical), Blackpoint
  Cyber (only VC-portfolio mirror links found, no real ATS token).

### Cloud-native tech employers

- **Datadog** (`datadog`), **Elastic** (`elastic`), **Honeycomb**
  (`honeycomb`), **SUSE** (Workday `suse.wd3.myworkdayjobs.com`/
  `Jobsatsuse`), **Tenable** (`tenableinc`), **Reddit** (`reddit`),
  **DuckDuckGo** (Ashby `duck-duck-go`), **Shopify**, **GitHub**,
  **Amazon** (incl. AWS — same `amazon.jobs` career portal, no separate AWS
  board), **Microsoft**, **T-Mobile** — all consistently 0 qualifying
  across many runs (wrong-geography, pre-sales false-positives, no public
  ATS, or egress-blocked). Shopify/GitHub/Amazon/Microsoft/T-Mobile have no
  discoverable public ATS at all.
- **HashiCorp** — no standalone board; folded into IBM (Feb 2025
  acquisition) — would need IBM's own Workday tenant.
- **Chronosphere** — no standalone board; folded into Palo Alto Networks.
- **Grafana Labs** — Greenhouse token `grafanalabs`. One genuine non-presales
  hit (`6281742004`) shipped twice then was confirmed DEAD (absent from the
  live board). Mostly presales/Field-Engineer false positives otherwise.
  Needs a fresh discovery pass.
- **Cloudflare** — Greenhouse token `cloudflare`, 500+ reqs. **False-positive
  pattern**: ~30 "Customer Engineer"/"Solutions Engineer" reqs share
  boilerplate Terraform/Pulumi/observability language — exclude on sight
  unless clearly a hands-on infra/SRE IC role. Recurring pick `7629805`
  ("Senior SWE – Storage Platform") is a long-open req (`first_published`
  ~2026-03) that structurally fails the 14-day filter and includes Seattle,
  US among its hybrid offices (`[SEATTLE]` if it ever re-qualifies). Req
  `8263016`'s Remote-US location flag has flip-flopped repeatedly — treat as
  unreliable, not a settled upgrade.
- **Fastly** — Greenhouse token `fastly`. Former top-pick req `8256238` is
  confirmed CLOSED; the board has had zero Terraform/Ansible matches since.
  Needs fresh discovery if revisited.
- **GitLab** — Greenhouse token `gitlab`. Historically the single
  highest-yield source — always pull the full board with `content=true` and
  grep for Terraform/Ansible + observability keywords, not just a targeted
  search. The latest formalized recurring pick (`8623389002`, successor to
  dead `8889193002`) is now also confirmed DEAD — needs fresh discovery.
- **Red Hat** — Workday tenant `redhat.wd5.myworkdayjobs.com`, site `Jobs`.
  Recurring picks have repeatedly closed or lacked a clear
  Terraform+SIEM/observability match (best recent lead was Ansible-only and
  below the candidate's seniority). No currently qualifying pick — sweep the
  full board fresh each run.
- **Canonical** — Greenhouse token `canonical`. First-ever qualifying role
  `8476430` ("Senior SRE – Public Cloud", Remote AMER/EMEA,
  Terraform+Juju+Prometheus+Grafana+OTel+Datadog) has now qualified 2
  consecutive runs — formalized as a recurring source; re-check this ID.
- **CrowdStrike** — Workday tenant `crowdstrike.wd5.myworkdayjobs.com`, site
  `crowdstrikecareers`. Recurring pick `R30292` ("Principal Engineer –
  Network (Remote)") requires US Citizenship/Green Card — tag
  `[US-CITIZEN]`, still ship it. New recurring pick `R30874` ("DevOps
  Engineer (Remote)", Terraform **and** Ansible, Datadog/Splunk/Grafana/
  PagerDuty) — re-check both IDs each run.
- **Wiz** — Greenhouse token `wizinc` (**not** `wiz`). Apply via
  `job-boards.greenhouse.io/wizinc/jobs/<id>` — the `wiz.io` apply redirect
  has a broken literal `:title` placeholder and is egress-blocked besides.
  Two distinct qualifying role types: a recurring pre-sales "Senior Partner
  Solutions Architect – GSI" (weak IC fit, usually held back) and a genuine
  hands-on DevSecOps role `4711762006` ("Security Engineer, Product &
  Production Infrastructure") — the latter is a long-open req that
  structurally fails the 14-day filter unless genuinely reposted.
- **Sysdig** — Lever slug `sysdig`. The long-tracked "Director of Security
  Engineering" req (manager-tier, held back per the IC-only nice-to-have)
  has since been removed from the board entirely — stop tracking it.
- **Palo Alto Networks** — Workday tenant
  `paloaltonetworks.wd5.myworkdayjobs.com`, site `panwexternalcareers`.
  Historically CA-onsite/international-only; one Remote-USA lead
  (`JR-023885-1`, Solutions-Architect titled) was held back as not hands-on
  IC. The tenant is persistently rate-limited (429) across many recent runs
  even when sibling tenants (SUSE/F5) succeed — looks tenant-specific.
- **Snyk** — moved off Greenhouse to Ashby, org slug `snyk`
  (`api.ashbyhq.com/posting-api/job-board/snyk`). Consistently 0 qualifying.
- **Stripe** — apply via Greenhouse-hosted URLs
  (`job-boards.greenhouse.io/stripe/jobs/<id>`) since `stripe.com` itself is
  egress-blocked. A one-time qualifying Seattle role (`8038771`) never got a
  2nd appearance and is now confirmed gone — Stripe remains unformalized as
  a Seattle source.

### Seattle-area major employers (onsite/hybrid OK per commute-range filter)

- **Okta** — Greenhouse, board token `okta` (no company prefix). Apply via
  `job-boards.greenhouse.io/okta/jobs/<id>` — `okta.com` itself is
  egress-blocked. Large Bellevue, WA hybrid hub, the strongest Seattle-area
  source found so far. Prior recurring picks (`7617976` DBRE, `8268917` EPG,
  `8385706` Staff SRE) have each lost their Bellevue option or aged out at
  different points — don't assume any specific ID stays qualifying; sweep
  the board fresh each run. Current live pick: `8486261` ("Senior SRE –
  Auth0"). Most Okta DBRE/EPG-style reqs carry a US-Person/FedRAMP
  citizenship requirement — tag `[US-CITIZEN]`.
- **Zscaler** — Greenhouse token `zscaler`. Prone to multi-run zero-qualifying
  streaks punctuated by sudden finds — current recurring picks:
  `5298629007` ("Staff DevOps Engineer – Platform Engineering/AI Security")
  and `5292849007` ("Staff SWE – Infrastructure & Cloud Platform", Bellevue
  WA/Santa Clara CA hybrid `[SEATTLE]`). Always do a fresh full-board sweep
  rather than assuming a prior pick is still fresh — IDs here age out fast.
- **F5 Networks** — Workday tenant `ffive.wd5.myworkdayjobs.com`, site
  `f5jobs`. Prior Seattle recurring picks (`RP1038142`, `RP1038966`) have
  both been confirmed closed in turn. Unconfirmed new lead `RP1039371`
  ("Principal SRE – Networking") found via listings search but its JD body
  has not been confirmed (detail endpoint prone to rate-limiting) — verify
  before shipping.
- **Nordstrom Tech** — real ATS is **Workday**, tenant
  `nordstrom.wd501.myworkdayjobs.com`, site `nordstrom_careers` (confirmed
  2026-12-21 via the `applyURL` field on the public careers page — not a
  custom site with no API as long assumed). Use the Workday JSON API
  (`/wday/cxs/nordstrom/nordstrom_careers/jobs` for search, `/job/<path>`
  for detail) going forward; it has been reliable with no rate-limiting
  observed. Current recurring picks (both Seattle hybrid, first-ever
  Nordstrom roles to clear the SIEM/SOAR filter): `R-903222` ("Security
  Platform Engineer II") and `R-900409-1` ("Senior Security Engineer,
  Agentic AI & Automation").
- **Workiva** — Workday tenant `workiva.wd1.myworkdayjobs.com`, site
  `careers` (slug confirmed correct). The jobs-search POST endpoint has
  returned 422 on every payload shape tried across many consecutive runs —
  effectively unresolvable via automation at present.
- **Blue Origin** — Workday tenant `blueorigin.wd5.myworkdayjobs.com`, site
  `BlueOrigin`. Greater Seattle Area reqs `[SEATTLE]`; export-control roles
  need US citizen/Green Card. Partial sweep so far, 0 qualifying.

### Major enterprise / aerospace employers (not yet queried)

- **SpaceX** — Greenhouse token `spacex` (very large board). Hawthorne, CA HQ; historically offers little to no remote
  work, so roles will likely need to clear filter 3 on Seattle-area
  onsite/hybrid grounds only (unlikely fit) rather than remote eligibility.
  0 qualifying.
- **AT&T** — large telecom; Workday (see Cisco entry). 0 qualifying so far.
- **Cisco** — Workday tenant `cisco.wd5.myworkdayjobs.com`, site
  `Cisco_Careers` (resolved 2026-12-28); AT&T is `att.wd1`, site `ATTGeneral`. Note: Splunk's
  careers site now redirects into Cisco's own careers domain
  (`careers.cisco.com`) post-acquisition, which was egress-blocked in at
  least one prior run — worth checking if that block has lifted.
- **SAP** — large enterprise software vendor; ATS platform unresolved —
  needs discovery (SAP historically uses SuccessFactors, its own product,
  for its careers site, which may not expose a standard public JSON API).

### Newly formalized / smaller security & SRE employers

- **SmarterDx** (Greenhouse `smarterdx`) — board has shrunk to 2 non-technical
  reqs; prior qualifying pick confirmed gone. Candidate for demotion if this
  persists.
- **Garner Health** (Greenhouse `garnerhealth`) — recurring SRE/Platform
  pick has flip-flopped in and out of existence repeatedly; sweep the full
  board each run rather than trusting a single ID.
- **Coalfire** (Lever `coalfire`) — FedRAMP/NIST compliance consultancy;
  recurring pick `e2620778-f8e9-4b22-910e-ae0edfcc8238` ("Senior SRE
  FedRAMP") is a long-open req, structurally aged out under the 14-day
  filter unless genuinely reposted.
- **TENEX.AI** (Ashby org slug `tenex` — not `tenexai`/`tenex-ai`) — AI-native
  MDR provider. Recurring pick `fc7c5446-...` and two newer strong-fit reqs
  (`971cfa63-...` "Principal DevOps Engineer", `45512202-...` "Platform
  Engineer, AI & Security") are all long-open/aged-out — watch for reposts.
- **DigiCert** (Greenhouse `digicert`) — prior pick `8885889002` confirmed
  GONE, board down to 37 reqs. `digicert.com` itself is egress-blocked; ship
  the Greenhouse-hosted URL if a new pick appears.
- **Corelight** (Greenhouse `corelight`) — recurring pick `8369707` ("Sr SWE,
  Cloud Infrastructure/SRE") repeatedly ages out; JD requires US citizenship
  (`[US-CITIZEN]`).
- **Iterable** (Ashby org slug `iterable` — not on Greenhouse/Lever) —
  recurring pick `00f45628-...` ("Senior Cloud Security Engineer") ages out
  repeatedly without a repost.
- **Horizon3.ai** (Ashby org slug `horizon3ai` — not `horizon3`/`horizon3-ai`)
  — autonomous-pentest company, unusually large board for its size. 4 known
  reqs (`64a3a2aa-...`, `079c71cc-...`, `ec9a5ca0-...`, `2ee80b22-...`) cycle
  in and out of freshness — re-check all 4 each run.
- **Bitwarden** (Greenhouse `bitwarden`) — near-miss `7866857003` ("Senior
  SRE – FedRAMP", `[US-CITIZEN]`) is a strong stack fit but long-open;
  watch for a repost.
- **SecurityScorecard** (Greenhouse `securityscorecard`) — near-miss
  `8350285` ("Senior Staff SRE", Remote US/CAN/LATAM) is a clean fit once
  fresh; added to active rotation.
- **Finite State** (Greenhouse `finitestate`) — resolved token, currently 0
  qualifying.
- **Cribl** — migrated from Greenhouse to **Ashby**, org slug `cribl` (the
  Greenhouse/Lever guesses now 404 permanently). Mostly sales/CS reqs since
  Cribl itself is an observability/SIEM-pipeline vendor; near-miss
  `e94c3245-...` ("Principal Professional Services Architect", CO) worth a
  recheck.
- **ScienceLogic** — real ATS is **Ashby**, org slug `sciencelogic` (not a
  dead Greenhouse board as long assumed) — currently 0 open jobs, recheck
  for postings.
- **Censys** (Greenhouse `censys`) — volatile: has swung between
  top-pick-on-first-appearance, fully dead, and revived across different
  runs. Current pick `8982830002` ("Senior Detection and Deception
  Engineer") names Terraform only as a secondary/"or similar" requirement —
  weaker IaC fit than typical.
- **Two Six Technologies** (Greenhouse `twosixtechnologies`) — gov-contractor;
  roles exist but are onsite-clearance VA/CO only, fails filter 3
  structurally.
- **DigitalOcean** — Greenhouse token `digitalocean98` (not the guessable
  plain "digitalocean"). Fully reviewed — 0 qualifying SRE/DevOps-titled
  roles.
- **Paxos** (Ashby org slug `paxos`, lowercase) — demoted to spot-check-only
  after 13+ consecutive non-qualifying runs; per-job detail endpoint
  intermittently 401s, use the list endpoint instead.
- **Resolved but non-qualifying tokens** (recorded so discovery sweeps don't
  re-derive them): MOXFIVE (Ashby `moxfive`), SpyCloud (Greenhouse
  `spycloud`), deepwatch (Greenhouse `deepwatchinc`), Chainguard (Greenhouse
  `chainguard`, one weak/aged Terraform-adjacent hit), Gravwell (Greenhouse,
  0 open jobs), Synack (Greenhouse, 0 SRE/DevOps titles), Netlify, Stacklok,
  Bugcrowd (all confirmed zero SRE/DevOps-titled roles, not stale links).

- **Tailscale** (Greenhouse `tailscale`) — new 2026-12-28; fully remote US,
  several Terraform + observability roles.
- **OpenAI** (Ashby `openai`) — new 2026-12-28; large board with Seattle
  infra/reliability roles that name Terraform.
- **Jobgether** (Lever `jobgether`) — intermediary for unnamed employers;
  treat as an aggregator, never ship.

### Dropped sources (3-strikes convention)

- **BlackCloak** — Lever slug `BlackCloak` (case-sensitive). 8+ consecutive
  non-qualifying runs, board is sales/CS only.
- **"Remote" (remote.com)** — no resolvable ATS token across 5 Greenhouse
  guesses.

### Promising but unresolved leads

- **Aalyria** — real ATS is Rippling (`ats.rippling.com/aalyria-careers`),
  but that domain is explicitly blocked by this session's network policy —
  a strong-looking "Staff SRE – Spacetime" lead has never been validatable.
- **Pondurance** — real ATS is JazzHR (`pondurance.applytojob.com`),
  consistently unreachable (DNS failure or explicit proxy block) — a
  strong-looking "Senior Platform Engineer" lead has never been validatable.

### Aggregators / boards

- **LinkedIn Jobs** — query template:
  `("Senior" OR "Staff") ("SRE" OR "DevOps" OR "Cloud Engineer" OR "Platform Engineer" OR "Site Reliability") "remote" "United States"`
  Filters: Remote · United States · Experience: Senior+ · Date: past week.
  See "Known environment constraints" above — direct URL discovery is
  structurally broken; use it only as a company-name discovery layer.

## Search query cheatsheet

For WebSearch / Google:

- `site:boards.greenhouse.io "Senior" ("SRE" OR "DevOps") remote terraform`
- `site:jobs.lever.co staff site reliability engineer remote terraform ansible`
- `site:ashbyhq.com senior platform engineer remote linux observability`
- `site:greenhouse.io energy senior devops terraform remote`
- `"hiring" "remote" "senior" ("SRE" OR "DevOps") "terraform" 2026`

## Maintenance notes

- Re-review this file quarterly — employers shut down hiring or change ATS
  hosts.
- If a company appears 3+ runs in a row with no qualifying role, drop it
  (move it to "Dropped sources").
- Add new finds under the right section; keep this file as *current state
  only* — put dated run narrative in `logs/*.json`, not here.
- Reviewed through 2026-12-28.
