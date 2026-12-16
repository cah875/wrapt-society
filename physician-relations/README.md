# Clinic Impact, by BenchWise Health

Physician CRM + referral / order tracking, built to be dropped into a web folder as-is. This copy is set up for
Northwest Specialty Hospital. The product was called Physician Relations and DocDock before it was named Clinic Impact.

```
physician-relations/
  index.html    the whole app
  brand/        Clinic Impact and BenchWise Health logos (SVG) and brand-tokens.css; see "Brand" below
  favicon.ico, icon-512.png, apple-touch-icon.png    browser tab and home screen icons
  api.php       the server side — talks to the database
  config.php    logins (edit this one)
  .htaccess     keeps the database private
  .user.ini     raises the hosting's upload limit so attachments up to 15 MB work
  lib/          pdf.js (Mozilla, Apache 2.0) — reads Meditech worklist PDFs in the browser
                xlsx.full.min.js (SheetJS, Apache 2.0) — reads PowerBI .xlsx exports for the scorecard
  imports/      scorecard data files to upload through the app (not for the web folder)
  data/         created automatically on first use: the SQLite database + attachments
```

## Putting it on docdockcrm.com
The domain needs ordinary PHP web hosting (GoDaddy Web Hosting / cPanel, or any Linux host). It cannot run on
"static" or "website builder" hosting, because api.php has to write the database file.
1. In the hosting control panel, point docdockcrm.com at a folder (GoDaddy: *Domains → Add domain* and note the
   document root, usually `public_html/docdockcrm.com`).
2. Upload the **contents** of this folder into that document root, so `index.html` and `api.php` sit directly
   inside it. Nothing to install, no build step.
3. Turn on the free SSL certificate for the domain (GoDaddy: *Security → SSL/TLS*). The .htaccess file redirects
   every visit to https:// automatically.
4. Open https://docdockcrm.com. The first visit creates `data/physician-relations.sqlite`. If you see
   "data folder is not writable", give the `data` folder write permission in the file manager (755 or 775).
5. Sign in. Everyone now shares one database and sees the same records, on any device.

**Preview on your own computer:** double-click `index.html`. It runs in *preview mode* (yellow banner) and
keeps records in that browser only — handy for training. If you have PHP installed, run
`php -S localhost:8080` inside the folder and open http://localhost:8080 to preview the real shared mode.

## What it does
**Physicians** — contact info, specialty, practice, practice manager, yearly goals vs. actuals (surgeries and
ancillary), status tracker (Prospect / Referrer → Packet Sent → Credentialing Done → On-Boarded).

**Contact log** — every call, email, visit or text: who, how, what was said, attachments, the ask, and a
follow-up date. Follow-ups roll into a queue (overdue / due this week / just mine).

**Referrals & Orders** — follow a patient hand-off step by step so nobody is lost:
- A referral is a chain of steps, e.g. *Urgent Care → Dr. Glassman* (spine consult), then
  *Dr. Glassman → Imaging – CT* (CT lumbar), then *Dr. Glassman → Physical Therapy*.
- Each step has four checkpoints with dates: **Sent → Scheduled → Seen / done → Results back**. The days
  between checkpoints are shown on each step.
- A referral is flagged **At risk** when nothing has moved for N days (Settings, default 14) or an appointment
  date passes without being marked as seen. At-risk referrals appear on the Home page and as a red count on
  the Referrals tab.
- A referral sent **outside NWSH** is never flagged At risk, because nobody here can follow up on it. It stays in
  progress with an "Outside NWSH" tag, and it is left out of the At risk tab, the Home and physician counts and the
  morning email. "Outside" comes from the Destination column of the Meditech worklist, or from a step entered by
  hand that is sent to "Outside provider". If a later step brings the patient back to NWSH, the normal rule applies.
- A referral is **closed as seen** when the provider it was sent to later refers the same patient onward (a later
  date, same MRN, sent by that provider or by someone at the clinic it was sent to). Meditech rarely updates the
  first line, so it would otherwise sit as "no movement". The date seen is the date of the onward referral. It
  shows "Complete" with a "Referred onward" tag and a link to the onward referral; Reopen undoes it for good.
  The check runs when the records load and after each worklist import (`closeOnwardReferrals` in `index.html`).
