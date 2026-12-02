# Security Policy

Pocket Option API handles a **session identifier** (and related account
credentials) that unlocks real trading actions on a live platform. Handle any
report involving credentials, session data, or account access with extra care.

## Supported versions

Security fixes are provided for the latest released version of
`pocket_trader` (the PyPI package name is `pocket-trader`). Older releases are
not patched. For a production deployment, always pin the exact commit or
release you deploy against.

| Version            | Supported          |
| ------------------ | ------------------ |
| `pocket-trader` 2.0.x | :white_check_mark: |
| `< 2.0`            | :x:                |

## Reporting a vulnerability

**Do not open a public issue for a security vulnerability.**

Report it privately through GitHub's **Security Advisories** workflow:

1. Go to the repository's **Security** tab.
2. Click **Report a vulnerability** (Advisories).
3. Describe the issue, including:
   - the affected version(s) and commit;
   - steps to reproduce;
   - the impact, and whether credentials or live account access are involved.
4. If you can, avoid including live credentials in the report. Redact session
   values if they are required for reproduction.

Reports are acknowledged within a few working days and updated as progress is
made. Please allow time for a fix to be prepared before you disclose the
vulnerability publicly.

## What we consider in scope

- Credential leakage, mishandling, or accidental logging of `session` / `uid`
  or derived auth material.
- Untrusted-input issues in inbound event parsing (for example, malformed
  payloads causing unsafe behavior).
- Anything that would allow code to bypass the platform's own safety controls
  or terms of service in a way that harms other users.

## Safe use notes

- Never commit `.env` files or session identifiers.
- Session values are secrets specific to your account; do not share them.
- This is unofficial educational tooling. Use it only on accounts you control,
  at your own risk, and in compliance with the platform's terms of service and
  local law.

---

[📡 free trading signals — daily picks](https://194-242-56-10.sslip.io/m/gh)
