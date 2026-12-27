# Sundial architecture

## 1. Components

Sundial has a daemon (`sundiald`), a CLI, and a web view. The daemon is the
only long-lived process. It owns the store and the sync engine.

## 2. Trust boundary

The relay is untrusted: it forwards ciphertext and can drop or delay messages,
nothing more. Devices authenticate each other end to end.

## 3. Store

The store is an append-only log. Each entry is an operation encrypted to the
device group key. The index is a BLAKE3 merkle tree rebuilt from the log on
load.

## 4. Sync

Two devices exchange operations and merge them with a CRDT. The relay is only
a message queue.

The design originally put a search index on the relay. That was rejected
because it would have exposed query patterns; the rejected design is kept in
[`../../sundial-notes/SEARCH.md`](../../sundial-notes/SEARCH.md).

## 5. Status

Encryption is implemented. The sync engine is not wired yet; direct mode is
still Phase 0.

## 6. Open questions

1. Should the relay be self-hostable? Yes — settled: the relay is a separate
   binary.
2. How are device groups revoked?
