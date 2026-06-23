# Runbook — Privacy boundary for public portfolio

## Allowed

- high-level component names;
- sanitized architecture diagrams;
- job categories and operational patterns;
- fake snippets and placeholders;
- generic examples of runbook structure;
- lessons learned without personal data.

## Not allowed

- secrets, tokens, OAuth stores, private keys or `.env` values;
- raw chat transcripts;
- personal memory dumps;
- exact internal paths or hostnames;
- private IP maps or service URLs;
- health, finance, family, employer-confidential or personal usage data;
- logs with identifiers.

## Review process before publishing

1. Search the repo for sensitive-looking strings.
2. Validate diagrams and Markdown render correctly.
3. Replace paths, hostnames and IDs with placeholders.
4. Confirm snippets are fake/sanitized.
5. Publish only after human review.
