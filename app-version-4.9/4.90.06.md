# 4.90 Release notes

## 4.90.06 - Mobidoc Bank Statements, TFS Screening and Safer User Security

_Released: 2026-11-30_

Mobiloan **4.90.06** builds on **4.90.05** (25 November 2026). Below is what your branches, agents and administrators will notice — summarised for day-to-day use.

**Before rollout:** every device must update to 4.90.06 — a device still on 4.90.05 is told to update before it can sign a loan. Administrators who approve payouts should tick the new **Bank statement fraud** right (under **Evaluation**) on the roles that approve payouts (see the Mobidoc item below). After deploy, staff should fully close and reopen the app.

### 🚀 New

**Mobidoc Bank Statements.** Every bank account now has a **Mobidoc bank statements** option. It shows the client's Mobidoc send-to address (for example `ts@mobidoc.io`) and every statement the client has emailed, with Mobidoc's forensic verdict first: **Suspect · N flags** or **Clean · score**. Press the verdict to see each forgery flag in plain words, or print a one-page **Forensic report (PDF)**. Statements file themselves on the client as they arrive — no more pressing Check — and opening the screen checks for new ones. A password-protected statement is opened with the client's ID number so it can be checked too. A statement from a different bank than the account is listed and marked in red, and a PDF the client has already sent before is filed and marked **· Copy**. Imported statements are named with their verdict, for example _Bank: Email statement · Suspect (2 flags)_.

**Suspect statements raise a payout alert.** A loan whose latest bank statement Mobidoc calls suspect now raises the payout alert for bank statement fraud. Only roles with the new **Bank statement fraud** right (under **Evaluation**) can approve past it.

**Tools → TFS Screening.** Screen any individual against the TFS sanctions list on demand, and see the history of earlier screenings. Match notifications go to the **TFS Bulk Screening Notification Email** in Configuration, which has been set for every lender.

