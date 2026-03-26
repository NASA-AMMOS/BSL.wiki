
# Identification of Products

| AMMOS Configuration ID | Program Set Name | Program Set Version Number
|--|--|--
| 681.4 | Bundle Protocol Security Library | 2.0

# Release Overview

This release includes the following categories of changes:

* Updates to support integration of ION 4.2.0-a.1  
* CRIT-2 bug fixes 
* MockBPA test fixture updates for testing purposes 
* Addition of the BPSec COSE context

Note that there will be an incremental release (v1.1) for the BSL in June 2026 and a standard release (v2.0) in October 2026. 

# Release Customers

This will affect the APL COR (Common Overlay Router) project and the JPL ION project who both wish to use the v1.1 release of BSL.

# Controlling Documents

Please refer to the [BSL Document repository](https://github.com/NASA-AMMOS/BSL-docs) for all publicly accessible BSL documentation.

# Process Deviations

Given that the development of BSL is subcontracted to the Applied Physics Lab (APL), labor rates are proprietary. Individual line-item work estimates will not be provided as such estimates could potentially be used to "back out" labor rates for this task. In addition, this task is tracked in a Github wiki, and this information should not be publicly accessible. APL and AEM will monitor costs and immediately notify the Business Office if any concerns arise.

Moreover, if higher priority RLIs take more resources than originally estimated, lower priority items will be de-scoped to stay within budget via an approved release plan deviation.  Any issues will be relayed to the Business Office as soon as possible.

# Delivery Risks

None. 

# Dependencies 

The following ticket is our only dependency; it is dependent on QCBOR, which doesn't affect the v1.1 release but will affect the v2.0 release:
* [#35 QCBOR FinishGetSize does not set needed encoding size on small buffers](../issues/35) v2.0

Note that Unity and mlib are also dependencies in this repository; however, Unity is a dependency for unit test fixtures (as discussed in the BSL Product Guide), not BSL proper, and neither Unity nor mlib have a change this release which would be a release dependency. 

# Release Activities

| Milestone | Scheduled Date
|--|--
| Development Period of Performance | 27 March 2026 - 31 July 2026
| BSL v1.1 Incremental Release Available | 05 June 2026
| TRR Documentation Freeze | 06 August 2026
| Test Readiness Review | 13 August 2026
| DDR Documentation Freeze | 01 October 2026
| Delivery and Deployment Review | 08 October 2026

# Current Release Line Items

## Requirements

No specific issues.

## Improvements

Specific issues with `enhancement` label:

| Ticket | Customer | Security-related | Release
|--|--|--|--|
| [#33 Bind BPA HostDescriptors to a BSL Context](../issues/33) |  | no | v2.0
| [#35 QCBOR FinishGetSize does not set needed encoding size on small buffers](../issues/35) |  | no | v2.0 
| [#37 Many index-based walking of linked lists](../issues/37) |  | no | v2.0 
| [#47 Mock BPA add warnings about transmitted or received bundle constraints](../issues/47) |  | no | v1.1
| [#49 Optimize SecOps to combine into single Sec Blocks when possible](../issues/49) |  | no | v2.0
| [#54 Sample Policy Provider SecOp ordering creates intermediate list before appending to Action](../issues/54) |  | no | v2.0
| [#61 get_target_block_id will not work if there are multiple blocks of target type](../issues/61) |  | no | v1.1
| [#66 Move function headers from Private.h to respective .h](../issues/66) |  | no | v2.0
| [#68 Index "Realized" SecOps & Existing Bundle SecOps in policy provider](../issues/68) |  | no | v2.0 
| [#69 Separate notions of "Param" vs "Options"](../issues/69) |  | no | v2.0
| [#71 Clean up / Remove "ResponseSet"](../issues/71) |  | no | v1.1
| [#75 Clean up initializer lists in unit tests](../issues/75) |  | no | v2.0
| [#76 Create Init functions for structs in unit tests](../issues/76) |  | no | v1.1
| [#81 BSLP_PolicyProvider_t Should have an Init/API](../issues/81) |  | no | v1.1
| [#109 Refactor JSON to only parse file(s) once in MockBPA](../issues/109) | ION | no | v1.1
| [#110 Better managing of keys in Crypto Library key registry](../issues/110) |  | no | v1.1
| [#132 Support for BPSec COSE context](../issues/132) |  | no | v2.0 
| [#135 Add option for integration into ION](../issues/135) | ION | no | v1.1 


Total: 18 
* Total for v1.1: 8
* Total for v2.0: 10


## Defect Repairs

Specific issues with `bug` label:

| Ticket | Customer | Security-related | Criticality | Release
|--|--|--|--|--|
| [#123 Move log writer thread into host/Mock BPA](../issues/123) | ION | no | CRIT-2 | v1.1 
| [#133 Support memory management through callbacks](../issues/133) | ION | no | CRIT-2 | v1.1 
| [#134 Add ifndef checks to CHK* #defines](../issues/134) | ION | no | CRIT-2 | v1.1 

Total: 3 

## Sustaining Activities

Specific issues with `sustainment` label:

| Ticket | Customer | Security-related | Release
|--|--|--|--|
| [#24 Remove block count limit in mock BPA](../issues/24) |  | no | v1.1
| [#36 bsl_mock_encode_bundle() should not be sorting blocks](../issues/36) |  | no | v1.1
| [#67 SHA Variant should be uint64_t, not size_t](../issues/67) |  | no | v1.1
| [#87 The BSL decodes the ASB multiple times for the same security block](../issues/87) |  | no | v2.0
| [#122 Better handling of Valgrind false-positive](../issues/122) |  | no | v1.1 
| [#125 RPM packaging discrepancies](../issues/125) |  | no | v1.1
| [#126 Improve format consistency](../issues/126) |  | no | v2.0
| [#130 Move test keys out of source tree](../issues/130) |  | no | v1.1

Total: 8
* Total for v1.1: 6
* Total for v2.0: 2

## Documentation

Specific issues with `documentation` label (and `documentation` label only):

| Ticket | Customer | Security-related | Release |
|--|--|--|--|
| [#136 Product Guide Updates](../issues/136) |  | no | v1.1

Total: 1

Other documents:
* Software Requirements Document (SRD) 
* TRR Presentation & DDR Presentation
* Product Guide 
* User Guide 

There are additional BSL documents that will be updated this release cycle that are not found in the publicly available [bsl-docs](https://github.com/NASA-AMMOS/BSL-docs) repository, so they are not listed here. This release plan only refers to publicly available information, which is also why no document numbers have been included. Moreover, the SRD, User Guide, and TRR and DDR presentations are all listed here but do not have any tickets associated with them for the following reasons:

* **SRD**: as of right now, the only change needed will be performed by the MGSS Cybersecurity Engineer, not by the BSL development team
* **TRR and DDR presentations**: the presentation wiki pages are created and managed entirely by the BSL CogE (Task Manager) who deemed it unnecessary to track this effort via ticket
* **User Guide**: as of right now, the only change needed is updating the version references throughout the document

## Other

None.

## Deviations

None. 

# Release Plan Revision

|  | Commitments | Improvements | Defect Repairs | Sustaining Activities | Documentation | Other
|--|--|--|--|--|--|--
| First Approval (MGSSAITS-1665) | 0 | 18 | 3 | 8 | 1 | 0
| Second Approval |  |  |  |  |  |  |
| TRR |  |  |  |  |  |  |
| DDR |  |  |  |  |  |  |