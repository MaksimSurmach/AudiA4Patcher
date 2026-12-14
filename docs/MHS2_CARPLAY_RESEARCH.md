# Delphi MHS2 CarPlay engineering handoff

Research date: 2026-12-14. Baseline AudiA4Patcher commit: `fdabde75bd3a4bada2208ca0ea195ed5cc3fc927`. This is a research/design handoff, not a firmware installer or a declaration of hardware compatibility. The source documents and selected scripts below were inspected; upstream builds, complete binary analysis, and vehicle experiments were not performed.

## 1. Target and scope

Existing [CODEX_VERIFY.md](CODEX_VERIFY.md) and [library](../audi_workbench/data/mhs2_library.json) record the following **historical owner context**, not fresh ECU evidence:

| Property | Target |
|---|---|
| Vehicle | Audi A4 B9 2017, MLB evo |
| 5F | Delphi MHS2, 8W0 035 193 G, MU-HS-LN-EU |
| Recorded train / MU | MHS2_ER_AU_P0470 / MU0191 |
| ASAM | EV_MUHigScl6C3DELP |
| USB retrofit | 8W0 035 736; functional ASI data path not established |
| Cluster | 8W5 920 741 A / PR 9S5 monochrome; confirm separately |
| Diagnostics | Vgate iCar Pro 2S BLE, macOS |
| Candidate comparison train | MHS2_ER_AU_P2035 / MU0235; NOT the confirmed installed train |
| Delphi reference | MHS2_US_AU_P2037 / MU0185, NAR Virtual Cockpit beta |

Goals, in order:
1. Establish exact installed software, hardware, entitlement and working stock wired CarPlay.
2. Determine feasibility of native wireless CarPlay using the factory radio and licensed ASI/MFi path.
3. If supported by the monochrome cluster, deliver semantic route guidance (maneuver, distance, street, lane indicators as supported) through the native navigation presentation path, without requiring full video.
4. Keep Virtual Cockpit alternate-screen rendering an optional independent research track.

Do not mistake installing a USB hub, working USB music, an accepted adaptation, or a successful simulated handshake for working CarPlay. The `Apple_DIO` locator is still an unverified named adaptation; no proven target DID, codec, value mask or activation procedure exists. `22AD` is an experimental read, not an Apple_DIO mapping. This work does not change entitlements, generate keys, bypass authentication, or install software from another hardware family.

## 2. Pinned upstream evidence index

Pin exact commits, not branch names. Fetch source with no automatic submodule execution, package installation, build or SD script execution. Review license and NOTICE files before reusing code; keep external repositories and proprietary firmware outside this public repository. Where upstream documentation and implementation differ, log the discrepancy.