**Payroll agreement clauses.** Payroll loans now carry the salary-deduction wording for BCEA section 34 (clause 2.2, with the employer's name filled in), deduction on termination of employment (clause 2.4) and limited employer disclosure (clause 2.5). They print only on payroll loans signed on this version; a loan signed before keeps its original wording when its PDF is recreated.

**See documents on preapproved applications (optional).** A new setting, **Configuration → Alert → Show documents on Requiring Approval and Preapproved applications**, lets staff view the client's documents on those applications. It is off until you tick it; nothing changes if you leave it.

**Client Status on Collection Tickets.** The Collection Tickets table has a **Client Status** column showing the client's hold status (for example Management Hold).

**Report 44 shows the Originator.** _Complete list of all paid out loans with employer information_ has a new last column, **Originator**. Existing columns keep their place, so Google Sheet syncs are not disturbed.

***

### 🛠️ Improvements & Fixes

- **Forgot Password** works again for staff whose cellphone number is saved starting with 0. Previously the reset was refused at the last step.
- Changing a user's **password, SurePhrase, cellphone, devices, role or status** now asks the person making the change to confirm their own password (or uses the OTP they just verified). An administrator's confirmation is remembered for 10 minutes. These changes are now checked and saved on the server, so they cannot be made any other way.
- **Cancel Loan** goes through when the Amplifin mandate is stuck at PRECREATED after a failed cancel, instead of stopping at Mandate Cancel Pending. Mandates in any other live state still block the cancel.
- **Voice-note signatures:** the server now checks that the operator has the voice authorisation right and that the uploaded file is real audio (up to 2 MB), whichever way the loan is saved. The Loan Menu shows the saved voice note.
- **Insurance intermediary:** where policy documents name a separate insurance intermediary company, its FSP number no longer appears on the lender's line of the loan agreement. If the intermediary's details cannot be loaded, the policy documents are not produced, instead of naming the wrong company.
- **Payout screen:** if the client's payment history cannot load, the screen says the payout amount is unavailable and blocks the payout, instead of showing RNaN. Deductions that did load are still listed.
- **Client numbers:** a payout no longer gives a client an Allps client number that another client already holds; you are told to resolve the conflict first.
- **Wallet commissions:** a commission is no longer marked paid (with a success email) when Allps reports an earlier commission with the same reference. It stays unpaid and is flagged as unconfirmed.
- **Receipts with a discount** now split the discount and its VAT correctly. Older receipts are being corrected centrally; branches do not need to do anything.
- **Reports 35, 119 and 69** no longer fail with SQL errors.
- **New SQL reports** preselect every loan status, including Sold to third party. Edit SQL → Update on a custom report keeps its own template.
- **Google Sheets report syncs** finish with their normal confirmation again, instead of an error after the sheet was already updated.
- **Document validity:** a document type with no validity set now shows as **1 day (default)** in Setup, which is how it has always behaved at origination. Optional document types can now have a validity too.
- **Web app applications:** bank statements that arrive after the client submits are linked to their open application. If a web app submit is not PIN-verified, the reply now says which documents were not saved, instead of reporting success.
- **Web app setting:** lenders can require the applicant to capture a valid bank account before submitting (off by default).
- **Affordability contract** shows the client's declared living expenses as Necessary expenses, not the minimum norms.
- A **client whose branch was deleted** no longer crashes the client profile.
- A **terms acceptance** that is not an image no longer stops the loan from saving.
- **Company XDS logins** can be saved again from **Setup → Branch → Bureau**.
- **Hyphen account verification** results are processed as soon as Hyphen replies.
- **Behind the scenes:** connections to Sudonum, Gathr and GroupsRUS now go through Mobiloan's server, so their access keys are no longer held on devices; gateway traffic moved to Mobiloan's new gateway (Mobigate). No action is needed.

***

### ❓ Frequently asked questions

#### Why does the app tell staff to update before they can sign a loan?

Every device must run 4.90.06. A device still on 4.90.05 saves user passwords and cellphones the old way, which the server no longer accepts, so it is stopped at loan signing and asked to update. Force-close and reopen the app (or log out and back in) to update.

#### Why does changing a user's password or cellphone ask for my own password?

Changes to a user's password, SurePhrase, cellphone, devices, role or status are now checked on the server before they are saved. The person making the change confirms their own password, or the OTP they have just verified is used. An administrator's confirmation is remembered for 10 minutes, so a batch of changes does not ask every time.

#### A staff member could not finish Forgot Password last week. Is that fixed?

Yes. Staff whose cellphone number is saved starting with 0 were refused at the last step. That is fixed in 4.90.06; they can run Forgot Password again.

#### Where do I find a client's emailed bank statements now?

Open the client's **Bank accounts**, press the account and choose **Mobidoc bank statements**. The screen shows the address the client must email statements to, and every statement Mobidoc has received for that account. Statements file themselves on the client as they arrive, and opening the screen checks for new ones; **Check** and **Refresh table** are still there if you want them.

#### What does "Suspect" mean? Does it stop the loan?

**Suspect** means Mobidoc found signs the statement was altered; press the verdict to see each flag in plain words. A suspect statement raises the bank statement fraud payout alert, so the payout needs someone whose role has the **Bank statement fraud** right (under **Evaluation**). **Clean** with a score means no forgery flags were found. The forensic report can be printed for the file.

#### The client's statement is password-protected. What happens?

Mobidoc asks Mobiloan for the client's ID number and uses it as the password, then checks the statement and files it on the client. This works when exactly one client has the sender's email address on file and a valid South African ID number. Otherwise the statement waits at Mobidoc; ask the client to send an unprotected copy.

#### Why does a statement say "· Copy", or show two bank names in red?

**· Copy** means the client has sent the same PDF before; both are kept so you can see it was sent again. Two bank names in red (for example _Capitec Bank ≠ First National Bank_) mean the statement is from a different bank than the account it was sent for, which is worth checking.

#### Why was a voice note refused at Acceptance?

The server now checks every voice note: the operator needs the voice authorisation right on their role, and the file must be real audio of up to 2 MB. An empty or non-audio file, or an operator without the right, is refused.

#### How do staff see documents on Requiring Approval and Preapproved applications?

Tick **Configuration → Alert → Show documents on Requiring Approval and Preapproved applications**. The documents are view-only on those applications. If the setting stays off, the screen works as it always has.

#### Setup shows a document type's validity as "1 day (default)". Should I change it?

Only if the document should be reused for longer. A blank validity has always meant 1 day at origination; Setup now says so. Set the number of days a document stays valid if you want an earlier upload to count on the next loan.

#### Who receives TFS screening match emails?

The address in **Configuration → TFS Bulk Screening Notification Email**. It has been set for every lender, from the company's Accounts Email Address where there was one; change it there if a different person should receive matches.

#### Which loans get the new payroll clauses?

Payroll loans signed on 4.90.06. A loan signed before the update keeps its original wording, even when its PDF is recreated.

#### Why does the payout screen say "Payout unavailable"?

The client's payment history could not be loaded, so Mobiloan cannot work out the payout amount and blocks the payout rather than show a wrong figure. Close and reopen the payout once the connection is back; the screen loads the history again.

#### Cancel Loan used to stop at "Mandate Cancel Pending". What changed?

If the Amplifin mandate is still at PRECREATED (never activated), the loan now cancels. The PRECREATED mandate can stay at Amplifin until it is cleared there, but it cannot collect. A mandate in any other live state still blocks the cancel until it is cancelled at Amplifin.

***

Branches need no install — the release is applied centrally. After deploy, force-close and reopen the app (or log out and back in) so the new screens load.
