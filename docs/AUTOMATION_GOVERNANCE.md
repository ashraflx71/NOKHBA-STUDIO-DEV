# Automation Governance Baseline

This repository follows the NOKHBA safe-automation baseline.

## Automation stages

1. **Observe:** scheduled and event-driven checks may inspect repository files and produce reports.
2. **Validate:** CI checks syntax, required assets, and project-specific integrity before a change can be considered ready.
3. **Prepare:** automated work is proposed through a branch and pull request; it does not write directly to the production branch.
4. **Publish:** production deployments and public content publication remain governed by the repository's configured deployment provider and explicit release policy.

## Non-negotiable safeguards

- Workflows use least-privilege permissions; this baseline requests read-only repository contents.
- No secrets, API keys, payment credentials, or personal data may be printed in logs or committed.
- No workflow in this baseline deploys, publishes, changes account permissions, or modifies production data.
- Failed checks block readiness; uncertain content is sent for human review.
- Keep a reviewable change history and use pull requests for proposed changes.
- Never fabricate product prices, availability, seller claims, religious quotations, citations, or media rights.

## Content-specific review

- **NOKHBA:** a product may be queued only when its product page, current price, availability, seller/warranty details, and any discount evidence are verifiable. Missing evidence means hold, not publish.
- **NOKHBA CINEMA AI:** publish only media and text with documented usage rights or a lawful source; payment and paid generation must remain server-verified.
- **NOKHBA STUDIO DEV:** generated assets and code are previews until reviewed; do not enable paid generation or production deployment through this baseline.
- **islamiyat:** Quran text, hadith, rulings, and attributions require trusted-source verification; generated religious material must never be auto-published without review.

## Rollout boundary

This is a safe foundation, not a claim that end-to-end autonomous publishing is already active. Provider credentials, webhook permissions, content approval rules, backups, rollback, and deployment targets must be verified separately before enabling those capabilities.
