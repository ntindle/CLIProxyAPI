# ntindle fork of CLIProxyAPI

This fork tracks [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) and adds
routing by quota reset time, live model discovery for Claude, Codex and Meta subscriptions, client API
keys tied to providers, and a container image with a single data volume. It is built for one
setup: each coding tool talking only to its own provider through the proxy (Claude Code to Claude
subscriptions, Codex to ChatGPT subscriptions, the Muse CLI to a Meta account), with several
accounts of each.

Everything upstream documents still applies. This page covers only what the fork adds.

## What the fork adds

| Setting | Default | Effect |
| --- | --- | --- |
| `routing.fill-first-order: "soonest-reset"` | `"id"` | With `routing.strategy: "fill-first"`, drain the credential whose weekly quota window resets soonest instead of the lowest credential ID. |
| `routing.quota-refresh-interval` | `"30m"` | How often idle Claude and Codex OAuth credentials have their quota windows read from the provider usage endpoint. `"0"` turns it off. |
| `oauth.providers.codex.websockets` | `false` | Every Codex OAuth credential uses the upstream WebSocket transport for downstream WebSocket requests, unless its auth file sets `websockets` itself. |
| `oauth.providers.codex.live-models` | `false` | Read the Codex model catalog from ChatGPT with each Codex OAuth credential and add what the bundled catalog lacks. |
| `oauth.providers.codex.reset-credits` | off | Spend a Codex OAuth credential's banked usage-limit resets while it is blocked. |
| `upstream.claude.live-models` | `false` | Read the model list from Anthropic with each Claude OAuth credential and add what the bundled catalog lacks. |
| `oauth.providers.meta.live-models` | `false` | Read the Muse Code model catalog from Meta with each Meta login and add what the bundled catalog lacks. |
| `client.native-model-lists` | `false` | Claude Code is only shown Claude models; Codex is only shown Codex models. |
| `client.key-scopes` | none | Limit a client API key to the credentials of the providers it lists. |
| (no setting) | on | Serve the Muse Code client endpoints (`/muse-code/models` and friends) so the Muse CLI can use the proxy. |
| (no setting) | on | Record Meta's subscription usage on the credential and pass its event through to Responses clients. |

`docker/fork/config.default.yaml`, the configuration the image writes on first start, has every
one of them turned on. `config.example.yaml` is left exactly as upstream ships it, so it does not
mention them.

### Soonest-reset order

Subscription quota is use-it-or-lose-it: whatever is left in a window when it resets is gone.
`fill-first-order: "soonest-reset"` picks, among the credentials that are available:

1. credentials without a fully used window before credentials with one;
2. the soonest reset of the longest running window (the weekly budget), unknown reset times last;
3. the soonest reset of the shortest running window (the 5-hour session window);
4. the lowest credential ID.

A window that has already rolled over counts as unknown, because the provider starts the next
one only when the credential is used again.

Reset times come from the rate-limit headers of proxied responses
(`anthropic-ratelimit-unified-*`, `x-codex-*`). A credential that is not in use reports nothing,
so the quota refresher reads the usage endpoint for it (`/api/oauth/usage` for Claude,
`/backend-api/wham/usage` for Codex). It only polls a credential whose snapshot is older than
`quota-refresh-interval`, and only when the provider has at least two credentials to order.

With `routing.session-affinity: true` an established session stays on its credential; the order
above decides new sessions and rebinding after a credential becomes unavailable.

### Codex reset credits

ChatGPT grants accounts banked usage-limit resets, the ones Codex offers under `/usage` as
"Redeem reset". Redeeming one restarts every Codex rate-limit window of the account at once, so
the next scheduled reset moves a full window out from the redemption. Each reset expires 30 days
after it is granted. With `reset-credits` on, the proxy spends them for its own Codex logins:

```yaml
oauth:
  providers:
    codex:
      reset-credits:
        mode: "on"              # "off" (default), "dry-run" (log only) or "on"
        min-wait: "6h"          # the shortest block a reset is spent on
        expiring-within: "72h"  # a reset expiring this soon may go to a shorter block; "0" turns this off
        auth-files: []          # only these auth files or credential IDs; empty means every Codex login
```

Every minute it looks at each Codex OAuth login that has its ChatGPT account ID (a reset belongs
to one workspace). A login counts as blocked when the proxy holds it in a quota cooldown (after a
`usage_limit_reached` refusal) or its latest rate-limit headers show a fully used window. A plan
that spends ChatGPT credits past its limit keeps answering, so there the headers are the only
sign. A login that is not blocked costs no request.

