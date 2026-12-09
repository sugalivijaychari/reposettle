# 0001: Build tokens on the CIP-56 interfaces

**Status:** accepted

## Context

RepoSettle moves two kinds of token: T-bills (the collateral) and cash (a tokenized deposit). Both legs of every repo must settle together.

On Canton, CIP-56 is the token standard. Its Daml interfaces cover holdings, transfer instructions and allocations. Wallets and apps on the network use them, and an allocation is the building block for settling several legs in one transaction.

## Decision

Implement the T-bill and cash tokens against the CIP-56 interfaces published in the Splice repository, not against a token model of our own. Settle the repo legs through CIP-56 allocations.

## Consequences

- The tokens behave like any other CIP-56 asset, so wallets and other apps can read them.
- Atomic delivery versus payment comes from the standard's allocation flow instead of custom settlement code.
- The Daml package depends on the Splice token-standard packages. Their versions are pinned to the ones cn-quickstart uses.
