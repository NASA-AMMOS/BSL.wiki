# 1. Agenda
1. [Agenda](#1-Agenda)
2. [Review Board](#2-Review-Board)
3. [Software Overview](#3-Software-Overview)
4. [Requirements](#4-Requirements)
5. [Improvements](#5-Improvements)
6. [Defect Corrections](#6-Defect-Corrections)
7. [Sustaining Activities](#7-Sustaining-Activities)
8. [Other](#8-Other)
9. [Additional Testing](#9-Additional-Testing)
10. [Test Case Explanations](#10-Test-Case-Explanations)
11. [Software Status](#11-Software-Status)
12. [Code Scanning and Disposition Status](#12-Code-Scanning-and-Disposition-Status)
13. [Open Defect Summary](#13-Open-Defect-Summary)
14. [Action Item Status](#14-Action-Item-Status)
15. [Deviations](#15-Deviations)

# 2. Review Board
| Role |  | 
|--|--
| Review Board Chair | Jamie Seung Shin
| MGSS Chief Engineer | Michele Vogt
| MGSS SQA Engineer | Korwin Anderson
| MGSS Cybersecurity Engineer | Mike Pajevski
| MGSS ASEC/ASIS Rep. | Ken Gieselman
| MGSS MCS Rep. | Kyran Owen-Mankovich
| MGSS System Test Lead	 | Miguel Arias
| MGSS Customer Support Lead | Scott Markham
| Task Manager | Madeline Farina
| Task Lead | Brian Sipos
| Test Lead | Joshua Stone
| Other Stakeholders | Jay Gao (ION project), Carlo Caini (Unibo-BP), Lars Baumgaertner (ESA/CCSDS)

# 3. Software Overview
The BPSec Library (BSL) is a set of software libraries (in C99) and an implementation of Bundle Protocol Security (BPSec), which is the standardized mechanism for BPv7 bundle-layer security as specified in IETF RFC 9172.
The BPv7 transport protocol was developed as part of an overall Delay-Tolerant Networking (DTN) architecture for data exchange in challenging communications environments.
BPv7 has been baselined for use in LunaNet Interoperability Specification used by a variety of missions such as NASA’s Commercial Lunar Payload Services (CLPS) and ESA’s Project Moonlight, and has been recommended for a variety of other IOAG and CCSDS space-networked architectures and functions. 

The BPv7 protocol data unit is the Bundle, and bundles are comprised of multiple Blocks including a payload block.
An application that produces, processes, and/or delivers bundles in compliance with the BPv7 specification is called a Bundle Protocol Agent (BPA).
BPSec defines special extension blocks that carry cryptographic information related to other blocks in the same bundle.
All standards-compliant BPAs must be able to process BPSec blocks in a received bundle if required by the security policy of the BPA.
This project provides a BPSec Library (BSL) that implements a general-purpose BPSec security block processor.  

Release documentation for the software can be found in the [BSL docs repository](https://github.com/NASA-AMMOS/BSL-docs).

Title | Document Number | Status
-- | -- | --
BSL Task Implementation Plan | DOC-005726 | Released
BSL Concept of Operations | DOC-005727 | Released
BSL Software Requirements Document | DOC-005735 rev A | Released
BSL Software Design Document | DOC-005734 | Released
BSL v2.0 Software Interface Specifications | DOC-005525 | In Review
BSL v2.0 Test Plan | DOC-005394 | In Review
BSL v2.0 Test Specification | DOC-005407 | In Review
BSL v2.0 Test Report | DOC-005526 | In Review
BSL v2.0 Release Description Document | DOC-005527 | In Review
BSL v2.0 Product Guide | DOC-005523 | In Review
BSL v2.0 User Guide | DOC-005524 | In Review

# 4. Requirements

The following table is the sections of requirements and how many requirements per section. 

| Area | Number of Requirements
|--|--|
| [General (GEN)](BSL-GEN-Requirements) | 19
| [Security Service (SSF)](BSL-SSF-Requirements) | 9
| [Error and Safety (ERR)](BSL-ERR-Requirements) | 10
| [BPA Interface (BIN)](BSL-BIN-Requirements) | 13
| [Crypto Interface (CIN)](BSL-CIN-Requirements) | 5
| [Policy Interface (PIN)](BSL-PIN-Requirements) | 6
| [Telemetry Interface (TIN)](BSL-TIN-Requirements) | 1
| [Logging Interface (LIN)](BSL-LIN-Requirements) | 4
| [Service (SVC)](BSL-SVC-Requirements) | 4
| [Configuration (CFG)](BSL-CFG-Requirements) | 7
| [Performance (PFR)](BSL-PFR-Requirements) | 2
| [Security (SEC)](BSL-SEC-Requirements) | 2
| [Adaptability (ADP)](BSL-ADP-Requirements) | 4

The following details the Requirements Traceability Matrix (RTM) for this release, which lists the requirement, its description, and the verification procedure and its status.

Rqmt ID|Description|Verification Procedure ID|Test Status
--|--|--|:-:
BSL-GEN-1-0|The BSL shall be compliant with RFC 9172.|BSL_1 (RFC Compliance)|Pass|
BSL-GEN-1-1|The BSL shall impose a deterministic processing order for all security blocks.|BSL_2 (Deterministic Processing Order)|Pass|
BSL-GEN-2-0|The BSL shall construct security blocks for inclusion in a bundle.|BSL_3 (Security Block Inclusion)|Pass|
BSL-GEN-2-1|The BSL shall add security operations to a security block.|BSL_4 (Security Operations)|Pass|
BSL-GEN-2-2|The BSL shall determine whether a new security block can be added to the bundle when adding a security operation to a bundle.|BSL_5 (Adding Block to Bundle)|Pass|
BSL-GEN-3-0|The BSL shall remove security operations from a bundle.|BSL_7 (Removing Security Operations)|Pass|
BSL-GEN-3-1|The BSL shall determine when a security block should be removed from a bundle.|BSL_8 (Bundle Removing Block)|Pass| 
BSL-GEN-3-2|The BSL shall inform the BPA to discard a security block when all security operations for that block have been removed.|BSL_9 (Inform BPA)|Pass|
BSL-GEN-4-0|The BSL shall read non-security block contents as provided by the BPA.|BSL_10 (Reading Non Security Block)|Pass|
BSL-GEN-5-0|The BSL shall provide updated block contents to the BPA.|BSL_11 (Updating Block Contents)|Pass|
BSL-GEN-6-0|The BSL shall encode the BTSD produced for a security block in compliance with RFC9172 encodings.|BSL_12 (Encode BTSD)|Pass|
BSL-GEN-7-0|The BSL shall decode the BTSD of a RFC9172 encoded security block.|BSL_13 (Decode BTSD)|Pass|
BSL-GEN-8-0|The BSL shall determine what security role (if any) the local node shall have for a given security operation.|BSL_14 (Node Security Role)|Pass|
BSL-GEN-9-0|The BSL shall perform processing action(s) in response to security operation lifecycle events when required by policy.|BSL_15 (Operation Lifecycle Events)|Pass|
BSL-GEN-9-1|The BSL shall request that a BPA remove a security block when required by policy.|BSL_16 (BPA Removing Block)|Pass|
BSL-GEN-9-2|The BSL shall request that a BPA delete a security target block when required by policy.|BSL_17 (BPA Deleting Block)|Pass| 
BSL-GEN-9-3|The BSL shall request that the BPA delete all security operations represented by a security block when required by policy.|BSL_18 (BPA Deleting Operations)|Pass|
BSL-GEN-9-4|The BSL shall request that the BPA delete a bundle when required by policy.|BSL_19 (BPA Deleting Bundle)|Pass|   
BSL-GEN-9-5|The BSL shall generate a bundle status report when required by policy.|BSL_20 (Bundle Status Report)|Pass|
BSL-SSF-1-0|The BSL shall generate cryptographic materials based on bundle information and local policy.|BSL_21 (Generate Cryptographs)|Pass|
BSL-SSF-1-1|The BSL shall determine the success or failure of any attempted cryptographic function.|BSL_22 (Success Cryptographic Function)| Pass|
BSL-SSF-2-0|The BSL shall alter the contents of non-security blocks to incorporate cryptographic outputs in accordance with RFC 9173.|BSL_23 (RFC Compliant Cryptographs)|Pass|
BSL-SSF-2-1|The BSL shall place cryptographic material in security block security result fields in accordance with RFC 9172 and RFC 9173.|BSL_24 (Security Block Result Fields)|Pass|
BSL-SSF-3-0|The BSL shall extract the set of bundle and block data needed to assemble security context inputs.|BSL_25 (Extracting Bundle Block Data)|Pass|
BSL-SSF-3-1|The BSL shall retrieve key-related parameters required by key-based security contexts.|BSL_26 (Retrieving Key Parameters)|Pass|
BSL-SSF-4-0|The BSL shall support the security contexts identified in RFC 9173.|BSL_27 (Supporting Security Contexts)|Pass|
BSL-SSF-4-1|The BSL shall support the use of the BCB-AES-GCM default security context [RFC 9173] for BCB-confidentiality security operations.|BSL_28 (Supporting BCB AES GCM)|Pass|
BSL-SSF-4-2|The BSL shall support the use of the BIB-HMAC-SHA default security context [RFC 9173] for bib-integrity security operations.|BSL_29 (Supporting BIB HMAC SHA)|Pass|
BSL-ERR-1-0|The BSL shall indicate to the BPA the result (e.g. success, failure, or error) of each attempted security operation.|BSL_30 (Results of Operation)|Pass|
BSL-ERR-1-1|The BSL shall verify the security operations of a security block for which the BPA is the Security Verifier as defined in RFC 9172.|BSL_31 (BPA Security Verifier)|Pass|
BSL-ERR-1-2|The BSL shall verify that every security block required by security policy at the current node is present in the bundle.|BSL_32 (Security Block Node)|Pass|
BSL-ERR-1-3|The BSL shall have the ability to inform the BPA that a block is unintelligible using Reason Code 8 as defined in RFC 9171.|BSL_33 (Reason Code 8)|Pass|
BSL-ERR-2-0|The BSL shall collect metrics indicating health and performance.|BSL_34 (Health Performance Metrics)|Pass|
BSL-ERR-2-1|The BSL shall write diagnostic information to a configurable logging system.|BSL_35 (Configurable Logging System)|Pass|
BSL-ERR-3-0|The BSL shall establish abort procedures to recover from security operation failures.|BSL_36 (Abort Procedures)|Pass| 
BSL-ERR-3-1|The BSL shall report on the failure of any interface to perform a requested operation.|BSL_37 (Interface Failure)|Pass|
BSL-ERR-3-2|The BSL shall cease processing related security operations when there is a processing error associated with those operations.|BSL_38 (Processing Error)|Pass|
BSL-ERR-4-0|The BSL shall implement fault-injection interfaces.|BSL_39 (Fault Injection Interfaces)|Pass|
BSL-BIN-1-0|The BSL shall use a BPA interface to query node-specific BPA configuration items.|BSL_40 (Query BPA Items)|Pass|
BSL-BIN-2-0|The BSL shall use a BPA interface to query specific processing activities which are executed as part of processing a security operation.|BSL_41 (Query BPA Processing Activities)|Pass|
BSL-BIN-3-0|The BSL shall use a BPA interface to request the BPA to remove a bundle.|BSL_42 (Remove BPA Bundle)|Pass|
BSL-BIN-4-0|The BSL shall use a BPA interface to query what block types exist in a bundle.|BSL_43 (Query Existing Block Types)|Pass|   
BSL-BIN-4-1|The BSL shall use a BPA interface to query what block numbers are present in a bundle.|BSL_44 (Query Block Numbers)|Pass| 
BSL-BIN-5-0|The BSL shall use a BPA interface to request, from the BPA, block contents associated with a specific block.|BSL_45 (Request BPA Block Contents)|Pass|
BSL-BIN-5-1|The BSL shall use a BPA interface to query block-type-specific data in a piecewise, sequential manner.|BSL_46 (Query Block Specific Data)|Pass|
BSL-BIN-6-0|The BSL shall use a BPA interface to have the BPA add new blocks to a bundle.|BSL_47 (Add New BPA Blocks)|Pass|
BSL-BIN-7-0|The BSL shall use a BPA interface to have the BPA remove existing blocks from a bundle.|BSL_48 (Remove BPA Blocks)|Pass|
BSL-BIN-8-0|The BSL shall use a BPA interface to modify the block-type-specific data of non-security, non-primary blocks.|BSL_49 (Modify Block Specific Data)|Pass|
BSL-BIN-9-0|The BSL shall use a BPA interface to have a provided bundle status report transmitted by the BPA.|BSL_50 (Transmitting Bundle Report)|Pass|
BSL-BIN-10-0|The BSL shall use a BPA interface for encoding complex structures (such as Endpoint IDs).|BSL_51 (Encoding Complex Structures)|Pass|
BSL-BIN-10-1|The BSL shall use a BPA interface for decoding complex structures (such as Endpoint IDs).|BSL_52 (Decoding Complex Structures)|Pass|
BSL-CIN-1-0|The BSL crypto interface shall identify private key material indirectly.|BSL_53 (Identify Private Key)|Pass|
BSL-CIN-1-2|The BSL crypto interface shall retrieve certificates.|BSL_54 (Crypto Retrieving Certificates)|Pass|
BSL-CIN-1-3|The BSL crypto interface shall store certificates.|BSL_55 (Crypto Storing Certificates)|Pass|
BSL-CIN-2-0|The BSL crypto interface shall update statistics associated with keys.|BSL_56 (Crypto Updating Statistics)|Pass|
BSL-CIN-3-0|The BSL crypto interface shall process all cryptographic primitives (such as symmetric and asymmetric cipher operations, key agreement and key derivation, and random number generation).|BSL_57 (Processing Crypto Primitives)|Pass|
BSL-PIN-1-0|The BSL policy interface shall determine the security operations to be performed by the local BPA for a given set of blocks in a bundle.|BSL_58 (Policy For Local BPA)|Pass|
BSL-PIN-1-1|The BSL policy interface shall determine what security roles are performed by the local BPA for a given security operation.|BSL_59 (Policy Determining Security Roles)|Pass|
BSL-PIN-1-2|The BSL policy interface shall determine what security operations are expected to exist in a given bundle.|BSL_60 (Policy Determining Security Operations)|Pass|
BSL-PIN-2-0|The BSL policy interface shall query security context information for a given security operation. This information includes the security context identifier and parameters.|BSL_61 (Query Security Context)|Pass|
BSL-PIN-2-1|The BSL policy interface shall query what policy-provided parameters should override parameters present in security blocks.|BSL_62 (Query Policy Parameters)|Pass|
BSL-PIN-3-0|The BSL policy interface shall provide specific processing activities which are executed as part of processing a security operation.|BSL_63 (Specific Processing Activities)|Pass|
BSL-TIN-1-0|The BSL telemetry interface shall allow a host to query metrics from the BSL.|BSL_64 (Telemetry Host Query Metrics)|Pass| 
BSL-LIN-1-0|The BSL logging interface associate logging levels with log entries, to include the levels of Critical, Error, Warning, Notification, and Debug.|BSL_65 (Logging Levels)|Pass|
BSL-LIN-2-0|The BSL logging interface annotate log entries with metadata related to time and process doing the logging.|BSL_66 (Log Entries With Metadata)|Pass|
BSL-LIN-3-0|The BSL logging interface shall truncate the length of individual log entries to stay within configured limits.|BSL_67 (Truncate Log Entries)|Pass|
BSL-LIN-4-0|The BSL logging interface shall determine whether an attempt to log an event succeeded.|BSL_68 (Successful Log Attempt)|Pass|
BSL-SVC-1-0|The BSL shall request from all policy providers the specific policy associated with a bundle at the current node.|BSL_69 (Policy At Current Node)|Pass|
BSL-SVC-1-1|The BSL shall validate and prioritize security policy statements before applying them to a bundle.|BSL_70 (Validating Policy Statements)|Pass|
BSL-SVC-2-0|After the BSL validates security policy for a bundle, the BSL shall coordinate functions of the associated security context to apply that rule.|BSL_71 (Coordinate Functions)|Pass|
BSL-SVC-3-0|The BSL shall perform the processing action(s) provided by a security policy rule when a security processing failure occurs.|BSL_72 (Processing Actions From Failure)|Pass|
BSL-CFG-1-0|The BSL shall establish a catalog of settings that users may configure at run-time.|BSL_73 (Settings Catalog)|Pass|
BSL-CFG-2-0|The BSL shall allow parameterization via configuration files and environment variables.|BSL_74 (Parameterization Via Configuration)|Pass|
BSL-CFG-3-0|The BSL shall embed build information into runtime artifacts|BSL_75 (Embedding Information)|Pass|
BSL-CFG-4-0|The BSL shall embed version into the executable, and be identified when running the application.|BSL_76 (Embedding Version)|Pass|
BSL-CFG-5-0|The BSL shall provide a catalog of configurable compile-time items.|BSL_77 (Compile Time Catalog)|Pass|
BSL-CFG-6-0|The BSL shall provide a catalog of configurable run-time items.|BSL_78 (Run Time Catalog)|Pass|
BSL-CFG-7-0|The BSL shall support parameterization by compiler command line arguments and configuration files.|BSL_79 (Compiler Command Line Arguments)|Pass|
BSL-PFR-1-0|The BSL shall compile using strict compiler flags for error and warning checks.|BSL_80 (Strict Compiler Flags)|Pass|
BSL-PFR-2-0|The BSL telemetry interfaces shall support asynchronous operation.|BSL_81 (Supporting Asynchronous Operations)|Pass|
BSL-SEC-1-0|The BSL shall delegate all cryptographic functions to an external library accessibly only through the crypto interface.|BSL_82 (Delegate Crypto Functions)|Pass|
BSL-SEC-2-0|The BSL shall delegate the handling and storage of all cryptographic key material to external libraries.|BSL_83 (Delegate Handling And Storage)|Pass|
BSL-ADP-1-0|The BSL shall provide an API to register security contexts.|BSL_84 (Register Security Contexts)|Pass|
BSL-ADP-2-0|The BSL shall provide an API to register policy providers.|BSL_85 (Register Policy Providers)|Pass|
BSL-ADP-3-0|The BSL shall use an abstraction layer to avoid OS-specific operations.|BSL_86 (Use Abstraction Layer)|Pass| 
BSL-ADP-4-0|The BSL crypto function interface shall be stateless.|BSL_87 (Stateless Crypto Function)|Pass|

# 5. Improvements

These improvements are issues identified by the label [`enhancement`](https://github.com/orgs/NASA-AMMOS/projects/12/views/7?sliceBy%5Bvalue%5D=enhancement) in the source repository.

The following are issues for the v1.1.0 milestone.

Issue ID|Description|Verification Procedure ID|Test Status
--:|--|--|:-:
47| Mock BPA add warnings about transmitted or received bundle constraints | Regression | Pass
61| get_target_block_id will not work if there are multiple blocks of target type | Regression | Pass
76| Create Init functions for structs in unit tests | Regression | Pass
81| BSLP_PolicyProvider_t Should have an Init / API | Regression | Pass
109| Refactor JSON to only parse file(s) once in MockBPA | Regression | Pass
110| Better managing of keys in Crypto Library key registry | Regression | Pass
135| Add option for integration into ION | Regression | Pass

The following are issues for the v2.0.0 milestone.

Issue ID|Description|Verification Procedure ID|Test Status
--:|--|--|:-:
69|Separate notions of "Param" vs "Option" | Regression | Pass
71|Clean up / Remove "ResponseSet" | Regression | Pass
75|Clean up initializer lists in unit tests | Regression | Pass
132|Support for BPSec COSE context | Regression | Pass
184|Call security context validate functions in backend security context implementation | Regression | Pass
201|Add pkg-config file to support version detection | Regression | Pass
315|Change policy config mutex to rwlock | Regression | Pass

# 6. Defect Corrections

These defect corrections are issues identified by the label [`bug`](https://github.com/orgs/NASA-AMMOS/projects/12/views/7?sliceBy%5Bvalue%5D=bug) in the source repository.
Each defect correction was validated against the Regression suite, which includes specific associated verification procedure(s), if applicable.

The following are issues for the v1.1.0 milestone.

Issue ID|Description|Verification Procedure ID|Test Status
--:|--|--|:-:
123| Move log writer thread into host / Mock BPA | Regression | Pass
133| Support memory management through callbacks | Regression | Pass
134| Add ifndef checks to CHK* #defines | Regression | Pass
151| Fix BCB verifier role | BSL_28 | Pass

The following are issues for the v1.1.1 milestone.

Issue ID|Description|Verification Procedure ID|Test Status
--:|--|--|:-:
197| Fix finalize call in BCB decrypt | BSL_28 | Pass

The following are issues for the v1.1.2 milestone.

Issue ID|Description|Verification Procedure ID|Test Status
--:|--|--|:-:
301| Test too-short and too-long wrapped key cases for SC 1 and 2 | Regression | Pass
302| Disallow non-parameter IDs from ASB content | Regression | Pass

The following are issues for the v2.0.0 milestone.

Issue ID|Description|Verification Procedure ID|Test Status
--:|--|--|:-:
209|Logging at DEBUG level always filtered out | BSL_65 | Pass
212|Security operation option injection susceptibility | BSL_26 | Pass 
221|BSL does not cleanly handle unknown context ID | BSL_71 | Pass
230|Crypto key handles need to be reference counted | BSL_53 | Pass 
243|Casting in BSL_Crypto_UnwrapKey() is unsafe on Solaris SPARC | BSL_57 | Pass | 
248|Install public headers with fine-grained selection | Regression | Pass 
270|Uninitialized BSL_Data_t btsd_copy used when a block's btsd_len is 0 | BSL_12 | Pass 
283|Policy options ignored for default contexts variant and IPPT/AAD scope | BSL_62 | Pass
295|Sample PP rule_id and desc are being conflated | Regression | Pass
296|Sample PP unsafe unchecked uses of c-string pointers | Regression | Pass 
301|Test too-short and too-long wrapped key cases for SC 1 and 2 | BSL_53, BSL_57 | Pass 
302|Disallow non-parameter IDs from ASB content | BSL_25, BSL_26 | Pass
313|Remove unused error counter | Regression | Pass
323|Support authtag appended to ciphertext at verify/accept | BSL_28, BSL_31 | Pass
333|BSL was not using block processing flags to determine reaction to invalid ASB | BSL_10, BSL_33 | Pass
335|Security context registration cannot handle negative IDs | BSL_84 | Pass |


# 7. Sustaining Activities

These sustaining activities are issues identified by the label [`sustainment`](https://github.com/orgs/NASA-AMMOS/projects/12/views/7?sliceBy%5Bvalue%5D=sustainment) in the source repository.

The following are issues for the v1.1.0 milestone.

Issue ID|Description|Status
--:|--|:-:
24| Remove block count limit in mock BPA | Completed
36| bsl_mock_encode_bundle() should not be sorting blocks | Completed
67| SHA Variant should be uint64_t, not size_t | Completed
125| RPM packaging discrepancies | Completed
130| Move test keys out of source tree | Completed
152| BCB source should set sec block number in sec oper (backend sec ctx) | Completed
153| Update MockBPA tests to send to overlayer socket; update test policy to appin loc | Completed
164| Move JSON policy parsing out of Mock BPA to Sample PP | Completed

The following are issues for the v1.1.2 milestone.

Issue ID|Description|Status
--:|--|:-:
337| Compiler error due to OPLIST inconsistencies in Mock BPA | Completed

The following are issues for the v2.0.0 milestone.

Issue ID|Description|Status
--:|--|:-:
87|The BSL decodes the ASB multiple times for the same security block | Completed
126|Improve format consistency | Completed
170|Refactor internal structure to organize sec results by target | Completed
171|Refactor abs sec block target list as array rather than m-list | Completed
176|Tidying and Housekeeping of CryptoInterface.h | Completed
178|Replace Mock BPA crc16 and crc32 functions | Completed
181|Consider if block should be created by inspect function or backend security context (BIB/BCB Source functions) | Completed
191|Share CMake args with dependency builds | Completed
192|Remove DESTDIR from qcbor and unity -DCMAKE_INSTALL_PREFIX flag | Completed
205|Constrain Mock BPA for QCBOR issue 379 | Completed
207|SecOutcome allocation serves no purpose and wastes memory | Completed
222|All headers should have C++ extern block | Completed
223|JSON policy provider: event_set parsed from "root" rather than "policyrule_set" | Completed
228|pkg-config related suggestions | Completed
245|Need a SW-crypto key store interface to allow persistence | Completed
290|BIB attempts to verify encrypted target | Completed
291|MockBPA block indexing list invalid after removal | Completed
318|All uses of SeqReader need to be guarded | Completed
319|Move bundle ref state into backend | Completed
337|Compiler error due to OPLIST inconsistencies in Mock BPA | Completed


# 8. Other

These other items are issues identified by the label [`documentation`](https://github.com/orgs/NASA-AMMOS/projects/12/views/7?sliceBy%5Bvalue%5D=documentation) in the source repository.

Issue ID|Description|Status
--:|--|:-:
146 | Update SRD | Completed
256 | Fix in-source documentation for Sample Policy Provider | Completed
288 | Define a schema for Sample PP config syntax | Completed
300 | Reconcile SECURITY.md and CONTRIBUTING.md about advisory submission | Completed
342 | Add Doc ID to the BSL SIS | Completed


# 9. Additional Testing

Early integration support has been provided by the ION project and Unibo-BP project.
This level of integration testing is performed outside the BSL project and communicated back via GitHub issue tickets.

Portions of the BSL regression testing have been derived from CCSDS-profile test vectors used to validate implementations of that profile.

# 10. Test Case Explanations

All tests passed, details on specific cases is given in the Test Plan document.

# 11. Software Status

The SLOC counts were made from a git clone using the commands:
```sh
cloc ./src/ '--include-lang=C,C/C++ Header'
cloc --git --diff v1.1.0 main --match-d '/src/' '--include-lang=C,C/C++ Header'
```

| Component | Code Size | SLOC Added | SLOC Deleted | SLOC Changed |
| :-: | --: | --: | --: | --: |
| BSL | 14394 | 10942 | 6159 | 601 |

Test coverage was taken from the GitHub action for SonarCloud reporting, which includes unit test and Mock BPA test execution.

| Source Directory | Line Rate |
| :-- | --: |
| `bsl/front` | 86.6%
| `bsl/dynamic` | 86.3%
| `bsl/crypto` | 88.7%
| `bsl/sample_pp` | 76.5%
| `bsl/default_sc` | 73.3%
| `bsl/cose_sc` | 82.1%
| `bsl/mock_bpa` | 86.0%

| CM Tool | CM Repository |
| -- | -- |
| Git | https://github.com/NASA-AMMOS/BSL/ | 


# 12. Code Scanning and Disposition Status

Static Analysis results:

[CodeQL Analysis](https://github.com/NASA-AMMOS/BSL/security/code-scanning): all issues closed

[SonarCloud Analysis](https://sonarcloud.io/project/issues?issueStatuses=OPEN%2CCONFIRMED&id=NASA-AMMOS_BSL): all Security, Reliability, and Blocker-severity issues closed

BSL v2.0 - Last Scanned on 21 September 2026.

| Category | Blocker | High | Medium | Low |
| -- | --: | --: | --: | --: |
| Security Issues - To Review | 0 | 0 | 0 | 0 |
| Security Issues - Open & Confirmed | 0 | 0 | 0 | 0 |
| Security Issues - Accepted | 0 | 0 | 0 | 0 |

# 13. Open Defect Summary

The [GitHub ticket list](https://github.com/NASA-AMMOS/BSL/issues?q=is%3Aissue%20state%3Aopen%20no%3Amilestone%20label%3Abug) shows bugs that are still open and not assigned a milestone.

| Issue  ID | Description | Criticality
| --- | --- | ---
| 217 | Implement COSE_Mac use with multiple recipients | CRIT-4
| 220 | Implement COSE_Encrypt with multiple recipients | CRIT-4
| 254 | Do not accept/validate BIB if a different BCB is targeting that BIB | CRIT-3
| 328 | No way to chain policy operations after some are executed | CRIT-4
| 330 | Support authtag concatenation to ciphertext at source | CRIT-4
| 345 | No ability to deterministically control some SC 1 and 2 behavior | CRIT-4
| 351 | Provide ION-config-compatible incremental policy updates | CRIT-3

| Criticality | Count
| --- | :--
| [CRIT-1](https://github.com/NASA-AMMOS/BSL/issues?q=is%3Aissue%20state%3Aopen%20no%3Amilestone%20label%3ACRIT-1) | 0
| [CRIT-2](https://github.com/NASA-AMMOS/BSL/issues?q=is%3Aissue%20state%3Aopen%20no%3Amilestone%20label%3ACRIT-2) | 0
| [CRIT-3](https://github.com/NASA-AMMOS/BSL/issues?q=is%3Aissue%20state%3Aopen%20no%3Amilestone%20label%3ACRIT-3) | 2
| [CRIT-4](https://github.com/NASA-AMMOS/BSL/issues?q=is%3Aissue%20state%3Aopen%20no%3Amilestone%20label%3ACRIT-4) | 5

# 14. Action Item Status

| AI | Description | Status |
| -- | -- | :-: |
| _N/A_

# 15. Deviations

Deviations during this release have been documented in the [Release Plan](BSL-v2.0-Release-Plan#deviations).