For a blocked login it reads `/backend-api/wham/usage` and goes ahead only when ChatGPT also
says the login is limited and a reset applies. It redeems a reset when the block lasts at least
`min-wait`, or at least 30 minutes when the reset that expires first is due within
`expiring-within`. It never redeems when a longer window than the blocked one has used less of
its allowance than the share of it that has passed: restarting that window would cost more than
the reset frees.

The reset spent is the one that expires first, through
`/backend-api/wham/rate-limit-reset-credits/consume`. Just before, the setting and the login are
read again, so turning the feature off or disabling the login stops a redemption already under
way. The request ID is derived from the login and the credit, so a retry after a lost answer is
reported as already redeemed instead of spending a second reset. After a reset the proxy clears
the login's cooldown, reads its windows again and leaves it alone for 10 minutes.

When the usage endpoint says outright that a login is not limited, and reports no limit of a
single model or feature reached (`additional_rate_limits`), while the proxy still holds a quota
cooldown on it, the cooldown is lifted:

- a cooldown on the whole login, at any time: a reset redeemed by hand, or limits ChatGPT reset
  itself;
- a cooldown on single models (model-level cooling), only when it predates a reset this check
  asked for less than 30 minutes ago: recorded no later than 2 minutes after asking (an answer
  that was lost, or refusals already on their way). One recorded later may be that model's own
  limit. A `nothing_to_reset` or `no_credit` answer means no reset happened.

The cooldown stays when the usage answer does not say whether the login is limited, when a
refusal was recorded while the usage was being read, when the setting changed meanwhile, and when
the login was refused again within 2 hours of an earlier lift: then ChatGPT's usage and its
answers disagree, and lifting again would only bring more refusals. The check for a new refusal
and the lift are not one step, so a refusal recorded in the instant between them is lifted once;
its next refusal is then kept by the 2-hour rule. Lifting a cooldown works like the panel's
reset-quota action: it clears every cooldown of the login, so a model that failed for another
reason is tried once more before its own cooldown returns.

Each redemption and each lifted cooldown is logged at info level with `codex reset credits:`;
`dry-run` logs the same decisions and changes nothing.

### Live models

Upstream ships a model catalog and refreshes it from its own repository every three hours. With
`live-models` on, the proxy also asks the provider what each account can use (at startup, then
hourly, and within five minutes of a credential being added) and registers the models the
catalog does not list yet. A discovered model takes its capability metadata from the catalog
model with the closest name and its name, context window and reasoning levels from the provider.
Catalog models are never removed or changed. For Codex, the provider's own catalog entries are
also what Codex clients are served.

