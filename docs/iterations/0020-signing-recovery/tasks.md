# Tasks

- [x] R1 Diagnose rejection: installed-app amfid and syspolicyd logs; retained build fails Gatekeeper with CSSMERR_TP_CERT_REVOKED (FB-001).
- [x] R2 Back up both persisted data files and export existing preferences before launching any replacement (FB-010, FB-011).
- [x] R3 Obtain a replacement development certificate in the same team; normal codeSign verification passes (FB-001, FB-007).
- [x] R3a Exclude certificate-error identity lines from scripts/sign.sh automatic selection (FB-001, FB-012).
- [x] R4a Run make check: 50 core tests, 6 macOS tests and application build pass (FB-001, FB-012).
- [x] R4b Explicitly sign the new build (FB-001, FB-012).
- [x] R5 Install with the existing bundle ID, verify signatures and executable hashes (FB-001, FB-010).
- [x] R6a Verify installed process startup, startup security logs, unchanged preference values and readable persisted data (FB-001, FB-010, FB-011).
- [x] R6b Inspect the actual native main panel and record the limits of this recovery check for Focus/login items (FB-001, FB-007, FB-011).
- [x] R7 Finalize command results, platform limits and iteration status; python3 scripts/check_docs.py and git diff --check pass (FB-012).
- [x] R8 Integrate the three newer remote main commits, renumber this unpublished iteration to 0020, preserve release mappings and run make check on the integrated tree: 20 iterations, 56 tests and BUILD SUCCEEDED (FB-012).
