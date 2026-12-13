> **REDACTED PUBLIC COPY.** Identifiers (IPs, owner, organization, ISP, domain, contact, CAGE/DUNS) replaced with placeholders for public release. Authoritative unredacted copy held in the RS2 access-controlled store.

# CHANGE RECORD — READ-ONLY FILE TOOL FOR THE LOCAL AI
## [DOMAIN.ORG] SecureMac Reference System

| Field | Value |
|-------|-------|
| **Document ID** | **DIWAI-CR-2026-10-64** |
| **Date** | October 29, 2026 |
| **Status** | **IMPLEMENTED AND TESTED. Owner approved 2026-10-29.** |
| **System** | Mac host: LM Studio tool registration (`~/.lmstudio/mcp.json`); project code in `~/diwai-rag` |

## 1. What changed

A new MCP server, `diwai-files` (`~/diwai-rag/fs_mcp_server.py`), was added and registered in LM Studio over stdio. It gives the local AI four tools: list a folder, read a text file, find files by name, search file text. Previous configuration saved as `mcp.json.bak-20261029-files`.

## 2. Limits built in

- No tool writes, renames, deletes or runs anything (a test checks the code for such calls).
- Reads are confined to `~/diwai`, the Compliance group folder and `~/diwai-repo` (owner's choice). Symbolic links are resolved first; `..` paths and paths outside are refused.
- Refused by name: secrets, passwords, tokens, keys, certificates, `.ovpn` files, databases, captures, break-glass notes, and the `.ssh`, `.git`, virtual-environment and package folders. Refused by content: private keys and authenticator seeds. Binary files are refused.
- File text is returned inside marked data with markup escaped, so a file cannot pose as an instruction.
- Every call is logged with tool and path (no text) to `~/diwai-rag/logs/fs-mcp-access.log`.

## 3. Known limits

A text search covers up to 20,000 files per folder; with about 87,000 files under the three folders a broad search can miss files, so searches should name a narrower folder. A model that reads files can still be steered by hidden instructions in them; the tool has no write path, and the AI should not be given a write or network tool alongside it.

## 4. Effect

No control status changes (105/110). Supports 3.1.5 (least privilege: read-only, listed folders) and 3.3.1 (access log). SBOM v3.18 and SSP amendment 92 record it.
