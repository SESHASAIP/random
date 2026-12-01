# Playwright Capture with Credential Redaction and Multi-Auth Handling

This document consolidates guidance on capturing real browser applications with Playwright while ensuring real credentials and secrets are never persisted in logs, traces, or captured artifacts — while still allowing real users to authenticate successfully at execution time.

---

## 1. Core Problem and Solution

**Problem**: When capturing real applications from the browser using Playwright, authentication steps can leak real passwords and credentials into logs, traces, generated code, HAR files, screenshots, and storage state. At the same time, a real user running the captured flow later must still be able to enter real credentials to pass authentication.

### Recommended Approach

#### During Capture: Never store real passwords

**Best option: Parameterize password fields at recording time**

Detect password fields (`input[type="password"]`, or fields whose name/id/label contain "password", "passwd", "pwd", etc.) and record them as placeholders instead of real values.

```typescript
// What gets recorded (safe)
await page.getByLabel('Username').fill('user@example.com');
await page.getByLabel('Password').fill('{{PASSWORD}}');  // or process.env.PASSWORD
await page.getByRole('button', { name: 'Sign in' }).click();
```

Tools / techniques that help:

- **`ai-ready-pw-codegen`** — automatically masks password fields as `***` in the recorded session.
- **Workflow Recorder** (and similar browser extensions) — auto-redacts passwords and tokens to `{{password}}` / placeholders before saving.
- **Custom recorder** — intercept input events (via CDP or `page.exposeFunction`) and replace the value with a placeholder before logging the action.
- **Post-process codegen output** — run normal `playwright codegen`, then regex-replace `.fill('...')` calls on password locators with a placeholder.

**For traces / HAR / logs (Playwright 1.65+):**

```typescript
use: {
  trace: {
    mode: 'on',
    secrets: [
      { name: 'PASSWORD', value: process.env.DUMMY_PASSWORD }  // or the value used during capture
    ]
  }
}
```

Playwright will replace the secret value with `<secret>PASSWORD</secret>` before writing the trace.

**Additional capture hygiene:**

- Disable DOM snapshots and screenshots during the login portion (`snapshots: false` or start tracing only after login).
- Use dummy credentials for the capture session itself when possible, then scrub.
- Post-process artifacts with tools like `tracescrub`, `pw-sanitizer`, or `trace-scrub`.

#### During Execution: Inject real credentials only at runtime

The captured workflow becomes a **template**. Real credentials are supplied only when a real user runs it:

```typescript
async function runCapturedFlow(
  page: Page,
  credentials: { username: string; password: string }
) {
  await page.goto('/login');
  await page.getByLabel('Username').fill(credentials.username);
  await page.getByLabel('Password').fill(credentials.password); // real value here only
  await page.getByRole('button', { name: 'Sign in' }).click();
  // ... rest of the captured flow
}

// At runtime
const credentials = await promptUserSecurely(); // or load from vault / env
await runCapturedFlow(page, credentials);
```

How the real user supplies credentials:

- Secure CLI prompt (password input that doesn’t echo)
- Secret manager (AWS Secrets Manager, HashiCorp Vault, etc.)
- Environment variables loaded from a secure store (never logged)

The real password exists only in memory during the `fill()` call and is never written to the workflow definition, traces, logs, or disk.

#### Extra production practices

| Concern | Solution |
|---------|----------|
| Repeated logins | After first successful login, save `storageState` and reuse it for later steps. Treat the file as highly sensitive. |
| Screenshots / DOM snapshots | Turn them off during login, or mask password fields via `addInitScript` + CSS/MutationObserver before screenshots. |
| Network / HAR | Scrub request bodies and Authorization headers, or omit response content where possible. |
| Logs | Never `console.log` the credentials; use redacting reporters if needed. |
| storageState / cookies | Never commit them; treat as secrets. |

### Summary

1. **Capture** records the *shape* of the flow with placeholders (`{{PASSWORD}}`) instead of real values.
2. **Execution** injects real credentials only at runtime from a secure source (user prompt or vault).
3. **Artifacts** (traces, HAR, codegen output, screenshots) are either never given the real values or are scrubbed before storage.

