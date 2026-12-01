# 4.90 Release notes

## 4.90.04 - Credit Decisioning, Voice Signatures and Third-Party Debt Sales

_Released: 2026-10-28_

Mobiloan **4.90.04** builds on **4.90.03** (7 October 2026), and includes the updates delivered after it through 9 November 2026. Below is what your branches, agents and administrators will notice — summarised for day-to-day use.

**Before rollout:** a device still on an older app version is refused when it signs a loan and is told to update, so make sure every device takes the update. If you use Principa DecisionX or XDS Credit Decisioning, check **Configuration → Integration** and the matching switch on each role once your provider is switched on (see below). After deploy, staff should fully close and reopen the app.

### 🚀 New

**One credit-decision setting: Principa DecisionX or XDS Credit Decisioning.** **Configuration → Integration** now has a single **Credit Decisioning** choice: **None**, **Principa DecisionX** or **XDS Credit Decisioning**, each showing only its own login details. Each role has one switch, shown as **Run Principa DecisionX** or **Run XDS Credit Decisioning** to match the company's choice; saving **None** switches it off on every role. When the switch is on, the decision runs when you **Request Evaluation**, **Approve Only** or **Payout Now** on the Acceptance screen (not on **Save Only**). **Payout Now** and **Approve Only** go through only on an **Approve**: a Refer, a Decline or a decision that could not run sends the loan for evaluation instead. On the evaluation step a Refer must be ticked **Refer reviewed** before **Next** is available. The Loan Menu shows the decision stored on the loan, and **View another** opens earlier runs. With XDS the amount can still change after **Save Only**, but not once XDS has decided, and a decided XDS loan is not run (or charged) again. A Principa Decline offers **Amend loan** again.

**Sign a loan with a voice recording.** On the origination Acceptance screen a loan can be voice-signed with a recorded Sudonum call, or by uploading a voice note from the client (audio, up to 2 MB). The recording is now kept on the loan — before this, voice-signed loans did not keep their recording. On the Loan Menu, **Voice acceptance** shows the call or note and lets an authorised user link a call or upload a note; a counter-offer clears it. Client Documents and the authorisation document's **Listen** link play either kind. Voice signing needs the **Call loan authorization** or **Call any number** voice call right. A note uploaded for one loan is never offered to sign another. At release every evaluator role was given **Loan authorised telephonically with voice recording** and **Loan required to be printed and hand signed** under **Authorise Active Loan Warnings**, so approvals carry on as before.

**Third-Party Debt Sale.** **Tools → Third-Party Debt Sale** builds a request of loans being sold to a debt purchaser: search with filters, add loans one by one, or upload a CSV of loan numbers. Loans already sold or already in a pending pack are skipped, and settled, deceased, prescribed and zero-balance loans are refused. Requesting needs the **Request debt sold to third party** tool right, and a pack is approved by Mobiloan Support. Once approved, the loans are **Sold to Third Party**: permanently locked, collection tickets closed, settled at the sale price, and reported once in the monthly credit bureau file for the month the pack is approved.

**Half-value split debit orders on different days.** A category can now allow **Two 50/50 split debit orders on alternate dates**. On payout, choose **Split dates - Two contracts, half value**: the first contract collects half on the instalment date, and you type the second contract's first debit date, which must fall after the instalment date and before the next instalment. Not available on SASSA categories.

**Choose your own colours.** Tap your name on the main menu to open your profile, then **Appearance** to pick **Mobiloan Classic**, **Mobiloan Navy** or **Mobiloan Soft**. Your choice follows you at every login; the login screen itself stays Classic.

**Automatically decline unaffordable online applications.** Under **Setup → Online Webapp → Preferences**, the **Auto Decline Rules** table lets you switch on three rules, checked against the figures the applicant declares: expenses meet or exceed income, amount outside the product's capital band, and declared surplus below a **Minimum Surplus (R)** you set. A matching application is saved as Declined with its reason, and the branch is not notified. **Send SMS On Auto Decline** controls whether the standard decline SMS can go out. All rules are off until you switch them on.

**Stop a role from undoing cash-ups.** A new role right, **Prevent undo of cashbox reconciliation** (under **Advanced Transaction Ledger**), blocks that role from undoing a cashbox reconciliation.

***

### 🛠️ Improvements & Fixes

