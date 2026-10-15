# HTTPS

You open this page to stop people on your network reading what you send to VPinFE.  Most people never need it: on a home network with nobody else on it, plain HTTP works with no setup.

VPinFE serves plain HTTP and makes no certificate of its own.  If you want HTTPS, bring a certificate and choose one of two ways.  When you reach VPinFE over HTTPS:

- Sign-in codes and the sign-in cookie cannot be read by someone listening on the network.
- The careful changes skip the second code.  [Security](Security) explains which changes those are.

Afterward, type `https://` in the browser, with the name on the certificate.

## Use a certificate directly

VPinFE answers on its network port with HTTPS.  Use this when you already have a certificate for the VPinFE computer's name.  Tailscale makes a real one with one command, and Let's Encrypt and mkcert work too.  The name on the certificate must be the name you type in the browser.

1. Open **VPinFE > Security** in [Settings](Settings), and find **HTTPS**.
2. Choose **Choose Certificate**.
3. Pick the **Certificate File** and the **Key File**, then choose **Use**.
4. Restart VPinFE.  The change takes effect on the next start, and the page says **Serving HTTPS from the next start** until then.

The cabinet's own windows keep working, because they talk to VPinFE on the computer itself over plain HTTP, and that is closed to the network.

If VPinFE cannot read the files, it starts on plain HTTP and says so on this page, so a bad file never locks you out.  Choose them again.  **Change Certificate** picks different files, and **Serve Plain HTTP** stops using the certificate on the next start.

## Put a proxy in front

A proxy is a program such as Caddy or nginx that holds the certificate and passes requests on to VPinFE.  Use this when one is already running on your network.  The proxy has to send the standard forwarding headers, which tell VPinFE who is calling and that the call came over HTTPS.  The step from the proxy to VPinFE is plain, so keep the two on a network you trust, and keep VPinFE's own port closed to everything else if you can.

1. Set up the proxy with the recipe below.
2. In **VPinFE > Security**, under **Trusted Proxies**, choose **Add** and type the proxy's own address, such as `192.168.1.20`.

**Trusted Proxies** takes one address at a time, never a range.  Without the entry, VPinFE ignores what the proxy says.  A proxy on the VPinFE computer itself only counts once VPinFE also serves HTTPS, so a proxy there needs the certificate route as well.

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

The `Upgrade` and `Connection` lines keep the Console's live updates working.  Replace the name, the certificate paths, the address and the port with your own.

These two recipes follow each proxy's documentation.  They were not run against a VPinFE computer for this page.