- A referral Meditech shows as **scheduled** (auth status starting "Scheduled") is shown at the Scheduled step and
  is never flagged At risk: the receiving department has booked the patient. The worklist usually never reports
  the visit afterwards, so once N days pass with nothing further (Settings → Alerts, default 30, 0 turns it off)
  the referral is closed as **presumed seen**, dated at the last date Meditech reported, with a "Presumed seen"
  tag. Nobody confirmed the visit, so these are left out of the days-until-seen averages. Reopen keeps it open for good, and a later worklist that reports a real
  outcome (cancelled, complete) replaces the presumption. Old worklists never need re-running for this
  (`closePresumedSeen` in `index.html`; it runs when the records load and after each import).
- Meditech statuses starting "Declined", "Cancelled", "Denied" or "Expired" close a referral as dropped out, and
  those starting "Complete" or "Closed" close it as complete. Auth status "Referral Outside" counts as outside NWSH.
- "Patient didn't follow through" records a drop-out with a reason; "Close — care complete" ends a journey.
- Reports: in progress / at risk / completed / dropped out, average days until seen and until results, and a
  by-destination table (who receives referrals and how fast they move). Spreadsheet download of every step.
- Each physician's page shows the referrals they sent or received.
- **Import from Meditech**: in Meditech Expanse open ARM Tracking → the *Referrals - All* worklist, print it to
  PDF, then on the Referrals page click *Import from Meditech* and pick the PDF. New referrals are added, ones
  already tracked get their Meditech status updated, nothing entered by hand is overwritten. Patients are
  stored by MRN and initials only; names and birth dates in the PDF are dropped on the spot. A referral type
  the reader has not met before is worked out from the file itself (a type is whatever several records end
  with) and listed once in the review, so a middle name can never be kept as part of a type; a type seen too
  rarely to be sure of is saved as "Other referral". Records saved by earlier versions are corrected on load. The same button
  also accepts a `.json` worklist file prepared outside the app. Do not upload worklist files to the web
  folder — they go through the browser only.
- **The Meditech Excel report (ARMAuthData)**: the same *Import from Meditech* button takes the Excel report that
  lists every authorization and referral tracking line for a date range (sheet `ARMAuthData`, one line per
  Tracking Num). One file refreshes every month it covers, so months never need running one at a time.
  - Referral lines go to the tracker by MRN and initials: referrals out of the clinics (`AMB.*`, `OTREF`, `OUT`,
    `NWPULMREF`) and referrals in to them (`AMB.*IN`, tagged "Incoming"). A line is matched by its tracking
    number; a referral first read from the printed worklist has none, so it is paired with the report line for
    the same patient and order whose date is closest and keeps what only the worklist knew (order status,
    destination, needed-by date).
  - The report has no Order Status or Destination column. Inside or outside is worked out from the referred-to
    location (`NC.`/`NH.` codes are NWSH). Where the location is blank the referral shows "Destination not
    stated" and is not flagged At risk. If those two columns are added to the report they are used.
  - Status and type codes are turned into the words the worklist uses (`SCHEDREF` → "Scheduled Referral"), and
    provider codes (`JAMJES`) into names from the workbook's Provider List sheet (its Expanse, Last Name and
    First Name columns only), the Ordering Prov Name column, or a physician record whose name fits the code.
    The codes learned are kept in settings (`mtCodes`).
  - Every line, including imaging, surgery, pain, procedure requests and sleep studies, is also counted by month,
    type, provider, payer and status for **Reports → Authorizations** (collection `auths`, counts only).
  - The workbook is read in the browser and never uploaded. Patient names become initials; account numbers,
    policy numbers, diagnoses and CPT columns are not read.
- With tens of thousands of referrals the page load is sent compressed (`api.php`), and the morning email reads
  only open referrals and the last week's closures, and names at most 40 at-risk referrals with a link to the rest.

