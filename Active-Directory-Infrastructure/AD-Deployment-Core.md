Active Directory Domain Controller Infrastructure Build

Project Overview
>>Successfully deployed and configured a localized corporate enterprise identity provider infrastructure environment utilizing a Windows Server 2025 Standard Evaluation hypervisor machine instance.

#Technical Tasks Accomplished
*>> Static Network Hardening: Migrated the core network host link away from dynamic DHCP leases to a static IPv4 layer assignment (`10.0.2.15`), binding the loopback address (`127.0.0.1`) as the primary localized authority name resolution framework provider.
* > Forest Domain Promotion: Orchestrated the implementation of the `Active Directory Domain Services (AD DS)` system role, promoting the underlying system kernel to an authoritative root forest infrastructure domain tagged as `enterprise.local`.
* > Workforce Directory Architecture: Engineered a structured departmental hierarchy tree layout isolating organizational units (OUs) for executive parent oversight (`Enterprise-HQ`) along with localized operations blocks (`Sales`, `HR`, `IT`, `Finance`).
* > Identity Management & Access Governance: Executed automated user credential generation patterns via PowerShell framework instances, generated distinct network global Security Groups (`SG-Finance-Access`), and established security rules mapping role-based access variables.

# Verification Logs & Commands
* Base TCP/IP verification command executed: `ipconfig /all`
* System Administrative Directory Management framework used: Active Directory Users and Computers (ADUC)

  
# Operational Identity & Access Management (IAM) Work Logs

#Ticket 1: Active Directory User Bulk Provisioning
* >> Incident Description: New hire onboarding request for structural corporate departments.
* >> Action Taken: Leveraged administrative PowerShell terminal instances to bulk-provision user accounts matching corporate directory naming conventions, automatically appending organizational unit attributes and mapping target department trees.
* >> Target Accounts: `John Doe` (Sales), `Jane Smith` (HR), `Alex Tech` (IT), `Bob Rich` (Finance).

# Ticket 2: Global Security Group Implementation & Access Mapping
* >> Incident Description: Grant dedicated storage permission vectors for the Finance department division.
* >> Action Taken: Engineered a brand-new global Active Directory Security Group named `SG-Finance-Access` inside the target department OU. Staged access parameter bounds and successfully appended user account `brich` into the group container.
* >> Verification: Confirmed group inheritance strings via account object structural properties.

# Ticket 3: Administrative Password Override & Governance Enforcement
* Incident Description: Sales department user account credential lockout / recovery protocol execution.
* Action Taken: Located user account object `jdoe` within the Sales organizational unit. Initiated a standard administrative password reset protocol bypass, assigned a baseline temporary onboarding passphrase, and enforced corporate security policy controls by toggling the flag: `User must change password at next logon`.

# Network Infrastructure Engineering & Policy Deployment (Day 3 Log)

# Task 1: Cross-Virtual Machine Switching Network Binds
* >> Staging Actions: Reconfigured network link adapters within the virtualization hypervisor matrix, migrating both the Windows Server 2025 Domain Controller (`10.0.2.15`) and the Windows 11 Workstation client away from general NAT layers onto a unified isolated Internal Network switch named `Corporate-Switch`. 
* >> Client IP Engineering: Hard-coded a static corporate interface subnet profile on the Windows 11 endpoint client workstation assigning an IP of `10.0.2.50`, a subnet allocation mask of `255.255.255.0`, and manually bound the server link location as the exclusive target authoritative Preferred DNS provider.
* >> Troubleshooting Logs: Successfully diagnostic traced local packet drops via ICMP ping verifications and administrative namespace queries (`nslookup`).

# Task 2: Active Directory Domain Integration & Token Handshake
* >> Workstation Deployment: Initialized legacy system parameter assignments (`sysdm.cpl`) on the client container to migrate the node out of default isolated computer Workgroups. 
* >> Authentication Handshake: Negotiated an encrypted domain registration challenge handshake utilizing explicit target forest path routing parameters (`ENTERPRISE\Administrator`). Pushed the client machine configuration directly into the network directory trees and enforced a full workstation hardware initialization loop.
* >> Onboarding Validation: Successfully initialized a distinct domain user profile workspace (`atech`) mapped against active directory schemas and validated forced onboarding credential safety requirements.

