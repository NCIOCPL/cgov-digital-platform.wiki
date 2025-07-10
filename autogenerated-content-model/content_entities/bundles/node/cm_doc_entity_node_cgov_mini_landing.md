# Mini Landing Page Bundle

[Back to entity type](cm_doc_content_entity_node.md)

## Basic Information

* **Bundle ID:** `cgov_mini_landing`
* **Label:** Mini Landing Page
* **Description:** No description available
* **Workflow:** [Editorial Workflow](cm_doc_workflow_editorial_workflow.md) (content_moderation, 7 states)

## Fields

* title
  * **Display Label:** Page Title
  * **Type:** string
  * **Description:** Unique and descriptive Title (H1 heading) for the page. [SEO best practice: 75 characters including spaces]
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_banner_image
  * **Display Label:** Banner Image
  * **Type:** image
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
  * **Display Label:** Promotional Image
  * **Type:** entity_reference
  * **Description:** Used for lists, cards, and social media sharing.
  * **Required:** No
  * **Allowed media Types:**
    * [cgov_image](cm_doc_entity_media_cgov_image.md)
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_landing_contents
  * **Display Label:** Contents
  * **Type:** entity_reference_revisions
  * **Description:** Contents of the Landing Page.
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [cgov_content_block](cm_doc_entity_paragraph_cgov_content_block.md)
    * [cgov_two_item_feature_row](cm_doc_entity_paragraph_cgov_two_item_feature_row.md)
    * [cgov_list](cm_doc_entity_paragraph_cgov_list.md)
    * [cgov_card_borderless](cm_doc_entity_paragraph_cgov_card_borderless.md)
    * [cgov_card_raw_html](cm_doc_entity_paragraph_cgov_card_raw_html.md)
    * [cgov_dynamic_list](cm_doc_entity_paragraph_cgov_dynamic_list.md)
    * [ncids_slim_hero](cm_doc_entity_paragraph_ncids_slim_hero.md)
    * [ncids_3_feature_row_opt_head](cm_doc_entity_paragraph_ncids_3_feature_row_opt_head.md)
    * [ncids_content_block](cm_doc_entity_paragraph_ncids_content_block.md)
    * [ncids_dynamic_list](cm_doc_entity_paragraph_ncids_dynamic_list.md)
    * [ncids_flag_card_group](cm_doc_entity_paragraph_ncids_flag_card_group.md)
    * [ncids_mlp_two_column_layout](cm_doc_entity_paragraph_ncids_mlp_two_column_layout.md)
    * [ncids_summary_box](cm_doc_entity_paragraph_ncids_summary_box.md)
    * [ncids_imageless_card_group](cm_doc_entity_paragraph_ncids_imageless_card_group.md)
    * [ncids_wide_guide_card](cm_doc_entity_paragraph_ncids_wide_guide_card.md)
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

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

* field_mlp_page_style
  * **Display Label:** Mini Landing Page Style
  * **Type:** list_string
  * **Description:** Select a template for the page
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_page_description
  * **Display Label:** Meta Description
  * **Type:** string
  * **Description:** Succinct description of the page content. [Displays in: internal and external search results. SEO best practice: Max 320 characters, most important information should be in the first 150 characters]
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_pretty_url
  * **Display Label:** Pretty URL
  * **Type:** string
  * **Description:** Used as the last segment of the URL. Leave blank if page is the designated landing page in the site section. Do not include slash (/). All lowercase, with no spaces; use hyphens to separate words.
  * **Required:** No
  * **Cardinality:** 1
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



---

*Generated on: 2025-07-10 09:37:38 EDT*
