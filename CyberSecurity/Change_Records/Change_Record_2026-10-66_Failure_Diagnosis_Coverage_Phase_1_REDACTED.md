> **REDACTED PUBLIC COPY.** Identifiers (IPs, owner, organization, ISP, domain, contact, CAGE/DUNS) replaced with placeholders for public release. Authoritative unredacted copy held in the RS2 access-controlled store.

# CHANGE RECORD — FAILURE DIAGNOSIS COVERAGE, PHASE 1 (COMMAND CATALOG, FACT GATHERING, DRAFT CARDS)
## [DOMAIN.ORG] SecureMac Reference System

| Field | Value |
|-------|-------|
| **Document ID** | **DIWAI-CR-2026-10-66** |
| **Date** | November 4, 2026 |
| **Status** | **BUILT AND TESTED ON A LOCAL BRANCH; NOT MERGED, NOT APPROVED, NOT ACTIVE. Owner approval pending (§7).** |
| **System** | Mac host: `~/diwai-rag` (`diwai-diagnose`), branch `diagnosis-coverage` in the worktree `~/diwai-rag-wt-coverage` |
| **Addresses** | **3.14.6** (monitoring only helps if failures are acted on); **3.3.1** and **3.3.4** (audit-record failures reach a person); **3.4.3** (change control); supports **3.12.1** (controls checked on a schedule) |
| **Authority** | Owner direction 2026-11-04: move from seeing a failure to gathering facts, diagnosing and repairing, with the local AI as the line of defence and a human approving anything that could damage the system or irreversibly change a file |
| **Related** | `DIWAI-CR-2026-10-65` (Alerts page); `DIWAI-CR-2026-10-09` (diagnosis loop v1); `DIWAI-CR-2026-10-07` (repair library); spec and plan in `~/diwai/drafts/2026-11-04-failure-diagnosis-coverage-{design,plan}.md` |
| **Classification** | Controlled Unclassified Information (CUI) |

---

## 1. Reason

The Alerts page (`DIWAI-CR-2026-10-65`) shows which control-health checks fail. Nothing then helped the owner find out why. Of the monitor's 20 check ids, only 4 led to a runbook card, there was no step that gathered facts about a failing check, and the local AI could only explain what it was given. The owner asked for the next steps (gather, diagnose, fix) to be built so the local AI can do them from a terminal if the network is impaired, with approval gates by risk.

## 2. What changed (all on the branch; nothing installed or merged)

Eleven commits `39877fd..HEAD` (the last is the backup-disk check fix, item 8), about 1,700 lines.

1. **Command catalog** (`diagnose/catalog.py`, `catalog.toml`): the only commands the AI may ever ask for. Each entry has a fixed program (absolute path), parameters limited to a list of choices or a checked pattern, a host (Mac or the virtual server), a time and size limit, and a risk tier.
   - **Tier 1:** read-only, runs on its own up to a step limit. **Tier 2:** safe tests that touch something; the owner approves every run. **Tier 3:** anything that could damage the system or irreversibly change a file, and every fix; the owner approves every run with a YubiKey (through `diwai-repair`).
   - The tier comes from the catalog, never from the model. An entry with no or an unknown tier is tier 3. A command not in the catalog cannot run.
   - **Only tier 1 is built.** Ten entries: service state and status, scheduled jobs, clock tracking, disk space, SELinux mode, FIPS flag, the monitor report's age, one Mac service state, and the Mac audit-warning file ages. Each was run once by hand, read-only, on its host before it was kept; one service label that did not answer on the Mac was removed.
   - **Approval:** the owner's approval is the SHA-256 of `catalog.toml` in `catalog.approved.sha256`, written only by the owner's command `python -m diagnose.catalog approve`. Any edit to the catalog makes nothing run until it is approved again. **The approval file does not exist yet, so nothing runs.**
