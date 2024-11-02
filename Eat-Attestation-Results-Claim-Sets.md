# Claim Sets for EAT Attestation Results

This is a preliminary work to lay down all the technology specific claims, which would be registered under the Eat Attestation Results Extension.

## Intel TDX specific claims

This section covers all the claims under Intel TDX that will be registered to be included as part of EAR extensions.

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/yogdes01/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/yogdes01/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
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
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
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
.xl65
	{font-weight:700;
	border:.5pt solid windowtext;}
.xl66
	{border:.5pt solid windowtext;}
.xl67
	{color:#212529;
	vertical-align:middle;
	border:.5pt solid windowtext;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Vendor | Technology | Claim Name | Type | Description
-- | -- | -- | -- | --
Intel | TDX | intel.tdx.mrsignerseam | A byte array of   length 48 | Measurement of TDX   Module Signer
  |   | intel.tdx.mrseam | A byte array of   length 48 | Measurement of TD   Module
  |   | intel.tdx.mrtd | A byte array of   length 48 | Measurement of Intial   Contents of TDX
  |   | intel.tdx.rtmr0 | A byte array of   length 48 | Runtime Measurement   of Extendable Measurement Register of TDX
  |   | intel.tdx.rtmr1 | A byte array of   length 48 | Runtime Measurement   of Extendable Measurement Register of TDX
  |   | intel.tdx.rtmr2 | A byte array of   length 48 | Runtime Measurement   of Extendable Measurement Register of TDX
  |   | intel.tdx.rtmr3 | A byte array of   length 48 | Runtime Measurement   of Extendable Measurement Register of TDX
  |   | intel.tdx.mrconfigid | A byte array of   length 48 | the software-defined   ID for non-owner-defined  configuration   of the TDX, example runtime or OS
  |   | intel.tdx.mrowner | A byte array of   length 48 | A software define ID   of the mrowner
  |   | intel.tdx.mrownerconfig | A byte array of   length 48 | A software defined ID   of the owner defined config of the Workload
  |   | intel.tdx.report_data | A byte array of   length 64 | Custom data supplied   from application
  |   | intel.tdx.seam_attributes | A byte array of   length 8 | Additional   Configuration of TDX Module
  |   | intel.tdx.tee_tcb_svn | A two dimentionsional   byte array | TCB Security Version   Numbers
  |   | intel.tdx.xfam | A byte array of   Length 8 | Intel TDX Features
  |   | intel.tdx.seamsvn | An Unsigned   Integer | Intel TDX Module SVN
  |   | intel.tdx.td_attributes | A byte array of   length 8 | Intel TDX containing   additional configuration
  |   | intel.tdx.attester_advisory_ids | An array of un typed   elements | array of a free   floating values
  |   | intel.tdx.attester_tcb_status | string | TCB level status of   the platform
  |   |   |   |  
  |   |   |   |  



</body>

</html>


## Arm CCA specific claims
