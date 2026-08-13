# Local OpenClaw (podman)

Runs the same OpenClaw gateway as `../ocp`, locally via `podman kube play`.
Persistent (named volume `openclaw-home`), reachable on `<host>:18789`,
token-gated.

## Prerequisites

A running podman machine (Linux VM):

```bash
podman machine init      # first time only
podman machine start
```

## Configure

Set a real OpenAI key in `openclaw.yaml` (replace `REPLACE_ME` in the
`openclaw-llm` Secret), and optionally regenerate the gateway token:

```bash
openssl rand -hex 32     # paste into the openclaw-gateway-token Secret
```

## Run

```bash
# Bind all interfaces so the gateway is reachable from the Mac host and
# other machines on the network (not just the podman VM's loopback).
podman kube play --publish 0.0.0.0:18789:18789 openclaw.yaml
```

The publish address controls who can reach the gateway (access is
token-gated regardless):

- `0.0.0.0:18789:18789` — all interfaces: reachable from the Mac host and
  the LAN. Use this if `127.0.0.1` didn't work for you.
- `127.0.0.1:18789:18789` — loopback only: reachable only from the machine
  running podman.

The manifest sets no `hostPort`, so nothing is exposed without `--publish`.

If host port `18789` is already in use, map any free host port to the
container's `18789` and adjust the URLs below accordingly, e.g.:

```bash
podman kube play --publish 0.0.0.0:18790:18789 openclaw.yaml
# → reachable on http://<host>:18790
```

## Use

- Endpoint: `http://<host>:18789` (e.g. `http://localhost:18789`, or the
  Mac's LAN IP from another machine)
- Auth: `Authorization: Bearer <token from the Secret>`
- Health check:
  ```bash
  curl http://localhost:18789/healthz
  ```

## Manage

```bash
podman pod ps                       # status
podman logs openclaw-gateway        # gateway logs
podman kube down openclaw.yaml      # stop & remove (keeps the volume)
podman volume rm openclaw-home      # wipe persistent state
```