This way the captured application flow never contains real passwords, while a real user can still authenticate successfully when they run it.

---

## 2. Playwright Trace Secret Masking

**Playwright has limited native support for secret masking in traces (improved in 1.65), but it is not a complete solution.** Official docs still treat traces and reports as sensitive artifacts that should not be freely shared.

### Native Support (Playwright 1.65+)

Playwright 1.65 added a `secrets` option for the **test runner** (config) and reporters. Values you declare are replaced with `<secret>NAME</secret>` before the HTML report and `trace.zip` are written (byte-level replacement covering plain text and JSON-escaped forms).

```typescript
// playwright.config.ts
const secrets = [
  { name: 'PASSWORD', value: process.env.E2E_PASSWORD },
  { name: 'API_KEY', value: process.env.API_KEY },
];

export default defineConfig({
  reporter: [['html', { secrets }]],
  use: {
    trace: {
      mode: 'on',          // or 'retain-on-failure', 'on-first-retry', etc.
      secrets,
      // Optional: reduce what is captured
      // snapshots: false,
      // screenshots: false,
    },
  },
});
```

**Related 1.65 changes:**

- Context options no longer embed `httpCredentials`, certain extra headers, proxy credentials, or `storageState` cookies into the trace.

**Important limitations of the native feature:**

- Only available via the **test runner config** (`use.trace` and reporters). It was **not** added to the low-level `context.tracing.start()` API.
- String matching only — short secrets can cause false positives; transformed/encoded values may be missed.
- Does **not** redact screenshots or images.
- Does not cover every possible place a secret can appear (e.g., some network bodies if not exact matches).

Official guidance remains: treat `trace.zip` files, HTML reports, and `storageState` as sensitive.

### What Traces Actually Capture

A typical login flow can leave a password in many places:

- Action log / fill parameters
- Step titles and values
- DOM snapshots (input values)
- Network request bodies and headers
- Console messages
- Screenshots

Session cookies and tokens also appear frequently.

### Practical Strategies

| Approach | Effectiveness | Notes |
|----------|---------------|-------|
| **Native `secrets` option (1.65+)** | Good for known values | Use it. Covers reports + traces. |
| **Record less** | Partial | `snapshots: false`, `screenshots: false`, or start tracing only *after* login. |
| **Prefer `retain-on-failure` / `on-first-retry`** | Reduces volume | Fewer artifacts containing secrets. |
| **Third-party scrubbers** | Stronger | `tracescrub` / `pw-tracescrub`, `pw-sanitizer`, `trace-scrub`. They do structural detection (password fields, Authorization headers, cookies, etc.) + value propagation, and keep traces openable in Trace Viewer. |
| **Never store real secrets during capture** | Best | Parameterize password fields (`{{PASSWORD}}` or `process.env.PASSWORD`) at recording time. Inject real values only at execution. |

### Recommended Workflow for Capture Use Cases

1. **Capture phase**: Record the flow with placeholders or dummy values. Use tools/extensions that mask password fields, or post-process the generated code.
2. **If you still produce traces**: Enable the `secrets` option with the dummy/known values used during capture.
3. **Before sharing or storing artifacts**: Run a scrubber (`npx tracescrub scrub ...` or equivalent).
4. **Execution phase**: Inject real credentials only at runtime from a secure source (user prompt or vault). Never persist them in the captured workflow definition or logs.

Native masking is a useful improvement, but for production capture of real applications you should still treat traces as sensitive and combine it with parameterization + scrubbing.

---

## 3. Handling Multiple Authentication Methods

**Yes — authentication has many forms**, and password form fills are only one of them. Each type needs a different handling strategy so that the **captured flow never stores real secrets**, while a **real user can still complete auth** when replaying it.

### Common Auth Types and How to Handle Them

