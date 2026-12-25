# Hardware Availability Incident and Provisional Recovery

**Dates:** December 20–21, 2026 (Central time)  
**Status:** Host startup and container recovery verified; root cause and long-term stability unresolved. Planned shutdown until the next maintenance window.

## Incident and impact

During the December 20 maintenance session, SSH hostname resolution failed. Direct IPv4 reachability and TCP port 22 also failed, and the router no longer listed the server as connected. The Dell Inspiron 3650 was powered but unresponsive at its local console.

Restart attempts produced intermittent network presence, display corruption and eventually no visible POST or display output. Fans continued running. The planned software maintenance was postponed. No production or irreplaceable family data was hosted on this experimental lab.

## Evidence and timeline

All dates and times below use Central Standard Time; the journal timestamps were UTC.

| Time | Evidence |
|---|---|
| Dec 17, 2:08 p.m. | DHCP lease renewed normally. |
| Dec 17, 2:10 p.m. | Routine system activity collection completed successfully. |
| Dec 17, 2:17 p.m. | Last recorded activity in the original boot: routine hourly cron execution completed. No fatal error or orderly shutdown appears in the final journal excerpt. |
| Dec 20, 3:45–3:51 a.m. | A restart reached Ubuntu and Docker initialization. The journal then stopped recording. Host reachability remained unreliable during troubleshooting. |
| Dec 21, 7:21 a.m. | Successful Ubuntu boot with both memory modules reinstalled and the original disk reconnected. |
| Dec 21, 7:30 a.m. | SSH, memory capacity, SMART health, container state and failed system units checked. |

The original journal provides a last-known-recorded activity time, not an exact failure time or a measured outage duration. Earlier firewall blocks relate to network troubleshooting on December 14; the reviewed excerpts do not establish malicious activity or a relationship to this incident.

## Hardware isolation and diagnostics

The system was disconnected from AC power between maintenance sessions. A basic power supply self-test showed a green indicator and spinning fans; this does not conclusively rule out intermittent power issues.

The disk was disconnected before RAM isolation. Two matching 8 GB Crucial modules (A and B) were tested using the Dell preboot diagnostics.

| Configuration | Observed result |
|---|---|
| A in DIMM 1, DIMM 2 empty | Initially failed to POST; passed POST and memory testing after reseating. |
| B in DIMM 1, DIMM 2 empty | Passed POST, initial diagnostics and thorough memory test. |
| A in DIMM 1, B in DIMM 2 | Initial diagnostics passed apart from the disconnected disk; thorough memory testing produced severe display corruption and froze. |
| B in DIMM 1, A in DIMM 2 | Initial diagnostics and thorough memory test passed apart from the expected missing-disk finding in initial diagnostics. This configuration was retained. |

The freeze and graphical artifacts occurred in preboot diagnostics with the disk disconnected, making an operating-system-only or disk-only explanation unlikely. Both modules subsequently passed tests; the evidence does not isolate a failed DIMM, slot, memory controller, motherboard, PSU or other specific component. Reseating and reversing module positions preceded recovery. No replacement hardware was purchased, and no permanent repair is claimed.

## Recovery validation

The original disk and wired network connection were restored. The following results were recorded approximately eight minutes after boot:

| Check | Result |
|---|---|
| Ubuntu startup and remote SSH | Successful |
| Installed memory | Both 8 GB modules recognized; 15 GiB reported by Linux |
| SMART overall health | PASSED |
| Most recent logged extended disk self-test (December 11) | Completed without error |
| Authentik server and worker | Running, healthy |
| Uptime Kuma | Running, healthy |
| PostgreSQL and Portainer | Running (no separate application-level test in this session) |
| Failed systemd units | 0 |

The system journal reported an unclean or corrupted previous journal file and replaced it following the forced shutdowns. Firmware warnings also appeared during both the failed-session boot and recovery boot. Neither finding proves the cause of the original freeze. Full application functionality, all six monitor states, data integrity and sustained reliability were not independently revalidated during this short recovery session.

## Risk treatment and next maintenance window

- Shut down gracefully after capturing evidence and keep the host offline between maintenance windows.
- Treat the host as provisionally recovered, not production-ready. Monitor for recurrent freezes, display artifacts and unexpected boot failures.
- Validate current reachability and service health after the next boot; obtain an independent, encrypted recovery copy before making disruptive changes.
- Prioritize the outstanding Portainer security patch identified before this incident. Recheck current stable versions and advisories, then repeat the OAuth, MFA, account/role and local administrator fallback tests after updating.
- Resume the existing firewall exposure review and other open maintenance work only after recovery and patch validation.
- Cloud hosting remains a possible future learning direction; no cloud resources have been deployed.

**Scope update (December 25, 2026):** Family device backups are outside the project scope. This does not change the requirement for independent recovery copies of lab systems.

No application or operating-system upgrades were performed during this incident response.

## Lessons learned

- Distinguish availability incidents from DNS and firewall faults by testing direct connectivity and the physical console.
- Isolate hardware systematically, change one variable at a time where possible, and reproduce failures outside the operating system.
- A passed diagnostic and a brief successful boot are evidence of current function, not proof of permanent repair.
- Preserve timestamps and evidence; report uncertainty and defer unrelated changes until the system is in a known state.
- Monitoring hosted on the system being monitored cannot, by itself, alert or retain new observations when the entire host freezes. Independent monitoring and off-device recovery storage are useful future improvements.

Raw journal output, network addresses, hardware identifiers and credentials are intentionally excluded from this public report.