For Meta, the list is the Muse Code model catalog (`/muse-code/models` at the root of the origin
the login talks to), read with the login's own key. Models Meta hides from clients, and models
that do not answer in text, are skipped. The catalog is what the Muse CLI shows, through the
[Muse Code endpoints](#muse-code-endpoints), so without this a new Muse model shows up in Muse
and the proxy refuses it with `unknown provider for model` until the bundled catalog catches up.
Only `muse-` models with Muse Code metadata are taken, and their reasoning levels are Meta's
variants in the standard order. A login that holds only a DCA token has its API key minted and
saved before the first read. Meta API keys configured under `meta-api-key` are left alone: they keep
their configured models, or the bundled catalog when they configure none.

### Key scopes

By default any client API key can reach every signed-in account: the proxy resolves a model name
to whichever providers serve it and translates between protocols on the way. `client.key-scopes`
ties a key to providers instead:

```yaml
access:
  api-keys:
    - "sk-claude-4f1c..."
    - "sk-codex-9a2e..."
    - "sk-muse-77b0..."

client:
  key-scopes:
    - key-prefix: "sk-claude-"
      providers: ["claude"]
    - key-prefix: "sk-codex-"
      providers: ["codex"]
    - key-prefix: "sk-muse-"
      providers: ["meta"]
```

A key that starts with `key-prefix` only sees the models of those providers, in every model list
the proxy serves, and a request for any other model is answered `400 model_not_found` without
touching a credential. When several entries match a key the longest prefix wins, and a full key
is a valid prefix. A key that matches no entry is unrestricted.

`providers` takes the provider a credential is registered under (`claude`, `codex`, `meta`,
`xai`, `gemini`, `antigravity`, `kimi`, `devin`, or the name of an OpenAI-compatible provider);
`anthropic`, `openai`, `chatgpt`, `muse` and `grok` are accepted as aliases.

Key scopes cover model lists and every model request, over HTTP and WebSocket. Codex's web
search (`/v1/alpha/search`, `/backend-api/codex/alpha/search`) and voice (`/v1/live` and
everything under `/v1/realtime`) endpoints take no model to resolve and always use a Codex
credential, so a key whose scope does not include `codex` is answered
`403 provider_not_allowed` there without touching a credential. A Realtime client secret is held
to the scope of the key that minted it. Key scopes do not apply in Home mode.

### Ordered account pools

`client.account-pools` names sets of existing credentials. Add `pools` to a key scope to try
those sets in order. The provider scope remains an additional restriction. Credentials keep
one quota, cooldown, refresh owner and concurrency counter even when several routes share them.

```yaml
client:
  account-pools:
    - name: reviewer
      auth-files: [claude-reviewer.json]
      auth-kind: oauth
    - name: shared
      auth-files: [claude-shared.json, codex-shared-team.json]
      auth-kind: oauth
    - name: personal
      auth-files: [claude-primary.json, codex-primary-pro.json]
      auth-kind: oauth
    - name: service-api
      auth-ids: [claude-api-credential-id]
      auth-kind: apikey
  key-scopes:
    - key-prefix: sk-reviewer-
      providers: [claude]
      pools: [reviewer, shared]
    - key-prefix: sk-personal-
      providers: [claude, codex]
      pools: [personal, shared]
    - key-prefix: sk-service-api-
      providers: [claude]
      pools: [service-api]
```

Use the actual auth-file basenames or manager credential IDs; these are exact matches, with no
wildcards or email matching. `auth-kind` is optional (`oauth` or `apikey`). It separates API
spending from subscription credentials; it does not enforce an upstream dollar limit.

Pool order precedes credential priority. Every selection uses the first pool with an eligible
credential for the requested model, falling back on cooldown, unavailable models, or retryable
failures. Session affinity works within that pool and is isolated by client key and policy.
When a dedicated credential recovers, the next selection returns to its pool even if the
session used shared capacity previously. Retries, pins and model prefixes cannot escape the
authorized pools. Streaming keeps the existing pre-output retry rules.

Omitting `pools` preserves legacy provider-only routing; `pools: []` denies all credentials.
Empty groups are valid during provisioning. Invalid or missing group references fail closed.
Restrict **all** ordinary client keys before adding a dedicated login: any key without a pool
restriction still has legacy access. Unmatched keys also remain unrestricted.

Pool keys support `/v1/models`, messages/count_tokens, chat/completions, completions, responses
(HTTP and WebSocket), responses/compact and alpha/search, including the Codex direct aliases,
and Codex voice: `/v1/live`, `/v1/realtime` (WebSocket and WebRTC calls), call sidebands and
hangup, and Realtime client secrets. Other endpoints, Home dispatch and plugin executors reject
pool keys until their selection paths support this policy. Unpooled keys retain their existing
behavior. Model lists include only models registered to eligible accounts. Each execution on a
persistent socket re-resolves the current policy; in-progress upstream requests keep their
selected account.

A voice call stays on the Codex login that created it. Its sideband (`/v1/live/{call_id}`,
`/v1/realtime/calls/{call_id}`, `/v1/realtime?call_id=`) and hangup use that login, are open only
to the key that created the call (the sideband also to the client secret it was created with),
and are refused once the login is no longer in that key's pools. A client secret from
`/v1/realtime/client_secrets` or `/v1/realtime/sessions` acts for the key that minted it: each
use resolves that key's current pools and scope, and a secret cannot mint another. The Realtime
features the Codex upstream lacks (transcription and translation sessions, SIP accept, reject and
refer) answer `501` without touching a credential.

### Muse Code endpoints

The Muse CLI asks its endpoint for more than `/v1/responses`: it reads its model catalog from
`/muse-code/models` at the root of the same origin and does not start without it. The fork serves
these Muse Code endpoints by forwarding them to Meta with a Meta credential and returning the
answer unchanged:

| Endpoint | Used for |
| --- | --- |
| `/muse-code/models` | Model catalog |
| `/muse-code/config` | Client configuration |
| `/muse-code/search` | Web search tool |
| `/muse-code/browser_open` | Web fetch tool |

They take the same client API keys as the rest of the proxy. A key whose scope does not include
`meta` gets `404`. The endpoints that mint or revoke Meta credentials, and telemetry, are not
served. There is no setting; the routes answer `503` when no Meta credential is signed in, and
they are not available in Home mode.

To point Muse at the proxy, pin the endpoint in Muse's `settings.json` (Muse only sends its key
to an endpoint named there, not to one passed with `--base-url`) and give it a client API key:

