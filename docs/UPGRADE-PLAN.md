# 986 Windows Utility — Upgrade Plan

Status: PROPOSED (plan only; no feature code in this change)
Baseline: v0.8.2 at `642ce61`
Date: 2026-12-25

## Goal

Move from a mature 0.8.x utility to a trustworthy v1.0 platform without breaking the Never-Lock User contract: every active tweak stays a one-shot, user-editable preference with Detect → Snapshot → Apply → Verify → Undo → Verify Undo.

## P0 — Release integrity (immediate)

1. Publish v0.8.2 tag/release from exact main; verify ZIP, SHA256SUMS, `releases/latest`, and bootstrap/update path serve 0.8.2.
2. Physical Windows validation debt from v0.8.2: Doctor success/failure exit codes, Storage side-by-side DLL update with Explorer loaded, same-version bootstrap repair, registration migration without Explorer restart. Record evidence; fix-forward as v0.8.3 if any gate fails. Never rewrite the v0.8.2 tag.
3. Release checklist automation: fail if README/ROADMAP/CHANGELOG claim a version newer than latest release; fail if tag, `$Version`, and changelog disagree.

Acceptance: latest release = code version; checksum independently verified; physical evidence recorded or explicit owner waiver per release.

## P1 — CI and supply-chain hardening (v0.8.3–v0.9.0)

1. Pin all GitHub Actions to full commit SHAs; add Dependabot for actions.
2. Add PSScriptAnalyzer with a checked-in ruleset; scheduled weekly CI; Windows version/build matrix where runners allow.
3. Convert key static contract tests into functional tests: tweak Apply/Verify/Undo on disposable Windows profiles, snapshot restore exactness, Doctor child exit-code propagation, bootstrap checksum failure closed.
4. Release provenance: GitHub artifact attestations/SBOM for ZIP and native binaries; publish per-file hashes for EXE/DLL payloads.
5. Code-signing decision: evaluate SignPath/OSS signing or commercial cert; until signed, document SmartScreen expectations honestly.

Acceptance: no floating action tags; analyzer clean or waived with reasons; provenance verifiable from release page.

## P1 — Least privilege (v0.9.0)

1. Run GUI and HKCU tweaks unelevated by default.
2. Elevate only bounded operations: Doctor repair, restore point, machine-scope actions; show exact command/effect before elevation.
3. Audit every registry/service/task path for HKLM/Policy use; legacy Policy tweaks remain Undo-only.
4. Add tests proving normal Apply/Undo succeeds as standard user.

Acceptance: standard-user end-to-end tweak flow; elevation prompts only for named repair actions.

## P2 — Compatibility and recovery (v0.9.x)

1. Compatibility matrix: Windows 10/11 builds, ARM64 stance, PowerShell 5.1 vs 7, Explorer shell variations, display scaling.
2. Disaster recovery: export/import snapshots and settings, repair install, clean uninstall that removes registration/shortcuts but preserves user data unless explicitly purged.
3. Update safety: staged rollout option, rollback to previous verified release, loaded-DLL deferral state visible in UI.
4. Accessibility/localisation pass: keyboard navigation, screen-reader labels, high contrast, Malay/English UI decision.

Acceptance: matrix published; uninstall leaves no shell registration; rollback drill verified on physical Windows.

## P2 — Product depth (only after P0/P1)

Candidate, each behind safety contract and physical gate:
- Tweak Intelligence diff export and before/after report.
- Storage Intelligence duplicate/large-file review with explicit, reversible actions only; no automatic deletion.
- Doctor guided repair plans with dry-run and post-repair verification.
- Profile sharing as signed, selection-only JSON with import preview.

Explicit non-goals: policy enforcement, watchdog re-apply, telemetry by default, automatic deletion, driver/EDID hacks, forced Explorer restart.

## v1.0 gate

- Signed or formally waived signing with provenance and SBOM.
- Compatibility matrix + physical validation evidence for shell/registry/update paths.
- Least-privilege default proven.
- Rollback/uninstall drills pass.
- Docs, changelog, roadmap and latest release agree.
- Security policy, support window and deprecation policy published.

## Sequencing

1. v0.8.2 release + physical validation debt.
2. v0.8.3 CI/supply-chain hardening.
3. v0.9.0 least privilege + functional tests.
4. v0.9.x compatibility/recovery/accessibility.
5. v1.0 only when gate above passes; feature depth does not substitute for trust gates.