# Task 3: Group Policy Object (GPO) Deployment & Workspace Hardening
* >> Infrastructure Rule Architecture: Engineered a customized system governance container profile titled `GPO-Restrict-ControlPanel` natively within the Group Policy Management Console.
* >> Registry Lockdown Parameter: Configured structural administrative registry system constraints to shift parameter state values for `Prohibit access to Control Panel and PC settings` to an explicit state of **Enabled**.
* >> Target Delivery Execution: Bound the GPO container layer directly to the departmental Organizational Unit (`OU=IT,OU=Enterprise-HQ`) containing targeted user object definitions.
* >> Client Verification Matrix: Executed an explicit system policy pull via `gpupdate /force` terminal commands, successfully verifying that the endpoint system dropped access and triggered programmatic cancellation alerts when attempting execution blocks.


# Automated Identity Pipelines & Network Storage Provisioning (Day 4 Log)

# Task 1: Granular Network Storage Architecture & Permissions Hardening
* >> Storage Matrix Creation: Hard-coded a physical network file storage environment named `CompanyData` directly within the system partition root (`C:\CompanyData`) of the Windows Server Domain Controller.
* >> Access Control & Governance Hardening:** Implemented a split identity access governance configuration. Exposed general Share Permissions wide to `Everyone` (Full Control) while hard-coding highly restrictive **NTFS Security Permissions** [INDEX]. Disabled system directory inheritance mappings, removed default standard local `Users` strings, and explicitly injected granular **Modify** permissions for the custom global security department group (`SG-Finance-Access`) [INDEX].

# Task 2: PowerShell Multi-Department Identity Automation Pipeline
* >> Scripted Automation Loop: Designed and natively executed a programmatic workforce deployment loop script inside Windows PowerShell ISE [INDEX]. 
* >> Database Expansion: Leveraged calculation algorithms (`for` loops and array cycling bounds) to programmatically provision **20 unique employee user account objects** across the active directory network schema [INDEX]. 
* >> Target Delivery Layout: Distributed accounts (`emp1` through `emp20`) evenly across dedicated target organizational unit paths (`Sales`, `HR`, `IT`, `Finance`), automatically mapping user principal configurations (`@enterprise.local`) and enforcing system safety parameters (`User must change password at next logon`) [INDEX].

# Task 3: Group Policy Network Drive Mapping & Endpoint Enforcement
* >> Infrastructure Preference Configuration: Engineered a centralized workstation resource distribution policy container titled `GPO-Map-NetworkDrives` inside the Group Policy Management Console [INDEX].
* >> Remote Path Routing: Configured a native Drive Map preference parameter utilizing **Update** execution mechanics to bind the remote storage network share path (`\\10.0.2.15\CompanyData`) directly onto endpoint file allocation layers [INDEX].
* >> Workstation Verification Check: Assigned the policy structure directly onto the root forest domain target tree link (`enterprise.local`) [INDEX]. Executed an administrative `gpupdate /force` terminal command on the domain-joined Windows 11 client machine, successfully verifying that the network stack dynamically mounted the storage target under the **`Z:` drive** environment interface [INDEX].



# Microsoft 365 Cloud Enterprise Architecture & Security Hardening (Day 5 Log)

# Task 1: Corporate Microsoft 365 Tenant Provisioning & Licensing Matrix
* >> Infrastructure Deployment: Engineered a live enterprise-tier software-as-a-service cloud tenant infrastructure network space under the custom identity suffix registration: `SteveTechSolutions.onmicrosoft.com` [INDEX].
* >> Cloud-Native Provisioning: Bypassed programmatic vendor sign-in boundaries to establish full Global Administrator privileges [INDEX]. Provisioned cloud-native remote user identity records natively inside the Microsoft 365 Admin Center (`zmusa`) [INDEX], executing proper corporate configuration patterns and assigning complete asset licensing distributions for **Microsoft 365 Business Premium** [INDEX].

# Task 2: Delegated Corporate Shared Mailbox Implementation
* >> Queue Configuration: Architected an isolated customer-facing support communications portal box matching the enterprise address path: `support@SteveTechSolutions.onmicrosoft.com` [INDEX].
* >> Access Permission Mapping: Appended granular administrative group security delegates to the container, mapping explicit **Read and Manage** permissions alongside secure **Send As** cryptographic authorization privileges to user record `Zainab Musa` to optimize decentralized remote helpdesk flows [INDEX].

