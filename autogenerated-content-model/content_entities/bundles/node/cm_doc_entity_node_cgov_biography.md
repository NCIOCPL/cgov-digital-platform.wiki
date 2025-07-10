# Biography Bundle

[Back to entity type](cm_doc_content_entity_node.md)

## Basic Information

* **Bundle ID:** `cgov_biography`
* **Label:** Biography
* **Description:** No description available
* **Workflow:** [Editorial Workflow](cm_doc_workflow_editorial_workflow.md) (content_moderation, 7 states)

## Fields

* title
  * **Display Label:** Full Name
  * **Type:** string
  * **Description:** Should be full name as you wish to appear in the H1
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

* field_campus
  * **Display Label:** Campus
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** No
  * **Allowed taxonomy_term Types:**
    * [cgov_biography_campuses](cm_doc_entity_taxonomy_term_cgov_biography_campuses.md)
  * **Cardinality:** 1
  * **Translatable:** No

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

* field_display_bio_press_info
  * **Display Label:** Show Press Information for Journalists
  * **Type:** list_integer
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_email_address
  * **Display Label:** Email Address
  * **Type:** string
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_feature_card_description
  * **Display Label:** Feature Card Description
  * **Type:** string
  * **Description:** Concise description for the page. Suggest max 75 characters. [Displays in: feature cards]
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_first_name
  * **Display Label:** First Name
  * **Type:** string
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_image_promotional
  * **Display Label:** Biography Image
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** No
  * **Allowed media Types:**
    * [cgov_image](cm_doc_entity_media_cgov_image.md)
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_last_name
  * **Display Label:** Last Name
  * **Type:** string
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_linkedin_handle
  * **Display Label:** LinkedIn Profile Handle
  * **Type:** string
  * **Description:** Enter just the profile name for the LinkedIn page, as it appears at the end of the profile URL: https://www.linkedin.com/in/profilename is profilename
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

* field_middle_name
  * **Display Label:** Middle Name/Middle Initial
  * **Type:** string
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_office_location
  * **Display Label:** Building/Office Room Number
  * **Type:** string
  * **Description:** Building number and room number should be prefixed with identification, and separated with a comma (Building 31, Room 7492)
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_org_name_1
  * **Display Label:** Organization 1 Name
  * **Type:** string
  * **Description:** Generally a Division name
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_org_name_2
  * **Display Label:** Organization 2 Name
  * **Type:** string
  * **Description:** Generally a Subdivision or Lab
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_org_url_1
  * **Display Label:** Organization 1 URL
  * **Type:** string
  * **Description:** URL of organization, if applicable. Include the http://
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_org_url_2
  * **Display Label:** Organization 2 URL
  * **Type:** string
  * **Description:** URL of organization, if applicable. Include the http://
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

* field_phone_number
  * **Display Label:** Phone Number
  * **Type:** string
  * **Description:** Phone numbers should only use dashes, no parentheses. Extensions should be indicated with a comma and then ext. 555-555-5555, ext. 555
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_prefix
  * **Display Label:** Prefix
  * **Type:** string
  * **Description:** Titles or designations that appear before a name (Dr., etc.)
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

* field_scientific_publications
  * **Display Label:** Scientific Publications
  * **Type:** string_long
  * **Description:** Link to individual publication or listing of scientific publications. Include the http://. Text on front end will read “Scientific Publications”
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

* field_suffix
  * **Display Label:** Suffix
  * **Type:** string
  * **Description:** Titles or designations that appear after a name (Ph.D., M.S., etc.). Multiple titles should be separated with commas
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_title
  * **Display Label:** Title
  * **Type:** string
  * **Description:** Official titles for roles within NCI
  * **Required:** No
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

* field_twitter_handle
  * **Display Label:** Twitter Profile Handle
  * **Type:** string
  * **Description:** Enter just the twitter profile name, as it would appear at the end of the profile URL: https://www.twitter.com/profilename is profilename
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes



---

*Generated on: 2025-07-10 09:37:38 EDT*
