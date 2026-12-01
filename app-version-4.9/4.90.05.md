# 4.90 Release notes

## 4.90.05 - Server-Checked OTPs, Payslips for XDS Credit Decisioning and Steadier Collections

_Released: 2026-11-25_

Mobiloan **4.90.05** builds on **4.90.04** (28 October 2026). Below is what your branches, agents and administrators will notice — summarised for day-to-day use.

**Before rollout:** every device must take the update — a device still on **4.90.04** is refused at loan signing and told to update to 4.90.05. If you use **XDS Credit Decisioning**, enter each branch's own login under **Setup → Branch → Credit Decisioning** (section **XDS Credit Decisioning**) and press **Save & Check Account**; a branch without its own login is not analysed. The Loan Insurance **Unlock setup** password has changed — your administrators have been given the new one. Staff OTPs now go by SMS, so check that every user's cellphone number is correct. After deploy, staff should fully close and reopen the app.

### 🚀 New

**One-time PINs issued and checked by Mobiloan's server.** Staff OTPs (Forgot Password, first login, Forgot SurePhrase, device authorisation, lock-out unlock and profile changes) and client OTPs (client cellphone check, loan acceptance and transaction approval) are now created, sent and checked by Mobiloan's server, never by the device. A code is 4 digits, works once, and expires after 5 minutes or 5 wrong tries — after that, press **Resend**. Staff codes go by SMS (a profile change can also use a voice call where your lender allows it); WhatsApp is no longer offered for staff codes. Client codes go by SMS or voice call, and by **WhatsApp** for the client cellphone check and loan acceptance where your **Authorized OTP platforms** include WhatsApp. A cellphone number can receive at most one code a minute and five an hour, and sending a code needs a connection.

**XDS Credit Decisioning now reads the client's payslip.** When a loan is analysed, Mobiloan sends the client's latest payslip (PDF preferred; a photo taken with the camera is also accepted) along with the bank statement, and the decision dialog shows a **Payroll** row with what was found. If the payslip was read as a different kind of document, the Payroll row says so. Each branch now holds its own XDS Credit Decisioning login, and a loan is analysed only with the login of the loan's own branch — a branch with no login is skipped without charge and the loan carries on.

**XDS Mettus bank statements.** Lenders on XDS Credit Decisioning can choose who reads bank statements under **Configuration → Integration → Bank statement analysis provider**: **Gathr** (unchanged) or **XDS Mettus**. With XDS Mettus, you upload the statement PDF on the Digital Bank Statements screen, Mettus reads it and saves the transactions on the client, and Credit Decisioning uses that result. If Mettus takes long, **Refresh** picks up the result later without uploading again.

**Settlement letters hold their quote.** While a settlement letter is active, **Balance Current** and **New Transaction** use the letter's quoted amount, less anything collected since the letter was issued, for a settlement date on or after the letter's date. Reprinting a letter recalculates it and replaces the old one, and a letter can't be printed when nothing is due. Letters printed before this update recalculate as before.

**Client notes on the Collection Ticket.** Tap **Client notes** on a ticket to read the client's notes without leaving the ticket — pinned notes first (with their pin icon), then newest, with the date and time. **Edit notes** takes you to the client's notes and brings you back to the ticket.

**An insurance intermediary company on policy documents.** Guardrisk, Bengil and Kepler insurance products can now name an **Insurance intermediary company** under Loan Insurance. When it is set, that company appears as the insurance broker / FAIS intermediary on new policy documents, while the credit provider stays the branch's company. Left empty, nothing changes.

**DecisionX shows every decline reason.** When DecisionX returns more than one decline reason, the **Decision** on the dialog is underlined — tap it to see every reason in order. The Loan Menu summary shows how many reasons there are. DecisionX also tries once more by itself when Mobiloan's server has a brief hiccup, instead of stopping the run.