# Task 3: Identity Governance & Global Perimeter Hardening
* >> Portal Management: Accessed advanced cloud directory controls natively via the Microsoft Entra ID Admin Center console hub (`://microsoft.com`) [INDEX].
* >> Security Defaults Enforcement: Conducted an infrastructure security audit within global tenant properties, programmatically enforcing the activation of **Security Defaults** to **Enabled** [INDEX]. This policy configuration hard-locks modern authentication patterns, completely blocks legacy brute-force authentication streams, and forces automated Multi-Factor Authentication (MFA) application registration enforcement globally across all network identities [INDEX].

# Enterprise Endpoint Governance & Cloud Policy Engineering (Day 7 Log)

# Task 1: MDM Automation Gateway Configuration
* >> Tenant Initialization: Access the global Microsoft Intune Admin Center control console to configure automatic Mobile Device Management (MDM) enrollment scopes. 
* >> Scope Optimization: Programmatically shifted the MDM user target framework parameters from 'None' to 'All', guaranteeing immediate cloud certificate onboarding hooks for all system identities.

# Task 2: Advanced Cloud-Native Endpoint Hardening Profile
* >> Compliance Architecture: Architected an isolated Windows 10/11 system configuration configuration model blueprint titled `GPO-Cloud-WorkplaceHardening` leveraging the native Intune Device Restrictions framework.
* >> Peripheral Access Governance: Enforced deep kernel-level data protections by hard-coding a strict 'Block' parameter against all Removable Storage devices, immediately neutralizing USB flash drive read/write vectors to block local malicious data exfiltration.
* >> Fleet Assignment Routing: Linked the resulting device restriction matrices across the absolute global tenant landscape, ensuring automated over-the-air policy pushes to the entire active remote device tree.


# Automated Cloud Software Distribution & Zero-Trust Compliance Engineering (Day 8 Log)

# Task 1: Line-of-Business (LOB) Silent Software Packaging & Distribution
* >> Infrastructure Delivery: Bypassed visual store repository synchronization delays by engineering a manual enterprise software delivery workflow within the Microsoft Intune App deployment plane.
* >> Binary Packaging: Imported a standalone Microsoft Installer (MSI) enterprise architecture package (`GoogleChromeStandaloneEnterprise64.msi`) directly into the secure tenant data container space.
* >> Deployment Enforcement: Hard-coded the application parameters under a strict 'Required' workforce assignment matrix, forcing automated background, silent installation loops across the entire global device tree without requiring local administrator user privileges.

# Task 2: Endpoint Compliance Architecture & Zero-Trust Parameter Hardening
* >> Identity Protection Policy: Architected and compiled a comprehensive Windows 10/11 system configuration compliance profile container titled `COMP-Cloud-IdentityBaseline` natively inside the global Intune engine.
* >> Security Matrix Hardening: Configured ironclad System Security rules enforcing an 8-character minimum password length limitation restricted explicitly to Alphanumeric complexity formats to completely eliminate weak local device PIN sequences.
* >> Hardware Firewall Verification: Hard-coded strict endpoint network perimeter validations by requiring an active system firewall status check; non-compliant devices immediately trigger penalty-box token drops, terminating real-time corporate file session keys over the web connection.

  

# Cloud Business Continuity & Disaster Recovery Infrastructure (Day 9 Log)

# Task 1: Recovery Services Vault (RSV) Provisioning
* >> Storage Architecture: Deployed a centralized cloud-native Recovery Services Vault titled `RSV-Corporate-Backups` nested within the unified `RG-Cloud-Infrastructure` parent resource container group.
* >> Redundancy Optimization: Handled cost mitigation and credit boundaries by programmatically shifting the backup storage fabric from Geo-redundant (GRS) to Locally-redundant (LRS) while maintaining identical hands-on deployment matrices.

# Task 2: Automated Retention Lifecycle & Standalone Policy Engineering
* >> Data Protection Blueprint: Engineered an automated server lifecycle backup track policy container designated as `BKPOL-Cloud-ServerDaily` leveraging the modern Enhanced policy framework engine.
* >> Frequency & Recovery Windows: Hard-coded a precise daily snapshot execution schedule timed at 11:00 PM W. Central Africa Standard Time to eliminate production bandwidth constraints, pairing it with an ironclad 30-day retention range lifecycle to defend against persistent ransomware vectors.
* >> Architecture Bypass Integration: Successfully executed an engineering workaround by decoupling the policy from deployment wizard resource locks and deploying the framework standalone directly inside the vault's master schema data rows.



