# Model Access Gateway

A concurrent HTTP/1.1 gateway in Java that sits in front of a language-model service and enforces per-user, tiered rate limits. For every request it acts as a **server** to the caller and as a **client** of four backend services, each speaking a different wire protocol: RFC 868 Time, WHOIS, Redis RESP2, and an OpenAI-compatible HTTP/JSON model endpoint.

Built for CSC 138 (Computer Networks) at Sacramento State, Fall 2026.

## What I built vs. what was provided

**I implemented** the seven networking methods in `Gateway.java`:

| Method | What it does |
|---|---|
| `readLine()` | Reads one CRLF-terminated line byte by byte; rejects bare LF, EOF mid-line, and header sections over 16 KiB (tracked with a shared counter across all lines) |
| `readRequest()` | Parses the request line and headers (case-insensitive, duplicates rejected), then reads exactly `Content-Length` body bytes |
| `writeResponse()` | Frames an HTTP/1.1 response with a byte-accurate UTF-8 `Content-Length` |
| `currentWindow()` | RFC 868 client: reads 4 big-endian bytes, converts the signed `int` to an unsigned `long`, and divides into 60-second windows |
| `lookupTier()` | WHOIS client: sends `<UserID>\r\n`, reads to EOF with an 8,192-byte cap, and parses the `Tier:` field |
| `increment()` | Redis client: hand-encodes an `INCR` command as a RESP2 array and parses the `:<integer>` reply |
| `serve()` | Validates the request, then runs WHOIS and Redis **concurrently** and makes the allow/deny decision |

**Provided by the course** (included so the repo runs out of the box): `main()`, the `FakeLLMClient` JSON adapter, `readBackendLine()`, `writeSafely()`, configuration parsing, the four backend services in `services/`, and `start.sh`. The original assignment is in [`docs/ASSIGNMENT.md`](docs/ASSIGNMENT.md).

## How a request flows

```text
read + validate HTTP request ──(invalid)──> 400 / 404 / 405
            │
            v
   RFC 868 Time ──> window = seconds_since_1900 / 60
            │
            v
   key = usage:<window>:<UserID>
            │
     ┌──────┴──────┐        (submitted together on virtual threads)
     v             v
   WHOIS        Redis INCR
   (tier)       (attempt #)
     └──────┬──────┘
            v
   attempt <= limit ?  ──no──> 429 (model is never called)
            │ yes
            v
     fLLM query ──> 200
```

Limits: `DEFAULT` users get 3 requests per window; `REGISTERED` users get 10.

## Design decisions

- **Atomic counting with `INCR`, not `GET` + `SET`.** The value Redis returns from `INCR` is this request's attempt number. A read-then-write sequence would let two simultaneous requests both read `2` and both be approved; `INCR` makes the reservation atomic on the Redis side, so the gateway needs no local lock or counter.
- **WHOIS and Redis run concurrently.** Both depend on the Time result, but not on each other, so `serve()` submits both tasks before waiting on either. If either fails, both futures are cancelled and the error becomes a 502. If the thread is interrupted, the interrupt status is restored before reporting the failure.
- **Validate before touching any backend.** Malformed requests are rejected with 400 before Time, WHOIS, Redis, or the model are contacted, so bad input never consumes a user's quota or backend capacity.
- **Unsigned decoding for RFC 868.** The Time service sends an unsigned 32-bit value, but Java's `ByteBuffer.getInt()` is signed. Masking with `& 0xFFFFFFFFL` keeps the value correct for timestamps past 2036.
- **Byte counts, not character counts.** `Content-Length` and RESP bulk-string lengths are computed from encoded byte arrays, so non-ASCII text is framed correctly.

## Build and run

Requires **Java 21+** and Bash.

```bash
# Terminal 1: start the Time, WHOIS, Redis, and fLLM services
./start.sh

# Terminal 2: start the gateway (Java single-source mode, no build step)
java Gateway.java
```

The gateway listens on `http://127.0.0.1:8080/chat`.

## Sample output

A normal request from a registered user:

```text
$ curl -i -X POST -H "X-User-ID: alice" -H "Content-Type: text/plain" \
    --data "How are you today?" http://127.0.0.1:8080/chat
HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
Content-Length: 42
Connection: close

What part of that stands out most to you?
```

The rate limiter for a default-tier user (limit 3):

```text
$ for i in 1 2 3 4; do curl -s -o /dev/null -w "attempt $i -> %{http_code}\n" \
    -X POST -H "X-User-ID: demo-user" -H "Content-Type: text/plain" \
    --data "hello" http://127.0.0.1:8080/chat; done
attempt 1 -> 200
attempt 2 -> 200
attempt 3 -> 200
attempt 4 -> 429
```

Error handling:

```text
$ curl -i -X POST -H "X-User-ID: alice" -H "Content-Type: text/plain" --data "hi" http://127.0.0.1:8080/wrong
HTTP/1.1 404 Not Found
...
Not found.

$ curl -i -X POST -H "Content-Type: text/plain" --data "hi" http://127.0.0.1:8080/chat
HTTP/1.1 400 Bad Request
...
Missing or invalid X-User-ID
```

## Bugs I found and fixed

My graded submission passed 9 of 11 autograder tests. The commit history keeps that version and the fix separate.

1. **`path_not_found_404`.** My 404 response used the reason phrase `Not found` and the body `"Not found. \n"`. The spec requires `404 Not Found` and `Not found.\n`. HTTP clients and test harnesses compare these exactly, so a lowercase letter and one stray space were enough to fail.
2. **`missing_user_id_400`.** `serve()` read the `X-User-ID` header but never validated it. A request with no ID got `null`, built the key `usage:<window>:null`, and was metered and forwarded like a real user instead of being rejected. The fix validates the ID against `[A-Za-z0-9._-]{1,64}` and throws a `RequestException`, which the existing handler maps to 400. In the same change I added the two other checks the spec requires: `Content-Type` must be `text/plain` (parameters such as `charset` allowed) and the query must not be blank. All three run before any backend call.

## Limitations and what I'd improve next

- **No automated test suite in the repo.** I verified behavior manually with `curl`. Next I would script the cases above, plus a concurrent burst for one user, to confirm exactly 3 approvals per window under load.
- **UTF-8 is not strictly validated.** The body is decoded with `new String(bytes, UTF_8)`, which silently replaces malformed bytes. A `CharsetDecoder` set to `REPORT` would reject invalid input instead.
- **One request per connection.** The gateway does not support persistent HTTP/1.1 connections or pipelining, which keeps framing simple but costs a TCP handshake per request.
