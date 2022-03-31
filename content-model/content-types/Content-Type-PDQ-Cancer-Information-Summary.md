
## Naming
* **Display Name:** PDQ Cancer Information Summary
* **Machine-readable Name:** pdq_cancer_info_summary

## Description
Contains the content of a single PDQ Cancer Information Summary.

**NOTE:** Although PDQ Content is displayed by CancerGov Digital Platform, it is _not_ edited there. These documents are maintained by the Central Data Repository and loaded through an API.

## Fields

Fields are loaded from PDQ Summary XML documents.

### Common Fields
* [Page Title](Common-Fields#Page-Title) - load from `/Summary/SummaryTitle`
* [Browser Title](Common-Fields#browser-title) - load from `/Summary/AltTitle[@TitleType = 'Short']`
* [Meta Description](Common-Fields#meta-description) - load from `/Summary/SummaryMetaData/SummaryDescription`
* [Syndication Keywords](Common-Fields#syndication-keywords) - load from `/Summary/SummaryMetaData/SummaryKeyWords/SummaryKeyWord`
* [Posted Date](Common-Fields#posted-date) - load from `/Summary/DateFirstPublished` if present, null otherwise.
  * **This field is required for summaries.** Posted date will be a required field on PDQ Cancer Info Summaries, and if they do not have a date, it will default to `1/1/0001: 00:00:00.00`.  However, we will never actually display that, because we should default the "Updated Date" checkbox on the Date Display mode option to always be checked.
* [Updated Date](Common-Fields#updated-date-) - load from `/Summary/DateLastModified` if present, null otherwise.
  * **This field is required for summaries.** - if there isn’t one, this is set to the current date and that’s the last updated date going forward.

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


#### Pages

Represents the individual pages of a summary. Each page corresponds to an individual top-level summary section and is composed of these fields:

##### Section Title:
The title for this section
* **Field Name:** TBD
* **Label:** Section Title
* **Type:** Text (255 characters)
* **Required:** Yes
* **Tooltip Text:** The title for this section
* **Cardinality:** 1
* **Translatable:** Yes

Load from `/Summary/SummarySection/Title`

##### Section ID:
Unique (within this document) identifier for this section.
* **Field Name:** TBD
* **Label:** Section ID
* **Type:** Number
* **Required:** Yes
* **Tooltip Text:** Unique (within this document) identifier for this section.
* **Cardinality:** 1
* **Translatable:** Yes

Load from `//Summary/SummarySection/@id`

##### HTML:
The markup for the section
* **Field Name:** TBD
* **Label:** HTML
* **Type:** Text (formatted)
* **Required:** Yes
* **Tooltip Text:** HTML markup
* **Cardinality:** 1
* **Translatable:** Yes

## Meta Data
### Common Metadata
TBD
### Local Metadata
TBD


## Notes
In Drupal:
Site Section Name uses the browser title from PDQ Cancer Info Summary Content Type. This will display in the left navigation only if a nav label override is not provided in Drupal.

In the CDR:
We are not currently using the Navlabel alt title in CDR on the front-end of Cancer.gov.
Display alt title is also not currently being used