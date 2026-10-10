# For Integrators

VPinFE serves an HTTP API at `/api/v1`, on the same port as the Console.  The Console and the Remote both use it, so what they do, your program can do.  The reference is [docs/http_api.md](https://github.com/superhac/vpinfe/blob/master/docs/http_api.md).

The API is marked unstable and may change without notice, so pin to a release.

## Find your way around

- `GET /api/v1` says what this install is and what it can do.  Read it first.
- `/api/v1/docs` is the generated reference, and `/api/v1/openapi.json` is the same as a spec for a client generator.
- The port is **HTTP Port** under VPinFE > Network, 8001 by default.

## Games have an id

Address a game by its `id`.  It is minted once, survives renames, rematches and table updates.  The VPS id is an attribute, not the key: it can be empty or shared.

## Features may be absent

Discovery lists capabilities, each saying whether it works here and why not.  A feature switched off on an install is left out entirely.
## Listen, do not poll

`GET /api/v1/events` is a Server-Sent Events stream.  Each event is named, such as `game.selected` or `play.state_changed`, and `?events=` takes a comma-separated filter.  Some events say only that something changed, so re-read what you hold.

## Know the network

The API has no accounts and no tokens.  Whatever can reach the port can do everything, including editing the library and launching games.  VPinFE answers on every interface by default, which the Remote needs.  Set **HTTP Address** to 127.0.0.1 and restart to keep it on this device, at the cost of the Remote and mobile pages from other devices.  Run it on a network you trust.

## Related

[docs/common.md](https://github.com/superhac/vpinfe/blob/master/docs/common.md) describes the shared layer under it, and [docs/remote.md](https://github.com/superhac/vpinfe/blob/master/docs/remote.md) the Remote, itself a client.