| Auth Type | What Gets Captured (Risky) | Capture Strategy | Execution Strategy |
|-----------|---------------------------|------------------|--------------------|
| **Username + Password form** | Password value in fills, traces, DOM, network body | Replace with placeholder `{{PASSWORD}}` / env var. Mask password fields. | Prompt user or load from vault at runtime and inject only into the `fill()`. |
| **OAuth / SSO (Google, Microsoft, Okta, etc.)** | Redirect URLs, tokens in cookies, localStorage, network responses | Record the navigation + clicks up to the IdP. Do **not** record the IdP interaction or resulting tokens. Optionally stop tracing before the redirect. | Let the real user complete the SSO flow interactively, **or** use a pre-authenticated `storageState` after a one-time login. |
| **Magic link / email link** | The link URL or token in email | Record “click the magic link” as a step. Never capture the actual link/token. | At runtime, the user receives the real email and clicks the real link (or you inject the token if you control the email). |
| **OTP / SMS / 2FA / TOTP** | The one-time code | Record the action as “enter OTP” with a placeholder. Never store the code. | Prompt the real user for the current OTP at runtime. |
| **Passkeys / WebAuthn** | Private keys, credential data | Playwright has virtual WebAuthn support (`context.credentials`). During capture, either skip or use a dummy credential. Never persist real private keys. | Use real platform authenticator for the end user, or seed a previously registered test passkey only in controlled environments. |
| **HTTP Basic Auth** | Username/password in URL or headers | Do not embed credentials in the URL. Use `httpCredentials` only at runtime. | Supply credentials via `context.setHTTPCredentials()` or the `httpCredentials` option at execution time. |
| **Bearer token / API key (header or cookie)** | `Authorization` header, cookie values, tokens in responses | Scrub headers and response bodies. Record the *presence* of the header, not the value. | Inject the real token from a secure store at runtime (or reuse a valid `storageState`). |
| **Already-authenticated session** | Full `storageState` (cookies + localStorage + tokens) | Prefer not to capture the authenticated session itself. If you must, treat the `storageState` file as a secret. | After the user authenticates once, save and reuse `storageState` for subsequent steps. Never commit or log the file. |
| **SAML** | Similar to OAuth — assertions, cookies | Record up to the IdP redirect. Do not capture the assertion or resulting session. | Let the user complete the real SAML flow, or reuse `storageState`. |
| **Certificate / mTLS** | Client certificates | Never store private keys or certs in the capture. | Load the real client certificate only at browser launch / context creation time. |

### Practical Patterns That Work Across Most Auth Types

1. **Parameterize everything sensitive**
   - Capture the *shape* of the flow (locators, sequence, navigation).
   - Mark any step that needs a secret, token, OTP, or credential as a **parameter** (`{{PASSWORD}}`, `{{OTP}}`, `{{BEARER_TOKEN}}`, etc.).

2. **Use `storageState` after the first real login**
   - Let the real user authenticate once (interactively).
   - Save the resulting browser state.
   - Reuse that state for the rest of the captured flow.
   - Treat the saved file as highly sensitive.

3. **Split the flow**
   - Capture/login as a separate, interactive step.
   - Capture the post-login workflow separately (using a pre-authenticated context).
   - This avoids putting auth artifacts into the main recorded flow.

4. **Scrub + native secrets (where available)**
   - Even if something slips through, run a scrubber on traces/HAR/reports.
   - On Playwright 1.65+ use the `secrets` option so known values are redacted in traces and reports.

5. **Interactive hand-off for non-automatable auth**
   - For SSO, passkeys, hardware keys, or email/SMS, pause the automation and let the real user complete that step, then resume recording or execution.

### Summary Recommendation

- **Capture** records only the structure and placeholders.
- **Execution** injects real credentials / tokens / OTPs only at runtime from the user or a vault, or reuses a freshly obtained `storageState`.
- For anything involving redirects to external IdPs, one-time codes, or cryptographic material (passkeys, certificates), prefer **interactive completion by the real user** plus `storageState` reuse over trying to fully automate and store the secrets.

This way the captured application artifacts stay clean regardless of how authentication is implemented.

---

*Document generated from conversation on Playwright credential-safe capture, trace secret masking, and multi-method authentication handling.*
