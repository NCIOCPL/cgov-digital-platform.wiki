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
* [Page Title](Common-Fields#Page-Title)

### Unique Fields to This Content Type

* **CDR ID** Database identifier from the CDR

#### Sections

This is a collection of top-level sections (displayed as individual pages), each composed of a

* **Section Title:** The title for this section
* **Section ID:** Unique (within this document) identifier for this section
* **HTML:** The actual markup for the section
