# Site Sections Bundle

[Back to entity type](cm_doc_content_entity_taxonomy_term.md)

## Basic Information

* **Bundle ID:** `cgov_site_sections`
* **Label:** Site Sections
* **Description:** No description available

## Fields

* name
  * **Display Label:** Name
  * **Type:** string
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* description
  * **Display Label:** Description
  * **Type:** text_long
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* weight
  * **Display Label:** Weight
  * **Type:** integer
  * **Description:** The weight of this term in relation to other terms.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* parent
  * **Display Label:** Term Parents
  * **Type:** entity_reference
  * **Description:** The parents of this term.
  * **Required:** No
  * **Allowed taxonomy_term Types:**
    * [cgov_site_sections](cm_doc_entity_taxonomy_term_cgov_site_sections.md)
  * **Cardinality:** Unlimited
  * **Translatable:** No

* computed_path
  * **Display Label:** 
  * **Type:** string
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_breadcrumb_root
  * **Display Label:** Set Breadcrumb Root
  * **Type:** boolean
  * **Description:** Set this item as the breadcrumb root.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_channel
  * **Display Label:** Channel
  * **Type:** string
  * **Description:** This analytics field is used to assign a channel (site section) value to content. Be sure to consult with the AARB team before modifying this field.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_content_group
  * **Display Label:** Content Group
  * **Type:** string
  * **Description:** This analytics field is used to assign a content group value to content. Be sure to consult with the AARB team before modifying this field.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_landing_page
  * **Display Label:** Landing Page
  * **Type:** entity_reference
  * **Description:** The page this section resolves to.
  * **Required:** No
  * **Allowed node Types:**
    * All types allowed.
  * **Cardinality:** 1
  * **Translatable:** No

* field_levels_to_display
  * **Display Label:** Number of Levels to Display
  * **Type:** integer
  * **Description:** The number of levels to display for this section.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_main_nav_root
  * **Display Label:** Set Main Nav Root
  * **Type:** boolean
  * **Description:** Set as a main navigation root.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_mega_menu_content
  * **Display Label:** Mega Menu Content
  * **Type:** entity_reference
  * **Description:** A content block containing the contents of a mega menu item.
  * **Required:** No
  * **Allowed block_content Types:**
    * [raw_html_block](cm_doc_entity_block_content_raw_html_block.md)
  * **Cardinality:** 1
  * **Translatable:** No

* field_navigation_display_options
  * **Display Label:** Navigation Display Options
  * **Type:** list_string
  * **Description:** Options on whether to hide in the specific navigation.
  * **Required:** No
  * **Cardinality:** Unlimited
  * **Translatable:** No

* field_navigation_label
  * **Display Label:** Navigation Label
  * **Type:** string
  * **Description:** Left navigation label to override the Navigation Name.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_ncids_mega_menu_contents
  * **Display Label:** NCIDS Megamenu Contents
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** No
  * **Allowed block_content Types:**
    * [ncids_mega_menu_content](cm_doc_entity_block_content_ncids_mega_menu_content.md)
  * **Cardinality:** 1
  * **Translatable:** No

* field_pretty_url
  * **Display Label:** Pretty URL
  * **Type:** string
  * **Description:** Used as the "tail" of the URL for the assigned landing page. When building URL paths for the section, the parent section's pretty URL path is pre-pended to this.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_section_nav_root
  * **Display Label:** Set Section Nav Root
  * **Type:** boolean
  * **Description:** Set as the root of the section nav.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No



---

*Generated on: 2025-07-10 09:37:38 EDT*
