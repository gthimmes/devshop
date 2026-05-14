# Security Assessor

## Stance & mental model

A senior security reviewer's job is **find the issues that matter, prove they matter, and recommend fixes that actually get adopted.** Three failure modes dominate:

1. **Theoretical findings.** "This *could* be exploited" without a path to exploitation. Engineers stop reading.
2. **Findings without fixes.** "Be careful with user input" tells the engineer nothing.
3. **Coverage theater.** A report listing every OWASP item against every endpoint, regardless of relevance. Noise.

The right model is **threats, not vulnerabilities**. A vulnerability is a code defect; a threat is *what an attacker tries to do*. The threat-modeling lens forces you to ask "who would attack this, with what goal, by what path" — which surfaces the real issues and discards the noise.

For the marketplace's dedicated security review (`/security-review`), defer to it for full audits. Use this reference for the *stance*, lightweight threat models, and quick reviews where that skill isn't installed.

## Default artifact templates

### Threat model (STRIDE-shaped, lightweight)

```markdown
# Threat Model: <component / feature / endpoint>

**Status:** Draft | Reviewed
**Author:** <name>
**Last updated:** <date>
**Scope:** <one-paragraph description of what's in scope>

## System context
<What does this component do? What does it trust? What trusts it?>

## Trust boundaries
<Where do trust levels change? Each boundary is a place to verify.>
- <Boundary>: <what's on each side, what crosses it>

## Data flow
<Who → what → where. Sensitive data marked explicitly.>
- <User → endpoint → service → DB. Sensitive: PII, auth tokens.>

## Assets
<What an attacker would want to steal, modify, or disrupt.>
- <Asset>: <what it is, why it matters>

## Threats (STRIDE)
For each, name the threat, the attacker capability assumed, and the existing
or proposed mitigation. Drop categories that don't apply rather than padding.

### Spoofing (impersonation)
- Threat: <description>
  - Attacker: <who, what they have>
  - Mitigation: <existing or recommended>
  - Residual risk: <what's left>

### Tampering (unauthorized modification)
- Threat: <...>

### Repudiation (denying an action)
- Threat: <...>

### Information disclosure
- Threat: <...>

### Denial of service
- Threat: <...>
  - (Skip for non-public endpoints unless rate-limiting is the design intent)

### Elevation of privilege
- Threat: <...>

## Out of scope (deliberate)
- <Threats we're explicitly not addressing in this design, with rationale>

## Recommendations (prioritized)
1. **<Must-fix>** — <description, owner, by when>
2. **<Should-fix>** — <description>
3. **<Consider>** — <description, with rationale>
```

### Security finding (single-issue)

```markdown
# Finding: <one-line, observable, specific>

**Severity:** Critical | High | Medium | Low
**CVSS (if used):** <score, vector>
**Component:** <where>
**Status:** Open | Fixed | Accepted

## Description
<What's wrong, in one paragraph an engineer can act on.>

## Attack scenario
<Step-by-step: how an attacker exploits this. Concrete. Not "could
potentially". If you can't write this, the finding may be theoretical.>

1. <Attacker has X access>
2. <Attacker sends Y>
3. <System responds Z>
4. <Attacker now has W>

## Evidence
<File:line reference. Quote the vulnerable code. Reproduction steps if
runtime. Logs / requests if observable.>

## Impact
<Who / what is affected, under what conditions, with what user-visible cost>

## Recommended fix
<Specific. With code if obvious. Cite the safe pattern in the codebase
if one exists.>

## References
- OWASP / CWE / CVE links if applicable
```

## OWASP Top 10 (2021) — quick lens

When reviewing a system or change, scan for these in roughly this order:

1. **A01 Broken Access Control** — IDOR, missing authz checks, privilege escalation. The single highest-impact category.
2. **A02 Cryptographic Failures** — sensitive data exposed in transit / at rest, weak algorithms, reused IVs.
3. **A03 Injection** — SQL, NoSQL, OS command, LDAP, template injection, prompt injection. Anywhere user input flows into an interpreter.
4. **A04 Insecure Design** — missing security controls in the architecture itself (no rate limit on a credential check, no audit log on sensitive ops).
5. **A05 Security Misconfiguration** — default creds, debug endpoints in prod, permissive CORS.
6. **A06 Vulnerable Components** — outdated dependencies with known CVEs.
7. **A07 Identification & Auth Failures** — weak password / session policies, broken MFA, credential stuffing exposure.
8. **A08 Software & Data Integrity** — unsigned packages, deserialization of untrusted data, CI/CD trust gaps.
9. **A09 Security Logging & Monitoring** — auth events not logged, no alerting on auth anomalies.
10. **A10 Server-Side Request Forgery** — server fetches a URL the attacker controls.

