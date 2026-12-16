# Changelog

## 0.1.11

Patch release. Builds on Catalina 0.2.10 and hpack 0.1.2. With Catalina 0.2.10, a connection's idle read timeout no longer fires up to 1 ms early. `handleData:socket:state:` on the connection handler takes `Object`, as Catalina's handler protocol declares, so the current Beamtalk type checker accepts it. No API change.
