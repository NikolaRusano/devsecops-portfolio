# Web Application Security Assessment & STRIDE Threat Model

**Target:** OWASP Juice Shop (Local Sandbox Environment)
**Tools:** Burp Suite Community Edition, OWASP ZAP (`zap-baseline.py`)

---

## 1. Manual Penetration Testing Findings

### Finding 1: SQL Injection (Authentication Bypass)
- **Severity:** Critical
- **Endpoint:** `POST /rest/user/login`
- **Payload:** `' OR 1=1--` in the `email` parameter.
- **Impact:** Bypassed authentication mechanism and gained administrative access without valid credentials.
- **Remediation:** Enforce parameterized queries (Prepared Statements) and strict input validation.

### Finding 2: Insecure Direct Object Reference (IDOR)
- **Severity:** High
- **Endpoint:** `GET /rest/basket/2`
- **Method:** Intercepted request for `/rest/basket/1` in Burp Suite Repeater, modified ID to `2`, and removed the `If-None-Match` header to bypass `304 Not Modified` caching.
- **Impact:** Unauthorized read access to another user's shopping basket contents.
- **Remediation:** Implement server-side authorization checks verifying that the requested `basketId` belongs to the authenticated user's JWT session.

### Finding 3: DOM-Based Cross-Site Scripting (DOM XSS)
- **Severity:** Medium
- **Endpoint:** Search Bar (`#/search?q=...`)
- **Impact:** Unsanitized client-side rendering allows arbitrary JavaScript execution in the victim's browser context.
- **Remediation:** Sanitize DOM inputs using safe APIs (`textContent` instead of `innerHTML`) and configure a strict Content Security Policy (CSP).

---

## 2. Automated DAST Scan (OWASP ZAP)
- **Command Executed:** `docker run --rm -t ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t http://docker.internal`
- **Key Findings:** Missing `Content-Security-Policy (CSP)` header, missing `Anti-CSRF` tokens, and `X-Content-Type-Options` header warnings.

---

## 3. STRIDE Threat Modeling Summary


| Category | Threat Example | Mitigation Control |
| :--- | :--- | :--- |
| **Spoofing** | Forged JWT or SQLi login bypass | Strong JWT signing (`RS256`), parameterized queries |
| **Tampering** | Modifying basket ID or price in transit | Server-side ownership validation, HTTPS/TLS |
| **Repudiation** | User denies performing sensitive actions | Centralized, immutable audit logging |
| **Information Disclosure** | Verbose stack traces or IDOR data leak | Generic error pages, strict RBAC/ABAC checks |
| **Denial of Service** | Brute-force on `/rest/user/login` | Rate limiting at Nginx Reverse Proxy level |
| **Elevation of Privilege** | Accessing `/administration` as regular user | Enforce role checks on every backend API route |