```json
{
  "endpoint_transport": {
    "base_url": "https://proxy.example.com:8317/v1",
    "auth": "bearer"
  }
}
```

```bash
export META_API_KEY="sk-muse-77b0..."
```

### Meta subscription usage

Meta has no usage endpoint. It reports the account's subscription windows with every Responses
stream, in a `response.subscription_usage` event after `response.completed`:

```json
{"type":"response.subscription_usage","subscription":{"tier":"…",
 "window":{"used_percent":12,"window_duration_mins":300,"resets_at":1791465557},
 "weekly":{"used_percent":5,"resets_at":1791763200}}}
```

The fork records that event on the Meta credential as quota signals, the same way Claude and Codex
rate-limit headers are recorded: `X-Meta-Window-Used-Percent`, `X-Meta-Window-Minutes`,
`X-Meta-Window-Reset-At`, `X-Meta-Weekly-Used-Percent`, `X-Meta-Weekly-Reset-At` and `X-Meta-Tier`
(percentages verbatim, reset times in unix seconds). They appear under `quota` in the management
`auth-files` list, which is what T3 Code's usage view reads, and the soonest-reset order uses
them. A credential reports nothing until something has used it through the proxy.

Responses clients also receive the typed event, although it arrives after the terminal event; the Muse
CLI reads it to show its quota. Other response formats and non-stream responses retain upstream
subscription-telemetry filtering. Every other frame after a terminal event is still dropped.
The v8.0.33 merge keeps this deliberate exception to upstream global filtering; the multi-format
executor test and the fork quota tests cover it.

Reloading a credential file from disk keeps its last observation, since the file does not store
it. This applies to every provider.

## Container image

`ghcr.io/ntindle/cliproxyapi:latest` is built by `.github/workflows/fork-image.yml` from
`docker/fork/`, which layers on top of the repository's own `Dockerfile`.

| | |
| --- | --- |
| Port | `8317` (API, WebSocket and management panel at `/management.html`) |
| Volume | `/data`: `config.yaml`, `auths/`, `logs/`, `plugins/`, `static/` |
| `MANAGEMENT_PASSWORD` | Management key. Without it the panel is disabled unless `management.secret-key` is set. |
| `CLIPROXY_API_KEYS` | Comma-separated client API keys written to `config.yaml` when it is first created. A random key is generated when unset. |
| `TZ` | Time zone for logs. |
| `CLIPROXY_HEALTHCHECK=off` | Disables the container health check, which probes `GET /healthz` over plain HTTP. |

On first start the entrypoint writes `/data/config.yaml` from `docker/fork/config.default.yaml`
with every fork setting above turned on. After that the file belongs to the proxy and its panel.

Build locally from the repository root:

```bash
docker buildx bake -f docker/fork/docker-bake.hcl --load
```

## Staying in sync with upstream

`.github/workflows/fork-sync-upstream.yml` runs every Monday at 09:23 UTC and on demand. It
merges the latest upstream release tag into `main`, runs `.github/scripts/fork-check.sh`, pushes
the merge and publishes a new image. If the merge conflicts or the checks fail it pushes nothing
and opens an issue titled "Upstream sync needs attention" with the conflicting files.

Run it on demand with `gh workflow run fork-sync-upstream.yml`. Add `-f upstream_ref=<tag>` to
merge a specific upstream tag, and `-f branch=<name>` to rehearse the merge on another branch
without publishing an image.

Do not use the "Sync fork" button on GitHub: this fork removes upstream's workflow files and the
button would bring them back.

To merge by hand:

```bash
git fetch https://github.com/router-for-me/CLIProxyAPI.git 'refs/tags/v*:refs/tags/v*'
```

```bash
git merge v8.0.13
```

```bash
git checkout HEAD -- .github/workflows
```

```bash
bash .github/scripts/fork-check.sh
```

The fork changes these upstream files, each by a few lines, so these are where conflicts appear:

