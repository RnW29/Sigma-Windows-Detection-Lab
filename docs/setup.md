# Lab Setup

## Overview

This project uses a separated detection-engineering workflow:

- **Kali Linux** acts as the development workstation for Git, Sigma rule development, validation, KQL conversion, and documentation.
- **Windows** acts as the monitored endpoint where controlled activity is generated and Sysmon telemetry is collected.

## Kali Linux

Kali is used for:

- Git repository management
- Sigma CLI
- Sigma rule development
- Rule validation
- KQL conversion
- Documentation and evidence management

## Windows Endpoint

The Windows environment is used for:

- Running Sysmon
- Generating controlled test activity
- Capturing Windows process telemetry
- Inspecting relevant security events

## Planned Tooling

### Kali Linux

- Git
- Python
- Sigma CLI
- Kusto/Sigma backend

### Windows

- Windows 11
- Sysmon
- Event Viewer
- PowerShell

## Detection Workflow

1. Generate controlled activity on the Windows endpoint.
2. Capture the resulting Sysmon telemetry.
3. Analyse relevant event fields.
4. Develop a Sigma rule from the observed behaviour.
5. Validate the Sigma rule on Kali.
6. Convert the Sigma detection to KQL.
7. Document evidence, ATT&CK mapping, limitations, and false positives.
