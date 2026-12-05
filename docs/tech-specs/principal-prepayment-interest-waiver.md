# Principal Prepayment with Future-Interest Waiver — Tech Spec

- **Related task:** `docs/tasks/2026-W49/principal-prepayment-interest-waiver.md`
- **Status:** draft (planned; not implemented)
- **Related feature doc:** `docs/features/principal-prepayment.md`

## Problem

The product publicly promises early-repayment interest relief
(`components/landing/policies-section.tsx:8-12`), but no code implements it. Making prepayment safe is
blocked by the current data model:

- Payments store a single `amount` with no principal/interest allocation (`drizzle/schema.ts:200-229`).
- Schedules store one aggregate `amountPaid` (`drizzle/schema.ts:177-198`).
- `loans.outstandingBalance` pools principal + interest and is decremented without a floor
  (`lib/db/repositories/loans.repository.ts:160`), so it can go negative.
- `loans.totalInterest` is never updated after origination (`drizzle/schema.ts:106-144`); there is no
  earned-vs-unearned split. The planned schema doc says it should track actual accrued interest
  (`documents/NRM_Lending_Planned_DB_Schema.md:310`).
- Display computes paid amounts via a FIFO spread over `loan.totalPaid`
  (`lib/actions/admin/loans.ts:79-102`); this misreports after any partial prepayment.
- Payment edit/remove (`lib/db/repositories/admin.repository.ts:821-933`, `935-1011`) would corrupt a
  prepayment/waiver unless `PREPAYMENT` is immutable and reversible only via a snapshot.

Therefore **Phase 0 (payment allocation foundation) is a hard prerequisite** for any prepayment work.

## Business rules

- Actor: admin/staff only. Recorded manually; no client self-service, no gateway.
- Scope: both partial and full principal prepayment.
- Waive **only future/unearned interest** — interest on installments with `dueDate > payoffDate`.
  Interest due on/before the payoff date remains payable.
- Partial (`0 < P < R`): reduce remaining principal; re-amortize remaining installments over the **same
  remaining term/maturity** at the same monthly rate (lower installment).
- Full (`P == R`): zero future installments, waive all future interest, set loan `COMPLETED`,
  `actualEndDate = payoffDate`.
- Eligibility: loan `ACTIVE`, all installments due on/before payoff date fully paid (current), payoff
  date `>= loanDate`, `0 < P <= R`.
- Cash prepayment recorded as a new `PREPAYMENT` payment type. Waived interest is non-cash and tracked
  separately (no cash movement, no GL/journal table exists).
- Reject: non-ACTIVE/DEFAULTED/COMPLETED, overdue installments, `P <= 0`, `P > R`, `paymentDate < loanDate`.

## Proposed approach (phases)

**Phase 0 — Payment allocation foundation (prerequisite, shippable alone).**
Add principal/interest/waived columns and a `payment_allocations` ledger (below). Allocate every
REGULAR/ADVANCE/PENALTY payment **interest-first** at record time, spreading one payment across the
earliest unpaid installments when it spans multiple terms (including unlinked payments). Keep
`payment_schedules.principalPaid`/`interestPaid` as denormalized sums of the ledger and
`payment_schedules.amountPaid` as the derived `principalPaid + interestPaid` for backward compatibility.
Backfill historical data (including allocation ledger rows) with an idempotent, dry-run-capable script,
including `loans.principalBalance` (derive from schedule allocations, not from the new column default).
Replace the FIFO display hack with persisted allocation.

**Phase 1 — Domain math.** Implement the prepayment calculation as a pure, unit-tested `decimal.js`
module: `R`, `F`, `P`, `W`, `R'`, `F'`, and a shared **cent-exact distribution helper** over the `n`
future installments.

**Phase 2 — Persistence & transaction.** Service + repository method that operates inside a single
transaction with `SELECT ... FOR UPDATE` on the loan row. Insert `PREPAYMENT` payment, update schedules,
update loan aggregates, insert `loan_prepayments` audit row, write `payment_events CREATED` and
`audit_logs CREATE`.

