# Sigma Windows Detection Lab

A hands-on Windows detection engineering lab focused on building, testing, and documenting detection rules using Sysmon, Sigma, and KQL.

## Project Goals

This project is designed to develop practical detection engineering skills by:

* Generating controlled security-relevant activity on Windows
* Collecting and analysing Windows telemetry with Sysmon
* Creating Sigma detection rules
* Validating detection logic against observed events
* Converting Sigma rules to KQL
* Mapping detections to MITRE ATT&CK
* Documenting evidence, limitations, and false-positive considerations

## Detection Workflow

Each detection follows a repeatable process:

1. Simulate controlled activity
2. Capture relevant Windows telemetry
3. Analyse the generated events
4. Create a Sigma rule
5. Validate the Sigma rule
6. Convert the rule to KQL
7. Document the detection and supporting evidence

## Repository Structure

```text
config/          Lab and telemetry configuration
docs/            Setup, methodology, and detection documentation
evidence/        Detection validation and conversion evidence
kql/             Sigma rules converted to KQL
rules/           Sigma detection rules organised by category
sample-logs/     Sanitised telemetry samples used for analysis
```

## Current Status

Detection engineering is currently in progress.

### Completed Detections

| #  | Detection                        | MITRE ATT&CK                        | Status    |
| -- | -------------------------------- | ----------------------------------- | --------- |
| 01 | User Discovery with `whoami.exe` | T1033 — System Owner/User Discovery | Completed |

Detailed write-up:

`docs/detections/01-user-discovery-whoami.md`

## Technologies

* Windows
* Sysmon
* Sigma
* Sigma CLI
* KQL
* Microsoft XDR processing pipeline
* MITRE ATT&CK
* Git
* Kali Linux

## Disclaimer

This repository is intended for cybersecurity education, defensive security research, and controlled lab testing.
