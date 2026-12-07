# Lesson 0.2 — Journey of One JSON Request

1. **Client -> DNS:** Browser resolves `api.github.com` to an IP address.
2. **TCP + TLS:** Opens port `443` and completes the HTTPS handshake.
3. **HTTP Request:** Sends `GET /repos/om-elescript/python-journal` (`Accept: application/json`).
4. **Backend -> DB -> JSON:** Server queries repo metadata and returns `200 OK` + JSON.
5. **Sevak Rules:** Dates carry a timezone (`2026-12-07T16:50:00+05:30`); money travels as integer paise (`99900`), never floats.