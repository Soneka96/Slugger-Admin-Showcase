# Slugger Admin

**Stop wiring up an auth server just to issue a customer license — generate signed Ed25519 JWTs offline, in seconds.**

Shipping a license-gated desktop app means either standing up an auth server, copy-pasting private keys into env files, or writing one-off scripts every time a customer needs an activation. Slugger Admin removes all of that: fill in an email and expiry date, click Generate, hand the customer a formatted activation file. No server. No database. No clipboard exposure.  
42 unit tests · Electron safeStorage · Ed25519 JWT signing · Clean Architecture

> Source is private — DM me for read access.

## Download

**[Slugger Admin v0.2.0 — Windows installer](https://github.com/Soneka96/Slugger-Admin-Showcase/releases/tag/v0.2.0)**

To try it yourself:
1. Download and run the installer
2. Generate an Ed25519 key pair:
   ```
   openssl genpkey -algorithm ed25519 -out slugger-private.pem
   ```
3. Open Slugger Admin → click **Load key file…** → pick `slugger-private.pem`
4. Enter an email and expiry date → click **Generate**

## What it does

To issue a license: enter the customer's email and an expiry date, click **Generate**. The app produces a signed JWT activation code. Click **Save activation file** to write a formatted `.md` file the customer follows step by step — they enter their email and code into Slugger's activation screen and they're done.

![Signing key loaded — activation code generated](docs/screenshots/key-loaded.png)

On first launch, load your Ed25519 private key via a native file picker. It's stored encrypted in OS-level storage (Windows DPAPI / macOS Keychain) and auto-loads on every subsequent start — no copy-pasting, no env files, no clipboard exposure.

![No signing key loaded — first launch](docs/screenshots/no-key.png)

No network call leaves the machine at any point.

## Tech stack

| | |
|---|---|
| **Stack** | Electron · React · TypeScript · Vite |
| **Signing** | Ed25519 JWT via [jose](https://github.com/panva/jose) |
| **Key storage** | Electron safeStorage (Windows DPAPI / macOS Keychain) |
| **Tests** | 42 unit tests · Vitest |
| **Architecture** | Clean Architecture · fully offline |

## Design decisions

**Why safeStorage instead of an `.env` file or clipboard paste?**  
An `.env` file is one accidental `git add` away from leaking the signing key. Clipboard paste leaves it in clipboard history. `safeStorage` encrypts the key at OS level (DPAPI on Windows, Keychain on macOS) — extraction requires the same user session that stored it. The key is loaded once at startup and lives only in main process memory; the renderer never touches it.

**Why fully offline — no server, no database?**  
This is an operator tool used by one person. A server would add infra cost, uptime risk, and an attack surface for no gain. JWT verification happens on the customer's machine in Slugger — the admin tool just needs to sign. Offline-only is the right scope for the problem.

**Why a formatted `.md` activation file instead of raw JWT?**  
Customers shouldn't have to handle a raw `eyJ...` string and figure out where to paste it. A structured `.md` file with the code, expiry date, and step-by-step instructions reduces support burden and activation errors.

## Demo

*Coming soon — screen recording in progress.*

## Code sample

The core signing function — pure async, no side effects, fully testable:

```typescript
import { SignJWT, importPKCS8 } from 'jose'

export async function generateLicense({ email, expiresAt, privateKeyPem }: GenerateLicenseParams): Promise<string> {
  const privateKey = await importPKCS8(privateKeyPem, 'EdDSA')

  return new SignJWT({ tier: 'pro' as const, features: [] as string[] })
    .setProtectedHeader({ alg: 'EdDSA' })
    .setSubject(email.toLowerCase().trim())
    .setAudience('slugger')
    .setExpirationTime(expiresAt)
    .sign(privateKey)
}
```

Tests verify the full JWT payload — algorithm, audience, subject normalisation, expiry, and rejection of invalid keys:

```typescript
it('sets aud to slugger', async () => {
  const token = await generateLicense({ email: EMAIL, expiresAt: EXPIRY, privateKeyPem })
  const { payload } = await jwtVerify(token, publicKeyRaw, { audience: 'slugger' })
  expect(payload.aud).toBe('slugger')
})

it('lowercases the email', async () => {
  const token = await generateLicense({ email: 'USER@EXAMPLE.COM', expiresAt: EXPIRY, privateKeyPem })
  const { payload } = await jwtVerify(token, publicKeyRaw, { audience: 'slugger' })
  expect(payload.sub).toBe('user@example.com')
})

it('rejects an invalid PEM', async () => {
  await expect(
    generateLicense({ email: EMAIL, expiresAt: EXPIRY, privateKeyPem: 'not-a-pem' })
  ).rejects.toThrow()
})
```

## Status

[v0.2.0](https://github.com/Soneka96/Slugger-Admin-Showcase/releases/tag/v0.2.0) — shipped and in active use.