**Report totals that make sense for percentages and averages.** The total row on reports now shows the overall percentage for percentage and rate columns (for example, total Not Due ÷ total book), the average for columns that already hold averages, and no total for phone, email, year, reference and label columns.

***

### 🛠️ Improvements & Fixes

- **Forgot Password** now takes you straight to setting a new password after one OTP, instead of asking for the password you had forgotten or for a second OTP.
- A user code locked after too many wrong passwords now unlocks by itself 24 hours later (by the server's clock, so changing the phone's time does not help), or at once after a verified Forgot Password OTP. A locked user with no cellphone on record is told to ask an administrator.
- **Loan Insurance → Unlock setup** is now checked by Mobiloan's server, so it needs a connection. A wrong password says "Password incorrect"; a dropped connection says so instead of blaming the password; more than 10 tries in 15 minutes are refused for a while.
- A loan whose payout was requested is held from auto-expiry for 7 days from the latest payout request or bank bounce, and the branch's auto-expiry email lists the held loans. If a payout still arrives on an expired loan, the branch's failed-payout contacts get a **Payout Received on Expired Loan** email; the loan is not reinstated automatically.
- Returning a loan to **Active** now reopens only the collection tickets its earlier account status closed, each at its own earlier status. Tickets closed by payment or by hand (Collected, Discounted, Cancelled) stay closed. **Early Settlement** and **Cooling Off** now close tickets as Collected.
- Opening a Collection Ticket offline now shows one connection message and keeps the ticket on screen, instead of an error. Saving a ticket now stops while you are offline, instead of half-saving, and sending an SMS offline shows one message.
- The cashbox reconciliation no longer starts a cash-up from an opening balance of R1.00 when it cannot see the last reconciliation (which then showed the whole float as Cash Over). If the last reconciliation can't be read, you see **Reconciliation Unavailable** and can retry.
- Uploading a bank statement PDF to **Gathr** works again — every upload was being refused with "No bank statement PDF was selected".
- **New Loan** no longer hangs on "Loading client profile.." — if part of the client profile fails to load, you're told to reload. A returning client with an active loan is no longer offered a first loan when the connection drops.
- **New Loan** now blocks a client outside the category's age limits, and a declined or blocked credit enquiry disables Affordability.
- On **Credit Enquiry**, changing the branch or category now picks the right bureau each time, instead of keeping XDS from the first branch. XDS consumer enquiries use the company's own XDS login; **Check XDS Account** under **Setup → Branch → Bureau** confirms it.
- An evaluation request now reaches the evaluator you named: the loan appears in their **My Evaluations**.
- Roles with Device or Users maintenance rights, or Configuration or Role setup rights, now always carry **Require secure password** and **Require device authorization**. Existing roles pick this up the next time they are saved.
- **Payroll Remittance:** a remittance with no instalment rows can no longer be published, the totals row no longer opens a menu that crashed, and printed remittance links now use a short Mobiloan link.
- **Reporting:** Result History lists every result for a report, newest first; reopening an older result no longer crashes on reports without status filters; the "Selected report currently displayed" check now works, so an unchanged report already on screen is not fetched again; and the screen says "DB synchronizes hourly" instead of a sync time it could not know.
- Company reports can run across all branches for users with Company report rights, for unedited standard reports; other reports stay limited to the user's branches.
- **SACRRA:** Upload Confirmation says "No SACRRA file has been generated for this SRN yet" instead of a database error, and File Download says "no file" only when the file is really missing.
- Allps card-terminal (POS) amounts are now always sent in whole cents, as the terminal expects (an amount like R1 055.85 could otherwise be sent with a stray fraction of a cent).
- A purchased report copy can now be deleted only by the user who created it.
- Profit and Loss no longer fails for a VAT company with no Other Income.
- Device Selection's remove options now read "Merge into other Device" / "Remove Device" (and "Remove User" / "Archive User" on the User screen).
- Behind the scenes, lender logins and keys have moved out of the Configuration record into Mobiloan's server settings (Configuration → Integration no longer shows XDS or CDS logins), and your reporting database now repairs a missing column by itself instead of stalling.

