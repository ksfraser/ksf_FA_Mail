# UAT-MAIL-002 — Salesman FROM address and signature

@BABOK Related: UAT-MAIL-002, UC-MAIL-005, BR-MAIL-002

| | |
|---|---|
| ID | UAT-MAIL-002 |
| Status | Draft — not executed |
| Module | ksf_FA_Mail |
| Environment | FA 2.4.19 + ksf_FA_Mail, MySQL |

## Use Cases

- `ksf_FA_Mail/ProjectDcs/UC-MAIL-005-howto-smtp-mail-module-for-fa.md`

## Test Cases

### UAT-MAIL-002-001-from

**Given** an invoice for a salesman,
**When** emailed,
**Then** the FROM address and signature are the salesman's.

## Relationships

**Parent:** `ksf_FA_Mail/ProjectDcs/UC-MAIL-005-howto-smtp-mail-module-for-fa.md`
**Requirements covered:** BR-MAIL-002
**Tests:** _none_
