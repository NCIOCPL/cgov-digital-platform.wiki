# Infographic Bundle

[Back to entity type](cm_doc_content_entity_media.md)

## Basic Information

* **Bundle ID:** `cgov_infographic`
* **Label:** Infographic
* **Description:** No description available
* **Workflow:** [Editorial Workflow](cm_doc_workflow_editorial_workflow.md) (content_moderation, 7 states)

## Fields

* name
  * **Display Label:** Name
  * **Type:** string
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* thumbnail
  * **Display Label:** Thumbnail
  * **Type:** image
  * **Description:** The thumbnail of the media item.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* body
  * **Display Label:** Body
  * **Type:** text_with_summary
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_accessible_version
  * **Display Label:** Accessibility Long Description
  * **Type:** string_long
  * **Description:** Used when the Alternative Text (alt text) is not sufficient to describe a complex chart, diagram, or infographic. Should not duplicate the alt text.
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

* field_caption
  * **Display Label:** Caption
  * **Type:** text_long
  * **Description:** Enter image caption [Displays below image]
  * **Required:** No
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
  * **Description:** Select which date to display. [Displays on page, beneath the body text.]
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
  * **Description:** Concise description for the page. Suggest max 75 characters. [Displays in: feature cards.]
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_image_promotional
  * **Display Label:** Promotional Image
  * **Type:** entity_reference
  * **Description:** Overrides Lead Image for promotional use cases (lists, cards, social media sharing).
  * **Required:** No
  * **Allowed media Types:**
    * [cgov_image](cm_doc_entity_media_cgov_image.md)
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_infographic
  * **Display Label:** Infographic – Desktop Version
  * **Type:** image
  * **Description:** Desktop version of the infographic.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_infographic_mobile
  * **Display Label:** Infographic – Mobile Version
  * **Type:** image
  * **Description:** Mobile version of the infographic. Will appear on devices with a screen size of 768px or smaller.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_list_description
  * **Display Label:** List Description
  * **Type:** string_long
  * **Description:** 2-3 sentence description of the page content. [Displays in: Lists on Home/Landing, Mini Landing, and Cancer Research pages. If left blank, meta description will display instead.]
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_meta_tags
  * **Display Label:** Meta Tags
  * **Type:** metatag
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_page_description
  * **Display Label:** Meta Description
  * **Type:** string
  * **Description:** Succinct description of the page content. [Displays in: internal and external search results. SEO best practice: Max 320 characters, most important information should be in the first 150 characters.]
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_pretty_url
  * **Display Label:** Pretty URL
  * **Type:** string
  * **Description:** Used as the last segment of the URL. Do not include slash. Leave blank if page is the designated landing page in the site section. Must be lowercase, with no space. Use hyphens to separate words. [See SEO Guidelines PDF for more details.]
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_public_use
  * **Display Label:** Public Use Text
  * **Type:** list_string
  * **Description:** Public Use Text appears at the bottom of the page.
  * **Required:** Yes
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