| File | Change |
| --- | --- |
| `internal/config/config_types.go`, `internal/config/sdk_config.go`, `internal/config/config.go` | The settings above. |
| `internal/config/config_v8.go` | Places the `meta` settings block at `oauth.providers.meta`. |
| `sdk/cliproxy/service_config.go` | Builds the soonest-reset selector. |
| `sdk/cliproxy/auth/conductor_selection.go` | Treats that selector as built in and keeps it off the ID-ordered scheduler fast path. |
| `sdk/cliproxy/service_lifecycle.go` | Starts the quota refresher, the Codex reset-credit check and the live model sync. |
| `sdk/cliproxy/service_models.go` | Adds live models when a Claude, Codex or Meta credential registers its models. |
| `internal/watcher/synthesizer/file.go` | Applies the Codex WebSocket default to auth files. |
| `internal/registry/codex_client_models.go` | Lays live Codex catalog entries over the installed catalog. |
| `sdk/api/handlers/claude/code_handlers.go`, `sdk/api/handlers/openai/codex_client_models.go` | Filter the model list shown to each native client. |
| `sdk/api/handlers/handlers_execution.go`, `sdk/api/handlers/handlers_stream.go` | Apply key scopes to the providers resolved for a request. |
| `sdk/api/handlers/handlers_interceptors.go` | Applies key scopes to every model list. |
| `internal/api/server_routes.go` | Registers the Muse Code endpoints. |
| `internal/runtime/executor/meta_executor_stream.go`, `internal/runtime/executor/meta_executor_execute.go` | Record Meta's subscription usage event. |
| `sdk/cliproxy/auth/quota_signals.go` | Accepts the `X-Meta-*` quota signals. |
| `sdk/cliproxy/auth/conductor_lifecycle.go` | Keeps the quota observation when a credential file is reloaded. |
| `sdk/api/handlers/openai/openai_responses_handlers.go` | Passes the subscription usage event after the terminal event. |
| `internal/runtime/executor/helps/claude_device_profile.go`, `internal/runtime/executor/helps/claude_client_detection.go` | Present Claude Code 2.1.321 while native-client checks keep the 2.1.280 floor ([below](#claude-code-identity-for-fable-52)). |
| `internal/runtime/executor/claude_executor_cloaking.go`, `internal/runtime/executor/claude_executor_request.go`, `sdk/cliproxy/oauth_probe.go` | The 2.1.321 version string and the Fable 5.2 / Mythos 5.2 handling. |

Everything else the fork adds lives in files upstream does not have.

Since v8.0.52 upstream parses and edits JSON with `github.com/MoeForge/moego/ojson`, which has the
`gjson` and `sjson` API in one package, and no longer depends on `tidwall/gjson` or `tidwall/sjson`.
Fork code uses `ojson` as well. A fork change written against an older base still imports
`tidwall/*` and fails to build after a sync: switch the import and rename `gjson.`/`sjson.` to
`ojson.`.

### Claude Code identity for Fable 5.2

Anthropic refuses `claude-fable-5-2` below Claude Code 2.1.290, and upstream presents 2.1.280
([router-for-me/CLIProxyAPI#7386](https://github.com/router-for-me/CLIProxyAPI/issues/7386)). Since
2026-11-09 (`6b4fe24`) the fork presents a native Claude Code 2.1.321 macOS arm64 build instead:
its User-Agent, `@anthropic-ai/sdk` 0.128.0 and runtime v26.12.1, recorded through a local stub
server. Native-client detection, the measured helper envelopes and legacy passthrough compare
against the 2.1.280 floor (`nativeClaudeClientFloorProfile`), so the clients treated as native did
not change. Fable 5.2 and Mythos 5.2 get `per-turn-control`, as 2.1.321 sends it to them. Fable 5.2
also gets the preserved-thinking opt-in and progress display. Neither gets the Fable 5.1
reporting-outcomes block or its `claude-opus-5` fallback. `claude_executor_fable52_test.go` covers
the model handling.

When an upstream release raises its own baseline, take upstream's identity values, version strings,
tests and 5.2 handling, and drop ours where upstream's covers the same models. Keep the floor helper
unless upstream changed native detection itself.

### Upstream v8.0.58 selection boundary

The account-pool selector forwards request context and client headers into upstream's
request-aware availability checks, including the pass that chooses the first available pool.
This preserves Codex's outer-token versus SIWC-token selection before pool priority is chosen.
`TestForkAccountPoolsPreserveRequestCredentialTrack` covers header, context, ordinary, and
unpooled requests. Keep both pool filtering and this request boundary in future merges.
