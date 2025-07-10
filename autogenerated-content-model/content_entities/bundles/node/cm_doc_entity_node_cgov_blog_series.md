# Blog Series Bundle

[Back to entity type](cm_doc_content_entity_node.md)

## Basic Information

* **Bundle ID:** `cgov_blog_series`
* **Label:** Blog Series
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

* field_about_blog
  * **Display Label:** About Blog
  * **Type:** text_long
  * **Description:** Text that appears below the blog title and above the first blog post. Should be no more than 1-2 sentences.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_allow_comments
  * **Display Label:** Allow Comments
  * **Type:** list_string
  * **Description:**  
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_archive_back_years
  * **Display Label:** Archive Back Years
  * **Type:** integer
  * **Description:** Select number of years to display in Blog Archive block.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_archive_group_by
  * **Display Label:** Archive Group By
  * **Type:** list_string
  * **Description:** Select a display option for the Blog Archive block. The archive may be grouped by years or subdivided into months.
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

* field_blog_series_shortname
  * **Display Label:** Blog Series Shortname
  * **Type:** string
  * **Description:** Used to pull down the Disqus URL for a given blog post. Cannot include spaces. Use hyphens between words.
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

* field_featured_posts
  * **Display Label:** Featured Posts
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** No
  * **Allowed node Types:**
    * [cgov_blog_post](cm_doc_entity_node_cgov_blog_post.md)
  * **Cardinality:** 3
  * **Translatable:** Yes

* field_feature_card_description
  * **Display Label:** Feature Card Description
  * **Type:** string
  * **Description:** Concise description for the page. Suggest max 75 characters. [Displays in: feature cards]
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_feedburner_url
  * **Display Label:** Subscription URL
  * **Type:** string
  * **Description:** Link to allow users to sign up for blog updates. Appears as 'Subscribe' link below Blog Series title.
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

* field_num_display_posts
  * **Display Label:** Number of Posts to Display
  * **Type:** integer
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

* field_public_use
  * **Display Label:** Public Use Text
  * **Type:** list_integer
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_recommended_content_header
  * **Display Label:** Recommended Content Header
  * **Type:** string
  * **Description:** Header that displays above Recommended Content added to the bottom of blog posts in this blog series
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

* field_show_list_thumbnails
  * **Display Label:** List Thumbnails
  * **Type:** list_string
  * **Description:** Select `Show Thumbnails` to display a thumbnail image on a Blog Series listing page.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_site_section
  * **Display Label:** Site Section
  * **Type:** entity_reference
  * **Description:** Used to indicate how a page should be handled by both internal (sitewide search) and external (Google) search engines.
  * **Required:** Yes
  * **Allowed taxonomy_term Types:**
    * [cgov_site_sections](cm_doc_entity_taxonomy_term_cgov_site_sections.md)
  * **Cardinality:** 1
  * **Translatable:** Yes



---

*Generated on: 2025-07-10 09:37:38 EDT*
