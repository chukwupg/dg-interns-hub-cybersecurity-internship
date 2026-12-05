# Q1: How does an intercepting proxy work? HTTPS interception, Burp CA, and pointing a browser at 127.0.0.1:8080

## Intercepting proxy in short
- A proxy sits between the browser and the web server. An intercepting proxy also lets the tester pause, read and change each request or response before it moves on.
- Normal flow: Browser - Server - Browser.
- With Burp: Browser - Burp (127.0.0.1:8080) - Server, and the response returns the same way.
- Burp stays in the middle, so the tester sees the exact bytes the browser sends, including hidden fields and headers the page never shows.

| Step | What happens |
|---|---|
| 1 | Browser is told to send traffic to the proxy instead of directly to the site |
| 2 | Burp receives the request and shows it in Proxy > Intercept (if intercept is on) |
| 3 | Tester inspects, edits, forwards or drops it |
| 4 | Burp sends it to the server and gets the response |
| 5 | Response can also be held and edited before it reaches the browser |
| 6 | Everything is logged in HTTP history for later review |

## How HTTPS interception works
- HTTPS is encrypted from the browser to the server, so a proxy in the middle normally cannot read it.
- For HTTPS, the browser sends a `CONNECT host:443` request to the proxy.
- Burp then acts as two endpoints:
  - Browser <-> Burp: one TLS session, using a certificate Burp generates for that host, signed by the Burp CA.
  - Burp <-> Server: a second TLS session, using the server's real certificate.
- Burp decrypts, shows and logs the traffic, then re-encrypts it toward the server.
- The browser accepts Burp's certificate only if it trusts the Burp CA. That is why the CA certificate must be installed.

| Without the Burp CA installed | With the Burp CA installed and trusted |
|---|---|
| Certificate warning on every HTTPS site | No warning for Burp-issued certificates |
| Browser may refuse to load pages | HTTPS traffic readable in Burp |

## Pointing a browser at 127.0.0.1:8080
- Burp's default listener is `127.0.0.1:8080` (Proxy > Proxy settings). It listens only on the local machine.
- Options:
  - Manual: Firefox Settings > Network Settings > Manual proxy configuration, HTTP proxy `127.0.0.1`, port `8080`.
  - FoxyProxy: add a proxy with type HTTP, host `127.0.0.1`, port `8080`, and switch it on or off as needed.
  - Burp's built-in browser, which is already configured.
- To get the CA: with the proxy on, open `http://burpsuite` and download `cacert.der`. Import it in Firefox under Authorities and tick "Trust this CA to identify websites".

## Limits and risks
- Apps that use certificate pinning will reject Burp's certificate.
- Non-HTTP traffic does not go through the browser proxy setting unless the app supports proxies.
- The Burp CA is trusted only in the browser it was installed in. Remove it when testing ends.
- Only intercept traffic for systems you own or have permission to test.

## How this shows up in my lab
- Burp Suite v2026.11.3 Community on Kali 2026.2, listener `127.0.0.1:8080` confirmed running.
- Firefox routed through FoxyProxy entry "Burp" (HTTP, 127.0.0.1, 8080).
- Installed `cacert.der` from `http://burpsuite`; "PortSwigger CA" appears in Firefox Authorities. Screenshot: [ca-imported](../findings/burp-proxy-setup/cacert-imported.png)
- Intercepted the DVWA login POST on the isolated network (192.168.98.0/24): method: POST, path: /DVWA/login.php, parameter names: username, password, Login, user_token. Screenshot: [dvwa-login-intercepted](../findings/juiceshop-and-testphp/dvwa-login-intercepted.png)
- DVWA is served over HTTP, so this request did not use the CA. 