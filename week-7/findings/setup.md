# Task 1: Burp Suite Setup and Interception

## Goal
Set up Burp Suite Community as an intercepting proxy, route Firefox through it with FoxyProxy, install the Burp CA certificate, and intercept the DVWA login request.

## Environment
| Item | Value |
|---|---|
| OS | Kali Linux 2026.2 (VMware VM) |
| Burp Suite | v2026.11.3, Community Edition |
| Browser | Firefox v140.14.0esr (64-bit) |
| Proxy switcher | FoxyProxy v9.9 |
| Target | DVWA at http://192.168.98.129/DVWA/ on the isolated 192.168.98.0/24 network |

## 1. Install Burp Suite
1. Download Burp Suite Community from the PortSwigger site (or use the copy bundled with Kali).
2. Start it, choose **Temporary project**, then **Use Burp defaults**.

![Burp installed and started](../Findings/burp-screenshots/burp-installed.png)

## 2. Confirm the proxy listener
1. Go to **Proxy > Proxy settings**.
2. Confirm the listener is `127.0.0.1:8080` and is running.

![Proxy listener](../Findings/burp-screenshots/burp-listener.png)

## 3. Install and configure FoxyProxy
1. Install **FoxyProxy** from the Firefox add-ons page.
2. Click the add-on icon (top right), then **Options > Proxies > Add**.
3. Fill in: Title `Burp`, Type `HTTP`, Host `127.0.0.1`, Port `8080`.
4. Click **Save**.

![FoxyProxy add-on](../Findings/burp-screenshots/install-foxy-proxy-addon.png)
![FoxyProxy Open](../findings/burp-screenshots/foxy-proxy-open.png)
![Burp proxy entry saved](../Findings/burp-screenshots/burp-proxy-added.png)

## 4. Turn the proxy on
Select **Burp** from the FoxyProxy list so Firefox sends traffic to `127.0.0.1:8080`.

![Burp selected in FoxyProxy](../Findings/burp-screenshots/burp-turned-on.png)

## 5. Install the Burp CA certificate
Why: Burp re-signs HTTPS traffic with its own CA. The browser must trust that CA or every HTTPS site shows a certificate warning.

1. With the proxy on and Burp running, browse to `http://burpsuite`.
2. Click **CA Certificate** to download `cacert.der`.
3. In Firefox go to **Settings > Privacy & Security > View Certificates > Authorities > Import**.
4. Select `cacert.der`, tick **Trust this CA to identify websites**, and click **OK**.
5. Confirm **PortSwigger CA** appears in the Authorities list.

![cacert.der downloaded](../Findings/burp-screenshots/cacert-downloaded.png)
![View certificates button](../Findings/burp-screenshots/view-certificates.png)
![Import and trust dialog](../Findings/burp-screenshots/import-cacert.png)
![PortSwigger CA listed](../Findings/burp-screenshots/cacert-imported.png)

**HTTPS check:** Visiting an HTTPS site: issuer now show as PortSwigger CA. 

## 6. Intercept the DVWA login
1. **Proxy > Intercept**: turn **Intercept on**.
2. Open the DVWA login page and submit the login.
3. The request appears in Intercept. Click **Forward**, then turn intercept off.
4. Open **Proxy > HTTP history** to see the full exchange.

| Field | Observed |
|---|---|
| Method and path | POST /login |
| Parameters sent | username, password, Login, user_token |
| Cookies set or sent | PHPSESSION |
| Response status | 200 |

![Intercepted login request](../Findings/burp-screenshots/dvwa-login-request.png)
![HTTP history](../Findings/burp-screenshots/burp-http-history.png)

## Notes and cautions
- DVWA runs over plain HTTP, so the certificate is not needed for this request. It matters for HTTPS targets.
- Remove the Burp CA from Firefox when testing is done. Anyone with the CA's private key could impersonate HTTPS sites to a browser that trusts it.
- Switch FoxyProxy off when not testing, so normal browsing does not go through Burp.
- Screenshots had passwords, session cookies and tokens blurred before upload.

## What I learned
- [[your own words: what an intercepting proxy sits between]]
- [[your own words: why the CA step is needed for HTTPS]]
- [[your own words: one thing you noticed in the DVWA request]]