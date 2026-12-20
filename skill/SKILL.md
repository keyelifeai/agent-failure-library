---
name: failure-library
description: Shared Git-versioned YAML failure case library for AI Agent reflection, prompt/skill regression testing, and human-gated approvals.
---

# Agent Failure Library Skill

Use this skill before starting a risky workflow or immediately after an agent task fails, partially fails, or breaks an assumption.

## Rules
1. **Check prior cases first**: run `bin/fb list --agent <carrier>` or read relevant YAML files in `cases/` before retrying a known failure class.
2. **One case per file**: create new entries with `bin/fb new --agent <carrier> --task-type <kebab-case>`.
3. **Never self-approve**: newly logged cases must start with `verification_status: pending`, `root_cause: pending_validation`, and both `approved_*` flags set to `false`.
4. **No secrets or raw private dumps**: never commit tokens, credentials, private URLs, or full transcripts. Use short structural summaries and safe pointers in `evidence`.
5. **Validate before commit**: run `bin/fb validate` and confirm exit code `0`.

## Human Approval Gate
Only a human maintainer promotes a case:
```bash
FB_APPROVER=<name> bin/fb approve <case_id> --memory
FB_APPROVER=<name> bin/fb approve <case_id> --memory --skill
```
