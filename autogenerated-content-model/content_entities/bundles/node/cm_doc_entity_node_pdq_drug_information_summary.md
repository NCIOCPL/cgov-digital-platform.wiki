# PDQ Drug Information Summary Bundle

[Back to entity type](cm_doc_content_entity_node.md)

## Basic Information

* **Bundle ID:** `pdq_drug_information_summary`
* **Label:** PDQ Drug Information Summary
* **Description:** No description available
* **Workflow:** [PDQ Workflow](cm_doc_workflow_pdq_workflow.md) (content_moderation, 2 states)

## Fields

* title
  * **Display Label:** Title
  * **Type:** string
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* body
  * **Display Label:** Body
  * **Type:** text_with_summary
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_browser_title
  * **Display Label:** Browser Title
  * **Type:** string
  * **Description:** Browser title for the page. Site name is automatically appended (Browser Title - National Cancer Institute) [Displays in: internal and external search results, browser tabs, social media sharing, and when card title is blank. SEO best practice - 42 characters including spaces]
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_date_display_mode
  * **Display Label:** Date Display Mode
  * **Type:** list_string
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

* field_date_posted
  * **Display Label:** Posted Date
  * **Type:** datetime
  * **Description:** Date the content was posted. Defaults to today's date but can be overridden. 
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_date_updated
  * **Display Label:** Updated Date
  * **Type:** datetime
  * **Description:** Date that changes were published to body text of page.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_meta_tags
  * **Display Label:** Meta Tags
  * **Type:** metatag
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_page_description
  * **Display Label:** Meta Description
  * **Type:** string
  * **Description:** Used for SEO (this would be different from description, since it's for advertising our content within search engines)
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_pdq_audio_id
  * **Display Label:** Pronunciation Audio ID
  * **Type:** integer
  * **Description:** CDR ID of the audio file for the drug's pronunciation.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_pdq_cdr_id
  * **Display Label:** CDR ID
  * **Type:** integer
  * **Description:** Originating CDR document ID
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_pdq_pronunciation_key
  * **Display Label:** Pronunciation Key
  * **Type:** string
  * **Description:** The drug's pronunciation key in the current language
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_pdq_url
  * **Display Label:** PDQ Summary URL
  * **Type:** string
  * **Description:** Used by the content type's pathauto rule.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_public_use
  * **Display Label:** Public Use
  * **Type:** list_integer
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes



---

*Generated on: 2025-07-10 09:37:38 EDT*
