# Iteration 0020: Signing recovery

Status: completed

Source: user-reported macOS malware-blocking dialog on 2026-12-30 and explicit authorization to replace the certificate, rebuild, sign, install and verify startup while preserving data and settings. Work started on 2026-12-31 local time.

Requirements: FB-001, FB-007, FB-010, FB-011, FB-012. This is installation maintenance; timing, persistence formats and UI behavior remain unchanged. The specification clarifies that automatic signing-identity selection excludes identities carrying a certificate-error suffix, while system startup still requires actual verification. Existing decisions: ADR-0005 (Focus filters), ADR-0007 (login item).

| Scope | Acceptance |
|---|---|
| Diagnosis | Record the installed-app security rejection and retained-build certificate assessment |
| Preservation | Back up Application Support data and the org.flowbreak.app preferences before launching a replacement |
| Certificate | Obtain a valid development identity through the configured Apple account; retain the existing team where possible |
| Signing script | Exclude development identities carrying a certificate-error suffix from automatic selection |
| Build and installation | Run make check, sign with the explicit new identity, verify the installed bundle and executable match |
| Startup | Open the installed application through macOS and inspect its actual native interface and security logs |
| Existing settings | Compare exported preference values before and after startup; check data loading and visible settings |

Private backups, certificate metadata and runtime evidence stay in the ignored workspaces/signing-recovery directory. Do not change system security, certificate trust, quarantine flags, user preferences or persisted application data as a workaround. Certificate/account authentication may require user action. macOS 14 and a real logout/reboot are outside this local recovery acceptance.

Before the user-authorized commit and push, refreshing origin/main revealed three newer commits with iterations 0017–0019 for GitHub builds, DMG distribution and release acceptance. This unpublished recovery iteration was renumbered to 0020. Preserve those remote changes and their requirement mappings; validate the integrated tree before pushing the single recovery commit. The existing distribution-signing policy remains separate from local development-certificate recovery.
