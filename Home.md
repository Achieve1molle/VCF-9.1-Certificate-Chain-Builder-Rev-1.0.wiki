Welcome to the VCF-9.1-Certificate-Chain-Builder-Rev-1.0 wiki!
## VCF 9 Certificate Chain Builder Wiki

Welcome to the project wiki for `VCF9 Certificate Chain Builder Rev 1.0.ps1`. This page is the operator-focused companion to the README and covers deployment, certificate preparation, workflow, validation behavior, outputs, and troubleshooting.

### Contents

- [Purpose](#purpose)
- [What's Included in Rev 1.0](#whats-included-in-rev-10)
- [Architecture and Flow](#architecture-and-flow)
- [Installation](#installation)
- [Certificate Input Contract](#certificate-input-contract)
- [Operator Runbook](#operator-runbook)
- [Validation and Warning Logic](#validation-and-warning-logic)
- [Chain Construction Logic](#chain-construction-logic)
- [Failure Isolation](#failure-isolation)
- [Outputs and Status Codes](#outputs-and-status-codes)
- [Troubleshooting](#troubleshooting)
- [Security and Change Control](#security-and-change-control)
- [Release Notes](#release-notes)

### Purpose

The utility prepares individual machine certificates for certificate import workflows that require the complete issuing chain in every PEM file. The certificate management team can provide machine certificates as individual files, plus a separate root and optional intermediate certificate. The utility combines those inputs without requiring an administrator to manually edit every machine certificate.

Typical uses include:

- Preparing VCF 9 component certificates for import.
- Converting multiple individual leaf certificates into complete PEM chains.
- Applying one selected root and optional intermediate to a folder of machine certificates.
- Avoiding manual copy-and-paste errors in certificate-chain files.
- Preserving original certificate files for rollback and audit use.
- Confirming certificate order after every output is written.

### What's Included in Rev 1.0

Rev 1.0 provides:

- PowerShell 7 and WPF prerequisite checks.
- STA relaunch for WPF compatibility.
- Required root certificate selection.
- Optional intermediate certificate selection.
- Bulk processing of a mapped machine-certificate folder.
- PEM and DER X.509 certificate parsing.
- Support for `.pem`, `.cer`, `.crt`, and `.cr` certificate files.
- Normalized PEM output with Windows line endings.
- `_chain.pem` output naming in the source machine folder.
- Protection of original machine certificate files.
- Blocking validation for unsafe or invalid input conditions.
- Nonblocking warnings for subject and issuer text mismatches.
- Explicit confirmation before overwriting existing outputs.
- Post-write verification of count, order, and certificate thumbprints.
- Timestamped logs in the same folder as the script.

### Architecture and Flow

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administrator
    participant UI as PowerShell WPF Utility
    participant CA as Root and Intermediate Files
    participant SRC as Machine Certificate Folder
    participant OUT as Chain Files and Log

    Admin->>UI: Launch script with PowerShell 7
    UI->>OUT: Create timestamped log beside script
    Admin->>UI: Select required root certificate
    Admin->>UI: Select optional intermediate certificate
    Admin->>UI: Select machine-certificate folder
    UI->>CA: Parse selected CA certificate files
    UI->>SRC: Discover supported machine files

    loop Every machine certificate
        UI->>SRC: Parse one certificate
        UI->>UI: Check role, private-key content, and duplication
        alt Blocking validation issue
            UI->>OUT: Record Blocked result
        else Subject or issuer mismatch
            UI->>OUT: Record Warning and continue
        else Validation passed
            UI->>OUT: Record Ready result
        end
    end

    alt Any file is Blocked
        UI-->>Admin: Stop before creating output
    else Inputs can be processed
        Admin->>UI: Select Build Chains and confirm
        loop Every machine certificate
            UI->>UI: Assemble machine, intermediate, root
            UI->>OUT: Write original-name_chain.pem
            UI->>OUT: Re-read and verify count, order, and thumbprints
        end
        UI-->>Admin: Show completion summary
    end
```

### Installation

- Copy `VCF9 Certificate Chain Builder Rev 1.0.ps1` to a Windows automation host or administrative workstation.
- Place the script in a folder where the operator has write access because logs are created beside the script.
- Retain the previous revision when upgrading so rollback remains available.
- Open PowerShell 7 in an interactive Windows session.
- Run the script according to organizational execution-policy requirements.

Example:

```powershell
pwsh.exe -NoProfile -ExecutionPolicy Bypass -File ".\VCF9 Certificate Chain Builder Rev 1.0.ps1"
```

The script relaunches itself in STA mode when required for WPF.

### Certificate Input Contract

#### Root Certificate

The root certificate is required and must:

- Exist as a readable file.
- Contain exactly one public X.509 certificate.
- Be marked as a Certificate Authority through the Basic Constraints extension.
- Not contain private-key material.
- Be stored outside the mapped machine-certificate folder.

A root subject and issuer mismatch produces a warning rather than a blocking error.

#### Intermediate Certificate

The intermediate certificate is optional. When selected, the intermediate must:

- Exist as a readable file.
- Contain exactly one public X.509 certificate.
- Be marked as a Certificate Authority through the Basic Constraints extension.
- Not contain private-key material.
- Be stored outside the mapped machine-certificate folder.

An intermediate-to-root subject and issuer mismatch produces a warning rather than a blocking error.

For a single-tier chain, leave the intermediate field empty.

#### Machine-Certificate Folder

The folder must contain one or more machine or leaf certificate files. Each supported input file must:

- Use a `.pem`, `.cer`, `.crt`, or `.cr` extension.
- Contain exactly one public X.509 certificate.
- Parse successfully as PEM or DER certificate data.
- Not contain private-key material.
- Not be marked as a Certificate Authority.
- Not match the selected root or intermediate certificate by thumbprint.

Files whose base name ends in `_chain` are excluded so a previous output is not processed as a new machine certificate.

### Operator Runbook

#### 1. Start and Check Prerequisites

Launch the utility and confirm the prerequisite indicators show:

- PowerShell 7 or later
- .NET/WPF available
- Built-in X.509 certificate APIs available
- No required external modules

#### 2. Select the Root Certificate

Select **Browse Root** and choose the required root CA certificate.

The root file must not be stored in the machine-certificate folder.

#### 3. Select the Intermediate Certificate

If the chain contains an intermediate CA, select **Browse Intermediate** and choose the intermediate certificate.

For a single-tier chain:

- Leave the field empty, or
- Select **Clear** to remove a previous selection.

#### 4. Select the Machine-Certificate Folder

Select **Browse Folder** and choose the folder containing only machine or leaf certificates.

Do not place root or intermediate certificates in this folder. Existing `_chain` files are ignored.

#### 5. Validate Inputs

Select **Validate Inputs**. The utility parses the selected CA files and each discovered machine certificate.

Review:

- File name
- Subject
- Status
- Message
- UI log

No chain files are created during validation.

#### 6. Resolve Blocking Results

A Blocked result prevents the batch from running. Correct the reported file or folder condition and validate again.

Warnings do not prevent the batch from running. Review each warning and confirm that the selected CA files are correct for the intended certificate set.

#### 7. Build Chains

Select **Build Chains**. The utility validates the complete input set again immediately before processing.

If existing target files are found, review the overwrite warning. Then review the final build confirmation showing:

- Number of machine certificates
- Required certificate order
- Confirmation that originals are not modified

#### 8. Review Results

After processing, inspect:

- The Validation / Results grid
- The UI log
- The timestamped `.log` file beside the script
- Every generated `_chain.pem` file in the machine-certificate folder

### Validation and Warning Logic

#### Blocking Validation

The following conditions prevent chain creation:

- Root certificate not selected.
- Machine-certificate folder not selected.
- Selected path does not exist.
- No supported machine files found.
- Invalid or unreadable X.509 certificate data.
- Multiple certificates found in one selected input file.
- Private-key material found in an input.
- Root certificate not marked as a CA.
- Intermediate certificate not marked as a CA.
- Root or intermediate stored in the machine folder.
- A CA certificate found in the machine folder.
- A machine input matching the selected root or intermediate thumbprint.

If any machine file produces a Blocked result, no chain files are created for the batch.

#### Nonblocking Linkage Warnings

Exact distinguished-name string comparison is used as an advisory linkage check. These conditions are warnings:

- Root subject differs from root issuer.
- Intermediate subject matches intermediate issuer.
- Intermediate issuer differs from root subject.
- Machine issuer differs from the selected intermediate subject.
- Machine issuer differs from root subject when no intermediate is selected.

The warning records the relevant subject and issuer values in the log. Processing remains available because certificate naming and distinguished-name representation can vary.

#### Existing Output Warning

When a target file already exists:

- Validation displays Warning.
- The warning message indicates overwrite confirmation is required.
- Build requests explicit confirmation before replacing output files.
- Source machine files remain unchanged.

### Chain Construction Logic

#### Input Normalization

The utility reads PEM certificate blocks directly. If no PEM certificate block is present, the utility attempts to parse the file as DER X.509 data.

Every certificate is converted to normalized PEM form before output:

```text
-----BEGIN CERTIFICATE-----
Base64 certificate data
-----END CERTIFICATE-----
```

#### Certificate Order

With an intermediate selected:

```text
Machine certificate
Intermediate certificate
Root certificate
```

Without an intermediate:

```text
Machine certificate
Root certificate
```

#### Output Naming

The original base name is retained and `_chain` is appended:

```text
esxi01.pem  -> esxi01_chain.pem
nsx01.cer   -> nsx01_chain.pem
vcenter.crt -> vcenter_chain.pem
host01.cr   -> host01_chain.pem
```

All generated files use the `.pem` extension.

#### Post-Write Verification

The utility reopens every generated file and compares the written chain against the selected input certificates.

Verification checks:

- Expected number of certificates
- Certificate thumbprint at each position
- Machine certificate first
- Intermediate certificate second when selected
- Root certificate last

A failed verification marks that individual output as Failed and records the reason.

### Failure Isolation

Input validation is batch-protective. If a machine folder contains a blocking certificate condition, chain creation does not begin. This avoids generating a partially approved batch from contaminated or invalid input.

After the build begins, each machine certificate is processed within independent error handling. This means:

- A file-write failure is recorded for that machine certificate.
- A post-write verification failure is recorded for that machine certificate.
- Later machine certificates continue processing.
- Every attempted machine certificate receives a Created or Failed result.

### Outputs and Status Codes

#### Generated Chain Files

```text
<original-base-name>_chain.pem
```

The chain files are written to the selected machine-certificate folder.

#### Log File

```text
VCF-Certificate-Chain-Builder-YYYYMMDD-HHMMSS.log
```

The log is written to the folder containing the executing script. The current working directory is used only if the script folder cannot be resolved.

#### Status Codes

- **Ready:** Validation passed without a warning.
- **Warning:** Processing is allowed, but certificate linkage differs or output already exists.
- **Blocked:** A validation issue prevents chain creation.
- **Created:** Output was written and post-write verification passed.
- **Failed:** Output creation or post-write verification failed for that machine certificate.

### Troubleshooting

#### Machine issuer does not match expected CA subject

This is a nonblocking warning. Verify that the selected root and optional intermediate belong to the intended machine certificates. If the selections are correct, the administrator can continue and the warning remains in the log for review.

#### Validation reports a CA certificate in the machine folder

Move all root and intermediate CA files out of the machine folder. The mapped machine folder must contain only leaf or machine certificates.

#### Validation reports private-key material

Replace the input with a public certificate-only file. The utility intentionally rejects private keys so private material cannot be copied into a generated chain.

#### Validation reports more than one certificate

Each machine input and each selected CA input must contain exactly one certificate. Do not use an existing certificate bundle as an individual source file.

#### No supported certificate files were found

Confirm that the files use one of these extensions:

```text
.pem
.cer
.crt
.cr
```

Also confirm that candidate files do not already end in `_chain`.

#### Existing chain files are shown as inputs

Files ending in `_chain` should be excluded automatically. Confirm that the existing output follows the expected `<name>_chain.pem` naming pattern.

#### Output verification fails

Review the log for the expected and written chain position. Confirm that the destination file was not modified or locked by another process during creation.

#### Log file cannot be created

Confirm that the operator has write access to the folder containing `VCF9 Certificate Chain Builder Rev 1.0.ps1`. Move the script to an approved writable automation folder if necessary.

#### PowerShell or WPF issue

Run with PowerShell 7 in an interactive Windows desktop session. Server Core and noninteractive sessions may not support the WPF interface.

### Security and Change Control

- The utility accepts public certificates only.
- Private-key material is rejected.
- Original certificate files are left unchanged.
- Existing generated outputs are overwritten only after confirmation.
- Logs may contain certificate subjects, issuers, thumbprints, file names, and local paths.
- Generated chain files establish trust content intended for import and must be reviewed before use.
- Store the script, logs, source certificates, and generated outputs according to organizational security requirements.
- Test each release in a controlled environment before production execution.
- Retain the prior script revision for rollback.
- Archive the script revision and corresponding log with change-control evidence when required.

### Release Notes

#### Rev 1.0

- Initial GitHub release.
- Added WPF certificate-selection workflow.
- Added PowerShell 7, WPF, and X.509 prerequisite checks.
- Added optional intermediate support for single-tier or two-tier CA chains.
- Added bulk machine-certificate processing.
- Added PEM and DER certificate parsing.
- Added normalized PEM output in machine, intermediate, root order.
- Added `_chain.pem` naming while preserving original files.
- Added private-key and CA-folder contamination safeguards.
- Added nonblocking subject and issuer warnings.
- Added existing-output overwrite confirmation.
- Added post-write count, order, and thumbprint verification.
- Added timestamped logs beside the script.
