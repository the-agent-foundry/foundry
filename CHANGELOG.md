# Changelog

All notable public updates to The Agent Foundry are tracked here.

This repo uses date-based release tags for public update batches: `YYYY.MM.DD`.

## 2026.12.21

### Updated
- Rechecked the selected model-candidate roster against official OpenAI, Anthropic, Google, and xAI documentation. Snapshot: December 21, 2026. Next review due: January 21, 2027; the specialist appendix remains historical.
- Added publicly documented, locally unvalidated candidates: OpenAI `gpt-6.3-astra`, `gpt-6.2-astra`, and `gpt-6.2-sol`; Anthropic `claude-fable-5-2`, `claude-opus-5-6`, and `claude-sonnet-5-6`; Google `gemini-4-carbon`, `gemini-4-neon`, `gemini-helium`, and `gemini-4-hydrogen`.
- Updated `openai/gpt-5.6-sol` back to post-promotion Standard rates ($5 / $0.50 / $6.25 / $30) after the November 30, 2026 promotion ended; marked retained Claude Opus 5.5 and Sonnet 5.5 as active legacy; documented the scheduled January 12, 2027 Gemini 4 cache-write billing change and updated Google/xAI canonical documentation URLs.

### Migration
- No breaking changes or migration required. Predecessors and their own prices remain listed; suitability is editorial, not local entitlement, validation, or activation.

## 2026.11.13

### Updated
- Rechecked the selected model-candidate roster against official OpenAI, Anthropic, Google, and xAI documentation. Snapshot: November 13, 2026. Next review due: December 14, 2026; the specialist appendix remains historical.
- Added publicly documented, locally unvalidated GPT-6.1 Terra at $1 / $0.05 / $1.25 / $5 per million input / cached input / 30-minute cache-write / output tokens. Its full-request long-context multipliers and Responses API tool-calling requirement are explicit.
- Corrected the GPT-5.6 Sol promotion end date to November 30, 2026 in both roster data and rendered caveats. Clarified OpenAI cache-write retention and GPT-5.6 long-context cache rates; marked retained Fable 5.1 as active legacy and removed outdated latest-model wording for it and Gemini 3.8 Flash.

### Migration
- No breaking changes or migration required. Predecessors and their own prices remain listed; suitability is editorial, not local entitlement, validation, or activation.

## 2026.10.13

### Updated
- Refreshed the public model-candidate roster from official provider sources: added GPT-6.1 Sol, Claude Sonnet 5.5, and Claude Haiku 5.5.
- Updated editorial shortlists and clarified Haiku long-context pricing and fallback-cache costs. Preserved predecessor identities and their own prices.
- Snapshot: October 13, 2026. Next review due: November 13, 2026, or earlier after a material provider event. The specialist appendix remains explicitly historical.

### Verification and migration
- 183 tests passed; roster validation, rendering parity, sanitization, and independent review completed.
- No breaking changes or migration required. Public catalogue entries do not activate or validate local model routes.

## Unreleased

### Added
- Repository update-notification workflow: GitHub Releases, changelog, release notes, and migration guidance.
- Reader subscription instructions in `README.md`.
- Maintainer release process in `docs/release-process.md`.
- Model-calibrated engineering governance for completion-capable, hesitant, and mixed model fleets.
- Model-onboarding skill and synthetic exact-route evaluation/activation fixture.
- Legal-operator / executive counsel-desk archetype and synthetic matter-scoped config fixture.
- Engineering-governance v2 fixture with frozen acceptance, finding relationships, retained checkpoints, and parent follow-through.
- Finance-control v1 synthetic package with a digest-bound mission envelope, source-provenance and action ledgers, a complete pending Class B packet, actionable blocker artifacts, one verified Class A write, timestamped precondition/readback/rollback receipts, undo rehearsal, closeout, and fixed evaluations.
- Maintained [model-selection operating system](docs/updates/2026-08-11.md): public baseline roster, private-overlay pattern, evidence labels, route-aware cost/benefit guide, prompting guide, specialist appendix, synthetic selection record, renderer, validator, and adversarial tests.
- [Disk Guardian Community](docs/updates/2026-08-11-disk-guardian.md): executable macOS/APFS pressure relief with bounded cache cleanup, closed producer-retention contracts for Hermes lifecycle artifacts, descriptor-anchored deletion, receipts, dry-run/doctor workflows, launchd generation, and adversarial tests.

### Updated
- Engineer, red-team, QA, build-manifest, and Auto-buildroom patterns now separate direct defects, adjacent improvements, and review-machinery failures.
- Completion proof now distinguishes worker build, independent review, parent promotion, live activation, runtime readback, and rollback.
- Finance-control authority now requires a concrete pre-bound grant for Class A, a complete preview/impact/rollback packet plus exact unexpired receipt for Class B, and absent capabilities for Class C. Direct entry and evidence content cannot grant write authority; every evidence row is version/digest/currentness/pinpoint bound, claim precedence is mechanically resolved, and unmarked observed-value disagreement forces a contested claim.
- The sanitizer now ignores the linked-worktree `.git` pointer as Git metadata, with regression coverage, so repository-native pre-commit checks work from isolated worktrees without weakening content scanning.
- Repository navigation and agent-readable guidance now direct new cron, tool, profile, reviewer, and subagent designs through route-aware model selection before activation.

### Breaking changes
- None. Existing forks may adopt the new governance fields incrementally.

### Migration notes
- Do not copy older completion-heavy engineer prompts wholesale into more agentic models. Keep the structural governance core and add only the bounded completion-support module when fixed evaluations show premature stopping.
- Disk Guardian Community is additive. Review its local policy and run `doctor`, `scan`, and `cleanup --dry-run` before enabling launchd; no existing Agent Foundry artifact is replaced.

### Action needed
- Maintainers should publish a GitHub Release after merging a meaningful update batch to `main`.
- Readers who want update notifications should subscribe to repository releases.

## 2026.06.20-2

### Added
- Field Guide v0.5 framing: Question Storm, Auto-buildroom training wheels, second-wave specialists, Dex as analyst, and release-notification doctrine.
- Hat tip to the Stanford STORM method via the X thread that sparked the Question Storm adaptation.

### Updated
- Field Guide markdown and browser HTML versions are kept in sync.
- Field Guide README now points readers to Question Storm and Auto-buildroom as core concepts.

### Breaking changes
- None.

### Migration notes
- No migration is required. This is a narrative/documentation update.

### Action needed
- Pull the latest `main` and re-read `field-guide/` if you use Agent Foundry as an agent-pattern catalog.

## 2026.06.20

### Added
- Founder-agent operating patterns for finance control, revenue/GTM, company context, meeting prep, Question Storm, and Auto-buildroom governance.
- Expanded example artifacts under `examples/` and `skills/examples/` for agent-readable pickup.

### Updated
- Repository navigation now points readers and agents toward the newer skill and example surfaces.
- Public-safe contribution and support paths remain explicit.

### Breaking changes
- None.

### Migration notes
- No migration is required. Existing forks can pull the latest `main` and selectively copy the new examples.

### Action needed
- Pull the latest `main` after the update batch is merged.
- Review `docs/updates/2026-06-20.md` for a human-readable release note.