- **Signed loans keep the rate they were signed at.** Late interest, agreement reprints, the voice script and the repayment schedule heading now use the loan's own rate, even if the loan product's rate changes later.
- **Principa DecisionX** now sees a client's pending payout deductions (reversed ones excluded), and an OTP bypass without a PIN is no longer counted as a passed OTP. The result shows Principa's **Execution id**. Saving XDS Credit Decisioning settings needs a username and a password (leaving the password blank keeps the one already saved).
- On Credit Enquiry, a system loan that has been settled no longer comes back as open, and the client's previous loans list refreshes after you return from the Loan Menu.
- Payouts with a pending deduction, commission saves and pay-nows, undoing a commission payment, and loan cancel or reverse no longer fail with "N of M not confirmed"; money is only sent once the save has fully confirmed.
- **Loan cancel and mandates:** if Amplifin has not confirmed that a mandate is cancelled, the loan is no longer cancelled while the mandate is still active. You see **Mandate Cancel Pending** naming the mandate. Mobiloan keeps retrying the cancel and emails the branch if it still cannot be confirmed. A loan at a branch with no Allps setup can now be cancelled when nothing was sent to Allps; if a mandate is on record you are told why it is blocked.
- **SASSA DebiCheck (ACOL/PREC)** months now close at **13:00 one business day before each grant's own payout day**, instead of all grants closing on the Older Persons date. A closed month is blocked rather than the debit date being moved. On SEFT, a closed month gives an **Adjust Loan** option. SEFT mandates for a grant paid at the end of the previous month (for example November Older Persons on 30 October) now carry the right month, and **Recreate agreement** no longer loops.
- Signing no longer leaves out a client number the client already has, so a mandate is never sent without one; if a number is still missing you see "Client number missing". Amplifin's invalid-first-name reply now shows its own message instead of the workstation dialog.
- An inter-branch payout now moves the client to the paying-out branch for good, so the Feza wallet uses the right Amplifin branch.
- Commission paid to an eWallet through the cashbox recon no longer pays under the wrong Allps client number; a wallet that cannot be found now fails with Amplifin's own reason. A refund email now says plainly when a refund was **not** paid and must be actioned by the branch.
- Branch Allps dropdowns (Amplifin, Default Profile, Master Profile) no longer list remote terminal profiles; they stay under Link remote terminals.
- **Bank statement PDF upload** to Gathr is available again; each upload is kept as its own statement and a statement Gathr cannot read says so. **Receive as email attachment** no longer crashes for a client new to Gathr.
- Marking a loan **Prescribed Debt** before its prescription date now asks you to confirm (**Early Prescribed Debt Mark**), because the credit bureau status date will be today.
- Credit bureau files: a Handed Over or Written Off loan that is later settled is now reported as closed without a manual resubmit, records past the three-year retention period are skipped, and a record missing a forename, surname, date of birth or ID is flagged instead of sent.
- New Loan Transaction: **Instalment Refund** now shows **Payout Amount Adjustment** instead of Payout Deduction, and the SMS names the method.
- Reports: a Standard SMR or VAT report for one branch now covers only that branch, not the whole group. Form 39 for a company with no branches shows "Company … has no branches" instead of a database error. A saved report you run again now notifies you each time it finishes. Only the operator who created a custom report sees **Delete report**. Google Sheets sync works again and shows **Sync queued** while it runs in the background.
- Collection ticket filters, sorting and search are kept when you return from a ticket.
- Setup: moving a user to another role under **Roles → Users** no longer leaves them with no role; a user with no role shows **None**. Category setup no longer accepts negative loan limits, and a failed category save shows the real reason instead of "02 is not a valid enum value". The Configuration sidebar's **Commission** label is no longer cut off. Opening a paydate group with a blank tracking date no longer fails, and saving needs both dates for a month. An employer without a reference no longer shows "(null)".
- Screens that crashed now open: Client Ledger's loan row to Loan Ledger, **Tools → Data Export**, and the cashbox recon with no active branch (it now asks you to select one). Client Documents for a client with no loan lists every document. The address picker shows **Map Unavailable** instead of a blank map when maps are not set up.
- Saving a passport-only client no longer fails because another client holds the same generated ID. Mobiloan Support, master and Super User can recreate a loan agreement PDF past the affordability check. In Origination, opening another branch's in-progress loan is checked against your branch access, as Resume already was.
- Documents a client sends on WhatsApp are now saved to the client, and are no longer lost when a check is slow. Call history now keeps calls Sudonum did not charge for, and **Update Sudonums** works after the number list failed to load.
- Email addresses with a plus sign (for example name+loans@gmail.com) are now accepted. The email screen's Alt+T and Alt+C shortcuts no longer stay active after you leave it. Statement links sent to clients are now signed and stay valid for 90 days. The Terms of Use wording is corrected, and the King Price funeral policy now names Wilkinson Insurance Brokers as intermediary.
- Behind the scenes: tighter security (identity numbers and credentials kept out of logs, secrets moved out of the code, ownership checks on data changes), a move of the Mobiloan database to a new host, random identifiers for new clients and agents, and fixes so the reporting-database sync and bulk compliance screening no longer stop on large or unusual data.

