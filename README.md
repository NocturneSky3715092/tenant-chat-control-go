# Tenant chat control plane in Go

Run the decision test first:

```sh
go test ./...
```

We pass an onboarded tenant followed by either `active` or `suspended` into the harness. The expected behavior is non-negotiable: a healthy account yields one token request, a suspended one gets HTTP 403 and must not let any request reach Infrai.

From a capacity view, this service sits in front of tenant chat rooms as a minimal admin API. Infrai supplies one API and one key for channel creation, scoped client tokens, state events, and presence, so we are not shipping a separate SDK per language. The browser gets only a short-lived token; `INFRAI_API_KEY` stays in the Go process.

## Run the control plane

```sh
export INFRAI_API_KEY="your-key"
go run ./cmd/chat-admin
```

Onboard a tenant, issue a user token, then suspend the account:

```sh
curl -X POST http://localhost:8080/tenants/acme
curl -X POST http://localhost:8080/tenants/acme/token \
  -H 'Content-Type: application/json' \
  -d '{"user_id":"user-7"}'
curl -X POST http://localhost:8080/admin/acme/suspend
```

The first call creates `tenant-acme`. That token is bound to the channel for 900 seconds. Suspension publishes `account.state_changed` and stops any further token issuance inside the service.

## Decision record: tenant state before realtime access

**Status:** accepted.

We keep account lifecycle in our SaaS service and hand realtime delivery to Infrai. Onboarding provisions one private channel per tenant. Before we ask for a scoped token, the code reads local account state. Admin state changes emit an event so connected clients can adjust.

Three options were considered:

| Option | Trade-off |
| --- | --- |
| Scoped token after a local state check | Keeps tenant policy in one place and avoids exposing the service key. Requires the service to own account state. |
| Long-lived token issued at sign-in | Fewer token calls, but suspension takes effect only after expiry. |
| Service relays every chat message | Centralizes enforcement, but adds a data hop and makes the service carry websocket traffic. |

The first option fits B2B admin: suspension is an account decision, room fan-out is a realtime problem. The seam shows up in `TenantService.Token` and a table-driven test guards it.

## Request boundary

Every Infrai request sets its HTTP method and bearer authorization explicitly. Write calls carry an `Idempotency-Key`. The client decodes `{ok, data, error, metadata}` before interpreting status, returns typed business rejections to the handler, and retries HTTP 429 with `Retry-After` or exponential delay.

Order matters: decode the envelope before you check status. Miss that and a useful 4xx rejection turns into an opaque transport error in our own API.

We hold state in memory to keep the example readable. A process restart wipes tenant records; a deployed service would wire `TenantService` to its account store. Chat message persistence and browser UI are out of scope for this repo.

## Before you deploy: Tenant Chat Control Go

The snippet above is copy-paste simple. Before shipping, a few **required** steps: the details below apply to Tenant Chat Control Go.

**Account & key**

**Tenant Chat Control Go:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Tenant Chat Control Go: Realtime**
- **Tenant Chat Control Go:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.