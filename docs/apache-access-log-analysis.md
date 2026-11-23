# Tracing a local HTTP request in Apache's access log

On November 22, 2026, I used my Kali VM to trace one request from curl to Apache. I wanted to see what the server recorded and use that evidence to interpret an unexpected result in the terminal.

## From an empty log to one request

I ran `sudo ls -lh /var/log/apache2/`. The access log was zero bytes, and `sudo tail -n 5 /var/log/apache2/access.log` returned no entries.

![Kali terminal showing a zero-byte access.log and an empty tail result](../screenshots/apache-logs/01-empty-access-log.png)

I started Apache with `sudo systemctl start apache2` and requested the homepage at `127.0.0.1` with curl. Then I ran `sudo tail -n 1 /var/log/apache2/access.log` to see what reached the server.

![Apache access log showing a loopback GET request and HTTP status 200](../screenshots/apache-logs/02-local-request.png)

```text
127.0.0.1 - - [22/Nov/2026:20:54:23 -0500] "GET / HTTP/1.0" 200 10977 "-" "curl/8.21.0"
```

| Field | What I could tell from it |
| --- | --- |
| Client and time | The request came from the VM's loopback address at 8:54:23 p.m. UTC−05:00. |
| Request | The client asked for the homepage using `GET /` over HTTP/1.0. |
| Result | Apache recorded a successful response (`200`) with a body of 10,977 bytes. |
| User agent | The client identified itself as `curl/8.21.0`. |

## Why curl also printed `000`

I meant to use `-o /dev/null` to discard the response body. I typed `-0` (zero), which selected HTTP/1.0 and left curl to treat `/dev/null` as a separate URL. Curl printed `000` for that failed transfer. The Apache entry accounted for the other transfer. The localhost request reached the server over HTTP/1.0 and returned `200`.

## What the entry establishes

I could explain this request because I knew who initiated it, when it occurred, and which path I requested. To establish typical traffic, I would need observations over time, including common paths, request volume, and error rates. A single missing-page response could be routine. Repeated requests for unfamiliar administrative paths from one client within seconds would give me a reason to review nearby entries. That pattern was a hypothetical example in the exercise.
