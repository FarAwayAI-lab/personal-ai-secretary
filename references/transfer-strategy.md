# File Transfer Strategy (getting files to and from the owner's PC)

Moving files between you and the owner's computer looks trivial and wastes more time than almost anything else when done naively. The rules below are bought with experience.

## Know your bottleneck

Through a proxied/tunnelled SSH connection, **the cost is per-connection setup, not bandwidth.** A transfer chopped into hundreds of tiny chunks — each chunk paying a full connection handshake — turns a 200 KB file into several minutes. Measure a route once before committing a big transfer to it.

## The decision table

| Situation | Route |
|---|---|
| **Owner is present** | Zip everything into **one archive and send it in the chat** (or the messenger you share). The owner saves it where it belongs. One step, seconds. Never chunk-transfer to a person who is right there. |
| **Unattended, you → PC** | Relay through a server both sides reach well: push the archive to the owner's own VPS/host (a fast, proven pipe), then have the PC pull it with a single HTTP download and extract it. |
| **Unattended, small text only** | A single SSH session with the payload streamed on stdin beats dozens of one-shot commands. |
| **Any route** | Verify after transfer: file count and byte sizes on the far side, compared against the source. "Sent" is not "arrived". |

## Encoding traps (Windows targets)

- **Scripts with non-ASCII text need a BOM.** Windows PowerShell 5.1 reads a `.ps1` file without a UTF-8 BOM as legacy ANSI — Chinese (or any non-ASCII) path literals garble silently and everything downstream fails confusingly. Prefix `EF BB BF`, or keep scripts pure ASCII and pass non-ASCII names another way.
- **Archive tools mangle UTF-8 filenames.** Both PowerShell's `Expand-Archive` and the bundled `tar.exe` can choke on UTF-8 member names created by Linux zip tools. If extraction must be scripted, transfer members under ASCII temporary names and rename them on the far side with a BOM-safe script — or hand the owner the archive to extract with their GUI tool, which handles it fine.
- **Inline arguments mangle payloads.** Long base64 or multi-line text passed as command arguments gets truncated or re-quoted by shells. Payloads travel as files or on stdin, never as giant arguments.

## Hygiene

Transfers leave debris: partial archives, temp folders, receiver scripts. Clean them up in the same job that created them — the owner's disk is not your scratch space, and yesterday's half-extracted folder becomes tomorrow's "which copy is real?" bug.

## Field specifics (measured)

- **Inline arguments die around ~6 KB.** A base64 payload passed as a command argument failed above roughly 6 KB ("data too long" from the shell layer). Below that, one-liners are fine; above it, payloads travel as files or on stdin.
- **Chunking works and is miserable.** Splitting a base64 stream into ≤4,000-byte chunks, each appended by its own remote command, moved a **257 KB archive in ~8 minutes** — one connection handshake per chunk, ~68 round trips. It is a working last resort and a terrible default. If you find yourself chunking, you have already chosen the wrong route; see the decision table.
- **The relay, concretely.** Owner's VPS runs a plain static file server on a spare port. Push the archive up with one streamed copy (seconds — this pipe carries a nightly backup of similar size without complaint), then the PC downloads it with a single `Invoke-WebRequest`. Two connections total, regardless of archive size.
- **The BOM, byte-exact.** A PowerShell script containing non-ASCII literals must start with the three bytes `EF BB BF`. Without them, PowerShell 5.1 decodes the file as the system ANSI codepage; the script still "runs", but every non-ASCII path is mojibake and file operations fail on paths that visibly look right in the editor. This cost a full evening once. (PowerShell 7 reads UTF-8 by default; know which one your `powershell` command is.)
- **The archive trap, concretely.** A zip created on Linux with UTF-8 member names: `Expand-Archive` threw path errors on several members, and the bundled `tar.exe` extracted some files and failed others with "Invalid empty pathname", leaving a half-extracted folder with one mojibake filename. If a script must extract on Windows, transfer members under ASCII names and rename on arrival with a BOM-safe script; if the owner is present, skip all of this — hand them the archive.
- **Verification is byte counts.** After any transfer, compare the far side's file count and byte sizes against the source list. In the incident above, the archive itself was intact at exactly 257,324 bytes on arrival — every failure was in extraction, which only the size/name comparison revealed.