# Cloud Infrastructure Observability & Real-Time Security Alert Engineering (Day 10 Log)

# Task 1: Telemetry Core Namespace Integration
* **Governance Calibration:** Investigated and resolved localized core engine namespace platform validation blocks. 
* **Resource Provider Activation:** Used deep platform directory settings to forcefully register the `microsoft.insights` telemetry cluster at the root subscription layer, unblocking advanced diagnostic infrastructure capabilities across the tenant.

# Task 2: Centralized Notification Infrastructure Configuration
* >> Action Group Staging: Engineered a multi-channel cloud communication pipeline container designated as `AG-Corporate-ITOps` nested within the unified `RG-Cloud-Infrastructure` parent wrapper group.
* >> Routing Telemetry Mechanics: Hard-coded dedicated global operational parameters (`ITOpsAlerts`) pairing automated multi-tenant system signals with direct SMS and enterprise email forwarding touchpoints.

# Task 3: Zero-Trust Activity Log Deletion Sentinel Policy
* >> Alert Rule Construction: Compiled an automated structural activity monitoring policy framework titled `ALERT-Cloud-ServerProtection` targeting the `Microsoft.Compute/virtualMachines` asset tree.
* >> Security Threat Mitigation: Configured real-time system listeners to track destructive operational signals (`Delete Virtual Machine`); unauthorized administrative destructive cycles immediately force automated alerts to active engineer consoles to prevent data asset liquidation.



# Enterprise Linux System Architecture & Shell Environment Customization (Day 11 Log)

# Task 1: Headless Linux Filesystem Mapping & Audit Operations
* >> Distribution Verification: Accessed an enterprise-hardened cloud compute shell instance to audit local system metadata configuration configurations (`/etc/os-release`), identifying a production **Microsoft Azure Linux 3.0 (CBL-Mariner)** distribution tier runtime.
* >> Diagnostic Telemetry Extraction: Traversed complex system logs within the `/var/log` core cluster space to analyze background infrastructure log queues (`audit`, `journal`, and `cloudshell_env.json`).

# Task 2: Command-Line File Manipulation & Automation Script Rules
* >> Directory Provisioning: Structured a dedicated server infrastructure folder repository tracking mechanism labeled `CorporateData` inside the home profile hierarchy space.
* >> Terminal Content Packaging: Deployed an interactive terminal text utility editor (Nano) to construct an assets inventory manifest matrix (`inventory.txt`) natively with zero desktop graphical tools.
* >> Shell Profile Calibration: Customized persistent user environment scripts (`~/.bashrc`) by programmatically appending a custom command-line alias shortcut rule (`gotodata`), establishing seamless workspace navigation automation across remote terminal sessions.
  >>

  # Advanced Linux Access Control Hardening & Privilege Escalation (Day 12 Log)

# Task 1: Octal Permission Matrix Implementation
* >> Perimeter Hardening: Analyzed loose default file system permissions (`-rw-r--r--`) on localized environment data stores.
* >> Access Control Hardening: Executed numerical mask mutations (`chmod 600`) against core asset data tracking nodes (`inventory.txt`), stripping away Group and World public read access rights down to an absolute zero-trust isolated configuration (`-rw-------`).

# Task 2: Administrative Ownership Relocation & Sandbox Constraint Analysis
* >> Kernel Constraint Bypass: Successfully diagnosed a low-privilege operational block (`Operation not permitted`) while conducting system ownership reassignments under a regular user space.
* >> Platform Security Triage: Identified cloud-native virtualization restrictions (`sudo: The "no new privileges" flag is set`) preventing superuser escalation blocks inside multi-tenant sandbox container environments.
* >> User-Space Documentation: Maintained environment logging by programmatically appending a system infrastructure audit note directly into the verified asset matrix (`inventory.txt`) via file append operators.


# Enterprise Package Management Optimization & User-Space Web Infrastructure (Day 13 Log)

# Task 1: Package Repository Triage & Constraints Analysis
* >> Package Manager Audit:  Evaluated system package metadata behaviors using `tdnf` inside an unprivileged Azure Linux environment.
* >> Sandbox Dependency Isolation: Diagnosed explicit permission blocks (`Error 1601: You have to be root`) and local registry voids (`Error 1034: cache only is set, but no repo data found`) stemming from multi-tenant container sandbox security limitations.

