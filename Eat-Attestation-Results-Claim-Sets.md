# Claim Sets for EAT Attestation Results

This is a preliminary work to lay down all the technology specific claims, which would be registered under the Eat Attestation Results Extension.

## Intel TDX specific claims

This section covers all the claims under Intel TDX that will be registered to be included as part of EAR extensions.

| | Technology | Claim Name                      | Type                             | Description                                                                                    | |
|:----|:----|:----|:----|:----|:----|
| | ---------- | ------------------------------- | -------------------------------- | ---------------------------------------------------------------------------------------------- | |
| | TDX        | intel.tdx.mrsignerseam          | A byte array of length 48        | Measurement of TDX Module Signer                                                               | |
| |            | intel.tdx.mrseam                | A byte array of length 48        | Measurement of TD Module                                                                       | |
| |            | intel.tdx.mrtd                  | A byte array of length 48        | Measurement of Intial Contents of TDX                                                          | |
| |            | intel.tdx.rtmr0                 | A byte array of length 48        | Runtime Measurement of Extendable Measurement Register of TDX                                  | |
| |            | intel.tdx.rtmr1                 | A byte array of length 48        | Runtime Measurement of Extendable Measurement Register of TDX                                  | |
| |            | intel.tdx.rtmr2                 | A byte array of length 48        | Runtime Measurement of Extendable Measurement Register of TDX                                  | |
| |            | intel.tdx.rtmr3                 | A byte array of length 48        | Runtime Measurement of Extendable Measurement Register of TDX                                  | |
| |            | intel.tdx.mrconfigid            | A byte array of length 48        | the software-defined ID for non-owner-defined  configuration of the TDX, example runtime or OS | |
| |            | intel.tdx.mrowner               | A byte array of length 48        | A software define ID of the mrowner                                                            | |
| |            | intel.tdx.mrownerconfig         | A byte array of length 48        | A software defined ID of the owner defined config of the Workload                              | |
| |            | intel.tdx.report_data           | A byte array of length 64        | Custom data supplied from application                                                          | |
| |            | intel.tdx.seam_attributes       | A byte array of length 8         | Additional Configuration of TDX Module                                                         | |
| |            | intel.tdx.tee_tcb_svn           | A two dimentionsional byte array | TCB Security Version Numbers                                                                   | |
| |            | intel.tdx.xfam                  | A byte array of Length 8         | Intel TDX Features                                                                             | |
| |            | intel.tdx.seamsvn               | An Unsigned Integer              | Intel TDX Module SVN                                                                           | |
| |            | intel.tdx.td_attributes         | A byte array of length 8         | Intel TDX containing additional configuration                                                  | |
| |            | intel.tdx.attester_advisory_ids | An array of un typed elements    | array of a free floating values                                                                | |
| |            | intel.tdx.attester_tcb_status   | string                           | TCB level status of the platform                                                               | |
| |            |                                 |                                  |                                                                                                | |


## Arm CCA specific claims
