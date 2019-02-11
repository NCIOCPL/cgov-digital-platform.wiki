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
* [Public Use](Common-Fields#public-use) Always set false
* [Meta Description](Common-Fields#meta-description) - load from `/DrugInformationSummary/DrugInfoMetaData/DrugInfoDescription`
* [Body](Common-Fields#Body) - The markup for the document summary.
* [Syndicate](Common-Fields#Syndicate) - set to do not syndicate for DIS.
* [Syndication Keywords](Common-Fields#Syndication-Keywords)


### PDQ Common Fields
* [CDR ID](PDQ-Common-Fields#cdr-id) Database identifier from the CDR
* [Pronunciation Key](PDQ-Common-Fields#pronunciation-key) The drug's pronunciation key in the node's language. Load from `/DrugInformationSummary/DrugInfoMetaData/PronunciationInfo/TermPronunciation`.
* [Pronunciation Audio ID](PDQ-Common-Fields#pronunciation-audio-id) CDR ID of the audio file for the drug's pronunciation. Load from `/DrugInformationSummary/DrugInfoMetaData/PronunciationInfo/MediaLink[@language='en']`.
* PDQ URL

### Unique Fields to This Content Type

(none)

## Form Display Order
* Language dropdown
* PDQ URL (this is set in the CDR, but should be visible to Drupal users)
* Page Title
* Meta Description
* CDR ID
* Body
* Posted Date
* Updated Date
* Public Use 
* Syndicate (set to do not syndicate)