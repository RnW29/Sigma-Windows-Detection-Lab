# Detection 01 — User Discovery with Whoami

## Overview

This detection identifies execution of the Windows `whoami.exe` utility.

`whoami` displays information about the currently logged-on user and can be used during system discovery after an attacker gains access to a Windows system.

This behaviour maps to:

* **MITRE ATT&CK:** T1033 — System Owner/User Discovery
* **Tactic:** Discovery

## Lab Environment

The detection was developed using:

* Windows 11 monitored endpoint
* Sysmon
* Sysmon Event ID 1 — Process Create
* Kali Linux detection engineering workstation
* Sigma CLI 3.1.0
* Sigma Kusto backend
* Microsoft XDR processing pipeline

## Test Procedure

The following command was executed on the Windows test endpoint:

```powershell
whoami
```

The command returned the identity of the currently logged-on user.

This activity generated a Sysmon Process Create event.

## Observed Telemetry

Sysmon Event ID 1 recorded the execution of:

```text
Image: C:\Windows\System32\whoami.exe
OriginalFileName: whoami.exe
CommandLine: "C:\Windows\system32\whoami.exe"
ParentImage: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
IntegrityLevel: High
```

A sanitised copy of the captured telemetry is stored in:

```text
sample-logs/01-whoami-sysmon-event.txt
```

## Detection Logic

The Sigma rule detects either of the following:

```yaml
Image|endswith: '\whoami.exe'
```

or:

```yaml
OriginalFileName: 'whoami.exe'
```

Checking the image path identifies normal executions of `whoami.exe`.

Checking `OriginalFileName` provides an additional detection opportunity when executable metadata is available, including cases where the binary may be executed under a different filename.

The parent process is not included as a required detection condition because `whoami.exe` can legitimately be launched from PowerShell, Command Prompt, scripts, management tools, or other processes.

## Sigma Rule

The rule is stored at:

```text
rules/discovery/proc_creation_win_whoami.yml
```

The rule was validated with:

```bash
sigma check rules/discovery/proc_creation_win_whoami.yml
```

Validation result:

```text
0 errors
0 condition errors
0 validation issues
```

## KQL Conversion

The Sigma rule was converted using the Kusto backend and Microsoft XDR processing pipeline:

```bash
sigma convert -t kusto -p microsoft_xdr \
  rules/discovery/proc_creation_win_whoami.yml
```

Generated KQL:

```kusto
DeviceProcessEvents
| where FolderPath endswith "\\whoami.exe" or ProcessVersionInfoOriginalFileName =~ "whoami.exe"
```

The generated query is stored at:

```text
kql/proc_creation_win_whoami.kql
```

The KQL was generated successfully from the validated Sigma rule. It has not been executed against a live Microsoft Defender XDR environment.

## False Positives

Execution of `whoami.exe` is common during legitimate activity.

Possible benign causes include:

* Administrator troubleshooting
* User support activity
* Login or environment scripts
* Software installation or configuration scripts
* IT automation
* Security testing

For this reason, the detection is assigned a **low severity**.

## Limitations

This rule detects execution of the Windows `whoami.exe` utility but does not detect every possible method of discovering the current user.

Equivalent discovery can be performed through:

* PowerShell
* Environment variables
* Windows APIs
* WMI
* Other native utilities

The detection should therefore be considered one component of broader user-discovery monitoring rather than a complete detection for T1033.

## Evidence

Supporting evidence for this detection includes:

* Sanitised Sysmon Event ID 1 telemetry:
  `sample-logs/01-whoami-sysmon-event.txt`
* Sigma validation output:
  `evidence/01-whoami/sigma-validation.txt`
* KQL conversion output:
  `evidence/01-whoami/kql-conversion.txt`

The Sigma validation completed with:

```text
0 errors
0 condition errors
0 validation issues
```
