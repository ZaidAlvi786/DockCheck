# DockCheck

DockCheck verifies supplier invoices against purchase orders and confirmed goods receipts.

## Run the local API

From the project root with Python 3.11 or later:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r api/requirements.txt
.\.venv\Scripts\python.exe -m uvicorn api.main:app --reload
```

- `GET /health` checks API liveness.
- `GET /api/v1/documents/upload-limits` returns the launch defaults for file size, PDF pages, and file types.
- `/docs` exposes the OpenAPI documentation.
- `/review/` opens the reviewer workspace.

## Reviewer workflow

Apply the Supabase migrations and configure a development Supabase project before opening the workspace. Sign in using an existing Supabase email and password account. The browser keeps the access token in memory for the current page.

1. Create or select a workspace. As an owner or admin, upload an invoice, purchase order, and goods receipt.
2. Run `python -m api.extraction_worker` once per queued upload during local development. Refresh the document list to check progress.
3. Open each processed document, review the original and extracted fields, correct any errors, and confirm the extraction.
4. Link the invoice and goods receipt to the purchase order. Create or select a supplier and assign it to the invoice.
5. Run verification. Review any required quantity history and confirmed returns, then rerun. Open the saved verification and record a reason and evidence reference for an exception decision.

## Pilot verification

With the API on port 8000 and a disposable local Supabase stack configured, run `python -m supabase.tests.reviewer_workflow`. It creates synthetic test users and a workspace, then checks upload, extraction correction, linking, verification, exception resolution, tenant isolation, viewer restrictions, and competing quantity reservations. Run `python -m unittest supabase.tests.test_resend_adapter` for the Resend attachment download regression.

Run `python -m unittest supabase.tests.test_document_regression` for generated digital and raster samples. Set `DOCKCHECK_TESSERACT_PATH` to enable the real OCR test for the image-only PDF and JPEG. See the [pilot release runbook](pilot-readiness.md) for hosting, monitoring, retention, and release checks.

The upload policy endpoint currently exposes global defaults. Tenant-specific overrides and server-side file validation belong to the upload implementation.

See [architecture decisions](dockcheck-architecture-decisions.md) for implementation rules and acceptance cases.

## Email intake

For direct Resend intake, set `DOCKCHECK_EMAIL_INBOX_DOMAIN` to the assigned `resend.app` receiving domain, `DOCKCHECK_EMAIL_PROVIDER_ACCOUNT` to a stable identifier for the account, and set `DOCKCHECK_RESEND_API_KEY` and `DOCKCHECK_RESEND_WEBHOOK_SECRET` privately. Register an `email.received` webhook at the public HTTPS URL for `/api/v1/webhooks/email/resend`. Create the workspace inbox in DockCheck and send mail to its generated address at the assigned domain.

Set `DOCKCHECK_EMAIL_INBOX_DOMAIN`, `DOCKCHECK_EMAIL_PROVIDER_ACCOUNT`, and a dedicated `DOCKCHECK_EMAIL_WEBHOOK_SECRET` of at least 32 characters. Owners and admins can create an inbox from **Documents → Email intake**. Workspace members can copy its address and view the latest 25 email events.

Configure your inbound provider or trusted adapter to receive mail for the inbox domain. The adapter verifies the provider's delivery and sends JSON to `POST /api/v1/webhooks/email/inbound` with `event_id`, `sender`, `recipient`, and `attachments`. Each attachment contains `filename`, `media_type`, and base64 `content`. Preserve the same event ID across retries. Send the current Unix timestamp in `X-DockCheck-Timestamp` and lowercase hex HMAC-SHA256 in `X-DockCheck-Signature`. Sign the timestamp, a literal period, and the exact request bytes with the shared secret. DockCheck accepts delivery timestamps within five minutes and limits requests to 40 MB.

Schedule `python -m api.email_intake_worker` to transfer one queued attachment into private document storage per invocation. The normal extraction worker then processes the document. Each file uses the existing 25 MB and 30-page limits. The inbox activity shows accepted email events and their queued, imported, and rejected attachment counts.

## Supabase foundation

Apply the SQL in `supabase/migrations` to a Supabase development database. With a signed-in Supabase user, call `create_organization` with `organization_name`. The database creates the organization and assigns the caller the owner role in one transaction. Authenticated queries can see only organizations the caller belongs to and the membership rosters of those organizations.

On a disposable development database with the migration applied, run `supabase/tests/organizations.sql` as the database owner. The script checks organization creation, cross-tenant isolation, and rejected direct and anonymous writes, then rolls back its fixtures.

Copy `.env.example` to `.env` at the project root and fill in the values from your Supabase development project. FastAPI and the worker commands load this file. Existing process environment variables take precedence. `.env` is ignored by Git.

The API verifies bearer tokens with Supabase Auth and queries membership using the same token under RLS. Call `GET /api/v1/organizations/{organization_id}/membership` to retrieve the caller’s current role. Missing or rejected tokens return 401, inaccessible organizations return 404, and an unavailable upstream returns 503.

Call `GET /api/v1/organizations` to populate a workspace switcher. It returns only organizations where the signed-in user is a member, with their role in each. The list accepts `limit` and `offset`. Use the selected organization ID in subsequent paths. `GET /api/v1/organizations/{organization_id}` returns the selected workspace and current role.

Call `POST /api/v1/organizations` with `name`, `default_currency` (for example `USD`), `country_code` (for example `US`), and `timezone` (for example `America/New_York`). Currency and country codes are normalized to uppercase. The database validates the time zone and creates the workspace and owner membership atomically. The response returns HTTP 201 with the same fields used by the list and detail endpoints. Workspaces created through the earlier name-only function can have null settings.

Members can GET `/api/v1/organizations/{organization_id}/members` with optional `limit` and `offset`. Owners can PATCH `/{user_id}` with a new `role` or DELETE that member. Admins can perform those operations for non-owners and cannot grant ownership. Demoting or removing the last owner returns 409.

Owners and admins can POST `email` and `role` (`admin`, `reviewer`, or `viewer`) to `/api/v1/organizations/{organization_id}/invitations`. Share the returned code directly with the intended recipient. It expires after seven days. Issuing a new invitation for the same address replaces its pending code. The recipient signs in with that verified address and POSTs the `code` to `/api/v1/workspace-invitations/accept` to join. Repeating acceptance returns the existing membership while it is active. Codes are stored as hashes.

Owners and admins can GET the invitations path with `limit` and `offset` to list active pending invitations. The list includes invitation IDs and expiry dates. Only creation returns the code. DELETE `/api/v1/organizations/{organization_id}/invitations/{invitation_id}` revokes an unused invitation and returns 204. Once accepted, access is managed through the member roster.

Owners and admins can PUT `/api/v1/organizations/{organization_id}/settings` with `name`, `default_currency`, `country_code`, and `timezone`. The endpoint replaces all four settings and returns the updated workspace. Matching continues to use the currency on the confirmed invoice.

Members can GET `/api/v1/organizations/{organization_id}/dashboard/summary` for organization-wide counts. Document counts include verified uploads. Verification and exception counts use the latest saved run per invoice and exclude superseded invoices. Open exceptions include findings under investigation and exclude findings with a recorded decision. The estimate sums absolute unit-price differences outside tolerance multiplied by confirmed invoice-line quantities, separately by currency. It reflects recorded discrepancies and does not measure savings or payment approval.

Owners and admins can call `POST /api/v1/organizations/{organization_id}/documents/upload-url` with `filename`, `media_type`, and `size_bytes`. The response contains a signed Supabase URL for the private `documents` bucket. PUT the file to that URL with the file's Content-Type. Store the signed URL only as long as needed to upload.

After uploading, call `POST /api/v1/organizations/{organization_id}/documents/{document_id}/complete-upload` using the same user's bearer token. Set `SUPABASE_SECRET_KEY` on the FastAPI server only so it can read the private object and record the byte-level validation result. Completion verifies the reserved byte count and file format, checks the 30-page PDF limit, and records the SHA-256 digest. Repeated completion returns the existing result.

Organization members can call `GET /api/v1/organizations/{organization_id}/documents/{document_id}/preview-url` after the upload is verified. The response includes the document's media type and a signed URL to the private original that expires after 60 seconds. The API rechecks membership on each request and returns the URL with `Cache-Control: no-store`. The existing server-side storage key signs the URL.

Organization members can list verified uploads at `GET /api/v1/organizations/{organization_id}/documents` and retrieve one at the same path with `/{document_id}` appended. The list is newest first and accepts `document_type`, `supplier_id`, `processing_status`, `date_from`, `date_to`, `page`, and `limit`. Dates are inclusive UTC upload verification dates. Type and invoice supplier appear only when tied to the current confirmed extraction. Pagination starts at page 1 with 25 results by default and a maximum of 100.

Use `search` to match any part of a filename or a confirmed document number regardless of case. Search also checks recorded PO references and the original invoice number on credit notes. Reference matches use the current confirmed extraction. Punctuation is treated literally, and search combines with the other filters before pagination.

Unverified reservations expire after 15 minutes. Supabase controls the signed URL's lifetime separately. Schedule `python -m api.cleanup_uploads` using the server's Supabase configuration to remove up to 100 expired, unverified uploads per run after a 24-hour grace period. Cleanup deletes the stored object through Supabase Storage before deleting its reservation.

Successful verification writes one extraction job to `document_processing_jobs` in the same transaction. Existing verified uploads are backfilled. Run `python -m api.extraction_worker` with the server's Supabase configuration to claim and process one job. The worker verifies the stored digest and stores page-level PDF text. Storage failures retry up to three total attempts.

To enable local OCR, install Tesseract and its English language data on the worker host and set `DOCKCHECK_TESSERACT_PATH` to the executable path. Images and textless PDF pages go through OCR. Pages that still lack text remain marked `needs_ocr`. A service-role caller can use `requeue_document_ocr` with the organization ID and document ID to retry a job in that state after enabling OCR.

Owners and admins can POST a UUID `request_id` to `/api/v1/organizations/{organization_id}/documents/{document_id}/reprocess` to retry a verified upload in `failed` or `needs_ocr`. The API returns 202 with a receipt that records who requested the retry, when, and the prior status. Reuse the same request ID after a timeout to retrieve the original receipt. A new request for an already queued, running, or successful job returns 409. Poll the document detail endpoint for current status.

New worker results include a versioned `structured_header` with labeled field candidates and page-level source evidence. The first parser handles explicit labels, ISO dates, and unambiguous numeric amounts. Missing or conflicting values remain null, and every header requires review before matching.

The versioned `structured_line_items` result detects explicit table headers and reads pipe-, tab-, or space-aligned columns for SKU, description, quantity, unit, unit price, and line total. Each item includes its source page and line. Ambiguous rows inside recognized tables are reported for review. Multi-line and irregular tables are still pending.

Read extraction with `GET /api/v1/organizations/{organization_id}/documents/{document_id}/extraction`. It returns the original evidence and ordered correction history. After extraction succeeds, owners, admins, and reviewers can PATCH the same URL with `expected_version`, `field_path` (such as `header.invoice_number` or `items.0.quantity`), `value` (or null to clear it), and `reason`. A stale version returns 409. Corrections append audit entries and preserve the worker's original result.

Owners, admins, and reviewers can POST to the extraction URL with `/confirm` appended and a body such as `{"expected_version": 0}`. Confirmation requires completed extraction and a recognized document type and reference. It freezes the corrected values with the reviewer and timestamp. Repeating confirmation for the current version returns the original confirmation. A later correction makes it stale, as reported by the extraction GET response. Matching still needs to validate that the confirmed data contains the fields required for its rules.

Use `POST /api/v1/organizations/{organization_id}/documents/{document_id}/relationships` to link a confirmed invoice or goods receipt to a purchase order, or a confirmed credit note to an invoice. Supply `source_version`, `target_document_id`, `target_version`, and `relationship` (`invoice_purchase_order`, `receipt_purchase_order`, or `credit_invoice`). Owners, admins, and reviewers can write links. All members can GET the same URL to list inbound and outbound links, including whether each link is stale.

Many invoices and receipts can link to the same PO. Each source has one target per relationship type. Posting the same link is safe to retry. After corrections, confirm the new extraction and POST the same relationship with its current versions.

Owners, admins, and reviewers can PUT the relationships path to replace a link with a different target. Send the same fields as for POST plus `previous_target_document_id`, `expected_linked_at` from the current link, and a `reason`. A stale link or an active quantity reservation that could be affected returns 409. Members can GET `/api/v1/organizations/{organization_id}/documents/{document_id}/relationship-history` for the source document's replacement history.

Members can GET `/api/v1/organizations/{organization_id}/documents/{document_id}/relationship-suggestions` for a confirmed invoice or goods receipt. The endpoint matches the confirmed PO reference against current confirmed purchase orders in the same organization. Matching ignores case and surrounding spaces. It returns the total candidate count and any previously linked target so the reviewer can choose explicitly. A missing PO reference produces an empty candidate list.

The same endpoint suggests invoice links for confirmed credit notes using their confirmed invoice number. Superseded invoices are excluded. If multiple invoices share the reference, the reviewer sees the candidate count and chooses which link to save.

For credit notes, extraction prioritizes explicitly labeled original, related, or credited invoice references. Conflicting explicit references go to review. The credit note number remains the document identifier.

The pure-Python three-way evaluator in `api/matching.py` compares confirmed lines by exact SKU and normalized unit. It checks cumulative invoice quantities against confirmed receipt quantities and prior allocations, groups repeated invoice lines by PO item, and uses decimal unit-price comparisons in the original currency. It returns evidence references and review reasons. Its caller must supply cutoff-filtered receipts net of confirmed returns, plus complete prior allocation facts. It does not write allocations or make payment decisions.

Owners, admins, and reviewers can POST to `/api/v1/organizations/{organization_id}/invoices/{invoice_id}/matching-runs`. This loads current confirmed linked evidence, evaluates it without allocating stock, and saves the result, price tolerance, and input revision identifiers. Stale evidence returns 409. Runs return `needs_review` when complete quantity evidence is unavailable.

Members can GET `/api/v1/organizations/{organization_id}/matching-price-tolerance` to read the effective settings. Owners and admins can PUT `absolute_amount` and `percent_amount` or DELETE the setting to restore fallback behavior. Supply `supplier_id` as a query parameter to manage an override. Supplier settings take precedence over organization settings, which default to zero. The absolute amount is interpreted in the invoice currency, and matching uses the greater of the absolute and percentage allowances. A settings change applies to new runs. Saved runs retain the settings used to produce their result.

The confirmed invoice date is the inclusive receipt cutoff. Runs save the cutoff and record why each later, undated, or invalidly dated receipt was excluded. New extractions recognize explicitly labeled receipt dates. Older extraction snapshots that lack the receipt date field are treated as undated.

New runs compare confirmed tax and freight amounts when the invoice covers the full purchase order and both documents use the same currency. A difference at the invoice currency precision creates an exception. A charge present on only one document, or charges that cannot be compared because of scope or currency, require review. Charges absent from both documents are recorded as undocumented. CSV and PDF exports include the saved comparisons.

When a subtotal or line total is recorded, verification checks invoice line totals against quantity times unit price and the invoice subtotal against the sum of recorded line totals. Differences and incomplete evidence create review findings. When neither a subtotal nor any line totals are recorded, the subtotal check is marked undocumented. CSV and PDF include the saved arithmetic evidence.

Grand-total reconciliation subtracts the recorded discount and adds recorded freight and tax to the subtotal. It accepts discounts recorded as a positive deduction or a negative amount. The run records the inputs and any undocumented components. If the total differs and a component is undocumented, the finding asks for more evidence. A difference with all components recorded creates a mismatch. CSV and PDF show the calculation and its inputs.

Organization members can GET `/api/v1/organizations/{organization_id}/matching-runs/{run_id}` for a saved verification and `/api/v1/organizations/{organization_id}/invoices/{invoice_id}/matching-history` for the newest-first history. History accepts `limit` (25 by default, up to 100) and `offset` (0 by default). Both endpoints return the original result, policy, and input revisions alongside a live `stale` flag that checks linked revisions, prior allocations, quantity-history sign-off, and duplicate evidence.

Owners, admins, and reviewers can POST to `/api/v1/organizations/{organization_id}/matching-runs/{run_id}/rerun` with an empty body. The saved run identifies the invoice. The server evaluates current evidence and returns the new run with HTTP 201. Previous runs remain available in invoice history. A missing or inaccessible run returns 404. If current links are missing or evidence changes before the result is recorded, the endpoint returns 409.

Organization members can download a report by posting `matching_run_id` and `format: "CSV"` or `format: "PDF"` to `/api/v1/organizations/{organization_id}/reports/verification`. The API returns the selected format directly as an attachment. Both formats include confirmed document references, line findings and comparisons, and reviewer actions for that run. CSV also includes the full saved policy and result as JSON. The verification status reflects the saved result. Use CSV for native text in scripts that the built-in PDF font cannot display.

Owners, admins, and reviewers can POST to `/api/v1/organizations/{organization_id}/matching-runs/{run_id}/supplier-query-draft` to get a plain-text subject and body for editing. The draft uses confirmed invoice and PO references from the selected run and includes unresolved quantity shortfalls and unit-price discrepancies. Missing references or no qualifying findings return 409. The reviewer sends the message manually.

Owners and admins can POST `name` and `reference` to `/api/v1/organizations/{organization_id}/suppliers`. Org members can GET the same URL with optional `limit` and `offset`. Supplier references are unique within an organization, ignoring case.

The supplier directory accepts `search` for case-insensitive substring matching on name or reference. Search treats punctuation literally. Use `page` starting at 1 or the existing `offset` parameter. Results are ordered by supplier reference and ID.

The directory shows active suppliers by default. Use `status=archived` or `status=all` to include archived records. Owners and admins can DELETE `/api/v1/organizations/{organization_id}/suppliers/{supplier_id}` to archive a supplier, or POST to the same path with `/restore` appended to restore it. Both operations can be retried. Archived suppliers remain linked to existing invoice revisions and are unavailable for new assignments.

Supplier creation also accepts optional `email`, `country_code`, and `default_currency`. Members can GET `/api/v1/organizations/{organization_id}/suppliers/{supplier_id}` for the profile. Owners and admins can PATCH the same path with just the fields to change. Set an optional field to null to clear it. The supplier ID and existing invoice links are preserved.

Owners, admins, and reviewers can PUT `expected_version` and `supplier_id` to `/api/v1/organizations/{organization_id}/invoices/{invoice_id}/supplier`. The assignment is tied to that confirmed extraction revision. Repeating the same assignment returns the existing record. A different supplier for the same revision returns 409.

Members can GET the same invoice supplier path to read the latest confirmed invoice revision or pass `version` to read a specific revision. The result shows whether the revision is still current. An unassigned revision returns null supplier and assignment fields. Existing assignments still identify archived suppliers.

Matching checks exact invoice references against canonical supplier IDs and flags active confirmed invoices with the same verified SHA-256 digest, even when their assigned suppliers or invoice references differ. An invoice without a supplier assignment requires review. An invoice with the same reference and an unassigned historical revision is treated as a conservative duplicate candidate. Candidate IDs are retained with the run, and a fresh check is required before writing allocations.

Organization members can GET `/api/v1/organizations/{organization_id}/documents/{document_id}/exact-copies` to list other verified uploads with the same digest in that organization. Results are newest first and accept `limit` and `offset`. Each upload keeps its own document record.

Owners, admins, and reviewers can POST to `/api/v1/organizations/{organization_id}/invoices/{invoice_id}/supersede` with `original_version`, `replacement_invoice_id`, `replacement_version`, and a `reason`. The two current confirmed invoices must have the same canonical supplier and normalized reference. The transaction records the replacement, releases and archives any original quantity allocations, and leaves the original document and matching history available for audit. Superseded invoices are excluded from active duplicate candidates and cannot allocate quantity. Run matching again on the replacement with its own confirmed evidence before reserving stock.

The allocation migration adds a service-only `allocate_matching_run` function and a ledger keyed by organization, invoice, SKU, and unit. Allocation requires a current matched run with complete quantity history. The transaction locks the purchase order, checks current linked revisions and capacity already allocated to other invoices, and prevents double allocation on retry. A different run cannot silently replace an existing invoice allocation.

Owners, admins, and reviewers can POST to `/api/v1/organizations/{organization_id}/matching-runs/{run_id}/reserve` to reserve quantity for an eligible saved run. The transaction writes the allocations and a single audit event with the actor and timestamp. A retry returns the same event while the run remains eligible. Ineligible runs, stale inputs, and insufficient available quantity return 409. Reservation does not approve payment.

Matching runs automatically record run-level and line-level findings as exceptions. Members can GET `/api/v1/organizations/{organization_id}/matching-runs/{run_id}/exceptions` to read evidence and any recorded resolution. Owners, admins, and reviewers can POST `reason` and `evidence_reference` to `/api/v1/organizations/{organization_id}/exceptions/{exception_id}/resolve`. Resolution preserves the original evidence and records the reviewer and timestamp. An identical retry returns the existing resolution. Changed evidence or a conflicting resolution returns 409. Resolution does not clear a payment hold or reserve stock.

Members can GET `/api/v1/organizations/{organization_id}/exceptions` for a newest-first queue across saved runs, or append `/{exception_id}` for one finding. The queue accepts `status` (`open`, `investigating`, `resolved`, `accepted_with_reason`, or `ignored`), `severity` (`high` or `medium`), `category`, `supplier_id`, `invoice_id`, `limit`, and `offset`. Severity and category are derived from the issue code. The supplier is looked up against the invoice revision used by the run. Historic findings stay visible in the queue.

The exception decision endpoint also accepts `outcome: "accepted_with_reason"` and `outcome: "ignored"`. Every outcome requires a reason and evidence reference. Omitting `outcome` records `resolved`. Each outcome has its own queue status and report label. Recording a decision leaves the matching result, quantity reservations, and payment hold unchanged.

Owners, admins, and reviewers can POST a `note` to `/api/v1/organizations/{organization_id}/exceptions/{exception_id}/investigate`. The queue and detail include the reviewer, timestamp, and note. Repeating the same note as the same reviewer returns the original investigation. Resolving the finding changes its status to `resolved` and preserves the investigation. Starting an investigation has no effect on stock reservations or payment holds.

Members can GET `/api/v1/organizations/{organization_id}/invoices/{invoice_id}/payment-hold` for the current hold status and latest release record. Owners, admins, and reviewers can POST `matching_run_id`, `reason`, and `evidence_reference` to the same path with `/release` appended. The run must be matched, have current evidence and duplicate clearance, and retain its active quantity reservation. An identical retry on an eligible run returns the existing record. If the evidence changes or the reservation is removed, status returns to `on_hold` and the release record remains available for audit. Payment approval takes place outside DockCheck.

Matching reads recorded allocations from other invoices for the linked PO, shows recorded quantities on matched PO lines, and saves the ledger entries used with the run. If the ledger changes before the run commits, the API returns 409 and rolls back the run. Recorded quantities alone do not establish that receipt or return history is complete. The evaluator uses a current reviewer sign-off to establish quantity-history completeness.

Owners, admins, and reviewers can record quantity-history sign-off with `POST /api/v1/organizations/{organization_id}/invoices/{invoice_id}/quantity-history`. Send `input_revisions` from the matching run, an `evidence_note`, and `returns` through the invoice date. Each return needs a reference, SKU, unit, and positive decimal quantity. Use an empty array when the reviewer confirms there were no returns. The sign-off is bound to the current document revisions and confirmed invoice date. Matching nets the signed-off returns from eligible receipts by SKU and unit. Undated receipts or unreconciled returns keep a run in review. The database checks that the attestation is still current when saving a run and when inserting allocations. Allocation remains a service-side operation.

