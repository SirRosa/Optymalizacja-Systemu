# OPT-G-03 — DEC-014 / full scoped NTFS inventory and consolidation manifest
2026-11-30 | INVENTORY_COMPLETE_SCOPED / ALLOCATION_VERIFIED_SCOPED / CONSOLIDATION_PENDING_APPROVAL_AND_VALIDATION / SLOTS_RELEASED
Branch work/opt-g, parent caab9d0b98adc7fac35317bb11da33afd38999d9. Read DEC-013/014 at 94df06ec8470513199bbbb0c340b8814f9308860, current main coordination confirmed DEC-014, G02 runbook. GP-021 expressly paused D2 local compilation; E/F paused; no autonomous continuation. A KEEP, B CONSOLIDATE_CANDIDATE. No removal authority. Prior accepted routing findings unchanged, not retested.

## Admission, execution and scope
Host admission timestamp 15:14:27+01:00; ReMCP online runtime 0.2.276. Exact A and B roots and ancestors verified existing ordinary directories, same D: NTFS, Build.version 5.8.1 CL56057345 compatible55116800, B current UE_5.8 launcher target. No active matching UE/build/runner or competing copy/compact at preflight. C free 48,779,833,344 B, D free 117,377,691,648 B, physical available 19,361,396 KiB (~18.46 GiB); physical disk sample 4% busy, queue0. Existing private SystemOptimizationBackups root on C: and ancestors checked non-reparse, sufficient capacity, unique G03 child created only under journal grant. Python 3.11 existing installation, no new dependencies installed; no psutil available. One scanner worker at BelowNormal priority, Python -B, no build/editor/selector/launcher, no desktop. Metadata-only CreateFileW access 0 with share read/write/delete and OPEN_REPARSE_POINT, GetFileInformationByHandle and GetFileInformationByHandleEx FileStandardInfo (allocation, size, number of links, identity), compressed/sparse fallback GetCompressedFileSizeW if flags, no file-content reads/hashes for engine inventory, no reparse traversal or offline hydration. Directory queue, stable sorted cursor, directory last-write check at processed batches, error recording, SQLite transaction journal. Root B first, then A. Actual limits: batches <=1000 entries (including visited directories) or approximately 2 seconds, excluding indivisible single directory list/sort/query overhead. Guard uses Toolhelp process snapshot, memory/free-space guard and self-deadline 15:24:30, not a 15-minute scan target. Actual disk queue sampled on admission/re-admission/end, not continuous disk counters during scan. No CPU/peak-RAM/IO-rate series; no performance benchmark claim. Local engine file metadata only for excluded Aura/LudusAI, no content comparison/transfer.

Two early conservative stops triggered newly observed short-lived PowerShell helpers (first B 2256, second 3497 entries); subsequent targeted preflight found no actual concurrent UE/build/heavy work, queue0. Guard refined to identify known ReMCP owned-job wrappers via bounded command-line query, pause 350ms and recheck unclassified transient helpers; disappeared processes logged, persistent unknown or explicit GP/OPT/build/copy conflict still stop, no other processes killed. Third scan was intentionally terminated ONLY for own ReMCP session after ~85s due per-directory cursor commit/guard overhead; no engine file writes, completed transactions retained, journal quick_check ok before resume. Replaced per-directory transaction overhead with indexed pending queue and batched commits/guard (1000 or ~2 seconds). Fresh admission 15:21:00, queue0, no matching process. Resumed from recorded cursor without repeating accepted directories; final scan completed both roots, session exit0, final run 146.95s; B complete then A complete. Summary timestamp field named "start" was recorded during final aggregation (15:23:23), not true start; actual admission/re-admission timestamps above. Completion summary 15:23:28+01:00; private triage completed 15:24:26, exit0; last host preflight/readback 15:25:00, exit0, no matching UE/build/competing process. All owned scanner sessions exited/terminated; no scanner running. Report and commit after host release. No concurrent work detected by bounded guards; absence not continuous proof of all unrelated host activity. Only owned scan was terminated; no GP-021 interference observed.

