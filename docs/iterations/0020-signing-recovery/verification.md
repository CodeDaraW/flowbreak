# Verification

Environment: macOS 27.2.1 (26B131), Apple Silicon. Recovery work started on 2026-12-31 local time; original rejection occurred on 2026-12-30 at 23:37.

| Check | Actual | Result |
|---|---|---|
| Installed-app rejection | amfid reports "The signature on the file is invalid"; syspolicyd reports successful movement of org.flowbreak.app to Trash | Confirmed |
| Retained build integrity | Unsandboxed codesign --verify --deep --strict --verbose=2 succeeds | PASS for retained build |
| Retained build trust | spctl --assess --type execute --verbose=4 returns CSSMERR_TP_CERT_REVOKED | FAIL; recovery required |
| Original certificate dates | September 2026 to September 2027; the observed error is revocation, not expiration | Confirmed |
| Data backup | Two Application Support files copied and SHA-256 hashes recorded in ignored backup manifest | PASS |
| Settings backup | defaults export org.flowbreak.app exits 0; exported plist hash recorded | PASS |
| Replacement certificate | Xcode Manage Certificates confirms the old identity is Revoked; a new Apple Development certificate was created in the existing Personal Team. CLI confirms the same TeamIdentifier; normal security verify-cert -p codeSign -R ocsp exits 0 | PASS under normal system policy |
| Recovery make check before remote integration | Final unsandboxed run exits 0; 12 requirements, 17 iterations, 199 bilingual keys; 50 core + 6 macOS tests; BUILD SUCCEEDED | PASS |
| Signed installation | Explicit replacement identity used; actual embedded certificate fingerprint matches it; strict codesign succeeds; all three installed executable hashes match the build; bundle ID and team preserved | PASS |
| Automatic signing selection | bash -n scripts/sign.sh exits 0; script signs an isolated app copy without FLOWBREAK_SIGNING_IDENTITY; extracted leaf certificate matches the replacement identity | PASS |
| Installed startup | Normal open of /Applications/FlowBreak.app exits 0; a second open exits 0; final pgrep and ps identify exactly one process running from the installed path | PASS |
| Startup security logs | Logs since installation show the new installed-app scan and provenance records; no signature rejection or movement to Trash in the queried interval | PASS for observed startup |
| Settings preservation | defaults export after real startup: every original preference key has the same value, including all explicitly saved product settings | PASS |
| Data preservation | Version-1 snapshot remains readable; history has 997 unchanged original records in their original order and 3 newly generated records at inspection, totaling the existing 1000-record cap | PASS under existing retention behavior |
| Native interface | Actual left-click of the app's status item opens the main panel; screenshot captured successfully and visually inspected by both agents; complete Simplified Chinese interface shows active timing and all expected primary controls with no error notice | PASS |
| Final preservation | All original preference keys unchanged; snapshot version 1 readable; 997 unchanged old history entries plus 3 new entries at the existing 1000-entry cap; installed signature and all executable hashes still valid | PASS |
| Focus/login-item scope | Existing settings and bundle/team preserved; no DND toggle, login-item toggle, logout or reboot performed | Not separately reaccepted in this recovery |
| Recovery documents before remote integration | python3 scripts/check_docs.py reports 12 requirements, 17 iterations, 199 bilingual keys; git diff --check exits 0 | PASS |

The original installed bundle cannot be inspected directly after the system moved it to Trash; filesystem access to Trash is denied by macOS privacy controls. The retained build has the same bundle and team identity reported in the rejection logs, but its integrity result does not prove the removed installed bundle was byte-identical. No specific XProtect malware family was identified in the queried rejection interval. No security protections or trust policies were changed.

Startup acceptance uses actual native operation and image inspection in addition to compilation and integrity checks. Full current Focus-filter activation and subsequent-login behavior remain outside this recovery's observed acceptance.

Initial make check inside the execution sandbox failed with SwiftPM sandbox_apply: Operation not permitted. The first unsandboxed run passed all 56 tests but Xcode could not load IDESimulatorFoundation because the installed CoreSimulator framework was missing. Native inspection observed Xcode's first-launch system component installation already started by the user. After the missing component appeared, the final make check succeeded. No project or package changes were used to bypass either environment issue.

