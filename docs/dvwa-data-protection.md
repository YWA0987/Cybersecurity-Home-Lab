# SQL injection and data exposure in DVWA

**December 9, 2026 · Damn Vulnerable Web Application (DVWA) · Local lab**

I compared the results of a name lookup with the application code behind it. A page designed to return one name could also display **five lab accounts and their password hashes**.

## What the page returned

| Observation | What it established |
| --- | --- |
| One name in an ordinary lookup | A baseline for the expected response. |
| Five names in a later response | The lookup returned records beyond the requested one. A repeat result showed the same names and left the database structure unconfirmed. |
| Five lab usernames paired with password hashes | A confidentiality issue. The page exposed fields it had no reason to display. |

![Ordinary DVWA lookup showing one sample first name and surname](../screenshots/dvwa/name-lookup.png)

*The screenshot shows the baseline. I kept the sensitive results out of the repository.*

The exposed hashes raised a separate question about password storage. I would review whether the application uses modern, salted password hashing. The evidence shows no password recovery, account access or changes to stored data.

I explored [password storage and evidence handling](password-storage-review.md) with a separate local sample on December 19.

## What I would change

In the source excerpt I reviewed, the application mixed user input into the SQL statement and could print database errors on the page. I'd prioritize three changes.

1. **Separate input from the query.** Use a prepared statement with bound values and validate the numeric ID on the server.
2. **Limit what the lookup can read.** Check authorization for the requested record and restrict database privileges to the fields the feature needs.
3. **Keep diagnostics internal.** Show a generic error to the user and record technical details in protected logs.

## How I'd check a fix

A valid, authorized lookup should still return just the requested name. Invalid IDs should be rejected, and the page should never show database errors or credential fields. I'd also check the database permissions independently. I haven't deployed a fix or run these checks.

[Related DVWA review of browser output](dvwa-xss-review.md) · [Lab overview](../README.md) · [Evidence index](evidence.md)
