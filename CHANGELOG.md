## Unreleased

- `UrlListUnavailable.cause` and `UrlsUnavailable.causes` tell a list no relay
  answered for (`unreachable`) from a private one that was fetched but not
  decrypted (`undecrypted`), so a caller can avoid prompting the user again on
  every retry. Lookups that give no cause are `unreachable`.

## 0.3.1

- Shorten the package description to the length pub.dev asks for. Nothing
  changed in the code.

## 0.3.0

- Add `UrlSet.blossomInbox(pubkey)` for Blossom inbox server lists (kind
  11708), looked up on the owner's NIP-65 write relays like kind 10063.
- **Breaking:** `UrlListKind` gains `blossomInbox`. An exhaustive `switch`
  over it needs the new case.

## 0.2.1

- `ndkUrlListFn` takes an `auth` policy for its queries (NIP-42). Pass
  `AuthPolicy.never()` to look up someone else's lists without attributing the
  lookup to the logged account.
- `ndkUrlListFn` never falls back to NDK's bootstrap relays: with no discovery
  relay and no write relay to ask, the lookup is `unavailable` without a query.

## 0.2.0

- `ndkUrlListFn` takes a `UrlListCheckStore` to remember when each list was
  last checked. A list checked less than `maxAge` ago resolves from NDK's
  cache without a query, and a list checked before keeps resolving while no
  relay answers. `MemoryUrlListCheckStore` ships with the package.
- `ndkUrlListFn(offline: true)` resolves from NDK's cache and the checks
  alone, without ever querying a relay.

## 0.1.0

- Initial release, extracted from `RelaySet` in `broadcast_queue_shim_for_ndk`
  0.7.0 and renamed to `UrlSet`. Stored maps keep the same format.
- `UrlSet.inbox` and `UrlSet.dm` take one pubkey, like every other leaf. Use
  `UrlSet.union` for several. Stored maps with a `pubkeys` list still load, as
  a union of one leaf per pubkey.
- Add `UrlSet.blossom(pubkey)` for BUD-03 Blossom server lists (kind 10063),
  looked up on the owner's NIP-65 write relays.
- Add `UrlSet.kinds`, so a consumer can reject leaves it cannot use.
- Export `resolveUrlSet` and its `UrlResolution` result.
