# Blog Post Bundle

[Back to entity type](cm-doc-content-entity-node)

## Basic Information

* **Bundle ID:** `cgov_blog_post`
* **Label:** Blog Post
* **Description:** No description available

## Fields

* title
  * **Display Label:** Page Title
  * **Type:** string
  * **Description:** Unique and descriptive Title (H1 heading) for the page. [SEO best practice: 75 characters including spaces]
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

* field_author
  * **Display Label:** Author
  * **Type:** string
  * **Description:** Enter the full name of the post's author or enter the applicable NCI staff group, e.g. CRCHD Staff
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_blog_series
  * **Display Label:** Blog Series
  * **Type:** entity_reference
  * **Description:** Select the Blog to which this Post will belong.
  * **Required:** Yes
  * **Allowed node Types:**
    * [cgov_blog_series](cm-doc-entity-node-cgov_blog_series)
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_blog_topics
  * **Display Label:** Blog Topics
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** No
  * **Allowed taxonomy_term Types:**
    * [cgov_blog_topics](cm-doc-entity-taxonomy_term-cgov_blog_topics)
  * **Cardinality:** 4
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

* field_citation
  * **Display Label:** Citation
  * **Type:** entity_reference_revisions
  * **Description:** No description
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [cgov_citation](cm-doc-entity-paragraph-cgov_citation)
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

* field_date_posted
  * **Display Label:** Posted Date
  * **Type:** datetime
  * **Description:** Date the content was posted.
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

* field_image_article
  * **Display Label:** Lead Image
  * **Type:** entity_reference
  * **Description:** Displays in top right position on the page. Used for lists, cards, and social media sharing, unless Promotional Image is selected.
  * **Required:** No
  * **Allowed media Types:**
    * [cgov_image](cm-doc-entity-media-cgov_image)
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_image_promotional
  * **Display Label:** Promotional Image
  * **Type:** entity_reference
  * **Description:** Overrides Lead Image for promotional use cases (lists, cards, social media sharing)
  * **Required:** No
  * **Allowed media Types:**
    * [cgov_image](cm-doc-entity-media-cgov_image)
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_intro_text
  * **Display Label:** Intro Text
  * **Type:** text_long
  * **Description:** Introductory text for the content on the page. [Displays above the body content; no character limit]
  * **Required:** No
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
  * **Description:** Used as the last segment of the URL. Do not include slash. Leave blank if page is the designated landing page in the site section. Must be lowercase, with no space. Use hyphens to separate words. [See SEO Guidelines PDF for more details.]
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_public_use
  * **Display Label:** Public Use Text
  * **Type:** list_integer
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_recommended_content
  * **Display Label:** Recommended Content
  * **Type:** entity_reference_revisions
  * **Description:** No description
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [cgov_card_internal](cm-doc-entity-paragraph-cgov_card_internal)
    * [cgov_card_external](cm-doc-entity-paragraph-cgov_card_external)
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

* field_related_resources
  * **Display Label:** Related Resources
  * **Type:** entity_reference_revisions
  * **Description:** No description
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [cgov_external_link](cm-doc-entity-paragraph-cgov_external_link)
    * [cgov_internal_link](cm-doc-entity-paragraph-cgov_internal_link)
    * [cgov_media_link](cm-doc-entity-paragraph-cgov_media_link)
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

* field_search_engine_restrictions
  * **Display Label:** Search Engine Restrictions
  * **Type:** list_string
  * **Description:** Indicate how a page should be handled by internal (sitewide search) and external (Google) search engines.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes



---

*Generated on: 2025-07-10 11:25:30 EDT*
