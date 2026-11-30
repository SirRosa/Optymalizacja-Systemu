# Koordynacja — DEC-001 (2026-11-30)

Baseline przejęcia: c0c88734f74881201b150220bf42f78ae990e780. Odczytano AGENTS, CONDUCTORS, HANDOFF, OptimizationPlan i raporty 01–08. Main był zgodny z handoff. Nie resetowano stanu. ReMCP online, lekka inspekcja: ok. 16,86 GiB wolnej pamięci fizycznej (metoda narzędzia, nie sześciopróbkowy Available RAM), C: ok. 43,15 GiB wolne, 18,8% CPU w pojedynczej próbce. Lista 274 procesów nie wykazała nazw typowych dla UE/build; to tylko chwilowy odczyt, nie dowód braku rezerwacji ani testów. Nie wykonano zmian hosta.

## Kolejność i stan
| Pakiet | Priorytety | Status | Uprawnienia początkowe |
|---|---|---|---|
| OPT-A | P0/P1 | ASSIGNED — oczekuje uruchomienia czatu | tylko lekki odczyt, analiza retencji; kompresja czeka na slot |
| OPT-B | P2/P3/P5 | ASSIGNED — oczekuje uruchomienia czatu | lekki odczyt, analiza raportów i kandydatów; bez zmian |
| OPT-C | P4 i odbiór | ASSIGNED — oczekuje uruchomienia czatu | offline, repo-only |
| OPT-D | P6 | PLANNED / DEFERRED | brak prac na D: |

P5 włączono do B zamiast tworzyć E: największe pozostałe obciążenia aplikacji i Chrome mają wspólną metodykę; unikać kolejnej sesji i narzutu pamięci. C przygotowuje odbiór niezależnie, lecz wykonanie benchmarku dopiero po A/B. Nie powielać wcześniejszych testów. P0 dotyczy dokładnie ostatniego starego PCH z raportu 08. P1 ma ograniczyć odrastanie zbędnych artefaktów; bez zmian w innych repozytoriach. B priorytetyzuje zysk RAM/CPU i dysku, nie liczbę wyłączonych usług. Opcjonalne aplikacje wymagające decyzji użytkownika zebrać w jednym raporcie.

## Sloty
HOST_MUTATION: DENIED; HEAVY_IO: DENIED; DESKTOP: DENIED; REBOOT: DENIED; UE/BUILD: DENIED. Wszyscy mogą pracować offline; A/B mają jedynie lekki odczyt ReMCP. Żaden wykonawca nie może sam sobie przyznać slotu. Dyrygent wyda osobną decyzję po uzgodnieniu okna z aktywnymi dyrygentami UE; A otrzyma pierwszeństwo do HOST_MUTATION + HEAVY_IO, następnie ewentualnie B do HOST_MUTATION. Nigdy równolegle. Przed każdym ciężkim elementem kontrola UE/UBT/UAT/UBA, shader workers, zasobów i bieżącej rezerwacji; przy wykryciu aktywności zatrzymać na bezpiecznej granicy, nie zabijać procesów. Reboot wymaga jawnej zgody użytkownika, UE/BUILD wymaga koordynacji. Nie interpretować chwilowego braku procesów jako zgody.

## Integracja i zamknięcie
Dyrygent sprawdza commit, pliki, dowody i spójność z ograniczeniami. W przypadku PARTIAL rozdziela rzeczywisty bloker od niewykonanych prac; nie wymaga ponownego testowania dowodów zaakceptowanych. Dopiero po A/B i kontroli C zebrać decyzje użytkownika (opcjonalne usunięcia, ewentualny restart). Po uzgodnionym oknie walidacji potwierdzić trwałość ustawień i funkcjonalność, ocenić marginalne korzyści; zakończyć etap, gdy ryzyko przewyższa zysk. D: dopiero na odrębne polecenie. Raporty delegacji nie oznaczają pracy wykonawców: użytkownik uruchamia czaty ręcznie.

## DEC-002 supersedes initial allocations and statuses
See [DEC-002](DEC-002.md). OPT-A: PARTIAL / P0 identification and P1 static accepted; conditional exclusive HOST_MUTATION + HEAVY_IO for one checkpoint, with fresh admission. OPT-C: ACCEPTED_SCOPED offline, runtime NOT_RUN; released. OPT-B: read-only, waiting report. All other slots DENIED. No D work. Do not treat DEC-001 table as current for A/C. Release A slots upon report or admission failure.

## DEC-003 — OPT-B
See [DEC-003](DEC-003.md). OPT-B audit P2/P3/P5 ACCEPTED_SCOPED, implementation NOT_RUN, all B slots DENIED. Await user decision on ChatGPT Desktop/Epic ordinary exit; no other changes recommended. OPT-A conditional grant unchanged; OPT-C offline accepted; D deferred.

## DEC-004 — OPT-A closed, OPT-B conditional ordinary exit
See [DEC-004](DEC-004.md). A slots RELEASED, P0 deferred, P1 static accepted. B conditional HOST_MUTATION only for approved ordinary app exit; HEAVY_IO/DESKTOP/UE/BUILD/REBOOT DENIED. GP-021 priority. No uninstall. C offline accepted, D deferred.

