# Self-Reproducing False Dispatch in AI-Assisted CI/CD

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.PLACEHOLDER.svg)](https://doi.org/10.5281/zenodo.PLACEHOLDER)
[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC_BY--NC--ND_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-nd/4.0/)

Technical report documenting a self-reproducing false-dispatch vulnerability in the `claude.yml` GitHub Actions workflow used by [`anthropics/claude-code`](https://github.com/anthropics/claude-code).

## Summary

The workflow trigger `contains(github.event.comment.body, '@claude')` is a case-insensitive substring match that fires on quoted text, code blocks, and unrelated handles (e.g., `@ClaudeDevs`). The bug report ([#66773](https://github.com/anthropics/claude-code/issues/66773)) is itself a reproduction case.

This deposit establishes a DOI-timestamped record before any silent remediation and cross-references the author's [EU AI Act Article 6 consultation submission](https://doi.org/10.5281/zenodo.20605168) on transparency obligations for AI-integrated infrastructure.

## Files

- [`report.md`](report.md) — Full technical report with governance analysis and cross-references

## Related Work

- [EU AI Act Art. 6 Position Paper](https://doi.org/10.5281/zenodo.20605168)
- [LLM-as-Judge Non-determinism](https://doi.org/10.5281/zenodo.20581782)
- [Claude Code #66273 Reproduction Report](https://doi.org/10.5281/zenodo.20609109)
- [Observer-Aware Red-Teaming Protocol](https://doi.org/10.5281/zenodo.20612989)
- [Model Routing Transparency Dataset](https://github.com/hiroki-tamba-research/model-routing-transparency)

## Author

**Hiroki Tamba** — [ORCID 0009-0004-7635-0741](https://orcid.org/0009-0004-7635-0741)

## License

This work is licensed under [CC-BY-NC-ND-4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).

For commercial use, derivative works, integration into commercial products, or inclusion in training datasets, a separate written license is required. Contact: contact@tamba-research.academy

This work is reserved against TDM per EU DSM Directive Article 4(3). See `.well-known/tdmrep.json`.
