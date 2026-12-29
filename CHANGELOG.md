# Changelog

## Unreleased

- The engine behind `Buccaneer` is now `internal`: the HTTP/1.1, HTTP/2 and WebSocket protocol classes with their frames and errors, and helpers such as `Pipeline`, `Compression`, `ExchangeState`, `BuccaneerLogger` and `BuccaneerTelemetry`. So are the methods of `Exchange` that take or answer an `ExchangeState`, a `Compression` or an `HTTP1Socket`, such as `load`, `store:` and `finish`. The compiler refuses all of them in another package (E0401, E0403 for the methods). Still public are `Buccaneer`, `BuccaneerConfig`, `HTTP1Options`, `Exchange`, `BodyPart`, `Headers`, `Status`, `WebSocketOps`, `WebSocketResult` and the errors `AlreadySent`, `HTTPError`, `NotChunked`, `NotOwner`, `NotSentError` and `TransportError`. The next release therefore needs a new series, 0.2.0 (BT-7390).
- The README describes the telemetry events, which stay the way to watch requests.

## 0.1.15

Patch release. WebSocket connections take less memory and keep no request headers. No API change; one telemetry event loses a metadata key.

- **An unfinished WebSocket message takes memory in proportion to its bytes, whatever the size of the pieces.** Every fragment, and every TCP segment of a frame's payload, was kept as a piece of its own at about 40 bytes, so 8 MB in fragments of one byte took over 300 MB. They now go into one binary (BT-7369).
- **An upgraded connection no longer keeps the request's headers**, among them cookies and tokens, which a crash report of the connection's process printed. **Change in behaviour:** the metadata of the `[buccaneer, websocket, stop]` telemetry event therefore has no `#conn`, as in Bandit; `[buccaneer, websocket, start]` still has it (BT-7369).
- Buccaneer itself builds with a Beamtalk that checks the values in `new: #{...}` (nightly builds from 2026-12-28).

## 0.1.14

Patch release. Builds on Catalina 0.2.12. No API change.

- Buccaneer itself builds with Beamtalk 0.10.0 again. The type checker reported a handler type in `BuccaneerConfig`, which is an error in this package. Using 0.1.13 as a dependency was not affected (BT-7111, BT-7171).
- The file handle behind `sendfile:` over HTTP/2 is declared as `IoDevice | Pid`, which the next Beamtalk type checker needs (BT-7150).

## 0.1.13

Patch release. Fixes reading HTTP/2 request bodies over 16 KiB. Like 0.1.12 it needs Beamtalk 0.10.0 or later; until that is released, use a `nightly` or `edge` build.

- `Exchange readAll:` over HTTP/2 answered `body_too_large` for most bodies over 16 KiB, whatever the limit: it took the first part of the body for all of it. It now reads to the end. Over HTTP/1.1, a chunked body of exactly the limit is no longer refused.
- **Change in behaviour:** `readAll:` has one deadline for the whole body, 60 s, so a body that takes longer to arrive is no longer read (an 8 MB upload needs about 1.1 Mbit/s). Before, only each read was limited. `readAll:timeout:` sets another limit: it answers `error: #timeout` however often the client sends something. Over HTTP/2, a `readBody:` that runs out of time now answers `error: #timeout`, as over HTTP/1.1, instead of raising.
- HTTP/2: a client's `SETTINGS_MAX_FRAME_SIZE` outside 16384..16777215 now closes the connection with `PROTOCOL_ERROR`, as RFC 9113 §6.5.2 requires, not `FRAME_SIZE_ERROR`.

## 0.1.12

Patch release. Builds on Catalina 0.2.11, and like it needs Beamtalk 0.10.0 or later (`min-beamtalk`); 0.9.0 is not supported. Until 0.10.0 is released, use a `nightly` or `edge` build. With Catalina 0.2.11, a start that fails because the listen sockets cannot open raises `ListenerError`, whose `reason` is the transport's (`#eaddrinuse`, `#eacces`, ...), on edge builds and from the first nightly after 2026-12-22. No API change in Buccaneer.

## 0.1.11

Patch release. Builds on Catalina 0.2.10 and hpack 0.1.2. With Catalina 0.2.10, a connection's idle read timeout no longer fires up to 1 ms early. `handleData:socket:state:` on the connection handler takes `Object`, as Catalina's handler protocol declares, so the current Beamtalk type checker accepts it. No API change.
