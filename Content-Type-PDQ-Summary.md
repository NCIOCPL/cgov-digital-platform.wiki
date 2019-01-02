# THIS IS A DRAFT!

## Discussion
Which fields should be included? In addition to fields used in POC, the system currently uses the following:
* Short title
* Long Description
* dates modified and published
* summary_type
* audience
* meta keywords

### Fields currently in POC:
**Each summary has**
* CDR ID
* Title
* URL
* Collection of sections.

**Each section is in turn composed of**
* Section Title
* Section ID
* HTML

## Naming
* **Display Name:** PDQ Summary
* **Machine-readable Name:** pdq_summary

## Description
Contains the content of a single PDQ Cancer Information Summary.

## Fields
### Common Fields
* [Page Title](Common-Fields#Page-Title) - load from /Summary/SummaryTitle
* [Short Title](Common-Fields#short-title) - load from /Summary/AltTitle[@TitleType = 'Short']
* long_description - load from /Summary/SummaryMetaData/SummaryDescription

* meta_keywords(?)
* [Feature Card Description](Common-Fields#feature-card-description) (short_description)
* [Posted Date](Common-Fields#posted-date) date_first_published - load from /Summary/DateFirstPublished if present, null otherwise.
* [Updated Date](Common-Fields#updated-date) - load from /Summary/DateLastModified if present, null otherwise.

* table_of_contents
* [Public Use](Common-Fields#public-use) Always set true


### Unique Fields to This Content Type

* **CDR ID** Database identifier from the CDR
* **Summary Type** One of "Genetics", "Integrative, alternative, and complementary therapies", "Prevention", "Screening", "Supportive care", or "Treatment" (Is this still needed?)
* **Audience** One of "Patients" or "Health professionals" (Is this still needed?)


#### Sections

This is a collection of top-level sections (displayed as individual pages), each composed of a

* **Section Title:** The title for this section
* **Section ID:** Unique (within this document) identifier for this section
* **HTML:** The actual markup for the section
