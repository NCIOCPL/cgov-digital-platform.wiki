# NCIDS Hero Bundle

[Back to entity type](cm_doc_content_entity_paragraph.md)

## Basic Information

* **Bundle ID:** `ncids_hero`
* **Label:** NCIDS Hero
* **Description:** No description available

## Fields

* parent_id
  * **Display Label:** Parent ID
  * **Type:** string
  * **Description:** The ID of the parent entity of which this entity is referenced.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* parent_type
  * **Display Label:** Parent type
  * **Type:** string
  * **Description:** The entity parent type to which this entity is referenced.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* parent_field_name
  * **Display Label:** Parent field name
  * **Type:** string
  * **Description:** The entity parent field name to which this entity is referenced.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* behavior_settings
  * **Display Label:** Behavior settings
  * **Type:** string_long
  * **Description:** The behavior plugin settings
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_cta_link_buttons
  * **Display Label:** Call to Action Strip
  * **Type:** entity_reference_revisions
  * **Description:** Use when there is a need to display multiple CTAs at the top of the page. Must display minimum of 2 and no more than 3.
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [ncids_link_button_internal](cm_doc_entity_paragraph_ncids_link_button_internal.md)
    * [ncids_link_button_external](cm_doc_entity_paragraph_ncids_link_button_external.md)
  * **Cardinality:** 3
  * **Translatable:** No

* field_desktop_hero
  * **Display Label:** Desktop Hero Image
  * **Type:** image
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_link_button
  * **Display Label:** Primary Call to Action Link
  * **Type:** entity_reference_revisions
  * **Description:** Use when there's a primary call to action (CTA), or most important "next step" for users to take from the home or landing page.
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [ncids_link_button_internal](cm_doc_entity_paragraph_ncids_link_button_internal.md)
    * [ncids_link_button_external](cm_doc_entity_paragraph_ncids_link_button_external.md)
  * **Cardinality:** 1
  * **Translatable:** No

* field_mobile_hero
  * **Display Label:** Mobile Hero Image
  * **Type:** image
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_mobile_large_hero
  * **Display Label:** Mobile Large Hero Image
  * **Type:** image
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_ncids_theme
  * **Display Label:** Theme
  * **Type:** list_string
  * **Description:** Changes the background color of the tagline box. Consider color contrast with hero background image.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_tablet_hero
  * **Display Label:** Tablet Hero Image
  * **Type:** image
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_tablet_large_hero
  * **Display Label:** Tablet Large Hero Image
  * **Type:** image
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_tagline
  * **Display Label:** Tagline
  * **Type:** string
  * **Description:** Tagline to communicate high-level overview for the website or landing page. Displays in box overlay on hero image.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_widescreen_hero
  * **Display Label:** Widescreen Hero Image
  * **Type:** image
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes



---

*Generated on: 2025-07-10 09:37:38 EDT*
