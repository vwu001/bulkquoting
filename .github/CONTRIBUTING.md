# Contributing

## Definition of Done
A change is “done” when:
1) The behavior is implemented,
2) The Codex reflects the new truth,
3) Contracts are versioned (if API/event changes),
4) Tests cover key paths.

## Codex rules
- If it’s not in the Codex, it’s not real.
- Domain language is canonical.
- State machines define valid transitions (UI must not guess).

## ADR rules
- Any decision that is hard to reverse gets an ADR:
  - data model choices
  - event semantics & ordering
  - auth patterns
  - hosting/runtime