# Task 2: Python-Native HTTP Infrastructure Deployment
* >> Architectural Workaround: Pivoted from privileged `httpd` package management daemons to a user-space runtime compilation workflow to bypass systemic root blocks.
* >> Web Server Orchestration: Leveraged the native pre-installed Python3 engine to spin up an unprivileged headless web server instance on Port 8000.
* >> Payload Redirection: Formatted and piped a custom HTML configuration document (`index.html`) directly into the `~/corporateWebHub/html` repository tree, successfully establishing web socket listeners completely headless.


# Linux Networking Architecture & Live Connection Triage (Day 14 Log)

# Task 1: Interface Adapter Auditing & APIPA Fault Isolation
* >> Telemetry Diagnostics: Executed low-level system adapter evaluations using the `ip a` command utility.
* >> APIPA Leak Extraction: Successfully isolated a critical network failure condition on interface `eth1`, diagnosing a silent DHCP lease termination based on localized automatic private IP addressing parameters (`169.254.128.4/17`).

# Task 2: DNS Name Resolution Validation & Triage
* >> Syntax Error Analysis: Diagnosed a standard lookup system failure (`NXDOMAIN`) triggered by incorrect protocol character scheme inputs inside the lookup fields.
* >> Authorized Namespace Translation: Re-calibrated lookup queries using pristine target name parameters (`nslookup azure.com`), successfully contacting the authoritative name server gateway (`168.63.129.16`) to extract and map active public cloud IP blocks over live internet sockets.




# Linux Bash Automation Engineering & Sandbox Scheduling Constraints (Day 15 Log)

# Task 1: Bash Automation Scripting & Archive Optimization
* >> Infrastructure Automation: Engineered a standalone, executable Bash backup shell utility script (`automated_backup.sh`) using variables, conditional path checking, and the `tar` compression optimization engine.
* >> Case-Sensitivity Refactoring: Diagnosed and corrected file system extraction failures stemming from case-sensitive routing path discrepancies within the Linux kernel storage blocks.

# Task 2: PAM Security Constraint Analysis & Foreground Scheduling Simulation
* >> Platform Security Triage: Investigated explicit system scheduling restrictions (`crontab lockout via PAM configuration`) hard-coded into cloud sandbox architectures to block persistent daemon tasks.
* >> Background Process Workaround: Overrode scheduling system boundaries by implementing a localized foreground background sleep loop simulation sequence (`(sleep 10 && ./script) &`) to successfully trigger headless automation tasks without system root or crontab privileges.
  



  # Linux Resource Metrics Observability & Process Control Architecture (Day 16 Log)

# Task 1: Real-Time Performance Auditing & Storage Profiling
* >> Telemetry Diagnostics: Executed real-time system hardware resource audits using the `top` table-of-processes utility to evaluate CPU states and memory allocation strings.
* >> Capacity Matrix Analysis: Investigated filesystem storage block volumes using human-readable space monitoring tools (`df -h`) to verify active resource group space utilization.

# Task 2: Automated Resource Recovery & Process Sentinel Engineering
* >> Self-Healing Infrastructure: Engineered a standalone Bash resource sentinel script (`resource_sentinel.sh`) utilizing `pgrep` name matching and conditional process validation checks.
* >> Kernel Memory Purging: Programmed automated process-killing sequences using strict signal-9 execution modifiers (`kill -9`) to capture background thread tokens and forcefully purge resource-hogging processes from the kernel memory queue headless.



# Multi-User Identity Architecture & Sandbox Access Governance (Day 17 Log)

# Task 1: Identity & Access Management (IAM) Privilege Triage
* >> Command Auditing: Evaluated headless account provisioning commands (`groupadd` / `useradd`) inside an unprivileged Azure Linux terminal environment.
* >> Sandbox Lockout Diagnosis: Isolated and analyzed multi-tenant container file-locking rejections (`groupadd: Permission denied; cannot lock /etc/group`) stemming from kernel-layer security barriers (`NO_NEW_PRIVS` flag configurations).

# Task 2: User-Space Identity Ledger Emulation
* >> Architectural Workaround: Bypassed global system-wide registration constraints by constructing a localized IAM folder infrastructure array (`~/IAM_Governance/groups`).
* >> Profile Metadata Scripting: Programmed a user-space identity profile ledger (`zmusatest.profile`) via direct command-line redirection, successfully mapping out User, Role, Group, and Target Shell parameters completely headless.


# Enterprise Network Storage & Remote Mount Architecture Workarounds (Day 18 Log)

