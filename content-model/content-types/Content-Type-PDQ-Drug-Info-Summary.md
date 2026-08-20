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
- Page Title
- Browser Title
- Language
- Site Section
- Pretty URL
- Card Title
- Meta Description
- List Description
- Feature Card Description
- CDR ID???
- Pronunciation Key (may only be a PDQ common field, but should be common now that it's in NCIDS)
- Pronunciation Audio (may only be a PDQ common field, but should be common now that it's in NCIDS)
- [Body](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Common-Fields#body) (NCIDS Full WYSIWYG)
- Promotional Image???
- [Related Resources](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Common-Fields#related-resources) 
- Public Use
- Search Engine Restrictions
- Posted Date
- Updated Date
- Revised Date
- Date Display

### Unique Fields

- **FDA Approval for Solo/Combo**
  - **Field Name:** field_fda_approval
  - **Label:** FDA Approval for Solo/Combo
  - **Type:** Dropdown
    - **Dropdown Options:** "Solo Drug" [Default], "Drug Combo"
  - **Required:** Yes
  - **Max characters:** N/A
  - **Tooltip Text:** Choose Solo Drug for an individual drug summary or Drug Combo for a combination of drugs.
  - **Cardinality:** ?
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
- **Article Body**
  - **Field Name:** field_article_body (reuse from Articles and make this a common field? https://github.com/NCIOCPL/cgov-digital-platform/wiki/Content-Type-Article#article-body)
  - **Label:** Body
  - **Type:** Paragraphs
    - **Allowed Types:** Body Section
  - **Required:** No
  - **Max characters:** N/A
  - **Tooltip Text:** None
  - **Cardinality:** Multiple
  - **Translatable:** Yes (should need to be if reusing the field, but there are no Spanish DIS pages, so confirm)
  - Uses paragraphs_asymmetric_translation_widgets for edit widget. (Important in order to allow translatable)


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
  - **Type:** Text (Formatted, Long)
  - Required: No
  - Max characters: N/A
  - Tooltip Text: None
  - **Cardinality:** 1
  - **Translatable:** Yes
  - **NCIDS Full WYSIWYG**

### Form Display Order
The order of fields displaying on this Content Type.
- Language
- Site Section
- Pretty URL
- Page Title
- Browser Title
- Card Title
- Meta Description
- List Description
- Feature Card Description
- Pronunciation Key
- Pronunciation Audio
- First Body
- FDA Approval for Solo/Combo
- FDA External Reference (Conditional on selection from FDA Approval for Solo/Combo)
- Article Body
- Promotional Image???
- Related Resources
- Public Use
- Search Engine Restrictions
- Posted Date
- Updated Date
- Revised Date
- Date Display

### Open Questions
- What is the CDR ID for, and do we need to keep it?
- What is the PDQ Summary URL and do we need to keep it?
- Do we want a Promotional Image for these pages?
- How should we handle fields being translatable, especially new fields?
- Can the FDA External Resource field be the External Link field reused with a different title and tooltip?
- What should the cardinality be for new fields?
- 
