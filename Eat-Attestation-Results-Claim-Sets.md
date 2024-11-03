# Claim Sets for EAT Attestation Results

This is a preliminary work to lay down all the technology specific claims, which would be registered under the Eat Attestation Results Extension.

## Intel TDX specific claims

This section covers all the claims under Intel TDX that will be registered to be included as part of EAR extensions.
|Vendor|Technology|Claim Name|Type|Description|
|:----|:----|:----|:----|:----|
|Intel|TDX|intel.tdx.mrsignerseam|A byte array of length 48|Measurement of TDX Module Signer|
| | |intel.tdx.mrseam|A byte array of length 48|Measurement of TD Module|
| | |intel.tdx.mrtd|A byte array of length 48|Measurement of Intial Contents of TDX|
| | |intel.tdx.rtmr0|A byte array of length 48|Runtime Measurement of Extendable Measurement Register of TDX| |intel.tdx.rtmr1|A byte array of length 48|Runtime Measurement of Extendable Measurement Register of TDX| |intel.tdx.rtmr2|A byte array of length 48|Runtime Measurement of Extendable Measurement Register of TDX| |intel.tdx.rtmr3|A byte array of length 48|Runtime Measurement of Extendable Measurement Register of TDX| |intel.tdx.mrconfigid|A byte array of length 48|the software-defined ID for non-owner-defined  configuration of the TDX, example runtime or OS|
| | |intel.tdx.mrowner|A byte array of length 48|A software define ID of the mrowner|
| | |intel.tdx.mrownerconfig|A byte array of length 48|A software defined ID of the owner defined config of the Workload|
| | |intel.tdx.report_data|A byte array of length 64|Custom data supplied from application|
| | |intel.tdx.seam_attributes|A byte array of length 8|Additional Configuration of TDX Module|
| | |intel.tdx.tee_tcb_svn|A two dimentionsional byte array|TCB Security Version Numbers|
| | |intel.tdx.xfam|A byte array of Length 8 |Intel TDX Features|
| | |intel.tdx.seamsvn|An Unsigned Integer |Intel TDX Module SVN|
| | |intel.tdx.td_attributes|A byte array of length 8|Intel TDX containing additional configuration|
| | |intel.tdx.attester_advisory_ids|An array of un typed elements|array of a free floating values|
| | |intel.tdx.attester_tcb_status|string|TCB level status of the platform|
| | | | | |


## Arm CCA specific claims

|Vendor|Technology|Claim Name|Type|Description|
|:----|:----|:----|:----|:----|
|Arm |CCA|arm.cca.platform-challenge|A byte array of restricted length|It is either 32, 48 or 64 bytes only|
|Arm|CCA|arm.cca.platform-implementation-id|A byte array of 32 bytes|Represents the Class ID of the PSA Immutable RoT|
| | |arm.cca.platform-instance-id|Of type EAT.UEID, A byte array in the range 7-33 bytes| |
| | |arm.cca.platform-config|A byte array of variable length|Set of chosen implementations of the CCA platform|
| | |arm.cca.platform-lifecycle|2 byte element which is a bitmap|LifeCycle state of CAA Platform|
| | |arm.cca.platform-service-indicator|a text string|Indicates the verification service this attester evidence can be verified|
| | |arm.cca.platform-hash-algorithm-id|a text string|Algorithm Identifier|
| | |arm.cca.platform-sw-components.measurement-description|a text string|Type of SW Component|
| | |arm.cca.platform-sw-components.measurement-type|a text string|Name of the SW Component|
| | |arm.cca.platform-sw-components.measurement-value|A byte array |DIGEST of SW Component|
| | |arm.cca.platform-sw-components.version|A string| |
| | | | | |
| | |arm.cca.realm-challenge| | |
| | |arm.cca.realm-personalization-value|An intger|A number for Realms which has same Realm Initial Measurements|
| | |arm.cca.realm-initial-measurements|A byte array|Measurements of Initial contents of Realm|
| | |arm.cca.realm-extensible-meas0|A byte array|Extensible Register 0|
| | |arm.cca.realm-extensible-meas1|A byte array|Extensible Register 1|
| | |arm.cca.realm-extensible-meas2|A byte array|Extensible Register 2|
| | |arm.cca.realm-extensible-meas3|A byte array|Extensible Register 3|
| | |arm.cca.realm-publich-key-hash-algo-id|A text string| |
| | |arm.cca.realm-public-key-id|A byte array|Fixed length of 97 for raw public keys|
