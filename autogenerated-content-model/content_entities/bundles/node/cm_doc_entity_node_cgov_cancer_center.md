# Cancer Center Bundle

[Back to entity type](cm_doc_content_entity_node.md)

## Basic Information

* **Bundle ID:** `cgov_cancer_center`
* **Label:** Cancer Center
* **Description:** No description available
* **Workflow:** [Editorial Workflow](cm_doc_workflow_editorial_workflow.md) (content_moderation, 7 states)

## Fields

* title
  * **Display Label:** Institution Name
  * **Type:** string
  * **Description:** Name of the Institution. Acts as Title (H1 heading) for the page. [SEO best practice: – 75 characters, including spaces]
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

* field_address
  * **Display Label:** Address
  * **Type:** address
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_browser_title
  * **Display Label:** Browser Title
  * **Type:** string
  * **Description:** Browser title for the page. Site name is automatically appended (Browser Title - National Cancer Institute) [Displays in: internal and external search results, browser tabs, social media sharing, and when card title is blank. SEO best practice - 42 characters including spaces]
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_card_title
  * **Display Label:** Card Title
  * **Type:** string
  * **Description:** A shortened version of the title, for use in cards and lists. If left blank, browser title will display instead.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_date_display_mode
  * **Display Label:** Date Display Mode
  * **Type:** list_string
  * **Description:** Select which date to display. [Displays on page, beneath the body text]
  * **Required:** No
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

* field_date_posted
  * **Display Label:** Posted Date
  * **Type:** datetime
  * **Description:** Date the content was posted.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_date_reviewed
  * **Display Label:** Reviewed Date
  * **Type:** datetime
  * **Description:** Date that the content was last reviewed by subject matter expert.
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

* field_feature_card_description
  * **Display Label:** Feature Card Description
  * **Type:** string
  * **Description:** Concise description for the page. Suggest max 75 characters. [Displays in: feature cards]
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_image_promotional
  * **Display Label:** Cancer Center Image
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** No
  * **Allowed media Types:**
    * [cgov_image](cm_doc_entity_media_cgov_image.md)
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_institution_type
  * **Display Label:** Institution Type
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** No
  * **Allowed taxonomy_term Types:**
    * [cgov_cancer_center_types](cm_doc_entity_taxonomy_term_cgov_cancer_center_types.md)
  * **Cardinality:** 1
  * **Translatable:** No

* field_list_description
  * **Display Label:** List Description
  * **Type:** string_long
  * **Description:** 2-3 sentence description of the page content. [Displays in: Lists on Home/Landing, Mini Landing, and Cancer Research pages. If left blank, meta description will display instead]
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_meta_tags
  * **Display Label:** Meta Tags
  * **Type:** metatag
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_org_head_name
  * **Display Label:** Organization Head Name
  * **Type:** string
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_org_head_title
  * **Display Label:** Organization Head Title
  * **Type:** string
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_page_description
  * **Display Label:** Meta Description
  * **Type:** string
  * **Description:** Succinct description of the page content. [Displays in: internal and external search results. SEO best practice: Max 320 characters, most important information should be in the first 150 characters]
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_parent_institution
  * **Display Label:** Parent University/Institution Name
  * **Type:** string
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_phone_label_1
  * **Display Label:** Phone 1 Label
  * **Type:** string
  * **Description:** Display name for the primary phone number of the institution.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_phone_label_2
  * **Display Label:** Phone 2 Label
  * **Type:** string
  * **Description:** Display name for the secondary phone number of the institution.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_phone_number_1
  * **Display Label:** Phone 1 Number
  * **Type:** string
  * **Description:** Number of the primary phone number of the institution. Phone numbers should only use dashes, no parentheses. Extensions should be indicated with a comma and then ext. 555-555-5555, ext. 555
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_phone_number_2
  * **Display Label:** Phone 2 Number
  * **Type:** string
  * **Description:** Phone numbers should only use dashes, no parentheses. Extensions should be indicated with a comma and then ext. 555-555-5555, ext. 555
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_pretty_url
  * **Display Label:** Pretty URL
  * **Type:** string
  * **Description:** Used as the last segment of the URL. Leave blank if page is the designated landing page in the site section. Do not include slash (/). All lowercase, with no spaces; use hyphens to separate words.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_region
  * **Display Label:** Region
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** No
  * **Allowed taxonomy_term Types:**
    * [cgov_cancer_center_regions](cm_doc_entity_taxonomy_term_cgov_cancer_center_regions.md)
  * **Cardinality:** 1
  * **Translatable:** No

* field_related_resources
  * **Display Label:** Related Resources
  * **Type:** entity_reference_revisions
  * **Description:** No description
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [cgov_external_link](cm_doc_entity_paragraph_cgov_external_link.md)
    * [cgov_internal_link](cm_doc_entity_paragraph_cgov_internal_link.md)
    * [cgov_media_link](cm_doc_entity_paragraph_cgov_media_link.md)
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

* field_search_engine_restrictions
  * **Display Label:** Search Engine Restrictions
  * **Type:** list_string
  * **Description:** Indicate how a page should be handled by internal (sitewide search) and external (Google) search engines.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_site_section
  * **Display Label:** Site Section
  * **Type:** entity_reference
  * **Description:** The section of the site in which this content should live. This will inform the URL.
  * **Required:** Yes
  * **Allowed taxonomy_term Types:**
    * [cgov_site_sections](cm_doc_entity_taxonomy_term_cgov_site_sections.md)
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_sort_title
  * **Display Label:** Sort Title
  * **Type:** string
  * **Description:** Name that will override the Institution Name when results are sorted alphabetically.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_website_title
  * **Display Label:** Website Title
  * **Type:** string
  * **Description:** Title for institutions website. Should be descriptive (Institution Name website)
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_website_url
  * **Display Label:** Website URL
  * **Type:** string
  * **Description:** URL of the institution. Include the http://
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No



---

*Generated on: 2025-07-10 09:37:38 EDT*