**Reports → Surgical volume** — procedure cases and gross charges by surgeon, by week and by month, for every year loaded.
Pick a surgeon (or all surgeons), switch between case volume and gross charges, smooth the weekly line with a
4-week average, and turn room types on and off (OR 1–10, Surgery Center 11–12, MPR, Endo / Axis / IR). The
summary compares the latest year with the same weeks of earlier years; the table shows every month, quarter,
same-weeks total and full year. Each matched physician's page gets a "Surgical volume & charges" card.
- **Upload surgeon scorecard** (administrator, on the Scorecard page or in Settings) reads the PowerBI case
  export (.xlsx or .csv) or a scorecard data file (.json) in the browser, shows what will change, and saves
  surgeon-level totals only. The weeks and months the file covers replace what is stored for them; everything outside
  that stretch stays, so a monthly export can be added on top of earlier ones. Export whole months, starting the day
  after the stored data ends (the review step points out any gap or partial month).
  Surgeons whose names differ between exports ("DEWING, CHRISTOPHE" in a width-limited export, "DEWING, CHRISTOPHER"
  in another; two spellings that match the same physician record) are folded into one record, on upload and at sign-in.
- **Download data file** writes the stored totals back out as a .json that can be uploaded again or kept as a
  backup. The starting file is in `imports/`.

**Reports → Imaging referrals** — who orders imaging at NWSH facilities (hospital, Axis, Breast Imaging Center, urgent
cares), by month, modality and facility, with a resulted and cancelled count. Pick a referring provider or see
everyone, choose a period, and turn modalities and facilities on and off. Matched physicians get an "Imaging
referrals to NWSH" card on their page, and the physicians list can sort by imaging exams ordered.
- **Upload imaging referrals** (administrator, on the Imaging referrals page or in Settings) reads the Meditech
  imaging export (.txt, .csv or an Excel workbook with SITE NAME, CATEGORY, SVC DATE, STATUS, REFERRING columns) in the browser.
  In a workbook with several sheets only the one with the most rows is read, so exams are not counted twice.
  Patient columns are dropped on the spot; only counts by provider, month, modality and facility are stored.
  The months in the file replace what is stored for those months; other months stay.
- **Download data file** writes the stored counts as a .json that can be uploaded again.

**Reports → Clinic financials** — upload the monthly *NWSH Departmental Operating Statements* workbook (.xlsm) and
Clinic Impact reads every department tab (33001 Internal Medicine through 88100 Inland Shoulder Clinic, imaging included;
hospital departments optional). For each department it keeps visits, gross and net revenue, allowances, every expense
category with its GL lines, EBITDA, fixed and variable cost, break-even volume and staffing hours, by month, with the
budget and the prior year. The overview ranks departments by EBITDA and by how much of break-even volume they reach;
a department page tells the story in a sentence, charts visits against break-even, revenue against expenses, the
expense mix and fixed vs variable cost, shows the statement by month (actual, budget, prior year or variances, with
GL drill-down) and has a what-if panel: change revenue per visit, variable cost per visit, fixed cost or clinic days
and see the break-even volume and gap recalculate. Everyone with a login can open it.

Each department page also has: a **key** defining every term in plain language; **Why the result is what it is**
(the gap to budget or prior year split into visits, revenue per visit and each expense category); **Fixed and variable
cost** worked out both ways, since provider pay is the largest cost in a clinic and behaves differently from supplies
(the finance statement counts physician, NP and PA salaries as variable; "Providers on salary" counts them as fixed,
which is the right view when existing providers have open slots); a **Provider pay planner** (set a base pay, a rate
per work RVU and the encounters a month for physicians, NPs and PAs, or add a provider, and see provider pay, pay per
work RVU, EBITDA and break-even recalculate; nothing is saved); **Visit coding and what it is worth** (office-visit
levels by provider against all NWSH clinics, and what moving visits from one level to another adds in revenue and
takes off break-even, valued at the Medicare fee schedule carried in Meditech); and a **purpose note** anyone can
edit, for departments that run at a loss on purpose.

