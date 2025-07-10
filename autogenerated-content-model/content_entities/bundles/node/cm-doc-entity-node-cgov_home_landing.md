# Home and Landing Bundle

[Back to entity type](cm-doc-content-entity-node)

## Basic Information

* **Bundle ID:** `cgov_home_landing`
* **Label:** Home and Landing
* **Description:** No description available

## Fields

* title
  * **Display Label:** Page Title
  * **Type:** string
  * **Description:** Unique and descriptive Title (H1 heading) for the page. [SEO best practice: 75 characters including spaces]
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_additional_library
  * **Display Label:** Additional Front-End Library
  * **Type:** list_string
  * **Description:** Use to add additional JS/CSS to a page. Do not do this unless you are a Drupal Admin.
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

* field_hero_banner
  * **Display Label:** Hero Banner
  * **Type:** entity_reference_revisions
  * **Description:** The Hero Banner for the Landing Page.

  * **Required:** No
  * **Allowed Paragraph Types:**
    * [cgov_hero_banner](cm-doc-entity-paragraph-cgov_hero_banner)
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_image_promotional
  * **Display Label:** Promotional Image
  * **Type:** entity_reference
  * **Description:** Used for lists, cards, and social media sharing.
  * **Required:** No
  * **Allowed media Types:**
    * [cgov_image](cm-doc-entity-media-cgov_image)
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_landing_contents
  * **Display Label:** Contents
  * **Type:** entity_reference_revisions
  * **Description:** Contents of the Landing Page.
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [cgov_primary_feature_row](cm-doc-entity-paragraph-cgov_primary_feature_row)
    * [cgov_guide_row](cm-doc-entity-paragraph-cgov_guide_row)
    * [cgov_secondary_feature_row](cm-doc-entity-paragraph-cgov_secondary_feature_row)
    * [cgov_multimedia_row](cm-doc-entity-paragraph-cgov_multimedia_row)
    * [cgov_list](cm-doc-entity-paragraph-cgov_list)
    * [cgov_column_one](cm-doc-entity-paragraph-cgov_column_one)
    * [cgov_column_two](cm-doc-entity-paragraph-cgov_column_two)
    * [cgov_card_raw_html](cm-doc-entity-paragraph-cgov_card_raw_html)
    * [cgov_content_block](cm-doc-entity-paragraph-cgov_content_block)
    * [cgov_card_borderless](cm-doc-entity-paragraph-cgov_card_borderless)
    * [cgov_title_first_feature_card_ro](cm-doc-entity-paragraph-cgov_title_first_feature_card_ro)
    * [ncids_2_guide_card_row](cm-doc-entity-paragraph-ncids_2_guide_card_row)
    * [ncids_3_feature_card_row](cm-doc-entity-paragraph-ncids_3_feature_card_row)
    * [ncids_3_guide_card_row](cm-doc-entity-paragraph-ncids_3_guide_card_row)
    * [ncids_inline_video](cm-doc-entity-paragraph-ncids_inline_video)
    * [ncids_promo_block_external](cm-doc-entity-paragraph-ncids_promo_block_external)
    * [ncids_promo_block_internal](cm-doc-entity-paragraph-ncids_promo_block_internal)
    * [ncids_call_to_action_strip](cm-doc-entity-paragraph-ncids_call_to_action_strip)
    * [ncids_two_column_container](cm-doc-entity-paragraph-ncids_two_column_container)
    * [ncids_hero](cm-doc-entity-paragraph-ncids_hero)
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

* field_page_description
  * **Display Label:** Meta Description
  * **Type:** string
  * **Description:** Succinct description of the page content. [Displays in: internal and external search results. SEO best practice: Max 320 characters, most important information should be in the first 150 characters]
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_page_style
  * **Display Label:** Home and Landing Page Style
  * **Type:** list_string
  * **Description:** Select a template for the page
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_page_subheading
  * **Display Label:** Subheading
  * **Type:** string
  * **Description:** Displays only on Home & Landing Pages using NCIDS with Title style. Displays below H1 Page Title. Used to provide additional context, such as organizational hierarchy or high-level overview for landing pages not using hero with tagline.
  * **Required:** No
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
    * [cgov_site_sections](cm-doc-entity-taxonomy_term-cgov_site_sections)
  * **Cardinality:** 1
  * **Translatable:** Yes



---

*Generated on: 2025-07-10 11:25:30 EDT*
