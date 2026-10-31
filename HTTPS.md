# HTTPS

HTTPS scrambles what passes between your browser and VPinFE, so that someone else on the network cannot read your sign-in codes or the pages you open.  Most people never need it.  On a home network where only you play, plain HTTP, where nothing is scrambled, works with no setup, and [Security](Security) says when it is worth doing.

To serve HTTPS, VPinFE needs a certificate, a file that proves the device is the one named in the address.  You give it one in [Settings](Settings), under **VPinFE > Security**, in one of two ways.

| Your situation | Way |
|---|---|
| You have a certificate for the VPinFE device's name, or can make one, as Tailscale does with one command | [Use a certificate directly](#use-a-certificate-directly) |
| A proxy such as Caddy or nginx already runs on your network | [Put a proxy in front](#put-a-proxy-in-front) |

When you reach VPinFE over HTTPS:

- Sign-in codes and the browser's sign-in cannot be read by someone listening on the network, and a page cannot be changed on its way to you.
- A change that needs a Confirm skips the second code, because the connection is already encrypted.  [Confirming-a-Change](Confirming-a-Change) lists those changes.

Afterward, type `https://` in the browser, with the name on the certificate and the same port, such as `https://game-room.example.ts.net:8001`.

## Use a certificate directly

VPinFE answers on its network port with HTTPS.  The name on the certificate must be the name you type in the browser.  A certificate for another name makes the browser warn you, and a certificate you made yourself makes it warn until the browser trusts it.  Tailscale makes a real certificate with `tailscale cert`, and Let's Encrypt and mkcert work too.

1. Open **VPinFE > Security** in [Settings](Settings), and find **HTTPS**.
2. Choose **Choose Certificate**.
3. Pick the **Certificate File** and the **Key File**, then choose **Use Certificate**.
4. Restart VPinFE.  The change takes effect on the next start, and the page says **Serving HTTPS from the next start** until then.

VPinFE reads both files when it starts, so the account VPinFE runs as must be able to read them.

The frontend on the VPinFE device keeps working, because its windows reach VPinFE over a port that only the device itself can use.

If VPinFE cannot read the files, it starts on plain HTTP and says so on this page, so a bad file never locks you out.  Choose them again.  **Change Certificate** picks different files, and **Serve Plain HTTP** stops using the certificate on the next start.

## Put a proxy in front

A proxy is a program such as Caddy or nginx that holds the certificate and passes requests on to VPinFE.  The proxy has to send the standard forwarding headers, which tell VPinFE who is calling and that the call came over HTTPS.  The proxy talks to VPinFE over plain HTTP, so keep the two on a network you trust, and keep VPinFE's own port closed to everything else if you can.

1. Set up the proxy with the recipe below.
2. In **VPinFE > Security**, under **Trusted Proxies**, choose **Add Proxy** and type the proxy's own address, such as `192.168.1.20`.

**Trusted Proxies** takes one address at a time, never a range.  Without the entry, VPinFE ignores what the proxy says.  A proxy on the VPinFE device itself only counts once VPinFE also serves HTTPS, so a proxy there needs the certificate route as well.  [Confirming-a-Change](Confirming-a-Change) explains the list.

### Caddy

```
vpinfe.example.com {
    reverse_proxy 192.168.1.50:8001
}
```

Caddy sends the forwarding headers on its own.  It gets a certificate for a public name by itself.  For a name that exists only on your network, add `tls internal` inside the braces, and each browser has to trust Caddy's own certificate authority, or use a name you own with a DNS challenge.  Do not forward a port from your router to make this work.

### nginx

```
server {
    listen 443 ssl;
    server_name vpinfe.example.com;
    ssl_certificate     /etc/ssl/vpinfe/fullchain.pem;
    ssl_certificate_key /etc/ssl/vpinfe/privkey.pem;

    location / {
        proxy_pass http://192.168.1.50:8001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The `Upgrade` and `Connection` lines keep the Manager's live updates working.  Replace the name, the certificate paths, the address and the port with your own.

Proxies change between versions, so check these two recipes against the proxy's own documentation.

## A paired VPinFE

A VPinFE you manage from another one remembers the certificate the other device showed when you paired them.  If that device later shows a different one, its row on [Devices](Devices) says **Certificate changed**, and pairing again trusts the new certificate.

## When something looks wrong

- The browser warns about the certificate.  The name you typed is not the name on the certificate, or the browser does not trust who made it.
- The page still says plain HTTP after a restart.  VPinFE could not use the files, and the page says whether one is missing or cannot be read.  Choose them again.
- A proxy in front, and VPinFE still asks for a Confirm.  The proxy's address is not in **Trusted Proxies**, or the proxy does not send the forwarding headers.
