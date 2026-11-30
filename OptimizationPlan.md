# Remaining system optimization plan — 2026-11-30

Goal: reduce unnecessary background resource usage and reclaim disk space without impairing the active Unreal/agent workflow. Checkpoints <=15 minutes, with verified evidence and real commits. No restart, foreground takeover, or build interference without coordination. Stop if a new build is detected during storage-heavy operations.

## Protected scope
- NVIDIA/DirectX shader caches, Unreal DDC and live project intermediates, source trees, unique test evidence, packaged artifacts needed by current work.
- Browser profiles, active agent tabs, credentials, repositories, Google Drive data, ReMCP/network connectivity, Windows security, update and hardware/audio/input drivers.
- Windows Installer and ProgramData Package Cache are not generic temporary directories.
- Never broadly clear Temp: it contains real automation profiles and test workspaces.

## Ordered remaining work
| Priority | Action | Evidence/gate |
|---|---|---|
| P0 | Finish reversible compression of identified old isolated ASTFire test-host PCH files | Explicit path, exact size, age, no active build, SHA-256 unchanged, allocated-byte reduction. No active project PCH modification. |
| P1 | Establish artifact-retention process for completed plugin packaging runs | Inventory generated HostProject intermediates separately from Source, binaries, logs and evidence. Keep originals if uncertain; propose cleanup only after verifying delivery and retention requirements. Prevent repeat growth instead of repeatedly purging caches. |
| P2 | Finish application/background review | Epic launcher remains installed; graceful exit only if no active download/game/build and desktop available. Razer Game Manager restarts on demand; preserve hardware functions. Incredibuild services already stopped; a subsequent successful local UBA build was observed. Uninstall only if selected. |
| P3 | Optional installed apps review | Rank by measured storage and observed runtime, not number of entries. Whiteboard, Phone Link and legacy Mail are possible candidates, but preserve user data and do not infer that absence of a process means unused. |
| P4 | Post-restart verification | Coordinate reboot when agents are idle; confirm removed services/drivers, autoruns, RAM/commit/pagefile and storage. Confirm representative Unreal build and audio/input/remote connectivity. |
| P5 | Browser/resource follow-up | Main Chrome profile is the largest current app working set; isolated automation profile is much smaller in the observed snapshot. Do not blanket-discard agent tabs. Diagnose actual tab activity only with permission and target inactive sessions. |
| P6 | Deferred D: inventory, duplicate asset and retired-project audit | Read-only first; group by exact size then SHA-256, distinguish archives from installed/imported assets, verify project and asset dependencies and retention requirements; user approves exact deletion/move manifest before changes. |

## P6 — Deferred D: audit (not part of current cleanup)
User requested this as a later phase, after current background and C: optimization. Inventory top-level folders, sizes and largest subtrees with bounded low-priority scans; pause for active Unreal builds/tests. Classify live projects, retired prototypes, source asset libraries, import/export copies, archives, backups, generated artifacts and unknowns. Report apparent duplicates separately from hash-confirmed duplicates; distinguish logical size from physical allocated bytes and account for hardlinks/reparse points. Identical asset bytes do not prove a path is redundant: Unreal package references, project mounts, external actors, plugins, asset provenance/licences, Git/LFS, backups and cloud sync must be considered. A project may be retired only after user confirmation and verification of recoverable source/content, required plugins, saved work and unique evidence. Never automatically deduplicate, create hardlinks, erase projects or modify asset references. Produce an exact local-only candidate manifest including keep-copy, dependency evidence, recoverability, physical space estimate, action and risk. Publish aggregate/anonymized data only. Require explicit user approval for the final candidate manifest; prefer verified archive or reversible quarantine before permanent deletion. Do not equate quarantine on same volume with free-space gain.

## Exit criteria
- All initially selected applications removed or explicitly documented as remaining with reason.
- No active unnecessary high-memory background process that can safely be stopped; preserve functionality.
- Storage changes report verified allocated bytes and actual volume-free changes separately.
- CPU comparisons must be controlled; live samples remain descriptive, not causal.
- Stop making speculative tweaks when remaining gains are marginal or risk exceeds benefit.

## P7 — expanded C: optimization (DEC-006)
Operator reopened C: storage and redundant application audit. OPT-E (read-only audit) → conductor exact batch approval → OPT-F (sole authorized executor), with disjoint light E audits overlapping approved F work. See [pipeline](Tasks/OPT-EF/Pipeline.md). P6 remains deferred. Existing protections and accepted evidence remain binding. No extra UE tests, no competing I/O or desktop use, no bulk deletion.

## P8 — Unreal installation consolidation (DEC-007)
Identify actual project/automation dependencies, installation types and unique components; propose retained installation and migration, only then validate and remove explicitly approved redundant installation. OPT-G first phase lightweight read-only; later migration/removal requires separate decision, user approval, exact recovery manifest and coordinated resources. E/F exclude engine targets. Targeted known engine/project association metadata on either drive permitted; P6 general D: audit deferred. See [assignment](Tasks/OPT-G/Assignment.md).
