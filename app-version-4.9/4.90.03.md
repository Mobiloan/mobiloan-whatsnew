# 4.90 Release notes

## 4.90.03 - Prescribed Debt, Branch-Scoped Reports and the Official November SASSA Dates

_Released: 2026-10-07_

Mobiloan **4.90.03** builds on **4.90.02** (30 September 2026) and includes the updates delivered through **18 October 2026**. Below is what your branches, agents and administrators will notice — summarised for day-to-day use.

**Before rollout:** if you plan to use the new **Prescribed Debt Module**, first give the right people the two new role rights (**Role → Maintenance → Loan → Prescribed Debt Rights**), and on the day you switch it on, record any acknowledgements, summonses or judgments you already know about on old accounts before the nightly run. Your configured **Master User** should log out and log back in once after the update. After deploy, staff should fully close and reopen the app.

### 🚀 New

**Prescribed Debt management.** Mobiloan can now track when a loan's debt prescribes — three years after it fell due, or thirty years after a judgment, with the clock restarting on a payment, a written acknowledgement of debt or a summons served. Switch it on under **Setup → Configuration → Adverse → Prescribed Debt Module**. Once on, loans are assessed every night: a loan that has prescribed moves to the new final account status **Prescribed Debt**, its open collection tickets are cancelled, its debit orders are suspended and the credit bureau is told the debt has prescribed. No further collection happens on it — no payroll deduction, late settlement cost or Section 129 SMS or statement — and it cannot be handed over or written off. A user with **Mark loans as Prescribed Debt** can also close a loan as Prescribed Debt by hand under Close Loan; Mobiloan then suspends its debit orders straight away and tells you if any could not be suspended. A user with **Record prescribed debt interruptions** can record (and void, with a reason) evidence that interrupts prescription from the new **Prescribed Debt** button on the Loan Ledger; each record needs one evidence file and a note. With the module off, nothing changes.

**Reports only show the branches you are assigned to.** An operator assigned to some branches only can no longer pull customers from other branches through a report — whether by leaving the branch picker empty, picking a company, or using a custom SQL or designer report. The report screen now offers only your own companies and branches, and leaving the branch picker empty means all of *your* branches, not the whole instance. The standard branch pivot and age-analysis reports keep working for these operators, showing only their branches. A custom report Mobiloan cannot safely limit to your branches is refused with a clear message instead of being run in full. Super Users, the Master User, support devices and operators with no assigned branches are not limited.

**The official November 2026 SASSA dates.** SASSA has brought the November grant payments forward ahead of the 4 November election public holiday. Mobiloan now uses the official dates: **Older Persons on 30 October**, **Disability on 2 November** and **Children / Other on 3 November**, with the cycle's cut-off on **28 October**. 4 November is treated as a public holiday, so no debit is scheduled on it.

**Safer account verification when Hyphen is slow.** If a Hyphen account verification times out, its result is no longer lost: Mobiloan keeps the request waiting and fills in the bank's answer when it arrives. Instead of offering a Retry straight away, the app shows **Bank result not in yet** with **Wait for result** (no new request and no extra charge) or **Use Amplifin**, which only runs after a second **Charged twice** warning. Asking for a **New AVS-R** after a timeout also waits for the bank's result instead of sending — and paying for — a second Hyphen check.

***

### 🛠️ Improvements & Fixes

