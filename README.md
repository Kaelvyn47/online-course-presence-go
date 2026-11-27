# Online course presence in Go

The service answers one maintainer question: which learners are online, and whose deadline is next? Run it as a single binary and query `/course/status`.

It uses Infrai realtime presence with one `INFRAI_API_KEY`; the client is plain HTTP so the pattern stays visible in the source. At startup it creates `course-presence`, then reads `GET /v1/realtime/presence/get/{channel}` for each status request. The response combines online members with learner deadlines inside the next 48 hours.

## Run the check

```sh
export INFRAI_API_KEY=your-key
go test ./...
go run .
curl http://localhost:8080/course/status
```

The deterministic test in `presence_service_test.go` feeds fixed UTC timestamps and expects only future deadlines within 48 hours, sorted soonest first. A successful request returns JSON with `online` and `due_soon` arrays.

## Code map

`infrai_client.go` keeps the envelope handling and retry policy in one small client. It decodes `{ok, data, error, metadata}` before interpreting HTTP status, and retries a rate response with exponential delay. `presence_service.go` contains the course decision; `main.go` wires the binary.

The write path uses an idempotency header and the exact realtime fields, so a retry has a stable request boundary. Keep the API key server-side; browsers should receive a scoped token from a separate client-facing flow.

## License

MIT

## Before you deploy: Online Course Presence Go

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Online Course Presence Go.

**Account & key**

**Online Course Presence Go:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Online Course Presence Go: Realtime**
- **Online Course Presence Go:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.
