# UC-MAIL-002 — Nice salutation and address in emails

@BABOK Related: UC-MAIL-002, BR-MAIL-003

Status: Draft — design only
Module: ksf_FA_Mail

## Summary
Outbound emails (invoices, receipts, statements) use a proper salutation and
address block drawn from the contact record.

## Actors
- System / accounts clerk

## Preconditions
- Contact name/email data exists.

## Main flow
1. Email is composed for a document.
2. Salutation and address block render from the contact record.

## Postconditions
- Emails carry personalized salutation and address.

## Acceptance
- Salutation/address rendering per UAT-MAIL-003.

## Relationships

**Parent:** _multiple (BR-MAIL-003)_
**Children:** _none_
**Requirements covered:** BR-MAIL-003
**Tests:** UAT-MAIL-003