| ID | Repository | Reviewed HEAD commit | Evidence / applicability |
|---|---|---|---|
| LUKA | [mib2q-carplay-rgi](https://github.com/luka-dev/mib2q-carplay-rgi/tree/37b4e8913d0c52cc327a3bf1787bebb41a4024af) | 37b4e8913d0c52cc327a3bf1787bebb41a4024af | MHI2Q Harman: functional wireless reported by owners; not Delphi support |
| DELPHI | [mhs2-nar-carplay-maps](https://github.com/tehfalcon-vw/mhs2-nar-carplay-maps/tree/91893747587c4665cd436bb4e8e7663f97f9e6d1) | 91893747587c4665cd436bb4e8e7663f97f9e6d1 | NAR P2037/MU0185 only; static compatibility, hardware-test beta, no physical MHS2 test reported |
| KAM | [mib2q-carplay](https://github.com/kamgurgul/mib2q-carplay/tree/164dfa354e5dfc2c55922c9cbd8ec45c18cc77d2) | 164dfa354e5dfc2c55922c9cbd8ec45c18cc77d2 | MHI2Q, MU1329 reference: semantic guidance, HMI, renderer, Android Auto; related upstream lineage, not independent Delphi proof |
| J-WCP | [MHI2-wirelessCarPlay](https://github.com/joeyQuery/MHI2-wirelessCarPlay/tree/3db007ae20226adc3e1aab4ca85c6626c09178f8) | 3db007ae20226adc3e1aab4ca85c6626c09178f8 | MHI2 MU0678 static/runtime research; wireless end-to-end explicitly not proven |
| CONGO | [MHS2_NAR_NAV](https://github.com/congobg/MHS2_NAR_NAV/tree/a716d4728c805518fe6babcaf9dbdbbe22ba0387) | a716d4728c805518fe6babcaf9dbdbbe22ba0387 | Delphi filesystem/navigation research; author reports NAR 1242 navigation, 2037 unverified; not a wireless patch |
| J-ALT | [MHI2-altScreen](https://github.com/joeyQuery/MHI2-altScreen/tree/6ff7ca40107fb27126fef7fb0c5023252d610871) | 6ff7ca40107fb27126fef7fb0c5023252d610871 | MHI2 P3241/MU0678 + specific digital cluster; reference vehicle proof for stream 111. Direct source of DELPHI beta payload per its provenance file |

The Reddit short link (https://www.reddit.com/r/Audi/s/Z9No9ZsRbq) did not resolve during this review; rely on the pinned primary repositories. Dates and statuses above are upstream claims at reviewed revisions, not independent local tests. LUKA/KAM and J-ALT/DELPHI share implementation lineage; do not count derivative work as independent confirmation.

## 3. Wireless architecture and why it needs modifications

The factory wired path is conceptually USB -> iAP2 control and USB network transport -> Smartphone Integrator (SI) -> DIO manager + AirPlay -> MMI screen/audio. This description is a reference model; derive the actual Delphi implementation before asserting file names or interfaces.

The LUKA current MHI2Q design retains the stock AirPlay 210.81 receiver:

```mermaid
flowchart LR
  P[iPhone] -->|Bluetooth RFCOMM| B[BT integration]
  B --> D[Rust iAP2 bootstrap daemon]
  D <-->|Existing authorized MFi hardware| M[MFi]
  D -->|Native admission request| S[Smartphone Integrator]
  S -->|Owns child lifecycle| O[Stock dio_manager]
  D <-->|Readiness and session identity| R[Receiver bridge]
  P -->|Wi-Fi IP media| H[Pairing and media adapter]
  R --> O
  H --> O
  O --> A[Factory AirPlay receiver]
  A --> V[Stock MMI video and audio]
```

Discovery, authenticated device identity, Wi-Fi association, authenticated receiver setup, video/audio, and native HMI state are separate milestones. A visible CarPlay prompt or Bonjour announcement is not a successful session. SI must remain the single owner of DIO so wireless and USB cannot start competing children. Wireless-only changes must leave the USB path unchanged when inactive.

### LUKA: mechanisms and reading order

Start with `docs/wireless-carplay/README.md`, `STOCK210_ARCHITECTURE.md`, `DIO_OWNERSHIP.md`, `STOCK210_RECEIVER_LIFECYCLE.md`, `WIRELESS_PRODUCTION_CHANNELS.md`, `docs/carplay-lab/WIRELESS_COMPLETION_PLAN.md`, `docs/stock-patches/README.md`.

| Component | Why changed | Source to inspect | Portability |
|---|---|---|---|
| Bluetooth stack | Expose discovery and a duplex RFCOMM path to the control-plane daemon | wireless/graft/graft.c; docs/wireless-carplay/BTSTACK_GRAFT.md | Protocol concepts reusable; graft and loader ABI hardware/firmware-specific |
| iAP2 | Bootstrap, legitimate MFi identity/auth, Wi-Fi handover, CarPlay control and recovery | wireless/daemon/src/; IAP2_DAEMON.md; IAP2_VENDOR_PROVENANCE.md | Isolate pure state machines/codecs from QNX/radio/MFi adapters; audit provenance |
| Network | Stock AP needs appropriate discovery and local IP media path; driver latency affects stable transport | WIFI_AND_DISCOVERY.md; FIREWALL.md; wireless/driver_re/; docs/stock-patches/README.md | Discover actual driver, chip, AP capabilities, firewall and throughput; do not transplant Marvell binary patch |
| SI ownership | Native admission, stored device state, USB takeover, teardown, single session | wireless/si/si_controller.c; si_adapter.c; wireless/daemon/src/si_control.rs; DIO_OWNERSHIP.md | Reuse contract, not vtable offsets or process layout |
| Receiver bridge | Bind correct live receiver and session identity to bootstrap; preserve resource negotiation | wireless/receiver_bridge/bridge.c; RECEIVER_BRIDGE.md | Compare DIO symbols, startup, ownership and IPC |
| AirPlay hook | Stock receiver alone lacks the complete modern wireless pairing/transport security behavior | hook/wireless/; STOCK210_HTTP_PAIRING_ABI.md; STOCK210_MEDIA_CRYPTO_ABI.md; IOS_WIRELESS_SESSION_GATES.md | Reuse design only after target ABI review and licensing; retain real authentication |
| Installation checks | Resolve functions and validate stock instructions and profile again at runtime | deploy/binpatch/wireless_install.py; hook/wireless/stock210_abi.c | Model for our offline fingerprinting and refusal rules |
| Tests | Separate protocol/media/ownership tests from real radio and audio | tests/carplay_lab/; docs/carplay-lab/README.md; wireless/si/build_si_review.py | Build isolated host fixtures first; QEMU does not model actual car peripherals |

Key findings to reproduce, not assume:
- LUKA documents actual wireless operation on supported MHI2Q trains (including owner reports on P5145/P5152). The Dec 4 P5087 capture includes media and audio focus; physical microphone/calls, multi-phone and takeover have separate acceptance items.
- Current stock210 design extends the original receiver, not an old replacement-AirPlay-280 install. The feature bit alone did not establish wireless pairing. Modern iOS needs the correct authenticated pairing and encrypted non-USB control/media path. Use real authorized hardware/credentials, not test identity in production.
- Wireless SI detection varies even between MHI2Q builds. A single receiver version string cannot identify binary layout; upstream uses exported symbols and unique instruction signatures plus runtime checks.
- Upstream modified its Marvell driver timing/reordering, local AP and firewall configuration. It retains stock SDIO and io-pkt. Wi-Fi 2.4 GHz can work on that unit; actual Delphi radio, AP capability, coexistence, bandwidth and latency are unknown. Do not copy RF configuration, Qualcomm audio patches, display patches or broad firewall changes.
- Refer to the current completion ledger, not superseded experiment commands. Review any code involving pairing, secrets and SDK provenance before reuse.

### DELPHI: the most relevant compatibility starting point

The P2037 NAR beta is a second-screen patch, **not wireless CarPlay**. Its profile includes NAR HMI `HMI_AU_MIB2_H_NAR_G21_C10_181600`, two application variants, AirPlay 210.81 and seven stock file fingerprints:

| Stock path (relative to MMX root) | Why inspect on ER target |
|---|---|
| /mnt/app/eso/lib/libairplay.so | Receiver symbols, ABI, session lifecycle |
| /mnt/app/eso/bin/apps/dio_manager | Stock receiver host and dynamic dependencies |
| /mnt/app/eso/bin/apps/dmdt | Display-manager observations |
| /mnt/app/armle/lib/libnvss_video.so | Video decoder/output interface, relevant to digital cluster only |
| /etc/eso/production/smartphone_integrator.json | Stock launch configuration and SI ownership |
| /etc/eso/production/dio_manager.json | Transport/session settings |
| /etc/eso/production/displaymanager.json | Actual display and compositor layout |

Inspect `profiles/mhs2-us-au-p2037-mu0185.json`, `PAYLOAD-PROVENANCE.md`, `scripts/preflight.sh`, `scripts/install.sh`, `scripts/uninstall.sh`, `src/hook/mhs2_altscreen.c`, `src/hook/core/`, `src/renderer/mhs2_vc_render.c`, `test/package.test.cjs` and `build.sh`.

Mechanism: the beta assumes an existing authorized engineering SD/shell runner. The default SD entry calls read-only preflight and checks known stock lengths/checksums. It deploys its own hook, renderer, launcher and watcher, then changes the CarPlay launcher entry in SI JSON to invoke its wrapper. It backs up that JSON and has a restoration script. The receiver hook extends alternate-display negotiation and session lifecycle, while a separate renderer handles the cluster video. Five candidate functions in its profile: AirPlayReceiverSessionSetup, AirPlayReceiverSessionStart, AirPlayReceiverSessionTearDown, AirPlayReceiverSessionPlatformControl, AirPlayReceiverSessionControl. The profile includes entry instructions for those functions; matching prologues alone cannot prove equivalent semantics or complete ABI compatibility. The actual live display mapping is an open question.

The candidate's display context/layer and resolution are for a digital cluster and must not be copied to our monochrome cluster. The beta includes upstream J-ALT r60-derived prebuilt binaries; build provenance and exact source-to-binary reproducibility must be reviewed. Its installer verifies stock files but does not constitute a complete flash recovery plan. Review partial failure, backup integrity, payload integrity and teardown behavior; do not execute or relax its guards. The author explicitly seeks full ER P2035 and P1242 archives for comparison. No ER compatibility is established.

### J-ALT: independent reference vehicle for second display

Read README, STATUS, docs/evidence.md, mu0678/firmware.md and TRACE-001, 005–015, 018 as applicable. Its documented reference is P3241/MU0678 with digital cluster 8W5920790C. Main video is stream 110; optional second screen is stream 111. It negotiates an extra screen, forwards its H.264 frames to a separate process and uses the native Nvidia display stack. Separate renderer ownership avoids teardown hangs. The documented vehicle proof applies only to that particular Harman/cluster combination. HUD work has unresolved lifecycle problems; this is not evidence that the owner's 9S5 cluster accepts video. DELPHI borrows this code, not a separate working vehicle test.

### KAM: semantic guidance rather than video

Read `docs/architecture.md`, `docs/INDEX.md`, `docs/rgd/rgd-activation.md`, `docs/rgd/bap-fctids.md`, `docs/hook/iap2-interception.md`, `docs/hook/integration-seam.md`, `docs/rgd/lane-guidance.md`, `docs/cluster/compositing.md`, and the corresponding tests under tests/.
Its C hook lives in DIO and passes navigation state to the Java HMI over an internal bus. The HMI integrates native maneuver state and BAP/HUD presentation, with an optional separate overlay renderer. The reference Java classes, BAP function IDs, display contexts, glyphs and DSI APIs are not MHS2 specifications. Extract abstract maneuver/event models and lifecycle tests; map to Delphi Java/HMI and the actual cluster using target data. The monochrome goal is semantic navigation, not porting a 3D renderer. Confirm the cluster can display OEM native navigation prompts and that navigation ownership is restored when the phone disconnects. Do not fabricate CAN traffic or inject messages directly into the instrument cluster as a shortcut.

### J-WCP: evidence-first reverse engineering

Read STATUS.md, docs/wireless-carplay-architecture.md, docs/binaries.md, docs/bluetooth.md, docs/iap2.md, docs/wifi.md, docs/airplay.md, docs/disproven.md and traces/README.md. The project identifies stock USB control/USB IP transport and a prospective BT/WLAN path. It records unresolved links among Bluetooth endpoints, DIO resource manager, mDNS binding, AirPlay interface and same-phone correlation. No end-to-end wireless result is claimed at the pin. Use the tracing methodology and negative evidence to avoid repeating failed assumptions. Names such as carplay0, uap0 and /dev/ipod0 are MHI2 observations until confirmed on Delphi.

### CONGO: Delphi platform anatomy only

Read the README and statically review audimib.sh for platform layout and access assumptions. The project investigates missing navigation binaries/data and HMI Java classes on NAR builds, deployment under /mnt/app/navigation and /mnt/app/eso/hmi/lsd/jars, RCC/MMX separation and persistence. It also contains entitlement and navigation patches; those are outside this project's scope. Do not run its scripts, copy patched binaries, import entitlement files or distribute extracted OEM material. Its 1242 author-reported navigation result is not CarPlay evidence.

## 4. Gap matrix for the actual unit

| Question | Existing evidence | Need to establish |
|---|---|---|
| Wired ASI works? | Historical USB retrofit and named adaptations only | Fresh 5F identity, authorized feature status, known-good USB cable/iPhone connection and usable MMI/audio |
| AirPlay 210.81? | NAR P2037 yes, Harman references yes | Version, ELF class/endian/machine, dependencies, SHA-256, exported symbols and internal ABI for P0470 and separately P2035 |
| Same SI lifecycle? | Reference SI JSON/wrapper evidence | Delphi process tree, launch config, DIO ownership, admission, USB recovery |
| BT RFCOMM and existing MFi? | Harman architecture | Actual chipset/driver/services, factory legitimate authentication path, supported transport |
| WLAN AP? | Reference MHI2Q radio; family-level documentation insufficient | Exact HW revision, RF/driver/AP mode, security, local IP, discovery, throughput and coexistence |
| RGI on 9S5? | BAP/HMI reference on MHI2Q | Actual cluster ID/PR and supported OEM navigation state, target HMI/DSI/BAP mapping |
| SD engineering access? | Delphi beta assumes existing runner | Owner-provided legitimate access; verified benign read-only method on target |
| Recovery? | Upstream config rollback only | Target-specific recovery route, complete affected-file backup and tested failure handling |

No cross-flash, no copying NAR config, no hardcoded foreign offsets, no assumption that firmware P2035 is an officially supported update for the installed hardware. Firmware availability/compatibility is a separate investigation.

## 5. Work packages for Codex

Follow AGENTS.md. Keep the existing Python 3.11+/uv/Textual diagnostic stack unchanged unless evidence justifies a small tested extension. Existing UDS read paths must remain in DiagnosticLink, with no new automated reads/writes. Do not turn firmware analysis into an OBD flash mechanism.

### A — Baseline and evidence intake

- Read AGENTS.md, README.md, docs/CODEX_VERIFY.md, docs/SOURCES.md, docs/ARCHITECTURE.md, docs/LIBRARY.md and both data JSON files. Inspect existing local captures with CLI list/inspect/library, keeping raw values private. Run existing baseline tests, Ruff, simulator collect and build. Record failures separately.
- Locate owner-provided lawful archives and exact versions, starting with P0470/MU0191; compare P2035/MU0235 and NAR P2037/MU0185, optionally both P1242 regional variants. Record archive provenance, sizes, SHA-256 and extraction status. Missing archive is a blocker for target binary claims, not for offline scaffolding.
- Fetch pinned external repositories into a private untracked workspace, record commit and license, and establish an evidence index with exact file/symbol/test locators. Do not execute upstream shell scripts or binaries. Audit file extraction for traversal, symlinks, archive bombs and overwrite risks.
- Determine legitimate wired ASI prerequisites, consult current named adaptation evidence, and reconcile failures; no new license/activation bypasses or blind DID mapping.

### B — Offline analysis MVP (implement now)

Proposed new `research/mhs2_carplay/` subtree, separate from runtime diagnostics; adapt to repository conventions after review. Keep tooling Python and dependency-light. Suggested layout:
- `README.md`, `sources.json` (pinned URL/commit/license/access/lineage), `schemas/`, `profiles/` (synthetic or redistributable metadata only), `tools/`, `tests/`.
- External private workspace passed explicitly by path; no real captures/firmware/keys in Git.
- CLI/tool commands or equivalents: `inventory` (SHA-256, sizes, types and release metadata); `elf-info` (ELF machine/class/endianness, needed libs, symbols, build IDs); `compare` (component correspondence, symbols/size, evidence-backed function comparisons); `profile-check` (exact fingerprint, reject unknown/missing/multiple candidates); `report` (JSON and readable markdown, no actual writes).
- Inputs immutable, reports reproducible and deterministic. Unknown fields null; do not silently substitute donor values. Validate JSON schema. Synthetic fixtures exercise different firmware, absent/malformed/truncated ELF, duplicate signatures, mismatching hashes, wrong region/architecture, unexpected paths and unavailable toolchains.
- Derive a component map of stock AirPlay, DIO, SI, Bluetooth, iAP2, WLAN/AP, mDNS, display/HMI and audio. Enumerate imports/exports with readelf/objdump or Ghidra headless; record tool versions and command lines. Extract only authorized local data. Identify function matches with symbols, call graph, instruction shape, type/layout and xrefs, not byte similarity alone.
- Produce a version-specific compatibility report with statuses: unknown, source-reported, static-supported, host-tested, emulated, bench-tested, vehicle-tested, disproven. Record each claim's scope, input fingerprint, source locator, method, result, confidence/limitations and next experiment. Do not modify dictionary write permissions.

### C — Host prototype and comparison experiments

- Define clean interfaces for bootstrap transport, Wi-Fi/discovery, native SI lifecycle, receiver readiness, authentic MFi provider, media and semantic guidance. Keep pure iAP2/state-machine logic isolated from platform-specific adapters. Prefer reusing audited upstream GPL code where appropriate with required notices, or independently implemented contracts when compatibility/licensing prevents reuse.
- Implement host-only synthetic tests for connection state, timeout, malformed frames, duplicate/reordered callbacks, identity binding, disconnect/reconnect, single owner, stale generation and wired priority. Use mocked authorized authentication interfaces, clearly labeled test-only; never export test secrets/identities to a production build.
- Compare native SI/DIO and AirPlay functions, structures and lifecycle; produce a target match/mismatch table. If authorized QNX SDK/toolchain exists, build a minimal no-op or observation-only ABI fixture in an isolated environment, then test on QEMU where feasible. No live injection. Record QEMU limits (OEM MFi, radio, audio, graphics, cluster, real suspend behavior).
- For semantic guidance, implement a host model and replay synthetic maneuver events, including distance, turn, lane, end, cancel, phone loss, stale/invalid events. Reconcile native HMI/BAP support before designing any target-specific adapter.

### D — Target hardware gates (prepare plans, do not execute by default)

1. Owner-supervised parked read-only collection. Use existing CLI only for OBD and current profile. No unknown DID sweep. Obtain actual 5F HW/SW/ASAM, stock ASI state, wired CarPlay status and cluster identity through legitimate read access. If engineering shell access is already established, design read-only inventory of files/processes/interfaces; do not run downloaded scripts or establish access by exploiting the unit.
2. If exact target firmware, recovery route and baseline are established, propose a separately reviewed minimal observation-only target experiment for owner approval. Do not mount writable partitions or replace binaries in this task.
3. Measure radio viability and establish stock authentication and SI ownership before deciding whether native wireless is feasible. If radio/authorized access unavailable, record no-go and compare a conventional external wired-to-wireless adapter as fallback.
4. Only after separately approved bench development: demonstrate authenticated discovery, connection, stock MMI picture/audio, calls/mic, USB fallback, single owner, reconnect, sleep/wake, fault and recovery. No road testing; parked or isolated spare unit with stable power. Navigation presentation must never obscure warnings or degrade OEM functions.
5. Design version-locked packaging and rollback as a separate review: SHA-256, exact identity, allowlist, dry run, atomic backup verification, fail closed, interruption recovery, disable marker, restoration test. A partial UDS snapshot is not a flash backup. No firmware package or live-writing feature in the initial pull request.

## 6. Deliverables and acceptance

First working increment must include:
- documented baseline and pinned sources with verified file/commit references;
- working offline inventory/comparison/profile-validation code, tests and synthetic fixtures;
- target matrix, exact missing artifacts and explicit scope of claims;
- a dependency/ABI map and design for native wireless, not a promise of successful port;
- separate semantic-guidance feasibility plan; no Virtual Cockpit assumption;
- reproducible commands, actual test results, local report and proposed next safe experiment.

Existing regressions:
```sh
uv sync --locked --dev
uv run --locked pytest -q
uv run --locked ruff check audi_workbench tests
uv run --locked audi-a4-patcher --data-dir ./demo-carplay-research --demo collect
uv build
```
Run additional research-tool tests and lint explicitly. Ensure neither existing CLI defaults nor dictionary permissions changed. Do not commit generated sensitive files, real VIN/serials, captures, phone identifiers, location, credentials, proprietary SDK/firmware, OEM binaries or patches of uncertain provenance. Do not claim test execution if unavailable.

## 7. Ready-to-paste Codex task

```text
Implement the first offline engineering increment for native CarPlay on my Audi
Delphi MHS2 in AudiA4Patcher. Start by reading AGENTS.md and
docs/MHS2_CARPLAY_RESEARCH.md in full, then CODEX_VERIFY.md and the existing
library/dictionary. Preserve local changes. Use the pinned repositories and
re-verify their original source, tests, lineage and compatibility; do not merely
repeat the handoff's claims. Check current local captures and firmware assets
before choosing the target. Historical installed identity is P0470/MU0191,
not P2035; NAR P2037/MU0185 is a donor, never an install target.

Execute work packages A and B now: baseline tests, private source intake,
firmware inventory, deterministic binary comparison/profile validator,
synthetic tests, evidence report. Then implement the host-only C prototype
where feasible, with a separation between portable protocol/state logic and
Delphi-specific adapters. Use upstream code only after checking licensing and
provenance. Where actual firmware or a toolchain is missing, complete the
runnable offline tools and synthetic tests, document exactly what is missing
and do not invent signatures or claim target compatibility. Update the plan
based on the actual source and negative evidence.

Primary goal: functioning licensed wired ASI baseline, then native wireless
CarPlay on factory radio with authentic authentication and a single native
SI-owned DIO lifecycle. Secondary goal: semantic navigation on the monochrome
9S5 cluster using supported native HMI/BAP, not video projection. Keep full
AltScreen as independent research.

No vehicle writes, resets, flash, license changes, authentication bypasses,
downloaded installers, unsafe security-access probing or new automatic reads.
Do not defeat current transport/write guards. No proprietary inputs or private
vehicle data in Git. Use English for project files, uv for Python, and run all
existing and new tests. Work on a dedicated branch and make reviewable commits;
do not merge or deploy. Deliver concrete code plus evidence/compatibility
reports, reproducible commands, test results, blockers, and the next
owner-supervised read-only/bench experiment with acceptance and stop criteria.
```