**Reports → Provider billing** — upload the Meditech *Performing Provider RVU* report (.txt), one month at a time.
The month the report was run for replaces what is stored; charges dated just outside it (stays that cross month end)
are added to their own months without replacing anything. Only totals by performing provider, visit location, month
and CPT/HCPCS code are stored (encounters, units, work RVUs, charges, and payments by provider, since Meditech posts
payments to the account, not to a code); patient names and account numbers never leave the browser. Filter by location, provider and month; see
E/M level mix, wRVU per encounter, collections and every code billed. Each billing view states how much of it was **final coded** (the account's Meditech coding status was Final when
the report was run). Locations are tied to their department tab,
so a department's financial page also shows billing by provider, and a matched physician's page gets a
"Billing & RVUs" card.

The chart area of a clinic page includes a **visit level curve** (the E/M bell curve): the share of office visits
billed at each level, for established and new patients, drawn against all NWSH clinics and against the national
Medicare distribution for the clinic's specialty (CMS, Medicare Part B Physician/Supplier National Data, CY2025,
Evaluation and Management Codes by Specialty; the specialty can be changed on the card and is saved for everyone).
To refresh the national figures when CMS posts a new year, replace the `EM_NATIONAL` constant in index.html.

Charge lines with no performing provider are the hospital's own facility billing (room time, implants, supplies,
recovery, technical fees). Provider billing keeps them out of the provider table and shows them under
**Hospital facility charges**, by attending provider. Each clinic's financial page ends with **What this clinic's
providers bring to the rest of the hospital**, in charges from the RVU reports: imaging they ordered at the hospital
(MRI, CT, ultrasound, mammography), X-rays taken in the clinic (booked to Imaging) and facility charges on their
surgery, procedure and therapy cases, none of which sit on the clinic's own statement. **Physician profile tabs.** A physician's page has three tabs: **Relationship** (status, details, goals, referrals,
tasks, contact log), **Scorecard** (headline tiles for procedure cases, work RVUs, visit coding, hospital charges,
imaging ordered, procedures their patients went on to and referrals, each against its comparison, then the detail
cards) and **Profit and loss** (the provider's share of each clinic they bill in: net revenue by share of charges,
provider pay by share of work RVUs within their type, supplies and overhead by share of encounters, with the
assumptions listed on the page; hospital work is shown beside it and not counted). The Clinic to procedure detail
window names each procedure and has **Export to Excel**.

**Colonoscopy and GI referrals, by who sent them** (Reports, Referral tracking) counts the Meditech referral orders
that match a set of words (colonoscopy, gastro, endoscopy, EGD by default; anyone can change them) by referring
provider and clinic, with how many are done, scheduled, not yet scheduled or dropped, and who they were sent to. It
shows family medicine and urgent care providers by default and all referring providers on request. A provider's clinic
comes from the worklist's "Referred by Location" (kept from this version on) or from where the provider bills most.

**Clinic to procedure** (Provider billing, third view; also a card on each
clinic page) shows the surgeries, endoscopies, pain procedures and interventional radiology cases a clinic's patients
went on to. The RVU report names no referring provider on a surgery account, so patients are followed instead: the
administrator picks all the monthly RVU report files together under **Trace patients to procedures**, and the browser
links each procedure to clinic services the same patient had with another provider in the 180 days before it (30, 60,
90 or 180 on screen). A visit is a billed service on a clinic visit account; the surgeon's and assistant's own fees
never count, and a same-day line counts only with an office visit code. Only counts and hospital facility charges by
clinic provider, clinic, proceduralist, type, month and time since the visit are stored: no patient names, account
numbers, file names or payments. It shows where patients went next, not who referred them. Each run replaces the
last; **Remove the trace** deletes it. Picking every file is a one-time step on each computer (see *What the trace
keeps on this computer* below). The Clinic financials overview opens with **What stands
out**: the largest losses, the biggest budget misses and their main cause, departments within reach of break-even,
and what closing each clinic's visit-coding gap to the NWSH average would be worth. Months uploaded before this
version need their RVU report uploaded again for facility charges to be tied to an attending.

**Imaging referrals** leave cancelled orders out of every count. Meditech files C-arm time during pain injections
and surgery under Interventional Radiology ("IR Fluoroscopy <1hr / >1hr"); Clinic Impact moves those lines to their own
"Procedure Fluoroscopy" group, switched off unless turned on, so Interventional Radiology shows real IR referrals
(arthrograms, myelograms, lines and ports). Re-upload the imaging export once for this to apply to stored months.

