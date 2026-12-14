# Reflected and stored XSS in DVWA

**December 11, 2026 · Damn Vulnerable Web Application (DVWA) · Local lab**

I compared a greeting that displayed a submitted name with a guestbook that saved comments. **The guestbook triggered the same dialog again after a reload.** A reader could encounter that saved content on a later visit.

## What I observed

| Page | Expected behavior | Lab observation |
| --- | --- | --- |
| Greeting · Reflected cross-site scripting (XSS) | Show the submitted name as text in the current response. | A browser dialog confirmed execution in that response. Seeing markup in page source alone would have been inconclusive. |
| Guestbook · Stored XSS | Save comments and show them as text on later visits. | A dialog appeared and returned when I reloaded the page without entering another comment. I observed the reload directly but didn't capture it separately. |

![DVWA guestbook with the ordinary name and message fields and two saved test comments](../screenshots/dvwa/guestbook.png)

*These ordinary comments show how the guestbook normally retains entries.*

## Impact and limits

In a separate observation on the greeting page, the browser displayed a session identifier locally. I saw no evidence of external transmission or session takeover.

I reviewed the rendered page. The behavior was consistent with ineffective output encoding, but I couldn't identify the exact server-side implementation from the browser alone.

## Proposed fixes and checks

- **Render text safely.** Validate length and format on the server. Use template auto-escaping and encode each value for its output context. If comments require rich text, use a maintained allowlist sanitizer.
- **Check both views.** Ordinary names and comments should remain readable. Markup intended as text should stay inert in the first response and after reopening saved comments.
- **Review browser protections separately.** Check the Content Security Policy and session cookie settings, including `HttpOnly`, `Secure` over HTTPS and an appropriate `SameSite` policy.

I haven't applied or retested these changes.

[Related DVWA review of database exposure](dvwa-data-protection.md) · [Lab overview](../README.md) · [Evidence index](evidence.md)
