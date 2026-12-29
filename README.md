# buccaneer

A Beamtalk library.

## Telemetry

Buccaneer reports each request and each WebSocket connection as events of the
stdlib `Telemetry`. The events and their data below are the interface; the
class that sends them is internal.

| Event | When |
|---|---|
| `[buccaneer, request, start]` | the head of a request was read, or could not be |
| `[buccaneer, request, stop]` | the response is sent, or the request is refused |
| `[buccaneer, request, exception]` | the handler raised. No `stop` follows |
| `[buccaneer, websocket, start]` | a connection was upgraded |
| `[buccaneer, websocket, stop]` | the WebSocket is closed |

Measurements. Times are native and monotonic, sizes are bytes:

- every event: `#monotonic_time`
- every `stop`: `#duration`
- `request` `stop`, each if the request got that far: `#req_header_end_time`,
  `#req_body_start_time`, `#req_body_end_time`, `#req_body_bytes`,
  `#resp_start_time`, `#resp_end_time`, `#resp_body_bytes`, and for a
  compressed response `#resp_uncompressed_body_bytes` and
  `#resp_compression_method`
- `websocket` `start`: `#compress`, whether messages are compressed
- `websocket` `stop`: `#recv_text_frame_count` and `#recv_text_frame_bytes`, and
  the same for the other kinds of frame and for `send`, each if there were any

Metadata:

- every event: `#telemetry_span_context`, the same for the events of one request
  or WebSocket, `#connection_telemetry_span_context`, that of Catalina's
  connection, and `#plug`, the `#displayHandler` of the server
- `#conn`, except on `websocket` `stop` and for a request whose head could not be
  read: the request and what was answered, with `method`, `scheme`, `host`,
  `port`, `path`, `query`, `headers` and `status`. Its class is internal, so its
  other fields may change. The headers may hold cookies and tokens
- `#websock`, on the `websocket` events: the handler of the messages
- `#error`, on a `stop` after a failure: the reason
- `#kind`, `#exception` and `#stacktrace`, on `exception`

A connection looks once, when it opens, whether anybody listens to its requests.
Attach your handler before you start the server.

## Building

```bash
just build
```

## Testing

```bash
just test
```
