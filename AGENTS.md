# agentes.chat contributor notes

Read [CLAUDE.md](CLAUDE.md) for the engineering rules and [CONTRIBUTING.md](CONTRIBUTING.md)
for the normal development and validation workflow.

## Vite development server security

- Keep the web and desktop development servers on loopback. Never expose them through a public
  tunnel, reverse proxy or port forward, or bind them to all interfaces with `--host`.
- Keep the resolved Vite and Rolldown versions patched in `bun.lock`; for
  [CVE-2026-140097](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7),
  the 8.3 line needs Vite 8.3.7 or later with Rolldown 1.2.17 or later.
- Use the built assets via the supported server or container for shared environments, not
  `vite` or `vite preview`. Do not use production credentials in local development.
