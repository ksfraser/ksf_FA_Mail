# UAT-MAIL-001 — Email customer payment receipt

@BABOK Related: UAT-MAIL-001, UC-MAIL-001, UC-MAIL-004, BR-MAIL-001

| | |
|---|---|
| ID | UAT-MAIL-001 |
| Status | Draft — not executed |
| Module | ksf_FA_Mail |
| Environment | FA 2.4.19 + ksf_FA_Mail, MySQL |

## Use Cases

- `ksf_FA_Mail/ProjectDcs/UC-MAIL-001-email-payment-receipt.md`
- `ksf_FA_Mail/ProjectDcs/UC-MAIL-004-email-customer-updates.md`

## Test Cases

### UAT-MAIL-001-001-email

**Given** a receipted customer payment,
**When** the receipt email action runs,
**Then** the receipt is emailed to the customer.

## Relationships

**Parent:** `ksf_FA_Mail/ProjectDcs/UC-MAIL-001-email-payment-receipt.md`, `ksf_FA_Mail/ProjectDcs/UC-MAIL-004-email-customer-updates.md`
**Requirements covered:** BR-MAIL-001
**Tests:** _none_
