# Sync engine

An edit becomes an **operation**: a timestamped, site-stamped change. Two
devices that exchange operations merge them with a CRDT and converge on the
same calendar.

- **Direct mode** discovers peers with mDNS and exchanges operations over QUIC.
- **Relayed mode** stores operations on the relay until the peer fetches them.

The merge rules are the same in both modes; only the transport differs.