- **Cash-up:** a reconciliation that selects no transactions is now refused while the cashbox has open transactions that were not on your screen, with the message to refresh first. If other users capture transactions for the cashbox while the cash-up screen is open, you are told the list has been updated and asked to review it. A cash-up that fails no longer undoes another device's completed cash-up on the same cashbox.
- **Super User / Master User** can now assign any active role on **User → Access** without "You are not authorized to assign that role", and see every active role in Broadcast and the Users list. Other editors are still limited to the roles they are authorised for.
- The configured **Master User** keeps that status after logging in: they can edit Roles again, and home shows **Master User** instead of **Super User**.
- Choosing **Voice** for a device one-time PIN before logging in no longer crashes; Voice is not offered at that point, and SMS and WhatsApp work as before.
- **Duplicate clients:** clients created from bank-statement uploads and WhatsApp documents are now protected against being created twice for the same person, as other new clients already were, and passport holders are guarded on their passport number everywhere. Correcting a client's ID or passport number to one that already belongs to another client is refused with "This ID or passport number is already reserved for another client.", and nothing is saved.
- **Online applications** now always land on the right client: an application can no longer overwrite another client's details by naming the wrong client, a passport applicant is matched on their passport number, and an applicant who already has a loan in progress is refused however they are matched. A client's references are kept to that client, so two clients who name the same person no longer overwrite each other's reference details, and correcting a reference's number updates that reference instead of adding a second one.
- **Client Ledger and Promissory:** after a debit-order mandate is cancelled and recreated, the loan now follows the active replacement instead of staying on the cancelled or invalid one. **Confirm Promissory** shows each mandate's live status (for example ACTIVE or INVALID), and choosing the loaded mandate links it to the loan. A mandate whose status is not yet known shows as unknown rather than ACTIVE.
- On a **Dual Bank Account** split loan, **Mandate B** now also offers your reload-only debit-order methods.
- **Affordability:** when an expired affordability is reset, the previous month's other expenses and detailed expenses are now cleared too, so they no longer carry into the new assessment. **Clear all** clears the detailed expenses, and **Fix variance** opens the detailed expenses that do not match, with plain labels.
- Typing amounts such as **8.70** or **2087.70** on Origination Product and Loan Product Quotation no longer turns them into 8.69 or 2087.69.
- **Documents** opened from an older loan now lists that loan's documents, instead of showing **Latest loan documents (0)** on clients with many newer documents.
- Device enrolment links no longer fail with "must have required property domain".
- Loan payout and write-off SMSes no longer fail when a branch's SMS number was saved in the local 0… format; numbers saved on the Sudonum setup screen are now stored in the international format.
- The nightly run that handles prescribed debt, Section 129 SMSes, handovers, write-offs and bad debt no longer fails at the start and skips the night.
- The daily auto-expiry run no longer stops for the whole company when one branch's debit-order link cannot be read; that loan's cancel is skipped and the rest are expired.
- **Fetch Missing Payments** no longer ends in an error when every payment it finds is already saved.
- **Payroll Remittance → Batch Receipt** no longer shows a technical error after the receipts have saved.
- **Call help desk** on the Support Desk now shows the full support number (**0600662402**) instead of a cut-off one, and calls and **Message us on WhatsApp** now use the same Mobiloan support number.
- **GroupsRUS** products: running **Get Rules** no longer clears a concurrent voluntary life setting, so voluntary funeral cover is no longer blocked on top-ups and second loans.
- Gathr account verifications get their **Sequence ID** again, and a verification is still saved when its number cannot be allocated, so it is not paid for twice.
- On lenders that use the shared Mobiloan WhatsApp number, the WhatsApp document-upload link and QR code now end with a tag naming your lender, so documents can later be shown only to the lender that asked for them. Custom WhatsApp numbers are unchanged.
- The My Mobiloan hosting fee is no longer billed twice.
- Behind the scenes: connections to SMS, voice, bank-statement, credit bureau and account-verification providers were reworked, and sensitive values are kept out of system logs. If SMS, voice calls or bank statements stop working after the update, ask Mobiloan support to check your integration settings.

***

### ❓ Frequently asked questions

#### Does the Prescribed Debt Module change anything if we do not switch it on?

No. With **Setup → Configuration → Adverse → Prescribed Debt Module** off, loans are not assessed
for prescribed debt and nothing changes.

#### What happens to a loan once it becomes Prescribed Debt?

All collection stops. Its open collection tickets are cancelled, its debit orders are suspended,
and there is no payroll deduction, late settlement cost or Section 129 SMS or statement. The credit
bureau is told the debt has prescribed. Prescribed Debt is a final status: a later receipt does not
turn it into Fully Paid, the loan is not reopened, and it cannot be handed over or written off.

#### What should we do before switching the module on?

Give the right users the role rights under **Role → Maintenance → Loan → Prescribed Debt Rights**.
The first assessment runs overnight after you switch on, so the same day open each loan where you
hold evidence of an acknowledgement of debt, a summons served or a judgment, and record it from the
**Prescribed Debt** button on the Loan Ledger. Payments are counted automatically. Section 129
notices, debit order attempts, calls and verbal promises do not interrupt prescription.

#### Can a recorded interruption be deleted?

No. Each record needs one evidence file and a note. A record made in error can be voided with a
reason, but not deleted.

#### Why can't I see all branches in a report any more?

If your user is assigned to certain branches only, reports now return only those branches. Leaving
the branch picker empty means all of your own branches. Super Users, the Master User, support
devices and users with no assigned branches still see every branch.

#### Why was my custom report refused?

Mobiloan could not safely limit that report to your branches, so it refused it with a message
rather than run it across the whole instance. Standard branch pivot and age-analysis reports still
run, limited to your branches.

#### Which SASSA dates apply in November 2026?

Older Persons on **30 October**, Disability on **2 November** and Children / Other on
**3 November**, as published by SASSA. 4 November (election day) is a public holiday and no debit
is scheduled on it.

#### What does "Bank result not in yet" mean on account verification?

Hyphen is still busy with the check and the bank has not answered yet. Choose **Wait for result**
to keep waiting at no extra charge. **Use Amplifin** starts a new check, but Hyphen still charges
for the one it is busy with, so you are charged twice.

#### Why was my cash-up refused?

Open transactions were captured for the cashbox on another device and were not on your screen, or
the cashbox was already reconciled elsewhere. Refresh the cash-up screen, review the updated list and reconcile again.

#### Why can't I save a corrected ID or passport number?

The number is already reserved for another client, so Mobiloan refuses the change and saves
nothing.

#### Our Master User still shows as Super User. What should they do?

Log out and log back in once after the update. Login then keeps the Master status, and the Master
can edit Roles again.

#### SMS, voice calls or bank statements stopped working after the update. What now?

Ask Mobiloan support to check your integration settings. These are confirmed by Mobiloan support
after the update, and a missing value stops that service until it is entered.

***

Branches need no install — the release is applied centrally. After deploy, force-close and reopen the app (or log out and back in) so the corrected screens load.
