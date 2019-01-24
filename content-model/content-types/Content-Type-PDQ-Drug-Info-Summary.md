## Naming
* **Display Name:** PDQ Drug Info Summary
* **Machine-readable Name:** pdq_drug_information_summary

## Description
Information summary for individual FDA-approved cancer drugs and drug combinations. 

**NOTE:** Although PDQ Content is displayed by CancerGov Digital Platform, it is _not_ edited there. These documents are maintained by the Central Data Repository and loaded through an API.

## Fields

Fields are loaded from PDQ Summary XML documents.

### Common Fields
* [Page Title](Common-Fields#Page-Title) - load from `/DrugInformationSummary/DrugInfoTitle`
* [Short Title](Common-Fields#short-title) - load from `/DrugInformationSummary/DrugInfoTitle`
  * Drug Information Summaries don't have short titles. The AS-IS system uses the first 64 characters of the long title.
* [Posted Date](Common-Fields#posted-date) date_first_published - load from `<<XPATH>>` if present, null otherwise.
* [Updated Date](Common-Fields#updated-date-) - load from `<<XPATH>>` if present, null otherwise.
* [Body](Common-Fields#Body) - 

### PDQ Common Fields
* [CDR ID](PDQ-Common-Fields#cdr-id) Database identifier from the CDR


### Unique Fields to This Content Type

##### Long Description
Description of the document - Load from `/DrugInformationSummary/DrugInfoMetaData/DrugInfoDescription`
* **Field Name:** TBD
* **Label:** Description
* **Type:** Text (plain)
* **Required:**
* **Tooltip Text:**
* **Cardinality:** 1
* **Translatable:** Yes


##### HTML:
The markup for the document summary.
* **Field Name:** TBD
* **Label:** HTML
* **Type:** Text (formatted)
* **Required:** Yes
* **Tooltip Text:** HTML markup
* **Cardinality:** 1
* **Translatable:** Yes


## Form Display Order