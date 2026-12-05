# Feature: Principal Prepayment (Future-Interest Waiver)

**Status:** Planned — not implemented. No prepayment behavior exists in code today.

## Intent

Promote the public "Early Repayment" promise into a staff-operated feature: borrowers may pay principal
ahead of schedule and have the *unearned* interest on future installments waived. The policy already
states this — "In the event of full early repayment, all future interest charges for the remaining term
will be waived" (`components/landing/policies-section.tsx:8-12`) — but no code implements it.

## Planned scope (v1)

- Admin/staff-recorded prepayment only (no client self-service, no payment gateway).
- **Both partial and full** principal prepayment.
- Waive only future/unearned interest: interest on installments whose `dueDate` is **after** the payoff
  date. Interest due on/before the payoff date stays payable.
- **Partial** (P < remaining principal): reduce remaining principal, re-amortize the remaining
  installments over the *same* remaining term/maturity at the same monthly rate (lower installment).
- **Full** (P == remaining principal): zero future installments, waive all future interest, close loan.
- Cash prepayment recorded as new `PREPAYMENT` payment type; waived interest tracked as non-cash.

## Out of scope (v1)

- Client self-service or gateway-initiated prepayment.
- DIMINISHING interest (enum exists but is not implemented — `lib/domain/loan-calculations.ts:23-48`).
- Waiving past-due interest or penalties.
- Automatic investor payout / interest-share settlement on waiver.

## Dependencies & hindrances (brief)

Prepayment cannot be made safe until payments carry a principal/interest split and a per-installment
allocation ledger. Today payments store a single `amount` (`drizzle/schema.ts:200-229`), schedules store
one aggregate `amountPaid` (`drizzle/schema.ts:177-198`), `loans.outstandingBalance` pools
principal+interest and can go negative (`lib/db/repositories/loans.repository.ts:160`), `totalInterest`
is never updated after origination, and the schedule view reconstructs paid amounts via a FIFO hack
(`lib/actions/admin/loans.ts:79-102`). Full design: `docs/tech-specs/principal-prepayment-interest-waiver.md`.

## Acceptance criteria (high level)

- Admin can record partial and full principal prepayments for an eligible ACTIVE loan.
- Future/unearned interest is waived exactly per the documented formula; no past-due interest is waived.
- Remaining installments re-amortize correctly (partial) or zero out and close the loan (full).
- Prepayment is immutable; a dedicated reversal path restores balances from a stored snapshot.
- Reconciliation tests prove cent-exact totals after every prepayment and reversal.

## Related links

- Tech spec: [`../tech-specs/principal-prepayment-interest-waiver.md`](../tech-specs/principal-prepayment-interest-waiver.md)
- Task: [`../tasks/2026-W49/principal-prepayment-interest-waiver.md`](../tasks/2026-W49/principal-prepayment-interest-waiver.md)
- Payment math: `lib/domain/loan-calculations.ts`
- Payment create: `lib/db/repositories/loans.repository.ts:70-169`
- Policy: `components/landing/policies-section.tsx:8-12`
