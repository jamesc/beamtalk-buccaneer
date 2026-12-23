# Changelog

## 0.1.12

Patch release. Builds on Catalina 0.2.11, and like it needs Beamtalk 0.10.0 or later (`min-beamtalk`); 0.9.0 is not supported. Until 0.10.0 is released, use a `nightly` or `edge` build. With Catalina 0.2.11, a start that fails because the listen sockets cannot open raises `ListenerError`, whose `reason` is the transport's (`#eaddrinuse`, `#eacces`, ...), on edge builds and from the first nightly after 2026-12-22. No API change in Buccaneer.

## 0.1.11

Patch release. Builds on Catalina 0.2.10 and hpack 0.1.2. With Catalina 0.2.10, a connection's idle read timeout no longer fires up to 1 ms early. `handleData:socket:state:` on the connection handler takes `Object`, as Catalina's handler protocol declares, so the current Beamtalk type checker accepts it. No API change.
