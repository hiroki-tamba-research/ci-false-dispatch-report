# Self-Reproducing False Dispatch in AI-Assisted CI/CD: A Case Study of Substring-Match Trigger Design

**Author:** Hiroki Tamba  
**ORCID:** [0009-0004-7635-0741](https://orcid.org/0009-0004-7635-0741)  
**Affiliation:** Tamba Research Academy  
**Date:** 2026-06-11  
**License:** CC-BY-NC-ND-4.0 (commercial use requires separate written license; contact: contact@tamba-research.academy)

## Abstract

This report documents a self-reproducing false-dispatch vulnerability in the `claude.yml` GitHub Actions workflow used by `anthropics/claude-code`. The workflow's trigger condition employs `contains(github.event.comment.body, '@claude')` — a case-insensitive substring match that fires on any occurrence of the character sequence `@claude` in a comment body, including quoted text, code blocks, and unrelated handles such as `@ClaudeDevs`. The bug report itself constitutes a reproduction case: filing the issue triggered the workflow on its own body text. This report establishes a timestamped, DOI-citable record of the vulnerability before any silent remediation, and situates the finding within broader AI governance concerns regarding transparency obligations for AI-integrated development infrastructure.

## 1. Observed Behavior

On 2026-06-10T02:05:38Z, the author posted a comment on [anthropics/claude-code#66273](https://github.com/anthropics/claude-code/issues/66273#issuecomment-4665793901) containing quoted text that referenced `@ClaudeDevs` (the official Anthropic account). Four seconds later, the `claude.yml` workflow dispatched a run:

| Time (UTC) | Event |
|---|---|
| 02:05:38 | Comment posted (contains `@ClaudeDevs` in quoted text) |
| 02:05:42 | `claude.yml` triggered (`issue_comment` → `contains(body, '@claude')` matched) |
| 02:06:10 | Run failed at "Run Claude Code" step (28s) |

- **Triggered run:** [#191875](https://github.com/anthropics/claude-code/actions/runs/27248271841) — conclusion: failure, duration: 28s
- **Action:** `anthropics/claude-code-action@v1`, model: `claude-sonnet-4-5-20250929`

The failure occurred at the `claude-code-action` execution step, after the workflow had already consumed CI resources (checkout, environment setup). External contributors lack the write access required for the action to succeed, making every false trigger a guaranteed-to-fail run.

## 2. Root Cause

The trigger condition in `.github/workflows/claude.yml` (current `main` as of 2026-06-10):

```yaml
if: |
  (github.event_name == 'issue_comment' && contains(github.event.comment.body, '@claude')) ||
  ...
```

GitHub Actions' `contains()` function is a [case-insensitive substring match](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/evaluate-expressions-in-a-workflow#contains). It does not parse `@mentions` — it matches the literal character sequence anywhere in the string body. Consequently:

| Input | Matches | Intended? |
|---|---|---|
| `@claude` | Yes | Yes |
| `@Claude` | Yes | Yes (probably) |
| `@ClaudeDevs` | Yes | **No** — incidental substring |
| `@claude-code` | Yes | **No** — different handle |
| `` `@claude` `` in code block | Yes | **No** — code, not mention |
| `mailto:claude@example.com` | Yes | **No** — email address |
| `> @claude said...` (blockquote) | Yes | **No** — quoted text |

## 3. Self-Reproduction

The bug report itself ([#66773](https://github.com/anthropics/claude-code/issues/66773)) constitutes a live reproduction case. The issue body contains `@claude` in technical context (describing the trigger condition), which caused the workflow to fire on issue creation:

- **Self-triggered run:** [27249209607](https://github.com/anthropics/claude-code/actions/runs/27249209607) — dispatched on the issue body
- **Author's comment confirming self-reproduction:** posted in [#66773](https://github.com/anthropics/claude-code/issues/66773)

This self-reproducing property means that any technical discussion of the bug that references the trigger string in a non-defanged form will itself trigger the workflow — a recursive failure mode.

## 4. Canonical Status

Issue [#66856](https://github.com/anthropics/claude-code/issues/66856) ("[Bug] Tool trigger sensitivity requires tuning") was filed separately and references #66773 as a duplicate, indicating the issue has been recognized as canonical within the repository's issue tracker.

## 5. Suggested Remediation

Four options were proposed in the original issue, in increasing precision:

1. **Word-boundary regex** — a preliminary step running `\b@claude\b` and setting an output.
2. **Markdown-aware mention parsing** — distinguishing true mentions from quoted/code-block occurrences.
3. **Actor filter** — adding `author_association` checks to skip comments from users who cannot invoke the bot (e.g., `NONE`, `FIRST_TIME_CONTRIBUTOR`).
4. **Combination** — actor filter + word-boundary regex.

## 6. Governance Implications

### 6.1 Transparency and Silent Remediation

This deposit establishes a DOI-timestamped record of the vulnerability. Should the workflow be modified without acknowledgment in the issue thread, the git diff between the pre-fix and post-fix workflow file — correlated against the absence of any response on #66773 — would constitute a concrete, verifiable instance of silent remediation.

This pattern is directly relevant to the concerns raised in the author's submission to the European Commission's targeted consultation on Article 6 high-risk classification under the EU AI Act (Tamba, 2026a). That submission argues that intended-purpose-anchored classification ossifies because deployed behavior drifts from declared specifications — and that silent modifications to AI-integrated systems, without transparent disclosure to affected parties, represent a structural governance gap. A CI/CD workflow that silently changes how an AI agent is invoked in a public repository exemplifies the class of undisclosed behavioral modification that the adaptive classification framework is designed to address.

### 6.2 AI-Integrated Infrastructure as Governance Surface

The `claude.yml` workflow is not merely a CI convenience — it is the mechanism by which an AI agent (`claude-code-action`) is granted write access to a public repository's issue responses. The trigger condition determines *when* the AI agent acts. A false-trigger vulnerability in this surface means:

- **Resource waste:** guaranteed-to-fail runs consume CI minutes and generate confusing failure notifications for external contributors.
- **Latent escalation risk:** if the permission gate (external contributor → write access) were ever loosened, the AI agent would respond to unintended triggers, producing unsolicited automated responses on issues where human analysis is expected.
- **Observer interference:** external contributors who quote `@claude`-prefixed strings in technical analysis (as in the author's evidence submission on #66273) inadvertently invoke the automation, creating a chilling effect on detailed bug reporting.

### 6.3 Cross-Reference to Related Findings

This report is part of a series of empirical observations on AI tool governance:

- **Non-determinism in LLM-as-Judge graders** (Tamba, 2026b): LLM-judge components in evaluation harnesses produce non-reproducible results even at temperature=0, documented in Japan AISI's `aisev` and subsequently addressed in UK AISI's Inspect AI framework (#4170, merged 2026-06-10).
- **Asymmetric skepticism and false-completion** (Tamba, 2026c): Structured reproduction tests of Claude Code behavioral patterns, including compensation language in model thinking traces and memory-dependent deference bias.
- **Observer-Aware Red-Teaming Protocol** (Tamba, 2026d): A methodology note for detecting test-recognition compensation in conversational AI systems, motivated by the observation that systems under evaluation may adjust behavior when they detect they are being tested.
- **Per-response model identity disclosure** (Tamba, 2026e): Cross-vendor comparison showing Google Gemini API returns served-model identity in every response while Anthropic Claude API returns no equivalent field — demonstrating that routing transparency is technically feasible and its absence is a design choice.
- **EU AI Act Article 6 classification** (Tamba, 2026a): Position paper arguing that static, intended-purpose-anchored high-risk classification risks ageing before it applies, submitted to the European Commission's targeted consultation (Contribution ID: `c15e467b-355c-42e6-8a0e-1664871c808f`).

## 7. Evidence Preservation

All evidence referenced in this report is publicly accessible as of the deposit date:

| Artifact | URL | Status (2026-06-11) |
|---|---|---|
| Issue #66773 | https://github.com/anthropics/claude-code/issues/66773 | Open |
| Triggered run #191875 | https://github.com/anthropics/claude-code/actions/runs/27248271841 | Failed |
| Self-triggered run | https://github.com/anthropics/claude-code/actions/runs/27249209607 | Failed |
| Triggering comment on #66273 | https://github.com/anthropics/claude-code/issues/66273#issuecomment-4665793901 | Public |
| Duplicate reference #66856 | https://github.com/anthropics/claude-code/issues/66856 | Open |
| Workflow file (`claude.yml`) | `.github/workflows/claude.yml` on `main` | Current as of 2026-06-10 |

## References

- Tamba, H. (2026a). *Adaptive over Static: Why Article 6 Classification Risks Ageing Before It Applies*. Zenodo. https://doi.org/10.5281/zenodo.20605168
- Tamba, H. (2026b). *Non-determinism in LLM-as-Judge Graders: An Empirical Reproducibility Note*. Zenodo. https://doi.org/10.5281/zenodo.20581782
- Tamba, H. (2026c). *Reproduction Test Report: Claude Code Issue #66273 — Self-favoring Asymmetric Skepticism, Unstable Calibration, and False-Completion Claim*. Zenodo. https://doi.org/10.5281/zenodo.20609109
- Tamba, H. (2026d). *An Observer-Aware Red-Teaming Protocol for Conversational AI: Detecting Test-Recognition Compensation, Memory-Dependent Deference, and False-Completion*. Zenodo. https://doi.org/10.5281/zenodo.20612989
- Tamba, H. (2026e). *Per-Response Model Identity Disclosure in Frontier AI APIs: Cross-Vendor Comparison Data (June 2026)*. GitHub. https://github.com/hiroki-tamba-research/model-routing-transparency
