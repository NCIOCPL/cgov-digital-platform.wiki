
## Naming
* **Display Name:** PDQ Cancer Information Summary
* **Machine-readable Name:** pdq_cancer_info_summary

## Description
Contains the content of a single PDQ Cancer Information Summary.

## Fields
### Common Fields
* [Page Title](Common-Fields#Page-Title) - load from `/Summary/SummaryTitle`
* [Short Title](Common-Fields#short-title) - load from `/Summary/AltTitle[@TitleType = 'Short']`
* [List Description](Common-Fields#list-description) - load from `/Summary/SummaryMetaData/SummaryDescription`
* [Syndication Keywords](Common-Fields#syndication-keywords) - load from `/Summary/SummaryMetaData/SummaryKeyWords/SummaryKeyWord`
* [Posted Date](Common-Fields#posted-date) date_first_published - load from `/Summary/DateFirstPublished` if present, null otherwise.
* [Updated Date](Common-Fields#updated-date-) - load from `/Summary/DateLastModified` if present, null otherwise.
* [Public Use](Common-Fields#public-use) Always set true


### Unique Fields to This Content Type

* **CDR ID** Database identifier from the CDR
* **Summary Type** One of "Genetics", "Integrative, alternative, and complementary therapies", "Prevention", "Screening", "Supportive care", or "Treatment". Load from `/Summary/SummaryMetaData/SummaryType`
  * (Is this still needed?)
* **Audience** One of "Patients" or "Health professionals". Load from `/Summary/SummaryMetaData/SummaryAudience`
  * (Is this still needed?)


#### Sections

This is a collection of top-level sections (displayed as individual pages), each composed of a

* **Section Title:** The title for this section. Load from `/Summary/SummarySection/Title`
* **Section ID:** Unique (within this document) identifier for this section. Load from `//Summary/SummarySection/@id`
* **HTML:** The actual markup for the section