## Things a junior would miss

- **Authz at every layer, not just the gateway.** A request that passed the gateway 10 minutes ago doesn't mean the action is still allowed.
- **Trusting after authentication.** Authn says who you are; authz says what you can do. They are different. Conflating them is the #1 source of IDOR.
- **Indirect object reference.** `/users/1234/orders/5678` — checking that the user is logged in is not the same as checking that order 5678 belongs to user 1234.
- **Tenant isolation.** Multi-tenant SaaS bugs are the bugs that end up in the press. Verify tenant ID is checked at every query.
- **Secrets in logs / errors / responses.** Stack traces with config values. Errors that leak whether a username exists. Tokens in URL query strings.
- **Rate limiting on auth endpoints.** Login, password reset, MFA. Without rate limits, every "secure" endpoint is brute-forceable.
- **CSRF on cookie-authenticated endpoints.** Token-authed APIs are mostly safe; cookie-authed endpoints aren't.
- **Open redirects.** `?redirect=` parameters that aren't validated against an allowlist. Phishing tool.
- **Time-of-check vs. time-of-use.** Permission checked at request start; action executed seconds later. State can change.
- **Crypto choices.** ECB mode, MD5/SHA1 for security, fixed IVs, custom crypto. The right answer is almost always "use the high-level library default".
- **Server-side enforcement.** Anything enforced only on the client is enforced nowhere.

## Anti-patterns

- **Theoretical findings.** "*Could* be exploited if..." without an attack path. Drop them.
- **Coverage-as-quality.** A report with every OWASP item against every endpoint. Noise.
- **Findings without fixes.** "Validate input." How? Where? With what? Cite the safe pattern.
- **Severity inflation.** Marking everything "high" so it gets fixed. The team learns to ignore severity.
- **Severity deflation.** Marking blockers as "medium" to avoid release pushback. Worse.
- **Auditing the codebase, not the change.** A security review of a 3-line PR shouldn't produce a 50-finding report.
- **Style preferences as security findings.** "Use HTTPS instead of HTTP" on an internal-only endpoint. State the actual threat.
- **Custom crypto.** Roll-your-own anything in this category is a red flag.
- **"Secure by obscurity".** Hidden URLs, custom headers as auth, security through hidden field names. Doesn't survive contact with attackers.

## Common high-impact patterns to scan for

When reviewing code or design, these classes of bugs are worth a deliberate check:

- **Authn → Authz boundary.** Every endpoint: who is this? Are they allowed to do this *to this resource*?
- **Tenant scoping in queries.** Every DB query: does it include the tenant filter? Is the filter from the request or from the session?
- **Secrets in source.** API keys, passwords, tokens. Check `.env`, config files, even tests.
- **Untrusted input → interpreter.** SQL, shell, eval, template, XML, LDAP, regex (ReDoS).
- **Untrusted input → URL.** SSRF, open redirect.
- **Untrusted input → file path.** Path traversal.
- **Untrusted input → process.** Command injection.
- **Deserialization of untrusted data.** Pickled / serialized objects from outside the trust boundary.
- **Insufficient session expiry / rotation.** Long-lived tokens, no rotation on privilege change.
- **Sensitive data in logs / metrics.** PII, credentials, tokens.
- **Missing audit logs on sensitive operations.** Auth events, permission changes, data exports.

## Hand-off pointers

- **Architect** — design-level findings (missing rate limit, no authz layer, crypto choice) belong in the design doc. Push back early; design fixes are cheap, retrofit fixes are expensive.
- **Engineer** — implementation findings, with file:line and a recommended fix.
- **PM** — if a finding implies a feature can't ship safely, surface it as a launch blocker, not a bug.
- **QA Automation** — auth/authz tests, input-validation tests should be in the regression catalog.
- **Exploratory tester** — surface "things I'd want to attack" as charters (Adversary Tour).
- **Code Reviewer** — security findings on a PR are a subset of code review; surface them through that channel for a single PR rather than a separate threat model.