# Task 1: Filesystem Volume Auditing & Staging Mountpoint Provisioning
* >> Storage Mapping: Audited active kernel filesystem block layers using `df -h` to verify storage allocation mappings.
* >> Namespace Staging: Provisioned a local gateway mountpoint directory tree (`~/storage_ops/mnt/Networkshare`) paired with an isolated external data block folder (`~/Remote_NAS_Export`) simulating a production Network Attached Storage (NAS) node.

# Task 2: Multi-Tenant Sandbox Mount Workarounds & Symbolic Mapping
* >> Hypervisor Constraint Analysis: Diagnosed container-layer mounting blocks (`sudo: The "no new privileges" flag is set`) preventing raw Unix NFS mounting actions inside unprivileged cloud shells.
* >> Symbolic Tunnel Engineering: Bypassed storage allocation restrictions by implementing a cryptographic symbolic file system bridge configuration (`ln -s`), successfully creating a seamless data link shortcut between the simulated NAS data export block and the active local workspace mountpoint completely headless.



# System Time Governance & Network Time Sync Architecture (Day 19 Log)

# Task 1: Virtualization Init Layer Triage & Systemd Diagnostics
* >> System Verification: Audited system clock management daemons using `timedatectl` inside a containerized Azure Linux terminal environment.
* >> Init Lockout Isolation: Successfully diagnosed a core virtualization failure (`System has not been booted with systemd as init system`), identifying the absence of a PID 1 systemd init layer within multi-tenant container sandboxes.

# Task 2: Kernel Node Time-Sync Sentinel Scripting
* >> Architectural Workaround: Bypassed systemd system-bus communication constraints by shifting tracking parameters to target raw system file structures (`/etc/localtime` / `/etc/timezone`).
* >> Automation Engineering: Compiled a container-resilient Bash time sentinel utility (`check_time_sync.sh`) leveraging direct kernel date hooks and text parsing automation to systematically extract operational timezone metrics completely headless.



# Enterprise Linux Automation Pipelines & Systems Engineering Graduation (Day 20 Log)

# Task 1: Multi-Tiered Infrastructure Auditing Pipeline Scripting
* >> Pipeline Orchestration: Engineered a comprehensive Bash infrastructure automation pipeline script (`enterprise_pipeline.sh`) synthesizing system variables, multi-stage data collection, and direct file output logging.
* >> Advanced Text Processing: Utilized programmatic stream-parsing filters (`grep`, `cut`, `awk`) to isolate specific hardware telemetry nodes, stripping out text delimiters to format clean configuration properties.

# Task 2: System Telemetry Synthesis & Report Generation
* >> Metric Extraction: Automated the collection of kernel runtime specifications (`uname -r`), disk usage metrics (`df -h`), and active thread process metrics (`ps aux | wc -l`) completely headless.
* >> Validation & Execution: Successfully executed the pipeline across the system memory blocks, generating a pristine, structured server diagnostic manifest (`SysAudit_Report.txt`) within pure user-space boundaries.


# Enterprise Relational Database Initialization & SQL Staging Workarounds (Day 21 Log)

# Task 1: Environment Calibration & Shell Namespace Verification
* >>Environment Redirection: Diagnosed and corrected terminal environment discrepancies by switching out of uncooperative Windows-style PowerShell contexts into the native Linux Bash interpreter core.
* >> Platform Constraints Isolation: Identified the systemic removal of the `sqlite3` binary from the base cloud shell layer image configurations (`bash: sqlite3: command not found`).

# Task 2: Python-Native Relational Engine Compilation & Data Injection
* >> Architectural Workaround: Bypassed image layer resource stripping by weaponizing the native Python3 standard library modules to launch an interactive, user-space relational database core instance (`CorporateAssets.db`).
* >> Schema Schema Automation: Compiled custom SQL data definitions via Python-wrapped query executions, successfully architecting a relational `Inventory` asset matrix table from the command line.
* >> SQL Manipulation & Query Extraction: Ingested targeted multi-field datacenter infrastructure records and executed filtered conditional evaluation logic (`SELECT ... WHERE Status = 'Maintenance'`), accurately retrieving isolated network target strings headless.



# Live Database Schema Evolution, Security Hardening & Disaster Recovery (Day 22 Log)