**Interventional procedures** are counted across every modality. Meditech files interventional work under the
equipment that guided it (a "CT Guided Biopsy" is a CT Scan, a "US Guided Thyroid FNA" is an Ultrasound), so its
Interventional Radiology category holds only the procedures named "IR". On upload, Clinic Impact reads the PROCEDURE
column and marks biopsies, needle aspirations, guided injections and nerve blocks, drains, paracentesis, kyphoplasty,
localizations, lines and ports as interventional (the rule is `IMG_PROC_RX` in `index.html`; angiograms and the scan
after a myelogram or biopsy are left out). Each exam still counts once, under its own modality; the report adds an
"Interventional procedures" tile, a column in By month that is not added to the total, a breakdown by modality, and
"Interventional procedures (any modality)" under Rank providers by. Only the count per provider, month, modality and
facility is stored (the `i` field), never procedure or patient detail. Months uploaded before this version show
their number with a plus sign, because only the Interventional Radiology category can be counted for them; upload
that month's export again to fill it in.

**Searchable pickers** — the surgeon and referring-provider boxes on the reports filter as you type; arrow keys
and Enter pick, the × clears. The surgical volume report can be scoped to a whole specialty ("All Orthopedics")
and broken out by service line (operating rooms, surgery center, pain and procedure rooms, endoscopy,
interventional radiology, Axis). The imaging report can rank providers by one modality.

**Tidy up names** (Settings, administrator) — finds different spellings of the same specialty, city or practice
("Orthopaedics", "orthopedics", "Orthopedic") and merges them. New entries typed on the physician form or
uploaded from a spreadsheet are matched to spellings already on file.

**Sign-out timer** (Settings, administrator) — how long someone can leave the app untouched before being signed
out. Default 4 hours; the value in Settings overrides `idle_minutes` in config.php.

## Logins
Edit `config.php`. Passwords are stored as bcrypt hashes, never in plain text. To change one: sign in as
`admin` → Settings → Password hash generator → paste the hash into `config.php`. The `admin` login is the
only one that can delete records, restore a backup or erase everything.

## Patient information — please read
Referral tracking involves patient data, which makes this a HIPAA matter:
- The app asks for **MRN and initials only** and tells users not to enter names or dates of birth. Keep it that way.
- Use HTTPS (the site already has it), keep the folder behind the built-in login, and do not put it on hosting
  that your compliance officer has not approved for PHI. Shared web hosting often does not come with a
  Business Associate Agreement — check before going live with real patient identifiers.
- Export a backup regularly (Settings) and store it somewhere secure.

## Sorting tables

