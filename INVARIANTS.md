# INVARIANTS — meta4ickly-ux (profile)

Rules that must hold for **every** edit to this profile — not just the
current text. Inspired by the Rattle REA (2026-12-20): name the rule,
then check it. A failed invariant = **HOLD**: the edit does not land.

**Language discipline:** *tested* ≠ *property-tested* ≠ *proven*.
This file is a contract, not a proof, and profile claims are only as
strong as their receipts.

Publish: HOLD for anything not already public. Pay: OFF.

## Core invariants

| # | Invariant (ensures) | Requires before it may open | Failure mode |
|---|---|---|---|
| I1 | **Pay never opens** — nothing on this profile authorizes a payment, payout, purchase, or spend | Jem's exact verdict **and** a written receipt **and** a blind pass, all three, for that exact action | HOLD; Pay stays OFF |
| I2 | **Publish never ALLOWs on a blind FAIL** — a blind-check failure, disagreement, or missing blind result can never produce an ALLOW for new public text | Blind pass on the exact text being published | HOLD; text does not land |
| I3 | **Approval edit voids** — editing approved profile text after approval voids that approval in full | Fresh approval bound to the edited text | HOLD; re-approve from zero |
| I4 | **Points never become a SOL claim** — points, scores, levels, or hypothetical conversions mentioned anywhere create no entitlement to SOL or money | Nothing here may state or imply a points→money claim | HOLD; claim removed |
| I5 | **MemPalace private drawers never export without consent** — no private memory, family, or financial detail appears on this profile or leaves its store | Owner's explicit consent naming scope and destination | HOLD; export refused |

## Profile invariants

- **I6 — No receipt, no claim.** Every project claim links to a
  receipted repo or artifact. No sales, user-count, revenue, or
  testimonial claim without a public receipt.
- **I7 — No implied affiliation.** Wording must not imply employment
  or affiliation with any company or project unless literally true
  and authorized.
- **I8 — Creators first.** Collaborators and creators keep their name,
  credit, and ownership wherever their work appears; inspiration
  credit stays.
- **I9 — Dual merge raises.** If the two cannons (Jev build lane /
  Pikachu counter-check lane) disagree on facts, holds, or next step,
  everything holds until Jem decides. Neither cannon is Judge/Pay.
- **I10 — No secrets or private data.** Tokens, credentials, private,
  family, or financial information never enter this repo.

- **I11 — Local security scan receipt before merge.** Every PR
  carries a dated local scan receipt (secrets, dependencies,
  IaC/config, SAST patterns; offline, no external upload, no
  third-party scanner account). Critical/high findings = HOLD
  until fixed or Jem verdicts the exception. A clean scan is
  *tested*, not *proven* safe; dependency CVE/outdated checks
  need a feed and stay an explicit open gap until receipted.

- **I12 — Exact legal/money text never shrinks.** Compression
  (token diet) applies only to non-exact spans. Money amounts,
  rates, invoice/contract/account numbers, money/legal dates, and
  legal-clause sentences are segmented out before compression,
  reinserted verbatim, and verified by SHA-256 manifest; any
  altered/dropped span refuses the output. One wrong invoice or
  contract number outweighs any token saving — exact text is the
  trust core, compression is the wrapper around it.

## Changing this file

Weakening any invariant requires Jem's exact verdict naming the
invariant and the change. An edit made under an approval for other
work voids that approval for this file (I3 applies to itself).