The additional certificate evaluation requesting a mandatory positive OCSP response (-R require) returned RevocationResponseRequired for the new certificate. Normal codeSign evaluation with OCSP passed. No system trust policy was altered. The newly signed developer build's spctl distribution assessment returns generic rejected (exit 3), with no CERT_REVOKED error; this is not recorded as a Gatekeeper assessment pass. Actual installed startup remains the acceptance check. Distribution notarization remains unconfigured.

The system identity listing kept the old development certificate with a CSSMERR_TP_CERT_REVOKED suffix. scripts/sign.sh previously included that line as a candidate. Automatic selection now matches complete development-identity lines ending at the closing quote, excluding trailing certificate errors. This prevents a revoked identity from being counted as another available development identity; it does not replace trust evaluation.

After the signing-script change, final make check again exited 0, with all 56 tests and BUILD SUCCEEDED. The full command output is retained in the ignored recovery workspace as final-make-check.log. Automatic signing was verified on a separate disposable application copy; the installed application was not modified by that verification.

The full pre-recovery 1000-record history, original snapshot and preference export remain in the ignored backup directory. Normal application startup resumes checkpointing and the existing retention rule; newly generated records replace the oldest history entries at the 1000-record cap. No snapshot or preference restoration/import was needed, and no defaults were reset.

Initial native-tool selection by the application path stalled without a returned state. That tool timeout was not treated as an application startup result. The native inspection agent then used normal macOS open and checked the process, followed by a second open to request the menu-bar dashboard.

## Native interface evidence and corrected intermediate observation

The CUA inventory omitted this LSUIElement app, and bundle-ID selection was ambiguous because multiple local builds share the same identifier. Path selection stalled, so the native agent used public macOS accessibility, window-list APIs and normal mouse input without changing permissions or product code.

An intermediate sample reported the popover at x=-606 on a 1512x982 screen. That sample and a failed screenshot did not establish that the stable panel was off-screen. Subsequent inspection found the actual status item at (1133, 4.5), size 33.5x24, and the hidden panel at (941, 28), size 416x676. No checked menu-bar management app was found. The earlier off-screen interpretation was withdrawn.

Final verification ran within one invocation: confirm no displayed panel, read the app's current AX item bounds, perform a real left-click at its center, then sample visible windows. At 0.106 seconds the frontmost application was FlowBreak and window 265249 was completely on-screen at (941, 28, 416, 676). A screenshot at approximately 0.4 seconds exited 0 and produced the ignored main-panel.png. The image shows "正在计时", eye and movement accumulation of 11:58, the expected rest/mode/settings/quit controls and no error notice. Both the native agent and primary agent inspected the image.

At approximately 2.464 seconds a chat application became frontmost and the transient popover closed, explaining why later queries often found no window. This is the existing dismissal behavior, not evidence of a persistent display defect. No dashboard positioning or product UI code was changed. The app remains running; a transient panel may close normally when another application becomes active.

Final evidence and complete backups are in the ignored workspaces/signing-recovery/20261231-004640 directory, including main-panel.png, final-preservation.json, the original preference export, both original data files, final-make-check.log and installed-startup-security.log. No runtime evidence, certificate material or generated binaries were added to Git.

## Integration before commit and push

Live remote verification showed origin/main was three commits ahead of the original local base, adding hosted-build, DMG and release-acceptance work in iterations 0017–0019. The local recovery commit is rebased onto those updates; this unpublished iteration is renumbered to 0020. Requirement mappings retain the remote implementation and verification entries and add the recovery evidence. The remote Swift 6.1 snapshot-validation compilation fix remains included.

Integrated-tree make check exits 0: 12 requirements, 20 iterations, 199 bilingual keys, 50 core + 6 macOS tests and BUILD SUCCEEDED. Output stays in the ignored integrated-make-check.log. Remote release scripts, workflow, README files and the snapshot-validation fix have no changes from origin/main. The installed application, its certificate and user data were not replaced during this Git integration.
