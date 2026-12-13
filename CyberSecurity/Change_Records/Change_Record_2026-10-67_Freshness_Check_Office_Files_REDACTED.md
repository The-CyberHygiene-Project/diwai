> **REDACTED PUBLIC COPY.** Identifiers (IPs, owner, organization, ISP, domain, contact, CAGE/DUNS) replaced with placeholders for public release. Authoritative unredacted copy held in the RS2 access-controlled store.

# CHANGE RECORD — DOCUMENT FRESHNESS CHECK EXTENDED TO OFFICE FILES
## [DOMAIN.ORG] SecureMac Reference System

| Field | Value |
|-------|-------|
| **Document ID** | **DIWAI-CR-2026-10-67** |
| **Date** | November 12, 2026 |
| **Status** | **IMPLEMENTED AND TESTED. Owner approval signature pending (§7).** |
| **System** | Mac host: `~/diwai/scripts/doc-freshness.py` |
| **Addresses** | **3.4.3** (change control), **3.8.4** (marking and controlled documents kept in the canonical store), **3.12.1** (a control checked, not assumed) |
| **Authority** | Owner decision 2026-11-12 ("extend") on the sample workflow for creating CUI documents in ONLYOFFICE and storing them in Nextcloud |
| **Related** | `DIWAI-CR-2026-10-10` and `-10-19` (ONLYOFFICE); POA&M-048 (the stale-copy incident the tool was built for); sample workflow `Sample_Workflow_CUI_Document_Creation_ONLYOFFICE_Nextcloud.md` |
| **Classification** | Controlled Unclassified Information (CUI) |

---

## 1. Reason

`doc-freshness.py` refuses to let a working copy be edited or published when Nextcloud (the canonical store) has moved on. It only looked at `.md` files. Documents written in ONLYOFFICE are `.docx`, `.xlsx` or `.pptx`, so they had no protection against the failure it was built for (a stale copy published over newer work, 2026-08-03).

## 2. What changed

One file, `scripts/doc-freshness.py`, 14 changed lines:

1. New list `DOC_EXTS = (".md", ".docx", ".xlsx", ".pptx")` and a helper `is_doc(name)`.
2. The canonical-store index and the work-folder scan now use `is_doc` instead of `endswith(".md")`.
3. `is_doc` rejects names starting with `~` or `.` (editor lock and temporary files such as `~$name.docx` and `.~lock.name.docx#`).

The comparison itself is unchanged: SHA-256 of the file against the stored baseline, with the same six outcomes (IN SYNC, LOCAL AHEAD, STALE, DIVERGED, UNKNOWN, LOCAL ONLY) and the same fail-closed behaviour if the canonical store cannot be read. The baseline file layout is unchanged.

**Not changed:** the canonical store, Nextcloud, ONLYOFFICE, the baseline contents, the publish and adopt logic, any other script.

## 3. Rollback

Copy `scripts/doc-freshness.py.bak-20261112-office` over `scripts/doc-freshness.py`. No data is changed by the script's new behaviour except new baseline entries for any Office file it is later run against, which are harmless to leave.

## 4. Known limits

1. **A hash proves "has Nextcloud moved", not "is the content right".** Unchanged from the markdown case.
2. **Office files are binary.** A conflict cannot be merged line by line; the only remedies are `adopt` (take Nextcloud's copy and redo the edit) or a deliberate `accept`.
3. **A file saved by ONLYOFFICE changes its bytes on every save**, even if the text is the same. A "LOCAL AHEAD" result can therefore appear without a visible edit. It is safe (it does not claim Nextcloud is behind).
4. **The tool matches by file name.** A renamed file (for example `-DRAFT` dropped on approval) is a new document to the tool until it is published once.
5. **Only the work folders already configured are scanned** (`assessment-2026-08` and its `evidence` folder). A new work folder for Office files must be added to `WORK_DIRS` (a small further change).
6. **No Nextcloud refresh is done by the script.** After `publish`, `occ groupfolders:scan 1` is still run separately.
7. **The tool does not check document marking** (banner, designation block); that remains manual.

## 5. Verification

| # | Check | Result |
|--:|:---|:---|
| 1 | Three new tests written first and run before the change | **Failed as expected** (Office files not tracked) |
| 2 | Same tests after the change (`.docx`, `.xlsx`, `.pptx` tracked and matched to their Nextcloud copy; lock and temp files ignored; hash equality for binary content) | **Pass** |
| 3 | Whole test folder `~/diwai/tests` | **12 passed** |
| 4 | `doc-freshness.py status` on the real folders | **185 tracked, 0 unsafe to edit** (same result as markdown-only run; no Office file exists in the work folders yet) |
| 5 | A live `check` / `publish` of a real Office document against Nextcloud | **Not done** (no controlled Office document exists yet) |

Test file: `~/diwai/tests/test_doc_freshness_office.py`. Script SHA-256 after the change: `1706297ea9df4417...` (first 16 characters).

## 6. Related findings from the same session (not changed here)

- The Nextcloud auto-tagging app is **disabled**, so a new `CUI_` file receives no CUI tag automatically and the public-link block (which keys on the tag) does not apply to it until it is tagged. Choice of method (re-enable after a Chrome test, or a scheduled tagging script) is open with the owner and needs its own record.
- Collabora's behaviour when editing a `.docx` in the browser is untested; the Text app is proven to damage controlled `.md` files (2026-10-23).

## 7. Approval

| | |
|:---|:---|
| **Prepared by** | Claude (AI assistant), for the system owner |
| **Approved** | *Pending — [SYSTEM-OWNER], System Owner / ISSO* |
| **Date** | |

---

**Distribution:** Limited to authorized personnel