## Allocation and coverage — measured, not launcher nominal
Complete enumeration of scoped ordinary file streams in A and B, no unreadable/skipped/reparse/offline entries or pending directories observed. Directory counts include root; 511,963 files, 112,682 directories combined. No broad D: audit. 64-bit byte totals.

| Metric | A retain | B removal candidate |
|---|---:|---:|
| File paths | 259,400 | 252,563 |
| Directories visited | 57,165 | 55,517 |
| Pending directories | 0 | 0 |
| Metadata issues | 0 | 0 |
| Logical bytes | 32,787,055,017 | 32,190,975,649 |
| Logical GiB | 30.5353 | 29.9802 |
| Allocated bytes (unnamed file data streams) | 33,235,746,528 | 32,645,261,288 |
| Allocated GiB | 30.9532 | 30.4033 |
| Unique volume/file IDs | 259,400 | 252,563 |
| Files with >1 observed hardlink | 0 | 0 |
| Inconsistent link/allocation identities | 0 | 0 |
| Allocated bytes with remaining external link | 0 | 0 |
| Compressed/sparse flags observed | 0 | 0 |

Cross-root shared volume/file IDs: **0**. B all measured file allocation exclusive on the observed NTFS namespace; no remaining external links according to per-file link count. This is GetFileInformationByHandleEx FileStandardInfo AllocationSize for the unnamed stream, not logical size, not guaranteed exact physical free-space delta; directory/MFT overhead, alternate data streams, filesystem/volume snapshot or other physical-layer dedup/retention not measured. No atomic filesystem snapshot or whole-tree second pass; completed directory batch checks and exact file identities support scoped result, not future immutable state. Pre-removal revalidate manifest/identities and no changed items. Gross exclusive B allocation **32,645,261,288 B = 30.4033 GiB**. Previous nominal Epic 31,679,486,448 B = 29.50 GiB remains metadata only. D: free unchanged at 117,377,691,648 B in observed window; actual removed/reclaimed 0 B. Both A/B on D:, no direct C gain.

Largest B components (allocation B, no content equivalence claim):
| Group | File count | Allocated B |
|---|---:|---:|
| Engine/Binaries | 14,680 | 6,881,469,472 |
| Engine/Plugins/Experimental | 23,885 | 4,128,744,232 |
| Engine/Source | 65,986 | 3,592,518,312 |
| Engine/Plugins/Runtime | 22,267 | 2,349,062,800 |
| Engine/Intermediate | 11,965 | 2,318,292,504 |
| Engine/Plugins/MetaHuman | 4,237 | 2,014,445,824 |
| Engine/DerivedDataCache | 1 | 1,751,719,936 |
| Engine/Content | 40,056 | 1,615,457,584 |
| Engine/Plugins/VirtualProduction | 16,215 | 1,154,427,480 |
| Templates | 5,880 | 1,077,270,312 |
| Engine/Plugins/Fab | 213 | 122,873,184 |

## Exact relative inventory comparison — completed, not content equivalence
A/B relative paths compared case-insensitively with size and timestamp. B rows are disjoint categories:
| Category | B files | B allocated bytes |
|---|---:|---:|
| B only (absent at matching A path) | 821 | 8,582,104 |
| Same relative path, different logical size | 99 | 107,360,952 |
| Same relative path and size, different timestamp | 251,171 | 32,403,805,736 |
| Same relative path, size, timestamp | 2 | 36,298,752 |
| User-excluded plugin rows | 470 | 89,213,744 |
| Total | 252,563 | 32,645,261,288 |

A-only excluding user-excluded plugins: 1,195 files, 4,905,952 B allocation. A plugin-excluded metadata rows 6,933 (A Aura 6,642; remaining excluded LudusAI); no content comparison or transfer. All A content preserved. Same size/timestamp is not a byte hash and different timestamp is not proof of content change; broad timestamp difference is consistent with different install/copy time but cause not established. No blanket hashing of common files, no proof every same-size file identical. Binary .egstore manifests not parsed this checkpoint; exact official recovery for old packages and full source-modification equivalence remain unresolved. Do not equate complete path inventory with complete proof of safe deletion.

