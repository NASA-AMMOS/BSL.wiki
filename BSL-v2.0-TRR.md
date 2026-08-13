# 1. Agenda

1. Agenda
2. Review Board
3. Software Overview
4. Work Product Status (Documents)
5. Requirements
6. Improvements
7. Defect Corrections
8. Sustaining Activities
9. Other
10. Test Objectives
11. Test Environment
12. Key Test Cases
13. Test Personnel
14. Test Effort Rationale
15. Test Constraint and Risks
16. Action Item Status
17. Deviations

# 2. Review Board (and BSL team)

|  |  | 
|--|--
| Review Board Chair | Jamie Shin
| MGSS Program Chief Engineer and Task Manager | Kyran Owen-Mankovich
| Previous Program Chief Engineer | Michele Vogt
| SQA Engineer | Lila Baez
| ASEC SSE & AMMOS Cybersecurity Engineer | Mike Pajevski
| MGSS Scheduling | Kristin Drucker and Rj Mariano
| BSL CogE | Madeline Farina
| BSL Test Lead | Joshua Stone
| BSL Test Engineer | Will Fei
| BSL Developer | Brian Sipos


# 3. Software Overview

The BPSec Library (BSL) is a software library (v2.0) and an implementation of Bundle Protocol Security (BPSec), which is the standardized mechanism for BPv7 bundle-layer security as specified in the IETF RFC 9172. The BPv7 transport protocol was developed as part of an overall Delay-Tolerant Networking (DTN) architecture for data exchange in challenging communications environments. BPv7 has been baselined for use in a variety of NASA and other space agency missions such as NASA’s LunaNet and ESA’s Moonlight  projects, and has been recommended for a variety of other IOAG and CCSDS space-networked architectures and functions. 

The BPv7 protocol data unit is the Bundle, and bundles are comprised of multiple Blocks of information. An application that produces, processes, and/or delivers bundles in compliance with the BPv7 specification is called a Bundle Protocol Agent (BPA). BPSec defines special extension blocks that carry cryptographic information related to other blocks in the same bundle. All standards-compliant BPAs must be able to process BPSec blocks in a received bundle if required by the security policy of the BPA. This project is a BPSec Library (BSL) that implements a general-purpose BPSec security block processor.  

