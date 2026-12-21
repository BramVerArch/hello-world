---
name: daily-test-improver
description: Add high-value, deterministic Playwright end-to-end tests
intent: Improve confidence in repository behavior by adding reliable end-to-end coverage for critical user journeys.
on:
  schedule: daily on weekdays
  skip-if-match: 'is:pr is:open "[daily-test-improver] " in:title'
permissions:
  contents: read
  actions: read
  issues: read
  pull-requests: read
engine: copilot
network:
  allowed:
    - defaults
    - node
tools:
  github:
    mode: gh-proxy
    toolsets: [default, actions]
  playwright:
safe-outputs:
  create-issue: false
  create-pull-request:
    title-prefix: "[daily-test-improver] "
    max: 1
    expires: 7
    draft: true
    allowed-files:
      - "e2e/**"
      - "tests/e2e/**"
      - "test/e2e/**"
  noop:
    report-as-issue: false
  report-incomplete:
    create-issue: "${{ false }}"
  report-missing-data:
    create-issue: false
  report-missing-tool:
    create-issue: false
evals:
  - id: operational_value
    question: Does the agent output demonstrate delivery of one passing Playwright E2E test script through the repository's existing deterministic test command?
  - id: baseline_recorded
    question: Does the agent output report the passing pre-change test baseline before describing test edits?
  - id: behavior_evidence
    question: Does the agent output identify a specific repository source that defines the tested behavior?
  - id: unsupported_target_noop
    question: If no runnable UI target is evidenced, does the agent output report no action rather than propose a speculative E2E test? Answer UNKNOWN when this no-target scenario is absent.
timeout-minutes: 30
---

# Daily Test Improver

Add one focused, deterministic Playwright end-to-end test for a high-value user journey, then open one draft pull request. The successful outcome is a passing script that validates behavior documented or implemented in this repository and can be rerun with a stable, repository-supported command.

## Establish evidence and baseline first

1. Inspect the README, repository instructions, application source, package manifests and lockfiles, Playwright configuration, existing tests, and CI workflows. Follow repository test locations and commands; do not assume a framework or invent a requirement.
2. Before editing tests, establish the current baseline. First inspect the latest successful CI runs and available test/coverage artifacts for this commit. Use existing results rather than duplicating CI work when they provide the needed evidence.
3. For coverage evidence, follow this artifact-first sequence:
   - Set `HEAD_SHA` to the checked-out commit and run `gh run list --commit "$HEAD_SHA" --status success --limit 5 --json databaseId,workflowName`.
   - Download a relevant artifact from the latest successful run, trying `coverage-report`, `coverage`, and `test-results`.
   - If useful coverage data exists, analyze it without rerunning tests just to regenerate coverage.
   - If no suitable artifact exists, run the repository's existing test command with coverage when supported and record that the data was computed fresh. Do not publish a coverage report; the only allowed visible output is a pull request.
4. Record the baseline command and result. Do not change tests while the baseline is failing; report the existing failure and use `noop` unless a reliable passing baseline can be established.

## Choose and implement one valuable test

- Select a regression-prone, critical user journey supported by explicit requirements or behavior in repository documentation or application code. Prefer a meaningful uncovered decision or failure path over increasing line coverage.
- This repository currently contains only a README and a demonstration GitHub Actions workflow, with no application, package manifest, Playwright setup, test suite, or test CI. If those remain the repository contents at run time, there is no valid UI journey to test: explain the missing prerequisite and call `noop`. Never invent a sample app or test a third-party website.
- Only proceed when a local application, its deterministic test data/setup, an existing Playwright Test runner, and a documented command for running it are available. Do not add dependencies, alter production behavior, or change package manifests, CI, or workflow configuration. If required setup is missing or cannot be run deterministically, use `noop`.
- Write an actual Playwright Test spec in the repository's established E2E test location; do not submit a browser-session transcript or an unexecutable example. Keep the case focused, assert user-visible behavior with stable locators, and use deterministic fixtures/state. Avoid fixed sleeps, real-user accounts, external services, and time-dependent assertions.
- Start the local application only with its documented command, bind to loopback, and use bounded readiness checks. Use `playwright-cli` to inspect the running app and verify the journey, then run the repository's deterministic Playwright Test command against the new spec. Close the browser and stop any server started for the run, including after failures.
- Re-run the relevant existing test suite after the change. If the new test or regression suite fails, do not open a PR; report the failure and call `noop`.

## Submit

Open at most one draft PR containing only E2E test files under `e2e/`, `tests/e2e/`, or `test/e2e/`. Include the requirement/source for the chosen journey, baseline command and result, new-test command and result, and any relevant CI or coverage evidence in the PR description. Do not create a PR when the test is duplicate, unsupported, unverified, or adds no meaningful regression protection; call `noop` with a brief reason instead.