### B-only/size conflicts requiring preservation review
Fab 0.0.23 exact backup remains required, **213 files, 122,873,184 B allocated (~117.18 MiB)**, includes 22 B-only and 28 size conflicts (106,098,688 B in size conflicts) and 163 timestamp conflicts. Fab A 0.0.15 unchanged. No proven exact official download; archive whole B Fab folder, not merely 50 differences, no mixing of binaries, future restore/hash check separately authorized.

Remaining non-Fab structural differences: **799 B-only + 71 size conflicts = 870 files, 9,352,848 B allocated (~8.92 MiB)**, all exact paths in local manifest. Breakdown:
| Group | B-only / size conflict | Allocated B |
|---|---:|---:|
| Engine/Source | 334 / 0 | 2,984,512 |
| Engine/Binaries | 74 / 25 | 2,889,216 |
| Engine/Plugins/Experimental | 88 / 0 | 1,467,704 |
| Engine/Saved | 228 / 39 | 1,421,840 |
| Engine/Programs | 42 / 1 | 236,576 |
| Engine/Intermediate | 26 / 5 | 205,128 |
| Engine/Platforms | 7 / 0 | 94,624 |
| .egstore | 0 / 1 | 53,248 |

Source group extensions include 104 .json, 125 .cache, 52 .props, 52 .targets, 1 .cs (296 B allocation); Experimental group 88 .pyc; Binaries 98 .pyc and one extensionless; Saved 267 .bin; Programs .log/.ini; Intermediate metadata and one .h; Platforms metadata. These are mostly generated-looking entries, not proven disposable; no actual source/content read or diagnosis of user authorship, preserve until exact recovery or independent classification. Small total makes targeted archival of these 870 conflicts a reasonable conservative proposal, not approved backup or sufficient proof of all unique data. Installer .manifest conflict needs metadata preservation/recovery separate from engine file restore. No blind .egstore copy into A. Do not claim no custom source modifications from metadata.

Protected review category is deliberately broad (DDC plus paths containing Shader), **4,197 B rows, 2,079,759,440 B allocated (~1.937 GiB)**; includes actual engine-local DDC one file 1,751,719,936 B with same size as A, distinct file IDs, content not compared; also engine shader source/compiled module names, not all are caches or user data. Preserve required data; no DDC or shader purge. Exact review needed for protection requirements and recoverability; broad reserve used for conservative estimate, not copying all shader files as instruction. User-excluded 470 B plugin rows 89,213,744 B metadata-only; no migration/archive requirement for Aura/LudusAI per DEC-010, except any independently identified user data protected; no A plugin/config change.

## Private consolidation manifest, readback
Dedicated existing-backup-root child: OPT-G03-20261130-151427 (user-specific absolute path intentionally not published). inventory.sqlite contains tables roots, dirs (done/cursor/stamp), files (root, exact relative path, group, file identity, link count, logical, allocation, timestamp, attributes, standard/compressed allocation, error), events, comparison, a_only, triage. 511,963 rows inventory, 252,563 exact B triage rows, all removal_approval NOT_AUTHORIZED. Triage disposition counts:
- 213 ARCHIVE_EXACT_FAB; recovery destination TBD.
- 470 EXCLUDED_USER_PLUGIN; no plugin transfer.
- 4,197 PROTECTED_VERIFY_OR_PRESERVE.
- 397 REVIEW_GENERATED_OR_RUNTIME_NO_ASSUMPTION (4,516,184 B).
- 422 REVIEW_SOURCE_CONFIG_PLUGIN (4,452,216 B).
- 51 REVIEW_UNIQUE_OR_CONFLICT (384,448 B).
- 246,811 SAME_SIZE_DIFFERENT_TIMESTAMP_NOT_HASH_VERIFIED (30,307,763,320 B).
- 2 SAME_METADATA_NOT_HASH_VERIFIED (36,298,752 B).
Triage destination/recovery fields intentionally TBD except exclusions; no invented license/provenance or recovery hashes; exact approval and target destination must be added after decision. This is precise inventory/candidate manifest, not approved deletion manifest. Independently reopened DB after scanner exit, quick_check ok, verified counts/allocations/zero pending/zero non-single-link rows, then generated triage table and triage-summary.json; readback of journal files at 15:25. SQLite length 327,438,336 B, scripts and summary files total directory file lengths 327,492,423 B (~312.32 MiB logical C: audit cost); no other host writes. Final C free 48,451,420,160 B, observed delta -328,413,184 B, not exact causal audit allocation measurement. No raw file names, identities, paths, or private logs in public repo. Private journal includes original partial summaries; final summary filename summary-152328639000.json, triage-summary.json. No backup copies of engine data; journal is metadata only. Source scripts remain in journal for reproducibility. No future process or automated action scheduled.

