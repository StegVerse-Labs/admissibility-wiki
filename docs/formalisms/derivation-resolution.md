---
title: Derivation Resolution
---

# Derivation Resolution

## Claim

A derivation is performed at a resolution set by the purpose of the act requiring it.

Standing over a receipt chain is not one question at one cost. A caller who needs to know whether a chain head still matches an anchored pin does not need a full replay, and a determination that releases a payment must never rest on less than the resolution its consequence requires. Derivation Resolution is the formalism that binds the resolution of a derivation to the purpose of the act that requires it, states the price of the derivation as a function of that binding, and requires every verdict to carry the resolution it was derived at.

## The three resolutions

```text
HEAD     derivation over chain heads and anchored pins
SEGMENT  derivation over segment closes, standing at span granularity
RECEIPT  full replay of the receipts in the span
```

Broader segments derive at lower cost and lower resolution. Price is a function of span and resolution together: the same span costs more at RECEIPT than at SEGMENT, and more at SEGMENT than at HEAD.

## The floor

The purpose of the act sets the floor. A determination, or an act that releases a payment, is never taken at segment resolution. A caller may always derive finer than the floor. A caller may never derive coarser.

```text
purpose(act) -> minimum resolution
caller choice  -> any resolution at or above the floor
```

## Lazy descent

Derivation descends only where it must. A derivation taken at SEGMENT resolution that finds every segment in agreement completes at that resolution. Where a segment disagrees, descent follows the failure geography into the mismatching segment alone and derives that segment at RECEIPT resolution. Segments that agree are not re-derived.

## Verdicts carry their resolution

Every verdict states the resolution it was derived at, in its own bounds. A coarse verdict read as a fine one is an overread: a HEAD verdict establishes that heads and pins agree, and nothing about the receipts beneath them; a SEGMENT verdict establishes standing at span granularity, and nothing finer.

## Segment closes and the open tail

A segment close is a prepaid derivation: the derivation over that span was performed and receipted when the segment closed, and later derivations over the closed span stand on it. The open tail past the last segment close has no prepaid derivation. It derives at RECEIPT resolution by necessity, and completes its standing at its close. The freshest span is therefore the dearest at full standing.

## The Demo Library

Every instantiation of the build contains its own Demo Library: the facts of state it stands on. Genesis and seed facts, tables, segment closes, pins, verdicts cited by digest, census, and performance rows are members of the instantiation itself, in the same way a conformance proof is a member of the suite it proves. An instantiation that cannot show the facts of state it stands on has not shown its standing.

## Payment for use

Use of a derivation is payable in place, three ways: to the contributor whose work is used, to the host whose instantiation serves it, and over the rails the derivation crosses. Attribution stands as the payment address. The price of a derivation is derived from the span and resolution it is taken at, under the source record; this page states the grammar and sets no price.

## Non-claims

```text
This formalism does not claim that a HEAD or SEGMENT verdict establishes receipt-level facts.

This formalism does not set prices. Prices derive from span and resolution under the source record.

This formalism does not grant execution, release, or payment authority to any derivation.

A Demo Library is a member of its instantiation, not a separate authority over it.
```

## Continuation boundary

The source of record is Section 14 of the Understanding of Record, GEN 04, landed 2026-12-06, carried in the Governance Record Suite GEN 01 (Component 07). This wiki owns the public vocabulary and the bounded statement of the formalism. The filed Understanding remains the source authority where any wording differs.
