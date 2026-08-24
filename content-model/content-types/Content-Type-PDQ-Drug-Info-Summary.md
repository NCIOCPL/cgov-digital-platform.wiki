# OLD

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
* [Posted Date](Common-Fields#posted-date) date_first_published - load from `/DrugInformationSummary/DateFirstPublished` if present, null otherwise.
* [Updated Date](Common-Fields#updated-date-) - load from `/DrugInformationSummary/DateLastModified` if present, null otherwise.
* [Meta Description](Common-Fields#meta-description) - load from `/DrugInformationSummary/DrugInfoMetaData/DrugInfoDescription`
* [Body](Common-Fields#Body) - The markup for the document summary.
* [Syndicate](Common-Fields#Syndicate) - set to do not syndicate for DIS.
* [Syndication Keywords](Common-Fields#Syndication-Keywords)


### PDQ Common Fields
* [CDR ID](PDQ-Common-Fields#cdr-id) Database identifier from the CDR
* [Pronunciation Key](PDQ-Common-Fields#pronunciation-key) The drug's pronunciation key in the node's language. Load from `/DrugInformationSummary/DrugInfoMetaData/PronunciationInfo/TermPronunciation`.
* [Pronunciation Audio ID](PDQ-Common-Fields#pronunciation-audio-id) CDR ID of the audio file for the drug's pronunciation. Load from `/DrugInformationSummary/DrugInfoMetaData/PronunciationInfo/MediaLink[@language='en']`.
* PDQ URL - the full URL entered in the CDR (https://)

### Unique Fields to This Content Type

(none)

## Meta Data
### Common Metadata
TBD
### Local Metadata
TBD

## Form Display Order
* Language dropdown
* PDQ URL (this is set in the CDR, but should be visible to Drupal users)
* Page Title
* CDR ID
* Meta Description
* Body
* Posted Date
* Updated Date
* Syndicate (set to do not syndicate)
* Syndication Keywords

# NEW FOR NCIDS MIGRATION 19AUG2026 - In Progress

PDQ Drug Information Summary (DIS) pages host a summary of information for both individual and combinations of FDA-approved cancer drugs. These pages are meant to deliver a summary of information to visitors, and to direct them to resources for more information on the drug/drug combo.

## Properties
* **Display Name:** PDQ Drug Info Summary
* **Machine-readable Name:** pdq_drug_information_summary
* **Description:** Information summary for individual FDA-approved cancer drugs and drug combinations. 

## Fields

### Common Fields
- Site Section
- Pretty URL
- Page Title
- Browser Title
- Card Title
- Meta Description
- List Description
- Feature Card Description
- CDR ID???
- Intro Text (streamlined WYSIWYG without headings)
- Article Body (uses Body Section paragraphs detailed below)
- [Related Resources](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Common-Fields#related-resources) 
- Public Use
- Search Engine Restrictions
- Posted Date
- Updated Date
- Revised Date
- Date Display

### Unique Fields

- **Pronunciation Audio ID** (will be unique when created here, but needs to move to Common Fields once it's added to PDQ CIS pages)
  - **Field Name:** field_pdq_audio-id-0-value (this field exists currently, use the same name, but update it)
  - **Label:** Pronunciation Audio ID
  - **Type:** Text Field
  - **Required:** No
  - **Tooltip Text:** CDR ID of the audio field for the drug's pronunciation.
  - **Cardinality:** 1
  - **Translatable:** No
- **Pronunciation Key** (will be unique when created here, but needs to move to Common Fields once it's added to PDQ CIS pages)
  - **Field Name:** field_pdq_audio-id-0-value (this field exists currently, use the same name, but change it)
  - **Label:** Pronunciation Key
  - **Type:** Text Field
  - **Required:** No
  - **Tooltip Text:** The drug's pronunciation key in the current language.
  - **Cardinality:** 1
  - **Translatable:** No
- **FDA Approval for Solo/Combo**
  - **Field Name:** field_fda_approval
  - **Label:** FDA Approval for Solo/Combo
  - **Type:** Dropdown
    - **Dropdown Options:** "Solo Drug" [Default], "Drug Combo"
  - **Required:** Yes
  - **Max characters:** N/A
  - **Tooltip Text:** Choose Solo Drug for an individual drug summary or Drug Combo for a combination of drugs.
  - **Cardinality:** 1
  - **Translatable:** No
- **FDA External Reference**
  - **Field Name:** field_fda_ext_ref (Or can we reuse link with different label and tooltip?)
  - **Label:** FDA External Reference
  - **Type:** Text Field
  - **Required:** No
  - **Tooltip Text:** Enter the full URL starting with https://
  - **Cardinality:** 1
  - **Translatable:** No?
  - **Conditionality:** This field only appears when the option for FDA Approval for Solo/Combo is set to "Solo Drug"


### Paragraph Types
- **Body Section** (paragraph type)
  - **Heading**
  - **Field Name:** field_body_section_heading
  - **Label:** Heading
  - **Type:** Text (plain)
  - **Required:** No
  - **Max characters:** 255
  - **Tooltip Text:** None
  - **Cardinality:** 1
  - **Translatable:** Yes
- **Content**
  - **Field Name:** field_body_section_content
  - **Label:** Content
  - **Type:** NCIDS Full WYSIWYG
  - Required: No
  - Max characters: N/A
  - Tooltip Text: None
  - **Cardinality:** 1
  - **Translatable:** Yes
  - **NCIDS Full WYSIWYG**

### Form Display Order
The order of fields displaying on this Content Type.
- Site Section 
- Pretty URL 
- Page Title *Reuse from current Content Type 
- Browser Title *Reuse from current Content Type
- Card Title
- Meta Description
- List Description
- Feature Card Description
- Pronunciation Key +will be unique to start with only DIS pages, and then will be reused on CIS
- Pronunciation Audio +will be unique to start with only DIS pages, and then will be reused on CIS
- Intro Text -Reuse from the Article
- FDA Approval for Solo/Combo
- FDA External Reference (Conditional on selection from FDA Approval for Solo/Combo)
- Article Body (this becomes a common field with this being the second implementation)
- *Lead Image* (this is a new field that will be added after the migration is done)
- *Promotional Image* (this is a a new field that will be added after the migration is done)
- Related Resources
- Public Use
- Search Engine Restrictions
- Posted Date
- Updated Date
- Revised Date
- Date Display

### Open Questions/Migration Notes
- What is the CDR ID for, and do we need to keep it? A: Figure out if we need to keep/remove due to dependency with the pronunciation audio CDR ID
- Remove the PDQ Summary URL field
- Lead and Promotional Images will not be added during the migration. They should be added later for consistency with other content types
- There are no Spanish pages, so there's no need for translation of fields or having a language toggle