## DEC-005 — active phase closed scoped
See [DEC-005](DEC-005.md). A/B closed with explicit deferrals; C offline accepted, P4 NOT_RUN; D deferred. All optimization slots released/denied. No active executor. GP-021 priority. Overall PARTIAL / NO_REBOOT; no new host work without decision.

## DEC-006 — P7 C: expanded audit/execution
See [DEC-006](DEC-006.md) and [pipeline](../Tasks/OPT-EF/Pipeline.md). OPT-E ASSIGNED (read-only/light); OPT-F PLANNED / NOT_DISPATCHED; all mutation/heavy/desktop/build/reboot slots DENIED until explicit batch decision. E/F pipeline supersedes previous E Chrome proposal and reopens only C: optimization; GP-021 priority, D deferred, A/B closed, P4 deferred. No host changes.

## DEC-007 — P8 Unreal installation consolidation
See [DEC-007](DEC-007.md) and [OPT-G assignment](../Tasks/OPT-G/Assignment.md). OPT-G ASSIGNED for G1/G2 read-only/light, G3 plan only; G4/G5 NOT_AUTHORIZED. E/F exclude engine installation targets; F remains pending E batch. All G slots DENIED. GP-021 priority. Exact known installation metadata on either volume permitted; D: broad audit still deferred. No host changes.

## DEC-008 — E01 accepted; E02 active, F01 pending approval
See [DEC-008](DEC-008.md). E01 ACCEPTED_SCOPED / inventory PARTIAL; E02 targeted larger candidate audit, read-only/light. F NOT_DISPATCHED pending operator selection of exact meaningful batch. All slots DENIED, G read-only independent, GP-021 priority, D deferred. No host changes.

## DEC-009 — OPT-F first batch authorized
See [DEC-009](DEC-009.md). User approved nine exact targets F01-01..09 subject to preservation and safety. OPT-F ASSIGNED, HOST_MUTATION conditional exclusive low-I/O only; all other slots DENIED. E02 and G continue disjoint lightweight read-only/offline work; no inspection of F's active targets. GP-021 priority; no heavy/desktop/build/reboot, D deferred. No host changes by conductor.

## DEC-010 — OPT-G01 accepted scoped; G02 routing preparation
See [DEC-010](DEC-010.md). A KEEP, B CONSOLIDATE_CANDIDATE, nominal 29.50 GiB on D:, physical UNKNOWN. Aura/LudusAI excluded from migration by operator; A unchanged. G02 read-only/offline, all G slots DENIED; G4/G5 not authorized. E/F existing assignments unchanged; GP-021 priority. No host changes.

## DEC-011 — E02 accepted, user exclusions, F01-02 hold
See [DEC-011](DEC-011.md). Opera GX and Ubisoft Connect KEEP; E02 Aura installer/Codex/Battle.net/ScreenToGif pending exact decisions. F01-02 BuildBuddy installer HOLD due new identity (supersedes DEC-009 for that item); other eight F01 actions unchanged. E03 targeted read-only permitted, G existing read-only, GP-021 priority. No new grants or host changes.

## DEC-012 — G02 accepted, F selections, Codex protected
See [DEC-012](DEC-012.md). G READY_FOR_COORDINATED_SLOT / paused, all G slots DENIED, B removal not authorized. Codex critical KEEP; F01-02 exact BuildBuddy installer hold lifted conditionally; Aura installer and Battle.net approved for pending F02 (no execution grant; Battle.net route unresolved). F01 unchanged otherwise, await report/release. Opera/Ubisoft KEEP; ScreenToGif not selected. No host changes.

## DEC-013 — E03/F01 accepted; G priority pending GP-021 coordination
See [DEC-013](DEC-013.md). F01 CLOSED_PARTIAL 3/9, 169,902,080 B verified allocation removed; all F slots RELEASED/DENIED, F02 pending. E03 accepted, E paused pending targeted deeper inventory. G next priority, no grant until affirmative GP-021 window confirmation and fresh conductor decision; all G slots DENIED. No host changes by conductor.

## DEC-014 — OPT-G03 exclusive inventory window
See [DEC-014](DEC-014.md). GP-021 confirmation conveyed by operator, D2 local compilation deferred until G release; offline allowed. G03 HEAVY_IO GRANTED_CONDITIONAL_EXCLUSIVE (one <=15-min checkpoint), HOST_MUTATION journal-only, DESKTOP/UE/BUILD/REBOOT DENIED. E/F host work paused. No migration/removal or engine/project changes. Await report and release.

## DEC-015 — G03 accepted, all optimization resources released
See [DEC-015](DEC-015.md). G03 INVENTORY_COMPLETE_SCOPED, B 30.4033 GiB observed allocated, modeled net 28.34–30.29 GiB not guaranteed, no actual reclaim. Journal retained. HEAVY_IO/HOST_MUTATION RELEASED; GP-021 MAY_RESUME under own admission. G paused for consolidation recovery/routing/approval review, E/F paused, no new grants. No installation changes or conductor host operations.
