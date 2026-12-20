# Password policy and sign-in monitoring

**December 13–14, 2026 · Private VirtualBox lab · DVWA, SSH and FTP**

I reviewed the client-side output for three services on my lab network to see whether any had granted access. **I couldn’t confirm a successful sign-in or a recovered password.**

## What the evidence showed

| Service | Observation | What I could conclude |
| --- | --- | --- |
| DVWA web application | I saw local errors without a confirmed response from the sign-in page. | I couldn’t count those errors as rejected passwords. |
| SSH | A compatibility issue ended the connection before password authentication. | The connection ended too early to draw conclusions about password policy. |
| FTP | The capture showed activity still in progress. | The output didn’t show a final outcome or establish whether the service limited repeated attempts. |

Counting every connection error as a rejected password would inflate the failure count. Before classifying an event as a bad password, I’d look for a matching rejection and its reason in the service’s own log.

## Why a strong password policy matters

A predictable password is easier to guess. Reusing it can turn a breach at one service into a risk for several accounts. I’d encourage long, unique passwords through a password manager and block commonly used or compromised choices.

I’d pair that policy with three safeguards.

- **Protect sign-ins.** Require multifactor authentication (MFA). Use login throttling to slow repeated attempts while avoiding unnecessary lockouts.
- **Limit the impact of an exposed account.** Separate administrative access from everyday accounts and grant only the permissions each role needs.
- **Protect credentials.** Use supported, encrypted services and store passwords with salted, adaptive hashing.

In a [December 19 follow-up](password-storage-review.md), I looked at the risks that remain when stored password records or lab results are exposed.

## What I’d want to see in the logs

I’d compare the account, source, service, timestamp and outcome of each event. A successful login after repeated failures would merit review. In my separate [Windows investigation](windows-logon-investigation.md#timeline), the two timestamps told a different story. The successful sign-in came **5 minutes and 16 seconds before** the documented failure.

I’d check that authorized users can sign in, that MFA and throttling work as intended, and that logs capture outcomes without storing passwords or session tokens.

**Status** — I completed the review. I haven’t deployed or verified the proposed controls.

## References

- OWASP [Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- OWASP [Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html)

[Lab overview](../README.md) · [Evidence index](evidence.md) · [Related Wazuh alert exercise](wazuh-ssh-authentication-monitoring.md)