***

### ❓ Frequently asked questions

#### Why is a device being told to update when it signs a loan?

Signing checks the app version. A device on an older version than 4.90.04 is refused at sign and
told to update. Update the app, then sign again.

#### How do we switch on Principa DecisionX or XDS Credit Decisioning?

Choose the provider under **Configuration → Integration → Credit Decisioning** and enter its login
details. Then, on each role whose loans should run it, switch on **Run Principa DecisionX** or
**Run XDS Credit Decisioning**. Choosing **None** switches that role setting off on every role.

#### Does Save Only run a credit decision?

No. The decision runs on **Request Evaluation**, **Approve Only** and **Payout Now**. With XDS, a
loan saved with **Save Only** can still have its amount changed until XDS has run.

#### What happens to Payout Now when the decision is Refer or Decline?

The payout does not go ahead. **Payout Now** and **Approve Only** need an **Approve**. A Refer, a
Decline, or a decision that could not run sends the loan for evaluation. On the evaluation step,
tick **Refer reviewed** before **Next** becomes available.

#### Will XDS charge us twice if we run it again?

No. A loan that XDS has already decided is not run again. A new analysis would need a new
application.

#### Can we sign a loan with a voice note instead of a call?

Yes. On the Acceptance screen you can voice-sign with a recorded Sudonum call or upload a voice
note from the client (audio, up to 2 MB). The user needs the **Call loan authorization** or **Call
any number** voice call right. A note uploaded for one loan is never offered for another loan.

#### Where do I see or change a loan's voice recording later?

On the Loan Menu, open **Voice acceptance**. An authorised user can link a call or upload a note
there; each replaces the other. Client Documents and the authorisation document's **Listen** link
play it too.

#### Who can sell loans to a debt purchaser?

A user with the **Request debt sold to third party** tool right builds the request under **Tools →
Third-Party Debt Sale**. Mobiloan Support approves the pack. Settled, deceased, prescribed and
zero-balance loans cannot be included.

#### Can a sold loan be reversed?

No. Once a pack is approved, **Sold to Third Party** is permanent: the loan is locked, its
collection tickets are closed and it is settled at the sale price. It is reported once, in the
monthly credit bureau file for the month the pack is approved.

#### How do I collect a split debit order on two different days?

The category must allow **Two 50/50 split debit orders on alternate dates**. On payout, choose
**Split dates - Two contracts, half value**, then type the second contract's first debit date. It
must be after the instalment date and before the next instalment. This is not available on SASSA
categories.

#### Why can I no longer pick a SASSA instalment month?

For SASSA DebiCheck (ACOL/PREC), a month now closes at 13:00 one business day before that grant's
own payout day. A closed month is blocked; choose the next open month.

#### Why can't I cancel this loan?

If Amplifin has not confirmed that a mandate on the loan is cancelled, you see **Mandate Cancel
Pending** naming the mandate. The loan is not cancelled while the mandate is still active. Wait a
few minutes and try again; Mobiloan keeps retrying, and emails the branch if the cancel still
cannot be confirmed.

#### How do I change the app's colours?

Tap your name on the main menu to open your profile, then choose **Appearance**: **Mobiloan
Classic**, **Mobiloan Navy** or **Mobiloan Soft**. It applies each time you log in.

#### Can we stop staff from undoing a cash-up?

Yes. Give their role **Prevent undo of cashbox reconciliation**, under **Advanced Transaction
Ledger** in the role's rights.

***

Branches need no install — the release is applied centrally. After deploy, force-close and reopen the app (or log out and back in) so the corrected screens load.
