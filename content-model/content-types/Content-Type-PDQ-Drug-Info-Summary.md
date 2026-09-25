## Description
PDQ Drug Information Summary (DIS) pages host a summary of information for both individual and combinations of FDA-approved cancer drugs. These pages are meant to deliver a summary of information to visitors, and to direct them to resources for more information on the drug/drug combo.

## Properties
* **Display Name:** PDQ Drug Info Summary
* **Machine-readable Name:** pdq_drug_information_summary
* **Description:** Information summary for individual FDA-approved cancer drugs and drug combinations. 

## Form Display Order
The order of fields displaying on this Content Type.
- Site Section
- Pretty URL
- Page Title *Reuse from current Content Type
- Browser Title *Reuse from current Content Type
- Meta Description
- CDR ID
- Pronunciation Key
- Pronunciation Audio
- Intro Text
- Drug Info Type
- US Brand Name(s) (Conditional on selection from Drug Info Type [**Single**])
- FDA Drug Label URL (Conditional on selection from Drug Info Type [**Single**])
- Drugs in the Combination (Conditional on selection from Drug Info Type [**Combo**])
- Article Body (this becomes a common field with this being the second implementation)
- Posted Date
- Updated Date
- Reviewed Date
- Date Display
- Related Resources
- Public Use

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
- Intro Text (Simple WYSIWYG)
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
  - **Field Name:** field_pdq_audio_id[0][value] (this field exists currently, use the same name, but update it)
  - **Label:** Pronunciation Audio ID
  - **Type:** Numerical Field
  - **Required:** No
  - **Tooltip Text:** CDR ID of the audio file for the drug's pronunciation.
  - **Cardinality:** 1
  - **Translatable:** No
- **Pronunciation Key** (will be unique when created here, but needs to move to Common Fields once it's added to PDQ CIS pages)
  - **Field Name:** field_pdq_pronunciation_key[0][value] (this field exists currently, use the same name, but change it)
  - **Label:** Pronunciation Key
  - **Type:** Text Field
  - **Required:** No
  - **Tooltip Text:** The drug's pronunciation key in the current language.
  - **Cardinality:** 1
  - **Translatable:** No
- **Drug Info Type**
  - **Field Name:** field_drug_info_type
  - **Label:** Drug Info Type
  - **Type:** Dropdown
    - **Dropdown Options:** "Single Drug" [Default], "Drug Combo"
  - **Required:** Yes
  - **Max characters:** N/A
  - **Tooltip Text:** Select the type of drug information for this page. Choose Single Drug for information about one drug, or Drug Combination for information about a combination of drugs.
  - **Cardinality:** 1
  - **Translatable:** No
- **US Brand Name(s)**
  - **Field Name:** field_us_brand_name
  - **Label:** US Brand Name(s)
  - **Type:** Text Field
  - **Required:** No
  - **Tooltip:** Enter the US Brand Names for the Single Drug
  - **Cardinality:** -1
  - **Translatable:** No
- **FDA Drug Label URL**
  - **Field Name:** field_fda_drug_label_url
  - **Label:** FDA Drug Label URL
  - **Type:** Text Field
  - **Required:** No
  - **Tooltip Text:** Enter the full URL for the FDA drug label, starting with https://
  - **Cardinality:** 1
  - **Translatable:** No
  - **Conditionality:** This field only appears when the option for Drug Info Type is set to "Single Drug"
- **Drugs in Combination**
  - **Field Name:** field_drugs_in_combination
  - **Label:** Drugs in Combination
  - **Type:** NCIDS Streamlined WYSIWYG without Headings
  - **Required:** No
  - **Tooltip Text:** N/A
  - **Cardinality:** 1
  - **Translatable:** No
  - **Conditionality:** This field only appears when the option for Drug Info Type is set to "Drug Combo"

### Open Questions/Migration Notes
- The CDR ID will be kept for traceability, but it has no function
- Lead and Promotional Images will not be added during the migration. They should be added later for consistency with other content types
- There are no Spanish pages, so there's no need for translation of fields or having a language toggle, and that can be added later
- We will add Card Title, List Description, Feature Card Description, and Search Engine Restrictions in a later ticket to allow PDQ DIS pages for feature cards
