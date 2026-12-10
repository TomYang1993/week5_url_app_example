# URL shortener reference: preserve teaching value before considering revival

Review date: 2026-12-10 (UTC)

<!-- factory-inactive-repo-design:v1 -->

## What the repository does

This Rails application demonstrates authenticated link management, slug redirects, visit counts, and a step-by-step learning guide. The [README](https://github.com/TomYang1993/week5_url_app_example/blob/7bdcd2471a167bbe4bd5f370b29fe6d8c3315461/README.md) explicitly calls it an older completed reference for learners, not a current production service.

## Current state and inactivity

- Latest default-branch commit and last development commit: [7bdcd24, “refreshed readme”](https://github.com/TomYang1993/week5_url_app_example/commit/7bdcd2471a167bbe4bd5f370b29fe6d8c3315461), 2016-02-04 22:01:57 UTC. Its diff refreshes the README and removes the old cheatsheet.
- Inactivity: **3,962 full days**. `master` is the only branch. This non-workflow documentation commit counts as development activity under this review's rule; only proven workflow-generated design commits are excluded, and none were found.
- GitHub identifies this as an original repository, not a fork. Its teaching history includes imported material, which does not itself establish a current upstream maintenance relationship.
- The source includes controllers, models, routes, migrations, views, and RSpec files. A stable historical learning reference is an evidence-backed interpretation. Whether it is deployed or used by learners today is unknown.

## Outstanding work, CI, and dependency signals

- Open issues: 0. Open PRs: 0. No published GitHub releases were returned. There are no unresolved tracked items to rank, and no recent local issue/PR/release activity was visible.
- Default-branch Actions runs: 0; head check runs: 0; commit statuses: 0. No CI configuration was found. Controller spec files are scaffolds; the [Link specs](https://github.com/TomYang1993/week5_url_app_example/blob/7bdcd2471a167bbe4bd5f370b29fe6d8c3315461/spec/models/link_spec.rb) cover protocol stripping and visit counts, not a full redirect/authentication contract.
- The [Gemfile](https://github.com/TomYang1993/week5_url_app_example/blob/7bdcd2471a167bbe4bd5f370b29fe6d8c3315461/Gemfile) and [lockfile](https://github.com/TomYang1993/week5_url_app_example/blob/7bdcd2471a167bbe4bd5f370b29fe6d8c3315461/Gemfile.lock) pin Rails 4.1.1; the lockfile records Devise 3.2.4, mysql2 0.3.16, and pg 0.17.1. No Dependabot/Renovate configuration or dependency-maintenance PR was found.
- Current support and advisory applicability are **unverified**; these version observations are not a vulnerability finding or a reason for blind upgrades. Dependencies were not installed or resolved. No full security audit, live deployment inspection, build, or test run occurred.
- Static behavior needing a decision before revival: the [model](https://github.com/TomYang1993/week5_url_app_example/blob/7bdcd2471a167bbe4bd5f370b29fe6d8c3315461/app/models/link.rb) removes both URL schemes, and the [visit controller](https://github.com/TomYang1993/week5_url_app_example/blob/7bdcd2471a167bbe4bd5f370b29fe6d8c3315461/app/controllers/visits_controller.rb) prefixes redirects with HTTP and records visitor IP addresses. The [update action](https://github.com/TomYang1993/week5_url_app_example/blob/7bdcd2471a167bbe4bd5f370b29fe6d8c3315461/app/controllers/links_controller.rb) normalizes after persistence. These are source observations, not runtime reproductions or exploit claims.

## Recommended direction

Prefer **documentation work**: preserve the historical reference and clearly separate it from a supported runnable service. This aligns with the README and avoids erasing teaching context in a large modernization effort.

Alternative: targeted maintenance if the owner confirms current users or a live service. A production revival requires explicit redirect, privacy, runtime, and ownership decisions before dependency migration. Inactivity alone does not justify archive.

## Proposed next steps and design

### Now: define the reference boundary (1–2 hours)

1. Confirm whether any deployment or downstream learner workflow depends on this repository.
2. Propose a historical-reference status note and a feature map from users to links to visits. Distinguish old setup instructions from currently validated ones.
3. Record open decisions about HTTPS preservation, malformed destinations, slug collisions, update persistence, and visit-data retention.

Acceptance: the reader can identify intended use and knows setup and production behavior have not been validated. The original tutorial and application remain intact.

### Next: only if renewed use is approved (2–4 days for characterization and a migration design)

1. Specify acceptance cases for owner-scoped link CRUD, absent/foreign link access, unique slugs, unknown-slug responses, and visit accounting.
2. Design destination validation that preserves an approved HTTP/HTTPS scheme and handles creation and update consistently. Decide whether visitor IP storage is necessary and define retention before collecting real traffic.
3. Inventory authoritative Ruby/Rails support and advisory evidence, then propose incremental migration boundaries with database/rollback requirements. Do not choose upgrade targets from age alone.
4. Propose isolated, synthetic-data characterization checks and an explicit supported environment in a separate authorized change.

Acceptance: a separate design covers those cases, runtime/database choices, and privacy policy; runtime claims require actual validation at that later stage. Risks include behavior changes to tutorial examples, database migration cost, personal-data handling, and assuming old gems resolve on a current machine.

### Optional

If the goal is teaching modern Rails, compare creating a separate modern example with rewriting this historical one. Archive is optional only after the owner confirms the reference has no continuing value.

## Owner decisions and evidence

- Is this still a learning reference, or is there a current service to maintain?
- Should a modern example live separately so the historical tutorial stays coherent?
- Are visit IP addresses needed, and who owns retention and service maintenance?

Evidence: [source tree](https://github.com/TomYang1993/week5_url_app_example/tree/7bdcd2471a167bbe4bd5f370b29fe6d8c3315461), [routes](https://github.com/TomYang1993/week5_url_app_example/blob/7bdcd2471a167bbe4bd5f370b29fe6d8c3315461/config/routes.rb), [issue feed](https://github.com/TomYang1993/week5_url_app_example/issues), [PR feed](https://github.com/TomYang1993/week5_url_app_example/pulls), [Actions](https://github.com/TomYang1993/week5_url_app_example/actions), and the pinned files above. Counts reflect the review snapshot before this proposal.

This PR is design/documentation only with no implementation changes. No repository-provided code, automation, build, or tests were executed.