## Net recovery scenarios (conditional, not guaranteed)
Gross 32,645,261,288 B (30.40 GiB) exclusive observed B unnamed data allocation. No D: space was actually reclaimed. If all common/unknown data recoverable, Fab alone needs retained same-volume backup at comparable allocation, scenario 32,522,388,104 B = **30.29 GiB**. Conservative modeled reservation for Fab full folder + 870 non-Fab structural conflict files + broad protected review group (disjoint triage categories) at observed source allocation: 32,645,261,288 - 122,873,184 - 9,352,848 - 2,079,759,440 = 30,433,275,816 B = **28.34 GiB**. These two scenarios are planning estimates, NOT lower/upper guaranteed bounds, not actual backup allocation, compression/ADS/metadata/staging/rollback may change them. If recovery requires additional common same-size files or full B backup on D:, net may be much less (even zero). External approved backup may allow higher D: reclamation; no destination selected. A same-volume quarantine is not savings. Actual minimum safely authorized recovery now **0 B** (removal denied). Net verified after deletion UNKNOWN. Do not double-count C gain; only journal cost incurred on C.

## Remaining gates and recommendation
G1 accepted, G02 static routing resolved: AST generic association and generated IDE Build/Rebuild/Clean still target B; direct GP-021/ASTFire/World and Sword A. No change or new selector/IDE validation in G03. G02 runbook unchanged, never remove B to test A. G03 exact metadata enumeration and measured exclusive allocation COMPLETE_SCOPED. Exact path-level comparison COMPLETE_SCOPED; content/provenance/restore classification PARTIAL. Next conductor decision should use this manifest, not another full scan.
1. Review exact non-Fab 870 structural conflict entries, preserve or verify reproducible recovery; Fab exact archive required. Confirm whether B-only DDC/protected items must retain separately, and whether same-size files' provenance/recovery can be established from vetted distribution manifest or targeted proof. No blanket full-tree hashes required by current decision; no official exact package recovery established. Unknowns block deletion until addressed or safely archived. Preserve all A, project data, current GP-021 candidate/evidence. Verify backup destination, capacity, exact file copies/hashes/recovery and rollback in separately approved slot. User may choose safe external backup; do not assume storage exists.
2. Resolve additional project dependencies and Launcher servicing trade-off; no new user decision implied. GP-021 and user approve exact association/IDE transaction per G02, supported selector or approved exact local association to existing A GUID, regenerate IDE via A, preserve preimages and candidate compatibility, verify ordinary selector runtime and actual A build route (reuse coordinated GP-021 evidence where exact scope permits). No A plugin changes; no Aura/Ludus transfer.
3. Only after resolved dependency/recovery/validation gates, user approval of exact B removal and conductor exclusive slot, supported Epic Library removal of B exact launcher installation, readback and actual measured recovery. No force delete/registry hacks/parent cleanup or shared launcher/prerequisite removal. Keep both until then. No migration or removal this checkpoint.

## Resource release
Last host sample 15:25:00: available physical 19,267,864 KiB (~18.38 GiB), disk busy0%, queue0, D free unchanged; no active matching engine/build/competing process. Own sessions exited, no handles left. HEAVY_IO RELEASED; HOST_MUTATION RELEASED (journal-only actual writes as above); DESKTOP DENIED / NOT_USED; UE/BUILD DENIED / NOT_USED; REBOOT DENIED / NOT_USED. A/B/project/registry/launcher changes 0. GP-021 D2 can resume under its own conductor admission, no G slot held. Final report commit verification is separate GitHub operation, no more host work.
