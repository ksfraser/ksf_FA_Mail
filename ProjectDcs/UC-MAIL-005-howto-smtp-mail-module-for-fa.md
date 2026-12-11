# UC-MAIL-005 — HOWTO: SMTP Mail module for FA

@BABOK Related: UC-MAIL-005, BR-MAIL-002
Status: Historical (resolved / fixed) — imported from archive
Module: ksf_FA_Mail
Imported as: Use Case (Mantis type: HOWTO)

## Primary Actor

_To be determined when promoted (from Mantis #0002148)._

## Flow / Detail (from Mantis)

fa_php_mailer. downloaded from GitHub.



Extract zip, rename to mail. Replace reports/includes/class.mail.inc with one provided by module. Ensure phpmailer is installed (included in plugin now, also a composer module)



Enable Module

Grant access

Setup host/port/user/pass.



GOTCHA: on 2.4.1 version of FA it checked and complained about the version this module works for. Had to comment out the check to get the install to work.

Possible the next time I install a module the status could get reset.

## Relationships

**Parent:** `ksf_FA_Mail/ProjectDcs/BR-MAIL-002-outbound-from-email-address-and-signature-by-salesman.md`

**Children:** _none_

**Related:** _none_

## Source & traceability

- **Mantis:** [#0002148](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2148) (project: Frontaccounting)
- **Import log:** [`ProjectDcs/MANTIS-IMPORT.md`](MANTIS-IMPORT.md)
- **Doc:** `UC-MAIL-005-howto-smtp-mail-module-for-fa.md`
- **Original Mantis status:** resolved / fixed

## Acceptance

_To be defined when this archived use case is promoted._