Release information for the software can be found in the [BSL docs repository](https://github.com/NASA-AMMOS/BSL-docs).

# 4. Documents

Title | Document Number | Status
-- | -- | --
BSL TIP | DOC-005726 | Unchanged
BSL CONOPS | DOC-005727 | Unchanged
BSL SRD | DOC-005735 Rev. A | Released
BSL SIS | DOC-005835 | Unchanged
BSL Test Plan | DOC-005394 | In review
BSL Test Specification Document | DOC-005407 | In review

# 5. Requirements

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

For additional requirement information, please refer to the [Verification wiki page](https://github.com/NASA-AMMOS/BSL/wiki/BSL-v1.1-Verification). This page was created for the incremental release of BSL (v1.1) and contains the Requirements Traceability Matrix (RTM), which lists the requirement, its description, and the verification procedure. This page also contains other information like a list of test cases that pertain to regression testing. 

The [BSL Test Matrix](BSL-Test-Matrix) may also serve as a reference for additional requirement information, but be aware it is an artifact of the BSL v1.0 release and is therefore outdated in certain ways (e.g., it contains requirement BSL-GEN-2-3, which has since been removed from the SRD).

# 6. Improvements

Specific issues with the `enhancement` label completed this release cycle:

| Ticket | Customer | Security-related | Release
|--|--|--|--
| [#47 Mock BPA add warnings about transmitted or received bundle constraints](https://github.com/NASA-AMMOS/BSL/issues/47) | | no | v1.1
| [#61 get_target_block_id will not work if there are multiple blocks of target type](https://github.com/NASA-AMMOS/BSL/issues/61) | | no | v1.1
| [#69 Separate notions of “Param” vs “Option”](https://github.com/NASA-AMMOS/BSL/issues/69) |  | no | v2.0
| [#71 Clean up / Remove “ResponseSet”](https://github.com/NASA-AMMOS/BSL/issues/71) |  | no | v2.0
| [#75 Clean up initializer lists in unit tests](https://github.com/NASA-AMMOS/BSL/issues/75) |  | no | v2.0
| [#76 Create Init functions for structs in unit tests](https://github.com/NASA-AMMOS/BSL/issues/76) | | no | v1.1
| [#81 BSLP_PolicyProvider_t Should have an Init / API](https://github.com/NASA-AMMOS/BSL/issues/81) | | no | v1.1
| [#109 Refactor JSON to only parse file(s) once in MockBPA](https://github.com/NASA-AMMOS/BSL/issues/109) | | no | v1.1
| [#110 Better managing of keys in Crypto Library key registry](https://github.com/NASA-AMMOS/BSL/issues/110) | ION | no | v1.1
| [#132 Support for BPSec COSE context](https://github.com/NASA-AMMOS/BSL/issues/132) | | yes | v2.0
| [#135 Add option for integration into ION](https://github.com/NASA-AMMOS/BSL/issues/135) | ION | no | v1.1
| [#184 Call security context validate functions in backend security context implementation](https://github.com/NASA-AMMOS/BSL/issues/184) |  | no | v2.0
| [#201 Add png-config file to support version detection](https://github.com/NASA-AMMOS/BSL/issues/201) |  | no | v2.0

Total: 13

# 7. Defect Corrections

Specific issues with the `bug` label completed this release cycle:

| Ticket | Customer | Security-related | Criticality | Release
|--|--|--|--|--
| [#123 Move log writer thread into host / Mock BPA](https://github.com/NASA-AMMOS/BSL/issues/123) | | no | CRIT-3 | v1.1
| [#133 Support memory management through callbacks](https://github.com/NASA-AMMOS/BSL/issues/133) | | no | CRIT-3 | v1.1
| [#134 Add ifndef checks to CHK* #defines](https://github.com/NASA-AMMOS/BSL/issues/134) | | no | CRIT-3 | v1.1
| [#151 Fix BCB verifier role](https://github.com/NASA-AMMOS/BSL/issues/151) | | yes | CRIT-2 | v1.1
| [#197 Fix finalize call in BCB decrypt](https://github.com/NASA-AMMOS/BSL/issues/197) | | yes | CRIT-2 | v1.1
| [#209 Logging at DEBUG level always filtered out](https://github.com/NASA-AMMOS/BSL/issues/209) |  | yes | CRIT-4 | v2.0
| [#212 Security operation option injection susceptibility](https://github.com/NASA-AMMOS/BSL/issues/212) |  | no | CRIT-4 | v2.0
| [#221 BSL does not cleanly handle unknown context ID](https://github.com/NASA-AMMOS/BSL/issues/221) |  | no | CRIT-4 | v2.0
| [#230 Crypto key handles need to be reference counted](https://github.com/NASA-AMMOS/BSL/issues/230) |  | no | CRIT-4 | v2.0
| [#243 Casting size_t to int * in BSL_Crypto_UnwrapKey() is unsafe on Solaris SPARC](https://github.com/NASA-AMMOS/BSL/issues/243) | ION | no | CRIT-3 | v2.0
| [#248 Install public headers with fine-grained selection](https://github.com/NASA-AMMOS/BSL/issues/248) | | no | CRIT-4 | v2.0

Total: 11

# 8. Sustaining Activities

Specific issues with the `sustainment` label completed this release cycle:

| Ticket | Customer | Security-related | Release
|--|--|--|--
| [#24 Remove block count limit in mock BPA](https://github.com/NASA-AMMOS/BSL/issues/24) | | no | v1.1
| [#36 bsl_mock_encode_bundle() should not be sorting blocks](https://github.com/NASA-AMMOS/BSL/issues/36) | | no | v1.1
| [#67 SHA Variant should be uint64_t, not size_t](https://github.com/NASA-AMMOS/BSL/issues/67) | | no | v1.1
| [#125 RPM packaging discrepancies](https://github.com/NASA-AMMOS/BSL/issues/125) | | no | v1.1
| [#126 Improve format consistency](https://github.com/NASA-AMMOS/BSL/issues/126) |  | no | v2.0
| [#130 Move test keys out of source tree](https://github.com/NASA-AMMOS/BSL/issues/130) | | no | v1.1
| [#152 BCB source should set sec block number in sec per (backend sec ctx)](https://github.com/NASA-AMMOS/BSL/issues/152) | | no | v1.1
| [#153 Update MockBPA tests to send to overlay socket; update test policy to appin loc](https://github.com/NASA-AMMOS/BSL/issues/153) | | no | v1.1
| [#164 Move JSON policy parsing out of Mock BPA to Sample PP](https://github.com/NASA-AMMOS/BSL/issues/164) | ION | no | v1.1
| [#170 Refactor internal structure to organize sec results by target](https://github.com/NASA-AMMOS/BSL/issues/170) |  | no | v2.0
| [#171 Refactor abs sec block target list as array rather than m-list](https://github.com/NASA-AMMOS/BSL/issues/171) |  | no | v2.0
| [#176 Tidying and Housekeeping of CryptoInterface.h](https://github.com/NASA-AMMOS/BSL/issues/176) |  | no | v2.0
| [#178 Replace Mock BPA crc16 and crc32 functions](https://github.com/NASA-AMMOS/BSL/issues/178) |  | no | v2.0
| [#181 Consider if block should be created by inspect function or backend security context (BIB/BCB Source functions)](https://github.com/NASA-AMMOS/BSL/issues/181) |  | no | v2.0
| [#191 Share CMake args with dependency builds](https://github.com/NASA-AMMOS/BSL/issues/191) |  | no | v2.0
| [#192 Remove DESTDIR from qcbor and unity - DCMAKE_INSTALL_PREFIX flag](https://github.com/NASA-AMMOS/BSL/issues/192) |  | no | v2.0
| [#205 Constrain Mock BPA for QCBOR issue 379](https://github.com/NASA-AMMOS/BSL/issues/205) |  | no | v2.0
| [#207 SecOutcome allocation serves no purpose and wasted memory](https://github.com/NASA-AMMOS/BSL/issues/207) |  | no | v2.0
| [#222 All headers should have C++ extern block](https://github.com/NASA-AMMOS/BSL/issues/222) |  | no | v2.0
| [#228 pkg-config related suggestions](https://github.com/NASA-AMMOS/BSL/issues/228) |  | no | v2.0
| [#245 Need a SW-crypto key store interface to allow persistence](https://github.com/NASA-AMMOS/BSL/issues/245) | ION | yes | v2.0

Total: 21

# 9. Other

Specific issues with the `documentation` label completed this release cycle:

| Ticket | Customer | Security-related | Release
|--|--|--|--
| [#146 Update SRD](https://github.com/NASA-AMMOS/BSL/issues/146) |  | no | v2.0
| [#147 Update User Guide](https://github.com/NASA-AMMOS/BSL/issues/147) | | no | v2.0
| [#223 JSON policy provider: event_set parsed from “root” rather than “policyrule_set”](https://github.com/NASA-AMMOS/BSL/issues/223) |  | no | v2.0
| [#256 Fix in-source documentation for Sample Policy Provider](https://github.com/NASA-AMMOS/BSL/issues/256) | | no | v2.0

Total: 4

Note: RLI #147 "Update User Guide" is still open and therefore not listed in this table because updates to the Product and User Guide are not due until 9/24/2026.

# 10. Test Objectives

The BSL is a library and the objective of testing is to ensure the library performs its expected behaviors in accordance with the requirements. 

# 11. Test Environment

The overall purpose is to make test results reproducible for the users. All testing happens as a single library instance on a single "mock BPA" node. There are no requirements or expectations about integrating with any particular real BPA or any multiple node test cases. Certain requirements for the overall environment are as follows:

- Must be RedHat Enterprise 9 
- Must have FIPS 140 enabled at OS install
- Must have SE Linux enabled
- Since the BSL software will be configuration managed as rpm packages, the test executor must interact with tests via command prompt/terminal

Note that we describe in more detail the Test Environment in the Acceptance Test Plan. 

# 12. Key Test Cases

BSL requirements are verified via two Key Test Cases/Types:

* Mock BPA
* Unit Test

## Mock BPA
The test team performs black box testing through a simulated Bundle Protocol Agent called the Mock BPA. Testers input a predefined bundle hex string into the Mock BPA and observe the resultant bundle modified by the BSL and outputted by the BPA. An example case for such usage is when a block needs to be removed from a bundle.

## Unit Tests
Since BSL is a library it contains some functionality that is not visible using the Mock BPA only. For those tests, the test teams reuses unit tests created by the software developers. These unit tests are independently reviewed by the test team to ensure that the tests operate as defined

There are no requirements or expectations about integrating with any particular real BPA or any multiple node test cases.

# 13. Test Personnel

| Person | Role | Expected Testing Time
|--|--|--
| Madeline Farina | Task Manager and Cognizant Engineer | 20 hours
| Joshua Stone | Test Lead | 40 hours
| Brian Sipos | BSL Developer | 20 hours

We expect to spend less time on testing this release cycle compared to BSL v1.0 because we are largely doing regression testing. Note that below it is mentioned tests will take a total time of 72 hours to complete, but we are including a buffer of staff time allocated for identifying the bundles that are needed for the Mock BPA input, dry runs, bug fixes, and review of unit tests. Sufficient budget remains for conducting the testing. All three testers are allocated in the current BSL staff plan for working on this project.

# 14. Test Effort Rationale

| Milestone | Estimated Date
|--|--
| BSL v2.0 Code Freeze | 7/31/2026
| TRR | 8/13/2026
| Begin test execution | 8/14/2026
| End test execution | 9/21/2026
| Test Closure Report | 9/24/2026
| DDR | 10/8/2026

For test effort amount, the estimate is that each test will likely take a minimal amount of time per test execution, e.g. 5 minutes, and there are 86 tests to complete for a total effort of 430 minutes or ~72 staff hours. 

There are no external organization dependencies.

# 15. Test Constraint And Risks

Because the BSL is a library and its Mock BPA can operate in isolation, testing doesn't require external systems or resources. The lack of constraints means there are no risks to being able to execute the tests. 

# 16. Action Item Status

The only action item is MGSSAITS-1924 - BSL 1.0 Delivery and Deployment Review (DDR). It has been submitted for closure. All actions associated with the DDR are done. It was awaiting MGSSAITS-1935 - BSL SRD Rev. A update (released 7/13/2026).

# 17. Deviations

The following table contains any RLIs that were completed this release cycle but are not currently in the BSL v2.0 Release Plan (i.e., these RLIs capture any additional work done not initially described in the RP): 

| Ticket | Customer | Security-related | Release | Type |
|--|--|--|--|--|
| [#170 Refactor internal structure to organize sec results by target](https://github.com/NASA-AMMOS/BSL/issues/170) |  | no | v2.0 | sustainment
| [#171 Refactor abs sec block target list as array rather than m-list](https://github.com/NASA-AMMOS/BSL/issues/171) |  | no | v2.0 | sustainment
| [#191 Share CMake args with dependency builds](https://github.com/NASA-AMMOS/BSL/issues/191) |  | no | v2.0 | sustainment
| [#192 Remove DESTDIR from qcbor and unity - DCMAKE_INSTALL_PREFIX flag](https://github.com/NASA-AMMOS/BSL/issues/192) |  | no | v2.0 | sustainment
| [#205 Constrain Mock BPA for QCBOR issue 379](https://github.com/NASA-AMMOS/BSL/issues/205) |  | no | v2.0 | sustainment
| [#207 SecOutcome allocation serves no purpose and wasted memory](https://github.com/NASA-AMMOS/BSL/issues/207) |  | no | v2.0 | sustainment
| [#209 Logging at DEBUG level always filtered out](https://github.com/NASA-AMMOS/BSL/issues/209) |  | yes | v2.0 | bug (CRIT-4)
| [#212 Security operation option injection susceptibility](https://github.com/NASA-AMMOS/BSL/issues/212) |  | no | v2.0 | bug (CRIT-4)
 [#221 BSL does not cleanly handle unknown context ID](https://github.com/NASA-AMMOS/BSL/issues/221) |  | no | v2.0 | bug (CRIT-4)
| [#222 All headers should have C++ extern block](https://github.com/NASA-AMMOS/BSL/issues/222) |  | no | v2.0 | sustainment
| [#223 JSON policy provider: event_set parsed from "root" rather than "policyrule_set"](https://github.com/NASA-AMMOS/BSL/issues/223) | | no | v2.0 | sustainment
| [#228 pkg-config related suggestions](https://github.com/NASA-AMMOS/BSL/issues/228) | ION | yes | v2.0 | bug (CRIT-3)
| [#230 Crypto key. handles need to be reference counted](https://github.com/NASA-AMMOS/BSL/issues/230) | | yes | v2.0 | bug (CRIT-3)
| [#243 Casting size_t * to int * in BSL_Crypto_UnwrapKey() is unsafe on Solaris SPARC](https://github.com/NASA-AMMOS/BSL/issues/243) | ION | yes | v2.0 | bug (CRIT-3)
| [#245 Need a SW-crypto key store interface to allow persistence](https://github.com/NASA-AMMOS/BSL/issues/245) | | no | v2.0 | sustainment
| [#248 Install public headers with fine-grained sselection](https://github.com/NASA-AMMOS/BSL/issues/248) | | no | v2.0 | bug (CRIT-4)
| [#256 Fix in-source documentation for Sample Policy Provider](https://github.com/NASA-AMMOS/BSL/issues/201) | | no | v2.0 | documentation

Total: 17

Also note that tickets #214, #215, #216, #218, #219, and #231 were completed this release but are not listed in this document, the RP, or the official BSL Status Sheet because they are sub-tickets of #132 "Support for BPSec COSE context" and thereby follow different reporting rules. 

This table compares the number RLIs completed vs. the number of RLIs originally in the RP. It illustrates how much additional development was completed this release. 

| Type | Total # of RLIs in RP | Total # of RLIs in this TRR page
|--|--|--|
| Enhancement | 13 | 13
| Defect (bug) | 5 | 11
| Sustainment | 12 | 21
| Other (documentation) | 3 | 4
| Total | 33 | 49
