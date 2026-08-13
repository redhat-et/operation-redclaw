# operation-redclaw

Deploy an OpenClaw gateway two ways:

- **`ocp/`** — OpenShift (Deployment + Service + Route), namespace `exec`.
- **`podman/`** — Local, via `podman kube play`.

Both are token-gated and read the LLM key from a Secret.

## Secrets (required)

Two Secrets, same in both offerings. Each is a `stringData` field you edit in place:

| Secret | Field to set | Where — OpenShift | Where — podman |
|---|---|---|---|
| `openclaw-gateway-token` | `stringData.token` | `ocp/secret-gateway-token.yaml` | `podman/openclaw.yaml` (1st Secret block) |
| `openclaw-llm` | `stringData.api-key` | `ocp/secret-llm.yaml` | `podman/openclaw.yaml` (2nd Secret block) |

- **`token`** — bearer token clients present to reach the gateway. Generate one with `openssl rand -hex 32` and paste it in.
- **`api-key`** — your **OpenAI** key (`sk-...`); replace the `REPLACE_ME` placeholder. Must match the provider in `ocp/configmap.yaml` / `podman/openclaw.yaml`.

> Not an OpenAI key? An `sk-ant-...` (Anthropic) key will 401 against the OpenAI endpoint. Either supply an OpenAI key or switch the provider block to Anthropic.

## OpenShift (`ocp/`)

```bash
oc new-project exec   # or: oc project exec

# 1. Set the token in ocp/secret-gateway-token.yaml   (stringData.token)
# 2. Set the key   in ocp/secret-llm.yaml             (stringData.api-key)
# 3. Deploy
oc apply -k ocp/

oc -n exec get route openclaw -o jsonpath='{.spec.host}{"\n"}'   # URL
```

To keep the real key out of the committed file, skip editing `ocp/secret-llm.yaml`
and create the Secret directly instead:

```bash
oc -n exec create secret generic openclaw-llm \
  --from-literal=api-key=sk-... --dry-run=client -o yaml | oc apply -f -
```

Access: `https://<route-host>/` with header `Authorization: Bearer <token>`.

## Local (`podman/`)

Set both secrets in `podman/openclaw.yaml`: `stringData.token` (1st Secret block)
and `stringData.api-key` (2nd Secret block, replace `REPLACE_ME`). Then:

```bash
podman kube play --replace --publish 0.0.0.0:18789:18789 podman/openclaw.yaml
```

To keep the real key out of the file, leave `REPLACE_ME` in place and substitute
at launch instead:

```bash
export OPENAI_API_KEY=sk-...
sed "s|REPLACE_ME|$OPENAI_API_KEY|" podman/openclaw.yaml \
  | podman kube play --replace --publish 0.0.0.0:18789:18789 -
```

Access: `http://localhost:18789/` (or `http://<mac-lan-ip>:18789/`) with header
`Authorization: Bearer <token>`. Use `0.0.0.0` to reach it from other machines,
`127.0.0.1` for loopback only. Details: [`podman/README.md`](podman/README.md).

## Notes

- Re-applying the key needs a pod restart: `oc -n exec rollout restart deploy/openclaw`, or re-run `podman kube play --replace ...`.
- The committed Secret values are placeholders — replace them before real use.
