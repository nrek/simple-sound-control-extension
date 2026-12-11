# AI Disclosures

Simple Sound Control is human-directed software built with AI-assisted development tools. The human
maintainer owns the product decisions, audio behavior rules, architecture, security boundaries, and
final release judgment. AI assistance is used to reduce the time spent on routine execution, not to
replace human responsibility for the parts of the extension that require Web Audio knowledge,
browser-platform reasoning, or risk judgment.

This document describes responsibility and decision ownership. It is not a line-by-line authorship
ledger: AI tools may generate, transform, or suggest code inside a human-owned area, but the human
maintainer defines the behavior, reviews the result, and remains accountable for accepting it.

## Human responsibility

The human maintainer is responsible for the following parts of the project.

### Product direction and domain interpretation

- Choosing which volume-control problems the extension should solve and which features belong in a
  small, ad-free, local-only popup.
- Translating browser audio platform behavior into product rules, including per-tab versus
  per-origin persistence, gain limits, preset semantics, and when a page must be treated as
  unsupported (internal URLs, extension stores, PDF viewers).
- Deciding the permission set and justifying each permission against real site behavior.

### Complex functional areas

The human maintainer owns the design, invariants, acceptance criteria, and final review for the
functional core, including:

- `src/content.js`: media-element discovery, shadow-DOM observation, Web Audio gain routing above
  100%, and fallback behavior when gain routing is unavailable.
- `src/background.js`: storage resolution order, toolbar state, tab lifecycle handling, and Tab
  Capture orchestration.
- `src/offscreen.js` and `src/offscreen.html`: the Chrome Tab Capture audio graph
  (`MediaStreamSource -> GainNode -> destination`) and its lifecycle.
- Audio policy modules (capture-level, pin, and related policies) where site-specific behavior
  (Meet, MSE streams) requires deliberate handling.
- The Chrome/Firefox split: manifest templates under `manifests/` and the behavior differences the
  build must preserve or strip.

AI tools may assist with implementation inside these files, but they do not independently define
the rules above. The human maintainer decides the intended behavior, resolves ambiguity, evaluates
tradeoffs, and accepts or rejects the implementation.

### Privacy, security, and architecture

- Establishing the local-only privacy model: no accounts, no telemetry, no third-party analytics,
  and all state in `chrome.storage.local` on the user's machine.
- Deciding that Tab Capture is an optional, user-enabled permission rather than a default.
- Defining host-permission scope and the reasons it exists.

### User experience, quality bar, and release approval

- Defining the popup workflows, settings, themes, saved-state lists, and toolbar indicator rules.
- Reviewing all code changes. Code review is performed by the human maintainer for every change,
  whether the change was written by a human or with AI assistance.
- Reviewing builds for both browsers, deciding when the extension is ready, and approving store
  releases.

## AI-assisted execution

AI assistance is used primarily for repeatable, mechanical, or high-volume work performed within
human-defined constraints.

### Routine implementation

- Scaffolding popup markup, settings plumbing, and repetitive storage-access code from an
  established pattern.
- Applying mechanical refactors, naming changes, syntax formatting, and consistency passes across
  files.
- Producing first-pass build-script and manifest-template changes after the expected output for
  each browser has been specified.

### Testing and QA support

- Expanding manual test checklists and regression cases from human-defined invariants.
- Running builds, comparing generated `dist/` trees, and locating likely inconsistencies between
  the Chrome and Firefox load-outs.
- Checking repeated edge cases such as restricted pages, missing media elements, and permission
  denial paths.

Passing automation is evidence, not final authority. The human maintainer decides whether behavior
is correct for the product.

### Documentation and maintenance

- Drafting and restructuring documentation from confirmed project behavior.
- Producing changelog entries, release checklists, and other repetitive maintenance material.

## Execution layers

Work follows a human-controlled sequence:

1. **Human intent:** the maintainer defines the user problem, constraints, and expected outcome.
2. **Human functional design:** audio behavior rules, invariants, permission boundaries, and
   acceptance criteria are established before routine implementation is delegated.
3. **AI-assisted execution:** AI tools may scaffold, implement repetitive code, perform mechanical
   changes, or propose a solution inside those boundaries.
4. **Automated verification:** builds and focused diagnostics exercise the implementation.
5. **Human review:** the maintainer reviews every change for behavior, security, platform
   correctness, and usability.
6. **Human release decision:** only the maintainer accepts the change and decides whether it ships.

When a task moves from routine execution into audio behavior, permissions, privacy, or
architecture, responsibility returns to the human decision layer. AI output is treated as a
proposal until it has been reviewed and accepted.

## Runtime boundary

AI assistance is part of the development process, not a runtime feature of the extension. Simple
Sound Control contains no AI model, makes no network requests to AI services, and sends no page
content, audio, or settings anywhere. All volume logic is deterministic local code, and all data
stays in extension storage on the user's machine.

---

*Owner: Craft & Logic. Last reviewed: 2026-12-10.*