***

### ❓ Frequently asked questions

#### Why does my device say "Please update Mobiloan" when I try to sign a loan?

Devices still on **4.90.04** are refused at loan signing after this release. Update Mobiloan to
**4.90.05**, then fully close and reopen the app.

#### Why did my OTP come by SMS and not WhatsApp?

Staff OTPs (Forgot Password, first login, Forgot SurePhrase, device authorisation, lock-out unlock
and profile changes) are now sent by Mobiloan's server by SMS. WhatsApp is no longer offered for
staff codes. A profile change can also use a voice call where your lender allows it.

#### Can clients still get their OTP on WhatsApp?

Yes. For the client cellphone check and loan acceptance, the client can receive the code by
WhatsApp when your **Authorized OTP platforms** include WhatsApp. SMS and voice call remain
available. The server sends the code and checks it; the device never knows it.

#### My OTP says "invalid or expired". What now?

A code works once and expires after 5 minutes or 5 wrong tries. Press **Resend** to get a new one.
A cellphone number can receive at most one code a minute and five an hour; if you hit that limit,
the message tells you how many minutes to wait. Sending a code needs a connection.

#### I forgot my password. Do I still need my old one?

No. **Forgot Password** → verify the OTP takes you straight to setting a new password. You are not
asked for the old password, or for a second OTP.

#### My user code is locked. How do I get back in?

The lock lifts by itself 24 hours after it was set, timed by Mobiloan's server, so changing the
phone's clock does not lift it. A verified Forgot Password OTP clears it at once. If you have no
cellphone number on record, ask your administrator.

#### Where do I enter our XDS Credit Decisioning login now?

On each branch: **Setup → Branch → Credit Decisioning**, section **XDS Credit Decisioning**. Enter the
username and password and press **Save & Check Account**. Mobiloan uses only the login of the loan's
own branch.

#### What happens if a branch has no XDS Credit Decisioning login?

The analysis is skipped for loans on that branch, with no XDS charge, and the loan carries on.
Enter the branch's login to start analysing its loans.

#### What is the Payroll row on the credit decision?

XDS Credit Decisioning now sends the client's latest payslip (PDF preferred; a camera photo is also
accepted) with the analysis. The **Payroll** row shows what was found. If the payslip was read as a
different kind of document, the row says so.

#### What is XDS Mettus?

A second way to read bank statements for lenders on XDS Credit Decisioning, chosen under
**Configuration → Integration → Bank statement analysis provider**. With XDS Mettus you upload the
statement PDF on the Digital Bank Statements screen; with Gathr, nothing changes.

#### Why won't Loan Insurance Unlock setup accept the old password?

The **Unlock setup** password has changed and is now checked by Mobiloan's server. Your
administrators were given the new value. Unlocking needs a connection, and more than 10 tries in 15
minutes are refused for a while.

#### Why does Balance Current show the settlement letter's amount?

While a settlement letter is active, **Balance Current** and **New Transaction** use the letter's
quote, less anything collected since it was issued, for a settlement date on or after the letter's
date. Reprinting the letter recalculates it. Letters printed before this update recalculate as
before.

#### Why wasn't this loan auto-expired?

A loan whose payout was requested is held from auto-expiry for 7 days from the latest payout request
or bank bounce. The branch's auto-expiry email lists the held loans. After 7 days it expires as
usual.

#### A loan went back to Active. Why did only some collection tickets reopen?

Only tickets that the earlier account status closed are reopened, each at its own earlier status.
Tickets closed by payment or by hand (Collected, Discounted, Cancelled) stay closed.

***

Branches need no install — the release is applied centrally. After deploy, force-close and reopen the app (or log out and back in) so the new sign-in and OTP screens load.
