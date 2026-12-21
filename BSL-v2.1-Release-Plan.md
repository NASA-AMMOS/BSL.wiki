The associated repository milestones is [BSL v2.1.0](../milestone/7).

# Identification of Products

| AMMOS Configuration ID | Program Set Name | Program Set Version Number
|--|--|--
| 681.4 | Bundle Protocol Security Library | 2.1

# Release Overview

This release includes the following categories of changes:

* Updates to address received security advisories
* CRIT-3 and CRIT-4 bug fixes
* MockBPA test fixture updates for testing purposes
* Integrating CCSDS BPSec test vectors into test environment, including new CCSDS COSE test vectors
* Addition of COSE_Sign1 support within the COSE context

This release will include a change in the formal documentation review process, marking a shift from doing doc review within the internal JPL system to using the [BSL-docs](https://github.com/NASA-AMMOS/BSL-docs) repo, to keep doc review as open source as possible. The review process will be documented in detail *prior* to the start of the review so that all reviewers will know how to perform the review and so the MGSS IMSE will know how to obtain the final documents (so they can be archived).

# Release Customers

This will affect the APL COR (Common Overlay Router) project, the NASA-JPL ION project, and the Unibo-BP project by the DTN research group (DEI/ARCES) at the University of Bologna who all wish to use the v2.1 release of BSL. 

# Controlling Documents

Please refer to the [BSL Document repository](https://github.com/NASA-AMMOS/BSL-docs) for all publicly accessible BSL documentation.

# Process Deviations

Given that the development of BSL is subcontracted to the Applied Physics Lab (APL), labor rates are proprietary. Individual line-item work estimates will not be provided as such estimates could potentially be used to "back out" labor rates for this task. In addition, this task is tracked in a Github wiki, and this information should not be publicly accessible. APL and AEM will monitor costs and immediately notify the Business Office if any concerns arise.

Moreover, if higher priority RLIs take more resources than originally estimated, lower priority items will be de-scoped to stay within budget via an approved release plan deviation.  Any issues will be relayed to the Business Office as soon as possible.

# Delivery Risks

None. 

# Dependencies 

The BSL strives to avoid excessive reliance on third-party libraries and a long software supply chain. A few third-party libraries are required, however, to provide dynamic data structures for this C codebase, a unit-test driver, a CODEC for CBOR-encoded Bundle blocks, and implementations of cryptographic algorithms. These third-party open-source libraries respectively are m*lib, Unity, QCBOR, and OpenSSL. The following table lists *all* BSL dependencies, as well as the associated version, and any relevant licensing information.

| Dependency | Version | License | Purpose
|--|--|--|--
| QCBOR | 1.5.3 | Open source | build dependency, a CODEC for CBOR-encoded Bundle blocks(required)
| m*lib | 0.7.4 | Open source | build dependency for heap-allocated data containers (required)
| Unity | 2.6.1 | Open source | build dependency for unit test fixtures (required)
| OpenSSL | 3.5.5 | Open source | build dependency for cryptographic functions (required)
| Jansson | 2.14 | Open source | build dependency (required)
| cmake | 3.31.8 | Open source | build dependency (required)
| ninja-build | 1.10.2 | Open source | build dependency (required)
| ruby | 4.0.2 | Open source | build dependency (required)
| gcc | 11.5.0 | Open source | build dependency (required)
| valgrind | 3.26.0 | Open Source | build dependency (required)
| doxygen | 1.16.1 | Open source | generating documentation (optional)
| graphviz | 15.1.4 | Open source | generating documentation (optional)
| plantuml | 1.2026.2 | Open source | generating documentation (optional)
| bibtex | 0.99e | Open source | generating documentation (optional)
| asciidoctor | 2.0.26 | Open source | generating documentation (optional)

# Release Activities

| Milestone | Scheduled Date
|--|--
| Development Period of Performance | 20 November 2026 - 16 February 2027
| TRR Documentation Freeze | 26 February 2027
| Test Readiness Review | 04 March 2027
| DDR Documentation Freeze | 23 April 2027
| Delivery and Deployment Review | 29 April 2027
| BSL v2.1 Release Available | 06 May 2027

# Current Release Line Items

## Requirements

No specific issues.

## Improvements

Specific issues with `enhancement` label:

| Ticket | Customer | Security-related |
|--|--|--|
| [#346 Implement COSE_Sign1 use](https://github.com/NASA-AMMOS/BSL/issues/346) |  | no |
| [#352 Provide public API to remove registered policy providers](https://github.com/NASA-AMMOS/BSL/issues/352) |  | no |
| [#358 Handle asymmetric key material](https://github.com/NASA-AMMOS/BSL/issues/358) |  | no |

Total: 3


## Defect Repairs

Specific issues with `bug` label:

| Ticket | Customer | Security-related | Criticality |
|--|--|--|--|
| [#254 Do not accept/validate BIB if a different BCB is targeting that BIB](https://github.com/NASA-AMMOS/BSL/issues/254) |  | no | CRIT-3 | 
| [#330 Support authtag concatenation to ciphertext at source](https://github.com/NASA-AMMOS/BSL/issues/330) |  | no | CRIT-4 |
| [#351 Provide ION-config-compatible incremental policy updates](https://github.com/NASA-AMMOS/BSL/issues/351) |  | no | CRIT-3 |  

Total: 3

## Sustaining Activities

Specific issues with `sustainment` label:

| Ticket | Customer | Security-related | 
|--|--|--|
| [#154 Get CCSDS Test vectors in working state](https://github.com/NASA-AMMOS/BSL/issues/154) |  | no | 
| [#177 Verify validity of requirements test vectors BSL_17 and BSL_45](https://github.com/NASA-AMMOS/BSL/issues/177) |  | no |
| [#208 Assert macro used on external supplied data](https://github.com/NASA-AMMOS/BSL/issues/208) |  | no | 
| [#282 CMake warnings about deprecated behaviors](https://github.com/NASA-AMMOS/BSL/issues/282) |  | no | 
| [#294 Current secop member leaks sample policy implementation details](https://github.com/NASA-AMMOS/BSL/issues/294) |  | no |  
| [#344 Move RFC9172 checks out of SC to Backend](https://github.com/NASA-AMMOS/BSL/issues/344) |  | no | 
| [#359 Improve coverage on bsl_front and bsl_dynamic libraries](https://github.com/NASA-AMMOS/BSL/issues/359) |  | no |  
| [#360 Improve coverage on bsl_crypto library](https://github.com/NASA-AMMOS/BSL/issues/360) |  | no | 
| [#361 Improve coverage on bsl_sample_pp library](https://github.com/NASA-AMMOS/BSL/issues/361) |  | no |  

Total: 9


## Documentation

No documentation tickets at this time.

Other documents:
* TRR presentation
* SIS
* DDR presentation

There are additional BSL documents that will be updated this release cycle that are not found in the publicly available [bsl-docs](https://github.com/NASA-AMMOS/BSL-docs) repository, so they are not listed here. This release plan only refers to publicly available information, which is also why no document numbers have been included. Note that no tickets were created to track the effort of making new TRR and DDR presentations, as it was determined to be unnecessary.

## Other


| Ticket | Customer | Security-related | 
|--|--|--|
| [#180 Unit test TODOs/FIXMEs](https://github.com/NASA-AMMOS/BSL/issues/180) |  | no |  
| [#365 Explicitly Label Unit Tests with Requirement IDs](https://github.com/NASA-AMMOS/BSL/issues/365) |  | no |  
| [#372 Add unit testing of Sample PP config fragments](https://github.com/NASA-AMMOS/BSL/issues/372) |  | no | 

## Deviations

None.

# Release Plan Revision

|  | Commitments | Improvements | Defect Repairs | Sustaining Activities | Documentation | Other
|--|--|--|--|--|--|--
| First Approval (MGSSAITS-1665) | 0 | 3 | 3 | 9 | 0 | 3 |
| Second Approval | - | - | - | - | - | -
| TRR | - | - | - | - | - | -
| DDR | - | - | - | - | - | -