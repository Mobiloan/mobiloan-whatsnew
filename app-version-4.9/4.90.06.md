# 4.90 Release notes

## 4.90.06 - Mobidoc Bank Statements, TFS Screening & Safer User Security

_Released: 2026-11-30_

Mobiloan **4.90.06** builds on **4.90.05** (25 November 2026). Below is what your branches, agents and administrators will notice — summarised for day-to-day use.

**Before rollout:** every device must take the update — a device still on 4.90.05 is asked to update before a loan can be signed. Review **Setup → Role** and **Setup → Configuration** for the items in the table at the end. After role or configuration changes, staff should fully close and reopen the app.

### 🚀 New

**Mobidoc bank statements** — Every bank account now has a **Mobidoc bank statements** option. It shows the address the client emails statements to (for example `ts@mobidoc.io`) and every statement received for that account, with Mobidoc's forensic verdict first: **Suspect · N flags** or **Clean · score**. Press the verdict to see each forgery flag in plain words, or print a one-page **Forensic report (PDF)**. Statements now file themselves on the client as they arrive, and opening the screen checks for new ones — **Check** and **Refresh table** are still there. A password-protected statement is opened with the client's ID number so it can be checked too. A statement from a different bank than the account is listed with both bank names in red, and a PDF the client has sent before is filed and marked **· Copy**. Imported statements are named with their verdict, for example _Bank: Email statement · Suspect (2 flags)_.

**A payout alert for suspect statements** — A loan whose latest bank statement Mobidoc calls suspect now raises the payout alert for bank statement fraud. **You must grant it deliberately:** only roles with the new **Bank statement fraud** right under **Evaluation** can approve past it.

**TFS Screening on demand** — **Tools → TFS Screening** screens any individual against the official FIC Targeted Financial Sanctions List: enter first name, surname, RSA ID or passport number, date of birth and nationality, with an optional reason. **Search history** finds earlier screenings by RSA ID or passport number only. The tool needs the TFS individual screening right on the role. Match notifications go to the **TFS Bulk Screening Notification Email** in Configuration, which has been set for every lender.

**Payroll agreement clauses** — Payroll loans now carry the salary-deduction authorisation wording for BCEA section 34 (clause 2.2, with the employer's name filled in), deduction on termination of employment (clause 2.4) and limited employer disclosure (clause 2.5). They print only on payroll loans signed on this version, and the payroll client's T&Cs show them too. A loan signed before keeps its original wording when its PDF is recreated.

**Documents on preapproved applications (optional)** — A new setting, **Show documents on Requiring Approval and Preapproved applications**, lets staff view the client's documents on those applications, read-only. It is off until you tick it; nothing changes if you leave it.

**Client Status on Collection Tickets** — The Collection Tickets table has a **Client Status** column showing the client's hold status, for example Management Hold.

**Originator on Report 44** — _Complete list of all paid out loans with employer information_ has a new last column, **Originator**. Existing columns keep their place, so Google Sheet syncs are not disturbed.

**Require a bank account on online applications (optional)** — A new online web app setting makes the applicant capture a valid bank account before they can submit. It is off until you switch it on.

### ✨ Improved

**Changes to a user's security are confirmed and checked on the server** — Changing a user's **password, SurePhrase, cellphone, devices, role or status** now asks the person making the change to confirm their own password, or uses the OTP they have just verified. An administrator's confirmation is remembered for 10 minutes. The change is checked and saved by Mobiloan's server, so it cannot be made any other way.

**Voice-note signatures are checked on the server** — The server now checks that the operator has the voice authorisation right and that an uploaded voice note is real audio of up to 2 MB, whichever way the loan is saved. The Loan Menu shows the saved voice note.

**Document validity says what it does** — A document type with no validity now shows **1 day (default)** in Setup, which is how origination has always treated it. Optional document types can now have a validity too.

**Online applications** — Bank statements that arrive after the client submits are linked to their open application. If an online submit is not PIN-verified, the reply now says which documents and references were not saved, instead of reporting plain success.

**SQL reports** — New SQL reports preselect every loan status, including **Sold to third party**. **Edit SQL → Update** on a custom report keeps its own template.

**Hyphen account verification** results are processed as soon as Hyphen replies.

### 🛠️ Fixed

- **Forgot Password** works again for staff whose cellphone number is saved starting with 0 — the reset was refused at the last step.
- **Cancel Loan** goes through when the Amplifin mandate is stuck at PRECREATED after a failed cancel. Mandates in any other live state still block the cancel.
- **Payout screen:** if the payment history cannot load, the payout amount shows as unavailable and the payout is blocked, instead of showing RNaN. Deductions that loaded are still listed.
- **Client numbers:** a payout no longer gives a client an Allps client number another client already holds.
- **Wallet commissions** are no longer marked paid when Allps reports an earlier commission with the same reference; they stay unpaid and are flagged as unconfirmed.
- **Receipts with a discount** split the discount and its VAT correctly. Older receipts are being corrected centrally.
- **Reports 35, 119 and 69** no longer fail with SQL errors.
- **Google Sheets report syncs** finish with their normal confirmation instead of an error after the sheet was already updated.
- **Insurance intermediary:** its FSP number no longer appears on the lender's line of the loan agreement, and if its details cannot be loaded the policy documents are not produced rather than naming the wrong company.
- **Affordability contract** shows the client's declared living expenses as Necessary expenses, not the minimum norms.
- A **client whose branch was deleted** no longer crashes the client profile.
- A **terms acceptance** that is not an image no longer stops the loan from saving.
- **Company XDS logins** can be saved again from **Setup → Branch → Bureau**.
- A statement PDF sent twice no longer adds a second bank statement record.
- A loan with no branch now uses the client's branch for Allps, never the operator's.

### 🔒 Reliability and security

**Credentials stay on the server.** Connections to Sudonum, Gathr and GroupsRUS now go through Mobiloan's server, so their access keys are no longer held on devices, and the shared integration secrets are sealed in one encrypted store. A new insurance policy's login is never written to system logs.

**A new gateway.** Gateway traffic moved to Mobiloan's new gateway (Mobigate). Nothing changes on screen.

This release also carries build, testing and internal infrastructure work that has no effect on day-to-day use.

### Before you go live

| What to check | Where |
| --- | --- |
| Every device takes the 4.90.06 update | Devices are prompted when the app is opened |
| Who may approve past a suspect bank statement | **Setup → Role → Evaluation → Bank statement fraud** |
| Who may use TFS Screening | **Setup → Role** — TFS individual screening tool right |
| Who receives TFS match emails (already set for every lender) | **Setup → Configuration → TFS Bulk Screening Notification Email** |
| Show documents on preapproved applications (optional) | **Setup → Configuration → Alert** |
| Require a bank account on online applications (optional) | **Setup → Online Webapp** |
| Tell clients their Mobidoc address for emailed statements | Shown on the **Mobidoc bank statements** screen |

Branches need no install — the release is applied centrally. After deploy, force-close and reopen the app (or log out and back in) so new settings and permissions sync cleanly. The app updates itself over the air, so staff should expect an update prompt the next time they open Mobiloan — that prompt is expected and should be accepted. Operators granted the new rights must log out and back in before the new controls appear.
