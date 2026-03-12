
# Identification of Products

| AMMOS Configuration ID | Program Set Name | Program Set Version Number
|--|--|--
| Unknown | Bundle Protocol Security Library | Unknown

# Release Overview

This release includes the following categories of changes:

* Updates to support integration of ION v4.2? 
* CRIT-? bug fixes 
* Updates to third-party libraries (security and otherwise)?

Note that there will be an incremental release (v1.1) for the BSL in June 2026 and a standard release (v2.0) in October 2026. 

# Release Customers

This will affect APL internal customers who wish to use the v1.1 release of BSL.

# Controlling Documents

In addition to the JPL-managed [MGSS Controlling and Reference Documents](https://wiki.jpl.nasa.gov/display/MGSS/MGSS+Controlling+and+Reference+Documents), the following documents are being used for this release:

| Title | Document Number
|--|--
| Management Plan | DOC-000175 rev A
| Task Implementation Plan | DOC-002847
| MGSS Implementation and Maintenance Task Requirements | DOC-001455 rev I
| MGSS Controlling and Reference Document | version 1.3

# Process Deviations

Given that the development of BSL is subcontracted to the Applied Physics Lab (APL), labor rates are proprietary. Individual line-item work estimates will not be provided as such estimates could potentially be used to "back out" labor rates for this task. In addition, this task is tracked in a Github wiki, and this information should not be publicly accessible. APL and AEM will monitor costs and immediately notify the Business Office if any concerns arise.

Moreover, if higher priority RLIs take more resources than originally estimated, lower priority items will be de-scoped to stay within budget via an approved release plan deviation.  Any issues will be relayed to the Business Office as soon as possible.

# Delivery Risks

None. 

# Dependencies 

Certain RLIs are dependent on third party software, those RLIs are as follows (and the associated dependency is listed in parentheses next to the RLI):

* Example: [#<ticket number> <ticket name>](../issues/<ticket number>) 

Additionally, the following RLIs were generated due to updates of third-party libraries leading to potential security concerns:

* (any Dependabot issues?)

# Release Activities

| Milestone | Scheduled Date
|--|--
| Development Period of Performance | 16 March 2026 - 12 August 2026
| Test Readiness Review | 13 August 2026
| Delivery and Deployment Review | 08 October 2026

# Current Release Line Items

## Requirements

No specific issues.

## Improvements

Specific issues with `enhancement` label:

| Ticket | Customer | Security-related | Release
|--|--|--|--|
| [#33 Bind BPA HostDescriptors to a BSL Context](../issues/33) |  | no | v1.1
| [#47 Mock BPA add warnings about transmitted or received bundle constraints](../issues/47) |  | no | v1.1
| [#61 get_target_block_id will not work if there are multiple blocks of target type](../issues/61) |  | no | v1.1
| [#35 QCBOR FinishGetSize does not set needed encoding size on small buffers](../issues/35) |  | no | v2.0 (requires bump to QCBOR dependency)
| [#37 Many index-based walking of linked lists](../issues/37) |  | no | v2.0 
| [#49 Optimize SecOps to combine into single Sec Blocks when possible](../issues/49) |  | no | v2.0
| [#54 Sample Policy PRovider SecOp ordering creates intermediate list before appending to Action](../issues/54) |  | no | v2.0
| [#66 Move function headers from Private.h to respective .h](../issues/66) |  | no | v1.1
| [#68 Index "Realized" SecOps & Existing Bundle SecOps in policy provider](../issues/68) |  | no | v2.0 
| [#69 Separate notions of "Param" vs "Options"](../issues/69) |  | no | v2.0
| [#71 Clean up / Remove "ResponseSet"](../issues/71) |  | no | v1.1
| [#75 Clean up initializer lists in unit tests](../issues/75) |  | no | v1.1
| [#76 Create Init functions for structs in unit tests](../issues/76) |  | no | v1.1
| [#81 BSLP_PolicyProvider_t Should have an Init/API](../issues/81) |  | no | v1.1
| [#109 Refactor JSON to only parse file(s) once in MockBPA](../issues/109) |  | no | v1.1 (ION)
| [#110 Better managing of keys in Crypto Library key registry](../issues/110) |  | no | v1.1
| [#123 Move log writer thread into host/Mock BPA](../issues/123) |  | no | v1.1 (ION)
| [#132 Support for BPSec COSE context](../issues/132) |  | no | v2.0 (this would be a symmetric algorithm only following CCSDS profile, separate ticket for other COSE key families)
| [#133 Support memory management through callbacks](../issues/133) |  | no | v1.1 (ION)
| [#134 Add ifndef checks to CHK* #defines](../issues/134) |  | no | v1.1 (ION)
| [#135 Add option for integration into ION](../issues/135) |  | no | v1.2 (ION)


Total: 21
* Total for v1.1: 
* Total for v2.0: 


## Defect Repairs

Specific issues with `bug` label:

| Ticket | Customer | Security-related | Criticality | Release
|--|--|--|--|--|
| [#36 bsl_mock_encode_bundle() should not be sorting blocks](../issues/36) |  | no | CRIT-? | v1.1?


Total: 1

## Sustaining Activities

Specific issues with `sustainment` label:

| Ticket | Customer | Security-related | Release
|--|--|--|--|
| [#67 SHA Variant should be uint64_t, not size_t](../issues/67) |  | no | v1.1
| [#87 The BSL decodes the ASB multiple times for the same security block](../issues/87) |  | no | v2.0
| [#122 Better handling of Valgrind false-positive](../issues/122) |  | no | v1.1 (this issue is upstream, might not be solvable)
| [#126 Improve format consistency](../issues/126) |  | no | v2.0
| [#130 Move test keys out of source tree](../issues/130) |  | no | v1.1

Total: 5
* Total for v1.1: 
* Total for v2.0: 

## Documentation

Specific issues with `documentation` label (and `documentation` label only):

| Ticket | Customer | Security-related | Release |
|--|--|--|--|
| [#136 Product Guide Updates](../issues/136) |  | no | v1.1

Total: 1


Other documents:
* Test Plan & Procedures
* Test Report
* RDD
* TRR Presentation & DDR Presentation
* Product Guide

## Other

None.

## Deviations

None. 

# Release Plan Revision

|  | Commitments | Improvements | Defect Repairs | Sustaining Activities | Documentation | Other
|--|--|--|--|--|--|--
| First Approval (MGSSAITS-1665) | ? | ? | ? | ? | ? | ?
| Second Approval |  |  |  |  |  |  |
| TRR |  |  |  |  |  |  |
| DDR |  |  |  |  |  |  |