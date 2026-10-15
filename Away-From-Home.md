# Away From Home

You open this page to reach your VPinFE from outside your house, to check on the library or change something while you travel.

Use a VPN.  Do not forward VPinFE's port on your router.  A forwarded port puts the sign-in page in front of the whole internet, and everything you type to it can be read on the way.

## Reaching it

1. Connect a VPN that puts you on the same network as the VPinFE computer.  Tailscale is the easy one, since it needs no router setup.
2. Open the VPinFE computer's name on the VPN, such as `http://cabinet.example.ts.net:8001`.  Use the same name each time.  A sign-in belongs to the name you typed in the browser, so the same name at home and away means one sign-in.
3. Sign in with a code from an authenticator app.  Nobody is at the cabinet to read the code on its screen.  Set one up before you leave, under **Authenticator** on **VPinFE > Security** in [Settings](Settings).

## Skipping the second code

A careful change asks for a second code, called a Confirm.  Your authenticator app answers it.  To skip it, tell VPinFE the VPN is encrypted:

1. Open **VPinFE > Security** and find **Encrypted Connections**.
2. Under **Encrypted Networks**, choose **Add Tailscale** if that is your VPN.  For another VPN, choose **Add** and type its range of addresses.

The changes then go through from the VPN without a code.  [Security](Security) lists the careful changes.

[HTTPS](HTTPS) covers the other way to protect the connection, with a certificate.
