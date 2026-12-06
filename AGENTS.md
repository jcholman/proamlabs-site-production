# AGENTS.md — GitHub Pages production; Alpha authorizes publication separately.

## Tool routing — Native first, TinyFish last (Alpha-accepted, 2026-12-06)

**Default routing:** Use the least privileged, most direct capable tool. TinyFish is **LAST RESORT ONLY**, not a default for GitHub operations or ordinary read-only fetching.

1. **Native connected integrations first:** GitHub for code, branches, pull requests, issues, workflow runs, release files and authorized repository mutations; other purpose-built connectors for their own services.
2. **Direct public verification second:** HTTP, DNS, TLS, web queries and documented read-only APIs for public information and delivery checks. Deployment PASS ≠ public DNS PASS ≠ HTTPS PASS ≠ human acceptance.
3. **Existing connected-browser read access next:** Inspect already-open authenticated settings only when native tools do not expose them; prefer no UI control or writes.
4. **Human-guided manual operations for fragile or consequential interfaces:** In particular, protect Bluehost mail and staging records; inspect the exact target and verify post-change readback.
5. **TinyFish only when an actual browser interaction cannot be completed through the above methods:** e.g., indispensable navigation, clicking, form submission or qualifying interactive page state. Explain the gap, scope the action tightly, verify authentication, avoid unnecessary credits and do not retry destructive UI operations blindly.

**Governance:** Alpha retains authority for consequential changes and releases. Capability != Authorization. Protect the House. Trust, but Verify. Preserve source provenance, protected environments and privacy boundaries. Use evidence statuses VERIFIED / NOT VERIFIED / PARTIAL / FAILED / DEFERRED where appropriate; document relevant change receipts and independent readback.

This is repository guidance, not a universal ChatGPT setting. The matching short rule belongs in the Clarity project instructions for conversation-level continuity. Canonical extended example: [proam-labs-demos/AGENTS.md](https://github.com/jcholman/proam-labs-demos/blob/main/AGENTS.md).

## Repository-specific boundaries

- `proamlabs.org` is the public website; changes are consequential external releases.
- Prefer production-source-sha.txt source pin update via a reviewed PR for accepted releases; never silently promote staging.
- GitHub Actions success alone cannot qualify DNS, TLS, browser delivery or final human acceptance.
- DNS, Pages domain or certificate settings and Bluehost email are independent governed operations; no incidental changes.
