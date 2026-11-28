---
name: solidity-comments
description: "Solidity comment conventions for univocity: NatSpec on exported functions, signposting crypto libraries, and linking the platform auth model and MMR wire format."
when_to_use: Writing or reviewing Solidity in univocity src/, script/, or test/.
paths: ["**/*.sol"]
user-invocable: false
---

# Solidity comments

**Scope:** Solidity in **univocity** (`src/`, `script/`, `test/`).

Forestrie is a **highly distributed system**. On-chain verification assumes
off-chain grant publication, log hierarchy, and signer behaviour documented
across repositories. Comments must make those obligations reachable without
duplicating platform docs.

## Principles

1. **Signpost, don't silo.** State how the contract or library fits the wider
   auth and checkpoint flow; name off-chain dependencies and on-chain
   invariants.
2. **Brief with a pointer.** One or two sentences plus a doc link is enough
   unless the interaction is security-critical.
3. **Explain purpose, not syntax.** NatSpec describes **role**,
   **invariants** and **trust assumptions**, not a narration of each opcode.
4. **Non-obvious details only at line level.** Use `//` for surprising
   mechanics (gas bounds, calldata layout, MMR edge cases).
5. **Full coverage of public surfaces.** Every **public** and **external**
   function, event, error and exported type needs `@notice`; document
   `@param` / `@return` when types alone do not convey constraints.

## Cross-repo signposts

Prefer stable GitHub blob links in `@dev` or `@notice`:

```solidity
/// @notice Verifies a checkpoint grant against the owner log's published root.
/// @dev Off-chain grant shape and inclusion rules:
/// https://github.com/forestrie/protocol/blob/main/arc/arc-0019-grant-verification-model.md
```

| Target | Link form |
|--------|-----------|
| Repo-local ADR/ARC | `https://github.com/forestrie/univocity/blob/main/docs/arc/…` |
| Protocol decisions (ADR-0045/0064/0065, ARC-0019) | `https://github.com/forestrie/protocol/blob/main/adr/…`, `…/arc/…` |
| Platform ADR/ARC | `https://github.com/forestrie/devdocs/blob/main/arc/…` |
| SCRAPI / Workers | `https://github.com/forestrie/canopy/blob/main/docs/…` |
| Go services | `https://github.com/forestrie/arbor/blob/main/services/…` |
| MMR receipt shapes | [draft-bryce-cose-receipts-mmr-profile](https://github.com/robinbryce/draft-bryce-cose-receipts-mmr-profile) |

Name the **remote component**, the **contract** (route, COSE label, storage
slot), and what this code **assumes** versus **guarantees**. Signpost the
crypto modules (`src/cosecbor/cosecbor.sol`, `src/checkpoints/lib/`) rather
than re-describing COSE structure in every contract. The platform auth
model: [univocity ARC-0017 auth overview](https://github.com/forestrie/univocity/blob/main/docs/arc/arc-0017-auth-overview.md)
and [protocol:ARC-0019](https://github.com/forestrie/protocol/blob/main/arc/arc-0019-grant-verification-model.md).

## What to write at each level

| Level | Comment answers |
|-------|-----------------|
| **File / contract** | Role in checkpoint verification; trust boundaries |
| **Library** | Crypto or encoding obligation; callers' preconditions |
| **Function** | Authorisation step performed; revert conditions worth knowing |
| **Line** | Non-obvious mechanics only |

## Imports

Use **explicit named imports** only, in `src/`, `script/` and `test/`:
`import {IUnivocity} from "@univocity/interfaces/IUnivocity.sol";`, never
`import "forge-std/Script.sol";`. Import by name only what you use.

## Comment wrapping

All comments (NatSpec, block and line comments):

- **Soft wrap at 79**, preferring breaks at punctuation.
- **Hard wrap at 100.** Move the overflowing word to the next line; never
  split a word or identifier. A name too long to fit may overflow its line.
- **URLs are exempt** when they start at or before column 40; otherwise
  break so the URL starts by column 40 on the next line.
- **Tag continuation:** wrapped lines of `@param`, `@return`, `@notice` and
  `@dev` indent 4 spaces past the tag line's content.
- **Second pass:** re-join consecutive short lines whose join stays within 79.
- **Run `forge fmt` last** (`line_length = 79` in `foundry.toml`) and never
  re-wrap by hand afterwards; CI runs `forge fmt --check`.

## When editing

- Security-sensitive or cross-repo behaviour: update NatSpec in the same
  change.
- Do not copy ARC/ADR prose into source; link and state the local obligation.
