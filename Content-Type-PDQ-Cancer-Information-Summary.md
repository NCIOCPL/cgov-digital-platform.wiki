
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

### PDQ Common Fields

* [CDR ID](PDQ-Common-Fields#cdr-id) Database identifier from the CDR
* [Audience](PDQ-Common-Fields#audience)  Load from `/Summary/SummaryMetaData/SummaryAudience`


### Unique Fields to This Content Type

#### Summary Type
Identifies which variety of Cancer Information Summary the item represents.
* **Field Name:** field_pdq_summary_type
* **Label:** Summary type
* **Type:** List (text). Valid values are one of "Genetics", "Integrative, alternative, and complementary therapies", "Prevention", "Screening", "Supportive care", or "Treatment"
* **Required:** Yes
* **Tooltip Text:** Identifies which variety of Summary the item represents.
* **Cardinality:** 1
* **Translatable:** No

Load from `/Summary/SummaryMetaData/SummaryType`


#### Sections

This is a collection of top-level sections (displayed as individual pages), each composed of a

* **Section Title:** The title for this section. Load from `/Summary/SummarySection/Title`
* **Section ID:** Unique (within this document) identifier for this section. Load from `//Summary/SummarySection/@id`
* **HTML:** The actual markup for the section
