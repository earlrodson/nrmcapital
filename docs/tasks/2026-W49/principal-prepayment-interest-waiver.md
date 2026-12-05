---
id: principal-prepayment-interest-waiver
title: Partial/full principal prepayment with future-interest waiver
status: backlog
owner: agent
feature_area: principal-prepayment
created: 2026-12-05
related_tech_spec: docs/tech-specs/principal-prepayment-interest-waiver.md
---

## Task

Add a payment-allocation foundation, then let admins record partial/full principal prepayments that waive
only future/unearned interest (interest on installments due after the payoff date).

## Acceptance criteria

- [ ] Phase 0: add `principalAmount`/`interestAmount`/`waivedInterestAmount` to `payments`,
      `principalPaid`/`interestPaid`/`waivedInterest` to `payment_schedules`, `principalBalance`/`waivedInterest`
      to `loans`, and a `payment_allocations` ledger; allocate every payment interest-first.
- [ ] Idempotent, dry-run-capable backfill of historical payments/schedules/allocation rows.
- [ ] Replace FIFO display hack (`lib/actions/admin/loans.ts:79-102`) with persisted allocation.
- [ ] Partial prepayment reduces principal and re-amortizes future installments cent-exactly over same term.
- [ ] Full prepayment zeroes future installments, waives all future interest, closes loan (`actualEndDate`).
- [ ] Waiver equals `round(F × P / R, 2)`; past-due interest remains payable.
- [ ] `PREPAYMENT` payment type + immutable prepayment (update/remove rejected).
- [ ] `loan_prepayments` snapshot + `payment_events` CREATED + `audit_logs` writes.
- [ ] Guards: reject non-ACTIVE/DEFAULTED/COMPLETED, overdue installments, `P <= 0`, `P > R`,
      `paymentDate < loanDate`; `SELECT ... FOR UPDATE` prevents concurrency.
- [ ] Dedicated reversal action restores from snapshot; idempotent.
- [ ] Unit/integration/E2E tests incl. reconciliation and worked examples.
- [ ] Feature flag `FEATURE_PRINCIPAL_PREPAYMENT` gates UI/service.

## Notes

- Schema: `drizzle/schema.ts:15-22` (enum), `:106-144` (loans), `:177-198` (schedules), `:200-229` (payments).
- Payment create: `lib/db/repositories/loans.repository.ts:70-169` (no floor at `:160`).
- Interest math: `lib/domain/loan-calculations.ts:23-48`.
- FIFO display: `lib/actions/admin/loans.ts:79-102`.
- Status reconcile: `lib/db/repositories/loan-status.repository.ts:16-57`.
- Policy promise: `components/landing/policies-section.tsx:8-12`.
- Spec: `docs/tech-specs/principal-prepayment-interest-waiver.md`.