Click a column heading on almost any table to sort by it; click again to reverse. Numbers and dates start largest or latest first, names start A to Z. Total rows stay at the bottom, and the choice is kept while the page is open. Tables whose order carries meaning (the operating statement, the EBITDA drivers, a provider's profit and loss, the pay planner and the office-visit code mix) stay in their fixed order. To keep another table fixed, add `data-nosort` to its `<table>` tag.

## Clinic page sections

A clinic's financial page keeps its summary, sentence and headline numbers at the top, then splits the rest into four tabs: Performance (charts and the EBITDA drivers), Ways to Improve (break-even, pay planner, visit coding), Financial Statement (statement, cost types, staffing hours), and Provider Impact (billing by provider, downstream imaging and procedures). The chosen tab is kept when you change clinic or period. Printing prints all four.

## Section cards on other pages

The same large section buttons split the other long pages: Provider billing (By Provider, By Location, Codes), the Clinic financials overview (Departments, Charts), Surgical volume (Trends, Service Lines & Specialties, By Period), Settings (Team & Logins, Lists, Alerts & Sign-out, Backups & Data) and the physician profile (Relationship, Scorecard, Profit and Loss). The report switcher at the top of every report is a row of rounded buttons with icons. Each page remembers the section you were on while the site is open, and printing prints every section. To add cards to another page, build a list of `[key, name, icon, description]` and use `secTabsHTML` and `secPane`.

## Home

Home opens with a banner (greeting, what is waiting on the team today, Add and Find a Physician, patient lookup) and then **The hospital at a glance**: one tile for each report that has data loaded (surgical cases against the same weeks last year, the clinics' combined EBITDA and how many are at break-even, referrals in progress and at risk, imaging exams and provider work RVUs for the last full month). Each tile opens its report. Below are the day's list of tasks, at-risk referrals and follow-ups, the relationship counts, the pipeline, goals and recent activity.

## Information markers

A small circled *i* sits beside the main labels on tiles and column headings. Hovering, tabbing to it or tapping it shows how that number is worked out. The explanations live in one list, `TIPS`, in `index.html`: each entry is a pattern that matches the label, a title and the text. Add a line there to explain another label; nothing else needs changing.

## Excel exports for a clinic

- **Export to Excel** in any **Codes** window (a provider at a clinic, an attending's facility charges, or a location on the billing report) writes that selection: the codes, units by quarter and by month, and totals by quarter and by month.
- **Export all codes to Excel** on a clinic's Provider Impact tab does the same for every provider at the clinic together.
- **Export clinic to Excel** (top right of a clinic page, and on the Provider Impact tab) writes the whole clinic: a summary against budget and last year, every measure by quarter, quarter over quarter, year over year, by month, the full statement with its GL lines, then providers, providers by quarter and month, codes, codes by quarter and month, codes by provider, visit levels, what the providers ordered at the hospital, and procedures that followed a visit.

Changes are only worked out between whole periods. A billing quarter is compared when all three of its months are loaded, and a month when its own RVU report was loaded and ran to month end; otherwise the change is left blank. Statement quarters come from the operating statement, so last year's four quarters are always there. Billing year-over-year columns appear once the same months of the earlier year have been uploaded. Workbooks are built in the browser and hold counts and dollars only.

## Providers who do not belong to a clinic

Meditech files a charge under the location where it was entered, so a provider from another service can appear under a clinic they are not part of. On a clinic's Provider Impact tab an administrator can open **Change who counts here** and untick them. They stay on the Provider billing report under that location, and are left out of the clinic's providers, pay planner, visit coding, downstream figures and Excel exports; the page lists who was left out. The statement itself is finance's and is not changed. Creekmore and Sarkis are taken off Women's Care out of the box (`FIN_NOT_HERE` in `index.html`). After changing this, run **Trace patients to procedures** again so the "each case once" totals drop their visits too; the page shows a notice until then.

## What the trace keeps on this computer

The trace follows a patient from one month's RVU file into another, and the website never holds patient names or account numbers. So that the earlier files do not have to be picked again each month, the administrator's browser keeps what the trace needs from every file it reads: visit dates, providers, places and hospital charges, filed under scrambled codes in place of patient names and account numbers. It sits in that browser's own storage on that computer (IndexedDB, database `docdock-trace`) and is never sent to the website.

- **Each month:** upload the month's RVU report to Provider billing as usual. The same file is kept for the trace, and when every month the trace was built from is on that computer, the trace is brought up to date by itself.
- **First time on a computer:** click **Trace patients to procedures** (shown on every Provider billing view) and pick the monthly files once. If only some months are missing, the page names them and only those files need picking.
- **Run the trace again from these** rebuilds the trace from the kept months with no file to pick, for example after a provider is taken off a clinic.
- **Forget the kept months** removes them from that computer. Clearing the browser's site data does the same. A private window cannot keep anything, so there every file has to be picked each time, as before.

The kept data holds visit and procedure dates for coded patients, so treat the computer it is on like one that holds the RVU files themselves.

## Modifier 25

The RVU report's CPT Modifiers and HCPCS Modifiers columns are read at upload, and units billed with modifier 25 are kept by code for each provider, location and month. The headline everywhere is **office visits (99202 to 99215) billed with modifier 25, out of all office visits**. It shows as a tile and a sortable column on Provider billing (by provider and by location), a tile on each clinic's Provider Impact tab and each physician's Scorecard, a column on every code table and Codes window, a line under What stands out on the clinic overview, and in both Excel exports (a Modifier 25 sheet in the clinic workbook, plus columns on the provider, code and by-quarter and by-month sheets). Months uploaded before this version have no modifier counts: upload each month's RVU report once more to fill them in. Until then those months show a dash and are left out of the share.

## Alerts

**Alerts** in the top bar lists providers whose volume has dropped, with a count beside the word. Each provider is measured against their own recent past: the latest whole month against the average of the three whole months before it.

- **Imaging referrals**: flagged when exams ordered fall 25% or more below that average. X-rays are left out, as is C-arm time logged during procedures.
- **Surgical volume**: flagged when procedure cases fall 10% or more below that average.

A month still in progress is never used. Providers with very small volumes are left out so one missing exam does not raise an alert (an average of at least 5 exams or 4 cases a month). All four numbers are set in Settings, Alerts & Sign-out, and apply to everyone. Each row shows the three months, the average, the latest month and the change, with **Open report**, **Assign a task** (the task title is filled in) and **Mark reviewed**, which moves the row to a Reviewed list until the next month's data arrives. Alerts need four whole months of data loaded.

## Tasks for anyone

**Assign Task** in the top bar opens the task form from any page. A task no longer needs a physician or a clinic: the "About a physician or clinic" box is optional. "Assign to" lists everyone with a login as well as the team list, so a task can go to a user who is not on the contact list. This needs the updated `api.php`, which sends the names of people with logins along with the data.

## Reports loaded and how current they are

Settings, Backups & Data opens with a table of every outside report Clinic Impact is built from: where it comes from, the newest date inside it, when it was last uploaded and by whom, and what it feeds. Home has a link to it, "How current is this data?". The six rows are the Referrals - All worklist, the Performing Provider RVU report, the clinic to procedure trace (the same RVU files), the imaging export, the surgical case export and finance's departmental operating statements.

## Downstream impact

**Reports, Downstream impact** turns the clinic to procedure trace around: instead of starting from a clinic, it starts from the surgeon. Pick one surgeon, several, a whole specialty or practice, or everyone, and it shows the cases they did, how many followed a visit at a clinic in the 30, 60, 90 or 180 days before, the hospital facility charges on those cases, and where the patients had been: by clinic, by clinic provider and by procedure. A fifth section lists the referrals the Meditech worklist records as sent to those surgeons.

"Of a visit at" chooses which visits count: **Other clinics** (anywhere except the surgeon's own clinic, which is any clinic where they billed visits themselves), **Family medicine and urgent care**, or **Any clinic**. By surgeon counts each case once; by clinic and by clinic provider count a case once per clinic or provider, so they add up to more than the total. **Export to Excel** writes the same selection.

The report needs the trace to be run on this version or later, because the trace now also keeps a row per surgeon and month. With an older trace it still opens, adds the counts up clinic by clinic, and says so. Like the rest of the trace it follows patients by name inside the browser and shows where a surgeon's patients had been, not proof of who referred them; the recorded referrals are the Referrals Sent section.

## Brand
The app is branded **Clinic Impact**, a product by **BenchWise Health**. The logo files in `brand/` are copied unchanged from `BenchWise-logo-kit/` at the top of the repository (the `clinic-impact` and `benchwise-health` sets; `surgical-performance` is a different product and is not used here). They must not be recolored, stretched, cropped or redrawn.

- Sign-in screens: `clinic-impact-logo-stacked.svg`, 170 px tall, with a footer under the form showing `benchwise-health-logo-horizontal.svg` at 24 px tall and "© BenchWise Health LLC".
- Header on every signed-in page and on a printed physician profile: `clinic-impact-logo-horizontal.svg` at 32 px tall (156 x 32).
- Every logo sits on a white or near-white background today, so none of the `-reversed` files is used. Use the matching `-reversed` file if a logo is ever placed on a dark background.
- `brand/brand-tokens.css` is loaded so the BenchWise colors and font stacks are available as `var(--bw-…)`. It is loaded in a way that changes no screen: the screens still use the Northwest Specialty Hospital colors and Open Sans. Fraunces and Inter are not loaded.
- Upload the `brand` folder and the three icon files with `index.html`; the page shows broken images without them.
