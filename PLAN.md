# Improvement Plan — Bulk Add Members Prototype

> **Source specs:** `UX Audit Admin Enterprise` (`PRDv1 (currently fixed)` tab) and `stg-sign.privyid.com` Persona 2.0 `design.md`.
> **Current state:** `bulk-add-members-prototype-v2.html` is a standalone client-side prototype aligned with Persona 2.0 tokens. It covers the core `[2.11]` CSV bulk-import flow (template download, dry-run validation preview, seat-quota preflight, partial-failure summary, batch/per-row role chips, and `[1.4]` Employee Number column).

---

## P0 — Compliance & Core Spec Gaps

1. **Add Affiliated Electronic Certificate TnC consent modal (`[2.1]` + `[2.11]`)**
   - Insert a blocking TnC acceptance modal between Step 2 (Preview & roles) and Step 3 (Result).
   - Display the verbatim Affiliated Electronic Certificate TnC text and require an explicit **Accept** action before submission.
   - Show imported members as `PENDING_CONSENT` (not immediately active) until bilateral Admin + Recipient consent is logged (`timestamp_utc`, `actor_privy_id`, `subject_privy_id`, `tnc_version`).
   - Add a **Decline** simulation path in the demo so reviewers can verify seat release and badge decrement.

2. **Inherit server-side Position default roles (`[2.6]`)**
   - Map each entry in `POSITION_MASTER` to a `defaultRoles` array instead of defaulting every row to `["User"]`.
   - Pre-populate inherited role chips in Step 2 preview and show an explicit override state (`Inherited` vs. `Overridden`) so admins only toggle exceptions.
   - Keep `User` locked as the base role and preserve batch toggle overrides.

---

## P1 — Bulk Import Usability (`[2.11]`)

3. **Allow inline fixes for invalid rows without re-uploading**
   - Make `Invalid PrivyID` and `Invalid position` cells editable inside Step 2 preview (text input or dropdown from `POSITION_MASTER`).
   - Re-validate the row immediately on change and move it into `Ready to add` once valid.
   - Add a "Download error rows (.csv)" button in Step 2 and Step 3 for batches with skipped rows.

4. **Expand template & lookup support**
   - Add optional `branch` and `role` columns to `bulk_add_members_template.csv` (matching Add Member fields).
   - Accept email identifiers alongside PrivyID in the lookup mock and show the resolved PrivyID + avatar consistently (`[2.4a]`).
   - Support `.xlsx` upload in production (or document `.csv`-only constraint if deferred for v1).

5. **Resolve seat-quota timing ambiguity (`OQ-03`)**
   - Confirm whether `PENDING_CONSENT` invites reserve seat quota on send or on recipient acceptance, then reflect the final rule in the Step 2 quota banner.

---

## P2 — Persona 2.0 & UX Polish (`design.md`)

6. **Load `Google Sans Flex` & align subtle component details**
   - Load `Google Sans Flex` when online (keeping current system fallback for offline viewing).
   - Add empty-state illustration placeholder (`200×200`) matching Persona 2.0 §6.6 on the Members table and filtered preview views.
   - Add keyboard support (`Escape` to close modals, focus trap inside `#bulkOverlay`).
   - Add subtle Privy watermark pattern in the burgundy hero (`design.md §5.1`).
   - Prototype a lightweight **Pending Invitations** tab (`[2.2]`) to connect bulk imports directly to `PENDING_CONSENT` tracking.

---

## Open Decisions Before Engineering Handoff

- **OQ-02:** Grandfather existing auto-accepted Beta employees vs. prompt TnC on next login.
- **OQ-03:** Deduct seat quota on invite send vs. recipient acceptance.
- **OQ-05:** Confirm whether `Position.default_roles` edits apply prospectively or retroactively.