**Phase 3 — Admin UI.** New prepayment flow on the loan detail screen
(`app/admin/loans/[id]/loan-detail-client.tsx:244-314`): show R and F, accept P and payoff date, preview
new schedule, confirm. Mirror the payment form patterns
(`app/admin/payments/new/new-payment-client.tsx:188-201,255-270`) and client detail payment history
(`app/admin/clients/[id]/client-detail-client.tsx:655-789`).

**Phase 4 — Reporting / client display / audit.** Surface waived interest and split principal/interest in
reports, client portal reads (`app/client/dashboard/client-dashboard-client.tsx:114-137`) and the loan
list (`app/admin/loans/loan-list-client.tsx:466-530`). Add `PREPAYMENT` to payment-type config
(`lib/config.ts:38-42`).

**Phase 5 — Reversal.** Dedicated reversal action replaying the stored `loan_prepayments` snapshot:
restore prior schedules/aggregates and soft-delete/reverse the payment with events + audit. Prepayment
payments themselves are immutable (update/remove throws `VALIDATION_ERROR`).

**Feature flag:** `FEATURE_PRINCIPAL_PREPAYMENT` gates the UI + service entry point until rollout is
verified; domain math and Phase 0 columns ship unconditionally.

## Exact algorithm / formulas

Definitions:
- `R` = remaining principal before prepayment (sum outstanding principal across installments).
- `F` = future/unearned interest = sum outstanding interest on installments with `dueDate > payoffDate`.
- `P` = prepayment cash, `0 < P <= R`.
- `W` = `round(F * P / R, 2)` (waived future interest).
- `R' = R - P`; `F' = F - W`.
- `n` = number of future installments being re-amortized.

Steps:
1. In a transaction, `SELECT ... FOR UPDATE` the loan row; recompute `R`, `F`, and eligibility from the
   current schedule (never trust stale client input).
2. Compute `W`, `R'`, `F'` with `decimal.js`.
3. Distribute `R'` and `F'` **cent-exactly** across the `n` future installments: per-installment
   `principalDue' = R'/n` and `interestDue' = F'/n`, each rounded to 2dp, with the accumulated rounding
   remainder pushed to the **last** installment so `sum(principalDue') == R'` and
   `sum(interestDue') == F'` exactly. Set `amountDue' = principalDue' + interestDue`, and record each
   future row's `waivedInterest += (old interestDue - new interestDue)` so the waiver is attributable
   per term.
4. Apply loan updates: `principalBalance = R'`, `waivedInterest += W`, `totalInterest -= W`,
   `outstandingBalance -= (P + W)`, `totalPaid += P`. Due/elapsed interest untouched.
5. If `P == R`: `R' = 0`, `F' = 0`, zero all future installments' `principalDue`/`interestDue`/`amountDue`,
   set each future row `isPaid = true`, `paidAt = payoffDate`, and set the row's `waivedInterest` to its
   prior `interestDue`; set loan `COMPLETED`, `actualEndDate = payoffDate`. Zeroing `amountDue` without
   setting `isPaid` would leave rows in overdue queries (`admin.repository.ts:1164`, `1339`, `1352`).
6. Insert payment: `type = PREPAYMENT`, `amount = P`, `principalAmount = P`, `interestAmount = 0`,
   `waivedInterestAmount = W`, `paymentScheduleId = null`; insert one loan-level `payment_allocations`
   row with `scheduleId = null` and the same split.
7. Insert `loan_prepayments` row (before/after principal, future interest, waiver, remaining terms,
   full-settlement flag, payoff date, schedule snapshot JSONB for audit/reversal).
8. Write `payment_events` CREATED and `audit_logs` CREATE.
9. Run status reconcile (`lib/db/repositories/loan-status.repository.ts:16-57`).

