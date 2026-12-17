# MDTP Pensions – File Upload Summary

How each MDTP pensions service uses file upload, and what data is uploaded. It covers 20 repositories. 18 are based on their `service.md`. `pension-scheme-accounting-for-tax` and `ras-stubs` have no `service.md`, so they are based on their code.

- Pension Scheme Return:
  - [pension-scheme-return/service.md](https://github.com/arturopala/pension-scheme-return/blob/add-service-docs/service.md)
  - [pension-scheme-return-frontend/service.md](https://github.com/arturopala/pension-scheme-return-frontend/blob/add-service-docs/service.md)
  - [pension-scheme-return-sipp/service.md](https://github.com/arturopala/pension-scheme-return-sipp/blob/add-service-docs/service.md)
  - [pension-scheme-return-sipp-frontend/service.md](https://github.com/arturopala/pension-scheme-return-sipp-frontend/blob/add-service-docs/service.md)
- Accounting for Tax:
  - [pension-scheme-accounting-for-tax-frontend/service.md](https://github.com/arturopala/pension-scheme-accounting-for-tax-frontend/blob/add-service-docs/service.md)
  - [pension-scheme-accounting-for-tax](https://github.com/hmrc/pension-scheme-accounting-for-tax) (code)
- Event Reporting:
  - [pension-scheme-event-reporting-frontend/service.md](https://github.com/arturopala/pension-scheme-event-reporting-frontend/blob/add-service-docs/service.md)
  - [pension-scheme-event-reporting/service.md](https://github.com/arturopala/pension-scheme-event-reporting/blob/add-service-docs/service.md)
- Relief at Source:
  - [ras-frontend/service.md](https://github.com/arturopala/ras-frontend/blob/add-service-docs/service.md)
  - [ras-api/service.md](https://github.com/arturopala/ras-api/blob/add-service-docs/service.md)
  - [ras-stubs](https://github.com/hmrc/ras-stubs) (code)
- No file upload:
  - [manage-pensions-frontend/service.md](https://github.com/arturopala/manage-pensions-frontend/blob/add-service-docs/service.md)
  - [pension-administrator/service.md](https://github.com/arturopala/pension-administrator/blob/add-service-docs/service.md)
  - [pension-administrator-frontend/service.md](https://github.com/arturopala/pension-administrator-frontend/blob/add-service-docs/service.md)
  - [pension-practitioner/service.md](https://github.com/arturopala/pension-practitioner/blob/add-service-docs/service.md)
  - [pension-practitioner-frontend/service.md](https://github.com/arturopala/pension-practitioner-frontend/blob/add-service-docs/service.md)
  - [pensions-scheme/service.md](https://github.com/arturopala/pensions-scheme/blob/add-service-docs/service.md)
  - [pensions-scheme-frontend/service.md](https://github.com/arturopala/pensions-scheme-frontend/blob/add-service-docs/service.md)
  - [inheritance-tax-on-pensions/service.md](https://github.com/arturopala/inheritance-tax-on-pensions/blob/add-service-docs/service.md)
  - [inheritance-tax-on-pensions-frontend/service.md](https://github.com/arturopala/inheritance-tax-on-pensions-frontend/blob/add-service-docs/service.md)

## Overview

| Service | Type | Uses file upload? | What is uploaded |
|---|---|---|---|
| [`pension-scheme-return-frontend`](https://github.com/arturopala/pension-scheme-return-frontend/blob/add-service-docs/service.md) | Frontend (UI) | Yes, directly | One CSV of scheme members (bulk member upload) |
| [`pension-scheme-return`](https://github.com/arturopala/pension-scheme-return/blob/add-service-docs/service.md) | Backend | No, not directly | Gets the members from the upload inside the compiled return, as structured data |
| [`pension-scheme-return-sipp-frontend`](https://github.com/arturopala/pension-scheme-return-sipp-frontend/blob/add-service-docs/service.md) | Frontend (UI) | Yes, directly (main data-entry route) | One CSV per asset type: member-level asset transactions |
| [`pension-scheme-return-sipp`](https://github.com/arturopala/pension-scheme-return-sipp/blob/add-service-docs/service.md) | Backend | No, not directly | Gets the validated upload results as JSON transaction lists, one asset class at a time |
| [`pension-scheme-accounting-for-tax-frontend`](https://github.com/arturopala/pension-scheme-accounting-for-tax-frontend/blob/add-service-docs/service.md) | Frontend (UI) | Yes, directly (optional, per charge) | One CSV of member-level charges, for charge D (lifetime allowance), E (annual allowance) or G (overseas transfer) |
| [`pension-scheme-accounting-for-tax`](https://github.com/hmrc/pension-scheme-accounting-for-tax) | Backend | No, supporting only | Keeps the upload status and the validation outcome. Gets the parsed charges as journey answers |
| [`pension-scheme-event-reporting-frontend`](https://github.com/arturopala/pension-scheme-event-reporting-frontend/blob/add-service-docs/service.md) | Frontend (UI) | Yes, directly (optional, per event) | One CSV of member-level events, for event 1, 6, 22, 23 or 24 |
| [`pension-scheme-event-reporting`](https://github.com/arturopala/pension-scheme-event-reporting/blob/add-service-docs/service.md) | Backend | No, supporting only | Receives the Upscan callback and keeps the parsing outcome. Gets the parsed events as draft answers |
| [`ras-frontend`](https://github.com/arturopala/ras-frontend/blob/add-service-docs/service.md) | Frontend (UI) | Yes, directly | One CSV of scheme members for a bulk residency-status lookup |
| [`ras-api`](https://github.com/arturopala/ras-api/blob/add-service-docs/service.md) | Backend / API | Yes, it processes the file | Downloads the member CSV, looks up each row and builds the results CSV |
| [`ras-stubs`](https://github.com/hmrc/ras-stubs) | Test stub | No | Stubs the residency-status lookup that bulk processing calls for each row |
| [`manage-pensions-frontend`](https://github.com/arturopala/manage-pensions-frontend/blob/add-service-docs/service.md) | Frontend (UI) | No | - |
| [`pension-administrator`](https://github.com/arturopala/pension-administrator/blob/add-service-docs/service.md) | Backend | No | - |
| [`pension-administrator-frontend`](https://github.com/arturopala/pension-administrator-frontend/blob/add-service-docs/service.md) | Frontend (UI) | No | - |
| [`pension-practitioner`](https://github.com/arturopala/pension-practitioner/blob/add-service-docs/service.md) | Backend | No | - |
| [`pension-practitioner-frontend`](https://github.com/arturopala/pension-practitioner-frontend/blob/add-service-docs/service.md) | Frontend (UI) | No | - |
| [`pensions-scheme`](https://github.com/arturopala/pensions-scheme/blob/add-service-docs/service.md) | Backend | No | - |
| [`pensions-scheme-frontend`](https://github.com/arturopala/pensions-scheme-frontend/blob/add-service-docs/service.md) | Frontend (UI) | No | - |
| [`inheritance-tax-on-pensions`](https://github.com/arturopala/inheritance-tax-on-pensions/blob/add-service-docs/service.md) | Backend | No | - |
| [`inheritance-tax-on-pensions-frontend`](https://github.com/arturopala/inheritance-tax-on-pensions-frontend/blob/add-service-docs/service.md) | Frontend (UI) | No | - |

All five upload journeys use the platform's **file upload (virus-scanning) service, Upscan**. The file goes straight from the browser to Upscan, which scans it, calls back and gives a temporary download URL. The service then downloads the scanned file and validates it itself. The callback goes to a different place in each service:

- Accounting for Tax: the frontend, which passes the status on to its backend
- Event Reporting: the backend
- Relief at Source: `ras-api`, which also processes the file
- The two Pension Scheme Return frontends: the frontend

Except for `ras-api`, no backend ever receives a raw file. The other backends only get the validated data as structured JSON.

---

## pension-scheme-return-frontend

Source: [pension-scheme-return-frontend/service.md](https://github.com/arturopala/pension-scheme-return-frontend/blob/add-service-docs/service.md)

**Purpose of the upload:** a quicker way to fill in the **Members** section of the standard PSR, as an alternative to adding members one by one.

**What is uploaded**

- A single CSV file, filled in from a template the service provides for download.
- One row per scheme member, up to **300 rows**:
  - first name and last name (required)
  - date of birth (required, `dd/mm/yyyy`, not in the future, not before 1900)
  - NINO, **or** a reason for not having one (exactly one of the two)

**Flow**

1. The user downloads the CSV template.
2. The user uploads the completed file through the virus-scanning upload service.
3. The frontend downloads the scanned file and checks it line by line.
4. The result is one of:
   - a success summary
   - an error summary with cell-level references (e.g. `C3`)
   - a "too many errors / too many rows / missing information" page
5. The members that pass validation become part of the session answers. From there they are saved to the backend as a draft ("compiled") return.

**Validation:** required names and date of birth, date format and range, NINO format, NINOs repeated within the file, NINO-or-reason (exactly one), and the 300-row limit.

**Cross-cutting**

- Audit events are raised when a member file is uploaded, downloaded and validated.
- Upload records are kept in the cache (Mongo) and expire after **10 minutes**.
- Upload results can be encrypted at rest (`mongodb.encryption.enabled`, off by default).

---

## pension-scheme-return (backend)

Source: [pension-scheme-return/service.md](https://github.com/arturopala/pension-scheme-return/blob/add-service-docs/service.md)

**No direct file upload.** The backend never sees a file. Members from the CSV upload reach it inside the standard return JSON that the frontend compiles and submits. The backend checks that payload against the ETMP JSON schema (v1.2.0 or v1.1.5), or against the relaxed "optional" schema for pre-populated returns. It is processed the same way whether the members were uploaded or typed in by hand.

---

## pension-scheme-return-sipp-frontend

Source: [pension-scheme-return-sipp-frontend/service.md](https://github.com/arturopala/pension-scheme-return-sipp-frontend/blob/add-service-docs/service.md)

**Purpose of the upload:** the main way to enter SIPP return data. The member-level asset transactions are supplied as **one CSV file per asset type**.

**What is uploaded**

CSV files of member asset transactions, one for each of the six asset types:

1. Interest in land or property (connected party)
2. Arm's-length land or property
3. Tangible moveable property
4. Outstanding loans
5. Unquoted shares
6. Assets other than land or property acquired from a connected party

Each row is one transaction for one member and holds:

- member identity: name, date of birth (also checked against the scheme wind-up date), NINO or a reason for no NINO
- transaction details for that asset type: dates, money amounts, percentages, yes/no answers, addresses and postcodes, countries, company numbers (CRN or a reason for none), and free text within length limits

**File rules**

- Must be `.csv`, at least 1 byte, and no bigger than the configured maximum (default **10 MB**).
- Row 1 is the header and row 2 is a helper row. Data starts at row 3.
- A template for each asset type can be downloaded (Excel).

**Flow**

1. For each asset type the user says whether any were held. A "No" is submitted upstream straight away as an empty declaration.
2. On "Yes", the user uploads the file through the virus-scanning upload service and then confirms the file name.
3. The file is **streamed and validated row by row** in the background, while a loading page polls for progress. The validation reuses the same rules as the forms on the screens. NINOs are upper-cased with whitespace removed, and country names are mapped to country codes.
4. If rows fail:
   - 25 errors or fewer (configurable): an error summary is shown
   - more than 25: a "too many errors" page is shown
   - in both cases the user can **download the original file with an extra error column**
5. If every row passes, the transactions are submitted to the SIPP backend for that asset type, with file-upload audit context. A request over **500 KB** is refused before it is sent, and the user sees a "files exceed limit" page.
6. An uploaded file can later be **removed**. This deletes that asset type's data upstream.
7. Submitted data for each asset type can be **downloaded as CSV**, for any form bundle number or tax-year-and-version pair.

**Storage and data protection**

- Upload metadata and validation state are kept per user, scheme and asset type in Mongo, and expire after 1 hour.
- Validated rows are kept for a short time in the **object store** for **1 day**. Access to the object store uses an internal-auth token.
- The journey store, upload metadata and stored rows are AES-GCM encrypted when `mongodb.encryption.enabled` is on.

**Auditing:** a file-upload audit event is raised for success, for validation errors, and for a size-limit breach.

---

## pension-scheme-return-sipp (backend)

Source: [pension-scheme-return-sipp/service.md](https://github.com/arturopala/pension-scheme-return-sipp/blob/add-service-docs/service.md)

**No direct file upload.** The backend receives the *results* of the frontend's CSV uploads, as JSON lists of transactions for one asset class at a time.

**How uploaded data is applied**

- Each call carries the **complete** list of transactions for one asset class, across all members. The backend fetches the current return from ETMP, merges the list in, and writes the whole return back as *compiled*.
- **The merge replaces; it does not append.** Members are matched exactly on first name + last name + date of birth + NINO:
  - A member who already has transactions for this asset class has them replaced.
  - A member who is in the return but missing from the upload loses their transactions for this asset class.
  - New members are added with status *New*.
  - A member left with no transactions in any asset class is soft-deleted (*Deleted*).
- An empty upload clears the asset class. The declaration "did any member hold X?" is set to Yes or No to match.
- "Delete all assets of one class" is how a removed file is handled on the backend.

**Limits and checks**

- Incoming JSON is checked for structure only.
- The outbound payload is checked against the API 1997 JSON schema and a **500 KB** size limit before it is sent to ETMP.

**Auditing:** uploads that exceed the size limit are audited as `PensionSchemeReturnFileUpload`. Every return write is audited as `PensionSchemeReturnPost`, with the full payload.

**Warning:** full return payloads, including member NINOs, names and dates of birth that came from uploaded files, are written to INFO logs.

---

## pension-scheme-accounting-for-tax-frontend

Source: [pension-scheme-accounting-for-tax-frontend/service.md](https://github.com/arturopala/pension-scheme-accounting-for-tax-frontend/blob/add-service-docs/service.md), with headers and limits taken from `conf/application.conf`.

**Purpose of the upload:** a quicker way to add member-level charges to a quarterly Accounting for Tax (AFT) return. For each charge the user chooses whether to add members by hand or upload a file. Uploading a file **overwrites all the data** already added for that charge in that quarter.

**What is uploaded**

One CSV file per charge, filled in from a downloadable template and instructions. Charges D and E come in *remedy* (McCloud / public service pensions remedy) and *non-remedy* variants. Each row is one member:

| Charge | Columns |
|---|---|
| E: annual allowance | First name, last name, NINO, tax year the charge relates to, charge amount (£), date notice to pay was received, payment type mandatory (YES/NO) |
| D: lifetime allowance | First name, last name, NINO, date of the benefit crystallisation event, tax due at 25% (£), tax due at 55% (£) |
| G: overseas transfer | First name, last name, NINO, date of birth, QROPS reference number, transfer date, amount transferred (£), tax due (£) |
| D and E, remedy variant | The non-remedy columns, plus: charge in addition to a previously reported charge (YES/NO), previously paid by another scheme (YES/NO), then up to 5 groups of PSTR, date reported and paid, and amount reported (£) |

**File rules**

- At least 1 byte and at most **2 MB**. Upscan checks the type and size.
- The header row must match the expected header exactly (case ignored). Otherwise the user sees a "header invalid or file is empty" page.

**Flow**

1. The user downloads the CSV template and instructions for the charge.
2. The user uploads the file through Upscan. Upscan calls back to this frontend (`/fileupload/upscan-callback`), and the frontend records the status in the AFT backend.
3. The frontend downloads the scanned file and checks every cell with the same rules as the on-screen forms. This runs in the background while a "processing" page polls for the outcome.
4. The result is one of:
   - 10 errors or fewer: errors listed by cell (e.g. `C3`)
   - more than 10: a summary of the errors
   - success: the file replaces the whole charge, and the return is compiled

**Validation:** names, NINO, dates and date ranges, tax year, amounts to 2 decimal places, QROPS reference, PSTR and YES/NO answers, all with the same form rules as manual entry.

**Auditing:** audit events are raised for an upload initiation failure, the upload result, the file download and the validation outcome.

---

## pension-scheme-accounting-for-tax (backend)

Source: [pension-scheme-accounting-for-tax](https://github.com/hmrc/pension-scheme-accounting-for-tax) code (`FileUploadCacheController`, `FileUploadOutcomeController` and their repositories). This repository has no `service.md`.

**No direct file upload.** The backend never sees the file. It supports the frontend's upload journey with two short-lived caches in Mongo:

- **Upload reference cache** (`/cache/fileUpload`, `/cache/fileUploadResult`):
  - Keeps the Upscan reference and status per upload ID: in progress, then ready (with download URL, file name, MIME type and size) or failed.
  - The status is encrypted with the upload reference.
  - Records expire after **7 days**.
  - The result-registration endpoint has no authentication. The frontend calls it when Upscan calls back.
- **Upload outcome cache** (`/file-upload-outcome`): keeps the result of parsing and validation per user so that the frontend can show it. Records expire after **15 minutes**.

Parsed charges reach the backend as ordinary journey answers. From there they are compiled into the AFT return and filed in the same way as charges entered by hand.

---

## pension-scheme-event-reporting-frontend

Source: [pension-scheme-event-reporting-frontend/service.md](https://github.com/arturopala/pension-scheme-event-reporting-frontend/blob/add-service-docs/service.md), with headers and limits taken from `conf/application.conf`.

**Purpose of the upload:** a quicker way to fill in the member-level events of the annual Event Report.

**What is uploaded**

One CSV file per event type, filled in from a downloadable template and instructions. Each row is one member, or for event 1 one member or employer:

| Event | Columns |
|---|---|
| 1: unauthorised payments | Member or employer. For a member: name, NINO, and whether there is a signed mandate, the payment is over 25% of the fund, and the scheme pays the surcharge. For an employer: company name, company number and address. For both: nature of the payment, with a detail column for each kind (benefit, court, early, error, loans, other, overpayment, refund, residential property address, tangible, transfer), then total value (£) and payment date. 26 columns. |
| 6: benefit crystallisation (lifetime allowance protection) | Name, NINO, type of protection, protection reference, total amount crystallised (£), date of crystallisation |
| 22: annual allowance exceeded | Name, NINO, tax year the allowance was exceeded, total pension input amounts (£) |
| 23: money purchase pension savings statement | Name, NINO, tax year of the statement, total money purchase pension input amounts (£) |
| 24: relevant benefit crystallisation event | Name, NINO, date, type and total (£) of the event, protections or enhancements relied on and their references, lump sum allowance questions (YES/NO), whether the excess was taxed at marginal rate, and the employer PAYE reference |

**File rules:** at least 1 byte and at most **4 MB** by default. The service shows clear messages when Upscan reports a file as too large, empty, the wrong format, quarantined, or failing for an unknown reason.

**Flow**

1. The user downloads the template and instructions for the event.
2. The user uploads the file through Upscan. Upscan calls back to the **event-reporting backend** (`/file-upload-response/save`).
3. After the user confirms the file, the frontend downloads and parses it in the background. It checks the header row against the template header and checks every row with the same rules as the manual journey.
4. A "processing" page polls for the outcome, which is one of:
   - success: the file's contents replace that event's answers and are compiled
   - 10 errors or fewer: errors listed by cell
   - more than 10: a summary of the kinds of error
   - "invalid header or empty file"
   - "problem with the service"

**Auditing:** audit events are raised for upload initiation, the upload outcome, the file download and the CSV validation results.

---

## pension-scheme-event-reporting (backend)

Source: [pension-scheme-event-reporting/service.md](https://github.com/arturopala/pension-scheme-event-reporting/blob/add-service-docs/service.md)

**No direct file upload.** The backend never downloads the file. It supports the frontend's upload journey:

- It **receives the Upscan callback** without authentication, and stores the notification by upload reference for **15 minutes**. The frontend polls it by reference.
- It stores the outcome of parsing and validating each user's uploaded file for **15 minutes**, so that the frontend can show the results.
- Upload notifications and parsing outcomes are stored **unencrypted**, unlike the answer caches.

Parsed events reach the backend as ordinary draft answers. They are then compiled and submitted to ETMP in the same way as events entered by hand. Inbound data is checked for structure only. Formats are enforced by the outbound JSON schemas and by ETMP.

---

## ras-frontend

Source: [ras-frontend/service.md](https://github.com/arturopala/ras-frontend/blob/add-service-docs/service.md)

**Purpose of the upload:** a **bulk lookup** of the Relief at Source residency status of many scheme members at once (Scotland, Wales, or rest of UK), as an alternative to looking them up one at a time.

**What is uploaded:** one CSV of members, up to **2 MB**. Each row has NINO, first name, last name and date of birth. Empty files are not allowed.

**Flow**

1. The landing page shows the state of any earlier upload: no file, in progress, results ready, processing failed, or timed out.
2. **One file at a time.** A new upload is blocked while an earlier file is still processing (within 24 hours of upload) or while its results are waiting to be downloaded.
3. The file goes straight to Upscan. After a successful upload the frontend asks `ras-api` to open a *file session* for the user. Upscan calls `ras-api` back, and `ras-api` processes the file.
4. Processing counts as **failed** if the file is not in a ready state. It counts as **timed out** if no results exist 24 hours after upload.
5. When results are ready, the user downloads a results CSV named after the original file. It is streamed from `ras-api`, and then both the results file and the file session are deleted. The results page shows an expiry time 3 days after the results were created.

**Storage:** the pending upload reference and the last upload error are kept in the per-session journey cache, which expires after 1 hour.

---

## ras-api

Source: [ras-api/service.md](https://github.com/arturopala/ras-api/blob/add-service-docs/service.md)

**The only backend that processes uploaded files itself.**

**How the file is processed**

- Upscan calls back (`/ras-api/file-processing/status`, with no authentication) when the file is ready or has failed. A failure is recorded against the user's file session.
- When the file is ready, it is downloaded and read line by line. Each row (NINO, first name, last name, date of birth) is validated with the same rules as the API, except that four date formats are accepted. Names and the NINO are upper-cased, and the NINO is padded to 9 characters.
- Each valid row is looked up in HMRC's residency-status system. The results CSV repeats each input row and adds one or two tax-year status columns, depending on the time of year.
- Instead of a status, a row can show a validation error (e.g. `nino-INVALID_FORMAT`) or a business failure (`cannot_provide_status`, `problem-getting-status`).
- When a feature toggle is on, lookups can be retried automatically with a delay. "Not matched", "deceased" and "do not reprocess" outcomes are never retried.

**Storage**

- **File sessions** (one per pension scheme organisation) hold the upload reference, its status, the results-file metadata and the upload time. They expire after **4 days**.
- **Results files** are stored in Mongo GridFS with a TTL. `results.expiry.time` is 3600 seconds (1 hour) in the repository's `application.conf`, but `ras-frontend` tells users results are kept for 3 days, so production must set it differently.
- Deleting a file also removes its chunks. A start-up job can clean up orphaned chunks.
- Nothing is encrypted at the application level.

**Auditing:** every bulk lookup is audited with the NINO, user ID, statuses and reason. File deletions are audited. Audit events contain NINOs, but logs refer to users by organisation ID only.

---

## ras-stubs

Source: [ras-stubs](https://github.com/hmrc/ras-stubs) code (`conf/app.routes`). This repository has no `service.md`.

**No file upload.** It is a test stub of the residency-status system of record. It provides `POST /individuals/residency-status/` and an audit endpoint, which `ras-api` calls for each row of a bulk file and for single lookups. It does not stub Upscan.

---

## Services without file upload

These services have no file upload journey and no Upscan integration. Nothing in their `service.md` refers to uploads, and their code has no references to Upscan or file upload.

| Service | What it does |
|---|---|
| [`manage-pensions-frontend`](https://github.com/arturopala/manage-pensions-frontend/blob/add-service-docs/service.md) | Signed-in dashboard where administrators and practitioners find their schemes and manage who can act on them |
| [`pension-administrator`](https://github.com/arturopala/pension-administrator/blob/add-service-docs/service.md) | Backend for registering as a pension scheme administrator, keeping details up to date, managing co-administrators and practitioners, and deregistering |
| [`pension-administrator-frontend`](https://github.com/arturopala/pension-administrator-frontend/blob/add-service-docs/service.md) | Web journeys for registering as a pension scheme administrator, keeping those details up to date and deregistering |
| [`pension-practitioner`](https://github.com/arturopala/pension-practitioner/blob/add-service-docs/service.md) | Backend for registering and subscribing as a pension scheme practitioner, and being authorised on or removed from schemes |
| [`pension-practitioner-frontend`](https://github.com/arturopala/pension-practitioner-frontend/blob/add-service-docs/service.md) | Web journey for registering as a practitioner, keeping contact details up to date and deregistering |
| [`pensions-scheme`](https://github.com/arturopala/pensions-scheme/blob/add-service-docs/service.md) | Backend that validates, submits and caches scheme registrations and variations |
| [`pensions-scheme-frontend`](https://github.com/arturopala/pensions-scheme-frontend/blob/add-service-docs/service.md) | Web journey for registering new schemes and changing existing schemes' details |
| [`inheritance-tax-on-pensions`](https://github.com/arturopala/inheritance-tax-on-pensions/blob/add-service-docs/service.md) | Backend for drafting, submitting and amending inheritance tax due on a deceased member's unused pension funds |
| [`inheritance-tax-on-pensions-frontend`](https://github.com/arturopala/inheritance-tax-on-pensions-frontend/blob/add-service-docs/service.md) | Web journey for reporting inheritance tax on pensions. All answers are entered on screen. |

---

## Comparison

| Aspect | Standard PSR | SIPP PSR | Accounting for Tax | Event Reporting | Relief at Source |
|---|---|---|---|---|---|
| Role of upload | Optional alternative to entering members by hand | Main way to enter asset data | Optional alternative, per charge | Optional alternative, per event | Bulk lookup (alternative to single lookups) |
| Number of files | 1 | Up to 6 (one per asset type) | 1 per charge (D, E, G) | 1 per event (1, 6, 22, 23, 24) | 1 at a time per organisation |
| Data content | Member identity only | Member identity + asset transaction details | Member identity + charge details (+ remedy details) | Member (or employer) identity + event details | Member identity only (NINO, name, date of birth) |
| Size or row limit | 300 members | 10 MB file, 500 KB payload | 2 MB | 4 MB | 2 MB |
| Upscan callback goes to | Frontend | Frontend | Frontend, which passes the status to the backend | Backend | Backend (`ras-api`) |
| Who parses the file | Frontend | Frontend (streamed, row by row) | Frontend (background) | Frontend (background) | Backend (`ras-api`) |
| Error feedback | Cell-level error summary | Error summary (≤25) or "too many errors", plus downloadable file with an error column | By cell (≤10) or summary of errors | By cell (≤10) or summary of kinds of error | Errors written per row in the results CSV |
| Effect of a successful upload | Members added to the session answers | Replaces that asset class upstream | Replaces the whole charge for the quarter | Replaces that event's answers | Produces a results CSV to download |
| Upload state kept for | 10 minutes (Mongo) | 1 hour (Mongo) + 1 day (object store) | 7 days (status), 15 minutes (outcome) | 15 minutes (status and outcome) | 4 days (file session), results until downloaded or expired |
| Download back | Template only | Template + submitted data as CSV + original file with errors | Template + instructions | Template + instructions | Results CSV |
