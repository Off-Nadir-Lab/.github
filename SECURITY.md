# Security Policy

This policy covers every public repository of Off-Nadir Lab
(including [offnadir-delta-mcp](https://github.com/Off-Nadir-Lab/offnadir-delta-mcp),
[offnadir-delta-sdk](https://github.com/Off-Nadir-Lab/offnadir-delta-sdk) and
[offnadir-delta-examples](https://github.com/Off-Nadir-Lab/offnadir-delta-examples))
and the hosted Off-Nadir Delta service at [offnadir-delta.com](https://offnadir-delta.com).

## Supported versions

| Component | Supported |
|---|---|
| Hosted service (web app, REST API, remote MCP server) | Always the current deployment |
| `offnadir-delta-mcp` (npm) | The latest release |
| `offnadir-delta` Python SDK (PyPI) | The latest release |
| Examples | The `main` branch |

Fixes are released as a new version; please upgrade to the latest release before reporting.

## Reporting a vulnerability

Please **do not open a public issue** for a security problem.

- Email **support@offnadir-lab.com** (English or Japanese), or
- use GitHub's **Report a vulnerability** (private advisory) on the affected repository.

Include what you found, how to reproduce it, and the version or URL affected.
Never include a real API key — revoke any key that was exposed.

We acknowledge reports as soon as we can, keep you updated while we fix the issue,
and credit you in the advisory if you wish.

## Safe harbour

We welcome good-faith security research. We will not pursue legal action for research
that respects user privacy, avoids service disruption and data destruction, and gives us
reasonable time to remediate before any public disclosure.

More details: [offnadir-delta.com/security](https://offnadir-delta.com/security) ·
[security.txt](https://offnadir-delta.com/.well-known/security.txt)