2. **Runner** (`diagnose/runner.py`): runs tier 1 only, with no shell. A virtual-server command goes as one `ssh` argument with every token quoted, over the owner's existing session, never with `sudo`. Output is cleaned of control characters and cut to its limit; a hang, a non-zero exit or undecodable output is reported, not raised.
3. **Gather step** (`diagnose/gather.py`, `gather_map.toml`): for each failing check, runs its tier 1 entries and keeps the results as facts. A check with no entries says so ("no gather commands are defined for this check yet"). A command is skipped if its own time limit would pass the 120 s budget. Facts are shown to the person, recorded in the case file (`case.json`), and given to the model as data inside the existing marked block (the model's rule now names "facts").
4. **Optional model-chosen commands** (`diagnose/investigate.py`, flag `--investigate`, **off by default**): the model may ask for one tier 1 entry per turn, three at most, within 180 s per finding. It sees only tier 1 entries. A repeat, a command not in the catalog, a bad parameter or a malformed reply is refused and does not run. It is not used for a "monitor report stale/unreadable" finding. Each request, the model's stated reason and the result are recorded.
5. **Mapping proposal** (`diagnose/findings_map.proposed.toml`): every monitor check id mapped to a card code. **Not active**; the active `findings_map.toml` is unchanged.
6. **14 draft cards** (`runbooks-draft/`): plain-words cards for the unmapped checks, `default_repair: none`, not in `runbooks/`, so the approved set is unchanged. They were written from the check names only (the monitor's own program is administrator-readable only and was not read).
7. **Tests:** 165 in `tests/diagnosis` (90 new), including a read-only audit of every tier 1 entry and end-to-end tests on a copy of the monitor report with planted failures.
8. **Backup-disk check fixed (`diagnose/mac_checks.py`, `tm_volume`):** the first live run reported the Mac backup disk as "not mounted" although it was mounted and backing up. The check tested for the exact folder `/Volumes/SecureMac`, while macOS mounts the replacement drive as `/Volumes/SecureMac 1` (the open item in `DIWAI-CR-2026-10-14` §5.2). It now reads the system's list of mounted volumes and accepts `SecureMac` with or without a number after it; `SecureMacX` or a differently named volume does not count. It matches by mount name, not by the drive's identifier, because the identifier changes whenever the drive is replaced. Tested with the three name forms and two negative cases; the live check now reports ok. **`mount-tm-drive.sh` was examined and not changed:** it tests the system's mount list with the text ` /Volumes/SecureMac ` (with a trailing space), which also matches ` /Volumes/SecureMac 1 (`, so it correctly reports "already mounted" for the numbered name (checked against the live mount list). It has not run since the drive was replaced (its log's last entries are from 2026-10-03, for the previous drive), so this is reasoned from the live mount list and not yet seen at a login. It works by the trailing space rather than by design; a change to this root-owned script was not justified.\n9. **Not changed:** the monitor, the virtual server, Wazuh, `diwai-repair` and its approved repairs, the approved runbook cards, the active mapping, the model setting (`devstral-small-2-2512`).

## 3. What it does when something fails

For each failing check the tool writes a case file with the report, the findings or gaps, the gathered facts, and (with the flag) every command the model asked for and why. A failing check with no card is a **gap** and is listed with its facts. Nothing is repaired and no repair is offered beyond the two already-approved ones.

## 4. Rollback

Nothing is merged or installed. To discard: `git worktree remove ~/diwai-rag-wt-coverage` and delete the branch. If later merged, revert the merge; delete `diagnose/catalog.approved.sha256` to stop all gathering at once.

## 5. Known limits and observations

1. **The model has not been scored on this job.** The notes disagree about the earlier diagnosis score (the facts file shows a 70/70 run; my notes record it as withdrawn and 12/15). Phase 2 re-measures it before any model choice. Until then `--investigate` stays opt-in.
2. **Approval is a hash, not a YubiKey signature.** Any process running as the owner's account, including an AI session, could run the approve command. The owner reading `catalog.toml` before running it is the control. A hardware-key approval is a requirement for tiers 2 and 3.
3. **Tiers 2 and 3 are not built.** The design and the "awaiting approval" refusal exist; no tier 2 or 3 entry can run.
4. **Misleading diagnoses are possible.** Log text can be planted. The catalog, the tier rule and the escaping limit what it can cause; they do not make the diagnosis right. The worst case without approval is extra read-only commands or a misleading explanation.
5. **Many checks have no gather entries yet.** Of the 20 check ids, gather rows exist for 12 checks (15 rows, one of them a Mac check); checks needing root, a certificate path on the virtual server, or password-register data have none, and say so. Whether `systemctl status` and `chronyc` give the same output unprivileged during a real failure is untested.
6. **The ssh session is a dependency.** If the owner's session is not open, virtual-server facts are reported unavailable. If the session is alive while the server is stuck at its disk-passphrase prompt, each such command waits for its time limit; the overall budget bounds the total.
7. **No live failure existed.** All 35 checks passed at test time, so the failing paths are proven on the planted copy only. The live dry run (no approval file) gathered nothing, as designed, and reported one unrelated finding, which turned out to be a **false alarm**: the Mac check said the backup disk was not mounted, but it was mounted as `SecureMac 1` and the latest backup was today at 17:11. The check was fixed (§2 item 8).
8. **Unknown status values:** the existing report reader treats an unknown status as an unreadable report, not as failing (spec §5 wording differs). Pre-existing behaviour; a test pins it.
9. **Deferred minor review items:** runner commands inherit the terminal's input; `--investigate` with no approved catalog is skipped without a message; the investigation log keeps the status of a command but only a short fact line of its output; pattern parameters with negated character classes would accept look-alike letters (all parameters are fixed lists today).

## 6. Verification

| # | Check | Result |
|--:|:---|:---|
| 1 | `tests/diagnosis` (165 tests) | **Pass** (Mac, venv Python) |
| 2 | Every tier 1 entry is read-only by construction (program name, arguments, parameter choices and patterns checked against a list of write, delete, restart, shell, network and `sudo` words) | **Pass**, and the audit is shown to catch `/bin/rm` and `/bin/sh` |
| 3 | A command not in the catalog, a bad parameter, a tier 2 or 3 request, or an unapproved/edited catalog runs nothing | **Pass** (unit tests; the real gather path is exercised with a temporary catalog) |
| 4 | Virtual-server command quoting (spaces, `;`) | **Pass** |
| 5 | Hang, oversized output, escape sequences, forged data-block end in output | **Pass** (unit tests) |
| 6 | Step limit, repeat refusal, malformed model replies, time budgets | **Pass** (unit tests) |
| 7 | Whole-branch review by a fresh reviewer (opus model) | 0 Critical, 5 Important (all fixed test-first), 4 Minor (deferred, §5.9). The backup-disk check fix (item 8) came after the review and was not reviewed by a second person |
| 7a | Backup-disk check against the real Mac after the fix | **Pass** (ok; disk mounted as `SecureMac 1`) |
| 8 | Each tier 1 entry run once, read-only, on its real host | **Pass** (sizes ledgered; one Mac label removed) |
| 9 | Live run against the real monitor | **Not a failure test:** nothing failing; ran with no approval file and gathered nothing, as designed |
| 10 | Real model on planted failures (score) | **Not done** (Phase 2) |
| 11 | Gather over the real ssh session with the catalog approved | **Not yet run** (needs the owner's approval of the catalog) |
| 12 | Monitor, virtual server, `diwai-repair`, approved cards and active mapping untouched | **Pass** (no edits; branch diff touches none of them) |

## 7. Approval

The owner is asked to decide, in this order:
1. Read `diagnose/catalog.toml` and, if it is right, run `python -m diagnose.catalog approve` (this is what allows any command to run).
2. Review the 14 draft cards and `findings_map.proposed.toml`, including the weak objective fits listed in `runbooks-draft/README.md`, and the two cards proposed for reuse (checks 14 and 16).
3. Decide on merging the branch into `~/diwai-rag`.

| | |
|:---|:---|
| **Prepared by** | Claude (AI assistant), for the system owner |
| **Approved** | *Pending — [SYSTEM-OWNER], System Owner / ISSO* |
| **Date** | |

---

**Distribution:** Limited to authorized personnel
