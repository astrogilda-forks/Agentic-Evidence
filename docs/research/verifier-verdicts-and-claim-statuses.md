<!-- SPDX-License-Identifier: Apache-2.0 -->

# Verifier verdicts and the claim statuses proposed in #6

**Status:** Research write-up.
Nothing here is a decision, a schema change or an implemented capability.

**Disclosure:** I maintain [agent-evidence-vectors](https://github.com/probityai/agent-evidence-vectors), the verifier and the tool-descriptor-digest corpus compared here. I am not an OWASP maintainer of this project.
**Informs:** [#6](https://github.com/OWASP/Agentic-Evidence/issues/6) ([ADR-0015](../../DECISIONS.md#adr-0015--record-provenance-and-claim-status-semantics), [#42](https://github.com/OWASP/Agentic-Evidence/pull/42)), [#4](https://github.com/OWASP/Agentic-Evidence/issues/4) ([ADR-0016](../../DECISIONS.md#adr-0016--descriptor_digest-carries-a-profile-comparison-requires-equal-profiles), [#41](https://github.com/OWASP/Agentic-Evidence/pull/41)).

This write-up maps against ADR-0015 and ADR-0016. Both are merged into `DECISIONS.md` with status Proposed, and it decides neither.

## Question

The offline verifier in [agent-evidence-vectors](https://github.com/probityai/agent-evidence-vectors) judges signed run records and gives a decision per record. How do its outputs line up with the four statuses in ADR-0015 clause 5 (`supported`, `supported_by_assertion_only`, `contradicted`, `insufficient_evidence`), and where do they not?

## Method

Read the verifier's own documentation: the [decision and verdict codes](https://github.com/probityai/agent-evidence-vectors/blob/7fd5f3d90be7fb1ebb1d4bdeb990f00579f580bf/docs/guides/offline-verify.md) and the [verifier contract](https://github.com/probityai/agent-evidence-vectors/blob/7fd5f3d90be7fb1ebb1d4bdeb990f00579f580bf/docs/reference/verifier-contract.md#receipt-verdict-codes). Compare each output with clauses 4 and 5 of ADR-0015 and with the comparability rule in ADR-0016.

## Findings

1. The verifier's `decision` has two values, `supported` when the record verifies and `contradicted` when it does not. A valid record also carries a verdict code: none when every substrate row is attested under the consumer's keys, `NOT_PUBLICLY_VERIFIABLE` when a row is unattested or rests on a published test key, `NOT_RECONSTRUCTIBLE` when the rows rest on no sealed observation record. A valid report takes the code of its worst row tier.
2. The two limit codes sit on the assertion axis of ADR-0015. Under clause 5, any `asserted` carrying element gives `supported_by_assertion_only`, so both limit codes map there. ADR-0015 keeps weakest link only as the default when a claim names no carrying elements (see its Alternatives), which is the only place the verifier's worst-row rule corresponds to it directly. The first row of the table is the exception: a verifier `supported` with no code is not ADR-0015's `supported` unless the carrying elements also arrived on an observing channel.

   | Verifier output | ADR-0015 status | Where they differ |
   |-----------------|-----------------|-------------------|
   | `supported`, no code | `supported` only if each carrying element is `observed` or `verified` | The verifier checks signatures and hashes, not the channel the event was seen on. |
   | `NOT_PUBLICLY_VERIFIABLE` | `supported_by_assertion_only` | The verifier reports the worst row tier. ADR-0015 reports it per carrying element, so a row outside the carrying list does not lower the status. |
   | `NOT_RECONSTRUCTIBLE` | `supported_by_assertion_only` | The same difference. The verifier's code also says that no sealed observation record exists, which ADR-0015 would show as the absence of an `observed` element. |

   An `attested` row is not `observed` or `verified`. In this project trust comes from the channel a record arrived on. A signature shows who signed a row, not that an independent point observed the event, so an attested row maps at most to the trust of whoever signed it.
3. `contradicted` is wider than ADR-0015's, and two codes straddle the line. The contract lists five failure codes. `LEAF_HASH_MISMATCH` (carried bytes do not hash to the digest stated for them), `PROOF_BROKEN` (a record's hash does not reach the signed batch root) and `SUMMARY_MISMATCH` (a summary that disagrees with its own rows) are conflicts between comparable elements, so they read as `contradicted` under ADR-0015 clause 5. `CLAIM_NOT_BOUND` is two cases under one code: "A readable claim disagrees with the sealed record behind it" is a conflict, and "or cites none that can carry it" is a missing required element, which reads as `insufficient_evidence`. `MALFORMED` (unreadable, a broken shape rule, or a signed root that commits to records the document does not carry) is a missing or not comparable required element, so it reads the same way. The verdict code alone does not split `CLAIM_NOT_BOUND`, and `PROOF_BROKEN` has the same limit, because its registry codes include `batch-root-missing`. A mapping between the two projects should keep that difference visible.
4. Comparability is outside the receipt verifier's decision today. Whether two digests were computed over the same bytes is the question in #4, and the receipt verifier does not ask it. The reader in the [tool-descriptor-digest corpus](https://github.com/probityai/agent-evidence-vectors/tree/7fd5f3d90be7fb1ebb1d4bdeb990f00579f580bf/corpora/vectors-tool-descriptor-digest) does, with its own outcomes (`match`, `contradicted`, `gap`, `refused`). Its cases apply the rule stated in #4, which [ADR-0016](../../DECISIONS.md#adr-0016--descriptor_digest-carries-a-profile-comparison-requires-equal-profiles) restates in clauses 2, 3 and 5:
   - Unequal or missing profiles are a gap and never a contradiction. Six cases cover this, for example `gap-profiles-differ-digests-coincide`. Two of the six, `gap-observation-without-profile` and `gap-pin-without-profile`, treat a missing profile as a gap, as #4 states it. ADR-0016 clause 1 makes `profile` required, which the corpus does not test.
   - Equal profiles with different digests stay `contradicted`, which is ADR-0016 clause 5. Five cases cover this, for example `contradicted-description-rewritten`. Without this half a different profile would turn a real change into a gap.
   - Three parts of ADR-0016 are not covered. Each case holds one pin and one observation, each with a profile identifier, so there is no `profile_revision` (clause 2), no set of candidate observations (clause 2) and no listing completeness. A `partial` listing on either side (clause 11) therefore never makes a comparison a gap.

   ADR-0016 clause 7 defines `agentic-evidence/1` over the complete descriptor as received, so a change confined to `annotations` moves its digest. The corpus has the same split but not that profile: its `whole-descriptor.omit-absent.jcs` leaves out `_meta` (`match-whole-descriptor-ignores-meta`), and none of its three profiles is `agentic-evidence/1`. `contradicted-annotation-change-whole-descriptor` shows an annotation change moving the digest under a profile that covers annotations, and `match-annotation-change-outside-the-profile` shows it leaving the digest unchanged under one that does not. A digest under `agentic-evidence/1` and one under a narrower profile never compare under clause 2, which is the design.

## Limitations

The verifier judges a signed record after the fact; this project derives statuses from records an investigator holds, with trust assigned by channel. The mapping above compares definitions, not behaviour on the same inputs, and no scenario here exercises either side. A comparison on shared fixtures, run by someone other than the verifier's author, is a follow-up once the M1 schema fixtures and the S3 fixtures exist.

The verifier's limit codes are not statuses. The contract says "A limit is not a pass": a limit says what the document cannot show, and a consumer that needs more refuses it. `supported_by_assertion_only` is a statement an investigator keeps and reports, not a refusal. Finding 2 lines the two up on the assertion axis, but one gates a consumer and the other records what the evidence supports.
