# Task 3 – DNS Investigation Finding

During Task 3, I reviewed DNS activity associated with device `10.10.5.21`, identified as `HQ-SRV-RPT01`, a static reporting server at the Kolhapur head office.

The device queried `cloudsync-backup.example` 1,063 times between 21 November 2026, 01:11:41 and 02:35:17 IST.

The longest DNS query was 151 characters, and all the queries originated from this single device.

The subdomains contained long, encoded-looking labels and sequential counters, unlike ordinary browsing activity.

The asset records identified the device as a statically assigned reporting server, and I found no approved change explaining the unusual pattern.

This activity raises concern about possible DNS tunneling or data exfiltration, although further investigation is needed to confirm the cause.

My recommended next steps are to review the server's scheduled tasks, running processes, backup scripts, and relevant network logs with the security team.

I would also recommend reviewing whether the domain should be blocked, after checking for any impact on legitimate services, and documenting the findings.
