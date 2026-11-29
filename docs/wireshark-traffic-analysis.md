# Following a Firefox request in Wireshark

On November 29, 2026, I captured a short Firefox browsing session on my Kali Linux VM. I selected Wireshark’s `any` interface, stopped the capture, and applied three display filters to the same packets.

## From a GET request to a 200 response

With `http` in the display filter, packet **429** showed Kali sending `GET /success.txt?ipv4 HTTP/1.1`. The request’s `Host` header was `detectportal.firefox.com`, and the user agent identified Firefox. Together, the hostname and path are consistent with a browser connectivity check.

Packet **434** carried the reply to Kali with status **`HTTP/1.1 200 OK`**. Because this exchange used plaintext HTTP, I could read the path, query string, and request headers in the packet details.

![Wireshark HTTP packet rows showing the GET request in frame 429 and the 200 OK response in frame 434](../screenshots/wireshark/http-request-response.png)

## DNS queries and traffic in both directions

The `dns` filter showed queries from Kali to its resolver and responses coming back. Wireshark’s Info column identified which rows were queries and which were responses.

![Wireshark DNS filter showing rows labeled Standard query and Standard query response](../screenshots/wireshark/dns-queries-responses.png)

I then used `ip.addr == 10.0.3.15`, the address of my Kali VM during this capture. It matched the VM’s IPv4 address in either the source or destination field, so I could see DNS messages alongside other TCP traffic involving the same VM.

Both screenshots retain the original packet numbers, times, and protocol details. The gap between columns marks where the network addresses were cropped for publication.