### Worked example — partial prepayment

Loan: principal `100,000`, `3%/month` flat, `6` months, `6` remaining terms. Remaining installments all
due after the payoff date, so `R = 100,000` and `F = 18,000` (`100,000 × 0.03 × 6`).

Prepay `P = 30,000`:
- `W = round(18,000 × 30,000 / 100,000, 2) = 5,400.00`
- `R' = 100,000 − 30,000 = 70,000.00`
- `F' = 18,000 − 5,400 = 12,600.00`
- `n = 6` future installments → per-term principal `70,000/6 = 11,666.67`, interest `12,600/6 = 2,100.00`,
  new installment `13,766.67` (last term absorbs the cent remainder).
- New remaining payable `70,000 + 12,600 = 82,600`; check `118,000 − 30,000 − 5,400 = 82,600`. ✓

### Worked example — full payoff

Prepay `P = R = 100,000`:
- `W = round(18,000 × 100,000 / 100,000, 2) = 18,000.00`
- `R' = 0`, `F' = 0`; all future installments zeroed; loan `COMPLETED`, `actualEndDate = payoffDate`.

## Data model changes

New/changed columns (all monetary columns `decimal(12,2)`, default `0`, `not null`):

- `payments`: `principalAmount`, `interestAmount`, `waivedInterestAmount` (denormalized totals).
- `payment_schedules`: `principalPaid`, `interestPaid`, `waivedInterest` (denormalized from the ledger).
- `loans`: `principalBalance`, `waivedInterest`.
- New table `payment_allocations`: `id`, `paymentId` (FK), `loanId` (FK), `scheduleId` (FK, nullable
  for loan-level allocations), `principalAmount`, `interestAmount`, `waivedInterestAmount`, `createdAt`;
  unique `(paymentId, scheduleId)`. This is the authoritative record of which installment(s) each payment
  paid, so edit/remove/reversal can reverse the exact split. One payment may produce multiple rows.
- New table `loan_prepayments`: `id`, `loanId` (FK), `paymentId` (FK, nullable for reversal link),
  `beforePrincipal`, `afterPrincipal`, `beforeFutureInterest`, `afterFutureInterest`,
  `waivedInterest`, `remainingTerms`, `isFullSettlement` (bool), `payoffDate`, `scheduleSnapshot`
  (jsonb), `createdById` (FK users), `createdAt`, `reversedAt`, `reversedById`, `reversalReason`.
- New enum value `PREPAYMENT` in `paymentTypeEnum` (`drizzle/schema.ts:15-22`).

Notes:
- `loans.principalAmount`, `estimatedInterest`, `totalPayable`, `amortizationAmount` remain **origination
  snapshots** — never mutated by prepayment (consistent with `documents/NRM_Lending_Planned_DB_Schema.md`
  intent for `totalInterest` being the live accrued value).
- `loans.totalInterest` becomes the live unearned-adjusted figure; `estimatedInterest` stays the
  origination snapshot.
- `loans.principalBalance` cannot default to `0` for existing rows: add it nullable (or with a temporary
  default), run the backfill from schedule allocations, verify reconciliation, then enforce `not null`.
  `payment_schedules.amountPaid` remains for backward compatibility but must always equal
  `principalPaid + interestPaid` after Phase 0. A `PREPAYMENT` payment is loan-level (it re-amortizes all
  future installments); record it with a single `payment_allocations` row where `scheduleId` is null, and
  keep the per-term effect on the schedule rows themselves.
- **Enum migration caveat:** PostgreSQL `ALTER TYPE ... ADD VALUE` cannot run in the same transaction/
  migration as other DDL that uses the new value. Ship enum addition in its own migration (`0009`) and
  the column/table changes in a following migration (`0010`). Migrations are generated with
  `pnpm db:generate` and applied with `pnpm db:migrate`; existing migrations live in `drizzle/0000…0008`
  with `drizzle/meta/_journal.json`.

