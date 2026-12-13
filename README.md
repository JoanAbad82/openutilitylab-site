# Open Utility Lab

[![CI](https://github.com/JoanAbad82/openutilitylab-site/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/JoanAbad82/openutilitylab-site/actions/workflows/ci.yml)


Public home for practical, transparent software utilities built independently.

**Live site:** https://openutilitylab.com/

## Repository role

This repository contains the static Open Utility Lab website and public source for several utility/project surfaces. It also contains historical/project-source material used to document design work. Repository-local canonical guidance is defined in `AGENTS.md` and `PROJECT_CONTEXT.json`.

## Current public utilities

### Affiliate Friction Auditor

Browser-side tool for reviewing affiliate/content pages from pasted HTML or uploaded `.html` / `.htm` files.

**Free reference demo:** https://openutilitylab.com/affiliate-friction-auditor/

Project status: a working reference from earlier AI-assisted engineering, no longer a commercial priority or paid audit offer. See the [project retrospective](https://github.com/JoanAbad82/affiliate-friction-auditor/blob/main/docs/PROJECT_RETROSPECTIVE.md).

- analysis input is processed locally in the browser;
- no account is required;
- the supplied HTML is not uploaded to an application backend for analysis;
- the tool does not call an external analysis API;
- aggregate site analytics may be provided by the hosting/analytics platform and are separate from the HTML-analysis workflow;
- outputs can be copied or exported as JSON.

The score is indicative. It is not a revenue prediction, legal/compliance guarantee, or complete analysis of JavaScript-rendered content.

### Master Security Review

Windows first-pass security review utility focused on structured local reports and safer sharing.

**Repository:** https://github.com/JoanAbad82/master-security-review

## Other public project surfaces

- **MTGSynergy:** https://mtgsynergy.com/
- **AI-assisted work:** public notes/examples on AI-assisted workflows.
- **BTC 15m Arena:** bounded experimental/project-source material published as part of the site.
- **SpectralCode / Tension Cores:** project pages retained as separate public surfaces.

## Verifiable visual project showcase

The homepage presents two real browser captures from publicly reachable project surfaces:
Programación Práctica and the GitHub Hidden Gems repository. The images are
dated 2026-10-20 and are neither interactive nor live representations of their source websites.
Each screenshot links to the current project; experimental-status limits remain unchanged.

The machine-readable manifest in assets/showcase/captures.json provides source URLs, capture
timestamps, image byte counts and SHA-256 hashes. Two optimized JPEG images total less
than 350 KB and are lazy-loaded. tests/test_verified_showcase.py and the public-site
verifier check integrity, scope, accessible captions and payload budget.

Capture updates require an explicit evidence refresh, never automated remote image ingestion.
GitHub Pulse, agent workflows, and client projects without approved attribution are excluded from this change.

## Selected additional public work (October 2026)

- Programación Práctica — https://programacion-practica.pages.dev/ — Python and PowerShell practice application.
- GitHub Hidden Gems — https://github.com/JoanAbad82/github-hidden-gems — repository discovery with evidence-oriented experimental research.
- SpectralCode — https://www.spectral-code.org/ — independent experimental signal-structure research, not scientific validation.
- Client work is excluded from this portfolio until attribution is explicitly authorized.

The dated noncanonical editorial candidate catalog under project_sources/editorial is a historical planning snapshot, not an automatically synchronized live publication ledger. No restricted agent-system or infrastructure workstream is disclosed by this release.

## Engineering principles

- transparent output;
- local/client-side processing where practical;
- explicit limitations;
- evidence separated from interpretation;
- public source separated from private inputs/configuration;
- deterministic validation where practical.

## Validation

Run the repository verifier:

```bash
python -m pip install jsonschema==4.25.1
python scripts/verify_public_site.py
python -m unittest discover -s tests -p test_agents_schema.py -v
```

GitHub Actions runs the same validation on pushes and pull requests.

## Verified GitHub activity bridge

The homepage displays a bounded, periodic snapshot of public GitHub collaboration evidence from
the canonical profile repository JoanAbad82/JoanAbad82:

- Original source: https://raw.githubusercontent.com/JoanAbad82/JoanAbad82/main/profile-pulse.json
- Website's verified copy: /data/profile-pulse.json (same-origin, read-only).
- Pinned schema: schemas/profile-pulse.v1.schema.json; source contract owned by the profile repository.
- Importer: scripts/profile_pulse_bridge.py --refresh (fixed HTTPS origin, 96-KiB limit, URL/reference checks,
  generated-at monotonicity and schema validation; atomically writes only valid, changed JSON).
- Schedule: existing 6-hour agent-task refresh workflow; no extra cron or client-side cross-origin GitHub API calls.
- Failed or invalid source: last validated file is preserved; site continues displaying its last
  recorded material change, never an invented current status. Check linked live GitHub issues/PRs.
- UI renderer: assets/profile-pulse.js, inserts external text via textContent, not HTML.
- No external submission writes, cookies, visitor fingerprinting, or privilege escalation.

Offline checks: python scripts/profile_pulse_bridge.py --check
and python -m unittest discover -s tests -p test_profile_pulse_bridge.py -v.

## Accessible light/dark appearance

- The site shares a lightweight theme switcher with Auto / Light / Dark options.
- Auto follows the browser/operating-system color scheme; explicit choice is stored locally
  under openutilitylab.theme.v1, without any backend request.
- Files: assets/theme.js (early root attribute and accessible switcher) and
  assets/theme.css (scoped palettes, visible focus, mobile guardrails).
- The eight HTML routes load the same switcher. Tension Cores retains dark-native
  game visuals for contrast; its Light option changes the surrounding background and
  the appearance control is kept outside the interactive playfield.
- The original light visual design and application logic are preserved.
- Run python -m unittest discover -s tests -p test_site_theme.py -v.
- User override is local and can be reset with Auto.

## Agent / machine-readable context

- `AGENTS.md` — repository operating map and canonical-source guidance.
- `PROJECT_CONTEXT.json` — structured project/surface inventory.
- `PROJECT_STATUS.json` — compact machine-readable repository status, validation and interaction metadata.
- `llms.txt` — compact discovery/context surface for agents and retrieval systems.
- `agents.json` — machine-readable global agent/task routing index.
- `schemas/agents.v1.schema.json` — Draft 2020-12 schema for the discovery index: https://openutilitylab.com/schemas/agents.v1.schema.json.
- `REFERRAL_ATTRIBUTION.json` — context-level outbound campaign map with an explicit no-identity-tracking policy.
- `REFERRAL_ATTRIBUTION.md` — human-readable attribution/privacy model.
- `sitemap.xml` — public URL inventory.
- `project_sources/editorial/PORTFOLIO_PROJECT_CATALOG_V1_2026-10-18.json` — noncanonical planning inventory of public, experimental, and anonymous private candidates; **not** a live project index or automatic publication instruction.

## Security

See `SECURITY.md`. Do not commit secrets, private client inputs, credentials, or raw sensitive audit material.

## License

Repository source and documentation are licensed under the Apache License 2.0 unless a file or subdirectory explicitly states otherwise.

The Canva AI concept illustration at [assets/f03/canva-hero.webp](assets/f03/canva-hero.webp) is expressly excluded from Apache-2.0. See the [asset-specific notice](assets/f03/CANVA-ASSET-NOTICE.txt). No additional license to that asset is granted by this repository.

The Canva AI SpectralCode concept illustration [assets/f05g/spectral-editorial.webp](assets/f05g/spectral-editorial.webp) is also excluded from Apache-2.0; see [its notice](assets/f05g/CANVA-ASSET-NOTICE.txt).

The three Canva AI catalog concept illustrations in [assets/f05h](assets/f05h/) are also excluded from Apache-2.0; see [their asset-specific notice](assets/f05h/CANVA-ASSET-NOTICE.txt).
