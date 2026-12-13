# Security policy

## Reporting a vulnerability

Please use GitHub's private vulnerability reporting:

https://github.com/kizenY/float-assistant/security/advisories/new

Do not open a public issue containing secrets, personal data, chat IDs, voice samples, or a working exploit.

Include:

- affected component (desktop, float-mcp, plugin, relay, mobile);
- reproduction steps;
- impact and required attacker position;
- a suggested fix, if you have one.

There is no bug bounty at this stage. We will acknowledge reports in good faith and credit reporters who want credit.

## Scope

High-value areas:

- local HTTP/MCP bridge authentication and loopback binding;
- relay pairing, device tokens, TLS, and origin checks;
- plugin/extension trust and capability boundaries;
- voice sample storage, deletion, and consent;
- secret handling in onboarding and logs;
- prompt/tool injection from untrusted content.

## Design-stage expectations

This repository currently contains design documents, not a supported release. Do not deploy the reference prototype to an untrusted network without TLS, pairing, and a threat-model review.

## Disclosure

We prefer coordinated disclosure. We will publish an advisory after a fix or mitigation is available.
