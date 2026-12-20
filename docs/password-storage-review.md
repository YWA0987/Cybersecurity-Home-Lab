# Password storage and sensitive lab results

**December 19, 2026 · Kali Linux VM · Local sample data**

In my [DVWA review](dvwa-data-protection.md), a page meant to display a name also exposed password hashes. Beyond restricting which pages can read those records, how should an application protect passwords in storage?

I explored that question with sample data I generated in my Kali VM. **The results included a readable test password.** I left the original files and terminal screenshots out of this repository. A separate check returned no match. That result alone couldn’t establish that a password was strong.

## What I would review before deployment

| Area | What I’d check | Why it matters |
| --- | --- | --- |
| Password storage | Use a maintained password library with Argon2id for a new application. Review existing bcrypt settings in a legacy system. | The application needs to verify a password without keeping a readable copy. |
| Salts | Confirm the library generates a fresh random salt for each password. | Two users who choose the same password should have different stored hashes. |
| Verification cost | Review the library’s cost settings and measure sign-in performance under normal load. | A higher cost requires more work for each password check. The service still needs to respond promptly during busy periods. |
| Access and logging | Limit which components can read credential records and keep passwords out of logs and reports. | A routine lookup or support ticket could otherwise expose sensitive data. |

## How this fits the lab

My [sign-in monitoring review](password-policy-review.md) covered events at login. The local sample showed why I also need to protect result files. I didn’t verify DVWA’s storage settings or implement the proposed controls.

[OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) · [Lab overview](../README.md) · [Evidence index](evidence.md)