## Code changes (paths)

- **Validations:** extend `lib/validations/api.ts:86-121` with a prepayment schema
  (`loanId`, `amount`, `paymentMethod`, `paymentDate`, `notes`) and allocation-aware payment input.
- **Service:** add prepayment orchestration in `lib/services/loans.service.ts:44-58` (eligibility checks,
  compute, call repo, event/audit writes).
- **Repository:** new method in `lib/db/repositories/loans.repository.ts` alongside
  `createPaymentAndApplyBalance` (`:70-169`); add allocation-ledger writes to the normal payment path and
  reverse them by `payment_allocations` rows in update/remove. Guard `admin.repository.ts:821-933` /
  `935-1011` to reject `PREPAYMENT` edits/removals. Add allocation to the backfill script and update
  schedule generation/insert (`admin.repository.ts:387-402`, `486-501`, `673-688`) to initialize new
  columns.
- **Actions:** new server action near `lib/actions/admin/payments.ts:22-108`; add `PREPAYMENT` to
  `lib/config.ts:38-42`; replace FIFO display in `lib/actions/admin/loans.ts:79-102` with persisted split.
- **Domain:** new `lib/domain/prepayment-calculations.ts` (+ test) using `decimal.js`; shared
  cent-distribution helper reused by allocation and re-amortization. Update the snapshot schema at
  `lib/domain/payment-events.ts:3-16` so the new payment-allocation fields are audited (its `paymentType`
  enum is strict and will reject `PREPAYMENT` until extended).
- **Literal unions:** extend every `"REGULAR" | "ADVANCE" | "PENALTY"` union — `lib/services/loans.service.ts:9`,
  the `PaymentRow` type in `app/admin/loans/[id]/loan-detail-client.tsx:34`, and the `new-payment-client`
  form/state — so `PREPAYMENT` is not silently filtered out of UI/validation paths.
- **Client API:** the read-only client loan routes (`app/api/client/loans/route.ts`,
  `app/api/client/loans/[id]/route.ts`) surface the new `principalBalance`/`waivedInterest` fields without
  a new endpoint; verify serialization in Phase 4.
- **UI:** loan detail prepayment panel, reports, client portal, loan list as listed in Phase 3/4.

## Edge cases

- **Overdue installments:** reject if any installment with `dueDate <= payoffDate` is unpaid/partial.
- **Overpayment (`P > R`):** reject (`VALIDATION_ERROR`); no implicit full-payoff coercion.
- **Backdating (`paymentDate < loanDate`):** reject. Past payoff dates are allowed as long as the current
  schedule supports them.
- **Concurrency:** `SELECT ... FOR UPDATE` on the loan row prevents double-waiver / double-spend of `R`.
- **Unlinked / multi-term payments:** `payments.paymentScheduleId` is nullable; a single payment can span
  several installments. Allocate interest-first across the earliest unpaid terms and persist one
  `payment_allocations` row per term touched; do not infer the split from the payment total later.
- **Deleted payments:** reverse `payment_allocations` rows before recomputing `R`/`F`, and exclude
  soft-deleted payments from all math; prepayment row is immutable and reversal must be idempotent.
- **Rounding drift:** single cent-distribution helper; last-installment remainder; reconciliation asserts
  `sum(principalDue) == principalBalance` and `sum(interestDue) == remaining interest`.
- **Status reconcile:** `loan-status.repository.ts:16-57` must treat zeroed future schedules + COMPLETED
  consistently; partial prepayment must not falsely complete the loan.
- **Investor share:** `investors.interestShareRate` exists (`drizzle/schema.ts:84`) but is unused in any
  calculation; waived interest must not create investor payout — document as explicitly deferred.

## Alternatives considered

