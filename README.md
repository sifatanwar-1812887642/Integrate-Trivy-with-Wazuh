# Integrate Trivy with Wazuh

A practical lab demonstrating Trivy vulnerability findings collected by a Windows Wazuh Agent and forwarded to an Ubuntu Wazuh Manager.

## Lab environment

| Component | Details |
|---|---|
| Wazuh Manager | Ubuntu, `10.0.2.6` |
| Scanned endpoint | Windows 11, `10.0.2.15` |
| Network | VirtualBox NAT Network |
| Trivy | `0.76.1` |
| Wazuh Agent | `WazuhSvc` |
| Scan target | `C:\\ClickFixAgent` |

## Verified result

A selected HIGH finding, `CVE-2026-58280`, was forwarded and generated Wazuh rule `100552` (alert level 10) for agent `002`. The validated event was read from `C:\\ProgramData\\Trivy\\vulnerabilities-replay.jsonl`.

## Evidence screenshots

The following 15 original screenshots were extracted from the supplied project report. Click a screenshot to see it at full size.

### 1. Trivy installation and setup

**WinGet package search**

[![WinGet package search](screenshots/01_WinGet_Search.png)](screenshots/01_WinGet_Search.png)

**Trivy installation**

[![Trivy installation](screenshots/02_Trivy_Installation.png)](screenshots/02_Trivy_Installation.png)

**Trivy version verification**

[![Trivy version verification](screenshots/03_Trivy_Version.png)](screenshots/03_Trivy_Version.png)

**Vulnerability database download**

[![Vulnerability database download](screenshots/04_Vulnerability_DB_Download.png)](screenshots/04_Vulnerability_DB_Download.png)

### 2. Vulnerability scanning and findings

**Baseline filesystem scan**

[![Baseline filesystem scan](screenshots/05_Baseline_Scan.png)](screenshots/05_Baseline_Scan.png)

**Baseline vulnerability summary**

[![Baseline vulnerability summary](screenshots/06_Vulnerability_Summary.png)](screenshots/06_Vulnerability_Summary.png)

**Targeted scan of C:\ClickFixAgent**

[![Targeted scan of C:\ClickFixAgent](screenshots/07_Targeted_Scan.png)](screenshots/07_Targeted_Scan.png)

**Per-target vulnerability counts**

[![Per-target vulnerability counts](screenshots/08_Target_Vulnerability_Counts.png)](screenshots/08_Target_Vulnerability_Counts.png)

**Detailed vulnerability table**

[![Detailed vulnerability table](screenshots/09_Detailed_Vulnerability_Table.png)](screenshots/09_Detailed_Vulnerability_Table.png)

**PowerShell vulnerability records**

[![PowerShell vulnerability records](screenshots/10_PowerShell_Vulnerability_Records.png)](screenshots/10_PowerShell_Vulnerability_Records.png)

**Additional HIGH-severity findings**

[![Additional HIGH-severity findings](screenshots/11_Additional_High_Findings.png)](screenshots/11_Additional_High_Findings.png)

### 3. Wazuh integration and alert validation

**Synthetic CRITICAL event — rule test only, not an actual finding**

[![Synthetic CRITICAL event — rule test only, not an actual finding](screenshots/12_Synthetic_Critical_Rule_Test.png)](screenshots/12_Synthetic_Critical_Rule_Test.png)

**Wazuh dashboard alert for rule 100552**

[![Wazuh dashboard alert for rule 100552](screenshots/13_Wazuh_Dashboard_Alert.png)](screenshots/13_Wazuh_Dashboard_Alert.png)

**Expanded Wazuh alert details**

[![Expanded Wazuh alert details](screenshots/14_Expanded_Alert_Details.png)](screenshots/14_Expanded_Alert_Details.png)

**Additional alert details**

[![Additional alert details](screenshots/15_Additional_Alert_Details.png)](screenshots/15_Additional_Alert_Details.png)

## Scope and limitations

- This repository documents Trivy-to-Wazuh integration only.
- The evidence confirms forwarding and alert generation for one selected CVE record.
- It does not prove unattended, continuous scan-to-alert automation.
- The CRITICAL rule test used a synthetic event, not a real vulnerability finding.
- OpenEDR and ELK were not installed or integrated in this project.

## Repository contents

- `docs/technical-report.md` — implementation, validation, results, and limitations.
- `docs/evidence-index.md` — index and original SHA-1 hashes for all 15 screenshots.
- `screenshots/` — original PNG evidence images.
- `configs/windows/wazuh-agent-localfile.xml` — Wazuh Agent log collection snippet.
- `configs/wazuh/local_rules.xml` — custom Wazuh rules.
- `scripts/windows/scan-and-export.ps1` — reference PowerShell workflow.

## Verification

On Windows PowerShell: `trivy --version`, `Get-Service WazuhSvc`, and `Test-NetConnection 10.0.2.6 -Port 1514`.

On the manager: `sudo systemctl status wazuh-manager` and search `/var/ossec/logs/alerts/alerts.json` for `CVE-2026-58280`.

See the [technical report](docs/technical-report.md) and [screenshot evidence index](docs/evidence-index.md).

This is an educational lab. Scan only systems you own or are authorized to assess.
