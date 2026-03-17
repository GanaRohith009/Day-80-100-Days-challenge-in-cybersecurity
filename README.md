# Day-80-100-Days-challenge-in-cybersecurity
# 🛡️ Day 80: Browser Storage & Client-Side Security

## Overview
Today's focus was on understanding the different mechanisms web applications use to store data locally within the browser and the specific security vulnerabilities associated with each.

## Key Concepts

### 1. Local Storage (Persistent)
- **Use Case:** Long-term storage of non-sensitive preferences.
- **Security Risk:** High vulnerability to **Cross-Site Scripting (XSS)**.
- **Note:** Data has no expiration and is accessible via `window.localStorage`.

### 2. Session Storage (Volatile)
- **Use Case:** Temporary state management for a single tab.
- **Security Risk:** Still accessible via XSS during the active session.

### 3. Cookies (Header-based)
- **Use Case:** Session management and authentication.
- **Security Mitigation:** - `HttpOnly`: Prevents JS access (mitigates XSS).
  - `Secure`: Ensures transmission over HTTPS only.
  - `SameSite`: Protects against CSRF attacks.

### 4. IndexedDB & Cache API
- **IndexedDB:** A NoSQL database for large datasets.
- **Cache Storage:** Used by Service Workers for offline capabilities.
- **Hackers Look For:** Hardcoded API keys, sensitive logic leaks, and cache poisoning opportunities.

## Lab Findings
> **Observation:** Never store sensitive identifiers (like Auth Tokens) in Local Storage. Always prefer `HttpOnly` cookies to provide a layer of defense against token theft via script injection.

---
[← Previous Day (79)](../Day79) | [Next Day (81) →](../Day81)
