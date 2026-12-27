# Sundial

Status: **architecture note.** This note explains what Sundial is and the
cross-cutting decisions. Subsystem detail is normative in the companion notes,
and the code is authoritative once a feature is mature.

- The sync engine: [`SYNC.md`](SYNC.md)
- The cross-cutting design: [`ARCHITECTURE.md`](ARCHITECTURE.md)
- Current status: [`STATUS.md`](STATUS.md)

## 0. Framing

[Sundial](https://example.com/sundial) keeps a personal calendar in sync across
a person's devices. Each device runs `sundiald`, a daemon that owns the
encrypted store; a CLI and a small web view talk to it. The relay moves
ciphertext between devices and never holds a key.

Three components make up the system:

- **the store** — an append-only log of encrypted operations under
  `~/.local/state/sundial/`, indexed with **BLAKE3 merkle trees directly**;
- **the sync engine** — a CRDT that merges concurrent edits;
- **the transport** — a relay that forwards ciphertext it cannot read.

The device/relay relationship is asymmetric and intentional: the device holds
the key, the relay only moves bytes.

### 0.1 The encryption inversion

On a hosted calendar, the server is trusted with the data. On Sundial, the
trusted computing base is the device and its key store; the relay is not
trusted at all. The design rule that follows is:

> **The relay is untrusted. Only a device holding the key can decrypt an
> operation.**

The index is **derived, not stored**: the log is authoritative and the index is
rebuilt on load. A crash cannot leave the index wrong.

## 1. Goals

1. Sync without a trusted server.
2. Merge concurrent edits without conflicts.
3. Work offline.
4. Stay legible: no hidden daemon state.

### 1.1 Non-goals for v1

- Not a general file-sync tool.
- Not a hosted service.
- No shared or multi-user calendars.

## 2. Sync model

An edit becomes an operation; operations are exchanged; devices converge.

There are two sync modes:

- **direct** — two devices on the same network exchange operations without the
  relay when they can discover each other;
- **relayed** — devices that cannot see each other exchange operations through
  the relay.

The relay is a dumb pipe in both modes. See [`SYNC.md`](SYNC.md) for the merge
rules and [`ARCHITECTURE.md`](ARCHITECTURE.md) for the component boundaries.

## 3. Current state

Encryption and the store are **done**; the sync engine is not wired yet.
