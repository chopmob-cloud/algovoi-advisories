# AlgoVoi security advisories

Public advisories for vulnerabilities found in AlgoVoi software and services.

We publish here rather than in the affected code repository for one reason: most of the affected services are private source, so there is no public repository to file against. A dedicated repository gives researchers and users a stable, citable URL that does not move when a product repository is renamed.

## Advisories

| Date | Advisory | Severity | Status |
|---|---|---|---|
| 2026-11-25 | [Unscreened sanctions verdict and signed compliance receipt](2026-11-25-unscreened-sanctions.md) | High | Fixed, deployed |
| 2026-12-16 | [Period cap bucket taken from the caller supplied intent timestamp](2026-12-16-period-cap-caller-timestamp.md) | High | Fixed, PyPI 0.1.1 and npm 0.1.2 published |
| 2026-12-17 | [Approval text shows integer minor units without the asset scale](2026-12-17-minor-unit-approval-text.md) | Low | Fixed, PyPI 0.1.2 and npm 0.1.3 published |

## Reporting a vulnerability

Email security@algovoi.co.uk. If you prefer a public channel, open an issue on any of our public repositories and ask for a private contact route.

We will acknowledge within two working days, tell you what we have reproduced, and give you a date for the fix. We will not publish an advisory until you have seen the text.

## Credit policy

We credit researchers by name or handle, whichever you prefer, with a link if you want one. Tell us at the time of the report:

1. The name or handle to use.
2. Whether you want it linked, and to where.
3. Whether you want a name alongside a handle, or the handle alone.
4. Any wording you would prefer we use or avoid when describing how the issue was found.

We do not publish a credit until the researcher confirms the wording. If a researcher asks not to be named, the advisory says so and names nobody.

## What an advisory contains

Each file states what was wrong, what the impact was, how it was found, the timeline in UTC, what changed, and how a reader can verify the fix themselves. Where we did not demonstrate something, the advisory says that rather than leaving it implied.

## Scope

Advisories concern AlgoVoi operated services and first party software. Third party dependency advisories are referenced by link rather than republished.

## Related

<!-- related:begin -->
Part of the AlgoVoi **security** category — [browse the security category](https://github.com/chopmob-cloud?tab=repositories&q=topic%3Asecurity).

- [`algovoi-secure-hub`](https://github.com/chopmob-cloud/algovoi-secure-hub): the self-hosted security and trust hub
- [`algovoi-substrate`](https://github.com/chopmob-cloud/algovoi-substrate): the JCS (RFC 8785) canonicalisation substrate underneath
- [`algovoi-agent-guard`](https://github.com/chopmob-cloud/algovoi-agent-guard): The budget your agent can't raise: human-signed spend mandates with offline-verifiable receipts
- [`algovoi-agent-guard-ts`](https://github.com/chopmob-cloud/algovoi-agent-guard-ts): The budget your agent can't raise - human-signed spend mandates with offline-verifiable receipts
- [`algovoi-agent-trust-bench`](https://github.com/chopmob-cloud/algovoi-agent-trust-bench): Open agentic payment security test suite for x402 agents
- [`algovoi-atb`](https://github.com/chopmob-cloud/algovoi-atb): AlgoVoi Agent Trust Bench client — run your AI agent through 166 adversarial x402 payment profiles and earn…
- [`algovoi-consensus-blocklist`](https://github.com/chopmob-cloud/algovoi-consensus-blocklist): 4-of-N on-chain consensus wallet blocklist for Algorand and VOI (algopy ARC-4)
- [`algovoi-fabric`](https://github.com/chopmob-cloud/algovoi-fabric): Security composition core for agentic commerce
<!-- related:end -->
