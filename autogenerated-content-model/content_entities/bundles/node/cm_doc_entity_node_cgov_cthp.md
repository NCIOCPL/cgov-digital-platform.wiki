# Cancer Type Homepage Bundle

[Back to entity type](cm_doc_content_entity_node.md)

## Basic Information

* **Bundle ID:** `cgov_cthp`
* **Label:** Cancer Type Homepage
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

* field_audience
  * **Display Label:** Current Page Audience
  * **Type:** list_string
  * **Description:** Select the audience for this page.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_audience_toggle
  * **Display Label:** Audience Toggle Link
  * **Type:** entity_reference
  * **Description:** Select the Cancer Type Home Page to which the current page should toggle.
  * **Required:** No
  * **Allowed node Types:**
    * [cgov_cthp](cm_doc_entity_node_cgov_cthp.md)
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

* field_cthp_cards
  * **Display Label:** CTHP Cards
  * **Type:** entity_reference_revisions
  * **Description:** No description
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [cgov_cthp_block_card](cm_doc_entity_paragraph_cgov_cthp_block_card.md)
    * [cgov_cthp_feature_card_external](cm_doc_entity_paragraph_cgov_cthp_feature_card_external.md)
    * [cgov_cthp_feature_card_internal](cm_doc_entity_paragraph_cgov_cthp_feature_card_internal.md)
    * [cgov_cthp_guide_card](cm_doc_entity_paragraph_cgov_cthp_guide_card.md)
    * [cgov_cthp_overview_card](cm_doc_entity_paragraph_cgov_cthp_overview_card.md)
    * [cgov_cthp_raw_html_card](cm_doc_entity_paragraph_cgov_cthp_raw_html_card.md)
    * [cgov_cthp_research_card](cm_doc_entity_paragraph_cgov_cthp_research_card.md)
    * [cgov_cthp_video_card](cm_doc_entity_paragraph_cgov_cthp_video_card.md)
  * **Cardinality:** Unlimited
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
  * **Description:** Overrides Lead Image for promotional use cases (lists, cards, social media sharing)
  * **Required:** No
  * **Allowed media Types:**
    * [cgov_image](cm_doc_entity_media_cgov_image.md)
  * **Cardinality:** 1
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
  * **Description:** Used to indicate how a page should be handled by both internal (sitewide search) and external (Google) search engines.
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
