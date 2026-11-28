---
trigger: always_on
description: "Security requirements for identities, APIs, devices, secrets, data, and physical control."
---
# Security

- Prioritize security over convenience and shorter code. Deny by default. Enforce authentication, roles, account approval, and object/device ownership on the server for each protected API, subscription, download, and mutation. Client visibility is not authorization.
- Validate token signature, allowlisted algorithm, expiry, issuer, and audience; define rotation, revocation, and logout. Use maintained password hashing such as Argon2id. Rate-limit authentication, reset, export, ingestion, and command paths. Never log credentials, tokens, or sensitive personal data.
- Require unique environment-provided secrets without working fallback credentials. Later configuration may contain non-secret placeholders only. Client bundles/public build variables are public. Use OS-protected mobile token storage. Never persist browser session tokens in localStorage; plan HttpOnly, Secure, SameSite cookies and CSRF protection where relevant.
- Require HTTPS/WSS and authenticated MQTTS with certificate verification outside isolated local development. MQTT devices need distinct identities and least-privilege topic ACLs. Prohibit anonymous/unrestricted broker access; never ship database or broker administrative credentials to clients.
- Validate payload shape, size, finite numbers, physical ranges, timestamps, and identifiers at trust boundaries. Use parameterized database access, least-privilege accounts, bounded queries, and controlled uploads. Minimize personal data; define retention, audit trails, and access-controlled backups.
- For browser access, allowlist origins; never combine credentialed CORS and wildcard origins. Escape untrusted rendering and avoid raw HTML. Restrict user-supplied outbound URLs and file paths.
- Reconcile telemetry idempotently; persist transactionally before acknowledgment. Define duplicate, out-of-order, replay, and stale-data handling. Fail closed for invalid/missing safety inputs; network availability must not replace device-side interlocks.
- Physical actuation requires independently validated firmware gates and explicit operational authorization. Do not trigger relays, pumps, motors, valves, or auto-drain during software QA.
- During implementation, choose supported compatible dependency versions, review advisories, and add reproducible builds/lockfiles. Do not execute unknown upstream installers/scripts. Review skill updates for access, exfiltration, destructive behavior, and licenses.
- Define negative authorization and abuse-case tests alongside happy paths. These requirements do not prove that an unimplemented system is secure.
