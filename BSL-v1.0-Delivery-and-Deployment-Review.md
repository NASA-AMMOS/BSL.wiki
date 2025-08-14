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
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:////Users/krupicj1/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip.htm">
<link rel=File-List
href="file:////Users/krupicj1/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{color:white;
	font-size:14.0pt;
	font-weight:700;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#011280;
	mso-pattern:black none;
	white-space:normal;}
.xl64
	{color:#222222;
	font-family:"Times New Roman", serif;
	mso-font-charset:0;
	vertical-align:top;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl65
	{border:.5pt solid windowtext;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Rqmt ID | Description | Verification   Procedure ID | Test Status
-- | -- | -- | --
BSL-GEN-1-0 | The BSL shall be compliant with RFC 9172. | BSL_1   (RFC Compliance) |  
BSL-GEN-1-1 | The BSL shall impose a deterministic processing order for all security blocks. | BSL_2   (Deterministic Processing Order) |  
BSL-GEN-2-0 | The BSL shall construct security blocks for inclusion in a bundle. | BSL_3   (Security Block Inclusion) |  
BSL-GEN-2-1 | The BSL shall add security operations to a security block. | BSL_4   (Security Operations) |  
BSL-GEN-2-2 | The BSL shall determine whether a new security block can be added to the bundle   when adding a security operation to a bundle. | BSL_5   (Adding Block to Bundle) |  
BSL-GEN-2-3 | The BSL shall ensure that security operations in a bundle are unique. | BSL_6   (Unique Security Operations) |  
BSL-GEN-3-0 | The BSL shall remove security operations from a bundle. | BSL_7   (Removing Security Operations) |  
BSL-GEN-3-1 | The BSL shall determine when a security block should be removed from a bundle. | BSL_8   (Bundle Removing Block) |  
BSL-GEN-3-2 | The BSL shall inform the BPA to discard a security block when all security   operations for that block have been removed. | BSL_9   (Inform BPA) |  
BSL-GEN-4-0 | The   BSL shall read non-security block contents as provided by the BPA. | BLS_10   (Reading Non Security Block) |  
BSL-GEN-5-0 | The   BSL shall provide updated block contents to the BPA. | BSL_11   (Updating Block Contents) |  
BSL-GEN-6-0 | The   BSL shall encode the BTSD produced for a security block in compliance with   RFC9172 encodings. | BSL_12   (Encode BTSD) |  
BSL-GEN-7-0 | The   BSL shall decode the BTSD of a RFC9172 encoded security block. | BSL_13   (Decode BTSD) |  
BSL-GEN-8-0 | The   BSL shall determine what security role (if any) the local node shall have for   a given security operation. | BSL_14   (Node Security Role) |  
BSL-GEN-9-0 | The   BSL shall perform processing action(s) in response to security operation   lifecycle events when required by policy. | BSL_15   (Operation Lifecycle Events) |  
BSL-GEN-9-1 | The   BSL shall request that a BPA remove a security block when required by policy. | BSL_16   (BPA Removing Block) |  
BSL-GEN-9-2 | The   BSL shall request that a BPA delete a security target block when required by   policy. | BSL_17   (BPA Deleting Block) |  
BSL-GEN-9-3 | The   BSL shall request that the BPA delete all security operations represented by   a security block when required by policy. | BSL_18   (BPA Deleting Operations) |  
BSL-GEN-9-4 | The   BSL shall request that the BPA delete a bundle when required by policy. | BSL_19   (BPA Deleting Bundle) |  
BSL-GEN-9-5 | The   BSL shall generate a bundle status report when required by policy. | BSL_20   (Bundle Status Report) |  
BSL-SSF-1-0 | The   BSL shall generate cryptographic materials based on bundle information and   local policy. | BSL_21   (Generate Cryptographs) |  
BSL-SSF-1-1 | The   BSL shall determine the success or failure of any attempted cryptographic   function. | BSL_22   (Success Cryptographic Function) |  
BSL-SSF-2-0 | The   BSL shall alter the contents of non-security blocks to incorporate   cryptographic outputs in accordance with RFC 9173. | BSL_23   (RFC Compliant Cryptographs) |  
BSL-SSF-2-1 | The   BSL shall place cryptographic material in security block security result   fields in accordance with RFC 9172 and RFC 9173. | BSL_24   (Security Block Result Fields) |  
BSL-SSF-3-0 | The   BSL shall extract the set of bundle and block data needed to assemble   security context inputs. | BSL_25   (Extracting Bundle Block Data) |  
BSL-SSF-3-1 | The   BSL shall retrieve key-related parameters required by key-based security   contexts. | BSL_26   (Retrieving Key Parameters) |  
BSL-SSF-4-0 | The   BSL shall support the security contexts identified in RFC 9173. | BLS_27   (Supporting Security Contexts) |  
BSL-SSF-4-1 | The   BSL shall support the use of the BCB-AES-GCM default security context [RFC   9173] for BCB-confidentiality security operations. | BSL_28   (Supporting BCB AES GCM) |  
BSL-SSF-4-2 | The   BSL shall support the use of the BIB-HMAC-SHA default security context [RFC   9173] for bib-integrity security operations. | BSL_29   (Supporting BIB HMAC SHA) |  
BSL-ERR-1-0 | The   BSL shall indicate to the BPA the result (e.g. success, failure, or error) of   each attempted security operation. | BSL_30   (Results of Operation) |  
BSL-ERR-1-1 | The   BSL shall verify the security operations of a security block for which the   BPA is the Security Verifier as defined in RFC 9172. | BSL_31   (BPA Security Verifier) |  
BSL-ERR-1-2 | The   BSL shall verify that every security block required by security policy at the   current node is present in the bundle. | BSL_32   (Security Block Node) |  
BSL-ERR-1-3 | The   BSL shall have the ability to inform the BPA that a block is unintelligible   using Reason Code 8 as defined in RFC 9171. | BSL_33   (Reason Code 8) |  
BSL-ERR-2-0 | The   BSL shall collect metrics indicating health and performance. | BSL_34   (Health Performance Metrics) |  
BSL-ERR-2-1 | The   BSL shall write diagnostic information to a configurable logging system. | BSL_35   (Configurable Logging System) |  
BSL-ERR-3-0 | The   BSL shall establish abort procedures to recover from security operation   failures. | BSL_36   (Abort Procedures) |  
BSL-ERR-3-1 | The   BSL shall report on the failure of any interface to perform a requested   operation. | BSL_37   (Interface Failure) |  
BSL-ERR-3-2 | The   BSL shall cease processing related security operations when there is a   processing error associated with those operations. | BSL_38   (Processing Error) |  
BSL-ERR-4-0 | The   BSL shall implement fault-injection interfaces. | BSL_39   (Fault Injection Interfaces) |  
BSL-BIN-1-0 | The   BSL shall use a BPA interface to query node-specific BPA configuration items. | BSL_40   (Query BPA Items) |  
BSL-BIN-2-0 | The   BSL shall use a BPA interface to query specific processing activities which   are executed as part of processing a security operation. | BSL_41   (Query BPA Processing Activities) |  
BSL-BIN-3-0 | The   BSL shall use a BPA interface to request the BPA to remove a bundle. | BSL_42   (Remove BPA Bundle) |  
BSL-BIN-4-0 | The   BSL shall use a BPA interface to query what block types exist in a   bundle. | BSL_43   (Query Existing Block Types) |  
BSL-BIN-4-1 | The   BSL shall use a BPA interface to query what block numbers are present in a   bundle. | BSL_44   (Query Block Numbers) |  
BSL-BIN-5-0 | The   BSL shall use a BPA interface to request, from the BPA, block contents   associated with a specific block. | BSL_45   (Request BPA Block Contents) |  
BSL-BIN-5-1 | The   BSL shall use a BPA interface to query block-type-specific data in a   piecewise, sequential manner. | BSL_46   (Query Block Specific Data) |  
BSL-BIN-6-0 | The   BSL shall use a BPA interface to have the BPA add new blocks to a bundle. | BSL_47   (Add New BPA Blocks) |  
BSL-BIN-7-0 | The   BSL shall use a BPA interface to have the BPA remove existing blocks from a   bundle. | BSL_48   (Remove BPA Blocks) |  
BSL-BIN-8-0 | The   BSL shall use a BPA interface to modify the block-type-specific data of   non-security, non-primary blocks. | BSL_49   (Modify Block Specific Data) |  
BSL-BIN-9-0 | The   BSL shall use a BPA interface to have a provided bundle status report   transmitted by the BPA. | BSL_50   (Transmitting Bundle Report) |  
BSL-BIN-10-0 | The   BSL shall use a BPA interface for encoding complex structures (such as   Endpoint IDs). | BSL_51   (Encoding Complex Structures) |  
BSL-BIN-10-1 | The   BSL shall use a BPA interface for decoding complex structures (such as   Endpoint IDs). | BSL_52   (Decoding Complex Structures) |  
BSL-CIN-1-0 | The   BSL crypto interface shall identify private key material indirectly. | BSL_53   (Identify Private Key) |  
BSL-CIN-1-2 | The   BSL crypto interface shall retrieve certificates. | BSL_54   (Crypto Retrieving Certificates) |  
BSL-CIN-1-3 | The   BSL crypto interface shall store certificates. | BSL_55   (Crypto Storing Certificates) |  
BSL-CIN-2-0 | The   BSL crypto interface shall update statistics associated with keys. | BSL_56   (Crypto Updating Statistics) |  
BSL-CIN-3-0 | The   BSL crypto interface shall process all cryptographic primitives (such as   symmetric and asymmetric cipher operations, key agreement and key derivation,   and random number generation). | BSL_57   (Processing Crypto Primitives) |  
BSL-PIN-1-0 | The   BSL policy interface shall determine the security operations to be performed   by the local BPA for a given set of blocks in a bundle. | BSL_58   (Policy For Local BPA) |  
BSL-PIN-1-1 | The   BSL policy interface shall determine what security roles are performed by the   local BPA for a given security operation. | BSL_59   (Policy Determining Security Roles) |  
BSL-PIN-1-2 | The   BSL policy interface shall determine what security operations are expected to   exist in a given bundle. | BSL_60   (Policy Determining Security Operations) |  
BSL-PIN-2-0 | The   BSL policy interface shall query security context information for a given   security operation. This information includes the security context identifier   and parameters. | BSL_61   (Query Security Context) |  
BSL-PIN-2-1 | The   BSL policy interface shall query what policy-provided parameters should   override parameters present in security blocks. | BSL_62   (Query Policy Parameters) |  
BSL-PIN-3-0 | The   BSL policy interface shall provide specific processing activities which are   executed as part of processing a security operation. | BSL_63   (Specific Processing Activities) |  
BSL-TIN-1-0 | The   BSL telemetry interface shall allow a host to query metrics from the   BSL. | BSL_64   (Telemetry Host Query Metrics) |  
BSL-LIN-1-0 | The   BSL logging interface associate logging levels with log entries, to include   the levels of Critical, Error, Warning, Notification, and Debug. | BSL_65   (Logging Levels) |  
BSL-LIN-2-0 | The   BSL logging interface annotate log entries with metadata related to time and   process doing the logging. | BSL_66   (Log Entries With Metadata) |  
BSL-LIN-3-0 | The   BSL logging interface shall truncate the length of individual log entries to   stay within configured limits. | BSL_67   (Truncate Log Entries) |  
BSL-LIN-4-0 | The   BSL logging interface shall determine whether an attempt to log an event   succeeded. | BSL_68   (Successful Log Attempt) |  
BSL-SVC-1-0 | The   BSL shall request from all policy providers the specific policy associated   with a bundle at the current node. | BSL_69   (Policy At Current Node) |  
BSL-SVC-1-1 | The   BSL shall validate and prioritize security policy statements before applying   them to a bundle. | BSL_70   (Validating Policy Statements) |  
BSL-SVC-2-0 | After   the BSL validates security policy for a bundle, the BSL shall coordinate   functions of the associated security context to apply that rule. | BSL_71   (Coordinate Functions) |  
BSL-SVC-3-0 | The   BSL shall perform the processing action(s) provided by a security policy rule   when a security processing failure occurs. | BSL_72   (Processing Actions From Failure) |  
BSL-CFG-1-0 | The   BSL shall establish a catalog of settings that users may configure at   run-time. | BSL_73   (Settings Catalog) |  
BSL-CFG-2-0 | The   BSL shall allow parameterization via configuration files and environment   variables. | BSL_74   (Parameterization Via Configuration) |  
BSL-CFG-3-0 | The   BSL shall embed build information into runtime artifacts | BSL_75   (Embedding Information) |  
BSL-CFG-4-0 | The   BSL shall embed version into the executable, and be identified when running   the application. | BSL_76   (Embedding Version) |  
BSL-CFG-5-0 | The   BSL shall provide a catalog of configurable compile-time items. | BSL_77   (Compile Time Catalog) |  
BSL-CFG-6-0 | The   BSL shall provide a catalog of configurable run-time items. | BSL_78   (Run Time Catalog) |  
BSL-CFG-7-0 | The   BSL shall support parameterization by compiler command line arguments and   configuration files. | BSL_79   (Compiler Command Line Arguments) |  
BSL-PFR-1-0 | The   BSL shall compile using strict compiler flags for error and warning checks. | BSL_80   (Strict Compiler Flags) |  
BSL-PFR-2-0 | The   BSL telemetry interfaces shall support asynchronous operation. | BSL_81   (Supporting Asynchronous Operations) |  
BSL-SEC-1-0 | The   BSL shall delegate all cryptographic functions to an external library   accessibly only through the crypto interface. | BSL_82   (Delegate Crypto Functions) |  
BSL-SEC-2-0 | The   BSL shall delegate the handling and storage of all cryptographic key material   to external libraries. | BSL_83   (Delegate Handling And Storage) |  
BSL-ADP-1-0 | The   BSL shall provide an API to register security contexts. | BSL_84   (Register Security Contexts) |  
BSL-ADP-2-0 | The   BSL shall provide an API to register policy providers. | BSL_85   (Register Policy Providers) |  
BSL-ADP-3-0 | The   BSL shall use an abstraction layer to avoid OS-specific operations. | BSL_86   (Use Abstraction Layer) |  
BSL-ADP-4-0 | The   BSL crypto function interface shall be stateless. | BSL_87   (Stateless Crypto Function) |  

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