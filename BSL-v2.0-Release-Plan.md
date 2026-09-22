The associated repository milestones are [BSL v1.0.0](https://github.com/NASA-AMMOS/BSL/milestone/3), [BSL v1.1.1](https://github.com/NASA-AMMOS/BSL/milestone/5), [BSL v1.1.2](https://github.com/NASA-AMMOS/BSL/milestone/6), and [BSL v2.0.0](https://github.com/NASA-AMMOS/BSL/milestone/4).

# Identification of Products

| AMMOS Configuration ID | Program Set Name | Program Set Version Number
|--|--|--
| 681.4 | Bundle Protocol Security Library | 2.0

# Release Overview

This release includes the following categories of changes:

* Updates to support integration into ION 4.2.0-a.1  
* Updates to support integration into Unibo-BP
* Address received security advisories
* CRIT-2 and CRIT-3 bug fixes
* MockBPA test fixture updates for testing purposes
* Addition of the BPSec COSE context
* Align with CCSDS test vectors

> [!NOTE]
> There is an incremental release (v1.1) for the BSL in June 2026 and a standard release (v2.0) in October 2026.
> In parallel with the v2.0.0 release is a v1.1.2 patch release to address security issues.

> [!NOTE]
> There was also a release plan revision in June 2026 for v2.0 to de-scope certain RLIs and add in other RLIs, as per the guidelines described in the Process Deviations section below.

# Release Customers

This will affect the APL COR (Common Overlay Router) project, the NASA-JPL ION project, and the Unibo-BP project by the DTN research group (DEI/ARCES) at the University of Bologna who all wish to use the v1.1 release of BSL.
Unibo-BP are also investigating use of BSL v2.0 based on its pre-release condition. 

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

| Ticket | Customer | Security-related | Release | Deviation
|--|--|--|--|--|
| [#47 Mock BPA add warnings about transmitted or received bundle constraints](https://github.com/NASA-AMMOS/BSL/issues/47) |  | no | v1.1.0
| [#49 Optimize SecOps to combine into single Sec Blocks when possible](https://github.com/NASA-AMMOS/BSL/issues/49) |  | no | v2.0.0 |
| [#61 get_target_block_id will not work if there are multiple blocks of target type](https://github.com/NASA-AMMOS/BSL/issues/61) |  | no | v1.1.0
| [#68 Index "Realized" SecOps & Existing Bundle SecOps in policy provider](https://github.com/NASA-AMMOS/BSL/issues/68) |  | no | v2.0.0 |
| [#69 Separate notions of "Param" vs "Options"](https://github.com/NASA-AMMOS/BSL/issues/69) |  | no | v2.0.0
| [#71 Clean up / Remove "ResponseSet"](https://github.com/NASA-AMMOS/BSL/issues/71) |  | no | v2.0.0
| [#75 Clean up initializer lists in unit tests](https://github.com/NASA-AMMOS/BSL/issues/75) |  | no | v2.0.0
| [#76 Create Init functions for structs in unit tests](https://github.com/NASA-AMMOS/BSL/issues/76) |  | no | v1.1.0
| [#81 BSLP_PolicyProvider_t Should have an Init/API](https://github.com/NASA-AMMOS/BSL/issues/81) |  | no | v1.1.0
| [#109 Refactor JSON to only parse file(s) once in MockBPA](https://github.com/NASA-AMMOS/BSL/issues/109) | ION | no | v1.1.0
| [#110 Better managing of keys in Crypto Library key registry](https://github.com/NASA-AMMOS/BSL/issues/110) |  | no | v1.1.0
| [#132 Support for BPSec COSE context](https://github.com/NASA-AMMOS/BSL/issues/132) |  | no | v2.0.0
| [#135 Add option for integration into ION](https://github.com/NASA-AMMOS/BSL/issues/135) | ION | no | v1.1.0
| [#184 Call security context validate functions in backend security context implementation](https://github.com/NASA-AMMOS/BSL/issues/184) |  | no | v2.0.0 | new
| [#201 Add pkg-config file to support version detection](https://github.com/NASA-AMMOS/BSL/issues/201) | ION | no | v2.0.0 | new
| [#315 Change policy config mutex to rwlock](https://github.com/NASA-AMMOS/BSL/issues/315) |  | no | v2.0.0 | new

Total: 16

Note that if an RLI has "new" in the Deviation column, that indicates it was added during the release plan revision in June 2026 or during testing.

## Defect Repairs

Specific issues with `bug` label:

| Ticket | Customer | Security-related | Criticality | Release | Deviation |
|--|--|--|--|--|--|
| [#123 Move log writer thread into host/Mock BPA](https://github.com/NASA-AMMOS/BSL/issues/123) | ION | no | CRIT-3 | v1.1.0 | 
| [#133 Support memory management through callbacks](https://github.com/NASA-AMMOS/BSL/issues/133) | ION | no | CRIT-3 | v1.1.0 |
| [#134 Add ifndef checks to CHK* #defines](https://github.com/NASA-AMMOS/BSL/issues/134) | ION | no | CRIT-3 | v1.1.0 |
| [#151 Fix BCB verifier role](https://github.com/NASA-AMMOS/BSL/issues/151) |  | yes | CRIT-2 | v1.1.0 | new
| [#197 Fix finalize call in BCB decrypt](https://github.com/NASA-AMMOS/BSL/issues/197) |  | yes | CRIT-2 | v1.1.1 | new
| [#209 Logging at DEBUG level always filtered out](https://github.com/NASA-AMMOS/BSL/issues/209) |  | no | CRIT-4 | v2.0.0 | new
| [#212 Security operation option injection susceptibility](https://github.com/NASA-AMMOS/BSL/issues/212) |  | yes | CRIT-4 | v2.0.0 | new
| [#221 BSL does not cleanly handle unknown context ID](https://github.com/NASA-AMMOS/BSL/issues/221) |  | no | CRIT-4 | v2.0.0 | new
| [#230 Crypto key handles need to be reference counted](https://github.com/NASA-AMMOS/BSL/issues/230) |  | no | CRIT-4 | v2.0.0 | new
| [#243 Casting in `BSL_Crypto_UnwrapKey()` is unsafe on Solaris SPARC](https://github.com/NASA-AMMOS/BSL/issues/243) |  | yes | CRIT-3 | v2.0.0 | new
| [#248 Install public headers with fine-grained selection](https://github.com/NASA-AMMOS/BSL/issues/248) |  | no | CRIT-4 | v2.0.0 | new
| [#253 Security blocks cannot target bundles if 'bundle is a fragment' flag (bit 0) is set](https://github.com/NASA-AMMOS/BSL/issues/253) |  | no | CRIT-4 | v2.0.0 | new
| [#270 Uninitialized `BSL_Data_t btsd_copy` used when a block's `btsd_len` is 0](https://github.com/NASA-AMMOS/BSL/issues/270) |  | no | CRIT-3 | v2.0.0 | new
| [#283 Policy options ignored for default contexts variant and IPPT/AAD scope](https://github.com/NASA-AMMOS/BSL/issues/283) |  | yes | CRIT-4 | v2.0.0 | new
| [#295 Sample PP rule_id and desc are being conflated](https://github.com/NASA-AMMOS/BSL/issues/295) |  | no | CRIT-4 | v2.0.0 | new
| [#296 Sample PP unsafe unchecked uses of c-string pointers](https://github.com/NASA-AMMOS/BSL/issues/296) |  | no | CRIT-4 | v2.0.0 | new
| [#301 Test too-short and too-long wrapped key cases for SC 1 and 2](https://github.com/NASA-AMMOS/BSL/issues/301) |  | yes | CRIT-3 | v1.1.2 | new
| [#302 Disallow non-parameter IDs from ASB content](https://github.com/NASA-AMMOS/BSL/issues/302) |  | yes | CRIT-3 | v1.1.2 | new
| [#313 Remove unused error counter](https://github.com/NASA-AMMOS/BSL/issues/313) |  | no | CRIT-4 | v2.0.0 | new
| [#323 Support authtag appended to ciphertext at verify/accept](https://github.com/NASA-AMMOS/BSL/issues/323) |  | no | CRIT-4 | v2.0.0 | new
| [#333 BSL was not using block processing flags to determine reaction to invalid ASB](https://github.com/NASA-AMMOS/BSL/issues/333) |  | no | CRIT-4 | v2.0.0 | new
| [#335 Security context registration cannot handle negative IDs](https://github.com/NASA-AMMOS/BSL/issues/335) |  | no | CRIT-3 | v2.0.0 | new

Total: 22


## Sustaining Activities

Specific issues with `sustainment` label:

| Ticket | Customer | Security-related | Release | Deviation |
|--|--|--|--|--|
| [#24 Remove block count limit in mock BPA](https://github.com/NASA-AMMOS/BSL/issues/24) |  | no | v1.1.0 |
| [#36 bsl_mock_encode_bundle() should not be sorting blocks](https://github.com/NASA-AMMOS/BSL/issues/36) |  | no | v1.1.0 |
| [#67 SHA Variant should be uint64_t, not size_t](https://github.com/NASA-AMMOS/BSL/issues/67) |  | no | v1.1.0 |
| [#87 The BSL decodes the ASB multiple times for the same security block]() |  | no | v2.0.0 | new
| [#125 RPM packaging discrepancies](https://github.com/NASA-AMMOS/BSL/issues/125) |  | no | v1.1.0 |
| [#126 Improve format consistency](https://github.com/NASA-AMMOS/BSL/issues/126) |  | no | v2.0.0 |
| [#130 Move test keys out of source tree](https://github.com/NASA-AMMOS/BSL/issues/130) |  | no | v1.1.0 |
| [#152 BCB source should set sec block number in sec oper](https://github.com/NASA-AMMOS/BSL/issues/152) |  | no | v1.1.0 | new 
| [#153 Update MockBPA tests to send to overlayer socket; update test policy to appin loc](https://github.com/NASA-AMMOS/BSL/issues/153) |  | no | v1.1.0 | new 
| [#164 Move JSON policy parsing out of Mock BPA to Sample PP](https://github.com/NASA-AMMOS/BSL/issues/164) |  | no | v1.1.0 | new 
| [#176 Tidying and Housekeeping of CryptoInterface.h](https://github.com/NASA-AMMOS/BSL/issues/176) |  | no | v2.0.0 | new
| [#170 Refactor internal structure to organize sec results by target]() |  | no | v2.0.0 | new
| [#171 Refactor abs sec block target list as array rather than m-list]() |  | no | v2.0.0 | new
| [#176 Tidying and Housekeeping of CryptoInterface.h]() |  | no | v2.0.0 | new
| [#178 Replace Mock BPA crc16 and crc32 functions](https://github.com/NASA-AMMOS/BSL/issues/178) |  | no | v2.0.0 | new
| [#181 Consider if block should be created by inspect function or backend security context](https://github.com/NASA-AMMOS/BSL/issues/181) |  | no | v2.0.0 | new
| [#191 Share CMake args with dependency builds]() | COR | no | v2.0.0 | new
| [#192 Remove DESTDIR from qcbor and unity -DCMAKE_INSTALL_PREFIX flag]() | COR | no | v2.0.0 | new
| [#205 Constrain Mock BPA for QCBOR issue 379]() |  | no | v2.0.0 | new
| [#207 SecOutcome allocation serves no purpose and wastes memory]() |  | no | v2.0.0 | new
| [#222 All headers should have C++ extern block]() | COR | no | v2.0.0 | new
| [#223 JSON policy provider: event_set parsed from "root" rather than "policyrule_set"]() |  | no | v2.0.0 | new
| [#228 pkg-config related suggestions]() | ION | no | v2.0.0 | new
| [#245 Need a SW-crypto key store interface to allow persistence]() | ION | no | v2.0.0 | new
| [#290 BIB attempts to verify encrypted target]() |  | no | v2.0.0 | new
| [#291 MockBPA block indexing list invalid after removal]() |  | no | v2.0.0 | new
| [#318 All uses of SeqReader need to be guarded]() |  | no | v2.0.0 | new
| [#319 Move bundle ref state into backend]() |  | no | v2.0.0 | new
| [#337 Compiler error due to OPLIST inconsistencies in Mock BPA]() | Unibo-BP | no | v1.1.2 | new

Total: 28


## Documentation

Specific issues with `documentation` label (and `documentation` label only):

| Ticket | Customer | Security-related | Release | Deviation
|--|--|--|--|--|
| [#146 Update SRD](https://github.com/NASA-AMMOS/BSL/issues/146) |  | no | v2.0.0
| [#147 Update User Guide](https://github.com/NASA-AMMOS/BSL/issues/147) |  | no | v2.0.0
| [#256 Fix in-source documentation for Sample Policy Provider]() |  | no | v2.0.0 | new
| [#288 Define a schema for Sample PP config syntax]() |  | no | v2.0.0 | new
| [#300 Reconcile SECURITY.md and CONTRIBUTING.md about advisory submission]() |  | no | v2.0.0 | new
| [#342 Add Doc ID to the BSL SIS]() |  | no | v2.0.0 | new

Total: 6

Other documents:
* TRR presentation
* SIS
* DDR presentation

There are additional BSL documents that will be updated this release cycle that are not found in the publicly available [bsl-docs](https://github.com/NASA-AMMOS/BSL-docs) repository, so they are not listed here. This release plan only refers to publicly available information, which is also why no document numbers have been included. Note that no tickets were created to track the effort of making new TRR and DDR presentations, as it was determined to be unnecessary.

## Other

None.

## Deviations

The following RLIs were de-scoped as of DDR:

| Ticket | Customer | Security-related | (Intended) Release | Type |
|--|--|--|--|--|
| [#33 Bind BPA HostDescriptors to a BSL Context](https://github.com/NASA-AMMOS/BSL/issues/33) |  | no | v2.0 | enhancement |
| [#35 QCBOR FinishGetSize does not set needed encoding size on small buffers](https://github.com/NASA-AMMOS/BSL/issues/35) |  | no | v2.0 | enhancement |
| [#37 Many index-based walking of linked lists](https://github.com/NASA-AMMOS/BSL/issues/37) |  | no | v2.0 | enhancement|
| [#54 Sample Policy Provider SecOp ordering creates intermediate list before appending to Action](https://github.com/NASA-AMMOS/BSL/issues/54) |  | no | v2.0 | enhancement |
| [#66 Move function headers from Private.h to respective .h](https://github.com/NASA-AMMOS/BSL/issues/66) |  | no | v2.0 | enhancement |
| [#122 Better handling of Valgrind false-positive](https://github.com/NASA-AMMOS/BSL/issues/122) |  | no | v1.1 | sustainment

Total: 9

Aside from #37 and #122 which were closed as OBE/Not Planned, these RLIs were determined to be unnecessary for either release, and none were needed by any customer or user.

Likewise, the following table contains the RLIs that were **added** to the revised RP but not in the original, approved RP (i.e., any RLI marked as "new" in Deviation column of the previous tables):

| Ticket | Customer | Security-related | Release | Type |
|--|--|--|--|--|
| [#151 Fix BCB verifier role](https://github.com/NASA-AMMOS/BSL/issues/151) |  | yes | v1.1 | bug (CRIT-2) |
| [#152 BCB source should set sec block number in sec oper](https://github.com/NASA-AMMOS/BSL/issues/152) |  | no | v1.1 | sustainment
| [#153 Update MockBPA tests to send to overlayer socket; update test policy to appin loc](https://github.com/NASA-AMMOS/BSL/issues/153) |  | no | v1.1 | sustainment 
| [#164 Move JSON policy parsing out of Mock BPA to Sample PP](https://github.com/NASA-AMMOS/BSL/issues/164) |  | no | v1.1 | sustainment 
| [#176 Tidying and Housekeeping of CryptoInterface.h](https://github.com/NASA-AMMOS/BSL/issues/176) |  | no | v2.0 | sustainment
| [#178 Replace Mock BPA crc16 and crc32 functions](https://github.com/NASA-AMMOS/BSL/issues/178) |  | no | v2.0 | sustainment
| [#181 Consider if block should be created by inspect function or backend security context](https://github.com/NASA-AMMOS/BSL/issues/181) |  | no | v2.0 | sustainment
| [#184 Call security context validate functions in backend security context implementation](https://github.com/NASA-AMMOS/BSL/issues/184) |  | no | v2.0 | enhancement
| [#197 Fix finalize call in BCB decrypt](https://github.com/NASA-AMMOS/BSL/issues/197) |  | yes | v1.1 | bug (CRIT-2)
| [#201 Add pkg-config file to support version detection](https://github.com/NASA-AMMOS/BSL/issues/201) | ION | no | v2.0 | enhancement
| [#209 Logging at DEBUG level always filtered out](https://github.com/NASA-AMMOS/BSL/issues/209) |  | no | v2.0.0 | bug
| [#212 Security operation option injection susceptibility](https://github.com/NASA-AMMOS/BSL/issues/212) |  | yes | v2.0.0 | bug
| [#221 BSL does not cleanly handle unknown context ID](https://github.com/NASA-AMMOS/BSL/issues/221) |  | no | v2.0.0 | bug
| [#230 Crypto key handles need to be reference counted](https://github.com/NASA-AMMOS/BSL/issues/230) |  | no | v2.0.0 | bug
| [#243 Casting in `BSL_Crypto_UnwrapKey()` is unsafe on Solaris SPARC](https://github.com/NASA-AMMOS/BSL/issues/243) |  | yes | v2.0.0 | bug
| [#248 Install public headers with fine-grained selection](https://github.com/NASA-AMMOS/BSL/issues/248) |  | no | v2.0.0 | bug
| [#253 Security blocks cannot target bundles if 'bundle is a fragment' flag (bit 0) is set](https://github.com/NASA-AMMOS/BSL/issues/253) |  | no | v2.0.0 | bug
| [#270 Uninitialized `BSL_Data_t btsd_copy` used when a block's `btsd_len` is 0](https://github.com/NASA-AMMOS/BSL/issues/270) |  | no | v2.0.0 | bug
| [#283 Policy options ignored for default contexts variant and IPPT/AAD scope](https://github.com/NASA-AMMOS/BSL/issues/283) |  | yes | v2.0.0 | bug
| [#295 Sample PP rule_id and desc are being conflated](https://github.com/NASA-AMMOS/BSL/issues/295) |  | no | v2.0.0 | bug
| [#296 Sample PP unsafe unchecked uses of c-string pointers](https://github.com/NASA-AMMOS/BSL/issues/296) |  | no | v2.0.0 | bug
| [#301 Test too-short and too-long wrapped key cases for SC 1 and 2](https://github.com/NASA-AMMOS/BSL/issues/301) |  | yes | v1.1.2 | bug
| [#302 Disallow non-parameter IDs from ASB content](https://github.com/NASA-AMMOS/BSL/issues/302) |  | yes | v1.1.2 | bug
| [#313 Remove unused error counter](https://github.com/NASA-AMMOS/BSL/issues/313) |  | no | v2.0.0 | bug
| [#315 Change policy config mutex to rwlock](https://github.com/NASA-AMMOS/BSL/issues/315) |  | no | v2.0.0 | enhancement
| [#323 Support authtag appended to ciphertext at verify/accept](https://github.com/NASA-AMMOS/BSL/issues/323) |  | no | v2.0.0 | new
| [#333 BSL was not using block processing flags to determine reaction to invalid ASB](https://github.com/NASA-AMMOS/BSL/issues/333) |  | no | v2.0.0 | bug
| [#335 Security context registration cannot handle negative IDs](https://github.com/NASA-AMMOS/BSL/issues/335) |  | no | v2.0.0 | bug

Total: 29

# Release Plan Revision

|  | Commitments | Improvements | Defect Repairs | Sustaining Activities | Documentation | Other
|--|--|--|--|--|--|--
| First Approval (MGSSAITS-1665) | 0 | 18 | 3 | 8 | 3 | 0
| Second Approval | 0 | 13 | 5 | 12 | 3 | 0
| TRR | 0 | 13 | 5 | 12 | 3 | 0
| DDR | 0 | 16 | 22 | 28 | 6 | 0