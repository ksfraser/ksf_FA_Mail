# UC-MAIL-001 — Email customer payment receipt

@BABOK Related: UC-MAIL-001, BR-MAIL-001

Status: Draft — design only
Module: ksf_FA_Mail

## Summary
When a customer payment is receipted, the system can email the payment
receipt to the customer.

## Actors
- Accounts clerk

## Preconditions
- A payment/receipt exists; customer email is on file.

## Main flow
1. Clerk opens the receipt.
2. System emails the receipt to the customer.

## Alternate flows
- **2a. No email:** receipt is saved; email skipped with a note.

## Postconditions
- The receipt has been emailed (or skipped with reason).

## Acceptance
- Payment-receipt email per UAT-MAIL-001.

## Relationships

**Parent:** _multiple (BR-MAIL-001)_
**Children:** _none_
**Requirements covered:** BR-MAIL-001
**Tests:** UAT-MAIL-001
