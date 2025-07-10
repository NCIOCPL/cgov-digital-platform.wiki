# Event Bundle

[Back to entity type](cm_doc_content_entity_node.md)

## Basic Information

* **Bundle ID:** `cgov_event`
* **Label:** Event
* **Description:** No description available
* **Workflow:** [Editorial Workflow](cm_doc_workflow_editorial_workflow.md) (content_moderation, 7 states)

## Fields

* title
  * **Display Label:** Event Title
  * **Type:** string
  * **Description:** Unique and descriptive Title (H1 heading) for the page. [Displays on: Lists, SEO best practice – 75 characters including spaces]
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

* field_all_day_event
  * **Display Label:** All Day Event?
  * **Type:** boolean
  * **Description:** If checked, times will be hidden. Only applies to single-day events. Multi-day events have times hidden by default.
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

* field_city_state
  * **Display Label:** City/State/Country
  * **Type:** string
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_event_end_date
  * **Display Label:** Event End Date & Time
  * **Type:** datetime
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_event_group
  * **Display Label:** Event Group
  * **Type:** entity_reference
  * **Description:** Select the event group for which your event is associated.
  * **Required:** Yes
  * **Allowed taxonomy_term Types:**
    * [cgov_event_group](cm_doc_entity_taxonomy_term_cgov_event_group.md)
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_event_series
  * **Display Label:** Event Series
  * **Type:** entity_reference
  * **Description:** Begin typing event series and if applicable, select series from autosuggest dropdown.
  * **Required:** No
  * **Allowed taxonomy_term Types:**
    * [cgov_event_series](cm_doc_entity_taxonomy_term_cgov_event_series.md)
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_event_start_date
  * **Display Label:** Event Start Date & Time
  * **Type:** datetime
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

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
    * [cgov_image](cm_doc_entity_media_cgov_image.md)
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

* field_room
  * **Display Label:** Room
  * **Type:** string
  * **Description:** Displays only what is entered in this field. Include the word "Room" if you would like that to display (e.g., "Room 7E032")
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

* field_venue
  * **Display Label:** Venue
  * **Type:** entity_reference
  * **Description:** Begin typing location of event and if applicable, select venue from autosuggest dropdown.
  * **Required:** No
  * **Allowed taxonomy_term Types:**
    * [cgov_event_venues](cm_doc_entity_taxonomy_term_cgov_event_venues.md)
  * **Cardinality:** 1
  * **Translatable:** Yes



---

*Generated on: 2025-07-10 09:37:38 EDT*
