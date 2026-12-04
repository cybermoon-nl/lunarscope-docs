# ADR-006: Security of the agent and master channel

**Status:** Accepted. Core (HTTPS, TLS 1.3, API key per agent, timestamp): 2026-09-19 (research SQ4), design document 2026-10-17. Changed while building: Caddy does the TLS (2026-11-16), key stored as SHA-256 (2026-11-04), one-time install links (2026-11-16), rate limiting (master 0.11.0, 2026-11-30).

## Context

Agents send security findings of customer servers over the internet to the
master, and receive their configuration from it. Threats considered
(research SQ4.1, design document section 5):

- someone reads or changes the traffic (man in the middle),
- someone sends fake results or guesses an API key,
- someone records a valid request and sends it again (replay),
- someone steals the master's database and reads the keys,
- someone floods the master.

Constraints: the customer is an SMB without IT staff. No certificate
authority to run, nothing to configure per server by hand, and the agent
must be installable in minutes (project plan: set-up under 2 hours).

## Options considered

Transport and authentication (research SQ4):

| Option | Pros | Cons |
|--------|------|------|
| **HTTPS (TLS 1.3 only) + API key per agent + timestamp (chosen)** | Standard tooling, passes firewalls on 443, keys can be revoked one agent at a time, no CA to run. Telegraf and Netdata do the same (showroom) | Authentication is a bearer secret; whoever has the key can speak as that agent |
| Mutual TLS | Strongest authentication | Needs our own CA, a certificate per agent at install, and rotation when they expire |
| JWT with expiry | Carries fine-grained permissions | Token issuing and refresh for an agent that only ever writes results: no gain over a key |
| Own encrypted protocol (like Wazuh's, port 1514) | Full control | Breaks standard TLS tooling and reverse proxies, and is a lot of work; research ties it to Wazuh's high knowledge requirement |
| HTTP without TLS | Simplest | Not acceptable for a security product |
| TLS 1.2 and 1.3 | Works with older clients | Older ciphers; NIST SP 800-52 Rev. 2 prefers 1.3. Only our own agent talks to the API, so nobody needs 1.2 |

How the key is stored (as built, [step 26](../phase-3-lunarscope-master/step-26-api-key-validation.md)):

| Option | Pros | Cons |
|--------|------|------|
| **SHA-256 of the key (chosen)** | The key is 256 random bits, so it cannot be guessed however fast the hash is. Lookup by hash is one indexed query. Cheap per request (an agent sends one request per finding) | A fast hash is unsuitable for passwords. Only right because the key is random and long |
| bcrypt or Argon2 (as in the design document) | Standard for passwords | Costs tens of ms on every request; gives an attacker a cheap way to load the CPU with garbage keys; a salted hash cannot be looked up directly |

Where TLS ends:

| Option | Pros | Cons |
|--------|------|------|
| **Caddy in front of the master (chosen, D9)** | Gets and renews Let's Encrypt certificates itself, adds security headers. The master listens on `127.0.0.1` only | One more component to install and keep updated |
| TLS inside the master with certbot (design document 5.5) | One process | TLS and certificate code and renewal in our binary |

How an agent gets its key:

| Option | Pros | Cons |
|--------|------|------|
| **One-time install link (chosen)** | "Add server" in the dashboard shows one command; the link works once and for 1 hour; the master stores only the SHA-256 of the link; the new key is created when the link is used | `curl ... \| sudo bash`: a stolen link in its first hour gives an attacker a registered agent. Accepted, see test report open point 5 |
| Admin copies a key by hand into `config.toml` | No download script | Error-prone; the key would pass through chat or mail |

## Criteria and how the options scored

| Threat | Measure | Tested how |
|--------|---------|------------|
| Reading or changing traffic | TLS 1.3 only: Caddy `protocols tls1.3`; the agent sets `tls_version_min` 1.3, verifies the certificate with the system store and accepts `http://` only for localhost | Live: agent refuses an unknown CA (`UnknownIssuer`), refuses a TLS 1.2-only server (`ProtocolVersion`), works with TLS 1.3 ([evidence](../phase-2-lunarscope-agent/evidence/step-16-tls-checks.txt)); Caddy refuses TLS 1.2 |
| Fake results, wrong key | `Authorization: Bearer`; key valid only for its own `agent_id`; auth checked before the body; unknown or missing key gives 401 | Unit tests and about 20 mutation checks (steps 25 to 27) |
| Replay | Unix timestamp in the body, accepted within 60 s each way | Live: a request 120 s old gives 400 ([evidence](../phase-3-lunarscope-master/evidence/step-32-binary-run.txt)) |
| Stolen database | Keys and install links stored as SHA-256 | Unit tests |
| Guessing and flooding | Rate limiting (0.11.0): 20 wrong keys per address per 10 minutes, then 429 even for the right key; 1000-request burst and 5 per second per agent; downloads 10, then 1 per minute; body at most 64 KiB (413) | Unit tests, 5 mutation checks; live: 20 x 401 then 429 with `Retry-After` |

## Decision

All of the above, as chosen in the tables. In short: HTTPS with TLS 1.3 only,
terminated by Caddy; a random 256-bit key per agent, stored as SHA-256 and
sent as a bearer token; a timestamp within 60 s; one-time install links;
rate limits on the agent API.

## Consequences

Good:

- No CA to run, no per-server certificate work; revoking an agent is a button in the dashboard (the old key stops working; D6).
- A leaked database does not leak working keys.
- Guessing a key is pointless and costs the guesser (rate limit by address).

Bad, and accepted:

- The 60 s window allows a replay inside the window by someone who can see the plaintext; TLS prevents that, nobody else can. There is no nonce. Agents need correct clocks (NTP is on by default on Ubuntu 24.04).
- Rate limits live in memory and reset when the master restarts. Behind a proxy the client address is read from `X-Forwarded-For` only when the peer is the same machine; another proxy set-up needs a change.
- TLS 1.3 only means an agent behind a TLS-inspecting proxy that speaks only 1.2 cannot connect.
- TLS 1.3 key exchange is not post-quantum. The research notes this (SQ4.1) and leaves it as future work, since Rustls does not support it yet.
- Only our own tests so far. The planned independent tests (man in the middle with ARP spoofing, replay, unauthorised registration, key brute force; research SQ4.3, week 17) are not done: Appendix C of the research is empty. See [test-plan-phase-4](../test-reports/test-plan-phase-4.md).

## Evidence

- Research Document internship (V2.0): SQ4, section 5.1 (protocols, authentication, replay, TLS version), 5.2 (Wazuh, Telegraf, Netdata), 5.3 (planned security tests, still empty), 5.4 (decision and rationale).
- Architecture Design Document (V1.0): sections 5.1 to 5.5, section 7 ADR-003.
- As built: [step 25](../phase-3-lunarscope-master/step-25-api-scan-result.md) (checks, 60 s window), [step 26](../phase-3-lunarscope-master/step-26-api-key-validation.md) (SHA-256 choice), [step 27](../phase-3-lunarscope-master/step-27-register-agent.md), [step 16](../phase-2-lunarscope-agent/step-16-http-post.md) (agent TLS), [change 0.4.0 HTTPS with Caddy](../phase-3-lunarscope-master/change-0.4.0-https-caddy.md), [change 0.3.0 install links](../phase-3-lunarscope-master/change-0.3.0-agent-management.md), [change 0.11.0 rate limiting](../phase-3-lunarscope-master/change-0.11.0-rate-limit-and-vulnerabilities.md).
- Differences with the design: D5, D6, D9, D14 in [architecture-as-built.md](../architecture-as-built.md).
- Tests and open points: [test-report-security](../test-reports/test-report-security.md) (S9, S10, S10b, S11, S12, S16; open points 1, 5, 6, 10).
