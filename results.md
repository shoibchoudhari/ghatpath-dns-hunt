# Task 3: Results

## Top 20 Domains
| Queries | Domain |
| ---: | :--- |
| 24670 | ghatpath.example |
| 22003 | gcl.internal |
| 17483 | fastcdn.example |
| 10333 | avshield.example |
| 8646 | officecloud.example |
| 4232 | jobsbatmya360.example |
| 3706 | typeface.example |
| 2000 | gaonportal.example |
| 1564 | osvendor.example |
| 1564 | cdn-mirror-sync.example |
| 1549 | browsercorp.example |
| 1456 | camvault.example |
| 1352 | hoteltools.example |
| 1115 | osupdates.example |
| 1063 | cloudsync-backup.example |
| 991 | lodgestore.example |
| 782 | rasoi-club.example |
| 744 | sahyapay.example |
| 661 | yogakatta.example |
| 600 | paysetu.example |

## Top 10 Devices
| Queries | IP Address |
| ---: | :--- |
| 2121 | 10.10.2.40 |
| 2118 | 10.10.5.11 |
| 2108 | 10.10.5.12 |
| 2060 | 10.10.2.49 |
| 2035 | 10.10.2.46 |
| 2021 | 10.10.2.42 |
| 1995 | 10.10.2.37 |
| 1994 | 10.10.2.31 |
| 1991 | 10.10.2.39 |
| 1990 | 10.10.2.47 |

## Results After Excluding Known Services
- `jobsbatmya360.example`: 4232 questions, 112 devices, longest name 26
- `gaonportal.example`: 2000 questions, 112 devices, longest name 23
- `cdn-mirror-sync.example`: 1564 questions, 2 devices, longest name 31
- `hoteltools.example`: 1352 questions, 107 devices, longest name 23
- `cloudsync-backup.example`: 1063 questions, 1 devices, longest name 151
- `lodgestore.example`: 991 questions, 105 devices, longest name 23
- `rasoi-club.example`: 782 questions, 108 devices, longest name 23
- `sahyapay.example`: 744 questions, 2 devices, longest name 20
- `yogakatta.example`: 661 questions, 99 devices, longest name 22
- `tax-world.example`: 535 questions, 99 devices, longest name 22
- `print-duniya.example`: 490 questions, 94 devices, longest name 25
- `pravasinfo.example`: 403 questions, 88 devices, longest name 23
- `metrohub.example`: 388 questions, 88 devices, longest name 21
- `dieselduniya.example`: 328 questions, 83 devices, longest name 25
- `pravas-today.example`: 320 questions, 86 devices, longest name 24
- `bankkattamh.example`: 311 questions, 84 devices, longest name 24
- `recipeduniya.example`: 251 questions, 72 devices, longest name 25
- `jobs-bazar.example`: 243 questions, 77 devices, longest name 23
- `phone-net.example`: 231 questions, 72 devices, longest name 22
- `fitnessguide.example`: 217 questions, 70 devices, longest name 25

## Conclusion
During Task 3, device `10.10.5.21` (hostname `HQ-SRV-RPT01`, a static reporting server at the Kolhapur head office) queried `cloudsync-backup.example` 1,063 times, with the longest query reaching 151 characters. All 1,063 queries came from this single device between 2026-11-21 01:11:41 and 2026-11-21 02:35:17 IST, an early-morning window outside normal user hours. Unlike normal browsing such as `yogakatta.example` (99 devices) or the approved `sahyapay.example` partner traffic, the subdomains use long, encoded-looking labels with sequential counters (such as `00000.k7q2.t.cloudsync-backup.example`). Checking `network/assets.csv` shows the address is statically assigned to `HQ-SRV-RPT01` rather than dynamically leased via `network/dhcp_leases.csv`, and no approved change explains this exfiltration-like pattern. This bursty, high-length DNS activity is consistent with DNS tunneling or data exfiltration from a server that handles nightly sales reports. Next, I would isolate `HQ-SRV-RPT01` from the network, inspect its running processes, scheduled tasks, backup scripts, and local files for unauthorized exfiltration tools, and review firewall or proxy logs for companion connections. Finally, I would sinkhole or block `cloudsync-backup.example` at DNS after confirming no critical service impact and document the incident timeline.
