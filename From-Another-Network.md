# From Another Network

You are away from home and want to check your library or change something, or you are on a guest Wi-Fi that cannot see the VPinFE device.  A VPN, a private connection between your devices, gets you there without opening VPinFE to the rest of the internet.

Do not forward VPinFE's port on your router, which means telling the router to pass internet traffic straight to VPinFE.  A forwarded port puts the sign-in page in front of the whole internet, and anyone can read what you send to it, sign-in codes included.

## Where you are

| Where you are | What to do |
|---|---|
| Away from home, on a hotel, work or mobile connection | A VPN, set up below |
| At home, on a guest or other separate Wi-Fi that cannot reach the VPinFE device | The same VPN, or a rule on your router that lets that Wi-Fi reach port 8001 on the VPinFE device.  The router's settings are outside VPinFE |
| On the same network | Nothing.  [Signing-In](Signing-In) is all you need |
| You never want it reachable from anywhere else | Set **Reachable From** to This Device Only in [Settings-Network](Settings-Network).  No network reaches VPinFE then, a VPN included |

## Setting up a VPN

Tailscale is the easy one.  It runs on every system VPinFE does and on iOS and Android, needs no router setup, and gives each device a name you can type.  Another VPN works the same way, as long as it puts your device on the VPinFE device's network or gives the VPinFE device a name you can reach.

1. Install the VPN on the VPinFE device and on the device you will carry, and sign both in.
2. While you are still at home, open the VPinFE device's VPN name in the browser, such as `http://game-room.example.ts.net:8001`, and sign in.  [Signing-In](Signing-In) walks through it.
3. Set up an authenticator app, under **Authenticator** on **VPinFE > Security** in [Settings](Settings).  Away from home you cannot read a code off the VPinFE device's screen, and the app answers for it.
4. Away from home, connect the VPN and open the same name.

Use the same name each time.  A sign-in belongs to the name you typed in the browser, so one name at home and away means one sign-in and no new code.

## Skipping the second code

Some changes ask for a second code, a Confirm.  Your authenticator app answers it, from anywhere.  Over a VPN the traffic is already encrypted, so you can tell VPinFE to skip the second code for it:

1. Open **VPinFE > Security** in [Settings](Settings), and find **Encrypted Connections**.
2. Under **Trusted Networks**, choose **Add Tailscale** if that is your VPN.  For another VPN, choose **Add Network** and type the range of addresses your VPN gives its devices.  The VPN's documentation names it.  VPinFE takes a range up to a /24, so if the VPN's range is wider, type the smaller range your devices use.

Changes from the VPN then go through without a code.  An entry trusts every device on that network, so list only the VPN and not a plain one such as your home Wi-Fi.  [Confirming-a-Change](Confirming-a-Change) lists the changes that ask and explains the entry.

## A certificate

A VPN already encrypts the connection.  To protect it without one, such as when you open VPinFE from a device you cannot install a VPN on, serve it over HTTPS with a certificate.  [HTTPS](HTTPS) covers it.

## When it does not connect

- The page never loads.  The VPN is off on one of the two devices, or you typed the name with the wrong port.  VPinFE answers on port 8001.
- It asks for a sign-in code you already gave.  You typed another name than before.  Use the one you signed in with.
- It asks for a Confirm over the VPN.  The VPN's range is not in **Trusted Networks**.
