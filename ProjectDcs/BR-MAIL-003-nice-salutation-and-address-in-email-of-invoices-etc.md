# BR-MAIL-003 — Nice salutation and address in EMail of invoices etc

@BABOK Related: BABOK 7.2 (Requirements Analysis) — imported from Mantis #0003118
Status: Historical (resolved / fixed) — imported from archive
Module: ksf_FA_Mail

## Business Requirement

Nice salutation and address in EMail of invoices etc

## Detail (from Mantis)

$to = str_replace(",", "", $contact['name'].' '.$contact['name2']) ." <" . $contact['email'] . ">";

  $msg = _("Dear") . " " . $contact['name'] . " " . $contact['name2'] . ",\n\n" . _("Attached you will find ") . " " . $subject ."\n\n";



Around line 1015



reporting/includes/pdf_report.inc

## Relationships

**Tests:** UAT-MAIL-003

**Use Cases:** `ksf_FA_Mail/ProjectDcs/UC-MAIL-002-nice-salutation-address.md`

**Parent:** _none (root requirement)_

**Children:** _none_

**Related:** _none_

## Source & traceability

- **Mantis:** [#0003118](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3118) (project: Frontaccounting)
- **Import log:** [`ProjectDcs/MANTIS-IMPORT.md`](MANTIS-IMPORT.md)
- **Doc:** `BR-MAIL-003-nice-salutation-and-address-in-email-of-invoices-etc.md`
- **Original Mantis status:** resolved / fixed

## Acceptance

_To be defined when this archived requirement is promoted._
