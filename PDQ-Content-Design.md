The [Physician Data Query](https://www.cancer.gov/publications/pdq) (PDQ) content only appears on the Cancer.Gov web site. As such, it should not be included in the core code shared with the microsites.

# Modules

## pdq_core

Provides implementation for elements common to all PDQ content types, including the [PDQ Common Fields](PDQ-Common-Fields) and PDQ workflow.

The APIs for receiving PDQ content from external systems (i.e. the CDR) are defined in the module which implements the specific content type. This allows changes to the API for one content type to be made without affecting others. (Code used by all the APIs is implemented in the core module.)

## pdq_cancer_information_summary

Implements the [PDQ Cancer Information Summary](Content-Type-PDQ-Cancer-Information-Summary) content type.

Fields which are unique to the content type (e.g. Summary Type) are defined in the module. Additional field definitions are re-used from the `pdq_core` and `cgov_core` modules.

## pdq_drug_information_summary

Implements the [PDQ Drug Information Summary](Content-Type-PDQ-Drug-Info-Summary) content type.

Fields which are unique to the content type are defined in the module. Additional field definitions are re-used from the `pdq_core` and `cgov_core` modules.
