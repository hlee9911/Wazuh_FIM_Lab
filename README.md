# File Integrity Monitoring with Wazuh

This project explores how File Integrity Monitoring (FIM) can be used
to detect and investigate file system changes using Wazuh.

I deployed a centralized Wazuh server and configured an Ubuntu
endpoint within a virtualized lab environment. I conducted six
controlled experiments to evaluate file change detection, monitoring
coverage, and the timing differences between real-time and scheduled
monitoring.

The project provided hands-on experience in Linux administration,
endpoint security monitoring, log analysis, and technical documentation.

## Lab Environment

| Component | Specification |
|-----------|---------------|
| Virtualization Platform | Oracle VirtualBox |
| Wazuh Server | Wazuh 5.0.0 |
| Server Operating System | Amazon Linux 2023 |
| Monitored Endpoint | Ubuntu 26.04.1 LTS |
| Wazuh Agent | 5.0.0 |
| Network Configuration | Host-only Network |
| Monitoring Capability | File Integrity Monitoring (FIM) |
| Hash Verification | SHA-256 |

The Wazuh server hosted the manager, indexer, and dashboard.
The Ubuntu endpoint ran the Wazuh agent and served as the testing
environment for all six experiments.

![Wazuh Agent Status](evidence/figure-02-agent-status.png)

*Figure 1. Wazuh dashboard showing both agents in an active state.*

## Experiments and Results Summary

| # | Experiment | Result |
|---|------------|--------|
| 1 | File Creation | Wazuh detected file creation and recorded the correct SHA-256 hash. |
| 2 | File Modification | Wazuh detected a one-character modification despite an unchanged file size. |
| 3 | File Deletion | Wazuh detected deletion and retained the last known SHA-256 hash. |
| 4 | Unmonitored Directory | No matching finding appeared during the observation period. |
| 5 | Real-Time vs. Scheduled Monitoring | Median timestamp gaps were 2 seconds and 506 seconds, respectively. |
| 6 | Scheduled Scan Timing | Three files created at different times were detected during the same scan cycle. |

## Key Findings

- SHA-256 hashes helped identify content changes even when file
  sizes remained unchanged.
- Real-time monitoring produced shorter timestamp gaps across all
  three paired trials.
- Scheduled monitoring grouped multiple file changes under the
  same finding timestamp.

![Monitoring Comparison](evidence/figure-11-six-findings.png)

*Figure 2. Three real-time findings followed by three scheduled
findings sharing the same timestamp.*

**Limitation:** Timing measurements are approximate due to
unsynchronized clocks and do not represent the time required for
findings to become visible on the dashboard.

## Lessons Learned

- Accurate file integrity monitoring depends on properly configured
  monitoring paths and scan intervals.
- Security findings require further investigation before determining
  whether an activity is malicious or authorized.
- Clock synchronization and consistent timestamp collection are
  essential for evaluating detection performance.

Future improvements include conducting additional trials across
multiple scan cycles and measuring dashboard visibility time.

## Documentation

- [Full Technical Report](Wazuh-FIM-Technical-Report.pdf)
- [Supporting Screenshots](evidence/)
