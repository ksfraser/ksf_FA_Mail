# MANTIS-IMPORT — Imported Mantis items for ksf_FA_Mail

**Repo:** `ksf_FA_Mail`  
**Source:** Mantis — https://fhsws002.ksfraser.com/infra/software-devel/mantis/  
**Source project(s):** Frontaccounting  
**Imported:** 2026-12-08 by opencode  
**Items:** 5 total (3 active, 2 resolved historical) — Business Requirement 3, Idea 1, HOWTO / Note 1

> **Import log, not a spec.** Each entry preserves the original Mantis id for traceability (source of truth). Items may be stale and/or superseded by newer requirements or code — verify before implementing, then mint a formal `BR-/FR-/UT-` doc (see AGENTS_ARCH.md) and link it back here.

**Legend:** BR=Business Requirement · FR=Functional Requirement · IDEA=idea/proposal · BUG=defect · HOWTO=developer note · UT/FT/AT=tests · MOD=module/architecture.  
**Disposition:** *Active* = needs assessment · *Historical* = resolved in Mantis · *Already documented* = existing ProjectDcs file(s) cover it.

## Business Requirements

### Mantis #0000361 — Email Customer Payment Receipt
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000361 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=361
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> FA lets you email other documents (Sales Order,? Invoice?)
> 
> Enhance to email payment receipt.


### Mantis #0003113 — [BReq] Outbound FROM email address and signature by salesman
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0003113 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3113
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> When sending invoices, etc, have the PDF header and the email details depend upon the salesman.


### Mantis #0003118 — [BReq] Nice salutation and address in EMail of invoices etc
- **Type:** Business Requirement (BR)
- **Mantis status:** resolved / resolution: fixed
- **Source:** mantis #0003118 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3118
- **Source project:** Frontaccounting
- **Disposition:** Historical — resolved (fixed)

> $to = str_replace(",", "", $contact['name'].' '.$contact['name2']) ." <" . $contact['email'] . ">";
> 
>   $msg = _("Dear") . " " . $contact['name'] . " " . $contact['name2'] . ",\n\n" . _("Attached you will find ") . " " . $subject ."\n\n";
> 
> Around line 1015
> 
> reporting/includes/pdf_report.inc



## Ideas / Proposals

### Mantis #0000070 — Email Customer updates
- **Type:** Idea (IDEA)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000070 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=70
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Upon a Sales Order status update, allow us to select to email to customer.
> 
> Similarly when we generate invoices or receive payments.



## HOWTOs / Developer Notes

### Mantis #0002148 — HOWTO: SMTP Mail module for FA
- **Type:** HOWTO / Note (HOWTO)
- **Mantis status:** resolved / resolution: fixed
- **Source:** mantis #0002148 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2148
- **Source project:** Frontaccounting
- **Disposition:** Historical — resolved (fixed)

> fa_php_mailer. downloaded from GitHub.
> 
> Extract zip, rename to mail. Replace reports/includes/class.mail.inc with one provided by module. Ensure phpmailer is installed (included in plugin now, also a composer module)
> 
> Enable Module
> 
> Grant access
> 
> Setup host/port/user/pass.
> 
> GOTCHA: on 2.4.1 version of FA it checked and complained about the version this module works for. Had to comment out the check to get the install to work.
> 
> Possible the next time I install a module the status could get reset.

## Promoted requirement docs (individual files)

Minted per AGENTS.md (one requirement per file). Each doc carries the
Mantis source link and points back to this import log.

| Mantis | Type | Doc |
|---|---|---|
| [#0000070](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=70) | UC | [`UC-MAIL-004-email-customer-updates.md`](UC-MAIL-004-email-customer-updates.md) |
| [#0000361](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=361) | BR | [`BR-MAIL-001-email-customer-payment-receipt.md`](BR-MAIL-001-email-customer-payment-receipt.md) |
| [#0002148](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2148) | UC | [`UC-MAIL-005-howto-smtp-mail-module-for-fa.md`](UC-MAIL-005-howto-smtp-mail-module-for-fa.md) |
| [#0003113](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3113) | BR | [`BR-MAIL-002-outbound-from-email-address-and-signature-by-salesman.md`](BR-MAIL-002-outbound-from-email-address-and-signature-by-salesman.md) |
| [#0003118](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=3118) | BR | [`BR-MAIL-003-nice-salutation-and-address-in-email-of-invoices-etc.md`](BR-MAIL-003-nice-salutation-and-address-in-email-of-invoices-etc.md) |