# Task 1: Zero-Downtime DDL Schema Evolution & DML Record Updates
* >>In-Place Schema Alteration: Evolved the live relational `Inventory` table schema via SQL DDL (`ALTER TABLE Inventory ADD COLUMN Region TEXT DEFAULT 'EastUS'`) without dropping existing production data rows.
* >> Production Record Telemetry Update: Executed conditional SQL DML updates (`UPDATE Inventory SET Status = 'Active', Region = 'WestEurope'`) to transition server infrastructure states post-maintenance.

# Task 2: Database Access Control Hardening & Portable SQL Exports
* >> Zero-Trust File Permissions: Hardened the underlying SQLite binary datastore (`CorporateAssets.db`) using octal permissions (`chmod 600` -> `-rw-------`), eliminating unauthorized group and world read access.
* >> Automated Disaster Recovery Dump: Engineered a Python-wrapped export routine (`conn.iterdump()`) to compile a portable, human-readable SQL transaction backup script (`CorporateAssets_backup.sql`).
  >>
  >> 


# SSL/TLS Cryptography & HTTPS Web Server Hardening (Day 23 Log)

# Task 1: X.509 Certificate Generation & Private Key Hardening
* >> Cryptographic Key Generation: Generated a 2048-bit RSA private key (`server.key`) and a 365-day self-signed X.509 certificate (`server.crt`) non-interactively via OpenSSL (`sha256WithRSAEncryption`) bound to `CN=stevetechsolutions.local`.
* >> Zero-Trust Key Permissions: Locked down private key access permissions (`chmod 600 server.key` -> `-rw-------`) to prevent unauthorized local read access to cryptographic secrets.

# Task 2: Encrypted TLS Web Socket Orchestration
* >> User-Space HTTPS Deployment: Wrapped a Python HTTP server socket inside a TLS server context (`ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)`) using the generated certificate chain, establishing an encrypted web listener on Port 8443 completely headless.
  

  ## SOC Log Analysis, Regex Threat Hunting & Intrusion Detection (Day 24 Log)

# Task 1: Authentication Log Triage & Regex IP Extraction
* >>Event Filtering: Isolated failed SSH authentication events (`Failed password`) from enterprise system logs (`auth_events.log`) completely via CLI stream filters.
* >>Regex Pipeline Ranking: Chained Extended Regular Expressions (`grep -oE`) with `sort` and `uniq -c` to extract, group, and rank attacking IPv4 addresses by attempt frequency.

# Task 2: Automated SOC Threat-Hunting Parser Scripting
* >>Threshold Detection Engine: Engineered a Bash SOC auditing script (`threat_hunter.sh`) utilizing `while read` loops and conditional threshold logic (`THRESHOLD=3`) to classify high-volume brute-force attacks (`[CRITICAL ALERT]`) versus low-volume probes (`[WARNING]`).


# Git Version Control & Infrastructure-as-Code (IaC) Workflows (Day 25 Log)

# Task 1: Local Repository Initialization & Configuration Tracking
* Version Control Setup:** Initialized a CLI Git repository (`git init -b main`) within `~/IaC_Operations/firewall-config` and established a baseline production firewall configuration (`ufw_rules.conf`).

# Task 2: Isolated Feature Branching, Diff Auditing & Merging
* Branch Isolation:** Created and checked out a dedicated security branch (`security/harden-ssh-port`) to prevent direct unverified edits against `main`.
* Line-by-Line Change Auditing:** Executed `git diff` to verify the removal of default SSH Port 22 and addition of hardened Port 2222 and rate-limiting parameters prior to merging.
* Fast-Forward Integration:** Merged validated security updates back into `main` (`9e19e4d`) and verified linear commit history via `git log --oneline --graph`.


# REST APIs, cURL Diagnostics & JSON Telemetry Parsing (Day 26 Log)

# Task 1: HTTP Header Diagnostics & Payload Triage
* >> Endpoint Root-Cause Analysis: Diagnosed a `JSONDecodeError` caused by querying an HTML frontend endpoint (`github.com`) instead of the dedicated REST API subdomain (`https://github.com`).
* >> HTTP Status & Webhook Verification:** Utilized `curl` status extraction (`-w "%{http_code}"`) and JSON `POST` payload testing (`Content-Type: application/json`) to verify API gateway health.

# Task 2: Automated JSON Telemetry Parsing
* >> CLI JSON Extraction:** Built an automated Bash health-check utility (`api_health_check.sh`) piping raw REST API responses into Python's `json` module to extract and format structured identity fields (`login`, `public_repos`, `type`).