- **Full-payoff only** — rejected by product (partial prepayment is in scope).
- **Waive all unpaid interest** — rejected; past-due/elapsed interest must stay payable.
- **Term reduction vs re-amortization** — chosen re-amortization over the same remaining term (lower
  installment) per product decision; term reduction deferred.
- **Treat ADVANCE as prepayment** — rejected; ADVANCE pays future installments, it does not waive interest
  or reduce principal balance outside the schedule.
- **No-allocation FIFO workaround** — rejected; the FIFO display hack (`lib/actions/admin/loans.ts:79-102`)
  misreports balances and cannot support waivers. Phase 0 allocation is required.

## Rollout / migration plan

1. Migration `0009`: add `PREPAYMENT` to `paymentTypeEnum` (separate migration, no other DDL).
2. Migration `0010`: add allocation columns (`payments`, `payment_schedules`, `loans`) and
   `loan_prepayments` table.
3. Run idempotent, dry-run-capable backfill for historical payments/schedules (interest-first allocation),
   verify in staging before enforcing `not null`/defaults.
4. Deploy Phase 0 split display; verify no balance drift in staging.
5. Ship Phase 1 math + Phase 2 persistence behind `FEATURE_PRINCIPAL_PREPAYMENT`.
6. Enable admin UI (Phase 3) in staging; validate worked examples and reconciliation.
7. Phase 4 reporting/client display, then Phase 5 reversal.
8. **Rollback:** disable `FEATURE_PRINCIPAL_PREPAYMENT` (UI/service gated); data is additive, no destructive
   migration. Reversal action restores snapshots for any recorded prepayment.

## Testing plan

- Unit (`Vitest`): prepayment math (`R`, `F`, `W`, `R'`, `F'`), cent distribution, full-payoff, rounding
  remainder, eligibility guards.
- Integration: transaction + `FOR UPDATE`, payment_events/audit writes, status reconcile, reversal
  idempotency, backfill idempotency and dry-run.
- Reconciliation: `sum(principalDue) == principalBalance`, schedule totals == loan aggregates after every
  operation.
- E2E (`Playwright`): admin partial prepayment preview/confirm, full payoff closes loan, PREPAYMENT
  immutable, reversal.

## Acceptance criteria (detailed)

- Partial prepayment reduces principal to `R'` and re-amortizes `n` future installments cent-exactly.
- Full prepayment zeroes future installments, waives `F`, closes loan with `actualEndDate = payoffDate`.
- Waived amount equals `round(F × P / R, 2)`; past-due interest untouched.
- Prepayment payment recorded with `type = PREPAYMENT`, correct allocation fields, `paymentScheduleId`
  null, plus a loan-level `payment_allocations` row; immutable thereafter.
- Normal payments write reconciling `payment_allocations` rows and reverse them correctly on edit/remove.
- `loan_prepayments` snapshot written; events + audit emitted.
- Ineligible requests (non-ACTIVE/DEFAULTED/COMPLETED, overdue, `P <= 0`, `P > R`, bad date) rejected.
- Concurrency-safe; reconciliation green.

## Open questions

- Reversal timing policy (immediate vs. requiring approval) and whether reversal restores the exact prior
  schedule or recomputes.
- Treatment of ADVANCE payments already applied to future terms at prepayment time.
- Handling of penalties accrued on installments that later become future/waived.
- Investor interest-share reporting on waived interest (currently no payout logic).
- Eventual client self-service / read-only prepayment quote in the portal.

## Suggested ADR text (do NOT edit `DECISIONS.md` in this change)

> **Prepayment waives unearned future interest.** Principal prepayment waives only interest on
> installments due after the payoff date, pro-rated for partial prepayment by
> `W = round(F × P / R, 2)`. Partial prepayments re-amortize remaining installments over the same
> remaining term at the same monthly rate; full prepayment zeroes future installments and closes the
> loan. Prepayments are admin-recorded, immutable, and reversible only via a stored snapshot. This
> requires a payment allocation foundation (principal/interest split) as a prerequisite.
