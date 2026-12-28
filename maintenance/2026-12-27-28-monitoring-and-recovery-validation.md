# December 27–28, 2026 — Monitoring and Recovery Validation

## Summary

Completed the next homelab maintenance milestone: automated health checks, notification validation, refreshed encrypted backups and a controlled application recovery exercise. Production service availability was verified after the exercise.

## Control evidence

| Control | Result |
|---|---|
| Scheduled disk health tests | Configured; first automatic short test completed successfully |
| Monitoring notifications | Test delivery and both DOWN/UP notifications received |
| Local name resolution | Previously stale records no longer observed |
| Independent encrypted recovery copies | Integrity and independent decryption verified |
| PostgreSQL recovery | Physical recovery and fresh logical restoration passed; row counts matched across 241 tables |
| Application recovery | Existing application logins, MFA, federated sign-in, expected identity/role and administrator fallback tested |
| Recovery environment isolation | Positive access checks and 17 representative negative connection tests passed |
| Cleanup | Temporary recovery resources removed and production services verified |

## Lessons and limitations

A readable backup is not equivalent to a successful restore. Integrity, decryption, database restoration and authentication/authorization were independently tested. Row-count comparisons are not field-by-field equality checks.

Application recovery was exercised in a separate test environment on the existing host, not replacement hardware. Full machine-loss recovery and restored Docker environment management were outside this exercise's scope. The inactive application was not started. Internal monitoring cannot independently report a complete host outage.

Future work includes continued hardware observation, the first scheduled extended-test result, secure recovery-material handling, endpoint protection review, SSH authentication hardening, private remote administration and trusted HTTPS. No new public access was introduced.

This public portfolio record summarizes control outcomes only. Detailed operational evidence and security findings are maintained privately.
