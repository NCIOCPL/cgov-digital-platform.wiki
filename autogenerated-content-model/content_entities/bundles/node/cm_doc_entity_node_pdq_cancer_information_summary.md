# PDQ Cancer Information Summary Bundle

[Back to entity type](cm_doc_content_entity_node.md)

## Basic Information

* **Bundle ID:** `pdq_cancer_information_summary`
* **Label:** PDQ Cancer Information Summary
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

* field_browser_title
  * **Display Label:** Browser Title
  * **Type:** string
  * **Description:** Browser title for the page. Site name is automatically appended (Browser Title - National Cancer Institute) [Displays in: internal and external search results, browser tabs, social media sharing, and when card title is blank. SEO best practice - 42 characters including spaces]
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_cthp_card_title
  * **Display Label:** CTHP Card Title
  * **Type:** string
  * **Description:** Title for the Cancer Type Home Page card for this summary.
  * **Required:** Yes
  * **Cardinality:** 1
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

* field_hhs_syndication
  * **Display Label:** HHS Syndication
  * **Type:** hhs_syndication
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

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
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_pdq_audience
  * **Display Label:** Audience
  * **Type:** list_string
  * **Description:** Identifies the content item's target audience
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_pdq_cdr_id
  * **Display Label:** CDR ID
  * **Type:** integer
  * **Description:** Originating CDR document ID
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_pdq_intro_text
  * **Display Label:** Intro Text
  * **Type:** text_long
  * **Description:** Optional introductory section displayed at the top of the summary without a title.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_pdq_is_svpc
  * **Display Label:** SVPC Summary
  * **Type:** boolean
  * **Description:** Flag indicating whether this Cancer Information Summary was created as part of the <em>Single View Patient Content</em> project.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_pdq_summary_type
  * **Display Label:** Summary Type
  * **Type:** list_string
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_pdq_suppress_otp
  * **Display Label:** Hide "On This Page" Section
  * **Type:** boolean
  * **Description:** Flag indicating whether the list of top-level sections with jump links should not be displayed for this summary's page.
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

* field_summary_sections
  * **Display Label:** Summary Sections
  * **Type:** entity_reference_revisions
  * **Description:** No description
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [pdq_summary_section](cm_doc_entity_paragraph_pdq_summary_section.md)
  * **Cardinality:** Unlimited
  * **Translatable:** Yes



---

*Generated on: 2025-07-10 09:37:38 EDT*
