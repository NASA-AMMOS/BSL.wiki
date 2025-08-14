# 1. Agenda
1. Agenda
2. Review Board
3. Software Overview
4. Requirements
5. Improvements
6. Defect Corrections
7. Sustaining Activities
8. Other
9. Additional Testing
10. Test Case Explanations
11. Software Status
12. Open Defect Summary
13. Action Item Status
14. Deviations
14. Deviations
# 2. Review Board
|  |  | 
|--|--
| Review Board Chair | Jamie Seung Shin
| (Optional) MGSS Chief Engineer | Michele Vogt
| MGSS Deputy Chief Engineer | Kyran Owen-Mankovich
| MGSS Assurance Engineer | Eva Bokor
| MGSS Cybersecurity Engineer | Mike Pajevski
| ASEC/ASIS SE|Ken Gieselman
| Task Manager | Chris Krupiarz
| Task Lead | Brian Sipos

# 3. Software Overview
The BPSec Library (BSL) is a software library (v1.0) and an implementation of Bundle Protocol Security (BPSec), which is the standardized mechanism for BPv7 bundle-layer security as specified in the IETF RFC 9172. The BPv7 transport protocol was developed as part of an overall Delay-Tolerant Networking (DTN) architecture for data exchange in challenging communications environments. BPv7 has been baselined for use in a variety of NASA and other space agency missions such as NASA’s LunaNet and ESA’s Moonlight  projects, and has been recommended for a variety of other IOAG and CCSDS space-networked architectures and functions. 

The BPv7 protocol data unit is the Bundle, and bundles are comprised of multiple Blocks of information. An application that produces, processes, and/or delivers bundles in compliance with the BPv7 specification is called a Bundle Protocol Agent (BPA). BPSec defines special extension blocks that carry cryptographic information related to other blocks in the same bundle. All standards-compliant BPAs must be able to process BPSec blocks in a received bundle if required by the security policy of the BPA. This project will create a BPSec Library (BSL) that implements a general-purpose BPSec security block processor.  

Release information for the software can be found in the [BSL docs repository](https://github.com/NASA-AMMOS/BSL-docs).
# 4. Requirements
ID Title Requirement ID Test Case ID(s) Test Status
Rqmt ID | Title | Description | Rationale | Verification
-- | -- | -- | -- | --
BSL-ADP-1-0 | Security Context Additions | The BSL shall provide an API to   register security contexts. | The factory-provided default   security contexts will use this API internally to register with the BSL. The   API will allow third party security contexts to be registered without   modifying the BSL.| Test
BSL-ADP-2-0 | Policy Provider Additions | The BSL shall provide an API to   register policy providers. | The factory-provided default   policy database will use this API internally to register with the BSL. The   API will allow third party policy providers to be registered without   modifying the BSL.| Test
BSL-ADP-3-0 | Use of OS Abstraction Layer | The BSL shall use an abstraction   layer to avoid OS-specific operations. | File system operations,   synchronization primitives, and other must use an interface layer as a bridge   to the host OS to support the BSL being OS-agnostic.| Test
BSL-ADP-4-0 | Stateless Functions | The BSL crypto function   interface shall be stateless. | In order to comply with the goal   of allowing parallelization, the external interfaces used by the BSL need to   also be reentrant and relevant state must be captured externally.| Test

# 5. Improvements
ID Title Test Case ID(s) Test Status
Specify one row in the above table for each of your Improvement Release Line Items completed. If there were no completed Improvements for this
release, say "None".
# 6. Defect Corrections
ID Title Test Case ID(s) Test Status
Specify one row in the above table for each of your Defect Release Line Items completed. If there were no completed defect corrections for this release,
say "None".
# 7. Sustaining Activities
ID Title Status
List all sustaining activities from your release plan and indicate whether they are complete
# 8. Other
ID Title Status
List all activities from the "Other" category in your release plan including documents and indicate whether they are complete
# 9. Additional Testing
Optional. You may be running tests in addition to the ones specified above - you may list them in this section. You can list a group of tests together on a
single line as long as the results were the same - consult with the Board Chair if you are unsure what a good presentation to all stakeholders would
include. Remember there are only 2 possible choices for test results:
Pass The test completed as expected
Fail The test did not completed as expected
Test Case ID Test Title Result
# 10. Test Case Explanations
did not Pass
For each test case run for a Release Line Item that , fill in a row in the following table
ID RLI
Type
Title Test Case
ID
Test Result Explanation
For test cases that did not Pass that were not part of a Release Line Item
, fill in a row in the following table.
Test
Case ID
SW Tested Test Result Explanation
# 11. Software Status
Complete a row in the following table for all SW Components included in this release.
Component Code Size SLOC
Added
SLOC
Deleted
SLOC
Changed
Code
Coverage
CM Tool CM Repository
Package Binary Release
Source Release
ICA ID
# 12. Open Defect Summary
Summarize all defects that you are aware of in the current release and previous release. Note that you may have bugs in your previous release that you
were not aware of at the last DDR - include those in the "Previous Release" column.
Rating Definition Previous
Release
Current
Release
Critical Defect makes the SW unusable for mission operations. Major functions do not work or fail over the course of normal
operations.
Major Defect has significant impact on usability of delivered software for mission operations. User experience is difficult and/or
cumbersome. Workaround available is arduous.
Moderate Defect has moderate to mild impact on usability of delivered software for mission operations. User experience is degraded
but workable.
Minor Defect means software does not work as originally intended, but the defect has little impact on the usability of the delivered
software.
# 13. Action Item Status
List all Review related
Action Items for this task and their status
Include all open AI
Include all AI since last milestone review
# 14. Deviations
Include a URL to the deviation section of the task's release plan